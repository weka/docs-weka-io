---
description: >-
  Partition worker CPUs into system and workload sets to keep kernel and host
  work off NeuralMesh busy-poll cores.
---

# Advanced Kubernetes worker tuning for NeuralMesh

Use this configuration on Kubernetes nodes that run exclusively pinned 100%-poll NeuralMesh workloads alongside general workloads with the static CPU manager. NeuralMesh poller placement is decided at pod admission, not at boot.

## CPU partition model

Separate the CPUs into a system set and a workload set. Reserve enough CPUs for the system set before configuring the controls.

### System and workload sets

**System set:** CPUs that run kernel threads and server daemons.

**Workload set:** CPUs that run Kubernetes workloads, including exclusively pinned NeuralMesh busy-poll cores.

### Why reserve system CPUs

Kernel work assigned to a busy-poll CPU queues behind the NeuralMesh poll thread. NeuralMesh uses `SCHED_OTHER` with nice value 0. Kernel work is delayed by tens of milliseconds per wakeup, not indefinitely starved. Processes waiting on that work, including filesystem lock holders, are also delayed.

### System set size

The examples reserve one physical core for simplicity. This is a minimum, not a recommendation. Reserve as many cores as the server can spare, up to about 16. This prevents kernel threads, server daemons, interrupts, and workqueues from contending for one core. Validation used one reserved core. Production systems should reserve more and monitor system-set CPUs.

Sample per-core usage:

```shell
mpstat -P 0,96 1
```

`0,96` is the list of CPUs to report (here the reserved system set; pass the CPUs actually reserved on the node), and `1` is the refresh interval in seconds. Sustained high `%usr` or `%sys` on these cores means the system set is undersized. Add cores.

### Example systems

These examples reserve the first physical core in each NUMA node for the system set.

* **x86 with SMT:** This server has 96 physical cores, 192 hardware threads, one socket, and one NUMA node. Threads N and N+96 are siblings, as shown by `lscpu` and `thread_siblings_list`. The system set contains CPU 0 and its sibling, CPU 96.
* **arm64 without SMT:** This server has 144 cores, no SMT, and a socket pair. Each CPU is a complete core. Two NUMA nodes contain CPUs: node0 contains CPUs 0-71, and node1 contains CPUs 72-143. Additional NUMA nodes contain memory only. The system set contains CPU 0 and CPU 72. No sibling CPUs need adding.

| Value                   | Used by                                             | x86 example                                             | arm64 example                                  |
| ----------------------- | --------------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------- |
| System set (CPU list)   | kubelet, GRUB `irqaffinity`, and `/proc/irq` writes | `0,96`                                                  | `0,72`                                         |
| Workload set (CPU list) | irqbalance exclusion                                | `1-95,97-191`                                           | `1-71,73-143`                                  |
| System set (hex mask)   | workqueue CPU mask and `default_smp_affinity`       | `00000000,00000000,00000001,00000000,00000000,00000001` | `00000000,00000000,00000100,00000000,00000001` |
| System set (systemd)    | space-separated `CPUAffinity`                       | `0 96`                                                  | `0 72`                                         |
| All CPUs (CPU list)     | container runtime `CPUAffinity` drop-in             | `0-191`                                                 | `0-143`                                        |

The related topics use the x86 example values. For the arm64 example, use the values in the arm64 column.

## How the hex mask is built

Each CPU maps to one bit in the mask. Set bit N to include CPU N. Write the mask as comma-separated, 32-bit hexadecimal words, ordered from the highest word to the lowest.

* **x86 example: 192 CPUs and six words:** CPU 0 sets bit 0 in word 0, the final group: `00000001`. CPU 96 sets bit 0 in word 3 because `96 / 32 = 3` and `96 % 32 = 0`. Word 3 is the fourth group from the end and has the value `00000001`. All other words are zero.
* **arm64 example: 144 CPUs and five words:** CPU 0 sets bit 0 in word 0, the final group: `00000001`. CPU 72 sets bit 8 in word 2 because `72 / 32 = 2` and `72 % 32 = 8`. Word 2 is the third group from the end and has the value `00000100`. All other words are zero.

### Discover the node's values

Discover the topology of the node, then print the chosen system set in all formats.

```shell
# topology: NUMA + sibling pairs
lscpu -e=CPU,NODE,CORE
grep . /sys/devices/system/node/node*/cpulist   # NUMA numbering varies; memory-only
                                                # nodes (GPU/CXL) list no CPUs - use
                                                # only nodes with a non-empty cpulist
cat /sys/devices/system/cpu/cpu0/topology/thread_siblings_list
# x86 example   -> 0,96
# arm64 example -> 0 (no SMT: a CPU is its own only sibling)

# all formats from a chosen system cpulist:
python3 - '0,96' <<'PY'
import sys
cpus=set()
for t in sys.argv[1].split(','):
    a,_,b=t.partition('-'); cpus.update(range(int(a),int(b or a)+1))
n=max(int(open('/sys/devices/system/cpu/present').read().split('-')[-1]),max(cpus))+1
m=sum(1<<c for c in cpus); nw=(n+31)//32
print("cpulist :", sys.argv[1])
print("hex mask:", ','.join('%08x'%((m>>(32*i))&0xffffffff) for i in reversed(range(nw))))
print("systemd :", ' '.join(map(str,sorted(cpus))))
inv=[c for c in range(n) if c not in cpus]
out=[];a=b=inv[0]
for c in inv[1:]:
    if c==b+1: b=c
    else: out.append((a,b)); a=b=c
out.append((a,b))
print("workload:", ','.join(f"{x}-{y}" if x!=y else str(x) for x,y in out))
PY
```

Use the format the target file expects. Read back every file after writing it.

### Configure the controls

The controls keep kernel and server work in the system set. They name either no CPUs or only system-set CPUs. NeuralMesh poller placement is decided at pod admission, so every control names either no CPUs or only the system set.

**Related topics**

[Partition CPUs with the static CPU manager](partition-cpus-with-the-static-cpu-manager.md): Reserve the system set and give exclusive cores to Guaranteed pods. This is the foundation for the other controls.

[Set interrupt affinity to the system set](set-interrupt-affinity-to-the-system-set.md): Keep device interrupts on the system set. This has the largest measurable effect and needs no reboot.

[Prevent irqbalance from spreading interrupts](prevent-irqbalance-from-spreading-interrupts.md): Stop irqbalance from moving interrupts back to workload cores. This applies only if irqbalance is installed.

[Set unbound workqueue affinity to the system set](set-unbound-workqueue-affinity-to-the-system-set.md): Remove unbound kernel workqueue exposure on workload cores. This complements the static CPU manager.

[Keep non-Kubernetes daemons in the system set](keep-non-kubernetes-daemons-in-the-system-set.md): Restrict processes outside the kubelet to the system set.

[Align NVMe block-I/O completions to the submitter](align-nvme-block-i-o-completions-to-the-submitter.md): Close the managed-interrupt gap where hardware allows.

[NUMA alignment on Kubernetes](numa-alignment-on-kubernetes.md): Decide how exclusive cores are placed across NUMA nodes. This is separate from the isolation controls.
