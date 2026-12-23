---
description: >-
  Diagnose issues with the embedded WEKA CSI Plugin by checking the WekaClient
  CSI conditions, the CSI pods, and the CSI driver logs.
---

# Troubleshoot the CSI plugin

### Check the CSI deployment status

The WekaClient reports the CSI deployment in its status conditions.

```bash
kubectl get wekaclient <client-name> -n <namespace> -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}' | grep -i csi
```

| Condition                  | Meaning when `True`                                                      |
| -------------------------- | ------------------------------------------------------------------------ |
| `CsiDeployed`              | The Operator deployed the CSI controller and driver for this WekaClient. |
| `CsiNodeDaemonSetDeployed` | The CSI node DaemonSet for this WekaClient is deployed.                  |

If a condition is `False`, check the WEKA Operator logs:

```bash
kubectl get pods -n weka-operator-system
kubectl logs -n weka-operator-system <operator-controller-pod> | grep -i csi
```

### Check the CSI pods and resources

```bash
# CSI driver registered by the Operator
kubectl get csidriver

# CSI controller and node pods
kubectl get pods -A -o wide | grep -i csi

# StorageClasses, PVCs, and PVs
kubectl get sc
kubectl get pvc -A
kubectl get pv

# Details and events of a pod
kubectl describe pod <pod-name> -n <namespace>
```

### Collect CSI driver logs

The CSI controller and node pods run the following containers:

* Controller: `wekafs`, `csi-provisioner`, `csi-attacher`, `csi-resizer`, `csi-snapshotter`, and `liveness-probe`.
* Node: `wekafs`, `csi-registrar`, and `liveness-probe`.

The CSI pods run in the WEKA Operator namespace, and each WekaClient has its own CSI node DaemonSet. Collect the `wekafs` container log of the CSI node pod that runs on the affected node:

```bash
kubectl get ds -n weka-operator-system -l weka.io/mode=csi_node
kubectl get pods -n weka-operator-system -l component=<daemonset-name> -o wide | grep -w <node-name>
kubectl logs -n weka-operator-system -c wekafs <pod-name> > csi-node.log
```

Send the logs to the Customer Success Team.

### Common issues

#### CSI node pods do not run on some nodes

The Operator schedules the CSI node DaemonSet on the nodes of the WekaClient. Verify that the WekaClient `nodeSelector` matches the nodes that run workloads with WEKA volumes, and that the WekaClient containers run on those nodes.

#### Pods do not start after a WEKA client restart

When `csi.preventNewWorkloadOnClientContainerNotRunning` is `true` (default), the Operator prevents new workloads from being scheduled on a node while its WEKA client container is not running. Wait for the client container to return to `Running`.

#### PVC stays Pending with NFS transport

An NFS export is missing for the filesystem of the volume. See [nfs-transport-failback.md](nfs-transport-failback.md "mention").

#### PVC deletion fails with HTTP 403 on NFS

Deleting a PersistentVolumeClaim on an NFS-mounted filesystem returns HTTP 403 when the role of the cluster user in the CSI API secret cannot delete NFS permissions. The CSI plugin needs this permission when `manageNfsPermissions` is `true`.

**Resolution:** Upgrade the WEKA cluster to 5.1.31, 6.0.1, or later, where the CSI role can edit and delete NFS permissions.

#### Two CSI drivers after an Operator upgrade

Starting with WEKA Operator v1.16.4, `csi.installationEnabled` defaults to `true`. If a standalone `csi-wekafs` release is still installed, both drivers run. Complete the migration. See [migrate-standalone-csi-to-weka-operator-embedded.md](migrate-standalone-csi-to-weka-operator-embedded.md "mention").

### More examples

For advanced examples, see the [csi-wekafs examples](https://github.com/weka/csi-wekafs/tree/main/examples).
