# Swift
The STFC Cloud has a fairly comprehensive guide to using the Openstack Swift object store interface at https://stfc-cloud-docs.readthedocs.io/en/latest/Swift/index.html including use through the Horizon dashboard, CLI and Python SDK.

# S3
As an alternative to the Swift API, the same Ceph object store can be accessed using the S3 API. This is documented at https://docs.ceph.com/en/quincy/radosgw/s3/

## Authentication
In order to authenticate to the S3 API, you will require an AWS-style access key. This can be obtained from Keystone using the Openstack CLI as follows:
```
$ openstack ec2 credentials create
+------------+---------------------------------------------------------------------------------------------------------------------------------------------+
| Field      | Value                                                                                                                                       |
+------------+---------------------------------------------------------------------------------------------------------------------------------------------+
| access     | c921676aaabbccdeadbeef7e8b0eeb2c                                                                                                            |
| links      | {u'self': u'https://somerville.ed.ac.uk:5000/v3/users/7ecbebaffeabbddeadbeefa23267ccbb24/credentials/OS-EC2/c921676aaabbccdeadbeef7e8b0eeb2c'} |
| project_id | 5ed51981aab4679851adeadbeef6ebf7                                                                                                            |
| secret     | ********************************                                                                                                            |
| trust_id   | None                                                                                                                                        |
| user_id    | 7ecbebaffeabbddeadbeefa23267cc24                                                                                                            |
+------------+---------------------------------------------------------------------------------------------------------------------------------------------+

```

## AWS CLI
The [Python AWS CLI](https://pypi.org/project/awscli/) is mostly compatible with the Ceph S3 API and can be installed as follows:
```
$ pip install awscli
$ aws configure
```

## Boto3 SDK
The [Boto3 SDK](https://pypi.org/project/boto3/) can be used to interact with AWS services, including S3, from Python. It can be installed as follows:
```
$ pip install boto3
```

A trivial example:
```
import boto3

bucket='test'
file_name='testfile'
object_name = "test.data"

# default refers to the profiles in ~/.aws/config and ~/.aws/credentials
session = boto3.session.Session(profile_name='default') 
s3_client = session.client('s3', endpoint_url='https://somerville.ed.ac.uk:6780')

s3_client.upload_file(file_name, bucket, object_name)
```