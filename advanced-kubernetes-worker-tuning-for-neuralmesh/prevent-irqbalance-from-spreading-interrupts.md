---
description: Keep interrupt affinities on the system CPU set.
---

# Prevent irqbalance from spreading interrupts

Configure irqbalance to preserve the system CPU set.

irqbalance rewrites IRQ affinities at runtime. Without this configuration, it moves interrupts back onto workload cores minutes after boot. This undoes the interrupt affinity configuration.

**Before you begin**

Configure the system CPU set before changing irqbalance.

**Procedure**

1.  In `/etc/default/irqbalance`, set `IRQBALANCE_BANNED_CPULIST` to the workload CPU set.

    ```shell
    # Ban the complete workload CPU set.
    IRQBALANCE_BANNED_CPULIST=1-95,97-191
    ```
2.  Restart the service.

    ```shell
    systemctl restart irqbalance
    ```

    irqbalance preserves the configured affinity after the service restarts and across reboots.

Alternatively, remove the irqbalance service instead of completing this procedure.

3.  Verify the irqbalance configuration.

    ```shell
    grep IRQBALANCE_BANNED_CPULIST /etc/default/irqbalance
    ```

    The output includes the configured workload CPU set. No output means irqbalance is not configured.
4.  Monitor the system CPU set after the change.

    ```shell
    mpstat -P 0,96 1
    ```

    The system CPU set handles every steerable interrupt. Its load is typically a few percent of one core.
5.  Verify that irqbalance does not move interrupt affinities.

    ```shell
    grep . /proc/irq/*/smp_affinity_list > /tmp/irq.before
    sleep 300
    grep . /proc/irq/*/smp_affinity_list | diff /tmp/irq.before -
    ```

    No output confirms that no affinity moved.

**Related topics**

[Set interrupt affinity to the system set](set-interrupt-affinity-to-the-system-set.md)
