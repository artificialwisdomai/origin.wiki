# Overview

Resource lifecycle management is the activity of `provision` and `retirement` of a resource.

## OCI Shape: `BM.GPU.A10`

### Shape properties

- 2 (two) Physical NICs
- 256 (two-hundred-fifty-six) Virtual NICs
- **TODO**

This bare metal shape has two capabilities that require environment management.

- Two NVMe devices that possess `937684566` sectors, where a sector is defined as `4096` bytes.
- A virtual NIC per 

## Provision

### VNICs

Our [network topology - which is undefined](TODO) demands that we use VNICs when those VNICs are connected to a virtual machine monitor (VMM). If no virtual machine monitor is in use, no VNICs need be provisioned. Therefore, this virtual NIC provisioning module is only applicable for hypervisor use cases.

Our virtual machine monitor is [Cloud Hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/device_model.md). There are three different device types that the hypervisor will enumerate:

- `virtio-net`
- `vhost-net-user`
- `VFIO`

There are seven or more methods to create a network device that can then be used by the hypervisor device driver. I have a strong preference towards the use of [DPDK: The dataplane Development Kit](http://doc.dpdk.org/guides/linux_gsg/index.html). Integration with [OCI Virtual NICs](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/managingVNICs.htm) is an additional challenge. The flexibility of [Oracle's secondary VNIC bash script](https://docs.oracle.com/en-us/iaas/Content/Resources/Assets/secondary_vnic_all_configure.sh) compounded with the language choice does not inspire.

Key properties of the Artificial Wisdom™ platform network provisioning module:

- Read configuration from [V2 metadata server](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/gettingmetadata.htm) by executing a `GET` operation against the endpoint `http://169.254.169.254/opc/v2/vnics/`.
- Configure a fixed count of [SRIOV resources](https://doc.dpdk.org/guides/linux_gsg/linux_drivers.html#creating-virtual-functions-using-vfio-pci).
- Enforce `VLAN` configuration on the `SRIOV` devices.
- Rebuilds configuration on every restart.

I am unclear on the precise mechanics. Therefore, more R&D is required.

### NVMe

There are two NVMe devices. They need only be provisioned every time a hypervisor (the node) is provisioned.

Steps to provision:

- Set sector size to 4096 bytes:

```console
sudo lsblk
sudo nvme id-ns -H /dev/nvme0n1
sudo nvme format --lbaf=2 /dev/nvme0n1
```
- Wipe NVMe partition table:

```console
sudo wipefs --all --json /dev/nvme0n1
```

- Partition NVMe:

```console
sudo cfdisk /dev/nvme0n1
Select GPT, Create one partition of the maximum size, then write.
TODO - convert to sfdisk
```
- Format NVMe with XFS:

```console
sudo mkfs.xfs /dev/nvme0n1p1
```

- Mount filesystem:

```console
sudo mkdir /awiz
sudo mount /dev/nvme0n1p1 /awiz
```

- Persist mount.

```console
TODO
```