---
description: >-
  Learn how Active Support lets the Customer Success Team collect trace data
  from your cluster through Cloud WEKA Home, and how to enable, disable, and
  audit it.
---

# Active Support

Active Support extends  [the-wekaio-support-cloud](../monitor-the-weka-cluster/the-wekaio-support-cloud/ "mention"). In addition to the telemetry your cluster sends to Cloud WEKA Home, it lets the Customer Success Team request diagnostic data from the cluster when investigating an issue. You do not need to collect and send the data.

**Active Support benefits**

* **Faster issue resolution.** The Customer Success Team can start investigating as soon as an issue is reported, without waiting for you to run collection commands and upload the results.
* **Critical diagnostic data is preserved.** Traces are overwritten as the cluster runs. Active Support lets the Customer Success Team keep the traces from the time of an issue before they are overwritten, even if the issue happened overnight or was noticed later.
* **Less effort for your team.** No support sessions, no collecting and uploading logs, and fewer back-and-forth requests during a case.
* **Support at any hour.** Diagnostic data can be collected at any time, without someone on your team being available.

Security and control

* **No inbound connections.** Active Support does not require any inbound connectivity to your cluster. The cluster contacts Cloud WEKA Home over its existing outbound connection and picks up pending requests. Cloud WEKA Home never connects to the cluster.
* **API access only, no shell.** Active Support works only through the WEKA management API, and each request is limited to a fixed set of diagnostic operations. WEKA gets no shell, SSH, or remote login access to your cluster, and Active Support cannot change how your cluster or filesystems are configured.
* **A full audit trail.** Every Active Support request and every change to an Active Support setting is logged as an event on your cluster. You can review these events at any time with `weka events`.
* **On or off at any time.** A cluster administrator can enable or disable Active Support, or any of its capabilities, with a single command. Disabling it stops new requests immediately. WEKA cannot change these settings.
* **No access to your data.** Active Support collects diagnostic data only. It does not give WEKA access to the data stored in your filesystems.

## Capabilities <a href="#user-content-capabilities" id="user-content-capabilities"></a>

Active Support can perform two trace operations:

* **Freeze** a trace time window on the cluster, so that normal trace rotation does not delete it.
* **Upload** a subset of traces to Cloud WEKA Home S3 storage for the Customer Success Team to analyze.

{% hint style="info" %}
Traces are the internal activity records of the WEKA processes. They record what the WEKA software did and when, and are used to diagnose problems. Traces do not contain the contents of your files or objects.
{% endhint %}

## How it works <a href="#user-content-how-it-works" id="user-content-how-it-works"></a>

With Active Support, the Customer Success Team can collect traces from your cluster without connecting into it. The cluster starts every connection: it polls Cloud WEKA Home, and Cloud WEKA Home returns its requests in the reply, on the same connection. As a result, you do not need to open inbound ports. Active Support uses the same ports and URLs as Cloud WEKA Home, so there is nothing additional to configure on your network. Client traces are uploaded only from clients that can reach Cloud WEKA Home. See [Required ports](../planning-and-installation/prerequisites-and-compatibility.md#required-ports).

<figure><img src="../.gitbook/assets/active-support-network-cloud.png" alt="The WEKA cluster polls Cloud WEKA Home over HTTPS, receives requests in the reply, and uploads traces to Cloud WEKA Home S3 storage. All connections start at the cluster."><figcaption><p>Active Support network connections</p></figcaption></figure>

Each request goes through these steps:

1. The cluster periodically polls Cloud WEKA Home for Active Support requests.
2. Cloud WEKA Home returns any pending requests in its reply.
3. The cluster performs each request, for example, a trace freeze or a trace upload.
4. The cluster records an audit event for the request.

## Control and default settings <a href="#user-content-control-and-default-settings" id="user-content-control-and-default-settings"></a>

Active Support settings are stored on the cluster. Users with the cluster administrator role can change them.

* **Master switch:** Enables or disables all Cloud WEKA Home actions on the cluster.
* **Traces:** Enables or disables the traces capability. It takes effect only while the master switch is enabled.

| Setting                        | Default  | Description                                                 |
| ------------------------------ | -------- | ----------------------------------------------------------- |
| Active Support (master switch) | Disabled | Cloud WEKA Home cannot take any action on the cluster.      |
| Traces                         | Enabled  | Takes effect only while the master switch is enabled.       |
| Maximum freeze duration        | 12 hours | The longest freeze window that Cloud WEKA Home can request. |

## Enable Active Support <a href="#user-content-enable-active-support" id="user-content-enable-active-support"></a>

Enable Active Support to let Cloud WEKA Home collect trace data from the cluster.

**Before you begin**

Connect the cluster to Cloud WEKA Home by running `weka cloud enable`.

**Procedure**

1.  Verify that the cluster is connected to Cloud WEKA Home.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">weka cloud status
    </code></pre>
2.  Enable the master switch.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">weka active-support enable
    </code></pre>
3.  Optional: If you previously disabled traces, enable them.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">weka active-support traces enable
    </code></pre>
4.  Optional: Set the longest freeze window that Cloud WEKA Home can request, from 1 to 72 hours.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">weka active-support traces set --max-freeze-duration 6h
    </code></pre>

    The new limit applies to new freezes only.
5.  Verify the settings.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">weka active-support status
    </code></pre>

    The master switch shows **Enabled**, and the Cloud WEKA Home connection shows **Connected**.

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">Active Support  Enabled

    CAPABILITY  STATE    SET BY   DETAIL
    traces      Enabled  default  No active freeze; No upload requests

    Weka Home   Connected - last poll 12 s ago - 60 s cadence
    </code></pre>

## Disable Active Support <a href="#user-content-disable-active-support" id="user-content-disable-active-support"></a>

Disabling Active Support or traces has the following effects:

* New Cloud WEKA Home freeze and upload requests stop immediately.
* Uploads in progress are aborted, and their status becomes **Aborted**.
* The S3 target that Cloud WEKA Home configured is removed. A secondary S3 target that you configured yourself is not removed.
* A freeze that Cloud WEKA Home already holds is not released. The freeze ends when Cloud WEKA Home releases it or when its deadline passes. To release it immediately, run  `weka debug traces freeze reset`.

**Procedure**

1. Run one of the following commands:
   *   To block every Cloud WEKA Home action, disable the master switch. The capability settings keep their values.

       <pre data-overflow="wrap"><code>weka active-support disable
       </code></pre>
   *   To block only trace freezes and uploads, disable traces.

       <pre data-overflow="wrap"><code>weka active-support traces disable
       </code></pre>
2.  Optional: If Cloud WEKA Home holds a freeze, release it.

    <pre data-overflow="wrap"><code>weka debug traces freeze reset
    </code></pre>

## Command reference <a href="#user-content-command-reference" id="user-content-command-reference"></a>

All status commands accept `-J` for JSON output.

| Command                                                           | Description                                                                                                                         |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `weka active-support status`                                      | Shows the master switch, each capability and who set it, and the Cloud WEKA Home connection.                                        |
| `weka active-support enable`                                      | Lets Cloud WEKA Home use the capabilities that are enabled.                                                                         |
| `weka active-support disable`                                     | Blocks every action that Cloud WEKA Home requests. The capability settings keep their values.                                       |
| `weka active-support traces status`                               | Shows the traces setting, the limits, any Cloud WEKA Home freeze, and uploads in progress.                                          |
| `weka active-support traces enable`                               | Allows Cloud WEKA Home trace freezes and uploads. Requires the master switch to be enabled.                                         |
| `weka active-support traces disable`                              | Stops Cloud WEKA Home trace freezes and uploads.                                                                                    |
| `weka active-support traces set --max-freeze-duration <duration>` | Sets the longest freeze window that Cloud WEKA Home can request, from 1 to 72 hours, for example `6h`. Applies to new freezes only. |

## Audit trail <a href="#user-content-audit-trail" id="user-content-audit-trail"></a>

Every change to an Active Support setting logs an `ActiveSupportSwitchChanged` event, with the old value, the new value, and the user who made the change. Each action that Cloud WEKA Home takes on the cluster is also logged as an event.

The Active Support events are listed in the Events list, under the [Cloud](../operation-guide/events/events-list.md#cloud) category (`ActiveSupportSwitchChanged`) and the [Traces](../operation-guide/events/events-list.md#traces) category (the `RemoteTrace*` events).

To list the Active Support events, run the following command. For example, use `-1d` as the start time to list the last day.

{% code overflow="wrap" %}
```bash
weka events --type-list <EventType> --start-time <time>
```
{% endcode %}
