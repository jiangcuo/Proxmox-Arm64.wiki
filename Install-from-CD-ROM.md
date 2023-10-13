Iso file
https://mirrors.apqa.cn/proxmox/isos/
same as amd64

## 2023.9.13: proxmox-ve_8.0

## 2023.3.27: proxmox-ve_7.4

* add two kernel 6.1.20 and 5.15.103
* add usb driver to initramfs

### note
Default kernel is 6.1.20. Use proxmox-boot-tool change the default kernel.

Live systems generally contain multiple kernels so that they can be booted on different hardware, if the default kernel cannot be booted, select "Advanced" to change the kernel boot. After the installation is complete, the higher version kernel will be launched by default, if it cannot be started, please also select "Advanced" to change the kernel boot. After booting, use proxmox-boot-tool to modify the default kernel.
