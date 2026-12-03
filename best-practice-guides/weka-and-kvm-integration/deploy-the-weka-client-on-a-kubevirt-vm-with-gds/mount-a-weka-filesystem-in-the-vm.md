---
description: >-
  Assign an InfiniBand address to the passthrough NIC, install the WEKA client
  in the VM, and mount a WEKA filesystem.
---

# Mount a WEKA filesystem in the VM

Give the passthrough NIC an address on the WEKA InfiniBand network, install the WEKA client in the VM, and mount a filesystem over that NIC.

**Before you begin**

* [install-the-gds-software-in-the-vm.md](install-the-gds-software-in-the-vm.md "mention").
* Obtain a free IP address on the WEKA InfiniBand network, an IP address of a WEKA backend server, and the filesystem name.

**Procedure**

Run the steps in the VM.

1.  Find the name of the InfiniBand interface:

    ```bash
    ip -br a
    ```
2.  Assign an address to the interface. Replace `<IB_INTERFACE>` and `<VM_IB_IP>`.

    ```bash
    sudo tee /etc/netplan/60-ib.yaml <<EOF
    network:
      version: 2
      ethernets:
        <IB_INTERFACE>:
          addresses: [<VM_IB_IP>/16]
    EOF
    sudo chmod 600 /etc/netplan/60-ib.yaml && sudo netplan apply
    ping -c3 -I <IB_INTERFACE> <WEKA_BACKEND_IP>
    ```
3.  Install the WEKA client from the cluster:

    ```bash
    curl -fsS http://<WEKA_BACKEND_IP>:14000/dist/v1/install | sudo sh
    weka version
    ```
4.  Mount the filesystem over the passthrough NIC. The example allocates four cores to the client.

    ```bash
    sudo mkdir -p /mnt/weka
    sudo mount -t wekafs -o net=<IB_INTERFACE>,num_cores=4 <WEKA_BACKEND_IP>/<FS> /mnt/weka
    ```

    The `num_cores` option sets the number of cores that the WEKA client uses, which determines the client performance.
5.  Verify the mount:

    ```bash
    mount | grep wekafs; df -h /mnt/weka; weka local ps
    ```
6. Optional: To limit the client on a shared cluster, add QoS options to the mount. Confirm that the options are applied in the client log and in the cluster statistics.

{% hint style="success" %}
As an alternative to the manual mount, use the WEKA Operator and the CSI driver. Deploy the WEKA Operator on Kubernetes, define a WEKA client custom resource with the cluster endpoint and credentials, create a WEKA storage class and a persistent volume claim, and reference the claim under `spec.volumes` in the VM definition. Make sure that the mount uses the passthrough NIC.
{% endhint %}

**What to do next**

[configure-and-verify-gds.md](configure-and-verify-gds.md "mention")

**Related topics**

[.](./ "mention")
