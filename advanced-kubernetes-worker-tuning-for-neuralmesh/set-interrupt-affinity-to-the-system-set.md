---
description: Set interrupt affinity so device work runs only on system CPUs.
---

# Set interrupt affinity to the system set

Set interrupt affinity to keep device interrupts and their softirq work off workload cores. Managed per-queue vectors, such as NVMe vectors, ignore this setting. Align NVMe block-I/O completions to the submitter separately.

Without this control, network and platform IRQ counters can climb on poller cores. Sampled `kworker` threads on those cores show driver work.

**Before you begin**

* Identify the CPUs in the system set. This example uses CPUs `0,96`.
* Run the procedure as `root` on each Kubernetes worker.

**Procedure**

1.  Back up the current IRQ affinity configuration.

    ```shell
    grep . /proc/irq/*/smp_affinity_list > /root/irq-affinity-backup.txt
    ```
2.  For a runtime and persistent configuration, create `/etc/tmpfiles.d/irq-affinity.conf`.

    ```
    w- /proc/irq/*/smp_affinity_list - - - - 0,96
    w- /proc/irq/default_smp_affinity - - - - 00000000,00000000,00000001,00000000,00000000,00000001
    ```
3.  Apply the tmpfiles configuration.

    ```shell
    systemd-tmpfiles --create /etc/tmpfiles.d/irq-affinity.conf
    ```

    The configuration applies immediately and at every boot. IRQs allocated later inherit `default_smp_affinity`. Managed vectors can refuse the write. The `w-` directive makes those refusals non-fatal.
4. Optional: To apply the setting before any driver loads, add `irqaffinity=0,96` to `GRUB_CMDLINE_LINUX` in `/etc/default/grub`.
5.  Update GRUB and restart the server.

    ```shell
    update-grub && reboot
    ```
6.  Verify the default IRQ affinity mask.

    ```shell
    cat /proc/irq/default_smp_affinity
    ```

    The example configuration returns `00000000,00000000,00000001,00000000,00000000,00000001`.
7.  List IRQs that are not confined to CPUs `0,96`.

    ```shell
    grep . /proc/irq/*/smp_affinity_list | grep -v ':0,96$'
    ```

    Remaining entries can be managed per-queue vectors, such as NVMe or NIC queues. Any other entry is not confined.

**Related topics**

[prevent-irqbalance-from-spreading-interrupts.md](prevent-irqbalance-from-spreading-interrupts.md "mention")

[align-nvme-block-i-o-completions-to-the-submitter.md](align-nvme-block-i-o-completions-to-the-submitter.md "mention"): Keep block-I/O completion work on the submitting CPU for managed NVMe vectors.
