# Somerville OpenStack Networking

Networking options can be setup and administered through both the [Horizon Dashboard](https://somerville.ed.ac.uk/project/networks/) and the OpenStack CLI interfaces.

By default, all instances can access the Internet, but are not publicly addressable themselves. In order to see your instances externally you will need to use a Floating IP.

Each project on Somerville should consider setting up their own internal unshared network to be used by their instances. This way they can control the addresses and address ranges as they see fit, and they can ensure their instances are not accessible to or interfered with by other projects. 

There are two shared networks visible to all projects on Somerville:

* Test - This network is a default network which will be used if a project doesn't create and use their own network when launching instances. It can be used, but is visible to all projects
* cephfs - This network is used for mounting the CephFS disk shares provided through the OpenStack Manilla service. Any instances that need to mount a CephFS share will need to have a network port on this network.

# Floating IPs

Each project will be given 3 publicly addressable IPs by default. If you require more, you can request floating IPs by emailing the admin team (<iris-somerville-admin@mlist.is.ed.ac.uk>). These will be limited in number, and projects should use them for gateway machines (to access their internal instances) and for public services (web servers, etc). You can manage these with the Floating IPs section under Networking in the Horizon Dashboard. 

All Somerville public addresses sit behind a firewall which restricts access to some ports to known addresses. This includes SSH access to instances with public IPs. If you require more open access, please create an issue here with the port you wish to open, then range it should be opened to, and the reason for opening it. 

The ports open on the firewall to the world are: 80 ,443, 5000, 6780, 8080-8084, 9092. Though see the note about Security Groups below before assuming these are visible to your instance.

# Security Groups

OpenStack security groups act like firewall rules for limiting access to/from instances. The default security group will allow all outgoing traffic but limits incoming traffic to port 22 for SSH. If you need to open up ports to outside access, or control access within your local networks, then you will need to create and manage your Security Groups accordingly.