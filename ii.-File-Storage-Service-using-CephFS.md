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
Note : Replicated and Erasure Coding both can be implemented for data pools, while Metadata Pool can only use Replicated method.

## 3. Creating the File System
Once the pools are created, you may enable the filesystem using the fs new command:
```
sudo ceph fs new <fs_name> <metadata> <data>
```