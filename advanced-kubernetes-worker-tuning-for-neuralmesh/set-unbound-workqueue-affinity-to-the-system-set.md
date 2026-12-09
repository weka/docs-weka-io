---
description: Restrict background kernel work to designated system CPUs.
---

# Set unbound workqueue affinity to the system set

Unbound workqueues (writeback, dm-crypt, most background work) obey one global cpumask.

When this control is missing, the mask permits every CPU. The scheduler already avoids pegged cores, so the exposure is the absence of a guarantee, not observed load.

This setting governs unbound workers (`kworker/u*`) only. Bound per-CPU workers (`kworker/N:*`) are outside its scope. NVMe completion processing is their main source. Under write load, unbound workers run across many workload cores before the change and only on the system set after it.

**Before you begin**

* Identify the CPU mask for the system CPU set.
* Decide the system set size for all unbound work, including dm-crypt encryption (`kcryptd`) and page-cache writeback. On servers with heavy encrypted or buffered IO, a one-core system set becomes the throughput ceiling. Size the system set for this work, or leave this control unapplied.
* Sign in to the server as `root`.

**Procedure**

1.  On the server, set the workqueue CPU mask.

    ```shell
    echo 00000000,00000000,00000001,00000000,00000000,00000001 > /sys/devices/virtual/workqueue/cpumask
    cat /sys/devices/virtual/workqueue/cpumask
    ```

    The change takes effect immediately. It is lost after a reboot.
2.  Optional: To apply the mask after every reboot, create a `systemd-tmpfiles` configuration.

    ```shell
    echo "w /sys/devices/virtual/workqueue/cpumask - - - - 00000000,00000000,00000001,00000000,00000000,00000001" \
      > /etc/tmpfiles.d/wq-cpumask.conf
    systemd-tmpfiles --create /etc/tmpfiles.d/wq-cpumask.conf
    ```

    The configuration also applies the mask immediately.
3.  On the server, check the current configuration.

    ```shell
    cat /sys/devices/virtual/workqueue/cpumask
    # all-f = not configured
    ```
4.  On the server, sample where unbound workers run.

    `psr` is the CPU where the thread last ran. Filter to running state. An idle worker's `psr` can be stale from before the change.

    ```shell
    ps -eLo state,psr,comm >/dev/null || echo "ps lacks -L; use /proc scan instead"
    ```

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><p><strong>Important:</strong> Use a disk-backed filesystem for <code>&#x3C;disk-backed-dir></code>. <code>tmpfs</code> produces no writeback, so the check returns no output. Confirm the filesystem type before interpreting the results.</p><pre class="language-shell"><code class="lang-shell">findmnt -no FSTYPE &#x3C;disk-backed-dir>
    </code></pre></div>

    ```shell
    dd if=/dev/zero of=<disk-backed-dir>/wqtest bs=1M count=2000 conv=fdatasync &
    for i in $(seq 30); do
      ps -eLo state,psr,comm | awk '$3 ~ /^kworker\/u/ && $1=="R"{print $2}'
      sleep 1
    done | sort -n | uniq -c
    ```

    Interpret the output:

    * Counts only on `0` and `96`: the mask is in effect.
    * Any other CPU: the mask is not in effect.
    * No output: the result is inconclusive. No unbound worker ran during sampling. Add load or sample longer before concluding.

**Related topics**

[Align NVMe block-I/O completions to the submitter](align-nvme-block-i-o-completions-to-the-submitter.md)
