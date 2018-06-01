_This document is still work in progress._

`Checkpoint/Restore In Userspace`, or `CRIU`, is an utility to checkpoint/restore a process tree. It is commonly used with lxd and docker to provide live snapshot/restore functionality, and sometimes a step forward to live migration of container at run time preserving all necessary status to a persistent storage.

## Installation of CRIU

CRIU run mostly in user space, but some features from the Linux are required to be fully functional:
1. Linux >= 3.11, whereas >=4.4 is recommended
2. iproute2 >=3.5.0 for dumping network namespaces
3. ptrace must be allowed

The software is packaged in both Debian Sid and Ubuntu 18.04. With either of the two distributions we can install the utility with a single command:
```apt update && apt install criu```

After the installation finished, check whether it works:
```criu check```

It should say `Looks OK` when check pass, warnings are shown when there's something to mention.

## Restore in a new pid namesapce
_TODO: This part uses pre-dump but not post-dump, we should use it to reduce downtime as much as possible._
1. To pre-dump a process, for shorter freezing time later `criu pre-dump -t PID --tree`. We use nginx as an example here, resulting folder has the following files: <TBA>
2. To check point the process: `criu dump -t PID --tree`, resulting folder has changed to this: <TBA>
3. To create a new PID namespace, also mount namespace and mount /proc filesystem before the processes are run: `unshare -p -m --fork --mount-proc`
4. To restore the image and detach from the process after finished: `systemctl stop subutai-nginx && criu restore -d`
5. Verify that the process group has back and it's not started by systemd: `systemctl status subutai-nginx` <TBA>
6. Verify the process group has all children ready: `ps aux | grep nginx` <TBA>

Also there's a helper script called `criu-ns` which can assist to restore in a pseudo-container

## Useful resources
1. [Container Migration Around the World](https://rhelblog.redhat.com/2017/10/12/container-migration-around-the-world/)
2. [Container Live Migration using runC and CRIU](https://rhelblog.redhat.com/2016/12/08/container-live-migration-using-runc-and-criu/)
3. [Lazy Process Migration ](https://lisas.de/~adrian/?p=1183)