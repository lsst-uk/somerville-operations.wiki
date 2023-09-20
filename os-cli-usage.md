### Security Note
Access to the full set of Somerville OpenStack API endpoints is restricted to a list of known IP addresses. These already include a number of University VPN subnets and project requested addresses. If you are getting a timeout error while trying to access one of the endpoints, please create and issue here noting your IP and what you are trying to access. We will try to accomodate these requests as much as possible.

### Install Openstack client
Using pip, install the OpenStack client with:

Python3: sudo pip3 install python-openstackclient
Python2: sudo pip install python-openstackclient 

Verify that openstack is now in PATH: 'which openstack'


### Configure Openstack client for use with Somerville

Log into somerville.ed.ac.uk.

From the left navigation menu, select Identity > Application Credentials. 

Click the button on the right for "+ Create Application Credential". Fill out the sections to give the login credential a name, description (optional), secret (optional, auto-generated if not specified), expiration date, access role, and/or rules (see documentation in the window for details on the latter). If you need to make use of heat or create magnum clusters then tick the Unrestricted box. Then click the button to generate the credential.

You will be given a new popup showing the credential details and buttons for downloading the openrc or clouds.yaml files. Choose one or both, and download them to the machine from which you will be interacting with OpenStack.

Place clouds.yaml in '~/.config/openstack/'

Place the RC file somewhere readily accessible (e.g. home directory, or subdirectory thereof). To use the OpenStack client, 'source' this file to load necessary authentication credentials into environment.

Test setup with e.g. 'openstack image list'.

## Appendix

https://computingforgeeks.com/install-and-configure-openstack-client-on-linux/ (It is not recommended to follow step 3 in this guide)

https://stfc-cloud-docs.readthedocs.io/en/latest/howto/Use-the-command-line-with-IAM-Credentials.html