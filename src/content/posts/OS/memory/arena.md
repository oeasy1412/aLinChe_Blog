---
title: arena 内存堆分配器
published: 2026-11-05
description: glibc 堆分配器 ptmalloc arena
tags: [OS, 内存管理, glibc, 线程, perf, 并发]
category: OS
draft: false
---

## 一、什么是 arena
### 1.1 什么是动态内存分配
程序在运行过程中，经常需要在编译期未知大小的场景里申请内存：比如读取用户输入、解析网络数据包、构建动态数据结构（链表、树、哈希表）、加载文件内容等。这些内存既不能全部放在栈上（栈空间有限且生命周期随函数返回而结束），也无法全部放在全局数据区（编译时必须确定大小）。因此，进程必须有一种机制，在运行时按需申请和释放内存——这就是**动态内存分配**的需求。

理论上，每次需要内存时都可以直接通过系统调用（如 brk 或 mmap）向操作系统申请。但这种方式存在三个致命问题：
1. 系统调用开销巨大
2. 内存粒度严重浪费：操作系统管理内存的基本单位是“页”（通常 4KB）。如果只申请 4 字节的小内存，却用系统调用分配一整页，将造成极大的内部碎片。
3. 释放与复用复杂：频繁向 OS 申请和释放小块内存会导致虚拟地址空间碎片化，且 OS 并不擅长管理这种细粒度的分配与合并，这样会加重内核负担。

### 1.2 为什么需要 arena：多线程 malloc 的锁问题
每个进程的虚拟地址空间中，传统意义上的 brk 堆（heap）只有一份，进程内**所有线程**共享同一片堆。
- 当多线程并发调用 `malloc`/`free` 时，glibc 的堆分配器(`ptmalloc`)面临一个根本性的并发问题：**堆是进程级资源**，多线程无保护地并发操作同一片内存必然导致数据竞争，因此必须引入锁。
  - 早期的 dlmalloc 采用一把*全局锁串行化处理分配请求*——任意时刻只有一个线程能进入分配器，其余线程**全部阻塞**。在多线程、高并发的场景下，这把“内存分配的锁”将成为严重的性能瓶颈。
  - glibc 的堆分配器 `ptmalloc` 把"一个堆一把全局锁"拆成"多片堆每片一把自己的锁"，让不同线程在内存分配时临时绑定不同的片，互不阻塞。

### 1.3 arena 是什么：“一把小锁管理一小片堆”
- arena：可以类比为一个进程中有一个“`进程级的内存分配器的分配器实例池子`”，arena 是池子中的一个实例。
把一个进程内的全局堆拆成多个独立的堆管理实例，每个实例(`struct malloc_state`)持有一把**独立的 mutex**，每个 arena 实例 独立管理自己的堆内存。一个进程内 arena 的数量有上限（默认与 CPU 核数相关），线程与 arena 之间是多对多的动态映射关系。当线程发起内存分配时，从进程里可用的 arena 集合中取一个 arena，来处理内存分配与回收操作。

进程里的 arena 有两类：
- **主 arena(main_arena)**：进程启动即存在的静态全局实例，主线程（以及单线程程序）固定使用它；
- **非主 arena**：按需动态创建的实例，数量有上限，线程退出后可被回收复用；

> 还有一个容易误解的点：**arena是进程级可重用资源，不是某个线程私有的**。所有 arena 串在同一条**进程级循环链表**上，共享 空闲arena链表(`free_list`)与全局调优参数，多个线程可以同时"绑定"同一个 arena——结构里有一个引用计数 `attached_threads` 记录当前绑定的线程数；只是同一时刻只有持有 mutex 的那个线程能在上面分配。线程退出时引用计数减 1，减到 0 的 arena 进入空闲链表等待复用。所有 arena 通过指针串成一条循环链表，这是"为新线程挑一个 arena"时遍历的骨架。

### 1.4 落到源码：struct malloc_state
arena 的全部状态都记录在 `struct malloc_state` 中
```c
struct malloc_state {
  __libc_lock_define (, mutex);     // 本 arena 的互斥锁：保护该 arena 的分配/释放路径
  int flags;                        // 目前只用 bit1（0x2）：主 arena 的 sbrk 区间是否被打断过（不连续）
  int have_fastchunks;              // fastbin 是否非空（bool），避免每次都遍历 10 条链
  mfastbinptr fastbinsY[NFASTBINS]; // fastbin 数组（默认 10 槽）
  mchunkptr top;                    // top chunk：堆尾部唯一不入 bin 的空闲大块
  mchunkptr last_remainder;         // 上次切割后剩下的块，优先复用（局部性优化）
  mchunkptr bins[NBINS * 2 - 2];    // 普通 bins：bin1=unsorted, 2..63=small, 64..126=large
  unsigned int binmap[BINMAPSIZE];  // 4×32=128bit 是126个bins的存在位图
  struct malloc_state *next;        // 全局 arena 循环链表（list_lock 保护）
  struct malloc_state *next_free;   // 空闲 arena 链表（free_list_lock 保护）
  INTERNAL_SIZE_T attached_threads; // 引用计数：当前绑定在本 arena 的线程数
  INTERNAL_SIZE_T system_mem;       // 本 arena 从内核申请的内存总量
  INTERNAL_SIZE_T max_system_mem;   // system_mem 的历史峰值
};
```
其中 `mutex`/`fastbinsY`/`top`/`bins`/`binmap` 服务于本片堆内的分配（第三章展开）；

`next`/`next_free`/`attached_threads` 服务于 arena 之间的组织（第二章展开）。


- 主 arena (`main_arena`) 是 **libc 数据段**（`.data`）里的**静态全局单例**，**进程启动即存在**：
```c
static struct malloc_state main_arena = {
  .mutex = _LIBC_LOCK_INITIALIZER,
  .next = &main_arena,   // 循环链表的起点：自己指向自己
  .attached_threads = 1  // 主线程永远挂在这里
};
```
主线程（以及单线程程序）的所有分配都走 `main_arena`，它的内存主要来自 `sbrk` 扩展的 `[heap]`。

而 非主 arena 的 malloc_state 不在 libc 数据段里——它位于自己第一个 heap 的开头（`heap_info` 之后紧跟 `malloc_state`），这是后文 `heap_for_ptr` 反查机制的基础。

### 1.5 arena 与 内核 buddy/slab 的关系和区别
arena 不是凭空造内存的。一次 `malloc` 的内存要穿过三个层次的分配器，从无锁到小锁到系统调用分配：
```text
用户代码 malloc(n)
 └─ tcache            线程私有，无锁
    └─ arena          用户态堆管理（mutex + bins/top）
        └─ chunk      用户可见内存 + 16B chunk header
            └─ 主 arena: 小块 sbrk → [heap] 匿名 VMA；大块 mmap 匿名 VMA；
              非主 arena: 只能 mmap 预留 + mprotect → 匿名 VMA
                └─ 缺页异常 → 内核页表填充
                    └─ buddy allocator    物理页帧分配（2^order页块）
                        └─ slab/slub      内核自己的对象缓存（kmalloc）
```
| 维度 | ptmalloc arena | 内核 buddy | 内核 slab/slub |
|---|---|---|---|
| 运行空间 | 用户态（libc 内） | 内核态 | 内核态 |
| 管理对象 | 任意大小 malloc chunk | 2^order 连续页块（4KB~4MB） | 固定大小对象（kmem_cache） |
| 并发设计 | per-arena mutex + tcache | zone 自旋锁 + per-cpu pageset | per-cpu 无锁快路径 |
| 向上接口 | malloc/free 字节粒度 | alloc_pages 页粒度 | kmalloc 对象粒度 |
| 向下接口 | brk/mmap/mprotect（VMA 操作） | 直接操作 free_area 链表 | 向 buddy 要页块 |
| 归还语义 | trim 阈值触发（迟滞）/ mmap 块即还 | 释放即时回链并尝试合并 | 对象回 free list，slab 可收缩 |

**同构与差异**：
- **分裂/合并思想同构**：buddy 把 2^order 页块二分、释放时与"伙伴"（地址异或 order 位定义的严格成对块）合并；ptmalloc 把 top/large chunk 切出请求大小、free 时与**物理相邻**的空闲 chunk 合并。差别在于：buddy 的伙伴由地址位运算严格配对，ptmalloc 的合并对象是任一物理相邻块——更灵活，但每个 chunk 头必须多存一个 `prev_size` 字段来定位前驱。
- **中间隔着缺页这一层**：arena 调 brk/mmap 时内核只修改 VMA（虚拟地址预留），**真正分配物理页发生在线程首次触碰内存页、触发缺页异常时**，由 buddy 完成。

另外一层关系：**内核自身**分配 `task_struct` 这类固定对象走 slab/slub（它从 buddy 拿页块再切块）；**用户进程**的 malloc 走 arena（它通过缺页机制间接消耗 buddy 的页）。两者相互独立、互不调用。

### 1.6 arena 怎么分配内存：brk 与 mmap
- **主 arena**：靠 brk 伸缩的堆
主线程的 arena 以直接调用 sbrk（底层是 brk 系统调用）去扩展进程的堆内存 [heap] 段 VMA 为主（用 pmap 看就是那段 rw--- [ heap ]）。堆内存不够了就向高地址要，free 出太多空闲时就用 systrim 往回缩（受 trim_threshold 阈值控制）。当分配的内存块大于 MMAP_THRESHOLD（默认 128KB，可动态调整）时，主 arena 同样会直接调用 mmap 分配匿名内存（pmap rw--- [ anon ]），free 时直接 munmap 归还。

> 但 brk 有个天生缺陷：只能从堆顶 LIFO 伸缩。堆中间 free 出来的空洞，内核根本看不见。这就逼着 glibc 自己的 ptmalloc 必须在**用户态**自己管理这些碎片，自己搞一套 bins 体系（fastbin、unsorted bin、small/large bin）来复用这些碎片——这是第三章讲空闲 chunk 内存管理的根本原因。

- **非主 arena**：
子线程的 arena 没法使用 sbrk（因为进程级的 program break 只有一份），只能走 mmap。而且为了快速通过地址反查 arena （`heap_for_ptr`），glibc 强制要求 heap 按 HEAP_MAX_SIZE 粒度放置，在 64 位机器上，HEAP_MAX_SIZE 就是 64MB，HEAP_MIN_SIZE 是 32KB。

```c
void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset);
```
新建 arena：`alloc_new_heap` 时的“骚操作”：
1. 先 mmap 申请 2×HEAP_MAX_SIZE=128MB 的虚拟内存，权限设为 PROT_NONE, flags=MAP_PRIVATE|MAP_ANONYMOUS（完全不可访问；私有映射、匿名映射，纯占虚拟地址，不占物理内存）。
2. 从中切出一块 64MB 的窗口（对齐到 arena_rnd 模 64MB），窗口之前和之后的多余虚拟地址全部 munmap 释放。
3. 用 mprotect 把前 HEAP_MIN_SIZE（32KB，含 heap_info + malloc_state + 初始 chunk 区）改成 PROT_READ|PROT_WRITE，其余保留 PROT_NONE，随 grow_heap 按需逐步放开。

- 每个 heap 开头都放着 `heap_info` 元数据，记录所属 arena、前一个 heap 指针（prev）、大小等：
```c
typedef struct _heap_info {
  mstate ar_ptr;           // 所属 arena（非主 arena 的 malloc_state 就紧跟在它后面）
  struct _heap_info *prev; // 同 arena 内前一个 sub-heap
  size_t size;             // 本 heap 当前大小
  size_t mprotect_size;    // 已通过 mprotect 从 PROT_NONE 转成 RW 的区域大小
  size_t pagesize;         // 分配本 arena 用的页大小（hugepage 支持）
  char pad[-3 * SIZE_SZ & MALLOC_ALIGN_MASK];
} heap_info;
```
- **第一个 heap 的首页 = `heap_info` + `malloc_state` + 第一个 top chunk**。非主 arena 的管理结构本身就在这块 mmap 里。
- 这个 arena 的堆用完了怎么办？`grow_heap` 先在**当前 64MB 窗口内** mprotect 扩展；窗口耗尽（heap 将超 64MB）则 `new_heap` **开启一个全新的独立 mmap 窗口**追加 sub-heap：新 `heap_info` 的 `prev` 指向旧的，`ar_ptr` 仍指向同一个 arena。所以准确的模型是：**每个 sub-heap 占一个独立的 ≤64MB 对齐窗口，一个 arena 可挂多个 sub-heap，总内存 = 各 heap 之和（可超过 64MB）；`heap_for_ptr` 的 64MB 对齐按 heap 成立**——任何一个 chunk 向下 64MB 对齐找到的都是自己所在 sub-heap 的 `heap_info`。
- `PROT_NONE + MAP_NORESERVE` 预留的部分**不占物理内存**，`mprotect` 转 RW 后也只是虚拟映射，物理页等到缺页才分配。

**运维上的典型现象：VIRT 暴涨而 RSS 不涨。** 理解了上面的预留机制就能解释监控告警的常见问题：**64 核机器默认 arena 上限 8×64=512 个，每个 arena 首个 heap 预留 64MB，理论上限 32GB 的虚拟地址空间**——`top` 里 VIRT 数值很大，但 RSS（实际物理内存）只按触碰过的页增长。排查手段：

```sh
# 非主 arena 的 heap 全部 64MB 对齐：起始地址低 26 位为 0 的匿名段就是 arena heap
# （2^26 = 0x4000000，所以匹配第七个十六进制位 ∈ {0,4,8,c}）
grep ' rw-p 00000000 00:00 0 ' /proc/self/maps | awk '$1 ~ /[048c]000000-/'
# 数一数进程里有几个 arena（每个 <heap> 元素对应一个）
./prog 2>&1 | grep -c '<heap'   # 配合程序里调 malloc_info(0, stderr)
```

---

- free 的时候 glibc 拿到的只是一个用户指针，它如何知道该还到哪个 arena？答案是 **O(1) 反查**，两级判断：
```c
#define chunk_main_arena(p)  (((p)->mchunk_size & NON_MAIN_ARENA) == 0)
#define arena_for_chunk(ptr) (chunk_main_arena (ptr) ? &main_arena : heap_for_ptr (ptr)->ar_ptr)
```
- chunk 头部 size 字段的第 2 位(0-indexed) `NON_MAIN_ARENA`（0x4）标记它是否属于 非主 arena（分配时写入）；
  - 若是，指针**向下按 64MB 对齐**（`heap_for_ptr = PTR_ALIGN_DOWN(ptr, 64MB)`）即可得到所在 heap 的 `heap_info`，其中 `ar_ptr` 直指 arena——这个对齐约定是非主 arena 内存布局的前提。


---

## 二、arena 内部的各种 bin
| 组件 | 归属 | 并发/锁 | 身份 | 尺寸特征（定长/变长） | 数据结构与顺序 | 合并行为（free 时） | 切割行为（malloc 时） | 内存不足时的行为 |
|:-----|:-----|:-------|:-----|:--------------------|:--------------|:-------------------|:---------------------|:----------------|
| **tcache** | 不属于 arena 内，线程私有 TLS | 无锁线程私有TLS | “TLS快速缓存” | 定长 64 档位 chunk 32/48/…/1040B | 单向链表(栈) LIFO | 不合并：直接入 tcache | 不切割：精确匹配尺寸 | 本线程 tcache 空，去 arena bins 要 |
| **fastbins** | arena 内 `fastbinsY[]` | 需 arena mutex | “快速缓存” | 定长 7 档位 chunk 32/48/…/128B | 单向链表(栈) LIFO | 不立即合并：延迟合并到 unsorted bin | 不切割：精确匹配尺寸 | `malloc_consolidate` 清理fastbins碎片 |
| **small bins** | arena 内 `逻辑bin_2.._63` | 需 arena mutex | “小等待队列” | 定长 62 档位 chunk 32/48/…/1008B | 双向循环链表(队列) FIFO | 立即合并：与至多一个物理前驱空闲块合并后放入 unsorted | 不切割：精确匹配尺寸 | 未命中 → unsorted扫描 |
| **unsorted bin** | arena 内 `逻辑bin_1` | 需 arena mutex | “统一中转站” | 不定长：任何尺寸（非 mmap） | 双向循环链表 LIF遍历O | 不合并：只中转 | 不切割：精确匹配尺寸 | 扫描后未命中 → 继续走 small/large |
| **large bins** | arena 内 `逻辑bin_64.._127` | 需 arena mutex | “大等待池” | 变长：按区间分段（>1008B） | 双向循环链表 + `fd_nextsize/bk_nextsize` 按大小降序插入、best-fit取出 | 立即合并：与前后各至多一个物理邻居空闲块合并后放入 unsorted | 可切割：best-fit 后若剩余 ≥MINSIZE 则切割放到 unsorted | 未命中 → top |
| **top chunk** | arena 内 `malloc_state->top` | 需 arena mutex | “兜底蓄水池” | 不定长：整个堆顶剩余空间，动态变化 | 只有一个单块 大 chunk 兜底 | 紧邻合并：若释放块紧邻 top，直接合并进 top | 可切割：从 top 切下所需，剩余仍为 top | top 不够 → `sysmalloc`（sbrk / mmap） |

> 小请求 (≤120B)：tcache → fastbin → small bin → unsorted（扫描+归类）→ 再 small → top 
> 中请求 (121B~)：tcache → small bin → unsorted → 再 small → top 
> 大请求(1001B~)：tcache → unsorted → large → top 
> 大请求(≥1033B)：unsorted → large → top 

每一种数据结构都有着对“**速度**、**内存碎片**、**实现复杂度**”的考量。
- Q: tcache、fastbins 为什么用单向链表 LIFO ？
  - A: **速度至上**的小块缓存链表！
  1. **单向链表**：永远只从头部插入、只从头部摘除的缓存块，不需要知道前驱节点是谁，代码极简 CPU 指令最少。
  2. **LIFO**：对 `CPU缓存` 友好。
- Q: small bins 为什么是 双向循环链表 FIFO ？
  - A: 因为 free 时的合并操作需要把 chunk 的物理前后空闲邻居从它们所在的bin里 **unlink** 出来**合并**！
  1. **双向链表**：通过 chunk 的 fd 和 bk 指针，双向链表可以实现 `O(1) unlink`: { FD = cur->fd; BK = cur->bk; FD->bk = BK; BK->fd = FD; }
  2. **循环链表**+**虚链表头**：让每个节点的 fd 和 bk 永远不为 NULL，使得代码统一并消除对NULL的if条件分支。
  3. **FIFO**：在一定程度上`减少内存碎片`和块老化。
- Q: unsorted bin 为什么是 双向循环链表 LIF遍历O ？
  - A: 像 store buffer 一样攒一批再**遍历整理归类**！
  1. **双向循环链表**：与前面一致。
  2. **LIF遍历O**：对 `CPU缓存` 友好，实现遍历归类。
- Q: large bins 为什么是 双向循环链表 按大小降序插入、best-fit取出？
  - A: 用大小排序`减少内存碎片`，nextsize 链是查询加速！
  1. **双向循环链表**：与前面一致。
  2. **按大小降序插入+nextsize**：加速查询。
  3. **best-fit取出**：减少内存碎片。

### chunk 是基本管理单位，bin 是同类空闲 chunk 的链表
**`Chunk` 是 glibc 堆分配器管理内存的最小单元。** 内核通过 `brk`/`mmap` 把一大块连续的虚拟地址空间交给进程（主 arena 的 [heap]、非主 arena 的 mmap 窗口）；glibc 把这块空间切成一小块一小块，每一块就是一个 **chunk**：分配出去的、空闲待复用的、还没切开的 top 区域，全部以 chunk 形式管理。

`free` 之后，chunk 通常不会立刻还给内核，而是挂到 arena 内部的空闲链表上，这些链表就是 **bin**。

### chunk 在内存中的具体结构
内存中，arena 的虚拟地址空间被切分成连续排列的 chunk，每个 chunk 的起始 2*SIZE_SZ 字节（64 位下为 16 字节）是固定的元数据区，存放 prev_size 和 size，这部分对应 malloc_chunk 结构体的头部。当 chunk 空闲时头部后面的区域被解释为各种链表指针。
```c
#define SIZE_SZ            8           // sizeof(size_t)
#define MALLOC_ALIGNMENT   16          // x86-64 默认 16
#define MALLOC_ALIGN_MASK  (MALLOC_ALIGNMENT - 1)  // 15
#define MIN_CHUNK_SIZE     (offsetof(struct malloc_chunk, fd_nextsize))        // 32
#define MINSIZE  (((MIN_CHUNK_SIZE + MALLOC_ALIGN_MASK) & ~MALLOC_ALIGN_MASK)) // 32
/* chunk 尺寸档位 从 32B 开始，每 16B 一档，其中有 8 字节 */

struct malloc_chunk {
  INTERNAL_SIZE_T      mchunk_prev_size; // 前块空闲时：存前一块的大小；前块不空闲时：前块借用这8字节，但是分配器不管理
  INTERNAL_SIZE_T      mchunk_size;      // 高 61 位本 chunk 大小 | 低 3 位标志：0x1 前一块在用；0x2 由 mmap 分配，不走 arena bin；0x4 非主 arena
  struct malloc_chunk* fd;               // 本块空闲且在bin时：bin 链表前向指针
  struct malloc_chunk* bk;               // 本块空闲且在bin时：bin 链表后向指针
  struct malloc_chunk* fd_nextsize;      // 仅large bin空闲块时：下一个更小的不同尺寸块
  struct malloc_chunk* bk_nextsize;      // 仅large bin空闲块时：上一个更大的不同尺寸块
};
```
chunk 头有两个字段最关键：`mchunk_prev_size` 和 `mchunk_size`。`size` 的低 3 位是标志，其中 最低位 PREV_INUSE 0x1 前一块在用； 次低位 IS_MMAPPED 0x2 这块由 mmap 分配而不是 arena bin； 第三位 NON_MAIN_ARENA 0x4 这块属于非主 arena，配合 heap_for_ptr 反查。

当 最低位置1 (PREV_INUSE 0x1) 即 前块不空闲时：前块借用原本mchunk_prev_size这里的这 8 字节，但是分配器不管理。前块的数据可以多写8字节下来。故 一个 in-use 的 chunk 只有 mchunk_size 这 8 字节 不是用户数据，其他都是用户数据。

#### glibc 的神秘骚操作："虚拟 chunk"的虚链表头
**逻辑bin_i** 的地址: `bin_at(i) = &bins[(i-1)*2] - 16` (减16是因为地址是在结构体的最开始处算起始地址的)

一个虚拟 chunk 按 malloc_chunk 结构体布局，理论上有 4 个 8 字节字段（共 32 字节），逻辑 bin_1 是 unsorted bin。我们以 "逻辑bin_2 的 虚拟 chunk_2"（是 32B 档位的 "逻辑bin_2" 的 虚链表头）为例，其后两个字段 fd 和 bk 在内存中的地址就恰好分别是 arena 中的 bins[2] 和 bins[3]，其前两个字段（prev_size、size）虽有地址，但分配器不会对它们做任何有意义的读写，因为是语义不正常的数据。

这样相当于 对 mchunkptr bins[NBINS * 2 - 2]; // NBINS = 128 → 254 个数组元素，每个占 8B（mchunkptr 就是 struct malloc_chunk* 指针类型的别名）：每个逻辑bin_i，都使用了两个数组元素作为自己的fd和bk指针的存储位置。你可以用 bin_at(i) 来得知 逻辑bin_i 的具体起始地址。而 代码bins[i]的数组下标i 跟 逻辑bin_i的编号i 并没有什么关系，本文不会怎么提到代码bins[i]，默认都是说的`逻辑bin_i`。

> P.S. 乍一看 虚链表头（也就是“哨兵”）像零额外空间开销的优化，但其实它还是空间换时间，因为如果没有虚拟头，我们指向 bin 双向循环链表 其实只需要一个8B指针。所以虚链表头其实还是**空间换时间**，用bins[]数组空间翻倍（额外多≈1KB每arena）的开销，换来了虚链表头的：代码结构统一、消除head判空的`条件分支开销`等优势，在 malloc() / free() 这种热路径下性能提高的意义很大。

e.g. 对 逻辑bin_2 链表为空：
```txt
# 虚链表头 chunk_2 前后驱节点均为自己。
bins[2] (fd) = bin_at(2)   // 指向虚拟头自己
bins[3] (bk) = bin_at(2)   // 指向虚拟头自己
# 当第一个 32B chunk（称之为 A）被 free，FIFO 归入 逻辑bin_2。
A->fd = bin_at(2);         // A 的 fd 指向虚拟头
A->bk = bin_at(2)->bk;     // A 的 bk 指向虚拟头的 bk（此时是虚拟头自己）
bin_at(2)->bk->fd = A;     // 虚拟头的 bk（虚拟头自己）的 fd 指向 A
bin_at(2)->bk = A;         // 虚拟头的 bk 指向 A
# 当第二个 32B chunk（称之为 B）被 free，FIFO 归入 逻辑bin_2。
B->fd = bin_at(2);         // B 的 fd 指向虚拟头
B->bk = bin_at(2)->bk;     // A 的 bk 指向虚拟头的 bk（此时是A）
bin_at(2)->bk->fd = B;     // 虚拟头的 bk（此时是A）的 fd 指向 B
bin_at(2)->bk = B;         // 虚拟头的 bk 指向 B
```

### tcache：线程私有的 “无锁缓存”
tcache 不属于 arena 体系，是 glibc 在内存分配释放请求进入 arena 分配逻辑之前的一层**线程私有的无锁小块内存分配的缓存**，数据结构直接存放在每个线程自己的 `TLS`(Thread Local Storage) 中。静态TLS 本质为.tdata/.tbss段"私有全局变量"。
```c
// TLS
static __thread mstate thread_arena; // 每线程临时绑定的 arena 指针
static __thread tcache_perthread_struct* tcache = NULL;
// ... errno
```

- 它解决的问题是：大量小块内存的 malloc / free 操作，不再需要竞争 arena 内部的互斥锁，降低多线程场景下的 arena 内部互斥锁的开销！

每个线程有一张 tcache_perthread_struct 结构，里面默认有 TCACHE_MAX_BINS=64 个指针（对应 64 档 不同尺寸 chunk，从 32B 到 1040B 每 16B 一档），每一档的指针指向一条LIFO单向链表用于收集本线程free()的小内存块，每条链表上最多挂 7 个空闲块 chunk。本线程 free() 时 若释放的 chunk 尺寸命中 tcache 档位且对应的链表没满，块就进本线程 tcache 而不是 arena；malloc()小块内存时先从 tcache 找。

线程退出时，tcache 里剩余的块会批量刷回 arena 的 bin 体系

### 1. fastbins：免合并的 小块内存 “缓存快车道”
arena 内部通过 fastbinsY[10] 管理 fastbin，默认只用槽 0–6，对应 chunk 大小 32 / 48 / 64 / 80 / 96 / 112 / 128B（**用户请求 ≤ 120B**）。单向链表 LIFO，插入删除 O(1)，free 时从不与邻居合并（用碎片风险换速度）。只有 tcache 对应档位已满，进入 arena 分配，free 产生的小块才会落入 fastbin。（分配命中时先塞 tcache 再取，并顺手尽可能地 batch fill tcache 填上 tcache）
- 它解决的问题是：小块内存免合并、延迟合并，实现 arena 内的 小块内存 “缓存快车道”！

fastbins 免合并导致的积压内存碎片(外部碎片)由 `malloc_consolidate` 集中一次性清理：遍历全部 fastbin，取出 chunk 并与其至多一个物理前驱空闲 chunk 合并，合并后放入 unsorted bin。（e.g. [A_fastbin][B_otherbin][C_otherbin][D_fastbin] 只会合并出 A 和 C+D 两块 放入 unsorted bin）
```c
// malloc_consolidate 核心代码（简化示例）
for (fb = &fastbinsY[0]; fb < &fastbinsY[NFASTBINS - 1]; ++fb) {
    // 一次性把整条 fastbin 链表原子取走
    p = atomic_exchange_acq(fb, NULL);
    while (p != NULL) {
        tmp_nextp = p->fd;
        // 清除 p 的下一个 物理 chunk 的 PREV_INUSE 标志位
        clear_inuse_bit_at_offset(p, size);
        // 与物理前后邻居合并
        if (prev_size(p) != 0 && !prev_inuse(p)) {
            size += prev_size(p); unlink(prev);
        }
        // 合并后放入 unsorted bin
        mchunkptr unsorted = unsorted_chunks(av); // unsorted_chunks(av)为虚拟链表头
        p->fd = unsorted;
        p->bk = unsorted->bk;
        unsorted->bk->fd = p;
        unsorted->bk = p;
        // fastbins 链表上的下一个 p
        p = tmp_nextp;
    }
}
```

触发 `malloc_consolidate` 时机有三个（如果 have_fastchunks 为真）：
1. malloc 进入 large 分支（至少请求≥1001B）且 `have_fastchunks`（arena 中仍有 fastbins 的 chunk），合并fastbins碎片。
2. free 一个 ≥64 KB 的大块时，默认先顺手合并fastbins碎片。
3. top chunk 不足以满足请求，准备扩堆前时。**小请求不触发 consolidate**，保证小块分配路径不被大块操作打断。

### 2. small bins：free时合并的 中小块内存 “FIFO小等待队列”
逻辑bin_2.._63，chunk 从 32 到 1008B，步进 16B，双向循环链表 FIFO。（分配命中时先塞 tcache 再取，并顺手尽可能地 batch fill tcache 填上 tcache）
- 它解决的问题是：中小块内存的分配定长精确匹配，O(1) 取块，free 时立即与**物理前后空闲邻居**从它们所在的bin里 **unlink** 出来**合并**，再由 unsorted 扫描归类回来，保证碎片可控！

### 3. unsorted bin：所有空闲 chunk 的 “统一中转站”
逻辑bin_1，每个 arena 中只有一个，双向循环链表 FIF遍历O。
- 它解决的问题是：它是 arena 内所有空闲 chunk 的统一**中转站**！内存释放 O(1) 完成，分配时由 unsorted **遍历扫描统一归类**！

- 遍历扫描 unsorted bin:
若是 small请求 且 大小匹配 直接返回空闲块（实际是先塞 tcache 再取），否则按大小归类到对应的 small/large bins（扫描归类命中时先尽可能地 batch fill tcache 填上 tcache）

### 4. large bins：按大小降序的大块内存 best-fit “大等待池”
逻辑bin_64..._126，共 63 个，覆盖 >1008B 的空闲 chunk，每个 bin 不是一个精确尺寸，而是一个大小范围（前 32 个 bin 步长 64B，之后步长 512B/4096B/... 递增）。
- 它解决的问题是：大块内存的近似 best-fit 分配与碎片控制。切割后剩余部分放回 unsorted bin。

bin 内按 size 降序排列，主链是 fd/bk，同尺寸块之间靠主链连在一起；另有一条 fd_nextsize/bk_nextsize**查询加速链**，只串“每种不同尺寸的第一个chunk”的链表，找 best-fit 时沿 nextsize 链跳不同尺寸加速查询，找到第一个大小足够的 chunk 后若剩余部分(remainder) ≥MINSIZE 则会切割放到 unsorted bin。

#### last_remainder
当 large bin 的 best-fit 分配发生时，若剩余部分(remainder) ≥MINSIZE 则会切割放到 unsorted bin。低地址端切给用户，剩余的高地址部分成为 last_remainder。

在 small bins 之后、unsorted bin 扫描之前的中小请求中被 可切割消费。若 unsorted bin扫描 时仍未被消费，正常分为 small/large bins

#### binmap
`unsigned int binmap[4]`(4x32=128bit) 是 126 个 bins 的存在位图。large 找的是“最小的足够大的非空bin”，位图帮你整段跳过空 bin，避免 126 次逐个遍历。

位图的位是 unsorted bin 遍历扫描统一归类到 large时置1的；在 bin 变空时不立刻清位，在 large bins 扫描时撞上空 bin 才**惰性清除**。

### 5. top chunk：arena堆顶内存的 “兜底蓄水池”
arena 通过 malloc_state.top 指针维护一个唯一不入 bin 的特殊大空闲块。
- 它解决的问题是：用大“兜底蓄水池” 实现 O(1) 切割的兜底分配，减少向内核发起系统调用 sysmalloc；同时 free 的 chunk 如果物理后继是 top，则直接合并，不进任何bin。

arena 初始化时 top 被设为一个 size 0 的占位块，第一次 malloc 走 `sysmalloc` 向内核要内存，这样 malloc 主路径里就不需要写“堆还没建立”的特殊判断。

## 小结一下：
堆内存初始时就是一块连续虚拟地址空间，由 top 指针代表整块空闲。随着 malloc 不断从 top 切割，堆内存被划分为一个个 chunk——已分配的 chunk 散落在用户手里，空闲的 chunk 通过 各种bins 的链表串起来管理，top 始终是堆顶那块还没被切割的剩余部分。


---

## 三、一次 malloc 的完整流程
```txt
malloc(size)
  ├── 1. 计算 chunk 大小 nb（对齐+头开销）
  ├── 2. tcache 无锁快路径（__libc_malloc 中）
  │       └── tcache_get(tc_idx) → 命中直接返回 ✓
  └── 3. 取 arena 锁后，进入 _int_malloc(av, nb)
          ├── 1. fastbins: nb≤max_fast且对应槽有块 → 从对应槽取（LIFO）顺手fill tcache 返回 ✓
          ├── 2. small bins: 精确匹配且bin非空 → 直接取（FIFO）顺手fill tcache 返回 ✓
          ├── .  last_remainder: small请求+够大 → 可切割消费返回 ✓
          ├── 3. unsorted bin 扫描: 精确匹配返回 or 归类到 fill tcache/small/large 继续
          ├── 4. large bins：若 have_fastchunks: malloc_consolidate 一次后重扫 unsorted bin。然后 best-fit 查找
          ├── 5. top chunk: 从堆顶切割返回 ✓
          │      └── top 不够再 malloc_consolidate 一次然后重扫 unsorted bin。
          └── 6. sysmalloc: 还是不够 → 向内核系统调用 brk()/mmap() 要内存
```

### sysmalloc：向内核要内存
- 主 arena + 大请求（mmap_threshold ≤ nb < mmap_max）：直接 mmap。
- 主 arena + 小请求（nb < mmap_threshold 默认128KB）：先试 brk 失败就 fallback mmap。
- 非主 arena：只用 mmap 分配新 heap segment，没有 brk
