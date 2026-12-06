---
description: >-
  Install DOCA-OFED, the NVIDIA open driver, CUDA, and the GDS tools in the VM,
  and load the GDS kernel modules.
---

# Install the GDS software in the VM

Install the software that GDS requires in the VM, and then verify that the GDS modules are loaded.

**Before you begin**

[create-a-kubevirt-vm-with-the-gpu-and-nic.md](create-a-kubevirt-vm-with-the-gpu-and-nic.md "mention")

**Procedure**

Run the steps in the VM.

1.  Install the build tools:

    ```bash
    sudo apt-get update && sudo apt-get install -y build-essential dkms linux-headers-$(uname -r) pciutils
    ```
2.  Add the NVIDIA DOCA-OFED 24.10 repository (DOCA 2.9.1):

    ```bash
    curl -fsSL https://linux.mellanox.com/public/repo/doca/2.9.1/ubuntu22.04/x86_64/GPG-KEY-Mellanox.pub \
      | sudo gpg --dearmor -o /usr/share/keyrings/doca.gpg
    echo "deb [signed-by=/usr/share/keyrings/doca.gpg] https://linux.mellanox.com/public/repo/doca/2.9.1/ubuntu22.04/x86_64/ ./" \
      | sudo tee /etc/apt/sources.list.d/doca.list
    ```
3.  Add the NVIDIA CUDA repository, which provides `nvidia-fs` and `gds-tools`:

    ```bash
    wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
    sudo dpkg -i cuda-keyring_1.1-1_all.deb && sudo apt-get update
    ```
4.  Pin the NVIDIA firmware tools to the version that DOCA expects, so the newer `mft` in the CUDA repository does not replace it:

    ```bash
    sudo apt-get install -y mft=4.30.1-8 && sudo apt-mark hold mft
    ```
5.  Install DOCA-OFED:

    ```bash
    sudo apt-get install -y doca-ofed
    ```
6.  Install the NVIDIA open kernel driver, which GDS requires, and then the CUDA toolkit, the GDS tools, and `nvidia-fs`:

    ```bash
    sudo apt-get install -y nvidia-driver-590-server-open
    sudo apt-get install -y cuda-toolkit-12-6 gds-tools-12-6
    sudo apt-get install -y nvidia-fs-dkms=2.28.4*
    sudo apt-mark hold nvidia-fs-dkms
    ```

    The driver package installs the 595.x open driver. Select the `nvidia-fs-dkms` version that your `gds-tools` version supports.
7.  Load the GDS modules at boot, and then reboot the VM:

    ```bash
    printf "nvidia_peermem\nnvidia_fs\nib_ipoib\n" | sudo tee /etc/modules-load.d/gds.conf
    sudo reboot
    ```
8.  After the reboot, verify the installation:

    ```bash
    ofed_info -s
    ibstat | grep -E "State|Rate"
    lsmod | grep -E "nvidia_fs|nvidia_peermem|mlx5_ib|ib_ipoib"
    nvidia-smi
    nvidia-smi -q | grep -A2 -i fabric
    nvidia-smi topo -m
    /usr/local/cuda-12.6/gds/tools/gdscheck -p | grep -E "nvidia_fs|PeerDirect|WekaFS"
    ```

    `ofed_info -s` shows `OFED-internal-24.10-*`. `ibstat` shows `Active` and `400`. `nvidia-smi` shows the H100 GPU and driver 595.x, and the fabric state is `Completed`.

{% hint style="warning" %}
Stay on the running generic kernel in the VM, so that the DKMS modules match the kernel.
{% endhint %}

**What to do next**

[mount-a-weka-filesystem-in-the-vm.md](mount-a-weka-filesystem-in-the-vm.md "mention")

**Related topics**

[.](./ "mention")
