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
      * Admin team will check if the reported problem concurs with any ongoing problems reported by other sources (monitor, StackHPC)
      * If the problem related to overall Cloud health (Controller daemons, Ceph health critical, network failures, etc), then they will email the Somerville User list with a warning about service disruption. If the problem is project specific they will only notify other members of that project with a warning about service disruption.

   * StackHPC Reported Incidents
      * Admin team will communicate with StackHPC to understand the scope of the incident. If the problem is related to overall Cloud health (Controller daemons, Ceph health critical, network failures, etc), then they will email the Somerville User list with a warning about service disruption. 

## Incident Response
The second objective of the admin team is to determine the incident 

   * 