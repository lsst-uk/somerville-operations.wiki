# Somerville Infrastructure Services
The Somerville cloud is deployed through OpenStack with Storage provided by Ceph.

* [OpenStack Yoga](https://docs.openstack.org/yoga/) - Available services:

   * octavia
   * heat
   * nova
   * barbican 
   * cinderv3 
   * heat-cfn 
   * manilav2 
   * keystone 
   * placement 
   * designate 
   * manila
   * nova_legacy 
   * magnum
   * neutron 
   * glance
* [Ceph Quincy](https://docs.ceph.com/en/latest/releases/quincy/) 

# Somerville Hardware Resources
The Somerville cloud provides ~1000 vCPUS and 2.5PB of disk storage to users.

* Controller nodes (x3, high availability deployment of services)
* Hypervisors
   
   * 8 x Dual AMD EPYC 7702 64-Core Processors, 1TB RAM
   * 7 x Dual AMD EPYC 7513 32-Core Processors, 1TB RAM, 4 x 3.84TB NVMe SSD local disk
   * 4 x Dual Intel 28-core processors, 256GB RAM
   * 16 * Lenovo ThinkSystem SR665 (128 cores, 256GB memory each)
   * 9 * Lenovo ThinkSystem SR645 (128 cores, 1TB memory each)


* Ceph Storage

   * ~13PiB HDD storage (raw), serving image volumes, storage volumes, and CephFS over Manila
   * ~100TB SDD storage, serving storage volumes

* Networking

   * LAN - 100Gbps, dual bonded ports on all nodes
   * WAN - shared 100Gbps link to JANET