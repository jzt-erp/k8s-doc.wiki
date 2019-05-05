每个node 挂盘

```shell
sudo mkdir -p /mnt/fast-disks
sudo mkfs.ext4 /dev/sdb
DISK_UUID=$(blkid -s UUID -o value /dev/sdb) 
sudo mkdir /mnt/fast-disks/$DISK_UUID
sudo mount -t ext4 /dev/sdb /mnt/fast-disks/$DISK_UUID
echo UUID=`sudo blkid -s UUID -o value /dev/sdb` /mnt/fast-disks/$DISK_UUID ext4 defaults 0 2 | sudo tee -a /etc/fstab
```
使用 heml的脚本创建
https://github.com/kubernetes-sigs/sig-storage-local-static-provisioner
