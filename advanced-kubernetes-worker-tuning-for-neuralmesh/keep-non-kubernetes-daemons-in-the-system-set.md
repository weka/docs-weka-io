---
description: Configure CPU affinity for systemd-started daemons.
---

# Keep non-Kubernetes daemons in the system set

The kubelet fences only what it manages; systemd-started daemons need their own fence.

When this control is missing, host daemons show an all-CPU `Cpus_allowed_list` and execute on workload cores.

**Before you begin**

Confirm that CPUs `0` and `96` are the system set. Confirm that `0-191` is the full CPU range.

**Procedure**

1.  In `/etc/systemd/system.conf`, set the system CPU affinity.

    ```shell
    # Space-separated list
    CPUAffinity=0 96
    ```

    PID 1 sets affinity at boot. `daemon-reexec` does not reapply it.
2.  Optional: If you run a container runtime or control-plane service, add a drop-in restoring its full CPU range.

    ```shell
    printf '[Service]\nCPUAffinity=0-191\n' > /etc/systemd/system/containerd.service.d/cpuaffinity.conf
    ```

    Confining these services to the system set can destabilize the server.
3. Restart the server.
4.  On the restarted server, verify the CPU affinity.

    ```shell
    grep Cpus_allowed_list /proc/1/status
    # Expect 0,96

    for s in sshd cron rsyslog; do
      p=$(systemctl show -p MainPID --value $s)
      [ "$p" = 0 ] || echo "$s $(grep Cpus_allowed_list /proc/$p/status | cut -f2)"
    done
    ```

    Systemd-launched processes use the system set. Kernel threads have no userspace affinity control.

**Related topics**

[Set interrupt affinity to the system set](set-interrupt-affinity-to-the-system-set.md): Keep device interrupts on the system set.

[Align NVMe block-I/O completions to the submitter](align-nvme-block-i-o-completions-to-the-submitter.md): Keep NVMe completion work off workload cores when kernel threads still appear there.
