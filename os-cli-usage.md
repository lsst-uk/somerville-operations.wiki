### Install Openstack client
Using pip, install the OpenStack client with:

Python3: sudo pip3 install python-openstackclient
Python2: sudo pip install python-openstackclient 

Verify that openstack is now in PATH: 'which openstack'


### Configure Openstack client for use with Somerville

Log into somerville.ed.ac.uk.

From the left navigation menu, select Project > API Access. 

The dropdown menu 'Download OpenStack RC File' has two options: 'OpenStack clouds.yaml File' and 'OpenStack RC File'. Select one, then the other, to download both to your PC.

Place clouds.yaml in '~/.config/openstack/'

Place the RC file somewhere readily accessible (e.g. home directory, or subdirectory thereof). To use the OpenStack client, 'source' this file to load necessary authentication credentials into environment.

Test setup with e.g. 'openstack image list'. Output should resemble:

`+--------------------------------------+-------------------------------+--------+`
`| ID                                   | Name                          | Status |`
`+--------------------------------------+-------------------------------+--------+`
`| ab96996b-c530-4ad5-ab91-93c91d84f545 | fedora-coreos-33.20210426.3.0 | active |`
`| 261eeb57-a4f2-4e7c-814e-72d0da6b623e | fedora-coreos-35.20211203.3.0 | active |`
`| 10cb53d2-228a-4c66-a3a3-32f4a7d48255 | ubuntu-focal                  | active |`
`| 42b95620-857b-42db-87aa-b1b5567c7923 | ubuntu-focal-20-12-2021       | active |`
`| fd2ce475-5d1a-45f3-bd49-603332c748c6 | ubuntu-jammy                  | active |`
`+--------------------------------------+-------------------------------+--------+`

## Appendix

https://computingforgeeks.com/install-and-configure-openstack-client-on-linux/ (It is not recommended to follow step 3 in this guide)