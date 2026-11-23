---
title: env 环境配置
published: 2025-05-02
description: 环境配置教程备份
tags: [git]
category: git
draft: false
---

# 系统级配置
## Ubuntu
```sh
## ISO
# https://releases.ubuntu.com/
# https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/

## BIOS
# mokutil --sb-state # SecureBoot disabled

## Basic
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo nano /etc/apt/sources.list
# 替换为清华源。注意：请务必将配置中的 jammy 替换为自己系统的实际版本代号，例如20.04是focal，22.04是jammy，24.04是noble
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-backports main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ jammy-security main restricted universe multiverse

sudo apt update
sudo apt install -y fish
chsh -s $(which fish)
echo $SHELL

sudo timedatectl set-timezone Asia/Shanghai
date

sudo apt install -y vim git openssh-server htop tmux bat ripgrep fd-find fzf jp curl wget
git config --global user.name "aLinChe"
git config --global user.email "1129332011@qq.com"
git config --global core.editor vim
git config --global color.ui true
mkdir -p ~/.local/bin && ln -s /usr/bin/batcat ~/.local/bin/bat && ln -s /usr/bin/fdfind ~/.local/bin/fd

vim ~/.vimrc
:set mouse=a
:set nu
:set et
:set sw=4
:set sts=4
:set hlsearch

vim ~/.tmux.conf && tmux source-file ~/.tmux.conf
set -g mouse on
set -g prefix C-a
bind C-a send-prefix
bind r source-file ~/.tmux.conf \; display "Config Reloaded!"


sudo apt install python3 python3-pip -y
python -m pip install --upgrade pip
pip config set global.index-url https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple
pip3 config list


## Docker
# https://docs.docker.com/engine/install/ubuntu/
# https://docs.docker.com/desktop/setup/install/linux/ubuntu/
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done

# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl -y
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

sudo usermod -aG docker ${USER}
docker version

docker pull alinche/echo
docker images -a


## Nix
sh <(curl -L https://nixos.org/nix/install) --daemon
nix-channel --add https://github.com/nix-community/home-manager/archive/master.tar.gz home-manager
nix-channel --update
nix-shell '<home-manager>' -A install
vim ~/.config/home-manager/home.nix
#   nix = {
#     package = pkgs.nix;
#     settings.experimental-features = [ "nix-command" "flakes" ];
#     settings.access-tokens = "github.com=<your-github-access-token>";
#   };
#   programs = {
#     direnv = {
#       enable = true;
#       enableBashIntegration = true;
#       nix-direnv.enable = true;
#     };
#     fish.enable = true;
#     # bash.enable = true; # 使用 nix bash 管理
#   };
mv ~/.bashrc ~/.bashrc.backup
mv ~/.profile ~/.profile.backup

home-manager switch

nix store gc


## else
# disk
df -h /tmp
sudo vgdisplay
sudo lvdisplay
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv

lsblk
sudo fdisk /dev/sda
p -> d -> n -> w
sudo partprobe
sudo resize2fs /dev/sda2

# 挂载新硬盘
lsblk
sudo fdisk /dev/sdb
g -> n -> w
sudo mkfs.ext4 /dev/sdb1
sudo mkdir /data
sudo mount /dev/sdb1 /data
sudo blkid /dev/sdb1 # 记录UUID
sudo vim /etc/fstab  # UUID=<UUID>  /data  ext4  defaults  0  2
sudo mount -a # 测试自动挂载
sudo chown -R $USER:$USER /data
sudo tune2fs -m 1 /dev/sdb1 # 将保留块调整为1%
# move ~/.cache to HDD
for dir in conda nvidia huggingface modelscope llamafactory pip torch
    if test -d ~/.cache/$dir
        mkdir -p /data1/cache/$dir
        echo "正在搬运: $dir"
        rsync -avP ~/.cache/$dir/ /data1/cache/$dir/ && \
        rm -rf ~/.cache/$dir && \
        ln -s /data1/cache/$dir ~/.cache/$dir
    end
end
if test -d ~/anaconda3/pkgs
    echo "正在搬运: Anaconda pkgs"
    rsync -avP ~/anaconda3/pkgs/ /data1/cache/anaconda3/pkgs/ && \
    rm -rf ~/anaconda3/pkgs/ && \
    ln -s /data1/cache/anaconda3/pkgs ~/anaconda3/pkgs && \
    conda config --add pkgs_dirs /data1/cache/anaconda3/pkgs/
end

# hostname
sudo hostnamectl set-hostname aLinChe
# netplan
sudo vim /etc/netplan/50-cloud-init.yaml
# systemctl
systemctl --user list-unit-files --type=service --state=enabled


## Linux Kernal
make ARCH=x86_64 defconfig
make savedefconfig
cp defconfig .base-defconfig
diff -u .base-defconfig defconfig

make menuconfig
grep "=m" .config
grep "=y" .config

make savedefconfig
diff -u .base-defconfig defconfig

bear -- make -n
make ARCH=x86_64 compile_commands.json -j$(nproc) # x86_64
make -j$(nproc)
sudo make modules_install
sudo make install

make -j$(nproc) bzImage
cp arch/x86/boot/bzImage vmlinuz-x86_64
# if ARM aarch64: make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) # arch/arm64/boot/Image

# make menuconfig (linux v6.6)
General setup  --->
    Control Group support  --->  
      [*]   Memory controller
    Namespaces support  --->
      [*]   User namespace
Networking support  --->
    Networking options  --->
        <*>   IP: tunneling
        <*>   IP: Foo (IP protocols) over UDP
        [*]   MPTCP: Multipath TCP
        <*> 802.1d Ethernet Bridging
        [*]   IGMP/MLD snooping
        [*]   VLAN filtering
        <*> 802.1Q/802.1ad VLAN Support
Kernel hacking  ---> (可选项，开启调试功能后会增加编译时间和内核体积)
    Compile-time checks and compiler options  --->
        Debug information (Disable debug information)  --->
          # (X) Rely on the toolchain's implicit default DWARF version 
        [*]   Provide GDB scripts for kernel debugging
Device Drivers  --->
    Network device support  --->
        [*]   Network core driver support
        <*>     Virtual eXtensible Local Area Network (VXLAN)
        <*>     Universal TUN/TAP device driver support
        [*]   Ethernet driver support  --->
        -*-   PHY Device support and infrastructu  --->
        -*-   MDIO bus device drivers  --->
        # ​​USB有线网卡：
        <*>   USB Network Adapters  --->
        ​# ​无线网卡​​：
        [*]   Wireless LAN  --->
          <M>     Realtek 802.11n USB wireless chips support
        # 虚拟机网卡​​：
        <*>   VMware VMXNET3 ethernet driver
        <M>   Simulated networking device
        <M>   Failover driver
    Virtio drivers --->
      <*>   PCI driver for virtio devices 
      <*>   Virtio input driver
```


## Arch
```sh
https://archlinux.org/download/ # archinstall

systemctl stop reflector.service
vim /etc/pacman.d/mirrorlist
Server = http://mirrors.tuna.tsinghua.edu.cn/archlinux/$repo/os/$arch
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinux/$repo/os/$arch
Server = http://mirrors.hust.edu.cn/archlinux/$repo/os/$arch
Server = https://mirrors.hust.edu.cn/archlinux/$repo/os/$arch

pacman -Sy pacman-mirrorlist
cat /etc/pacman.d/mirrorlist.pacnew | grep China -A 42
cat /etc/pacman.d/mirrorlist.pacnew | grep China -A 42 > /etc/pacman.d/mirrorlist
vim /etc/pacman.d/mirrorlist

vim /etc/pacman.conf


fdisk /dev/sda # mnw
lsblk
mkfs.ext4 /dev/sda1
mount /dev/sda1 /mnt/

pacstrap -i /mnt base base-devel linux linux-firmware
genfstab -U -p /mnt > /mnt/etc/fstab
arch-chroot /mnt


echo ArchKK > /etc/hostname
pacman -S iw wpa_supplicant wireless_tools net-tools
pacman -S networkmanager
systemctl enable NetworkManager
pacman -S openssh
systemctl enable sshd
pacman -S dialog

ln -s -f /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
hwclock --systohc
date

vim /etc/locale.gen  # zh_CN.UTF-8
locale-gen
echo LANG=en_US.UTF-8 > /etc/locale.conf
cat /etc/locale.conf

useradd -m -G wheel -s /bin/bash kkArch
passwd kkArch
pacman -S fish
chsh -s /bin/fish kkArch

pacman -S grub
grub-install /dev/sda
grub-mkconfig -o /boot/grub/grub.cfg

exit
reboot
```


## NixOS
```sh
https://github.com/oeasy1412/nixos_config/
```

## Windows
```sh
## LTSC is all you need.
https://next.itellyou.cn/Original/
# winget install Yerong.OfficeToolPlus

## MAS
https://massgrave.dev/
irm https://get.activated.win | iex

## Office
https://www.officetool.plus/zh-cn/
irm https://officetool.plus | iex
# ospp/unlics /unkeys /inslicid MondoVolume /sethst kms.loli.best /setprt 1688 /act

## WSL2
“控制面板”->“程序”->“启用或关闭Windows功能”中勾选“适用于 Linux 的 Windows 子系统”和“虚拟机平台”
重启计算机。重启后，以管理员身份打开PowerShell：
wsl --set-default-version 2
通过 Microsoft Store 搜索"Ubuntu"点击"获取"进行安装
# 法2：wsl --list --online (wsl --install -d Ubuntu-22.04)

## WSL迁移到D盘
wsl -l -v
wsl --shutdown
wsl --export Arch D:\WSL2\Arch\arch.tar
wsl --unregister Arch
wsl --import D:\WSL2\Arch D:\WSL2\Arch\Arch.tar --version 2
del D:\WSL2\Arch\Arch.tar
Arch.exe config --default-user [your name]
# 同理 wsl --import Ubuntu-22.04 D:\WSL2\Ubuntu-22.04 D:\WSL2\Ubuntu-22.04\Ubun.tar --version 2

## disk 硬盘盒启动 + Ventoy安装系统
diskpart
list disk              # 确认新硬盘是磁盘1（根据容量931GB判断）
select disk 1          # 选中您的机械硬盘（⚠️绝对不要选错磁盘！）
clean                  # 删除所有分区（新硬盘可安全执行）
convert gpt            # 转换为GPT分区表（兼容大硬盘）
create partition primary # 创建主分区（默认占用全部空间）
format fs=ntfs quick   # 快速格式化为NTFS文件系统
assign letter=E        # 手动分配驱动器号为E（可替换为F,G等）
exit

## 查看开机自启服务
systemctl list-unit-files --type=service --state=enabled
systemctl list-unit-files --type=service | grep enabled

## clash for WSL
PS C:> Get-NetAdapter | Where-Object { $_.Name -like "vEthernet*" -or $_.DisplayName -like '*WSL*' } | Select-Object -ExpandProperty Name
PS C:> Remove-NetFirewallRule -DisplayName "WSL_Clash_Allow"
PS C:> New-NetFirewallRule -DisplayName "WSL_Clash_Allow" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 7897 -RemoteAddress 172.16.0.0/12 -InterfaceAlias "vEthernet (WSL)" -Profile Any
# P.S. 如果你需要用网线共享Clash给别人 # PS C:> New-NetFirewallRule -DisplayName "Ethernet_Clash_Allow" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 7897 -RemoteAddress 192.168.137.0/24 -InterfaceAlias "以太网 2" -Profile Any
PS C:> Get-NetFirewallRule | Where-Object { $_.DisplayName -like '*clash*' -or $_.DisplayName -like '*verge*' } | Format-Table DisplayName, Enabled, Direction, Action -AutoSize
PS C:> Get-NetFirewallRule | Where-Object { ($_.DisplayName -like 'verge-mihomo') -and $_.Direction -eq 'Inbound' -and $_.Action -eq 'Block' } | Remove-NetFirewallRule
PS C:> Get-NetFirewallRule | Where-Object { $_.DisplayName -like '*clash*' -or $_.DisplayName -like '*verge*' } | Format-Table DisplayName, Enabled, Direction, Action -AutoSize
# 在 WSL 中配置环境变量以使用 Windows 上的 Clash 代理
# set -g host_ip (ip route show | grep default | awk '{print $3}')
# set -g proxy_port 7897
# if nc -z -w 1 $host_ip $proxy_port > /dev/null 2>&1
#     set -gx http_proxy  "http://$host_ip:$proxy_port"
#     set -gx https_proxy "http://$host_ip:$proxy_port"
#     set -gx all_proxy   "socks5://$host_ip:$proxy_port"
#     #echo "Proxy set to $host_ip:$proxy_port"
# else
#     set -e http_proxy
#     set -e https_proxy
#     set -e all_proxy
# end

## 安装 scoop (如果是 LTSC)
https://scoop.sh/
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression

scoop bucket add extras
scoop install windows-terminal -g

## 安装 winget (如果是 LTSC)
# https://github.com/microsoft/winget-cli/releases

## 安装 Windows Terminal
https://github.com/microsoft/terminal/releases
# winget install --id=Microsoft.WindowsTerminal -e


## CMD 安装 clink
winget install clink
clink set autosuggest.inline true

## 安装 vim
winget install Vim.Vim  # 配置文件在 _vimrc
```



# 软件级配置
## Conda
```sh
## python
https://www.python.org/downloads/ # Windows
## conda
## 安装
curl -O https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/Anaconda3-2025.06-1-Linux-x86_64.sh
chmod +x Anaconda3-2025.06-1-Linux-x86_64.sh
bash ./Anaconda3-2025.06-1-Linux-x86_64.sh

conda info --envs
conda deactivate
conda config --set auto_activate_base false
## d2l
conda create -n d2l-env python=3.11
conda activate d2l-env
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/pytorch/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
pip install jupyter torch torchvision
pip install d2l
conda install ipykernel
python -m ipykernel install --user --name d2l-env --display-name "d2l"
# rm
conda remove --name d2l-env --all
conda env list
# ​​导出环境配置​​
conda activate d2l-env
conda env export > d2l-env.yml
# 复用
# conda env create -f d2l-env.yaml --name new_torch_env
conda env create -n NewProject --file d2l-env.yml
conda activate NewProject
conda config --show
conda env list

## ROCm
https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/ # 鸡哥无界14X（
conda create -n ROCm python=3.11
conda activate ROCm
# pip install torch==2.7.1 torchvision==0.22.1 torchaudio==2.7.1 --index-url https://download.pytorch.org/whl/rocm6.3
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
# pip show torch | grep -E 'Location|Version'
pip install jupyter d2l
conda install ipykernel
python -m ipykernel install --user --name ROCm --display-name "ROCm"

## jupyter
jupyter kernelspec list
jupyter nbconvert --to script a.ipynb # html markdown pdf
jupyter notebook list
jupyter notebook --ip=0.0.0.0 --port=8888 --allow-root
```


## CUDA
```sh
## nvidia 驱动
ubuntu-drivers devices
# 安装推荐驱动（或手动指定版本）
sudo ubuntu-drivers autoinstall
sudo reboot
nvidia-smi

https://developer.nvidia.com/cuda-downloads/ # is all you need
## PATH
sudo ln -s /usr/local/cuda-12.2 /usr/local/cuda
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
export PATH="$HOME/anaconda3/bin:$PATH"

## 重装
# 清理旧驱动
sudo apt purge '^nvidia-.*' && sudo apt autoremove
# 安装推荐版本（如575 => cuda12.9）
sudo apt install nvidia-driver-575
# 禁用 Nouveau 驱动
echo "blacklist nouveau" | sudo tee /etc/modprobe.d/blacklist-nouveau.conf
sudo update-initramfs -u
sudo reboot

sudo nvidia-smi -pm 1
nvidia-smi
watch -n 1 nvidia-smi

## e.g. GTX1060 特化版本
# 安装 535 驱动
sudo apt install -y nvidia-driver-535
# 重建内核模块
sudo dpkg-reconfigure nvidia-dkms-535
sudo update-initramfs -u
# 添加 CUDA 12.2 官方仓库
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-ubuntu2204.pin
sudo mv cuda-ubuntu2204.pin /etc/apt/preferences.d/cuda-repository-pin-600
# 下载并安装CUDA 12.2的本地仓库包
wget https://developer.download.nvidia.com/compute/cuda/12.2.0/local_installers/cuda-repo-ubuntu2204-12-2-local_12.2.0-535.54.03-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu2204-12-2-local_12.2.0-535.54.03-1_amd64.deb
# 将密钥环复制到正确位置
sudo cp /var/cuda-repo-ubuntu2204-12-2-local/cuda-*-keyring.gpg /usr/share/keyrings/
sudo apt update
# 安装CUDA 12.2工具包（不包含驱动，因为已单独安装）
sudo apt install -y cuda-toolkit-12-2

sudo ln -s /usr/local/cuda-12.2 /usr/local/cuda

conda install -c nvidia cudnn cudatoolkit=12.2
```


## tailscale
```sh
https://tailscale.com/
## 安装Tailscale
### Linux
curl -fsSL https://tailscale.com/install.sh | sh
### Windows
https://mirrors.scutosc.cn/repository/tailscale/stable/tailscale-setup-latest.exe
### MacOS
https://mirrors.scutosc.cn/repository/tailscale/stable/Tailscale-latest-macos.pkg
### Andriod
release: https://github.com/tailscale/tailscale-android/releases/
you can also accelerate your download here: https://hub.samuka007.com/tailscale/tailscale-android/releases （x

## 如何使用
### Linux
# 将返回的链接COPY到浏览器打开，在浏览器登录验证
sudo tailscale up
# 打开开机自启
sudo systemctl enable tailscaled
### Windows
- Windows点击右下角的 `∧` ，点击 `Log in`
### MacOS
- 副歌v我50（x
### Andriod
- 直接打开登录

# 查看组网情况
tailscale status
# IP  Name  User  OS status

# More 
tailscale status --json
tailscale set
tailscale configure
tailscale file
scp A B # from A to B
tailscale ip
tailscale netcheck
tailscale configure

## handscale 
sudo apt install iproute2
wget https://github.com/juanfont/headscale/releases/download/v0.26.0/headscale_0.26.0_linux_amd64.deb
sudo dpkg -i headscale_0.26.0_linux_amd64.deb

sudo headscale users create kkubun
# 生成预授权密钥
sudo headscale preauthkeys create --reusable -e 180d -u <用户ID>
sudo headscale preauthkeys ls -u kkubun
# 为整个组织创建密钥
headscale preauthkeys create -u 0 -e 180d -r -o

sudo headscale nodes ls
sudo headscale nodes list-routes
sudo headscale users ls


tailscale up --login-server=http://<headscale-server>:8080 --authkey <key>

## 流量出口
## server 
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p  # 立即生效
# iptables 
sudo iptables -A FORWARD -i tailscale0 -j ACCEPT
sudo iptables -A FORWARD -o tailscale0 -m state --state RELATED,ESTABLISHED -j ACCEPT
# 添加流量伪装规则（替换 youreth0 为实际外网网卡名）
sudo iptables -t nat -A POSTROUTING -o youreth0 -j MASQUERADE
# 保存规则（若使用 netfilter-persistent）
sudo netfilter-persistent save

echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf

sudo tailscale up --accept-routes --advertise-routes=192.168.1.0/24 --advertise-exit-node
# sudo tailscale up --accept-dns=true --accept-routes=true --login-server=https://yourheadscale.com --advertise-routes=192.168.1.0/24 --advertise-exit-node

![Tailscale 管理后台](https://login.tailscale.com/admin/machines) ​Edit route settings​ -> ​​Use as exit node​​
# ip route show default 
# 停止宣告出口节点​
sudo tailscale up --advertise-exit-node=false

## client 
sudo tailscale up --exit-node=<节点IP或主机名> --exit-node-allow-lan-access
# 清除出口节点配置
sudo tailscale up --exit-node=""


## tailscale 多开
sudo mkdir -p /var/lib/tailscale-mylab # 实例的专用目录
sudo mkdir -p /run/tailscale-mylab     # socket目录
# 开机自启
sudo vim /etc/systemd/system/tailscaled-mylab.service
[Unit]
Description=Tailscale Lab Instance
After=network.target

[Service]
Type=simple
ExecStart=/usr/sbin/tailscaled \
    --statedir=/var/lib/tailscale-mylab \
    --socket=/run/tailscale-mylab/tailscaled.sock \
    --tun=tailscale-mylab \
    --port=41642
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
# 启用服务
sudo systemctl enable --now tailscaled-mylab.service
# 临时启动（不使用 systemd）
# sudo tailscaled \
#   --statedir=/var/lib/tailscale-mylab \
#   --socket=/run/tailscale-mylab/tailscaled.sock \
#   --tun=tailscale-mylab \
#   --port=41642 &

# 绝对不能双接收路由 (--accept-routes=true) 否则内核路由表会被多个tailscale实例疯狂地互相覆盖，导致网络中断。DNS同理。
sudo tailscale --socket=/run/tailscale-mylab/tailscaled.sock up \
  --accept-dns=false \
  --accept-routes=false \
  --advertise-routes=192.168.1.0/24 \
  --advertise-exit-node

sudo tailscale --socket=/run/tailscale-mylab/tailscaled.sock status # 查看网络状态
```
```json
// tailscale ACLs
{
	// ============ 1. 定义用户组 ============
	"groups": {
		"group:infra":      ["oeasy1412@github"],
		"group:developers": [],
		"group:support":    [],
	},

	// ============ 2. 定义标签及所有者 ============
	"tagOwners": {
		"tag:prod-servers":     ["group:infra"],
		"tag:dev-servers":      ["group:infra"],
		"tag:public-resources": ["group:infra"],
		"tag:exit-node":        ["group:infra"],
		"tag:user-devices":     ["autogroup:admin"],
	},

	// ============ 主机别名 ============
	"hosts": {
		"corp-network": "192.168.199.0/24",
	},

	// ============ 3. 核心访问规则 ============
	"acls": [
		// ---- 基础访问规则 ----
		// 禁止所有流量（覆盖默认allow-all）
		// { "action": "deny", "src": ["*"], "dst": ["*:*"] },
		// 允许用户访问自己的设备
		{
			"action": "accept",
			"src":    ["autogroup:member"], // 所有已认证成员
			"dst":    ["autogroup:self:*"],
		},

		// ---- 生产环境访问 ----
		// 基础设施团队可访问所有生产服务器
		{
			"action": "accept",
			"src":    ["group:infra"],
			"dst":    ["tag:prod-servers:*"],
			// "srcPosture": ["posture:secure-access"],
		},
		// 支持团队只能访问特定端口
		{
			"action": "accept",
			"src":    ["group:support"],
			"dst": [
				"tag:prod-servers:22",
				"tag:prod-servers:80",
				"tag:prod-servers:443",
				"tag:prod-servers:8080",
			],
		},

		// ---- 开发环境访问 ----
		// 开发者访问开发服务器
		{
			"action": "accept",
			"src":    ["group:developers"],
			"dst":    ["tag:dev-servers:*"],
		},

		// ==== 公共资源访问 ====
		// 允许访问公共资源
		{
			"action": "accept",
			// "src":    ["*"],
			"src": ["autogroup:member"],
			"dst": ["tag:public-resources:*"],
		},

		// ==== 出口节点规则 ====
		{
			"action": "accept",
			"src":    ["group:infra"],
			"dst":    ["tag:exit-node:*"],
		},
		// 允许 infra 组的成员使用出口节点访问互联网
		{
			"action": "accept",
			"src":    ["group:infra"],
			"dst":    ["autogroup:internet:*"],
		},
		// 允许 infra 组的成员访问公司子网
		{
			"action": "accept",
			"src":    ["group:infra"],
			"dst":    ["corp-network:*"],
		},
	],

	// ============ 自动审批设置 ============
	"autoApprovers": {
		"exitNode": ["group:infra", "tag:exit-node"],
		"routes": {
			"192.168.199.0/24": ["group:infra"],
		},
	},

	// ============ 安全要求 ============
	// "postures": {
	// 	"posture:secure-access": [
	// 		"node:tsAutoUpdate",                   // 必须开启自动更新
	// 		"node:tsReleaseTrack == 'stable'", // 必须使用稳定版本
	// 		"node:os != 'windows'",                // 禁止从Windows设备访问
	// 		"node:hasSSHKeys == true"              // 必须配置SSH密钥
	// 	],
	// },

	// ============ 4. SSH访问控制 ============
	"ssh": [
		// 管理员可SSH到所有设备
		{
			"action": "accept",
			"src":    ["group:infra"],
			"dst": [
				"tag:prod-servers",
				"tag:dev-servers",
				"tag:public-resources",
				"tag:exit-node",
			],
			"users": ["root", "autogroup:nonroot"],
		},

		// 开发者只能SSH到开发服务器
		{
			"action": "check",
			"src":    ["group:developers"],
			"dst":    ["tag:dev-servers"],
			"users":  ["autogroup:nonroot"],
		},
	],

	// ============ 5. 规则测试 ============
	"tests": [
		// 验证管理员访问权限
		{
			"src":    "oeasy1412@github",
			"accept": ["tag:prod-servers:22"],
			"deny":   ["tag:dev-servers:22"],
		},
	],
}
```


## npm && pnpm
```sh
## Windows: https://nodejs.org/zh-cn
## Linux:   curl -o- https://fnm.vercel.app/install | bash && fnm install 24
# 安装 nodejs 后，打开命令行工具，输入以下命令验证安装是否成功：
node -v && npm -v 
# 全局包的安装位置
npm root -g
# 全局包的安装位置前缀路径
npm config get prefix
# npm 缓存目录
npm config get cache

# 修改全局包安装位置和缓存目录（以 D 盘为例）
npm config set prefix "D:\nodejs\node_global"
npm config set cache "D:\nodejs\node_cache"

# 查看当前 npm 使用的 registry 镜像源
npm config get registry # npm config set registry https://registry.npmmirror.com 或 https://mirrors.tuna.tsinghua.edu.cn/npm/


# 安装 pnpm
npm install -g pnpm
# pnpm 的 store 目录
pnpm store path
pnpm config get global-dir
pnpm config set store-dir "D:\pnpm\store"
pnpm config set global-dir "D:\pnpm\global"
pnpm config set cache-dir "D:\pnpm\cache"
pnpm config set state-dir "D:\pnpm\state"
# 查看当前 pnpm 使用的 registry 镜像源
pnpm config get registry

# 清理 npm 和 pnpm 未引用的包
npm cache verify # npm cache clean --force
pnpm store prune

# 查看 npm 安装了哪些东西
npm ls -g 
```


## Claude Code
```sh
node -v && npm -v # 如果考虑用fnm: curl -fsSL https://fnm.vercel.app/install | bash
npm install -g @anthropic-ai/claude-code
npm install -g @musistudio/claude-code-router

vim ~/.config/fish/config.fish
function gptcc
    env ANTHROPIC_BASE_URL=https://model.imkk.us \
        ANTHROPIC_AUTH_TOKEN="sk-你的中转key" \
        claude $argv
end

## /plugin
# "enabledPlugins": {
#   "pr-review-toolkit@claude-plugins-official": true,
#   "context7@claude-plugins-official": true,
#   "skill-creator@claude-plugins-official": true,
#   "rust-analyzer-lsp@claude-plugins-official": true,
#   "gopls-lsp@claude-plugins-official": true,
#   "frontend-design@claude-plugins-official": true
# }

## ccr(claude-code-router)配置切换
function ccrc
    cp ~/.claude-code-router/config-base.json ~/.claude-code-router/config.json
    and ccr code
end

function ccr-free
    cp ~/.claude-code-router/config-free.json ~/.claude-code-router/config.json
    and ccr code
end
# alias ccr-free='cp ~/.claude-code-router/config-free.json ~/.claude-code-router/config.json && ccr code'

gptcc ---dangerously-skip-permissions 
ccr stop && ccr start 
ccr-free 

## 配置ccr: ~/.claude-code-router/config.json
vim ~/.claude-code-router/config-free.json 
{
  "LOG": true,
  "LOG_LEVEL": "info",
  "PORT": 3456,
  "Providers": [
    {
      "name": "zhipu",
      "api_base_url": "https://open.bigmodel.cn/api/paas/v4/chat/completions",
      "api_key": "", 
      "models": [
        "glm-4.6v-flash",
        "glm-4.5-flash",
        "glm-4.1v-thinking-flash",
        "glm-4-flash"
      ],
      "transformer": "openai"
    }
  ],
  "StatusLine": {
    "enabled": true,
    "currentStyle": "default",
    "default": {
      "modules": [
        {
          "type": "workDir",
          "icon": "",
          "text": "{{workDirName}}",
          "color": "#66CCFF"
        },
        {
          "type": "gitBranch",
          "icon": "🌿",
          "text": "({{gitBranch}})",
          "color": "bright_green"
        },
        {
          "type": "model",
          "icon": "",
          "text": "{{model}}",
          "color": "#00FFCC"
        },
        {
          "type": "usage",
          "icon": "📊",
          "text": "{{inputTokens}} → {{outputTokens}}",
          "color": "#EE0000",
          "background": ""
        }
      ]
    },
    "powerline": {
      "modules": [
        {
          "type": "workDir",
          "icon": "󰉋",
          "text": "{{workDirName}}",
          "color": "bright_blue"
        },
        {
          "type": "gitBranch",
          "icon": "🌿",
          "text": "{{gitBranch}}",
          "color": "bright_green"
        },
        {
          "type": "model",
          "icon": "🤖",
          "text": "{{model}}",
          "color": "bright_yellow"
        },
        {
          "type": "usage",
          "icon": "📊",
          "text": "{{inputTokens}} → {{outputTokens}}",
          "color": "bright_magenta"
        }
      ]
    }
  },
  "Router": {
    "default": "zhipu,glm-4.5-flash",
    "think": "zhipu,glm-4.1v-thinking-flash", 
    "background": "zhipu,glm-4-flash",
    "longContext": "zhipu,glm-4.5-flash",
    "longContextThreshold": 128000,
    "webSearch": "zhipu,glm-4.6v-flash"
  }
}
```
```sh
# Windows
npm install -g @anthropic-ai/claude-code

# cc.bat
@echo off
set ANTHROPIC_BASE_URL=
set ANTHROPIC_AUTH_TOKEN=
claude --allow-dangerously-skip-permissions %*
```


## Codex
```sh
https://www.bilibili.com/video/BV1wm4UzfEbr/

## ~/.codex/config.toml
model_provider = "imkk"
model = "gpt-5.3-codex"  # gpt-5.4
review_model = "gpt-5.3-codex"
model_reasoning_effort = "high"
plan_mode_reasoning_effort = "high"
preferred_auth_method = "apikey"
network_access = "enabled"
approvals_reviewer = "user"
windows_wsl_setup_acknowledged = true
disable_response_storage = true
# model_context_window = 1000000
# model_auto_compact_token_limit = 900000

[model_providers.imkk]
name = "IMKK"
base_url = "https://model.imkk.us/v1"
wire_api = "responses"
env_key = "IMKK_API_TOKEN" # set -Ux IMKK_API_TOKEN "sk-你的中转key"
query_params = {}
stream_idle_timeout_ms = 100000

# [model_providers.modelscope]
# name = "modelscope"
# base_url = "https://api-inference.modelscope.cn/v1"
# env_key = "MODELSCOPE_API_KEY"

[features]
skills = true
multi_agent = true
prevent_idle_sleep = true

[projects."/home/username/DragonOS"]
trust_level = "trusted"

[projects."/home/username/linux6.6"]
trust_level = "untrusted"

[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]

[mcp_servers.chrome-mcp]
command = "npx"
args = ["-y", "mcp-remote", "http://127.0.0.1:12306/mcp"]

## UI skills
# npm install -g uipro-cli
# uipro init --ai codex
## spec-kit (https://github.com/github/spec-kit)
# uv tool install specify-cli --force --from git+https://github.com/github/spec-kit.git
# specify init <NAME> 
# 使用步骤：（从 /constitution -> /implement ）
# / constitution specify clarify plan tasks analyze implement 
```

## OpenCode
```sh
curl -fsSL https://opencode.ai/install | bash
# npm install -g opencode-ai
## ~/.config/opencode/config.json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "litellm/kimi-k2.6-code-preview",
  "provider": {
    "litellm": {
      "options": {
        "baseURL": "",
        "apiKey": "sk-"
      },
      "models": {
        "kimi-k2.6-code-preview": {
          "name": "Kimi K2.6",
          "limit": {
            "context": 262144,
            "output": 98304
          },
          "modalities": {
            "input": ["text", "image"],
            "output": ["text"]
          }
        }
      }
    }
  }
}

## ~/.config/opencode/opencode.json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": [
    "oh-my-openagent@latest",
    "superpowers@git+https://github.com/obra/superpowers.git"
  ]
}

## omo: https://github.com/code-yeongyu/oh-my-openagent
Install and configure oh-my-opencode by following the instructions here:
https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/refs/heads/dev/docs/guide/installation.md
## ~/.config/opencode/oh-my-openagent.json
{
  "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/oh-my-opencode.schema.json",
  "agents": {
    "sisyphus-junior": { # 主调度器
      "model": "zhipuai-coding-plan/glm-5.1",
      "fallback_models": [
        "litellm/kimi-k2.6-code-preview",
        "my-gpt/gpt-5.3-codex"
      ]
    },
    "prometheus": {}, # Planer
    "atlas": {},      # 执行 Plan
    "oracle": {},     # deep thinker (subagent)
    "hephaestus": {}, # deep worker
    "momus": {},      # 无情审查员 (subagent)
    "metis": {},      # 差距分析器 (subagent)
    "librarian": {},  # 多仓库分析师 (subagent)
    "explore": {},    # 快速代码库探索者 (subagent)
    "multimodal-looker": {} # 多模态 (subagent)
  },
  "categories": { # 内置任务类别
    "visual-engineering": {} # 前端
    "ultrabrain": {} # 深度逻辑推理或关键决策
    "deep": {}       # 深度
    "artistry": {}   # 艺术性任务或创意
    "quick": {}      # 快速简单问题
    "unspecified-low": {}
    "unspecified-high": {}
    "writing": {}    # 文档 writer
  }
}

## superpowers: 
/brainstormin
/writing-plans 
/test-driven-development 
/execute-plans


## webui serve
opencode serve --hostname 0.0.0.0 --port 4096 # --mdns --mdns-domain myopencode
```


## omp
```sh
# https://github.com/can1357/oh-my-pi
# curl -fsSL https://bun.sh/install | bash
bun install -g @oh-my-pi/pi-coding-agent
omp install git:github.com/obra/superpowers
# Windows
# irm https://omp.sh/install.ps1 | ie
```


## zellij
```sh
## scoop (可选，一个Windows工具链)
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression

scoop bucket rm main
scoop bucket add main https://mirror.nju.edu.cn/git/scoop-main.git
scoop bucket add extras https://mirror.nju.edu.cn/git/scoop-extras.git

## zellij 安装
# https://github.com/zellij-org/zellij
# https://zellij.dev/                     # 二进制安装(Windows推荐)
# cargo install --locked zellij           # cargo 安装
# sudo snap install zellij --classic      # linux 安装
winget install -e --id arndawg.zellij-windows

## （可选）lazygit 安装
# https://github.com/jesseduffield/lazygit
sudo apt install lazygit                  # linux 安装
scoop install lazygit

## yazi 安装
# https://github.com/sxyazi/yazi
# 文档 https://yazi-rs.github.io/docs/quick-start/#shell-wrapper # 好用！
# cargo install --locked yazi-fm yazi-cli # cargo 安装
# sudo snap install yazi --classic        # linux 安装
scoop install file nerd-fonts ffmpeg 7zip jq poppler fd ripgrep fzf zoxide resvg imagemagick # 工具
scoop install yazi   # winget install sxyazi.yazi

## zoxide 安装
# https://github.com/ajeetdsouza/zoxide
# cargo install --locked zoxide           # cargo 安装
scoop install zoxide # winget install ajeetdsouza.zoxide
# 配置 shell 集成
# -- PowerShell
# notepad $PROFILE # New-Item -Path $PROFILE -Type File -Force
# Invoke-Expression (& { (zoxide init powershell | Out-String) })

## Linux 特化命令
sudo snap install zellij yazi --classic
# https://github.com/junegunn/fzf # fzf 更新
# cargo install --locked zoxide
## Windows 特化脚本
# - y.cmd
# @echo off
# setlocal enabledelayedexpansion
# chcp 65001 >nul
# set "TMPFILE=%TEMP%\yazi-cwd-%RANDOM%.txt"
# yazi.exe %* --cwd-file="%TMPFILE%"
# if not exist "%TMPFILE%" exit /b 1
# set "TARGET="
# for /f "usebackq delims=" %%i in ("%TMPFILE%") do set "TARGET=%%i"
# del "%TMPFILE%" 2>nul
# if defined TARGET (
#     if exist "%TARGET%\" (
#         echo cd /d "%TARGET%"
#         exit /b 0
#     )
# )
# exit /b 1

## zellij 配置
vim ~/.config/zellij/config.kdl
## fish 配置
# if status is-interactive
#      if not set -q ZELLIJ; and not set -q SSH_TTY; and not set -q SSH_CLIENT
#         if zellij ls 2>/dev/null | grep -q 'log'
#             zellij a log
#         else
#             zellij --layout ronly
#         end
#     end
# end
```



## Kilo Code with VSCode in Windows
```sh
# Kilo Code
```


## Cline with VSCode in Windows
```json
{
  "mcpServers": {
    "context7": {
      "command": "npx.cmd",
      "args": [
        "-y",
        "@upstash/context7-mcp"
      ],
      "disabled": false,
      "autoApprove": []
    },
    "filesystem": {
      "command": "npx.cmd",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem"
      ],
      "disabled": false,
      "autoApprove": []
    },
    "chrome-mcp-stdio": { # npm install -g mcp-chrome-bridge
      "type": "stdio",
      "command": "npx",
      "args": [
        "node", # https://github.com/hangwin/mcp-chrome/releases
        "D:/nodejs/node_global/node_modules/mcp-chrome-bridge/dist/mcp/mcp-server-stdio.js"
      ]
    },
    "chrome-devtools": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest", # https://github.com/ChromeDevTools/chrome-devtools-mcp
        "--autoConnect"
      ]
    },
    "excel": {
      "command": "cmd",
      "args": [
        "/c",
        "uvx",
        "excel-mcp-server",
        "stdio"
      ],
      "disabled": false,
      "autoApprove": []
    },
	// STDIO
    "alinche_math": {
      "timeout": 60,
      "type": "stdio",
      "command": "D:\\VScode\\PyPI\\my-MCP\\alinche_math\\.venv\\Scripts\\python.exe",
      "args": [
        "main.py",
        "stdio"
      ],
      "disabled": false,
      "autoApprove": [],
      "cwd": "D:\\VScode\\PyPI\\my-MCP\\alinche_math"
    }
	// SSE
    "alinche_math": {
      "url": "http://localhost:8000/sse",
      "disabled": false,
      "autoApprove": []
    },
	// streamable HTTP
    "alinche_math": {
      "url": "http://localhost:8000/mcp",
      "disabled": false,
      "autoApprove": []
    },
	// PyPI 个人发布的pip包程序
    "alinche-math-mcp-server": {
      "autoApprove": [],
      "disabled": false,
      "timeout": 10,
      "type": "stdio",
      "command": "cmd",
      "args": [
        "/c",
        "uvx",
        "alinche-math-mcp-server",
        "stdio"
      ]
    }
  }
}
```


## Obsidian
```sh
https://www.bilibili.com/video/BV1fZCyBYEuT/
```


## Sunshine & Moonlight
```sh
https://github.com/LizardByte/Sunshine/
https://github.com/moonlight-stream/

https://github.com/Axixi2233/moonlight-android/ # 阿西西安卓端修改版
```


## Termux
```sh
# 用 Android 的原生内核跑的一个普通程序应用沙箱，并没有起额外的沙箱
https://github.com/termux/termux-app/
https://github.com/termux/termux-api/

getprop ro.product.model # 显示手机型号
getprop ro.product.cpu.abi # arm64-v8a
getprop ro.build.version.release # 显示Android版本号
getprop ro.board.platform # 显示手机芯片平台
getprop | grep product
uname -a # Linux localhost 4.9.148 #1 SMP PREEMPT Wed May 10 16:58:39 CST 2023 aarch64 Android

pwd  # /data/data/com.termux/files/home

vim $PREFIX/etc/apt/sources.list # 自带nano
deb https://mirrors.tuna.tsinghua.edu.cn/termux/apt/termux-main stable main
# termux-change-repo # 使用Termux提供的交互式工具更换镜像源
# pkg install tsinghua.sources
# pkg install ustc.sources

pkg update && pkg upgrade
pkg install vim openssh termux-services -y
# pkg install git htop jq zellij clang termux-api (可选)

whoami
passwd  # vim ~/.ssh/authorized_keys
ifconfig
sshd
# ssh 安卓用户名@IP -p 8022
sv-enable ssh-agent
sv-enable sshd # sv status sshd
vim $PREFIX/etc/termux-login.sh
if tty -s; then
    if pgrep -x "sshd" > /dev/null; then
        echo "sshd is already running."
    else
        sshd
        echo "Started sshd."
    fi
    termux-wake-lock # 阻止手机休眠时CPU和网络被挂起
    echo "Welcome Termux!"
fi

vim $PREFIX/etc/ssh/sshd_config
ClientAliveInterval 60
ClientAliveCountMax 3

# scp 传输文件
scp ./main.cpp myHand:~/cpp
# 在您的电脑上创建或编辑SSH客户端配置文件
Host myHand
  HostName 192.168.1.100 # 请替换为您手机的实际局域网IP
  Port 8022
  User u0_a118 # 请替换为Termux中`whoami`命令返回的用户名
  ServerAliveInterval 60
  ServerAliveCountMax 3
  IdentityFile C:\Users\Name\.ssh\myHand_id_rsa # 使用密钥认证(推荐) # ssh-keygen -t rsa -b 4096 -C ""

# 保活
# 手机管家->应用启动管理->Termux->允许自启动、允许后台运行
# 设置->电池优化->Termux->不允许优化
# 后台多任务界面“加锁”
# 可以使用 Shizuku 实现 adb shell 提权
## HWJKM-H:/ $ getprop ro.serialno # 可看SN号

termux-setup-storage  # 允许访问手机的存储空间

termux-vibrate         # 震动
termux-torch on  # off # 手电筒
termux-notification -t "标题" -c "内容" --id mytask --button1 "播报" --button1-action "termux-tts-speak '你好'" --button2 "忽略" --button2-action "termux-notification-remove mytask"

termux-open-url https://blog.alinche666.dpdns.org/archive/ # 打开网址（需要Termux在前台）

termux-tts-speak "你好，电量已满"  # 文字转语音播报 # termux-tts-engines

termux-media-player play "storage/shared/Music/a.mp3"
termux-media-player stop

termux-camera-info  # 查看摄像头信息
termux-camera-photo storage/shared/a.jpg

termux-microphone-record -f storage/shared/a.m4a -l 0  # 录音

termux-battery-status

termux-wifi-connectioninfo

ls storage/shared/Android/data/
am start com.tencent.mobileqq/.activity.SplashActivity

# 下面是 Shizuku 提权 相关操作
# rish -c htop
readelf -d /data/data/com.termux/files/usr/bin/htop | grep NEEDED

mkdir -p /sdcard/htop/terminfo/x/
export TERMUX_USR="/data/data/com.termux/files/usr"
cp $TERMUX_USR/bin/htop /sdcard/htop/
cp $TERMUX_USR/lib/libandroid-support.so /sdcard/htop/
cp $TERMUX_USR/lib/libncursesw.so.6 /sdcard/htop/
cp $TERMUX_USR/share/terminfo/x/xterm-256color /sdcard/htop/terminfo/x/

vim ~/super-htop.sh # && chmod +x ~/super-htop.sh
#!/bin/bash
LOCAL_TMP="/data/local/tmp"
echo "[*] 正在检查 Shizuku 状态..."
if ! ~/Termux/rish -c "id" >/dev/null 2>&1; then
    echo "[!] 错误: Shizuku 未启动或未授权！请先打开 Shizuku App 启动服务。"
    exit 1
fi
echo "[*] 正在同步 htop 环境到系统目录..."
~/Termux/rish -c "cp -rf /sdcard/htop/. $LOCAL_TMP && chmod 777 $LOCAL_TMP/htop"
echo "[*] 启动提权版 htop..."
~/Termux/rish -c "
    export HOME=$LOCAL_TMP;
    export LD_LIBRARY_PATH=$LOCAL_TMP &&
    export TERMINFO=$LOCAL_TMP/terminfo &&
    $LOCAL_TMP/htop
"
```


## 图吧工具箱
```sh
https://tbtool.dawnstd.cn/
```

## MinGW-w64
```sh
https://winlibs.com/
```

## speedtest
```sh
# 通过 Ookla 官方脚本添加源
curl -s https://packagecloud.io/install/repositories/ookla/speedtest-cli/script.deb.sh | sudo bash
sudo apt install speedtest -y

nmcli connection show
cat /proc/net/wireless
sudo nmcli connection up "Wifi名称SSID"
```

## Incus
```sh

```
### Incus Windows
```sh
nix-shell -p rsync

WIN_ISO=/home/username/ISO/zh-cn_windows_11_enterprise_ltsc_2024_x64_dvd_cff9cd2d.iso
VIRTIO_ISO=/home/username/ISO/virtio-win.iso

incus init win11-rdp --empty --vm
incus config set win11-rdp limits.cpu=8 limits.memory=16GiB
incus config device override win11-rdp root size=80GiB io.bus=nvme

incus config device add win11-rdp tpm tpm path=/dev/tpm0

incus config set win11-rdp security.secureboot=false
incus config device add win11-rdp win-iso disk source="$WIN_ISO" io.bus=usb boot.priority=10 readonly=true
incus config device add win11-rdp virtio-iso disk source="$VIRTIO_ISO" io.bus=usb readonly=true

incus start win11-rdp --console  # 狂按  Enter 从 USB 设备（Windows ISO）启动

# 正常断网安装Windows
start D:\  # 找到并双击运行 virtio-win-guest-tools.exe 安装驱动

## RDP
Set-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "远程桌面"  # 防火墙放行
# Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
netstat -an | findstr 3389

VMIP=$(incus list win11-rdp --format csv -c 4 | cut -d' ' -f1)
incus config device override win11-rdp eth0 ipv4.address=VMIP
incus config device add win11-rdp rdp proxy \
  listen=tcp:HOSTIP:3389 \
  connect=tcp:VMIP:3389 \
  nat=true

## SSH
Add-WindowsCapability -Online -Name OpenSSH.Server
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

net user usernamessh password /add

# 清理
incus config device remove win11-rdp win-iso
incus config device remove win11-rdp virtio-iso
```



## OpenVPN
```sh
### 新方案：https://github.com/angristan/openvpn-install

### 旧方案：手动配置
# sudo apt update && sudo apt upgrade -y
sudo apt install openvpn easy-rsa -y
mkdir ~/openvpn-ca
cd ~/openvpn-ca
vim vars
set_var EASYRSA_REQ_COUNTRY    "CN"
set_var EASYRSA_REQ_PROVINCE   "Beijing"
set_var EASYRSA_REQ_CITY       "Beijing"
set_var EASYRSA_REQ_ORG        "MyVPN"
set_var EASYRSA_REQ_EMAIL      "admin@myvpn.com"
set_var EASYRSA_REQ_OU         "MyVPN CA"
set_var EASYRSA_KEY_SIZE       4096
set_var EASYRSA_CA_EXPIRE      3650
set_var EASYRSA_CERT_EXPIRE    1080

sudo ln -s /usr/share/easy-rsa/easyrsa ./easyrsa
./easyrsa init-pki
./easyrsa build-ca nopass # openvpn-CA
## 生成服务器证书和密钥
./easyrsa gen-req server nopass # 这里假设你的name=openvpn-server
./easyrsa sign-req server server
./easyrsa gen-dh # 等待
openvpn --genkey secret pki/ta.key

## ​创建客户端证书请求和密钥
./easyrsa gen-req client1 nopass
./easyrsa sign-req client client1

sudo mkdir /etc/openvpn/server
sudo cp ./pki/ca.crt /etc/openvpn/server/
sudo cp ./pki/issued/server.crt /etc/openvpn/server/
sudo cp ./pki/private/server.key /etc/openvpn/server/
sudo cp ./pki/dh.pem /etc/openvpn/server/
sudo cp ./pki/ta.key /etc/openvpn/server/

sudo vim /etc/openvpn/server/server.conf
## --- 修改server.conf ---
port 1194
proto tcp-server
proto tcp6-server
dev tun

# 证书路径
ca /etc/openvpn/server/ca.crt
cert /etc/openvpn/server/server.crt
key /etc/openvpn/server/server.key
dh /etc/openvpn/server/dh.pem
tls-crypt /etc/openvpn/server/ta.key

# 网络配置
;topology subnet
server 10.8.0.0 255.255.255.0
push "redirect-gateway def1 bypass-dhcp"
push "dhcp-option DNS 1.1.1.1"
push "dhcp-option DNS 8.8.8.8"
;push "route 192.168.1.0 255.255.255.0"
client-to-client
;client-config-dir /etc/openvpn/ccd

# 安全强化
cipher AES-256-GCM
auth SHA512
tls-version-min 1.2
tls-cipher TLS-ECDHE-ECDSA-WITH-AES-256-GCM-SHA384

# 连接设置
keepalive 10 120
user nobody
group nogroup
persist-key
persist-tun

# 日志记录
#journalctl -u openvpn-server@server.service
status /var/log/openvpn/openvpn-status.log
verb 3

# 额外安全措施
# reneg-sec 3600  # 每小时重新协商密钥
# remote-cert-tls client
# verify-client-cert require


## --- 配置转发设置 ---
sudo vim /etc/sysctl.conf
# 取消注释
#net.ipv4.ip_forward=1
sudo sysctl -p
sudo ufw allow 1194/tcp
sudo ufw allow ssh

# ​​设置 NAT 规则 (伪装):​​ 这是为了让 VPN 客户端能通过服务器访问互联网
# sudo vim /etc/ufw/before.rules
# NAT table rules for OpenVPN
# *nat
# :POSTROUTING ACCEPT [0:0]
# -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
# COMMIT
sudo vim /etc/default/ufw
DEFAULT_FORWARD_POLICY="ACCEPT"

sudo mkdir -p /etc/openvpn/ccd
sudo vim /etc/openvpn/ccd/client1
ifconfig-push 10.8.0.6 10.8.0.1
iroute 192.168.1.0 255.255.255.0

sudo systemctl -f enable openvpn-server@server.service
sudo systemctl start openvpn-server@server.service


# 注意这里的网卡名称（如wlp3s0、eno1等）需要根据实际情况替换
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o wlp3s0 -j MASQUERADE
sudo iptables -A FORWARD -i wlp3s0 -o tun0 -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i tun0 -o wlp3s0 -j ACCEPT

sudo ip6tables -A FORWARD -i tun0 -o eno1 -j ACCEPT
sudo ip6tables -A FORWARD -i eno1 -o tun0 -m state --state RELATED,ESTABLISHED -j ACCEPT

sudo apt install iptables-persistent
sudo netfilter-persistent save

## --- client ---
vim ./client.ovpn

##############################################
# OpenVPN 客户端配置文件
# 最后更新: 2025-09-03
##############################################

client

# 网络设置
dev tun
proto tcp-client
proto tcp6-client
;proto udp

# 服务器连接信息
remote scut6.alinche.dpdns.org 1194
;remote your-server-ip 1194  # 备用服务器地址
resolv-retry infinite

# 连接行为
nobind
persist-key
persist-tun
remote-cert-tls server
verify-x509-name C10VPN-server name

# 安全设置
cipher AES-256-GCM
auth SHA256
auth-nocache
tls-version-min 1.2
tls-cipher TLS-ECDHE-ECDSA-WITH-AES-256-GCM-SHA384
;ignore-unknown-option block-outside-dns
;reneg-sec 3600

# 性能优化
;sndbuf 0
;rcvbuf 0
;comp-lzo no  # 禁用压缩（安全推荐）
;compress lz4-v2  # 如果需要压缩则启用

# 日志和诊断
verb 3
;mute 20
;log openvpn.log  # 启用日志记录（调试时使用）

# 证书和密钥嵌入部分
<ca>
-----BEGIN CERTIFICATE-----

-----END CERTIFICATE-----
</ca>

<cert>
-----BEGIN CERTIFICATE-----

-----END CERTIFICATE-----
</cert>

<key>
-----BEGIN PRIVATE KEY-----

-----END PRIVATE KEY-----
</key>

<tls-crypt>
-----BEGIN OpenVPN Static key V1-----

-----END OpenVPN Static key V1-----
</tls-crypt>

## 数据来源
sudo cat /etc/openvpn/server/ca.crt
sudo cat ./pki/issued/client1.crt
sudo cat ./pki/private/client1.key
sudo cat /etc/openvpn/server/ta.key

# sudo openssl verify -CAfile /etc/openvpn/server/ca.crt ./pki/issued/client1.crt

## --- ddns-go --- （可选）
docker run -d --name ddns-go --restart=always --net=host -v /opt/ddns-go:/root jeessy/ddns-go
# 访问 http://docker对应主机IP:9876/
```


## Edge
```sh
## 浏览器插件
Global Speed: 视频速度控制; iTab新标签页; SteamDB;
沉浸式翻译; Cookie-Editor; Dark Reader

## 回滚版本 (记得利用好Edge的同步功能，备份收藏夹和插件等数据)
https://www.microsoft.com/zh-cn/edge/business/download?form=MA13FJ
# 1. 禁用服务
Set-Service -Name "edgeupdate" -StartupType Disabled
Set-Service -Name "edgeupdatem" -StartupType Disabled
# 2. 禁用计划任务
schtasks /Change /TN "\MicrosoftEdgeUpdateTaskMachineCore" /Disable
schtasks /Change /TN "\MicrosoftEdgeUpdateTaskMachineUA" /Disable
# 3. 验证
Get-Service edgeupdate, edgeupdatem | Select-Object Name, Status, StartType
schtasks /Query /TN "\MicrosoftEdgeUpdateTaskMachineCore" | Select-String "就绪|已禁用|Disabled"
schtasks /Query /TN "\MicrosoftEdgeUpdateTaskMachineUA" | Select-String "就绪|已禁用|Disabled"

# 关闭所有 Edge 进程
# 回滚版本
msiexec /i "MicrosoftEdgeEnterpriseX64.msi" ALLOWDOWNGRADE=1
# 验证版本
(Get-Item "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe").VersionInfo.ProductVersion
146.0.3856.152

# P.S. 策略文件是微软官方提供的“封印”自动更新方式：
# 将解压后策略包里 windows/admx 下的 msedgeupdate.admx 复制到 C:/Windows/PolicyDefinitions；
# 将 windows/admx/zh-CN 里的 msedgeupdate.adml 复制到 C:/Windows/PolicyDefinitions/zh-CN。
# `Win + R` 运行 gpedit.msc
# 前往：计算机配置 -> 管理模板 -> Microsoft Edge 更新 -> 应用程序(Applications) -> Microsoft Edge。
# 找到 更新策略替代(Update policy override default)，选“已启用”，下方下拉框选 更新已禁用(Updates disabled)，然后点击确认。

## regedit
# 计算机\HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge
https://learn.microsoft.com/zh-cn/DeployEdge/microsoft-edge-policies#edgeworkspacesenabled
```


## else
```sh
## 异地组网
Tailscale
## 软路由
OpenWrt
## NAS
OpenList
## 远程桌面
Sunshine & Moonlight
## 虚拟显示屏
Virtual-Display-Driver
## 几个电脑之间文件同步
Syncthing
## 软件卸载
Geek Uninstaller
## PDF
PDFgear
## 文件搜索
Everything / fzf
## 笔记
Obsidian / VSCode
## 性能监控
AIDA64
## 电池健康
BatteryInfoView
## 多声卡
Voicemeeter Banana
## 梯子
Clash Verge
# + 赔钱机场 https://xn--mes358aby2apfg.com/plan
## BT
qBittorrent
## 浏览器
Edge
## 键盘虚拟手柄（部分反作弊可能拒绝你）
KeyboardSplitter
```