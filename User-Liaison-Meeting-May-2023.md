1. Ceph system instability possibly caused by faulty RADOS Gateway daemon - see https://github.com/lsst-uk/somerville-operations/issues/97 for details. Bug is still present, but should be fixed with upcoming Ceph upgrade.
2. Ceph Cluster Upgrade scheduled for May 10th. At risk period from 10:00-13:00.
3. RADOS daemon problem on sv-hdd-12-1 (see https://github.com/lsst-uk/somerville-operations/issues/93) causes timeout errors when uploading files. Working with StackHPC on resolving the issue. Problematic daemon has been disabled in the meantime.
4. Backup Ceph system nodes ready, awaiting time to dpeloy Ceph
   * Will be testing Ceph Mirroring with Lasair team to reorganize their files, with the aim of improved performance
5. Object store usage - Could Stelios or Gareth provide a wiki page with basic documentation on how to use it?
6. New HVs and Ceph storage racked and cabled, will be deployed to Somerville soon
7. User Questions