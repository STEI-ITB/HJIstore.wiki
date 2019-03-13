The Ceph Filesystem (CephFS) is a POSIX-compliant filesystem that uses a Ceph Storage Cluster to store its data. The Ceph filesystem uses the same Ceph Storage Cluster system as Ceph Block Devices, Ceph Object Storage with its S3 and Swift APIs, or native bindings (librados).

![](http://docs.ceph.com/docs/master/_images/ditaa-b5a320fc160057a1a7da010b4215489fa66de242.png)

## 1. Adding MDS
1.Create the mds data directory
```
mkdir -p /var/lib/ceph/mds/{cluster-name}-{id}
```

2.Create a keyring
```
ceph-authtool --create-keyring /var/lib/ceph/mds/{cluster-name}-{id}/keyring --gen-key -n mds.{id}
```

3.Import the keyring and set caps
```
ceph auth add mds.{id} osd "allow rwx" mds "allow" mon "allow profile mds" -i /var/lib/ceph/mds/{cluster}-{id}/keyring
```

4.Add to ceph.conf
```
[mds.{id}]
host = {id}
```

5.Start the daemon the manual way
```
ceph-mds --cluster {cluster-name} -i {id} -m {mon-hostname}:{mon-port} [-f]
```

6.Start the daemon the right way (using ceph.conf entry)
```
service ceph start
```

## 2. Creating Pool
Refer to Pools to learn more about managing pools. For example, to create two pools with default settings for use with a filesystem, you might run the following commands:
```
sudo ceph osd pool create cephfs_data <pg_num>
sudo ceph osd pool create cephfs_metadata <pg_num>
```
Note : Replicated and Erasure Coding both can be implemented for data pools, while Metadata Pool can only use Replicated method. In order to use Erasure Coded pools as CephFS data pools, enable overwriting function, which is done as follows:
```
ceph osd pool set cephfs_data allow_ec_overwrites true
```

## 3. Creating the File System
Once the pools are created, you may enable the filesystem using the fs new command:
```
sudo ceph fs new <fs_name> <metadata> <data>
```
Once a filesystem has been created, your MDS(s) will be able to enter an active state. For example, in a single MDS system:
```
ceph mds stat
cephfs-1/1/1 up {0=a=up:active}
```

### 4. Mounting the CephFS on Client Node
You can mount CephFS on any node that has already installed with Ceph. To mount CephFS on Client Node Kernel, simply type these commands:
```
sudo mkdir /mnt/cephfs
sudo mount -t ceph node1:6789:/ /mnt/cephfs -o
name=admin,secret=<Insert Your Secret Keyring Here>
```

### Note :
One of problem I found when trying to mount Ceph FS, it doesn't respond for a while, then outputs `mount error 110 = Connection timed out`. After checking `/var/log/syslog/` we may find output below :
```
libceph: mon0 10.10.100.1:6789 feature set mismatch, my xxxxxxx < server's xxxxxxx, missing 400000000000000
```

According to [this site](http://cephnotes.ksperis.com/blog/2014/01/21/feature-set-mismatch-error-on-ceph-kernel-client), the problem occur because of usage of linux kernel that are missing some features required in cluster. So either you would have to upgrade your kernel, or set tunables settings to legacy :
```
ceph osd crush tunables legacy
```