There are essential **package requirements** for OCI's bootable images.

## Curated Oracle content

### Blogs

- [Using packer and VirtualBox to BYOI](https://blogs.oracle.com/cloud-infrastructure/post/using-packer-and-virtualbox-to-bring-your-own-image-into-oracle-cloud-infrastructure)
- [Export from VirtualBox to OCI](https://blogs.oracle.com/virtualization/post/export-vm-from-virtualbox-to-oci-part-1)

### OCI documentation

- [Managing custom images](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/managingcustomimages.htm#To33)
- [Bring your own Image](https://github.com/oracle-quickstart/oci-byo-image)
- [Import custom image](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/importingcustomimagelinux.htm)
- [Packer Builder Lab](https://github.com/oracle/learning-library/blob/87dacabc932aa7a4e77ad7cfc42d30e06d69c6e3/solutions-library/infrastructure-automation/thunder/9-custom_images/custom-images.md)
- [Oracle Linux Image Tools](https://github.com/oracle/oracle-linux/tree/main/oracle-linux-image-tools)

### OCI Whitepapers

- [Oracle Whitepaper: VirtualBox Export](https://www.oracle.com/us/technologies/virtualization/oracle-vm-vb-oci-export-20190502-5480003.pdf)

## Oracle Searches

- [Blogs for VirtualBox](https://blogs.oracle.com/search.html?q=VirtualBox)
- [Blogs for Packer](https://blogs.oracle.com/search.html?q=packer)

## Artificial Cloud Debian Image on Oracle Bare Metal

sdake@beast-05 ~/r/o/p/g/p/00_file (golden/efi)> cat README.md
Artificial Wisdom™ Golden Image Overlay for Oracle Cloud Infrastructure

### Overview

Oracle platform images are limited to Oracle Linux, Red Hat Enterprise Linux, SUSE, and Ubuntu. Our cloud is built from a Debian baseline. There are many excellent reasons for this which are beyond the scope of this wiki. Oracle Cloud Infrastructure has extensive [documentation](https://github.com/artificialwisdomai/origin/wiki/OCI-Image-Documentation) explaining how to `bring your image to Oracle Cloud`. None of the code patterns, plus many that were not recorded in this wiki, have the appearance of correctness on bare meal..

Additionally, we have searched extensively for Oracle's Platform Image building process and have been unsuccessful in finding the git repository.

Therefore, we have started the process of reverse engineering the OCI Image building process. We have determined each file that is modified via `interpolation` includes a comment signature of `# CLOUD_IMG`.

### Create an overlay list

There are several approaches to creating an overlay list. The approach here searches
for the signature used to identify modified files. This signature is `CLOUD_IMG`.

- Create an instance with the latest Ubuntu GPU-based image on an Intel shape:

```console
TODO
login to the virtual machine
```

- Create an archive of the filesystem:

note: the tar flags are not quite right.
```console
sudo tar -czvf /tmp/oracle_cloud_infrastructure_ubuntu_22_04.tar.gz --exclude /tmp --exclude /run --exclude /dev --exclude /proc
exit (to log out of the metal)
```

- Copy the archive to a local system:

```console
scp ubuntu@instance_ip:/tmp/oracle_cloud_infrastructure_ubuntu_22_04.tar.gz $HOME
```

- extract the archive

```console
mkdir $HOME/oracle_cloud_infrastructure_ubuntu_22_04_rootdisk
pushd $HOME/oracle_cloud_infrastructure_ubuntu_22_04_rootdisk
tar -xzvf $HOME/oracle_cloud_infrastructure_ubuntu_22_04.tar.gz
```

- Find all files with signature and copy them to a unique location

```console
mkdir $HOME/artificialwisdom_cloud
grep -rl CLOUD_IMG * | xargs -t -I % install -D % $HOME/artificialwisdom_cloud/%
```

- Create an overlay tarball

note: tar flags are not correct.
```console
pushd $HOME/artificialwisdom_cloud
tar -czvf $HOME/repos/origin/platform/golden/provisioners/00_file/artificialwisdom_cloud_oracle_cloud_overlay.tar.gz .
popd
```

- Clean up the shell stack

```console
popd
```

- Build the Artificial Wisdom™ Cloud golden image

*NB* Ensure you have a functional installation of Oracle VirtualBox and Packer.

```console
cd $HOME/repos/origin/platform/golden
bash ./run.sh
```

**WARNING** The overlay is not usable as is. However, it is a great starting point for followup work.