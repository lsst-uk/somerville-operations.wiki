# Resource Planning
This page contains the notes taken from meetings with Somerville Projects to assess their planned needs in the 2023-2024 period, allowing us to update our IRIS RSAP funding submission accordingly.

## QServ
Current Resources:
* 350 cores, 850GB RAM, 285TB of HDD backed volumes

Production cluster
 Uses Ceph HDD volumes for data storage (50TB at present across 5 works)
 
Development cluster
  Configrued to develop automated deployment along the model of the production cluster

Test cluster
  Presently configured to use Ceph HDD for data storage on workers and Ceph SSD for data volumes on czar and utility nodes.

Planned resources:
By 2024 - 50 node cluster (32 cores/64GB RAM), 2TB local SSD per node (or equivalent Ceph SSD). Each node capable of trawling 1TB in 10s.

Special Requests:
Multiple test clusters to determine proper specs. Bare metal is of interest, would need 64 core 128GB (256GB), 2 x 2TB SSD. Index creation and ingestion tests should take a few hours, would get reasonable info. 

Notes:
Flat files - not clear if these are included in RSP or Qserv quotas. 

## Lasair
* Cassandra needs ephemeral SSD

* Galera cluster needs Ceph SSD

* Sherlock instances need Ceph SSD (5TB each)

