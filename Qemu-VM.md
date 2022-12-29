# Create a simple qemu vm

wget -P /root http://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-arm64.img
qm create 100 \
--name qemuvm \
--ostype l26 \
--cpu host \
--cores 1 \
--memory 1024 \
--scsi-hw virtio-scsi-pci \
--net0 virtio,bridge=vmbr0 \
--bios ovmf \
--scsi0 local:0,import-from=/root/http://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-arm64.img,format=qcow2 \
--scsi1 local:cloudinit \
--bootdisk order=scsi0 \

--ciuser root \
--cipassword rootroot \
--ipconfig ip=dhcp \




