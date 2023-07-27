## 安装指导

### 使用Debian 安装Proxmox VE教程 
https://foxi.buduanwang.vip/virtualization/pve/1902.html/

### 使用ISO 安装

安装过程和Proxmox VE amd64 版本一致。但是由于ARM的设备太多，iso版本中的内核，可能不适合你的机器。

#### 驱动缺失问题
因此如果在ISO安装的过程中，出现无法进入页面，或者缺少网卡驱动，硬盘驱动等，这很有可能是内核的问题，对于这种情况，建议使用debian安装。

这时你可以切换到tty2，使用lspci，查看你的设备id是什么，然后通过issue反馈，如果可以解决，则会在接下来的版本中修复这个问题。

#### 引导界面卡住问题

表现在卡住EFI stub：xxxxxx

如果你能进入安装界面，则说明系统没问题，这可能是在引导上加了console=ttyS0的缘故，你可以使用串口访问页面，或者在grub界面，选择引导项，在linux行 将console=ttyS0删除，进入系统之后，再修改/etc/default/grub文件，运行update-grub，更新引导。


## 使用指导

### 虚拟机创建
务必使用OVMF bios，使用virtscsi磁盘，系统类型为linux系统，显卡设置为默认或者串口。

在某些中国公司开发的操作系统中，可能不带usb2.0的驱动，无法使用键鼠操作，这时候，你可以添加源，升级qemu-server这个软件包。

### 软件源


首先要添加gpg-key

```
curl https://mirrors.apqa.cn/proxmox/debian/pveport.gpg -o /etc/apt/trusted.gpg.d/pveport.gpg  
```

这是pvearm的软件源，其中包括了ceph
```
deb https://mirrors.apqa.cn/proxmox/debian/pve bullseye port
```

这是pvearm的开发源，只有rust包
```
deb https://mirrors.apqa.cn/proxmox/debian/devel bullseye port
```

这是pbs的源。
```
deb https://mirrors.apqa.cn/proxmox/debian/pbs bullseye port
```

这是pve内核源
```
deb https://mirrors.apqa.cn/proxmox/debian/kernel sid port
```

下面国内镜像源，位于世纪互联onedrive


### 内核

由于arm的设备太多了，所以内核可能不通用。如果内核源的内核不能用，就自己编译。

配置好内核源之后，你可以执行下面的命令，查看内核`apt update &&  apt search pve-kernel`

推荐使用最新的内核，其中包括了一些修复。

你可以手动在此仓库https://github.com/jiangcuo/pve-arm64-kernel 下载Releases

### Ceph

Ceph仅有17这个版本，已经包含在pvearm软件源之中，请直接使用 apt install ceph -y 安装ceph，不要使用pve ceph或者web gui去安装

### ZFS

使用debian安装的系统，可能没有zfs这个模块，请安装zfs-dkms这个包，会自动构建zfs模块。




