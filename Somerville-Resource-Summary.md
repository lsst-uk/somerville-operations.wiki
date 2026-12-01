# Somerville Infrastructure Services
The Somerville cloud is deployed through OpenStack with Storage provided by Ceph.

* [OpenStack Gazpacho](https://docs.openstack.org/2026.1/index.html) - Available services:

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
* [Ceph Tentacle](https://docs.ceph.com/en/latest/releases/tentacle/) 

# Somerville Hardware Resources
The Somerville cloud provides ~12000 vCPUS (at two vCPUs per core by oversubscription) and ~14.5PB of disk storage to users, distributed across 10 racks within a closed loop cooling system.

* Controller nodes (x3, high availability deployment of services)
* Hypervisors
   
   * 8 x Dual AMD EPYC 7702 64-Core Processors, 1TB RAM
   * 7 x Dual AMD EPYC 7513 32-Core Processors, 1TB RAM, 4 x 3.84TB NVMe SSD local disk
   * 4 x Dual Intel 28-core processors, 256GB RAM
   * 16 x Quad AMD EPYC 7543 32-Core ProcessorLenovo ThinkSystem SR665, 256GB RAM, 14 x 5.8TB NVMe local disk
   * 9 x Quad AMD EPYC 7543 32-Core Processor, 1TB RAM
   * 4 x Quad AMD EPYC 9535 64-Core Processor, 1TB RAM

* Ceph Storage

   * ~13PiB HDD storage (raw), serving image volumes, storage volumes, and CephFS over Manila
   * ~100TB SDD storage, serving storage volumes
   * ~1PiB HDD on legacy hardware (unsupported by vendor, less robust)

* Networking

   * LAN - 100Gbps, dual bonded ports on all nodes in a resilient spine-leaf switch topology
   * WAN - shared 100Gbps link to JANET