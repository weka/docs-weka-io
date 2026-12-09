---
description: >-
  Configure the static CPU Manager to reserve system cores and assign exclusive
  cores to Guaranteed pods.
---

# Partition CPUs with the static CPU manager

Configure the static CPU Manager to assign exclusive workload cores to Guaranteed pods with integer CPU requests.

The kubelet, container runtime, and server daemons run on the reserved system CPUs. Kernel threads do not obey CPU sets. Without this control, no CPUs are pinned, and the other controls have no system set to point at.

**Before you begin**

* Ensure you can update and restart the kubelet configuration on every target server.
* Identify the CPU IDs for the system reservation. On servers with SMT, identify every sibling CPU ID.

**Procedure**

1. In the kubelet configuration file, set `cpuManagerPolicy` to `static` and reserve whole physical cores with `reservedSystemCPUs`.

```yaml
cpuManagerPolicy: static
reservedSystemCPUs: "0,96"      # first core of each NUMA node + its sibling
```

The kubelet configuration has no runtime form.

For an arm64 server without SMT, reserve one CPU from each physical core:

```yaml
cpuManagerPolicy: static
reservedSystemCPUs: "0,72"      # first core of each NUMA node (no SMT: no siblings)
```

2.  Optional: If Kubernetes supports `strict-cpu-reservation`, enable it to keep Burstable and BestEffort pods off the reserved CPUs.

    `strict-cpu-reservation` is alpha in Kubernetes v1.32. Check its graduation status before use.

```yaml
featureGates:
  CPUManagerPolicyOptions: true
  CPUManagerPolicyAlphaOptions: true      # drop once graduated
cpuManagerPolicyOptions:
  strict-cpu-reservation: "true"
```

3. On each server, remove the existing CPU Manager state after changing the policy or its options.

```shell
rm /var/lib/kubelet/cpu_manager_state
```

4. On each server, restart the kubelet.

```shell
systemctl restart kubelet
```

5. Verify that the kubelet configuration contains the static policy and system reservation.

```shell
grep -E "cpuManagerPolicy|reservedSystemCPUs" /var/lib/kubelet/config.yaml
```

6.  Verify that every reserved CPU includes all sibling CPUs for its physical core.

    On a server with SMT, the following example confirms that CPUs `0` and `96` are siblings:

```shell
for c in 0 96; do cat /sys/devices/system/cpu/cpu$c/topology/thread_siblings_list; done | sort -u
```

The output must be `0,96`. On the arm64 example, confirm each reserved CPU separately:

```shell
for c in 0 72; do cat /sys/devices/system/cpu/cpu$c/topology/thread_siblings_list; done | sort -u
```

7. Verify the CPU Manager allocation state.

```shell
python3 -c 'import json
d=json.load(open("/var/lib/kubelet/cpu_manager_state"))
print("shared:", d["defaultCpuSet"])
print("exclusive:", sorted({c for e in d["entries"].values() for v in e.values() for c in [v]}))'
```

If a reserved CPU sibling appears in an exclusive workload set, update `reservedSystemCPUs` and drain the server. The kubelet releases the sibling when it admits the workload again.

**What to do next**

Continue with [weka-operator-full-deployment-workflow.md](../kubernetes/weka-operator-deployments/weka-operator-full-deployment-workflow.md "mention").

**Related topics**

[weka-operator-best-practices.md](../kubernetes/weka-operator-deployments/weka-operator-best-practices.md "mention")
