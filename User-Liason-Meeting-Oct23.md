1. Backup Ceph system is built and currently being integrated into Somerville, awating support from StackHPC to get it done through Kolla Ansible.
2. ACF network maintenance complete, no reported issues related to the outage
3. Load balancer issue reported by RSP team - what is the status?
4. IRIS RSAP for 2024/25 process will begin in 1-2 weeks

Upcoming outages: 

October 16-18: Service node OS updates from CentOS8 to Rocky9. Expected impact is minimal, with possible short service disruptions as the service nodes are taken offline (one at a time) to update the OS. 

October 23-25: Hypervisor node upgrades from CentOS8 to Rocky9. Instances which can be live migrated will see no little/no disruption. Instances using ephemeral storage will need to be shutdown while their HV is updated and then restarted once the update is complete.


User questions?