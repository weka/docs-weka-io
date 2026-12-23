---
description: Explore the WEKA Operator settings that configure the embedded CSI plugin.
---

# Embedded CSI plugin configuration reference

Configure the embedded CSI plugin in three places: Helm values on the `weka-operator` release, the operator-wide WekaPolicy, and the `csiConfig` section of each WekaClient. This reference also maps the values of a standalone `csi-wekafs` installation to their Operator equivalents.

{% hint style="info" %}
The values in this reference apply to WEKA Operator v1.17.3. To check the defaults of your release, run `helm show values` on the `weka-operator` chart version you use.
{% endhint %}

### Operator Helm values

Set these values on the `weka-operator` Helm release.

| Value                                               | Default                     | Description                                                                                                                                                                                                              |
| --------------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `csi.installationEnabled`                           | `true` (v1.16.4 and later)  | Deploys the embedded CSI plugin. Earlier releases default to `false`.                                                                                                                                                    |
| `csi.storageClassCreationDisabled`                  | `false`                     | Prevents the Operator from creating the default StorageClasses.                                                                                                                                                          |
| `csi.selinuxSupport`                                | `auto`                      | SELinux mode. `auto` enables SELinux support for a WekaClient when any of its nodes has SELinux enabled, `enforced` always applies SELinux contexts to volume mounts, and `off` never applies them.                      |
| `csi.kubeletPath`                                   | `/var/lib/kubelet`          | Kubelet path, for Kubernetes distributions that do not use the default path.                                                                                                                                             |
| `csi.allowMountOptionOverrides`                     | `false`                     | Allows PVC and pod annotations to override StorageClass mount options. Any principal that can create a PVC or pod in a namespace can then influence mount behavior. Changing this value restarts the CSI node DaemonSet. |
| `csi.logLevel`                                      | `5`                         | CSI driver log level.                                                                                                                                                                                                    |
| `csi.hostNetwork`                                   | `false`                     | Runs the CSI pods with host networking.                                                                                                                                                                                  |
| `csi.preventNewWorkloadOnClientContainerNotRunning` | `true`                      | Prevents scheduling new workloads on a node while its WEKA client container is not running.                                                                                                                              |
| `csi.controller.resources.<container>`              | See the chart values        | Requests and limits for the controller containers: `wekafs`, `csiAttacher`, `csiProvisioner`, `csiResizer`, `csiSnapshotter`, and `livenessProbe`.                                                                       |
| `csi.node.resources.<container>`                    | See the chart values        | Requests and limits for the node containers: `wekafs`, `livenessProbe`, and `csiRegistrar`.                                                                                                                              |
| `csi.image` and the sidecar image values            | Pinned per Operator release | Image overrides. Change these only when the WEKA Customer Success Team instructs you to.                                                                                                                                 |

### WekaPolicy settings

Set operator-wide CSI settings in the configuration WekaPolicy, under `spec.payload.configurationPayload.csi`. The Operator uses one configuration WekaPolicy for all operator-wide settings. If it already exists, add the `csi` keys to it.

| Key                    | Default | Description                                                                                                                                                         |
| ---------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `metricsEnabled`       | `true`  | Enables the CSI plugin metrics endpoints. Disable it to avoid port conflicts when the CSI pods use host networking.                                                 |
| `fsGroupPolicy`        | `File`  | The CSIDriver `fsGroupPolicy`. Possible values: `File`, `None`, and `ReadWriteOnceWithFSType`. You cannot change it on an existing CSI driver.                      |
| `manageNfsPermissions` | `false` | When `true`, the CSI plugin creates and removes NFS client groups, rules, and exports for NFS transport. When `false`, the WEKA cluster administrator manages them. |

Example:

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
        metricsEnabled: true
        fsGroupPolicy: File
        manageNfsPermissions: false
```

### WekaClient fields

Set per-client CSI settings in the WekaClient custom resource.

| Field                                                               | Description                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `spec.csiConfig.csiGroup`                                           | CSI driver group for a WekaClient that uses `joinIpPorts`. The driver name is `<csiGroup>.weka.io`, and the default group is `csi`. For a WekaClient that uses `targetCluster`, set `spec.csiConfig.csiGroup` on the WekaCluster instead. Its default is `<cluster-name>.<namespace>`. Set the group to `csi` to keep the `csi.weka.io` driver name of a standalone installation. |
| `spec.csiConfig.disableControllerCreation`                          | Prevents this WekaClient from creating a CSI controller.                                                                                                                                                                                                                                                                                                                          |
| `spec.csiConfig.advanced.enforceTrustedHttps`                       | Verifies the WEKA cluster HTTPS certificate. By default, the embedded CSI plugin does not verify the certificate.                                                                                                                                                                                                                                                                 |
| `spec.csiConfig.advanced.skipGarbageCollection`                     | When a directory-backed volume is deleted, moves its contents to trash and skips the background purge.                                                                                                                                                                                                                                                                            |
| `spec.csiConfig.advanced.nodeLabels`, `nodeTolerations`             | Labels and tolerations for the CSI node pods.                                                                                                                                                                                                                                                                                                                                     |
| `spec.csiConfig.advanced.controllerLabels`, `controllerTolerations` | Labels and tolerations for the CSI controller pods.                                                                                                                                                                                                                                                                                                                               |
| `spec.useNfs`                                                       | Deploys the CSI plugin with NFS transport for this WekaClient. Requires WEKA CSI Plugin v2.9.7 or later. See [nfs-transport-failback.md](nfs-transport-failback.md "mention").                                                                                                                                                                                                    |

{% hint style="info" %}
The `csiConfig` section is in alpha state. Field names can change in future releases.
{% endhint %}

### Standalone to embedded value mapping

Use this table to move the values of a standalone `csi-wekafs` installation to the WEKA Operator.

| Standalone `csi-wekafs` value                                                        | Embedded equivalent                                                                                                      |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `helm install csi-wekafs`                                                            | `csi.installationEnabled: true` (default in v1.16.4 and later)                                                           |
| `csiDriverName`                                                                      | WekaClient or WekaCluster `spec.csiConfig.csiGroup`                                                                      |
| `selinuxSupport` (`enforced`, `mixed`, `off`)                                        | `csi.selinuxSupport` (`auto`, `enforced`, `off`). There is no `mixed` mode.                                              |
| `selinuxNodeLabel`                                                                   | No equivalent. In `auto` mode, the Operator enables SELinux support when any node of the WekaClient has SELinux enabled. |
| `kubeletPath`                                                                        | `csi.kubeletPath`                                                                                                        |
| `pluginConfig.allowMountOptionOverrides`                                             | `csi.allowMountOptionOverrides`                                                                                          |
| `logLevel`                                                                           | `csi.logLevel`                                                                                                           |
| `hostNetwork`                                                                        | `csi.hostNetwork`                                                                                                        |
| `controller.*` and `node.*` resources                                                | `csi.controller.resources` and `csi.node.resources`                                                                      |
| `nodeSelector` and `tolerations` of the CSI pods                                     | Inherited from the WekaClient. Use `spec.csiConfig.advanced` for extra labels and tolerations.                           |
| `pluginConfig.allowInsecureHttps`                                                    | Default behavior. To verify certificates, set `spec.csiConfig.advanced.enforceTrustedHttps: true`.                       |
| `pluginConfig.skipGarbageCollection`                                                 | WekaClient `spec.csiConfig.advanced.skipGarbageCollection`                                                               |
| `pluginConfig.fsGroupPolicy`                                                         | WekaPolicy `configurationPayload.csi.fsGroupPolicy`                                                                      |
| `metrics.enabled`                                                                    | WekaPolicy `configurationPayload.csi.metricsEnabled`                                                                     |
| `pluginConfig.mountProtocol.useNfs`                                                  | WekaClient `spec.useNfs`                                                                                                 |
| `pluginConfig.mountProtocol.manageNfsPermissions`                                    | WekaPolicy `configurationPayload.csi.manageNfsPermissions`. The embedded default is `false`.                             |
| `pluginConfig.mountProtocol.interfaceGroupName`, `nfsClientGroupName`                | No equivalent. The WEKA cluster administrator creates the NFS client group and exports.                                  |
| `controller.maxConcurrentRequests`, `controller.concurrency.*`, `node.concurrency.*` | No equivalent. The Operator uses the plugin defaults.                                                                    |
| `legacyVolumeSecretName`                                                             | No equivalent. Migrate legacy volumes before you move to embedded CSI.                                                   |
