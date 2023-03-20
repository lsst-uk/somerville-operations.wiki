# Incident Response
This page explains the steps which will be followed by the Somerville Admin team in reponse to an unexpected service disruption to the cloud services. It does not contain the steps take for a security related incident, which are found [here](https://github.com/lsst-uk/somerville-operations/wiki/Security-Incident-Response-Procedure). Example disruptions include: OpenStack service daemon failures, Ceph storage service failures, widespread instance crashes, LAN/WAN networking failures, and other incidents where user projects/instances may be adversly impacted.

## Incident Identification
Incidents may be discovered through automated monitoring, user reporting, or through StackHPC communications. In all cases, the admin team will investigate ASAP to identify the cause(s). The first objective is to determine the scope of the problem and decide whether or not it requires notifying all users of the issue and recording it for tracking purposes. 

Problem Scope determination:

   * Monitor Reported Incidents
      * OpenStack Controller Service Daemons:
         1. Check if service failover worked: If so, try fix failed daemon. If problem persists open a ticket to track resolution.
         2. If the service failover failed: Email user list with warning of cloud disruption, open a ticket.
      * Ceph Service/Server problems:
         1. Check if service failover worked: If so, try fix failed daemon. If problem persists open a ticket to track resolution.
         2. If the service failover failed, or all services of a type crashed: Email user list with warning of cloud disruption, open a ticket to track resolution, emailing users updates until cloud is recovered.
      * Host (Controller/HV) specific problems:
         1. Identify all Projects impacted by the HV failure, open a ticket, and email Project leads and users (if known) including the link to the ticket. Continue updating ticket, emailing users when then problem is resolved.
      * Network problems: 
         1. Check scope of network disruption. All users should be emailed if any host is fully cutoff, or if routing issues impact traffic on more than 2 hosts. If the routing issue is pinned to a single host, follow the same procedure as for an HV failure (see above).
         2. Email user list with warning of cloud disruption, open a ticket, troubleshoot.
   
   * User Reported Incidents
      1. Admin team will check if the reported problem concurs with any ongoing problems reported by other sources (monitor, StackHPC)
      2. If the problem related to overall Cloud health (Controller daemons, Ceph health critical, network failures, etc), then they will create a github issue briefly explaining the problem and email the Somerville User list with a warning about service disruption (including a link to the open issue).
      3. If the problem is project specific they will only notify other members of that project with a warning about service disruption and include a link to the github issue documenting the problem. If the problem was reported on Slack (and the user did not create an issue themselves) then the admin team will create an issue to document and track the problem on this git repo.
      4. Admin team will investigate and try to solve the problem, updating the issue ticket and iterating with the project team as needed until a resolution is found.
      5. Any open issues will be discussed with the Somerville team at the bi-weekly service meetings.
      6. Any issues that are closed will be moved into the "Review/QA" section of the Zenhub board for final discussion before being closed completely.

   * StackHPC Reported Incidents
      * Admin team will communicate with StackHPC to understand the scope of the incident. If the problem is related to overall Cloud health (Controller daemons, Ceph health critical, network failures, etc), then they will email the Somerville User list with a warning about service disruption. 
      * If the problem requires more than a "10min" fix, or was likely to impact all cloud users, then the admin team will create an issue in git to track progress and include a link to the issue in all subsequent emails.
      * Admin team will email users whenever there is a material change in the situation, updating the ticket along the way, until the problem is solved.
