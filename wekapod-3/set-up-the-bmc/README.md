---
description: Configure the BMC network address and sign in to a WEKApod 3 server.
---

# Set up the BMC

## Workflow

Each WEKApod 3 server has its own baseboard management controller (BMC). The chassis itself has no BMC. Use the BMC to monitor the server and to manage it remotely. Set a static IP address for the BMC, and then sign in to the BMC web interface.

| Task                                                                      | Description                                           |
| ------------------------------------------------------------------------- | ----------------------------------------------------- |
| [Configure the BMC network address](./#configure-the-bmc-network-address) | Set a static IP address for the BMC in the UEFI BIOS. |
| [Sign in to the BMC](./#sign-in-to-the-bmc)                               | Open the BMC web interface in a browser.              |
| [use-the-bmc-web-interface.md](use-the-bmc-web-interface.md "mention")    | Find the menu items for monitoring and control.       |

**Before you begin**

* Install the hardware and connect the power cables.
* Connect the BMC management port of each server to your management network. The BMC port is a 1 GbE port.
* Prepare an IP address, a subnet mask, and a gateway address for each BMC. The computer that you use to reach the BMC must be on the same subnet.

### Configure the BMC network address

Set a static IP address for the BMC from the UEFI BIOS of each server.

**Procedure**

1.  During system startup, press the **Del** key to enter the UEFI BIOS setup.

    To move between items, use the arrow keys and the **Enter** key. To go back, press **Esc**.
2. From the menu bar, select **Server Mgmt > BMC network configuration**.
3. Under **Lan channel 1**, set **Configuration Address Source** to **Static**.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/097-2.12.3-configure-bmc-ip-address-from-uefi-bios-s3-1.png" alt="The BMC network configuration screen in the UEFI BIOS with the address source for LAN channel 1 set to Static"><figcaption><p>UEFI BIOS: BMC network configuration, address source set to Static</p></figcaption></figure></div>

4.  Set the **Station IP address**, **Subnet mask**, and **Router IP Address** fields to match your network.

    For example, set the **Station IP address** to `192.168.22.30`, the **Subnet mask** to `255.255.255.0`, and the **Router IP Address** to `192.168.22.254`.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/098-2.12.3-configure-bmc-ip-address-from-uefi-bios-s4-1.png" alt="The BMC network configuration screen with the station IP address, subnet mask, and router IP address filled in"><figcaption><p>UEFI BIOS: station IP address, subnet mask, and router IP address</p></figcaption></figure></div>

5. Optional: To use the BMC serial console (Serial Over LAN), enable the COM port:
   1. Select the **Advanced** tab, and then select **Serial Port Console Redirection**.
   2. Under **COM1**, set **Console Redirection** to **Enabled**.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/096-2.12.2-enable-the-com-port-for-bmc-serial-over-lan-sol-s3-1.png" alt="The Serial Port Console Redirection screen with Console Redirection under COM1 set to Enabled"><figcaption><p>UEFI BIOS: console redirection enabled for COM1</p></figcaption></figure></div>

6. Select the **Save & Exit** tab, select **Save Changes and Exit**, and then select **Yes**.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/099-2.12.4-save-uefi-bios-configuration-s2-1.png" alt="The Save and Exit screen with Save Changes and Exit selected"><figcaption><p>UEFI BIOS: Save Changes and Exit</p></figcaption></figure></div>

### Sign in to the BMC

Open the BMC web interface from a computer on the same subnet as the BMC.

**Before you begin**

Find the BMC credentials on the label on the handle of the server sled. The chassis label shows only the chassis serial number.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Figure_030.png" alt="Example labels: left server, chassis, and right serve"><figcaption><p>Example labels: left server, chassis, and right serve</p></figcaption></figure></div>

**Procedure**

1. From the terminal of your computer, ping the BMC IP address to verify the connection.
2. In a web browser, enter the BMC IP address in the address bar `https://192.168.22.30`. The BMC uses a self-signed certificate, so your browser shows a security warning. Accept the certificate to continue.
3. Enter the user name and the password from the label on the handle of the sled.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Figure_029.png" alt="The BMC web interface sign-in page"><figcaption><p>BMC web interface sign-in page</p></figcaption></figure></div>

WEKA recommends that you change the default password after the first sign-in. See [Change the BMC password](use-the-bmc-web-interface.md).

**Related topics**

[manage-hardware-monitoring.md](../hardware-monitoring-on-wekapod-3/manage-hardware-monitoring.md "mention")
