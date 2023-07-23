# Introduction

We use virtualization for a variety of needs in our product offering.

## Replacing a root disk

On July 22, 2023, Robert asked me to rebuild `a30x2`. The `a30x2` has `id=01` set.

The manual steps:

1. Find `id=[0-9]{2}` from `sdac-*.sh`.
1. Find and terminate (-15!!) `cloud-hypervisor` processes that use matching `id=[0-9]{2}`.
1. Create a record of the prior root disk.
1. Copy the baseline image over the root disk for the associated virtual machine.
1. Connect to the `tmux` session.
1. Start the `sdac-[0-9]` bash script.
1. Disconnect from `tmux` session.

Example:
```
sdake@beast-06:~$ grep "id\=" /usr/local/bin/wise-a30x2.sh
id="01"
sdake@beast-06:~$ ps -ef | grep 01 | grep cloud
sdake       2839    2777  7 Jul21 pts/2    02:05:46 /usr/local/bin/cloud-hypervisor --api-socket /var/run/artificial_wisdom/01/api.sock --kernel /var/lib/artificial_wisdom/hypervisor-fw --disk path=/var/lib/artificial_wisdom/01/baseline.img,direct=on --disk path=/var/lib/artificial_wisdom/cloudinit-config-wise-a30x2.img,readonly=on,direct=on --serial tty --console pty --cpus boot=32 --net fd=3,mac=c2:67:4f:53:29:01 -v --vsock cid=3,socket=/var/run/artificial_wisdom/01/vsock.sock --log-file /var/run/artificial_wisdom/01/log.txt --cmdline rd.module_blacklist=nouveau,nvidiafb console=tty0 root=/dev/vda1 rw --fs tag=homefs,socket=/var/run/artificial_wisdom/01/virtiofs.sock,num_queues=1,queue_size=512 --memory size=128G,hugepages=on,hugepage_size=2M --device path=/sys/bus/pci/devices/0000:01:00.0 --device path=/sys/bus/pci/devices/0000:41:00.0
sdake       2847    2839  0 Jul21 pts/4    00:00:00 /usr/local/bin/cloud-hypervisor --api-socket /var/run/artificial_wisdom/01/api.sock --kernel /var/lib/artificial_wisdom/hypervisor-fw --disk path=/var/lib/artificial_wisdom/01/baseline.img,direct=on --disk path=/var/lib/artificial_wisdom/cloudinit-config-wise-a30x2.img,readonly=on,direct=on --serial tty --console pty --cpus boot=32 --net fd=3,mac=c2:67:4f:53:29:01 -v --vsock cid=3,socket=/var/run/artificial_wisdom/01/vsock.sock --log-file /var/run/artificial_wisdom/01/log.txt --cmdline rd.module_blacklist=nouveau,nvidiafb console=tty0 root=/dev/vda1 rw --fs tag=homefs,socket=/var/run/artificial_wisdom/01/virtiofs.sock,num_queues=1,queue_size=512 --memory size=128G,hugepages=on,hugepage_size=2M --device path=/sys/bus/pci/devices/0000:01:00.0 --device path=/sys/bus/pci/devices/0000:41:00.0
sdake@beast-06:~$ kill -15 2839 2847
sdake@beast-06:~$ cd /var/lib/artificial_wisdom/
sdake@beast-06:~$ ls
01        a1                                 cloudinit-config-wise-a40x1-2.img
01-state  a1-state                           cloudinit-config-wise-a40x1.img
24        baseline.img                       cloudinit-config-wise-a40x2.img
24-state  cloudinit-config-wise-a30x1.img    hypervisor-fw
61        cloudinit-config-wise-a30x2.img
61-state  cloudinit-config-wise-a40x1-1.img
sdake@beast-06:/var/lib/artificial_wisdom$ ls 01
baseline.img
sdake@beast-06:/var/lib/artificial_wisdom$ mv 01/baseline.img $HOME/20230722_robert-baseline.img
sdake@beast-06:/var/lib/artificial_wisdom$ cp baseline.img 01
```

*NB* Its tempting to want to automate the above process. I agree; it makes tremendous sense. This is one of three reasons I implemented this infrastructure. Spending two days rebuilding a server from `**.iso` is not a good use of anyone's time. This work still needs to be completed, though. Currently, `tmux` is our process monitor. I have `systemd` drop-ins that do the job. Once that happens, replacing root disks will be even more trivial.