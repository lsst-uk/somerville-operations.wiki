# Somerville Storage

The Somerville cloud differs from other science clouds in that its main focus is on providing resources for hosting science databases and data archives. We do this by providing several different storage types on both HDDs and SSDs. Projects that wish to use Somerville need to request the appropriate storage type when applying so that we can provision it as demanded.

It should be noted that Somerville does not backup any project data, and it is up to the projects themselves to ensure they have suitable backups and security policies in place to ensure the availablibity and integrity of data they host on our cloud. 

# Storage types

Somerville storage comes in three main types:

* Volumes - These are block storage devices backed by Ceph, which can be mounted by instances like disk drives. There are two types of volumes available, `ceph-hdd` `and ceph-ssd`, stored on the HDD and SSD disk pools respectively. Projects should use the `ceph-hdd` type as default. Access to `ceph-ssd` should be requested when needed, as the amount of space there is more limited, and the performance is much higher (on the order of x10 for many database operations). The ceph storage cluster providing these volumes is configured to protect data in case of hardware disk failure, but users should be warned that there have been past bugs in OpenStack that resulted in corrupted volumes due to network glitches and the like. Therefore once again, projects are reminded to backup their critical data somewhere outside the Somerville Cloud.
* Shares (CephFS) - These are project specific shared disk mounts managed through OpenStack Manilla, and simultaneously mountable by all instances in a project. They are provided as [CephFS](https://docs.ceph.com/en/quincy/cephfs/) shares, and are stored on our HDD pools.
* Ephemeral - These are local disks attached to the hypervisor nodes and are only accessible from specific Flavours. The data stored on ephemeral disks is tied to the hypervisor on which the instance is running, and hence these instances cannot be easily migrated or moved. The IO performance of ephemeral disk is higher than the Shares or `ceph-hdd` volumes, but there is no protection for disk failure.

# Storage Issues and Incidents

Users should report any problems they encounter with storage on their instances to the Somerville admin team via email or Slack. This includes possible performance issues or connectivity issues. Once we have established the nature of the issue we will create an issue on this repo for tracking the incident and the response. We aim to respond to all reported issues within 24 business hours, and resolve them as soon as feasibly possible.

Various factors can influence the performance and connectivity of storage to the instances. Identifying and diagnosing the problem requires first understanding the expected behaviour/performance versus what is being seen. The admin team will first check the underlying storage cluster and network for obvious issues, and if nothing is seen there we will likely need access to the impacted instances to examine their setup firsthand. Many storage performance issues occur at the OS/mount level and hence can only be resolved with fixes there.

If the issue is down to performance, and can't be improved/fixed through the existing system, then we can open a new issue for discussing possible new solutions to add to the Somerville capabilities.