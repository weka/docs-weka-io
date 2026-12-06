---
description: >-
  Free a GPU and a ConnectX-7 NIC from the server, enable IOMMU, and bind both
  devices to vfio-pci for passthrough to a KubeVirt VM.
---

# Prepare the server for GPU and NIC passthrough

## Prepare the server for GPU and NIC passthrough

Select the GPU and NIC to pass through, remove the NIC from the WEKA client on the server, enable IOMMU, and bind both devices to `vfio-pci`.

**Before you begin**

* Configure the KVM packages, IOMMU, and hugepages on the server. See [Deploy the WEKA client on a KVM server #1. Configure the KVM server](https://app.gitbook.com/s/qDcZwR9zamxPsY03oTOq/best-practice-guides/weka-and-kvm-integration/deploy-the-weka-client-on-a-kvm-server#id-1.-configure-the-kvm-server "mention").
* Select a NIC that is not the server's only path to storage or management.

**Procedure**

1.  Select a GPU and a NIC that are close on the PCIe and NUMA topology, so the physical data path is short. Each device must be in its own IOMMU group.

    ```bash
    nvidia-smi topo -m
    lspci -D -nn | grep -iE "nvidia|mellanox"
    for d in <GPU_BDF> <NIC_BDF>; do echo $d group=$(basename $(readlink /sys/bus/pci/devices/$d/iommu_group)); done
    ```

    In the `nvidia-smi topo -m` output, select a NIC that the GPU reaches through `PIX` or `PXB` (a shared PCIe switch), not `SYS`.
2. Record the vendor and device IDs of both devices. KubeVirt requires them. For example, `10de:2330` for an H100 SXM GPU and `15b3:1021` for a ConnectX-7 NIC.
3.  Remove the NIC from the WEKA client on the server. The client is stateless: `mount` creates its container and `umount` deletes it. Remove the `net:sN-M=<NIC_IF>,core=A,core=B,` group for the selected NIC from `/etc/fstab`, and then remount.

    ```bash
    cp /etc/fstab /etc/fstab.before-edit
    vi /etc/fstab
    fuser -vm /mnt/weka
    umount /mnt/weka
    mount /mnt/weka
    mount | grep wekafs; df -h /mnt/weka
    weka local ps
    ```

    Run `fuser` before `umount` to confirm that no process uses the mount. Confirm that the WEKA container no longer uses the selected NIC.
4.  Enable IOMMU, and then reboot the server. In `/etc/default/grub`, add `intel_iommu=on iommu=pt` to the kernel command line:

    ```bash
    GRUB_CMDLINE_LINUX_DEFAULT="... intel_iommu=on iommu=pt"
    ```

    ```bash
    update-grub
    reboot
    ```
5.  After the reboot, verify the IOMMU configuration and the GPUs:

    ```bash
    cat /proc/cmdline
    dmesg | grep -iE "DMAR|IOMMU" | head
    ls /sys/kernel/iommu_groups | wc -l
    nvidia-smi -L; nvidia-smi -q | grep -i "fabric" -A3 | head -20
    ```

    All GPUs must be healthy.
6.  Stop the services that hold the GPU, and then bind the GPU and the NIC to `vfio-pci`.

    ```bash
    modprobe vfio-pci
    systemctl stop nvidia-persistenced nvidia-dcgm nv-hostengine nvsm 2>/dev/null

    bind_vfio() {
      d=$1
      echo vfio-pci > /sys/bus/pci/devices/$d/driver_override
      [ -e /sys/bus/pci/devices/$d/driver ] && echo $d > /sys/bus/pci/devices/$d/driver/unbind
      echo $d > /sys/bus/pci/drivers_probe
    }

    bind_vfio <GPU_BDF>
    bind_vfio <NIC_BDF>
    ```
7.  Verify the binding, and then restart the services:

    ```bash
    lspci -nnk -s <GPU_BDF>; lspci -nnk -s <NIC_BDF>
    systemctl start nvidia-persistenced nvidia-dcgm nv-hostengine nvsm 2>/dev/null
    nvidia-smi -L
    nvidia-smi -q | grep -A2 "Fabric"
    ```

    Both devices show `Kernel driver in use: vfio-pci`. `nvidia-smi -L` lists the remaining GPUs (seven in the example), and each shows the fabric state `Completed`.

{% hint style="info" %}
The binding applies to the running system only. After a server reboot, the devices return to their normal drivers.
{% endhint %}

{% hint style="warning" %}
On a DGX server, keep Fabric Manager running. The DGX health tools (NVSM and DCGM) might report one GPU as missing while it is passed through.
{% endhint %}

**What to do next**

[deploy-kubevirt-and-allow-the-passthrough-devices.md](deploy-kubevirt-and-allow-the-passthrough-devices.md "mention")

**Related topics**

[.](./ "mention")
