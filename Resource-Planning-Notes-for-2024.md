# Resource Planning
This page contains the notes taken from meetings with Somerville Projects to assess their planned needs in the 2023-2024 period, allowing us to update our IRIS RSAP funding submission accordingly.



***

## Science Data Curation (QServ/ Butler)

Current Resources:
* 350 cores, 850GB RAM, 285TB of HDD backed volumes

Production cluster
 Uses Ceph HDD volumes for data storage (50TB at present across 5 works)
 
Development cluster
  Configrued to develop automated deployment along the model of the production cluster

Test cluster
  Presently configured to use Ceph HDD for data storage on workers and Ceph SSD for data volumes on czar and utility nodes.

Planned resources:
By 2024 - 50 node cluster (32 cores/64GB RAM), 2TB local SSD per node (or equivalent Ceph SSD). Each node capable of trawling 1TB in 10s. 10TB Ceph HDD storage per node = 500TB.

Special Requests:
Multiple test clusters to determine proper specs. Bare metal is of interest, would need 64 core 128GB (256GB), 2 x 2TB SSD. Index creation and ingestion tests should take a few hours, would get reasonable info. 

Notes:
Flat files - not clear if these are included in RSP or Qserv quotas. 

***
## Lasair
* Cassandra needs ephemeral SSD

* Galera cluster needs Ceph SSD

* Sherlock instances need Ceph SSD (5TB each)

2024 Projections: 95 instance, 490 vCPU, 2.3TB RAM, 3.1TB Ceph HDD, 45TB Ceph SSD, 11TB Ephemeral HDD, 10TB Ephemeral SSD, 22 Floating IPs

At least 5 HVs with local SSD for Cassandra (preferably 6)

***
## RSP
* Ideal is 50 concurrent users (based on DMTN-135) - 400 cores, 1.5TB RAM, 40TB HDD ceph volumes, 50 IP addresses (used by Magnum?Kubernetes)(can be reduced if we go to Cluster API), 200 Volumes (about 50-200GB per volume)

* Need to know volume of science data, currently unknown. Currently accounts for 100TB out of 110TB of volumes. But si these live here? Or is this simply a dev thing, and the data will live in a different project?

***
## VSA

Current: 4 cores, 16GB, 450TB Ceph HDD volumes

Future: 36 cores, 128GB, 2.5PB Ceph HDD volumes

***
## Gaia

Current (8 user DR3 system at Cambridge): 250 core, 350GB RAM, 200TB Ceph volume

End of 2024 (24 user DR3 system at Somerville) : 700 cores, 1TB RAM, 500TB Ceph volume/or Object store (with preferred Ceph SSD for ~10% of that). Interest in Ironic. Local SSDs for high-use spark tables, up to 15TB of ephemeral SSD per HV. 

Openstack configuration at Cambridge is static allocation of specific hypervisors to give predictable resource allocation. Would need similar configuration at Somerville, OR pre-emptable batch jobs and reservations provided by Openstack Blazar (in theory). 

Current system is IO bound. Experimenting with ways to get the data as close as possible to the compute.
Number of cores, memory and IO bandwidth in hypervisors is more important than raw CPU clock speed.  

***
## TiDES (Chris Frohmaier)
 
Current: 24 cores, 64GB, 15TB Ceph HDD volumes

Future: 36 cores, 128GB, 30TB Ceph HDD volumes

***
## Total estimates

**Adding all the project requests up totals to adding these resources to Somerville**:

~2,900 cores, 6.2TB RAM, 3PB Ceph HDD

Special: 4-8 SSDs per HV, size TBD (minimum of 2TB)

Notes: QServ has a significant "unknown" for their storage needs. 10TB per worker and 50 workers, but it is unclear how much of that should be local SSD, Ceph SSD, and Ceph HDD.

***

**Those figures translate into**:

23 x 128 core HVs with 512GB RAM and 4-8 SSDs = Rack space total of 23U, 46 network ports

* Need to consider adding another 3-5 HVs for free capacity to allow hot migration during maintenance periods

* Ephemeral SSD configs should be compared for price and capacity, with at least 4 disks per HV to allow optimal use of CPUs and RAM. 

14 x Ceph nodes (based on previous purchase specs) = Rack space total of 28U, 28 network ports

***

**Current empty capactiy**:

Rack: 59U

Network: 34 100Gpbs Ports

| Resource | Rack1 | Rack2 | Rack3 | Rack4 |
| --- | --- | --- | --- |--- |
| Rack Units | 13 | 12 | 16 | 18 | 
| HSNetwork Ports | 6 | 14 | 8 | 6 |

***

***New capacity needed***

2 x 32 port 100GBps leaf switches, with cables to connect to both spine switches

Ideally another rack...