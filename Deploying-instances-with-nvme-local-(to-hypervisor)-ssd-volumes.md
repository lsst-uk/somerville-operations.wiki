## CLI

Ensure environment is correctly set (e.g. application credentials set, openstack venv activated). You should be able to use openstack commands to interact with the project you intend to place the new instance on.

### Deploy instance to specific hypervisor

(modify and add server property flags appropriately)

`openstack server create --availability-zone <availability-zone> --flavor small --image ubuntu-jammy --os-compute-api-version 2.74 --network test --boot-from-volume 20 test-server`

### Create volume

(modify and add volume property flags appropriately)

`openstack volume create --type nvme --size 20 test-nvme-volume`

### Attach volume to instance

Attach volume to instance by selecting the volume in the openstack horizon web gui volume list, selecting 'manage attachments' from the top right drop down menu, and choosing the target instance from the 'attach to instance' drop down menu. 

(Following is a WIP that does not work)

`openstack volume attachment create --os-volume-api-version 3.27 test-nvme-volume test-server`


***
