## CLI

Ensure environment is correctly set (e.g. application credentials set, openstack venv activated). You should be able to use openstack commands to interact with the project you intend to place the new instance on.

### Deploy instance to specific hypervisor

(modify and add server property flags appropriately. Each hypervisor with NVME local disk has a corresponding availability zone NVME-HV-[8-14])

`openstack server create --availability-zone NVME-HV-10 --flavor small --image ubuntu-jammy --os-compute-api-version 2.74 --network test --boot-from-volume 20 test-server`

### Create co-located volume

(modify and add volume property flags appropriately. --hint local_to_instance should point at the instance you wish to co-locate the volume with)

`openstack volume create --type nvme --hint local_to_instance=a872ed4f-abb5-48fe-8a20-acc8ce7c7c2c --size 40`

### Create volume

Alternatively, it may be easier to create the volume first in a way that searches for a hypervisor with sufficient capacity:

(modify and add volume property flags appropriately)

`openstack volume create --type nvme --size 20 test-nvme-volume`

### Attach volume to instance

Attach volume to instance by selecting the volume in the openstack horizon web gui volume list, selecting 'manage attachments' from the top right drop down menu, and choosing the target instance from the 'attach to instance' drop down menu. 

(Following is a WIP that does not work)

`openstack volume attachment create --os-volume-api-version 3.27 test-nvme-volume test-server`


***
