# Security Incident Response Procedure
This page explains the steps which will be taken by the Somerville Admin team in response to security related incidents on the cloud itself or on instances operating within the cloud.

## Incident Reporting

Projects must report any security related incidents to the admin team as soon as possible. This can be done via email or on Slack. When an incident is reported we will create an issued on this repo to track and document the response. Incident types include (but are not limited to):

* Denial of Service attacks
* Exposed or compromised security credentials (SSH keys, IAM accounts, OpenStack secrets, etc)
* Suspicious system behaviour (abnormal service/daemon behaviour, unusual network activity, persistent scan reports, etc)

## Incident Response

The Somerville admin team will work with the projects to respond to incidents in an appropriate fashion. The method of the response will depend on the incident type and the extent of the breach. Compromised instances will be isolated or shutdown and then analysed to determine the extent of the breach. Comporised accounts will be disabled and have their historic activity analysed for breach activity. DoS or vulnerability scanning incidents will likely involve coordination with upstream network providers (like the ACF or University IS). All major incidents, or incidents involving IAM credentials, will be reported to the IRIS security team. 