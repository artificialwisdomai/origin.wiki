# Overview

## Life of Request

Documenting this is essential. @MostAwesomeDude, are you willing to make a diagram using `mermaid` wiki markdown syntax and place in this section?

## Resource list

| resource | parent resource | region | endpoints | API |
| --- | --- | --- | --- | --- |
| [InferenceServer](http://129.153.195.105:9080/redoc) | [`oci-BM.GPU.A10 shape`](https://docs.oracle.com/en-us/iaas/Content/Compute/References/computeshapes.htm#bm-gpu) | Oracle [US West Cloud Region](https://www.oracle.com/cloud/public-cloud-regions/) | [129.153.195.105:9080](129.153.195.105:9080) | [API](http://129.153.195.105:9080/redoc) |
| Ingress [server](https://144.24.57.25:80/) | [`oci-network-load-balancer`](https://docs.oracle.com/en-us/iaas/Content/NetworkLoadBalancer/introducton.htm) -> [resource_ingress.step()](https://istio.io/latest/docs/tasks/traffic-management/ingress/ingress-control/)| Oracle Cloud US West | 144.24.57.25:80, 144.24.57.25:443 | No API, [Lifecycle API](https://docs.oracle.com/en-us/iaas/Content/NetworkLoadBalancer/introducton.htm) |
| HTML5 Server | Vercel Serverless Package | Global CDN | [1. Need Oracle IP Reservation, 2. need to link Oracle IP registration to Vercel configuration?](https://docs.oracle.com/en-us/iaas/compute-cloud-at-customer/topics/network/assingning-a-reserved-public-ip-address-to-an-instance.htm):443 | [API](https://vercel.com/artificalwisdom/chat-web) |
| HTML5 Web Client | not applicable | local | not applicable | none |


## Endpoint List

| role | FQDN Endpoint | status |
| --- | --- | --- |
| HTML5 Server | https://chat.artificialwisdom.cloud:443 | activated | 
| Ingress Service to multiple routes | https://api.artificialwisdom.cloud:443 | DNS not activated |
| Inference Server | None | not applicable |

## Public Routes List

Documents routes exposed on the ingress role.

**TODO**

## Resources

Detailed definition of [resources within our system](https://github.com/kubernetes/design-proposals-archive/blob/main/architecture/resource-management.md)

### InferenceServer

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