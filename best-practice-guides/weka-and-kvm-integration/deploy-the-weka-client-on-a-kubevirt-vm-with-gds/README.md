---
description: >-
  Pass a GPU and a ConnectX-7 NIC through to a KubeVirt VM, and mount a WEKA
  filesystem in the VM to use GPUDirect Storage (GDS).
---

# Deploy the WEKA client on a KubeVirt VM with GDS

GPUDirect Storage (GDS) moves data directly between the NIC and the GPU. To use GDS inside a VM, the VM needs both the GPU and the NIC, because GDS requires both PCIe devices and the `nvidia_fs` and `nvidia_peermem` modules in the same operating system.

In this workflow, you pass one GPU and one ConnectX-7 NIC from the server to a KubeVirt VM. The VM mounts a WEKA filesystem over the passthrough NIC and uses GDS to read and write data.

## Example topology

The workflow was validated on a DGX H100 server with IOMMU enabled:

* The server keeps seven GPUs and seven NICs. The WEKA client on the server uses the seven NICs.
* One GPU and one NIC are bound to `vfio-pci` and passed through to a KubeVirt VM.
* In the VM, the installed software is DOCA-OFED, the NVIDIA driver, `nvidia_fs`, `nvidia_peermem`, and the GDS tools. The WEKA client in the VM connects to the cluster over the passthrough NIC and InfiniBand.

## Tested versions

| Component               | Version                           |
| ----------------------- | --------------------------------- |
| Server operating system | Ubuntu 22.04                      |
| Kubernetes              | v1.33.4 (kubeadm) with containerd |
| Calico                  | v3.30.3                           |
| CDI                     | v1.66.1                           |
| KubeVirt                | v1.9.1                            |
| DOCA-OFED               | 24.10 (DOCA 2.9.1 repository)     |
| NVIDIA open driver      | 595.x                             |
| `nvidia-fs`             | 2.28.4                            |
| CUDA and `gds-tools`    | CUDA 12.6, `gds-tools` 1.11.1.6   |
| WEKA                    | 5.1.25                            |

## Workflow

1. [prepare-the-server-for-gpu-and-nic-passthrough.md](prepare-the-server-for-gpu-and-nic-passthrough.md "mention")
2. [deploy-kubevirt-and-allow-the-passthrough-devices.md](deploy-kubevirt-and-allow-the-passthrough-devices.md "mention")
3. [create-a-kubevirt-vm-with-the-gpu-and-nic.md](create-a-kubevirt-vm-with-the-gpu-and-nic.md "mention")
4. [install-the-gds-software-in-the-vm.md](install-the-gds-software-in-the-vm.md "mention")
5. [mount-a-weka-filesystem-in-the-vm.md](mount-a-weka-filesystem-in-the-vm.md "mention")
6. [configure-and-verify-gds.md](configure-and-verify-gds.md "mention")

## Related topics

[deploy-the-weka-client-on-a-kvm-server.md](../deploy-the-weka-client-on-a-kvm-server.md "mention")

[deploy-the-weka-client-on-kvm-virtual-machines.md](../deploy-the-weka-client-on-kvm-virtual-machines.md "mention")

[troubleshoot-kvm-integration-issues.md](../troubleshoot-kvm-integration-issues.md "mention")

[gds-performance-results.md](gds-performance-results.md "mention")
