# GlusterFS TCP/24007
```
lvcreate -n gluster01 -L100G NVME
mkfs.xfs /dev/NVME/gluster01
mkdir /data/gluster01 -p
mount /dev/NVME/gluster01 /data/gluster01
echo "mount /dev/NVME/gluster01 /data/gluster01" >>  /usr/local/bin/luks-mount-and-start

apt-get install glusterfs-server
systemctl enable glusterd
systemctl start glusterd
gluster peer probe 10.56.64.1
gluster peer probe 10.56.64.2
gluster peer probe 10.56.64.3

gluster peer list
gluster peer status
gluster pool list

gluster volume create gluster01 replica 3 10.56.64.1:/data/gluster01 10.56.64.2:/data/gluster01 10.56.64.3:/data/gluster01 force
gluster volume start gluster01
gluster volume status gluster01

gluster volume set gluster01 network.ping-timeout 5
gluster volume set gluster01 cluster.quorum-type fixed
gluster volume set gluster01 cluster.quorum-count 1
gluster volume set gluster01 performance.quick-read on
```