# CephFS on Somerville

CephFS mounts are project specific shared disk mounts managed through OpenStack Manilla, and simultaneously mountable by all instances in a project ([CephFS](https://docs.ceph.com/en/quincy/cephfs/)) shares, and are stored on our HDD pools. There are 3 types of CephFS mounts: 
* default - These are stored on a triple replicated disk pool, which means high resilience but inefficient storage. These shares are for high priority data at smaller volumes (1-10's TB). 
* cephfs_ec - These are stored on an Erasure Coded disk pool (RAID-like) which provides significant resilience and a higher efficiency storage. These shares are for large volumes (10's - 100's TB). 
* backup - These shares are for low performance data copies which you want on a separate system. The backup Ceph cluster is older and not high performance, but it is separate from the main cluster and works as a secondary backup location for important data. 

## Using Somerville CephFS

**How to create a share:**

1. Login to the Somerville Horizon GUI
2. Under your project in the left menu, click on 'Share' -> 'Shares'
3. Click the "Create Share" button on the top right
4. Enter the details: Share Name, Description, and set the Size (noting that it will use up part of your normal quota)
5. Use the drop-down menu to select "CephFS" as the 'Share Protocol'
6. Use the drop-down menu to select either "default", "cephfs_ec", or backup" as the 'Share Type'
7. Click the "Create" button at the bottom right of the dialog

**How to create the access key for a share:**

1. On the Horizon GUI, in the 'Shares' page, click the arrow button on the right side of the Share you created and select "Manage Rules"
2. Click the "Add Rule" button on the top right
3. Select "Cephx" from the "Access Type" drop-down menu
4. Leave "read/write" as the access level (unless you are creating a read-only access key)
5. Put the name of the Share into the "Access to" text box
6. Click the "Add" button on the bottom right of the dialog

**How to mount the share on an instance:**

1. On the Horizon GUI, in the 'Shares' page, click on the linked name of the share you want to mount
2. On your instance, install the 'ceph-common' (or equivalent) OS package
3. On your instance, create the directory you will use for the backup mount
4. On your instance, create the Cephx access key file. In a file editor (as root), create an appropriately named file in `/etc/ceph` with the contents being only the line of text after "Access Key:" found under the "Access Rules" section on the Horizon page for the share (see step 1).
5. On your instance, edit the `/etc/fstab` file and add a line like the one below. Note that you will want to change the example to match your Share details. The first part of the line is copied from the "Path" entry on the Horizon page for the share (see step 1). The second is the mount mount you created (see step 3). The third is the mount type which should remain 'ceph'. The fourth part are the filesystem mount options, where the 'name=' option should be the name of the Share and the 'secretfile=' option should be the path to the file you created in step 4:
   `10.19.4.X:6789,10.19.4.X:6789,10.19.4.X:6789:/volumes/_nogroup/abcdefg-abcd-abcd-abcd-1234567891011/12345678-abcd-abcd-abcd-e123456789ab /mnt/backup ceph _netdev,noatime,name=backup-test,secretfile=/etc/ceph/cephBackup-secret 0 0`
6. Run `mount -a` as root on your instance. Most warnings can be ignored.
7. Run 'df -h' to see if the share is properly mounted.