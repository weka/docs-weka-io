---
description: >-
  Provision persistent volumes for Kubernetes workloads on WEKA filesystems
  using the CSI plugin that the WEKA Operator deploys and manages.
---

# Persistent storage with the WEKA CSI plugin

{% hint style="warning" %}
**Deprecated:** Standalone installation of the WEKA CSI Plugin using the `csi-wekafs` Helm chart is deprecated. Deploy and manage the CSI plugin through the WEKA Operator. A future release removes the standalone Helm chart. To move an existing standalone installation, see [migrate-standalone-csi-to-weka-operator-embedded.md](migrate-standalone-csi-to-weka-operator-embedded.md "mention").
{% endhint %}

The WEKA CSI Plugin implements the Container Storage Interface (CSI) standard. It connects Kubernetes workloads to WEKA filesystems through the WEKA client that runs on each Kubernetes node, and it provisions persistent volumes on the WEKA cluster using the WEKA REST API.

<details>

<summary>What is the CSI Plugin standard?</summary>

The CSI (Container Storage Interface) Plugin is a standardized interface that enables container orchestration platforms, such as Kubernetes, to interact with different storage systems in a vendor-agnostic manner. CSI was introduced to address the challenges of integrating and managing storage in containerized environments.

For more details, see the [CSI standard specifications](https://github.com/container-storage-interface/spec/blob/master/spec.md).

</details>

### How the WEKA Operator deploys the CSI plugin

The WEKA Operator deploys the CSI plugin as part of each WekaClient custom resource. The Operator Helm value `csi.installationEnabled` controls the deployment. Starting with WEKA Operator v1.16.4, the default value is `true`.

The Operator creates and manages the following components:

* **CSI controller:** A Deployment that handles volume creation, deletion, expansion, and snapshots.
* **CSI node plugin:** A DaemonSet that mounts volumes into pods. The Operator schedules it on the same nodes as the WekaClient containers.
* **CSI API secret:** A Kubernetes secret with the WEKA cluster API endpoints and the credentials of a dedicated user with the CSI role. For a WekaClient that uses `targetCluster`, the Operator creates the secret `weka-csi-<wekacluster-name>` in the WekaCluster namespace.
* **StorageClass:** For a WekaClient that uses `targetCluster`, the Operator creates two directory-backed StorageClasses on the `default` filesystem: `weka-<csiGroup>-default` and `weka-<csiGroup>-default-forcedirect`. Dots in the group name become dashes. For a WekaClient that uses `joinIpPorts`, create the secret and the StorageClasses manually.

The Operator upgrades the CSI plugin together with the Operator. You do not install or upgrade a separate Helm chart.

### Features

* Static and dynamic volume provisioning.
* Volumes backed by a directory, a filesystem, or a writable snapshot of an existing filesystem.
* Access modes `ReadWriteMany`, `ReadWriteOnce`, and `ReadOnlyMany`.
* Volume expansion, snapshots, and volume cloning.
* Quota enforcement on directory-backed, filesystem-backed, and snapshot-backed persistent volumes.
* Topology-aware volume provisioning.
* SELinux support.
* NFS transport for Kubernetes nodes that cannot run a WEKA client.

### Interoperability

| Component        | Requirement                                                                           |
| ---------------- | ------------------------------------------------------------------------------------- |
| WEKA Operator    | v1.16.4 or later. Use v1.17.3 or later for new deployments.                           |
| WEKA CSI Plugin  | Bundled with the WEKA Operator. WEKA Operator v1.17.3 bundles WEKA CSI Plugin v2.9.7. |
| WEKA cluster     | 4.2 or later for all features.                                                        |
| Security modules | SELinux is supported. AppArmor for Ubuntu is not supported.                           |

### Configure and use the CSI plugin

| Task                                                                 | Topic                                                                                                                                    |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Review the Operator settings that control the CSI plugin.            | [embedded-csi-plugin-configuration-reference.md](embedded-csi-plugin-configuration-reference.md "mention")                               |
| Create StorageClasses and the API secret for external WEKA clusters. | [storage-class-configurations.md](storage-class-configurations.md "mention")                                                             |
| Set mount options per StorageClass.                                  | [tailor-your-storage-class-configuration-with-mount-options.md](tailor-your-storage-class-configuration-with-mount-options.md "mention") |
| Provision volumes and mount them in pods.                            | [dynamic-and-static-provisioning.md](dynamic-and-static-provisioning.md "mention")                                                       |
| Restrict volumes to zones.                                           | [configure-topology-aware-volume-provisioning.md](configure-topology-aware-volume-provisioning.md "mention")                             |
| Create and restore volume snapshots.                                 | [create-a-volume-snapshot.md](create-a-volume-snapshot.md "mention")                                                                     |
| Run the CSI plugin on SELinux-enabled nodes.                         | [add-selinux-support.md](add-selinux-support.md "mention")                                                                               |
| Mount volumes over NFS on nodes without a WEKA client.               | [nfs-transport-failback.md](nfs-transport-failback.md "mention")                                                                         |
| Diagnose CSI issues.                                                 | [troubleshooting.md](troubleshooting.md "mention")                                                                                       |
| Move a standalone `csi-wekafs` installation to the Operator.         | [migrate-standalone-csi-to-weka-operator-embedded.md](migrate-standalone-csi-to-weka-operator-embedded.md "mention")                     |
