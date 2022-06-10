# Somerville Infrastructure Services
The Somerville cloud is deployed through OpenStack with Storage provided by Ceph.

* [OpenStack Wallaby](https://docs.openstack.org/wallaby/) - Available services:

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
* [Ceph Pacific](https://docs.ceph.com/en/latest/releases/pacific/) 

# Somerville Hardware Resources
The Somerville cloud provides ~500 vCPUS and 1.5PB of disk storage to users.

* Controller nodes (x3, high availability deployment of services)
* Hypervisors
   
   * 4 x Dual AMD EPYC 7702 64-Core Processors, 1TB RAM

* Ceph Storage

   * ~1PB HDD storage, serving image volumes, storage volumes, and CephFS over Manila
   * ~100TB SDD storage, serving storage volumes

* Networking

   * LAN - 100Gbps, dual bonded ports on all nodes
   * WAN - shared 100Gbps link to JANET