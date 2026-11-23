---
title: lockless
published: 2026-11-20
description: 无锁结构：llist、ring、RCU
tags: [OS, 并发, 线程, perf]
category: 并发
draft: false
---

## 0. 无锁编程基石回顾：从 x86 CAS 到 ARM/RISC-V LR/SC
在深入 ABA 问题、UAF(Use-After-Free)以及 Hazard Pointer 等无锁内存回收机制之前，我们需要先对齐底层原子原语的语义差异——因为很多无锁算法的陷阱，在于你对 `compare_exchange` 的理解是否触及了硬件层面。

### 两种原子的设计哲学：CAS vs LR/SC
x86 提供的是 **CAS(Compare-And-Swap)**，`lock cmpxchg` 是一条指令完成“比较+条件写入”的强原子操作。在 C++ 标准库中，`compare_exchange_weak` 和 `compare_exchange_strong` 在 x86 上生成完全相同的机器码（因为硬件本身保证了这条指令不会被打断，不存在“伪失败”的概念）。

ARM 和 RISC-V 采用的是 **LR/SC(Load-Reserve / Store-Conditional)** 模型：一条 `LR` 指令加载数据并为当前硬件线程(**hart**, hardware thread)建立一个**保留(reservation set)**，一条 `SC` 指令会检查这个保留是否依然有效，有效才执行存储。这两条指令之间可以插入任意计算逻辑，这也是 LR/SC 比 CAS 更灵活的地方（可以实现双字 CAS、事务性内存等）

#### Reservation：hart 私有的硬件契约
Reservation 是**每个 hart(硬件线程)独享的一份微型触发器**，线程私有数据，通常只包含几个字段：
- res_valid：有效位
- res_line： 保留的缓存行索引(tag/index 而非精确字节地址)（硬件逻辑使用的比对键）
- res_addr + res_size：虚拟/物理地址低位 + 访问宽度，记录 LR 访问的精确字节地址


`LR` 执行时：会在硬件上建立一个 reservation，任何被硬件观测到的可能导致 reservation 丢失的事件都会让 SC 失败，如其他核写了同一缓存行（缓存行是现代多核CPU缓存一致性协议的最小管理单位）、缓存行被踢出、DMA访问该缓存行、LR/SC之间执行了一条无关的别的SC、甚至中断、异常、上下文切换等等。（compare_exchange_weak伪失败指的就是这个expected值没变但 reservation 丢失而返回了false。）

`SC` 执行时：硬件检查 res_valid 是否仍为 1、地址是否命中(res_addr, res_size)。全部通过才发出真正的 store 事务；否则**不访问总线**，直接返回非零值表示失败。

### 为什么这跟 ABA / UAF 有关
LR/SC 和 CAS 共享同一个核心假设：**它们只检查“值”是否没变**。但“值没变”≠“状态没变”：
- **ABA 问题**：目标值从 A 临时改为 B 又改回 A。CAS 会比较成功，LR/SC 在重试后同样会放行，实则操作了一个已经语义过期的上下文。
- **UAF**：加载指针值后、条件写入前，原内存被回收并恰好重映射。值相同CAS也会比较成功，LR/SC 在重试后也同样会放行。

## 1. 无锁链表/栈：llist
Treiber 单链表/栈：**多生产者压栈 + 单消费者弹首栈**（MPSC）的 CAS 栈。

## 2. 无锁队列/环：kfifo、ptr_ring、perf/ftrace ring、bpf_ringbuf

## 3. RCU索引结构 (Read-Copy-Update)：xarray/radix-tree、list/hlist RCU
- **用调度器换原子指令的无锁读写优化**，适合读多写少、能接受读者读的内容有时数据滞后的场景。
    - Read 仅**禁止抢占**(`preempt_disable()`)和**编译屏障**，架构无关；
    - Copy COW写时复制副本；
    - Update 原子操作**发布**新指针，等待所有已有的读者**退出临界区**后再**释放**旧数据。

### 读者侧 临界区
1. 进入与退出读者临界区（不区分架构，均为**编译屏障**）
```cpp
// 非抢占 RCU（CONFIG_PREEMPT_RCU=n）：
void rcu_read_lock() {
    preempt_disable();
    // 内含 preempt_count++; 禁止本 CPU 被抢占调度 + barrier(); 编译屏障：临界区边界
}
void rcu_read_unlock() {
    barrier();        // 编译屏障：临界区边界
    preempt_enable(); // preempt_count--
}

// 抢占式 RCU（CONFIG_PREEMPT_RCU=y）：
void rcu_read_lock() {
    rcu_preempt_read_enter();
    // 内含 current->rcu_read_lock_nesting++（线程本地计数器，无原子指令）+ barrier();
}
void rcu_read_unlock() {
    barrier();               // 编译屏障
    rcu_preempt_read_exit(); // current->rcu_read_lock_nesting--
}
```

2. 安全地从共享指针中读取值 `rcu_dereference()`（防止编译器优化为缓存读取）（防止 Load-Load 重排由地址依赖天然解决）
```cpp
#define READ_ONCE(x) (*(volatile typeof(x)* )&(x))

#define rcu_dereference(p) \
({ \
    /* 从 p 的原始内存地址 volatile 加载读取后返回 */ \
    typeof(*p)* __p = (typeof(*p)* )READ_ONCE(p); \
    __p; \
})
```
```cpp
// 使用示例：
struct A* gp;
rcu_read_lock();
struct A* p = rcu_dereference(gp); // 读取共享指针
val = p->val;  // 通过 p 的地址去读取数据（地址依赖）
rcu_read_unlock();
// 在 ARM64 和 RISC-V 硬件层面，地址依赖天然保证了依赖访问不早于取指针，
// 即 p->val 不可能被 CPU 重排到 p = gp 之前
```

### 写者侧 Update更新：延迟销毁
- `静止状态`(Quiescent state)：一个 CPU 核如果不在任何 RCU 读临界区中，即处于静止状态。内核通过以下事件判定静止状态：上下文切换 schedule()；进入 idle 空闲 do_idle()；从内核返回用户态 exit_to_user_mode()；
- `宽限期`(Grace Period)：从写者更新全局指针的那一刻起，到 **所有CPU** 都至少报告过一次静止状态为止的时间窗口。

Update更新:
1. 发布：写者通过 `rcu_assign_pointer()` 以 Release 语义进行存储操作(store)，将指针指向新对象。此后，**新读者**通过 `rcu_dereference()` 将看到新指针。
```cpp
#define WRITE_ONCE(x, val) (*(volatile typeof(x)* )&(x) = (val))

#define rcu_assign_pointer(p, v)               \
({                                             \
    uintptr_t _val = (uintptr_t)(v);           \
    rcu_check_sparse(p, __rcu);                \
    smp_store_release(&p, _val); /* 架构相关 */ \
})

// x86（TSO 强内存模型，TSO 硬件天然保证 Store-Store 不重排）
#define smp_store_release(p, v) do { \
    barrier();         /* 仅编译屏障 */ \
    WRITE_ONCE(*p, v); /* 普通 mov 指令 */ \
} while (0)

// ARM64（弱内存模型，显式 Store-Release）
#define __smp_store_release(p, v) do { \
    typeof(*p) ___p1 = (v); \
    asm volatile("stlr %1, %0" : "=Q"(*p) : "r"(___p1) : "memory"); /* 内存屏障 */ \
} while (0)

// RISC-V（弱内存模型，显式 Fence + Store）
#define __smp_store_release(p, v) do { \
    asm volatile("fence rw, w" : : : "memory"); /* 内存屏障 */ \
    WRITE_ONCE(*p, v); \
} while (0)
```
2. 回收：写者调用 `synchronize_rcu()` **睡眠等待**一个`宽限期`(Grace Period)结束，然后才**释放旧对象**。
**写者并不需要追踪具体哪个 CPU 核在 RCU读临界区，因为发布操作后的新读者只会去读新指针，发布操作前的读者在等待一个宽限期后就已经退出以前那个RCU读临界区了，以后再进入RCU读临界区也会去读新指针。** 此时旧对象是绝对没人引用的，可以安全free。
```cpp
/* 内核通过 rcu_node 层级树、分布式逐级可确认的方法来减少锁竞争 */
// 全局状态机
struct rcu_state {
    struct rcu_node node[NUM_RCU_NODES];     // 层级树，按 NUMA/CPU 拓扑展开
    struct rcu_node* level[RCU_NUM_LVLS + 1];// 每层起始节点的指针
    unsigned long gp_seq;                    // 全局 GP 序号，单调递增，gp_seq低两位为 0x00 即为完成状态，0x01 为GP进行中
    struct task_struct* gp_kthread;          // GP管理的内核线程
    /* ... 省略等等字段 */
};

 // 层级树节点（16个逻辑核一个节点，整体为16叉树）
struct rcu_node {
    raw_spinlock_t __private lock;  // 每节点独立锁，避免全局竞争
    struct rcu_node *parent;        // 指向父节点 
    int grpnum;                     // 本节点在父节点的 qsmask 中的位偏移
    unsigned long gp_seq;           // 本节点观测到的 GP 序号
    unsigned long qsmask;           // 等待 QS 的 CPU 位图
    int grplo;                      // 本节点管理的 CPU 起始编号
    int grphi;                      // 本节点管理的 CPU 结束编号
    /* ... */
} ____cacheline_internodealigned_in_smp;

// Per-CPU rcu_data
struct rcu_data {
    unsigned long gp_seq;           // 本 CPU 观测到的 GP 序号
    unsigned long gp_seq_needs_qs;  // 需要上报 QS 的 GP
    bool core_needs_qs;             // RCU 核心标记：该 CPU 需要上报
    struct rcu_segcblist cblist;    // callback 延后执行的回调函数链表
    /* ... */
};

struct rcu_synchronize {
    struct rcu_head head;
    struct completion completion;
};
// 同步阻塞
void synchronize_rcu(void) {
    struct rcu_synchronize rs;
    // 快速路径：如果只有一个 CPU 且不在 RCU 临界区，直接返回
    if (rcu_blocking_is_gp())
        return;
    init_rcu_head_on_stack(&rs.head);
    init_completion(&rs.completion);

    // 注册 callback (这个 callback 会在 GP 结束后被调用)
    call_rcu_hurry(&rs.head, rcu_sync_func);

    // 写者 睡眠等待 GP 结束
    wait_for_completion(&rs.completion);

    destroy_rcu_head_on_stack(&rs.head);
}
static void rcu_sync_func(struct rcu_head *rhp) {
    struct rcu_synchronize *rs = container_of(rhp, struct rcu_synchronize, head);
    complete(&rs->completion);
}
```
- 宽限期(GP)流程
    1. GP 开始：当写者调用 `synchronize_rcu()同步阻塞` / `call_rcu()异步阻塞` 时，GP管理内核线程(**rcu_gp_kthread**)被唤醒，全局 rcu_state->gp_seq 低两位变为 0x01，自顶向下遍历广度优先遍历 rcu_node 层级树 更新每个节点的 **gp_seq**，并依据当前在线 CPU 位图重置 **qsmask**，新 GP 开始。
    2. 各逻辑CPU更新：各逻辑CPU在时钟中断、软中断、调度等 RCU 处理入口（如 `rcu_core()`）中，无锁对账发现不一致后，去获取所属叶子节点(rcu_node)的自旋锁，更新自己的 Per-CPU 数据(rcu_data)，若 rcu_node->qsmask 中包含本 逻辑CPU 的对应位，则 `rcu_data->core_needs_qs = true` 表示 本核需要在合适的时机上报**静止状态**
    3. 上报 QS：当 CPU 发生`上下文切换 schedule()`、`进入 idle 空闲 do_idle()`、`从内核态返回用户态 exit_to_user_mode()` 时，此时 CPU 会获取所属叶子(rcu_node)的自旋锁，清除 rcu_node->qsmask 中自己的位。如果此时 rcu_node->qsmask == 0 则继续向上汇报，如此逐层上推，直至根节点的 qsmask 变为全零。
    4. 根节点 qsmask 清零意味着宽限期结束：GP内核线程被唤醒并进入 rcu_gp_cleanup() 阶段，自顶向下将各层级 rcu_node->gp_seq 推进至“完成”状态 0x00。各 CPU 在 RCU 软中断(rcu_do_batch)中，将**回调链表** rcu_data->cblist 中等待该GP的段标记为 DONE，随后执行预先注册的回调函数。至此，在没有任何读者可能持有旧引用的条件下，安全地释放旧对象。

- rcu_state 全局状态机的额外好处：
当 GP 准备开始，在 GP管理内核线程(rcu_gp_kthread)被唤醒前，到达的所有 RCU 都可以纳入同一个宽限期GP。在 GP 活跃期到达的将被纳入下一个 GP。