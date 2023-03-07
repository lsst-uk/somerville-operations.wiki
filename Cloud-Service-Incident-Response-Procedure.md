# Incident Response
This page explains the steps which will be followed by the Somerville Admin team in reponse to an unexpected service disruption to the cloud services. It does not contain the steps take for a security related incident, which are found [here](https://github.com/lsst-uk/somerville-operations/wiki/Security-Incident-Response-Procedure). Example disruptions include: OpenStack service daemon failures, Ceph storage service failures, widespread instance crashes, LAN/WAN networking failures, and other incidents where user projects/instances may be adversly impacted.

## Incident Identification
Incidents may be discovered through automated monitoring, user reporting, or through StackHPC communications. In any case, the admin team will investigate ASAP to identify the cause(s). The first objective is to determine the scope of the problem and decide whether or not it requires notifying all users of the issue and recording it for tracking purposes. 

Problem Scope determination:

   * Monitor Reported Incidents
      * OpenStack Controller Service Daemons:
      * Ceph Service/Server problems:
      * Host (Controller/HV) specific problems:
      * Network problems: 
   
   * User Reported Incidents
      1. Admin team will check if the reported problem concurs with any ongoing problems reported by other sources (monitor, StackHPC)
      2. If the problem related to overall Cloud health (Controller daemons, Ceph health critical, network failures, etc), then they will create a github issue briefly explaining the problem and email the Somerville User list with a warning about service disruption (including a link to the open issue).
      3. If the problem is project specific they will only notify other members of that project with a warning about service disruption and include a link to the github issue documenting the problem. If the problem was reported on Slack (and the user did not create an issue themselves) then the admin team will create an issue to document and track the problem on this github.
      4. Admin team will investigate and try to solve the problem, updating the issue ticket and iterating with the project team as needed until a resolution is found.
      5. Any open issues will be discussed with the Somerville team a the bi-weekly service meetings.
      6. Any issues that are closed will be moved into the "Review/QA" section of the Zenhub board for final discussion before being closed completely.

   * StackHPC Reported Incidents
      * Admin team will communicate with StackHPC to understand the scope of the incident. If the problem is related to overall Cloud health (Controller daemons, Ceph health critical, network failures, etc), then they will email the Somerville User list with a warning about service disruption. 

