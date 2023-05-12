gpg key
```
curl -L https://mirrors.apqa.cn/d/proxmox/gpg.key |apt-key add 
```

pve arm64 repo, contains ceph.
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


The repo is hosted on oracle , using [`alist`](https://github.com/alist-org/alist) for web gui. If we using apt (user-agent is APT),then nginx will proxy  the request and provide the debs direct link.