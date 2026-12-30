---
description: >-
  Monitor the health of server hardware components, such as drives, memory
  modules, power supplies, and network adapters, and get alerts when a component
  fails or disappears.
---

# Hardware monitoring on WEKApod 3

The cluster reads the health of each server's hardware components from the server's baseboard management controller (BMC). It keeps an inventory of the components, raises an alert when a component reports a problem or is no longer detected, and records an event when a component changes state or is replaced.

Hardware monitoring is supported on WEKApod 3 and WEKApod 2.6.

## Monitored components

The inventory covers the components the BMC reports. Each component has a type, which the CLI shows and accepts:

* Drives (`drive`)
* Memory modules (`dimm`)
* Processors (`processor`)
* Network adapters (`nic`), including the link state and speed of each port
* Power supplies (`power_supply`)
* Fans (`fan`)
* The chassis and its drive bays (`enclosure`)

## How monitoring works

1. The hardware monitor runs in the SSD proxy container of each server and reads the BMC over Redfish every 3 minutes.
2. On the first read, the monitor records the components present as the expected hardware of the server.
3. On each later read, the monitor compares the components with the expected hardware:
   * A component that reports a warning or critical health status raises an alert.
   * A component that is missing from two consecutive reads is reported as not detected, 3 to 6 minutes after it was removed.
   * A component in the same slot with a new serial number is recorded as replaced.
4. One container per server publishes the inventory to the cluster.

## Component states

| State      | Description                                                 |
| ---------- | ----------------------------------------------------------- |
| `ok`       | The component reports no problem.                           |
| `warning`  | The BMC reports a warning for the component.                |
| `critical` | The BMC reports a critical health status for the component. |
| `offline`  | The BMC reports the component as offline.                   |
| `disabled` | The BMC reports the component as disabled.                  |
| `missing`  | The component was expected but is no longer reported.       |

A component in a state other than `ok` also shows a reason: `health_warning`, `health_critical`, `rollup_degraded` (a contained component reports the problem), `not_detected`, or `identity_lost`. A component that is present but whose identity, such as the serial number, can no longer be read is `critical` with the `identity_lost` reason.

## Monitoring in dark sites

The CLI commands and the alerts work without an internet connection. To receive the alerts outside the cluster, deploy Local WEKA Home and create an integration: Email (SMTP), PagerDuty, SNMP trap, or Syslog.

## Alerts and events

The cluster records a `Hardware` event when a component changes state or is replaced.

The cluster raises a `Hardware` alert when a component reports a warning or critical status, is no longer detected, or the monitor cannot read BMC data.

**Related topics**

[manage-alerts-and-integrations.md](../../monitor-the-weka-cluster/the-wekaio-support-cloud/manage-alerts-and-integrations.md "mention")

[list-of-alerts-and-corrective-actions.md](../../operation-guide/alerts/list-of-alerts-and-corrective-actions.md "mention")

[events-list.md](../../operation-guide/events/events-list.md "mention")
