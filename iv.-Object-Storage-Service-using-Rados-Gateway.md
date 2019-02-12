Ceph Object Gateway is an object storage interface built on top of librados to provide applications with a RESTful gateway to Ceph Storage Clusters. Ceph Object Storage supports two interfaces:

1. **S3-compatible** : Provides object storage functionality with an interface that is compatible with a large subset of the Amazon S3 RESTful API.
2. **Swift-compatible** : Provides object storage functionality with an interface that is compatible with a large subset of the OpenStack Swift API.

Ceph Object Storage uses the Ceph Object Gateway daemon (radosgw), which is an HTTP server for interacting with a Ceph Storage Cluster. Since it provides interfaces compatible with OpenStack Swift and Amazon S3, the Ceph Object Gateway has its own user management. Ceph Object Gateway can store data in the same Ceph Storage Cluster used to store data from Ceph Filesystem clients or Ceph Block Device clients. The S3 and Swift APIs share a common namespace, so you may write data with one API and retrieve it with the other.

![](http://docs.ceph.com/docs/master/_images/ditaa-50d12451eb76c5c72c4574b08f0320b39a42e5f1.png)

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
sudo rbd feature disable rbd_pool/test_rbd object-map fast-diff deep-flatten
```

### 3. Preparing and Mounting Block Device on Client Node
Prepare the Block Device by running the command below :
```
sudo rbd map rbd_pool/test_rbd --name client.admin -m 10.10.100.1 -k /etc/ceph/ceph.client.admin.keyring
```
Format the recently made Block Device to ext4 :
```
sudo mkfs.ext4 -m0 /dev/rbd0
```
Now you can mount the block device by typing these commands:
```
sudo mkdir /mnt/cephrbd/
sudo mount /dev/rbd0 /mnt/cephrbd/
```