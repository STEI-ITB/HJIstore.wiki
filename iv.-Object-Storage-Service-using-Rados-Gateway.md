Ceph Object Gateway is an object storage interface built on top of librados to provide applications with a RESTful gateway to Ceph Storage Clusters. Ceph Object Storage supports two interfaces:

1. **S3-compatible** : Provides object storage functionality with an interface that is compatible with a large subset of the Amazon S3 RESTful API.
2. **Swift-compatible** : Provides object storage functionality with an interface that is compatible with a large subset of the OpenStack Swift API.

![](http://docs.ceph.com/docs/master/_images/ditaa-50d12451eb76c5c72c4574b08f0320b39a42e5f1.png)

Ceph Object Storage uses the Ceph Object Gateway daemon (radosgw), which is an HTTP server for interacting with a Ceph Storage Cluster. Since it provides interfaces compatible with OpenStack Swift and Amazon S3, the Ceph Object Gateway has its own user management. Ceph Object Gateway can store data in the same Ceph Storage Cluster used to store data from Ceph Filesystem clients or Ceph Block Device clients. The S3 and Swift APIs share a common namespace, so you may write data with one API and retrieve it with the other.

## 1. Generate Required Keyrings for Gateway
Create a keyring for the gateway :
```
sudo ceph-authtool --create-keyring /etc/ceph/ceph.client.radosgw.keyring
sudo chmod +r /etc/ceph/ceph.client.radosgw.keyring
```
Generate a Ceph Object Gateway user name and key for each instance. For exemplary purposes, we will use the name gateway after client.radosgw: 
```
sudo ceph-authtool /etc/ceph/ceph.client.radosgw.keyring -n client.radosgw.gateway --gen-key
```
Add capabilities to the key: 
```
sudo ceph-authtool -n client.radosgw.gateway --cap osd 'allow rwx' --cap mon 'allow rwx' /etc/ceph/ceph.client.radosgw.keyring
```
Once you have created a keyring and key to enable the Ceph Object Gateway with access to the Ceph Storage Cluster, add the key to your Ceph Storage Cluster. For example: 
```
sudo ceph -k /etc/ceph/ceph.client.admin.keyring auth add client.radosgw.gateway -i /etc/ceph/ceph.client.radosgw.keyring
```

## 2. Install Rados Object Gateway
Install the required service by typing the commands below :
```
sudo apt-get install radosgw
sudo apt-get install radosgw-agent
sudo systemctl start radosgw
```

## 3. Create S3-Compatible User
Create a S3 User in order to use S3-Compatible functionality by using this command :
```
sudo radosgw-admin user create --uid="admin" --display-name="First Admin"
```
The output of the command will be something like the following:
```
{
     "user_id": "admin",
     "display_name": "First Admin",
     "email": "",
     "suspended": 0,
     "max_buckets": 1000,
     "auid": 0,
     "subusers": [],
     "keys": [
         {
             "user": "admin",
             "access_key": "34G6B7YPAQGAFI5M5WCQ",
             "secret_key": "4rAW1VSUYHs6tY4aHOmbgtRQzYil14WvqMqPQo6e"
         }
     ],
     "swift_keys": [],
     "caps": [],
     "op_mask": "read, write, delete",
     "default_placement": "",
     "placement_tags": [],
     "bucket_quota": {
         "enabled": false,
         "check_on_raw": false,
         "max_size": -1,
         "max_size_kb": 0,
         "max_objects": -1
     },
     "user_quota": {
         "enabled": false,
         "check_on_raw": false,
         "max_size": -1,
         "max_size_kb": 0,
         "max_objects": -1
     },
     "temp_url_keys": [],
     "type": "rgw"
}
```
To verify, first install python-boto package :
```
sudo apt-get install python-boto
```
Then write and run python script like below :
```
import boto.s3.connection

access_key = '34G6B7YPAQGAFI5M5WCQ'
secret_key = '4rAW1VSUYHs6tY4aHOmbgtRQzYil14WvqMqPQo6e'
conn = boto.connect_s3(
         aws_access_key_id=access_key,
         aws_secret_access_key=secret_key,
         host='ubuntu-station', port=7480,
         is_secure=False,
calling_format=boto.s3.connection.OrdinaryCallingFormat(),
        )

bucket = conn.create_bucket('test-bucket')
for bucket in conn.get_all_buckets():
     print "{name} {created}".format(
         name=bucket.name,
         created=bucket.creation_date,
     )
```
If everything is running correctly, there will be output like below:
```
test-bucket 2019-02-16T17:09:10.000Z
```

## 4. Create Swift-Compatible User
Create a Swift User in order to use Swift-Compatible functionality by using this command :
```
sudo radosgw-admin subuser create --uid=admin --subuser=admin:swift --access=full
```
The output of the command will be something like the following:
```
{
        "user_id": "admin",
        "display_name": "First Admin",
        "email": "",
        "suspended": 0,
        "max_buckets": 1000,
        "subusers": [{
                "id": "admin:swift",
                "permissions": "full-control"
        }],
        "keys": [{
                "user": "admin:swift",
                "access_key": "3Y1LNW4Q6X0Y53A52DET",
                "secret_key": ""
        }, {
                "user": "admin",
                "access_key": "34G6B7YPAQGAFI5M5WCQ",
                "secret_key": "4rAW1VSUYHs6tY4aHOmbgtRQzYil14WvqMqPQo6e"
        }],
        "swift_keys": [],
        "caps": [],
        "op_mask": "read, write, delete",
        "default_placement": "",
        "placement_tags": [],
        "bucket_quota": {
                "enabled": false,
                "max_size_kb": -1,
                "max_objects": -1
        },
        "user_quota": {
                "enabled": false,
                "max_size_kb": -1,
                "max_objects": -1
        },
        "temp_url_keys": []
 }
```
Generate the secret key :
```
sudo radosgw-admin subuser create --uid=admin --subuser=admin:swift --access=full
```
The output will be something like the following:
```
{
        "user_id": "admin",
        "display_name": "First Admin",
        "email": "",
        "suspended": 0,
        "max_buckets": 1000,
        "subusers": [{
                "id": "admin:swift",
                "permissions": "full-control"
        }],
        "keys": [{
                "user": "admin:swift",
                "access_key": "3Y1LNW4Q6X0Y53A52DET",
                "secret_key": ""
        }, {
                "user": "admin",
                "access_key": "34G6B7YPAQGAFI5M5WCQ",
                "secret_key": "4rAW1VSUYHs6tY4aHOmbgtRQzYil14WvqMqPQo6e"
        }],
        "swift_keys": [{
                "user": "admin:swift",
                "secret_key": "244+fz2gSqoHwR3lYtSbIyomyPHf3i7rgSJrF\/IA"
        }],
        "caps": [],
        "op_mask": "read, write, delete",
        "default_placement": "",
        "placement_tags": [],
        "bucket_quota": {
                "enabled": false,
                "max_size_kb": -1,
                "max_objects": -1
        },
        "user_quota": {
                "enabled": false,
                "max_size_kb": -1,
                "max_objects": -1
        },
        "temp_url_keys": []
 }
```
To verify, first install swift client :
```
sudo apt-get install python-setuptools
sudo easy_install pip
sudo pip install --upgrade setuptools
sudo pip install --upgrade python-swiftclient
```
Then execute the following:
```
swift -V 1 -A localhost:7480/auth -U admin:swift -K '244+fz2gSqoHwR3lYtSbIyomyPHf3i7rgSJrF/IA' list
```
It should output:
```
my-new-bucket
```