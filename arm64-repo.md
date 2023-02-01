gpg key
```
curl -L https://mirrors.apqa.cn/proxmox/gpg.key |apt-key add 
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

The repo is hosted on onedrive, using [`onemanager-php`](https://github.com/qkqpttgf/OneManager-php) to make a direct link.