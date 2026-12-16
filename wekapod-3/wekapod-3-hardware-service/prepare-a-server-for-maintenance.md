---
description: >-
  Stop a NeuralMesh server gracefully before hardware work, plan for redundancy,
  and return the server to service afterward.
---

# Prepare a server for maintenance

Before you replace a part in a WEKApod 3 server, prepare the server in NeuralMesh so the cluster stays protected. Stop one server at a time unless the Customer Success Team instructs you otherwise. NeuralMesh treats each server as a failure domain, and a cluster tolerates two simultaneous failure-domain losses by default.

### Prepare the server

1.  Check the cluster health:

    ```bash
    weka status
    weka status rebuild
    weka alerts
    ```

    Continue only if the cluster is fully protected and no rebuild is running.
2.  List the servers and confirm that **READY FOR MAINTENANCE** is `False` for the server:

    ```bash
    weka cluster server list
    ```
3.  Request a graceful stop:

    ```bash
    weka cluster server requested-action stop --timeout=5m <server-name>
    ```

    The timeout cancels the command if the stop does not begin within that time.
4. Run `weka cluster server list` again. Continue only when **READY FOR MAINTENANCE** is `True`.

### Plan for redundancy

* A WEKApod 3 chassis holds four servers. Taking a whole chassis offline removes four failure domains, which is more than the default protection level tolerates. Plan chassis-level work with the Customer Success Team.
* Keep at least the stripe width plus one healthy failure domain. For example, a 16+2 stripe needs 19 servers.
* Before you take a part out of service, confirm that enough free SSD capacity remains to complete a rebuild.
* Performance drops in proportion to the capacity that is out of service while you work.
* Replace failed hardware promptly. If too few failure domains remain for a full stripe, new writes can block until the affected server is deactivated, which adds risk.

### Return the server to service

1. Power on the server. NeuralMesh processes normally restart on their own.
2.  If the processes do not start, or the status stays **READY FOR MAINTENANCE**, run the following command from the server shell:

    ```bash
    weka local start
    ```
3. Run `weka cluster server list` and confirm that the server is ready.
4. Run `weka status` and `weka alerts`. Confirm that the cluster is fully protected and that no new alerts appear.

**Related topics**

[replace-a-failed-drive.md](../../operation-guide/replace-a-failed-drive.md "mention")

[safe-server-shutdown.md](../../planning-and-installation/system-installation-on-bare-metal-servers/install-the-weka-software/safe-server-shutdown.md "mention")

[cluster-capacity-and-redundancy-management.md](../../weka-system-overview/cluster-capacity-and-redundancy-management.md "mention")

[getting-support-for-your-weka-system.md](../../support/getting-support-for-your-weka-system.md "mention")
