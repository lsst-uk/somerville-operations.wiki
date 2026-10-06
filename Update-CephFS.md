# Update Ceph
This page explains how to update the Ceph packages on your instances to use the latest (and most secure) version of CephFS.

1. Generate AES256 Key
   * Login to Horizon and go to Share->Shares
   * Find the Share you want to fix, click on the drop down menu under the 'Actions' column, and select 'Manage Rules'
   * Click 'Add rule', 'Access Type = cephx', 'Access Level' is your choice, 'Access to' is the username you put in your /etc/fstab line
2. Update instances
   * Login to your instance
   * Unmount the CephFS share
   * Uninstall the 'ceph-common' package and its dependencies, and the existing Ceph package repositories
      * On Rocky9, this is likely done with: `dnf -y remove ceph-common centos-release-ceph-squid centos-release-ceph-quincy`
   * Install the latest Ceph repository as documented here: https://docs.ceph.com/en/latest/install/get-packages/
      * On Rocky9 instances, this done with: `rpm --import 'https://download.ceph.com/keys/release.asc'` and then writing the ceph-tentacle-rocky9.repo shown at the bottom of this page into '/etc/yum.repos.d/ceph.repo' on your instance
   * Install the latest version of the 'ceph-common' package and its dependencies
   * Replace the contents of your Ceph secret file (usually in /etc/ceph) with the new (longer) key generated in step one (visible in Horizon)
   * Update your /etc/fstab file to use the new secret file (if you renamed it) and/or the new username (contents of the 'Access to' column seen in Horizon)
   * Mount the CephFS share again ('mount -a')


***
Rocky9 ceph.repo file contents:

    [ceph]
    name=Ceph packages for $basearch
    baseurl=https://download.ceph.com/rpm-tentacle/el9/$basearch
    enabled=1
    priority=2
    gpgcheck=1
    gpgkey=https://download.ceph.com/keys/release.asc

    [ceph-noarch]
    name=Ceph noarch packages
    baseurl=https://download.ceph.com/rpm-tentacle/el9/noarch
    enabled=1
    priority=2
    gpgcheck=1
    gpgkey=https://download.ceph.com/keys/release.asc

    [ceph-source]
    name=Ceph source packages
    baseurl=https://download.ceph.com/rpm-tentacle/el9/SRPMS
    enabled=0
    priority=2
    gpgcheck=1
    gpgkey=https://download.ceph.com/keys/release.asc`
