---
description: >-
  Import an Ubuntu image, define a VM with the passthrough GPU and NIC, and
  verify that the VM sees both devices.
---

# Create a KubeVirt vm with the GPU and NIC

Deploy storage and the Containerized Data Importer (CDI), import an Ubuntu image, define a VM that uses the passthrough devices, and verify the devices in the VM.

**Before you begin**

* [Deploy KubeVirt and allow the passthrough devices](deploy-kubevirt-and-allow-the-passthrough-devices.md).
* Prepare an SSH public key for the VM user.

**Procedure**

1.  Download the local-path provisioner and CDI manifests:

    ```bash
    mkdir -p ~/kubevirt/manifests && cd ~/kubevirt/manifests
    curl -fsSL -o local-path-storage.yaml https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.31/deploy/local-path-storage.yaml
    CV=$(curl -fsSLI -o /dev/null -w "%{url_effective}" https://github.com/kubevirt/containerized-data-importer/releases/latest | sed "s|.*/tag/||")
    curl -fsSL -o cdi-operator.yaml https://github.com/kubevirt/containerized-data-importer/releases/download/$CV/cdi-operator.yaml
    curl -fsSL -o cdi-cr.yaml https://github.com/kubevirt/containerized-data-importer/releases/download/$CV/cdi-cr.yaml
    sha256sum *.yaml
    ```
2.  Deploy the local-path provisioner and CDI:

    ```bash
    kubectl apply -f local-path-storage.yaml
    kubectl patch sc local-path -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
    kubectl -n local-path-storage rollout status deploy/local-path-provisioner --timeout=60s
    kubectl apply -f cdi-operator.yaml
    kubectl -n cdi rollout status deploy/cdi-operator --timeout=60s
    kubectl apply -f cdi-cr.yaml
    kubectl wait cdi cdi --for=condition=Available --timeout=100s
    ```
3.  Create the file `~/kubevirt/ubuntu-dv.yaml` to import the Ubuntu 24.04 image into a persistent volume claim:

    ```yaml
    apiVersion: cdi.kubevirt.io/v1beta1
    kind: DataVolume
    metadata:
      name: ubuntu-2404
      annotations:
        cdi.kubevirt.io/storage.bind.immediate.requested: "true"
    spec:
      source:
        http:
          url: https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
      storage:
        accessModes: ["ReadWriteOnce"]
        volumeMode: Filesystem
        storageClassName: local-path
        resources:
          requests:
            storage: 20Gi
    ```

    The `bind.immediate` annotation is required because the `local-path` storage class uses `WaitForFirstConsumer`. Set `accessModes` and `volumeMode` explicitly, because the `local-path` storage profile does not define them.
4.  Create the data volume, and wait until the import is complete:

    ```bash
    kubectl apply -f ~/kubevirt/ubuntu-dv.yaml
    kubectl get dv ubuntu-2404 -w
    ```

    The import reaches `Succeeded` at 100%. It takes about 60 seconds.
5.  Create the file `~/kubevirt/cx7-ubuntu-vmi.yaml` to define the VM with the GPU and NIC. Replace `<SSH_PUBKEY>` with your public key.

    ```yaml
    apiVersion: kubevirt.io/v1
    kind: VirtualMachineInstance
    metadata:
      name: h100-gds
    spec:
      domain:
        cpu:
          cores: 32
          model: host-passthrough
        memory:
          guest: 128Gi
        firmware:
          bootloader:
            efi:
              secureBoot: false
        devices:
          disks:
          - {name: rootdisk, disk: {bus: virtio}}
          - {name: cloudinit, disk: {bus: virtio}}
          hostDevices:
          - {name: gpu5, deviceName: nvidia.com/H100}
          - {name: cx7, deviceName: mellanox.com/CX7}
          interfaces: [{name: default, masquerade: {}}]
      networks: [{name: default, pod: {}}]
      volumes:
      - {name: rootdisk, persistentVolumeClaim: {claimName: ubuntu-2404}}
      - name: cloudinit
        cloudInitNoCloud:
          userData: |
            #cloud-config
            ssh_pwauth: false
            users:
            - name: ubuntu
              sudo: ALL=(ALL) NOPASSWD:ALL
              shell: /bin/bash
              ssh_authorized_keys: ["<SSH_PUBKEY>"]
            packages: [pciutils, curl, wget, gnupg, ca-certificates, fio]
    ```
6.  Create the VM, and wait until it is ready:

    ```bash
    kubectl apply -f ~/kubevirt/cx7-ubuntu-vmi.yaml
    kubectl wait vmi/h100-gds --for=condition=Ready --timeout=120s
    ```
7.  Get the VM IP address, and then connect to the VM:

    ```bash
    kubectl get vmi h100-gds
    ssh ubuntu@<VMI_IP>
    ```
8.  In the VM, verify that both devices are visible and that the GPU has its large BAR mapped:

    ```bash
    lspci -nn | grep -iE "nvidia|mellanox"
    lspci -vv -s $(lspci | awk '/NVIDIA/{print $1}') | grep -i "Region"
    ```
9.  In the VM, load the `mlx5_ib` module, and verify the NIC:

    ```bash
    sudo modprobe mlx5_ib
    ls /sys/class/infiniband
    sudo ibstat
    ```

    The NIC uses the `mlx5_core` kernel driver. In the `ibstat` output, the port `State` is `Active`, the `Physical state` is `LinkUp`, and the `Rate` is `400`.
10. On the server, verify that the NIC is still bound to `vfio-pci` and that the server's own InfiniBand interface is unchanged:

    ```bash
    lspci -nnk -s <NIC_BDF>
    ip -br a show <HOST_IB_INTERFACE>
    ```

**What to do next**

[install-the-gds-software-in-the-vm.md](install-the-gds-software-in-the-vm.md "mention")

**Related topics**

[.](./ "mention")
