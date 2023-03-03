

1. SuperMicro HV Status - SuperMicro HVs from old system are integrated into the Somerville cloud and have 2TB local SSDs installed for use as ephemeral storage. We will be working with Dave M. on getting Gaia flavours added which will use there for their testing.

2. Heat/Kubernetes Issues - Heat deployments are still failing, though some progress has been made in identifying the cause. Greg and Gareth are investigating.
  - Kafka instances were failing to deploy without a descriptive error message due to the setting of device name property
  - Current test resource template works, need to reconcile to the lasair template as closely to minimise necessary changes.
    * https://github.com/lsst-uk/somerville-operations/blob/main/test_data/server_with_volume_vt4.yaml
    * https://github.com/lsst-uk/somerville-operations/files/10881119/basicHeat_disk_varieties_lasair_hybrid.7.txt
  - Still need to examine other, less prominent, problems with the lasair template by running full template. 

3. Backup Ceph storage - Old Ceph nodes have been racked and cabled. Provisioning via bifrost is planned, then Mark will setup Ceph cluster.

4. User Questions

