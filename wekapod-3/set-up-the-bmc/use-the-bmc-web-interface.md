---
description: >-
  Explore the pages of the BMC web interface and find the task that you need to
  monitor, control, or maintain a WEKApod 3 server.
---

# Use the BMC web interface

## Use the BMC web interface

Most customers use the BMC web interface only when something goes wrong. WEKA hardware monitoring reads component health from each BMC and reports failures as hardware alerts, so start from the alert and use the BMC to examine the affected server. Power control and the remote console are also useful for routine administration. The BMC web interface gives you out-of-band access to one WEKApod 3 server. Each server has its own BMC, so you open the interface of each server separately. The menu bar gives access to these pages.

**Before you begin**

Sign in to the BMC web interface of the server. See [.](./ "mention").

| Menu item            | Use it to                                                                    | Task                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dashboard**        | See the overall status of the server.                                        | [View the server status](use-the-bmc-web-interface.md#view-the-server-status)                                                                                                                                                                                                                                                                                                                         |
| **Sensor**           | See the sensor readings.                                                     | [View sensor readings](use-the-bmc-web-interface.md#view-sensor-readings)                                                                                                                                                                                                                                                                                                                             |
| **System Inventory** | See the inventory of the server.                                             | [View the server inventory](use-the-bmc-web-interface.md#view-the-server-inventory)                                                                                                                                                                                                                                                                                                                   |
| **FRU Information**  | See the details of each field-replaceable unit (FRU).                        | [View FRU information](use-the-bmc-web-interface.md#view-fru-information)                                                                                                                                                                                                                                                                                                                             |
| **PSU Information**  | See the power supply status.                                                 | [View power supply status](use-the-bmc-web-interface.md#view-power-supply-status)                                                                                                                                                                                                                                                                                                                     |
| **Logs & Reports**   | See the event, system, audit, and video logs.                                | [View the BMC logs](use-the-bmc-web-interface.md#view-the-bmc-logs)                                                                                                                                                                                                                                                                                                                                   |
| **Settings**         | Configure the BMC: date and time, network, power redundancy mode, and users. | <p><a href="use-the-bmc-web-interface.md#set-the-date-and-time">Set the date and time</a><br><a href="use-the-bmc-web-interface.md#change-the-bmc-network-settings">Change the BMC network settings</a><br><a href="use-the-bmc-web-interface.md#set-the-power-redundancy-mode">Set the power redundancy mode</a><br><a href="use-the-bmc-web-interface.md#manage-bmc-users">Manage BMC users</a></p> |
| **Remote Control**   | Open the remote console or the serial console.                               | [Open the remote console](use-the-bmc-web-interface.md#open-the-remote-console)                                                                                                                                                                                                                                                                                                                       |
| **Chassis Identify** | Turn the chassis identify LED on or off.                                     | [Turn the chassis identify LED on or off](use-the-bmc-web-interface.md#turn-the-chassis-identify-led-on-or-off)                                                                                                                                                                                                                                                                                       |
| **Power Control**    | Power the server on or off, power cycle it, reset it, or shut it down.       | [Control the power of the server](use-the-bmc-web-interface.md#control-the-power-of-the-server)                                                                                                                                                                                                                                                                                                       |

To close the session, see [Sign out of the BMC](use-the-bmc-web-interface.md#sign-out-of-the-bmc).

## View the server status

Use the Dashboard to check the overall status of one server. The Dashboard shows the available scripts, the uptime, the pending deassertions, the access logs, the event charts, and any critical sensors.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Figure_031.png" alt="The BMC Dashboard page"><figcaption><p>The BMC Dashboard page</p></figcaption></figure></div>

**Procedure**

1. From the menu bar, select **Dashboard**.
2. Check the critical sensors and the event charts for problems.

**Related topics**

[View sensor readings](use-the-bmc-web-interface.md#view-sensor-readings)

## View sensor readings

Use the Sensor page to see live readings of all sensors of one server. The page groups the sensors as critical, discrete, and normal.

**Procedure**

1. From the menu bar, select **Sensor**.
2. Find the sensor in the critical, discrete, or normal group.
3. Optional: Select a sensor to see its thresholds and a graph of its events.

**Related topics**

[View the server status](use-the-bmc-web-interface.md#view-the-server-status)

## View the server inventory

Use the System Inventory page to see the components of one server. The page lists the system, processor, memory controller, baseboard, power, thermal, PCIe, and storage inventory in tabs.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Figure_033.png" alt="The System Inventory page"><figcaption><p>The System Inventory page</p></figcaption></figure></div>

**Procedure**

1. From the menu bar, select **System Inventory**.
2. Select the tab of the inventory type that you want to see. The **System** tab is shown first.

**Related topics**

[View FRU information](use-the-bmc-web-interface.md#view-fru-information)

## View FRU information

Use the FRU Information page to see the basic, chassis, board, and product information of a field-replaceable unit (FRU) of one server.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Figure_034.png" alt="The FRU Information page"><figcaption><p>The FRU Information page</p></figcaption></figure></div>

**Procedure**

1. From the menu bar, select **FRU Information**.
2.  Select a FRU device ID.

    The page shows the chassis, board, and product information of that FRU.

**Related topics**

[View the server inventory](use-the-bmc-web-interface.md#view-the-server-inventory)

## View power supply status

Use the PSU Information page to check each power supply. The page shows the input and output power, the voltage, the current, the temperature, and the fan speed. Each server BMC shows both power supplies of the chassis.

<figure><img src="../../.gitbook/assets/Figure_035.png" alt="The PSU Information page"><figcaption><p>The PSU Information page</p></figcaption></figure>

**Procedure**

From the menu bar, select **PSU Information**.

**Related topics**

[View the server status](use-the-bmc-web-interface.md#view-the-server-status)

## View the BMC logs

Use the **Logs & Reports** page to see the IPMI event log, the system log, the audit log, and the video log of one server.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Figure_036.png" alt="The Logs &#x26; Reports menu" width="185"><figcaption><p>The Logs &#x26; Reports menu</p></figcaption></figure></div>

**Procedure**

1. From the menu bar, select **Logs & Reports**.
2. Select the log that you want to see.

**Related topics**

[View the server status](use-the-bmc-web-interface.md#view-the-server-status)

{% hint style="info" %}
Most customers need to change only the settings in this section. Leave all other **Settings** pages at their defaults unless the Customer Success Team instructs you otherwise.
{% endhint %}

## Set the date and time

Use the Date and Time page to set the time zone of the BMC and, optionally, to synchronize its clock with NTP servers. If you do not enable **Automatic Date & Time**, the BMC clock does not change unless you set the time manually.

**Procedure**

1. From the menu bar, select **Settings > Date and Time**.
2. Select the time zone from the list or on the map.
3. Optional: To synchronize the BMC clock with an NTP server, enable **Automatic Date & Time**, and then enter two different servers in **Primary NTP Server** and **Secondary NTP Server**.
4. Select **Save**.

## Change the BMC network settings

Use the Network IP Settings page to configure the LAN interface of the BMC with a DHCP or a static IPv4 address.

**Procedure**

1. From the menu bar, select **Settings > Network Settings > Network IP Settings**.
2. Select **Enable LAN**, and then select the **LAN Interface** to configure.
3. Select **Enable IPv4**.
4. Do one of the following:
   * To obtain the address from a DHCP server, select **Enable IPv4 DHCP**.
   * To use a static address, clear **Enable IPv4 DHCP**, and then enter the **IPv4 Address**, **IPv4 Subnet Mask**, and **IPv4 Default Gateway**.
5. Select **Save**.

## Set the power redundancy mode

Use the Power Redundancy Mode page to choose how the server behaves when a power supply fails. In Redundancy Mode, the server keeps running if one power supply fails. In Non-Redundancy Mode, the server fails if any power supply fails.

{% hint style="info" %}
WEKA recommends that you leave the mode set to **Redundancy Mode**.
{% endhint %}

**Procedure**

1. From the menu bar, select **Settings > Power Redundancy Mode**.
2. In **Mode Selection**, select **Redundancy Mode** (N+1) or **Non-Redundancy Mode** (N+0).
3. Select **Save**.

## Manage BMC users

To add, modify, or delete BMC users, select **Settings > User Management** from the menu bar. To change the ADMIN password, see [Change the BMC password](use-the-bmc-web-interface.md#change-the-bmc-password).

## Turn the chassis identify LED on or off

Turn on the chassis identify LED to locate a server in the rack, for example before you replace a part.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Figure_040.png" alt="The Chassis Identify page"><figcaption><p>The Chassis Identify page</p></figcaption></figure></div>

**Procedure**

1. From the menu bar, select **Chassis Identify**.
2. Select **Chassis Identify On** or **Chassis Identify Off**, and then select **Perform Action**.

## Control the power of the server

Use the Power Control page to change the power state of one server. The actions affect only the server whose BMC you are signed in to.

<figure><img src="../../.gitbook/assets/Figure_041 (1).png" alt="The Power Control page"><figcaption><p>The Power Control page</p></figcaption></figure>

| Action            | Result                                                   |
| ----------------- | -------------------------------------------------------- |
| **Power Off**     | Powers the server off immediately.                       |
| **Power On**      | Powers the server on.                                    |
| **Power Cycle**   | Powers the server off and then on (cold boot).           |
| **Hard Reset**    | Restarts the server without powering it off (warm boot). |
| **ACPI Shutdown** | Starts a shutdown of the operating system.               |

{% hint style="warning" %}
The actions take effect on the server immediately. **Power Off**, **Power Cycle**, and **Hard Reset** stop the server without shutting down the operating system. Before you use them, prepare the server for maintenance in the cluster. See [prepare-a-server-for-maintenance.md](../wekapod-3-hardware-service/prepare-a-server-for-maintenance.md "mention").
{% endhint %}

**Before you begin**

[prepare-a-server-for-maintenance.md](../wekapod-3-hardware-service/prepare-a-server-for-maintenance.md "mention").

**Procedure**

1. From the menu bar, select **Power Control**.
2. Select the action.
3. Select **Perform Action**, and then confirm.

## Change the BMC password

Change the default BMC password after you first sign in, so that only authorized users can manage the server. This is recommended but not required.

**Before you begin**

Sign in to the BMC web interface of the server.

**Procedure**

1. From the menu bar, select **Settings > User Management**.
2. Select **ADMIN**.
3. Enter the password that you used to sign in.
4. Select **Change Password**.
5. Enter the new password, and then enter it again to confirm it.
6. Select **Save**.

The new password takes effect at the next sign-in. Use letters, numbers, symbols, and uppercase characters, with no spaces. The maximum length is 16 characters.

If you forget the password, select **I forgot my password** on the sign-in page. The BMC emails a one-time password, valid for 5 minutes, to the email address set on the user. This requires an email address on the user and an SMTP server configured on the BMC. If recovery is not possible, contact Customer Success Team.

## Open the remote console

Use the Remote Control page to work on the console of a server from your computer. You can launch the H5Viewer console or activate Serial Over LAN (SOL).

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Figure_038.png" alt="The Remote Control page"><figcaption><p>The Remote Control page</p></figcaption></figure></div>

**Before you begin**

To use Serial Over LAN, enable Console Redirection under COM1 in the UEFI BIOS, as described in [.](./ "mention").

* Use the latest Google Chrome. Firefox (limited support), Edge, and Safari (Mac only) are also supported.
* Use a client computer with at least 8 GB of RAM.

**Procedure**

1. From the menu bar, select **Remote Control**.
2. Select **Launch H5Viewer** to open the remote console, or select the option to activate Serial Over LAN.

## Sign out of the BMC

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Figure_043.png" alt="Sign out of the BMC" width="282"><figcaption><p>Sign out of the BMC</p></figcaption></figure></div>

**Procedure**

1. At the top right, select **ADMIN**.
2. Select **Sign out**.
3. In the warning message, select **OK**.
