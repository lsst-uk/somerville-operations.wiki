# Somerville User Liaison Meeting

Date: 05/JUL/24

## Attendance

  Terry, Malcolm, George, Amanda

**Apologies:** MarkH

## Actions

**Greg** - Check Malcolm is on the Somerville user mailing list.


## Notes from discussion

* Security advisory re OpenSSH.

  Somerville control plane has been patched, but service providers are
  asked to check their service images are unaffected/ patched.

  (From StackHPC) CVE-2024-6387 was published on 1st July 2024 detailing
  a vulnerability in OpenSSH that could allow an attacker to bypass
  authentication and gain access to a system via SSH without proper
  credentials.

  https://www.cve.org/CVERecord?id=CVE-2024-6387
  https://rockylinux.org/news/2024-07-01-rocky-linux-9-cve-2024-6378-regression
  https://ubuntu.com/security/CVE-2024-6387 

  This vulnerability affects all points of contact between the cloud and
  its external network where the SSH port is exposed.  This will
  include: SSH-enabled guest VMs, cloud-deployed Slurm clusters and the
  seed node in an Azimuth deployment or Magnum CAPI Helm management
  cluster.  Other than where explicitly enabled, Azimuth-deployed
  platforms do not expose SSH access.  Services that are not directly
  accessible from the internet are mitigated to an extent.

  For the OpenStack control plane and management services, updated SSH
  packages are available for Ubuntu 22.04.  For Rocky Linux 9, updated
  SSH packages are available in a security repo for Rocky Linux 9.4.
  Alternatively a configuration mitigation is described in the links
  above, which is effective for all distributions.

* Some of our users are seeing problems with Magnum (through the
  Openstack COE CLI), where the process of creating a cluster fails.

  Somerville team is working with StackHPC to resolve.

* StackHPC previously indicated they hoped to provide a patch to allow
  roll-out of new hypervisors with NVMe storage, by end of June, though
  waiting for confirmation of this.