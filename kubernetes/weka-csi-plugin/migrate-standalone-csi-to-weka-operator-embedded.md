---
description: >-
  Migrate the CSI plugin to the WEKA Operator to centralize cluster management
  and streamline future updates.
---

# Migrate standalone CSI to WEKA Operator-embedded

### Unified CSI management

The standalone WEKA CSI Plugin is a separate Helm release (`csi-wekafs`). Its lifecycle, including updates and configuration changes, requires independent management of that release. Standalone installation is deprecated.

With the Operator-embedded deployment, the WEKA Operator deploys and upgrades the CSI plugin as part of each WekaClient. During the migration, the Operator takes over CSI management without affecting existing PersistentVolumes (PVs) or PersistentVolumeClaims (PVCs).

{% hint style="warning" %}
Starting with WEKA Operator v1.16.4, `csi.installationEnabled` defaults to `true`. If you upgrade the Operator to v1.16.4 or later while the standalone plugin is installed, both CSI drivers run at the same time. Before the upgrade, either uninstall the standalone plugin or set `csi.installationEnabled=false` until you complete this procedure.
{% endhint %}

### Operational impact

* **Volume integrity:** Existing PVCs and PVs remain intact. Uninstalling the standalone plugin only prevents new volume provisioning and mounting until the migration completes.
* **Management availability:** CSI operations, such as creating or deleting PVCs and gathering metrics, are blocked until the embedded CSI plugin is active.

### Migration considerations

* **Mixed mount environments:** Kubernetes clusters that combine stateless client mounts outside CSI with CSI mounts and Operator-managed clients do not support non-disruptive upgrades. Use reboot-based upgrades, or manually unmount and remount volumes during the client provisioning cycle.
* **Agent removal:** The WEKA agent cannot be removed from a server while active mounts are present. Plan agent removal only after unmounting all volumes or during a coordinated maintenance window.
* **NFS transport:** The embedded CSI plugin does not manage NFS permissions by default. Prepare NFS client groups and exports before you migrate a standalone installation that uses NFS transport. See [nfs-transport-failback.md](nfs-transport-failback.md "mention").

{% hint style="warning" %}
Avoid direct mounts on Kubernetes servers outside the CSI plugin. Direct mounts can cause issues during upgrades and server reboots.
{% endhint %}

### Migrate the CSI plugin

**Before you begin**

* **Operator version:** Use WEKA Operator v1.17.3 or later.
* **Original installation:** The standalone CSI plugin was installed using the `csi-wekafs` Helm chart.
* **Legacy volumes:** Legacy persistent volumes are migrated to API-based volumes. The embedded CSI plugin does not support `legacyVolumeSecretName`. See [upgrade-legacy-persistent-volumes-for-capacity-enforcement.md](../../appendices/standalone-csi-plugin-deprecated/upgrade-legacy-persistent-volumes-for-capacity-enforcement.md "mention").
* **Value mapping:** Every standalone value that you set has an embedded equivalent. Compare your standalone values with [embedded-csi-plugin-configuration-reference.md](embedded-csi-plugin-configuration-reference.md "mention"). If a value has no equivalent, contact the Customer Success Team before you migrate.
* **Maintenance window:** A maintenance window is scheduled to account for a potential IO stall during the CSI cutover.
* **Backups:** The Helm values of the Operator and the CSI plugin are backed up.

```bash
helm get values weka-operator -n weka-operator-system > operator-values.yaml
helm get values csi-wekafs -n <csi-namespace> > csi-wekafs-values.yaml
```

**Procedure**

1. **Upgrade the Operator:** Upgrade the WEKA Operator to v1.17.3 or later with `csi.installationEnabled=false`, so the embedded CSI plugin does not start next to the standalone plugin.
2. **Map the standalone values:** Translate each value in `csi-wekafs-values.yaml` to its Operator Helm value, WekaPolicy key, or WekaClient field. See [embedded-csi-plugin-configuration-reference.md](embedded-csi-plugin-configuration-reference.md "mention").
3. **Create the values file:** Copy `operator-values.yaml` to `operator-values-csi.yaml`, and add the Operator Helm values to the copy.
4. **Apply the remaining values:** Set the mapped WekaPolicy keys in the configuration WekaPolicy, and set the mapped fields in each WekaClient.
5.  **Uninstall the standalone CSI:** Remove the Helm-based CSI installation.

    ```bash
    helm uninstall csi-wekafs -n <csi-namespace>
    ```
6.  **Configure the CSI group name:** Keep the `csi.weka.io` driver name, so existing StorageClasses and PVs work without modification. The driver name is `<csiGroup>.weka.io`. For a WekaClient that uses `targetCluster`, set the group on the WekaCluster. For a WekaClient that uses `joinIpPorts`, the default group is already `csi`. Set it on the WekaClient only if the standalone installation used a different driver name.

    ```yaml
    spec:
      csiConfig:
        csiGroup: csi
    ```
7.  **Enable the embedded CSI:** Upgrade the Operator release with the embedded CSI plugin enabled and your existing values.

    ```bash
    helm upgrade weka-operator <chart> -n weka-operator-system -f operator-values-csi.yaml --set csi.installationEnabled=true
    ```
8. **Verify the deployment:** Validate the status of the migration and all components.

| Check                            | Command                                                                           | Expected result                                               |
| -------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| CSI conditions on the WekaClient | `kubectl get wekaclient <name> -n <namespace> -o jsonpath='{.status.conditions}'` | `CsiDeployed` and `CsiNodeDaemonSetDeployed` are `True`.      |
| CSI driver                       | `kubectl get csidriver`                                                           | `csi.weka.io` is listed.                                      |
| CSI node pods                    | `kubectl get ds -n weka-operator-system -l weka.io/mode=csi_node`                 | Each WekaClient has a CSI node DaemonSet with all pods ready. |
| StorageClasses                   | `kubectl get storageclass`                                                        | Existing StorageClasses use the `csi.weka.io` provisioner.    |
| Existing volumes                 | `kubectl get pv,pvc -A`                                                           | PVs and PVCs are `Bound`.                                     |

### Roll back the migration

If the embedded CSI plugin does not become ready:

1.  Disable the embedded CSI plugin:

    ```bash
    helm upgrade weka-operator <chart> -n weka-operator-system -f operator-values.yaml --set csi.installationEnabled=false
    ```
2.  Reinstall the standalone plugin with the saved values:

    ```bash
    helm install csi-wekafs csi-wekafs/csi-wekafsplugin -n <csi-namespace> -f csi-wekafs-values.yaml
    ```
3. Contact the Customer Success Team with the Operator and CSI logs. See [troubleshooting.md](troubleshooting.md "mention").
