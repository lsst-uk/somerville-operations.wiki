1. Ceph performance issue caused by addition of new nodes and subsequent rebalancing of disks
   * Was due to StackHPC unexpectedly adding the new OSDs, and the rebalancing settings being set high to recover from an earlier problem
   * Shouldn't happen again
2. RADOS daemon problem on sv-hdd-12-1 needs to be tested now that Ceph has been upgraded. Will schedule time for this with Gareth.
3. State of new hardware deployment
   * Ceph nodes installed, configured, and online
   * HVs installed and online
4. Backup Ceph system on hold - hardware being used for Ceph training purposes
5. OpenStack Yoga upgrade planned for June 12-16. Disruption to all services likely.
6. User questions?
