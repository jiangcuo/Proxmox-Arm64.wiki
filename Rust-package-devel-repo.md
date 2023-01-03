Devel repo contains the source for the Rust crate needed by building proxmox rust packages. 

[pve official devel repo](http://download.proxmox.com/debian/devel/dists/bullseye/main/binary-amd64/)

Their names are of the form librust-xxxxx-dev.

![](https://github.com/jiangcuo/Proxmox-Arm64/raw/4e7494ceed0fb9480b490d43db166464c99cba90/images/proxmox-devel-repo-rust-crates-pkg.png)

These packages contains the source for the rust xxx crate,no binarys.
When repacked done, we can easy to solve proxmox-rust-packages depends (E.g. proxmox-apt,proxmox-backup-qemu) by using command `mk-build-deps --install`.

Debian devscripts will be reading `debian/control` file and auto-install depends.

Cargo will search crates in `/usr/share/cargo/registry/` but not crates.io

We can easy download these by using [`apt-mirror`](https://apt-mirror.github.io/) ,then extract and replace `amd64` in `debian/control` with `arm64`. Finally use command `dpkg-deb -Zxz -b ` to archive new arm64 packages.

[repack.sh](https://github.com/jiangcuo/Proxmox-Arm64/blob/main/repacked.sh) is a simple script to repack .

Now, I have created a arm64 devel repo only contain rust packages.

`deb https://mirrors.apqa.cn/proxmox/ pvearmdev main`





