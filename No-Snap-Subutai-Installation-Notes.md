1. Prerequisites

Clean Debian Stretch

2. Install zfs

  apt-get install zfs-dkms

After build - which will take a while - do:

  modprobe zfs 

And verify that zfs module is loaded.

3. Create zfs dataset

  