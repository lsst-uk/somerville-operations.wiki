To deploy via magnum, you'll first need to construct an environment that can access the openstack API via a command line interface, with the correct packages to interface with magnum. See: 

* https://docs.openstack.org/magnum/latest/user/#python-client
* https://github.com/lsst-uk/somerville-operations/wiki/os-cli-usage

PLEASE NOTE!

**_To use Magnum you will need to either generate your application credential (RC file) through the Project>API Access page rather than Identity>Application Credentials. _**

Once this has been established, you can use commands to interact with container orchestration engine (magnum):

```
(openstack_cli) ubuntu@gb-magnum-2:~$ openstack coe --help
Command "coe" matches:
  coe ca rotate
  coe ca show
  coe ca sign
  coe cluster config
  coe cluster create
  coe cluster delete
  coe cluster list
  coe cluster resize
  coe cluster show
  coe cluster template create
  coe cluster template delete
  coe cluster template list
  coe cluster template show
  coe cluster template update
  coe cluster update
  coe cluster upgrade
  coe nodegroup create
  coe nodegroup delete
  coe nodegroup list
  coe nodegroup show
  coe nodegroup update
  coe quotas create
  coe quotas delete
  coe quotas list
  coe quotas show
  coe quotas update
  coe service list
  coe stats list
```

The following script (credit Stelios Voutsinas) provides an example of how to deploy a cluster:

```
#!/bin/bash

# Define the cluster name as a parameter
cluster_name="$1"

# Define the rest of the parameters
cluster_template="kubernetes-1-29-jammy"
master_count=1
node_count=5
docker_volume_size=200
labels="admission_control_list=\"NodeRestriction,NamespaceLifecycle,LimitRanger,ServiceAccount,ResourceQuota,TaintNodesByCondition,Priority,DefaultTolerationSeconds,DefaultStorageClass,StorageObjectInUseProtection,PersistentVolumeClaimResize,MutatingAdmissionWebhook,ValidatingAdmissionWebhook,RuntimeClass\""
merge_labels=true
keypair="greg-perfsonar"

# Create the cluster using the parameters
openstack coe cluster create --cluster-template "$cluster_template" \
                             --master-count "$master_count" \
                             --node-count "$node_count" \
                             --docker-volume-size "$docker_volume_size" \
                             --labels "$labels" \
                             --merge-labels \
                             --keypair "$keypair" \
                             "$cluster_name"
```

If unfamiliar, it is recommended to begin with this template, substituting at least the most recent kubernetes cluster template into the `cluster_template` variable assignment, replacing the keypair with one of your own. You will likely also want to modify master and node counts to your purposes.  
