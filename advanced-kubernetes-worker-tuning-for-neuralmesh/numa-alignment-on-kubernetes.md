---
description: >-
  Decide how a NeuralMesh pod's exclusive cores are placed across the NUMA nodes
  of a Kubernetes worker.
---

# NUMA alignment on Kubernetes

NUMA alignment is separate from the CPU isolation controls. Once the system set is reserved, NUMA alignment decides how a NeuralMesh pod's exclusive cores are placed across the node's NUMA nodes.

### Single NUMA node

Every core is local to the one node, so there is nothing to spread. Keep each NeuralMesh container on that node. Bind by NUMA to make the placement explicit and to stop a pod's cores from straddling nodes if the hardware later grows a second node.

#### Operator (WekaCluster and WekaClient)

Bind the pod to one NUMA node:

```yaml
spec:
  numa:
    single: true
    region: 0        # NUMA node to bind to
```

#### Node agent (WekaPolicy)

WEKA Operator v1.17 and later manages the node agent DaemonSet and reads its settings from a WekaPolicy. Earlier releases use the Helm value `nodeAgent.devicePlugin.enabled`.

{% hint style="warning" %}
**Important:** Before upgrading from an earlier release, remove `nodeAgent.devicePlugin.enabled`. The chart fails when any `nodeAgent` value is set. Do not use `--reuse-values`. Pass `--set nodeAgent=null` instead.
{% endhint %}

The node agent provisions the NUMA extended resource the pod requests. Enable its device plugin in the configuration WekaPolicy:

```yaml
apiVersion: weka.weka.io/v1alpha1
kind: WekaPolicy
metadata:
  name: weka-configuration
  namespace: weka-operator-system
spec:
  payload:
    configurationPayload:
      nodeAgent:
        devicePlugin:
          enabled: true
```

#### Kubelet

Use the static CPU manager plus a topology policy:

```yaml
cpuManagerPolicy: static
topologyManagerPolicy: restricted
topologyManagerPolicyOptions:
  max-allowable-numa-nodes: "34"   # raise above the node's NUMA-node count
```

#### Hugepages

Provision (pre-boot) at least twice what one WekaClient uses. The client draws hugepages from a single NUMA node and fails if that node is short. Read the exact request from a running pod.

#### Topology manager policy

The topology manager policy governs how strictly a pod's resources are held to one NUMA node.

| Policy             | Behavior                                                                                                                                                                                                  |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `single-numa-node` | Hard requirement: admits the pod only if all its resources fit one NUMA node, else the pod fails admission. Conflicts with the GPU operator, which hints multiple NUMA nodes.                             |
| `restricted`       | Admits only when the allocation matches the NUMA alignment the hint providers agree on; fails admission if the hints cannot be met. **Recommended.** Enforces alignment without the single-node hard cap. |
| `best-effort`      | Prefers one NUMA node but admits the pod anyway if it cannot, so there are no admission failures and it coexists with the GPU operator, at the cost of NeuralMesh occasionally landing split.             |

Use `restricted`. Switch to `best-effort` on GPU nodes, where the GPU operator's multi-NUMA hint would otherwise block admission.

### Multiple NUMA nodes

The static CPU manager packs a pod's exclusive cores into one NUMA node whenever the topology manager is active, and moves to a second node only when one node cannot satisfy the request. It has no option to split cores evenly on demand: `distribute-cpus-across-numa=true` does not produce the split.

#### Recommended: spread by container type

Binding each NeuralMesh container type to a different NUMA node is the only embedded-Kubernetes option that gives both exclusivity and spread. On a converged node, bind each type to its own node and match core counts, for example:

```
drive containers   -> NUMA 1
compute containers -> NUMA 0
client             -> NUMA 1
```

Use the per-workload `spec.numa.single: true` and `region: binding` described under Single NUMA node, with the region chosen for each container type, plus the same topology manager policy.

#### If per-container-type binding does not fit the deployment

A general-purpose distributor exists: the custom NRI plugin `weka/nri-cpuset`. It works today. It distributes by explicit core index, coexists with the standard integer-core exclusive syntax, and is controllable per pod by annotation. It is node-level (it resolves cores after the pod is scheduled), so a pod can schedule and then fail to create on an allocation conflict.

**Related topics**

[Partition CPUs with the static CPU manager](partition-cpus-with-the-static-cpu-manager.md): Reserve the system set that NUMA alignment builds on.
