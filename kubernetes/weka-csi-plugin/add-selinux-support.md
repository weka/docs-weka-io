---
description: >-
  Run the WEKA CSI Plugin on SELinux-enabled Kubernetes nodes by installing the
  WEKA SELinux policy and setting the SELinux mode of the embedded CSI plugin.
---

# Configure SELinux support

Security-Enhanced Linux (SELinux) is a Linux kernel security module that enforces access control policies, including mandatory access control (MAC). The WEKA CSI Plugin labels volume mounts so that pods can access them on SELinux-enabled nodes.

### SELinux modes

The WEKA Operator Helm value `csi.selinuxSupport` sets the SELinux mode of the embedded CSI plugin.

| Mode             | Behavior                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| `auto` (default) | The Operator enables SELinux support for a WekaClient when any of its nodes has SELinux enabled. |
| `enforced`       | The CSI plugin always applies SELinux contexts to volume mounts.                                 |
| `off`            | The CSI plugin never applies SELinux contexts.                                                   |

If one WekaClient spans SELinux-enabled and non-SELinux nodes, `auto` enables SELinux support for all of its nodes. To change this, set `enforced` or `off` explicitly, or split the nodes into separate WekaClients.

### Install the WEKA SELinux policy

Install the policy on every SELinux-enabled Kubernetes node.

1.  Copy the SELinux policy file to each node. Clone the WEKA CSI Plugin GitHub repository, or copy the contents of its `selinux` directory to the node.

    ```bash
    git clone https://github.com/weka/csi-wekafs.git
    ```
2.  Apply the policy:

    ```bash
    semodule -i csi-wekafs.cil
    ```
3.  Verify that the policy is applied:

    ```bash
    semodule -l | grep wekafs
    ```

    Example output:

    ```
    csi-wekafs
    ```

    If the installation fails, contact the Customer Success Team.

{% hint style="info" %}
On OpenShift, the WEKA Operator installs the WEKA SELinux policy automatically as a MachineConfig on the machine config pools listed in the Helm value `ocpCompatibility.csi.machineConfigLabels` (default `worker` and `master`). You do not need to install the policy manually. See [weka-operator-on-openshift.md](../weka-operator-deployments/weka-operator-on-openshift.md "mention").
{% endhint %}

### Set the SELinux mode of the CSI plugin

1.  Retrieve the current Helm values of the WEKA Operator:

    ```bash
    helm get values weka-operator -n weka-operator-system
    ```
2.  Upgrade the WEKA Operator with the SELinux mode and your existing values:

    ```bash
    helm upgrade weka-operator <chart> -n weka-operator-system --reuse-values --set csi.selinuxSupport=enforced
    ```

    Changing the mode restarts the CSI node pods.

### Test the CSI plugin on SELinux-enabled nodes

1. Create a StorageClass and a PVC. See [dynamic-and-static-provisioning.md](dynamic-and-static-provisioning.md "mention").
2. Deploy a DaemonSet that writes to the PVC from every node. For an example, see [csi-daemonset.app-on-dir-api.yaml](https://github.com/weka/csi-wekafs/blob/main/examples/dynamic_directory/csi-daemonset.app-on-dir-api.yaml).
3.  Monitor the pod logs. Expect no output.

    ```bash
    kubectl logs -f -l app=csi-daemonset-app-on-dir-api
    ```

    A repeating `Permission denied` message indicates a misconfigured node:

    ```
    /bin/sh: can't create /data/csi-wekafs-test-api-gldmk.txt: Permission denied
    ```
4.  Find the node that runs the failing pod:

    ```bash
    kubectl get pod <pod-name> -o wide
    ```
5.  On that node, verify that the WEKA SELinux policy is installed:

    ```bash
    semodule -l | grep wekafs
    ```

    * If the output is empty, install the WEKA SELinux policy as described in this topic.
6. If the policy is installed and the error continues, set `csi.selinuxSupport` to `enforced`.
7. If the issue persists, collect the CSI node logs from the node and contact the Customer Success Team. See [troubleshooting.md](troubleshooting.md "mention").
