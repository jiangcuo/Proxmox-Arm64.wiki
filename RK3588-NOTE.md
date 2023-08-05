[Issue28](https://github.com/jiangcuo/Proxmox-Arm64/issues/28) report that latest edk2-firmware not compatible with rk3588.

So i recommend use pve-edk2-firmware_3.20220526-1_all.deb on rk3588 chip.

You can downgrade it if you have the same issue.
```bash
apt download pve-edk2-firmware=3.20220526-1
dpkg -i pve-edk2-firmware_3.20220526-1_all.deb
```
