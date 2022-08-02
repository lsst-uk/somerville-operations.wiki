Having the OpenStack client on the machine you wish to apply terraform from is necessary. Instructions on enabling this can be found [here](https://github.com/lsst-uk/somerville-operations/wiki/os-cli-usage). 

Additionally, to access instances by ssh it is necessary to generate a keypair in openstack and download the private key .pem file to your machine.

## Install Terraform

To grab the latest release, unzip it, and move it to the usr/bin directory, do the following:

`TER_VER=`curl -s https://api.github.com/repos/hashicorp/terraform/releases/latest | grep tag_name | cut -d: -f2 | tr -d \"\,\v | awk '{=};1'``
`wget https://releases.hashicorp.com/terraform/${TER_VER}/terraform_${TER_VER}_linux_amd64.zip`
`unzip terraform_${TER_VER}_linux_amd64.zip`
`/usr/local/bin/terraform`

Test installation of terraform with:

`terraform --version`

## Create Terraform deployment

It can be prudent to use an empty cloned github repo as a working directory or at the root thereof.

Create your working directory and create the file 'main.tf'. Place the following at the head:

`terraform {`
  `required_providers {`
    `openstack = {`
      `source = "terraform-provider-openstack/openstack"`
    `}`
  `}`
`}`

Initialise to download the provider and create required files:

`terraform init`

Write your cluster definition. There is an example in the article listed in the appendix, and an example (will be) attached (wip).

Apply the configuration with:

`terraform apply`

Verify that the instance(s) exist in horizon, and that you can ssh to them.

## Appendix
https://computingforgeeks.com/deploy-vm-instance-on-openstack-with-terraform/