A block is a sequence of bytes (for example, a 512-byte block of data). Block-based storage interfaces are the most common way to store data with rotating media such as hard disks, CDs, floppy disks, and even traditional 9-track tape. The ubiquity of block device interfaces makes a virtual block device an ideal candidate to interact with a mass data storage system like Ceph.

Ceph block devices are thin-provisioned, resizable and store data striped over multiple OSDs in a Ceph cluster. Ceph block devices leverage RADOS capabilities such as snapshotting, replication and consistency. Ceph’s RADOS Block Devices (RBD) interact with OSDs using kernel modules or the librbd library.

![](http://docs.ceph.com/docs/master/_images/ditaa-dc9f80d771b55f2daa5cbbfdb2dd0d3e6dfc17c0.png)

## 1. Creating Pool
Create two pools with default settings for use with the RBD, you might run the following commands:
```
sudo ceph osd pool create rbd_datapool <pg_num>
sudo ceph osd pool create rbd_pool <pg_num>
```
Note : Replicated and Erasure Coding both can be implemented for RBD Data pools, while RBD Pools can only use Replicated method. In order to use Erasure Coded pools as RBD data pools, enable overwriting function, which is done as follows:
```
ceph osd pool set rbd_datapool allow_ec_overwrites true
```

## 2. Creating the Block Device
Once the pools are created, initialize RBD service using the command below:
```
sudo rbd pool init rbd_pool
```

Create the Block Device, in this case, the block size is 4 Gigabytes named test_rbd, using the command below:
```
sudo rbd create rbd_pool/test_rbd --size 4G --data-pool rbd_datapool
```
Note : If you are using Erasure Coding, add this syntax :
```
rbd feature disable rbd_pool/test_rbd object-map fast-diff deep-flatten
```

### 3. Preparing and Mounting Block Device on Client Node
Prepare the Block Device by running the command below :
```
rbd map rbd_pool/test_rbd --name client.admin -m 10.10.100.1 -k /etc/ceph/ceph.client.admin.keyring
```
Format the recently made Block Device to ext4 :
```
mkfs.ext4 -m0 /dev/rbd0
```
You can mount CephFS on any node that has already installed with Ceph. To mount CephFS on Client Node Kernel, simply type these commands:
```
sudo mkdir /mnt/cephfs
sudo mount -t ceph node1:6789:/ /mnt/cephfs -o
name=admin,secret=<Insert Your Secret Keyring Here>
```