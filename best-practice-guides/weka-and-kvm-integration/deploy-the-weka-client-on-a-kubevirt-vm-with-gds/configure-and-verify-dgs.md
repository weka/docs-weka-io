---
description: >-
  Set the cuFile configuration for WEKA, check GDS support, and run a test that
  confirms data moves by the GDS path.
---

# Configure and verify DGS

Configure `cufile.json` to use the passthrough NIC, and then verify that GDS is supported and in use.

**Before you begin**

* [mount-a-weka-filesystem-in-the-vm.md](mount-a-weka-filesystem-in-the-vm.md "mention").
* Locate a working `cufile.json`, or use the `/etc/cufile.json` file that `gds-tools` provides.

**Procedure**

Run the steps in the VM.

1.  Copy the configuration file, and set the VM InfiniBand address as the RDMA device address:

    ```bash
    sudo cp /path/to/cufile.json /etc/cufile.json
    sudo sed -i -E 's/("rdma_dev_addr_list"[[:space:]]*:[[:space:]]*)\[[^]]*\]/\1["<VM_IB_IP>"]/' /etc/cufile.json
    grep -nE "allow_compat_mode|rdma_dev_addr_list|rdma_write_support" /etc/cufile.json
    ```
2.  Verify that `/etc/cufile.json` contains these settings:

    ```json
    "properties": { "allow_compat_mode": false,
                    "gds_rdma_write_support": true,
                    "rdma_dev_addr_list": ["<VM_IB_IP>"] },
    "fs": { "weka": { "rdma_write_support": true } }
    ```
3.  Optional: To compare GDS with the standard WEKA client path, create a second configuration that forces compatibility mode:

    ```bash
    sudo sed -E 's/^([[:space:]]*)"allow_compat_mode": false,/\1"allow_compat_mode": true,\n\1"force_compat_mode": true,/' \
      /etc/cufile.json | sudo tee /etc/cufile-compat.json
    ```
4.  Verify GDS support:

    ```bash
    /usr/local/cuda-12.6/gds/tools/gdscheck -p
    ```

    The output includes these values:

    ```
    WekaFS                  : Supported
    Userspace RDMA          : Supported
    --Mellanox PeerDirect   : Enabled
    --rdma library          : Loaded (libcufile_rdma.so)
    --rdma device status    : Up: 1 Down: 0
    properties.use_compat_mode : false
    ```
5.  Run a short functional test in a dedicated directory:

    ```bash
    D=/mnt/weka/gds-test; sudo mkdir -p $D
    G=/usr/local/cuda-12.6/gds/tools/gdsio
    sudo $G -D $D -d 0 -w 4 -s 256M -i 1M -x 0 -I 1
    sudo $G -D $D -d 0 -w 4 -s 256M -i 1M -x 0 -I 0
    ```

    The first command writes (`-I 1`) and the second reads (`-I 0`).
6.  Confirm that the data moved by the GDS path. Compare the `Mmap` counter before and after a run:

    ```bash
    grep -a "^Mmap" /proc/driver/nvidia-fs/stats
    ```

    The `Mmap` counter increases during GDS runs. It does not increase in compatibility mode or in CPU-only runs.

**Related topics**

[gds-performance-results.md](gds-performance-results.md "mention")

[.](./ "mention")
