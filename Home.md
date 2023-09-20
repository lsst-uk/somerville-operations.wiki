![Somerville Cloud](https://github.com/lsst-uk/somerville-operations/blob/main/somerville-logo.png?raw=true)

The Somerville Cloud is a service built on OpenStack and Ceph to provide STFC funded scientific research projects with cloud computing resources that cater to database and data service use cases. The computing hardware has been funded by both [LSST:UK](https://www.lsst.ac.uk/) and [IRIS](https://www.iris.ac.uk/what-is-iris/), while the administrative effort is provided by the University of Edinburgh (through the [ACF](https://www.epcc.ed.ac.uk/hpc-services/advanced-computing-facility) and [WFAU](https://www.roe.ac.uk/ifa/wfau/)). 


* [Somerville resource summary](https://github.com/lsst-uk/somerville-operations/wiki/Somerville-Resource-Summary) - A list of the cloud services and hardware resources available on Somerville.
* [List of Projects](https://github.com/lsst-uk/somerville-operations/wiki/Somerville-Projects) - A list of the projects currently hosted on Somerville.

# Service Announcements 
Upcoming downtimes, services upgrades, and related events include:

* **<u>October 16-18</u>**: Service node OS updates from CentOS8 to Rocky9. Expected impact is minimal, with possible short service disruptions as the service nodes are taken offline (one at a time) to update the OS. There will also be some performance impact on the Ceph cluster during the upgrade process as theCeph nodes are taken lffline one at a time to upgrade their OS.
* **<u>October 23-25</u>**: Hypervisor node upgrades from CentOS8 to Rocky9. Instances which can be live migrated will see no little/no disruption. Instances using ephemeral storage will need to be shutdown while their HV is updated and then restarted once the update is complete.
* **<u>November 27-30</u>**: Somerville OpenStack upgrade from version Yoga to version Antelope. Major disruption to service availability as upgrades are performed on all service hosts and HVs. Services will be considered "at-risk" for the entirity of the of the upgrade window, though existing instances and deployments should remain online for most of the time. Instances using ephemeral disk will see downtimes when their HVs are upgraded.

# User Documentation
This wiki hosts the user documentation and related reference material for the Somerville Cloud. Here you will find:

* [User Guides](https://github.com/lsst-uk/somerville-operations/wiki/Somerville-User-Guides) - Instructions on how to operate your project on the cloud, request support, and related activities

Monthly User Liason Meetings are held on the first Friday of every month

* [User Liason Meetings](https://github.com/lsst-uk/somerville-operations/wiki/User-Liaison-Meetings)

# Somerville namesake
The cloud service is named  after [Mary Somerville](https://en.wikipedia.org/wiki/Mary_Somerville), and the logo is derived from figure 87 in her book, [Mechanism of the Heavens](https://archive.org/details/mechanismheaven01somegoog). 

![Mary Somerville](https://github.com/lsst-uk/somerville-operations/blob/main/MarySomerville.png?raw=true)     ![](https://github.com/lsst-uk/somerville-operations/blob/main/Somerville_Mechanism_of_the_heavens_fig87.png?raw=true)

***
