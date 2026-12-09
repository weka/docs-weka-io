---
description: Configure NVMe queues to process filesystem work on the submitting CPU.
---

# Align NVMe block-I/O completions to the submitter

NVMe completion interrupts ignore interrupt affinity settings and irqbalance changes. The completion softirq queues filesystem follow-up work into bound per-CPU queues on the interrupt's CPU. Setting rq\_affinity=2 redirects that work to the submitting CPU.

When this control is missing, a `kworker` takes a filesystem lock, then runs only intermittently behind a poller. Writers queue behind it, causing multi-second `fsync`, accumulating D-state tasks, and an unresponsive server reporting Ready. The lock holder never blocks. It only never runs, so it does not appear in blocked-task dumps.

**Before you begin**

`rq_affinity=2` only helps when a hardware queue is shared by several CPUs, so a completion can run on a CPU other than the submitter. With one queue per CPU the setting has no effect.

```shell
echo "queues=$(ls /sys/block/nvme0n1/mq | wc -l) cpus=$(nproc --all)"
# queues < cpus => applicable

cat /sys/block/nvme0n1/mq/0/cpu_list
# >1 CPU => applicable
```

**Procedure**

1. For a runtime change, run the following command for each NVMe device.

```shell
echo 2 > /sys/block/nvme0n1/queue/rq_affinity     # repeat per device
```

The change takes effect immediately. It is lost on reboot or device re-probe.

2. For a persistent change, create `/etc/udev/rules.d/60-rq-affinity.rules` with the following rule.

```shell
ACTION=="add|change", SUBSYSTEM=="block", KERNEL=="nvme[0-9]*n[0-9]*", ATTR{queue/rq_affinity}="2"
```

3. Reload the udev rules and trigger them for existing block devices.

```shell
udevadm control --reload && udevadm trigger -s block
```

The rule also applies immediately.

4.  Check the current state.

    ```shell
    grep . /sys/block/nvme*/queue/rq_affinity
    # 2 = configured, 1 = default
    ```
5.  Detect the failure mode.

    ```shell
    echo 30 > /proc/sys/kernel/hung_task_timeout_secs
    dmesg -wT | grep -E "blocked for more than|likely last held"
    ```

    A semaphore holder attributed to a bound `kworker` on a workload core is the signature.

**Related topics**

[Set interrupt affinity to the system set](set-interrupt-affinity-to-the-system-set.md)

[Prevent irqbalance from spreading interrupts](prevent-irqbalance-from-spreading-interrupts.md)
