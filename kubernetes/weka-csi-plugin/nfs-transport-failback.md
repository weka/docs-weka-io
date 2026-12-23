---
description: >-
  Mount WEKA CSI volumes over NFS on Kubernetes nodes that cannot run a WEKA
  client by setting useNfs on the WekaClient.
---

# Configure NFS transport

Native WekaFS transport through a WEKA client provides the full performance and feature set. Use NFS transport when Kubernetes nodes cannot host a WEKA client, for example tenant-owned nodes or cloud instances without reservable CPU cores.

### How NFS transport works

When a WekaClient has `spec.useNfs: true`, the WEKA Operator deploys the CSI plugin for that WekaClient with NFS transport. The CSI plugin mounts volumes over NFS 4.1 from the IP addresses of an NFS interface group on the WEKA cluster. The Operator creates no WEKA client containers for this WekaClient, and the CSI pods use host networking. The `useNfs` field is immutable. To change the transport, create a new WekaClient.

By default, the CSI plugin does not create, change, or remove NFS client groups, rules, or exports. The WEKA cluster administrator creates them before workloads use the volumes. To let the CSI plugin manage them, set `manageNfsPermissions` in the WekaPolicy, as described later in this topic.

#### Considerations

{% hint style="danger" %}
As of version 2.5.0 and until further notice, publishing snapshot-backed volumes via NFS transport is not recommended. This is an open issue currently under investigation.
{% endhint %}

* Some features of the native WekaFS transport are not available over NFS.
* Quality of Service (QoS) is not supported.
* Kerberos authentication is not supported. Use NFS transport only on trusted networks.
* NFS transport supports only filesystems in the `Root` organization. For other organizations, use native WekaFS transport.
* A single Kubernetes node uses one transport at a time.
* Using an NFS load balancer that redirects connections to multiple WEKA servers (NFSv4 referrals) is not supported.
* The CSI plugin runs in host network mode when it uses NFS transport.
* Mount options in the StorageClass are translated to NFS equivalents. Unsupported options are ignored.

#### Scheduling workloads by transport

The CSI node plugin publishes the transport in the node topology label `topology.<driver-name>/transport`. Use a `nodeSelector` to place a workload on nodes with a specific transport. For the default driver `csi.weka.io`, the label is `topology.csi.weka.io/transport`.

```yaml
nodeSelector:
  topology.csi.weka.io/transport: nfs    # or wekafs
```

**Before you begin**

* WEKA Operator v1.16.4 or later with WEKA CSI Plugin v2.9.7 or later.
* The NFS protocol is configured on the WEKA cluster.
* An NFS interface group with at least one floating IP address exists on the WEKA cluster. For load sharing, assign at least one IP address per protocol server.
* The NFS interface group IP addresses are reachable from the Kubernetes nodes.
* In cloud deployments without floating IP addresses, set the `nfsTargetIps` key in the CSI API secret to the WEKA server IP addresses. See [storage-class-configurations.md](storage-class-configurations.md "mention").

### Prepare NFS permissions on the WEKA cluster

Every NFS export that the CSI plugin uses requires these settings:

| Setting      | Value                               | Reason                                                                        |
| ------------ | ----------------------------------- | ----------------------------------------------------------------------------- |
| Access       | Read-write (`--permission-type rw`) | Pods write to the volumes.                                                    |
| Root squash  | None (`--squash none`)              | Root squashing breaks CSI directory creation and `fsGroup` ownership changes. |
| NFS versions | `v3,v4`                             | The CSI plugin mounts with NFS 4.1.                                           |
| Path         | `/`                                 | The CSI plugin mounts the filesystem root.                                    |

#### Create the client group

1.  Create a client group for the Kubernetes nodes. The name `k8s-nodes` is an example.

    ```bash
    weka nfs client-group add k8s-nodes
    ```
2.  Add a rule that covers the IP addresses of every Kubernetes node that runs NFS pods, including the nodes of the CSI controller. A subnet rule also covers nodes that you add later.

    ```bash
    weka nfs rules add ip k8s-nodes 10.0.0.0/16
    ```

#### Export the shared filesystems

Export once each filesystem that holds many volumes:

* The filesystem of every directory-backed (`dir/v1`) StorageClass.
* The parent filesystem of every snapshot-backed StorageClass.

```bash
weka nfs permission add default k8s-nodes --path / --permission-type rw --squash none --supported-versions v3,v4
```

Every directory-backed and snapshot-backed volume on these filesystems is then covered.

#### Export filesystem-backed volumes

Each PVC of a filesystem-backed StorageClass (`weka/v2` without `filesystemName`) creates a new filesystem named `csivol-pvc-<uid>-<suffix>`. Each of these filesystems needs its own export before an NFS pod can mount it.

1.  Find the filesystem of the PVC:

    ```bash
    PV=$(kubectl -n <namespace> get pvc <pvc-name> -o jsonpath='{.spec.volumeName}')
    kubectl get pv $PV -o jsonpath='{.spec.csi.volumeHandle}' | sed -E 's#^(dir/v1|weka/v2)/##; s#[:/].*##'
    ```

    If the PVC is `Pending`, the PVC events show the filesystem name in a `NFS export missing` message.
2.  Export the filesystem:

    ```bash
    weka nfs permission add <csivol-pvc-filesystem> k8s-nodes --path / --permission-type rw --squash none --supported-versions v3,v4
    ```

    The PVC binds, or the pod starts, on the next retry.

{% hint style="warning" %}
WEKA does not delete a filesystem that is still exported. Before or after you delete a filesystem-backed PVC, remove its export:

`weka nfs permission remove <csivol-pvc-filesystem> k8s-nodes --path / -f`

Until you remove the export, the PV stays `Released` with a `VolumeFailedDelete` event. The CSI plugin retries the deletion and completes it after you remove the export.
{% endhint %}

### Enable NFS transport on a WekaClient

1.  Set `useNfs` in the WekaClient specification:

    ```yaml
    spec:
      useNfs: true
    ```
2.  Apply the WekaClient:

    ```bash
    kubectl apply -f wekaclient.yaml
    ```
3.  Verify that the CSI pods are running and that the nodes report NFS transport:

    ```bash
    kubectl get nodes -L topology.csi.weka.io/transport
    ```

### Let the CSI plugin manage NFS permissions

To let the CSI plugin create its own client group, add node rules, export new volumes, and remove exports when it deletes filesystem-backed volumes, set `manageNfsPermissions` in the configuration WekaPolicy. The setting applies to all WekaClients. If a configuration WekaPolicy already exists, add the `csi` keys to it.

```yaml
apiVersion: weka.weka.io/v1alpha1
kind: WekaPolicy
metadata:
  name: weka-configuration
  namespace: weka-operator-system
spec:
  payload:
    configurationPayload:
      csi:
        manageNfsPermissions: true
```

The Operator restarts the CSI controller and node pods within about a minute. If you delete the policy, the CSI plugin returns to administrator-managed permissions and leaves the client group and exports that it created.

{% hint style="info" %}
WEKA NFS servers evaluate permissions in list order. If multiple client groups are in use, make sure their IP address ranges do not overlap.
{% endhint %}

### Migrate from a standalone NFS CSI installation

By default, a standalone `csi-wekafs` installation in NFS mode uses the client group `WekaCSIPluginClients`. The steps to migrate depend on the driver name of that installation.

#### Default driver name

With the default `csi.weka.io` driver name, existing PVs keep working with the embedded CSI plugin. The embedded plugin uses the same client group, so the existing exports keep working.

1. Migrate the installation, which includes uninstalling the standalone release. See [Migrate standalone CSI to WEKA Operator-embedded](migrate-standalone-csi-to-weka-operator-embedded.md). Keep the CSI API secret, which the Helm chart does not manage.
2. To keep adding node rules and exports automatically, set `manageNfsPermissions: true` in the WekaPolicy.

#### Custom driver name

A driver name has the form `<csiGroup>.weka.io`. To keep a custom name, such as `nfs-csi.weka.io`, set `csiConfig.csiGroup` to the matching value, `nfs-csi`, and then migrate. Set it on the WekaClient that has `useNfs: true`, or on the WekaCluster if that WekaClient uses `targetCluster`.

If you do not set a matching group, existing PVs stay bound to their original CSI driver:

1. Keep the standalone release until all PVs that it provisioned are migrated or deleted.
2.  After the old volumes are gone, remove the remaining exports, rules, and the client group:

    ```bash
    weka nfs permission remove <filesystem> WekaCSIPluginClients --path / -f
    weka nfs rules remove ip WekaCSIPluginClients <ip>/255.255.255.255
    weka nfs client-group delete WekaCSIPluginClients -f
    ```

If new volumes still use a filesystem, add its `k8s-nodes` export before you remove the old one.
