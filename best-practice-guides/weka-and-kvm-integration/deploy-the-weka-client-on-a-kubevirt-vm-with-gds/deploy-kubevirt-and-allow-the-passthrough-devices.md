---
description: >-
  Install the KubeVirt operator and allow the GPU and NIC as host devices in the
  KubeVirt custom resource.
---

# Deploy KubeVirt and allow the passthrough devices

Install the KubeVirt operator on a Kubernetes cluster, and then register the GPU and NIC so that KubeVirt can assign them to a VM.

**Before you begin**

* Deploy a Kubernetes cluster with the distribution of your choice. The tested setup is a single-node kubeadm cluster on the server, with containerd and Calico.
* Verify that `/dev/kvm` exists (`crw-rw---- root:kvm`), that hardware virtualization is enabled, and that the `libvirtd` service on the server is inactive.
* Bind the GPU and NIC to `vfio-pci`. See [prepare-the-server-for-gpu-and-nic-passthrough.md](prepare-the-server-for-gpu-and-nic-passthrough.md "mention").

**Procedure**

1.  Install the KubeVirt operator:

    ```bash
    VERSION=$(curl -fsSL https://storage.googleapis.com/kubevirt-prow/release/kubevirt/kubevirt/stable.txt)
    kubectl apply -f https://github.com/kubevirt/kubevirt/releases/download/${VERSION}/kubevirt-operator.yaml
    kubectl -n kubevirt rollout status deploy/virt-operator --timeout=150s
    ```

    The operator shows 2/2 pods running.
2.  Create the KubeVirt custom resource, and wait until it is available:

    ```bash
    kubectl apply -f https://github.com/kubevirt/kubevirt/releases/download/${VERSION}/kubevirt-cr.yaml
    kubectl -n kubevirt wait kv kubevirt --for condition=Available --timeout=160s
    kubectl -n kubevirt get kv
    ```

    The `PHASE` column shows `Deployed`. The `virt-handler` daemon set and the `virt-api`, `virt-controller`, `virt-operator`, `virt-exportproxy`, and `virt-template-apiserver` pods run, and `virt-template-controller` runs.
3.  Enable the `HostDevices` feature gate, and allow the GPU and NIC. Replace the vendor and device IDs with the values that you recorded.

    ```bash
    kubectl -n kubevirt patch kubevirt kubevirt --type merge -p '{
      "spec":{"configuration":{
        "developerConfiguration":{"featureGates":["HostDevices"]},
        "permittedHostDevices":{"pciHostDevices":[
          {"pciVendorSelector":"10de:2330","resourceName":"nvidia.com/H100"},
          {"pciVendorSelector":"15b3:1021","resourceName":"mellanox.com/CX7"}]}}}}'
    ```
4.  Verify that the node advertises both resources:

    ```bash
    kubectl get node -o json | jq '.items[0].status.allocatable | with_entries(select(.key|test("nvidia|mellanox")))'
    ```

    Both resources show `1`. Only devices bound to `vfio-pci` are advertised.

**What to do next**

[create-a-kubevirt-vm-with-the-gpu-and-nic.md](create-a-kubevirt-vm-with-the-gpu-and-nic.md "mention")

**Related topics**

[.](./ "mention")
