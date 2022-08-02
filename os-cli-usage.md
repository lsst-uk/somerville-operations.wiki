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

Test setup with e.g. 'openstack image list'.

## Appendix

https://computingforgeeks.com/install-and-configure-openstack-client-on-linux/ (It is not recommended to follow step 3 in this guide)