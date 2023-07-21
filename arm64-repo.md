
*** 
# new repo published!

visit :

https://github.com/jiangcuo/Proxmox-Port/blob/main/help/repo.md
***

# this is old repo,update stopped!

gpg key
```
curl https://mirrors.apqa.cn/d/proxmox/pveport.gpg -o /etc/apt/trusted.gpg.d/pveport.gpg 
```
pve8  arm64 repo, contains ceph.
```
deb https://mirrors.apqa.cn/proxmox/ pvearm8 main
```
pve7  arm64 repo, contains ceph.
```
deb https://mirrors.apqa.cn/proxmox/ pvearm main
```
pbs arm64 repo, contains ceph.
```
deb https://mirrors.apqa.cn/proxmox/ pvearmdev main
```
arm64 devel repo, only rust packages.
```
deb https://mirrors.apqa.cn/proxmox/ pbsarm main
```
arm64 kernel repo.
```
deb https://mirrors.apqa.cn/proxmox/ pvearmkernel main
```
pve arm64 test repo.
```
deb https://mirrors.apqa.cn/proxmox/ pvetest main
```

The repo is hosted on oracle , using [`alist`](https://github.com/alist-org/alist) for web gui. If we using apt (user-agent is APT),then nginx will proxy  the request and provide the debs direct link.