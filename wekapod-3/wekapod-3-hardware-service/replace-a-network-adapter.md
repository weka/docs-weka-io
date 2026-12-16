---
description: >-
  Replace the NVIDIA ConnectX-8 (CX8) network adapter on the PCIe module of a
  WEKApod 3 server sled.
---

# Replace a network adapter

Replace the CX8 adapter on a PCIe module in a server sled.

{% hint style="warning" %}
WEKA strongly recommends that a WEKA Field Engineer replaces the network adapter.
{% endhint %}

The CX8 adapter sits on a PCIe module in sleds 2 and 4. A module holds one CX8 card (Nitro and Prime) or two (Protocol). In a single-adapter configuration, the second slot holds a dummy bracket.

{% embed url="https://wekaio.wistia.com/s/49e0ofqqc0veth4" %}
Video: Replace a network adapter in a WEKApod 3 sled
{% endembed %}

### Before you begin

Prepare the server. See [Prepare a server for maintenance](prepare-a-server-for-maintenance.md).

### Remove the PCIe module from the sled

1. Remove the sled from the chassis. See Replace a sled.
2. Find the cable connectors on the system board that serve the PCIe module.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-073.jpg" alt="Top view of a server sled system board with the PCIe module cable connectors marked, and a red arrow showing the module location"><figcaption><p>System board of the sled with the PCIe module cable connectors marked</p></figcaption></figure></div>

3. Remove the three screws that secure the PCIe module to the sled.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-074.jpg" alt="PCIe module in the sled with three screws circled"><figcaption><p>Remove the three screws that secure the PCIe module to the sled</p></figcaption></figure></div>

4. Lift the PCIe module out of the sled.

<figure><img src="../../.gitbook/assets/img-075.jpg" alt="PCIe module lifted out of the sled, with a red arrow pointing up"><figcaption><p>Lift the PCIe module out of the sled</p></figcaption></figure>

### Replace the card in a single-card module

1. Disconnect the cable from the CX8 card.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-076.jpg" alt="Single-card PCIe module with the cable attached to the CX8 card and a red arrow pointing along the cable"><figcaption><p>Disconnect the cable from the CX8 card</p></figcaption></figure></div>

2. Remove the three screws, and slide the PCIe bracket out.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-077.jpg" alt="Single-card PCIe module with three screws circled and a red arrow showing the PCIe bracket sliding out"><figcaption><p>Remove the three screws, and slide the PCIe bracket out</p></figcaption></figure></div>

3. Replace the adapter.
4. Install the PCIe bracket and secure it with the three screws.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-078.jpg" alt="Single-card PCIe module with a red arrow showing the PCIe bracket sliding back in and the screws circled"><figcaption><p>Install the PCIe bracket and secure it with the three screws</p></figcaption></figure></div>

5. Connect the cable to the same position it was in before you removed the network adapter.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-079.jpg" alt="Single-card PCIe module with a red arrow pointing toward the CX8 card cable connector"><figcaption><p>Connect the cable to the same position it was in before you removed the adapter</p></figcaption></figure></div>

### Replace a card in a two-card module

Only the protocol server has two cards.

1. Disconnect the cables from the first and second CX8 cards.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-080.jpg" alt="Two-card PCIe module with both CX8 cards connected to cables, and red arrows pointing along each cable"><figcaption><p>Disconnect the cables from the first and second CX8 cards</p></figcaption></figure></div>

2. Remove the three screws, and slide the PCIe bracket out.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-081.jpg" alt="Two-card PCIe module with three screws circled and a red arrow showing the PCIe bracket sliding out"><figcaption><p>Remove the three screws, and slide the PCIe bracket out</p></figcaption></figure></div>

3. Remove the screw and the second PCIe bracket. If the module has no second card, remove the second PCIe dummy bracket instead.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-082.jpg" alt="PCIe bracket frame with the second PCIe dummy bracket being pulled out, shown before and after removal"><figcaption><p>Remove the second PCIe dummy bracket if the module has no second card</p></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-083.jpg" alt="PCIe module with the second PCIe bracket and its screw being removed, with red arrows showing the direction"><figcaption><p>Remove the screw and the second PCIe bracket</p></figcaption></figure></div>

4. Remove the second CX8 card.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-084.jpg" alt="PCIe module with the second CX8 card and its screw being removed, with red arrows showing the direction"><figcaption><p>Remove the screw and the second CX8 card</p></figcaption></figure></div>

5. Replace the adapter.
6. Install the second CX8 card, and secure it with the screw.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-085.jpg" alt="PCIe module with the second CX8 card being installed and its screw being fitted, with red arrows showing the direction"><figcaption><p>Install the second CX8 card and secure it with the screw</p></figcaption></figure></div>

7. Install the second PCIe bracket, and secure it with the screw. If the module has no second card, install the second PCIe dummy bracket instead.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-086.jpg" alt="PCIe bracket frame with the second PCIe dummy bracket being installed, with a red arrow showing the direction"><figcaption><p>Install the second PCIe dummy bracket if the module has no second card</p></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-087.jpg" alt="PCIe module with the second PCIe bracket and its screw being installed, with a red arrow showing the direction"><figcaption><p>Install the second PCIe bracket and secure it with the screw</p></figcaption></figure></div>

8. Install the PCIe bracket and secure it with the three screws.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-088.jpg" alt="Two-card PCIe module with three screws circled and a red arrow showing the direction"><figcaption><p>Install the PCIe bracket and secure it with the three screws</p></figcaption></figure></div>

9. Connect each cable to the same position it was in before you removed the network adapter.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-089.jpg" alt="Two-card PCIe module with two cables being connected, with red arrows showing the direction"><figcaption><p>Connect each cable to the same position it was in before you removed the adapter</p></figcaption></figure></div>

### Install the PCIe module in the sled

1. Align the PCIe module with the sled, and lower it into place.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-090.jpg" alt="PCIe module above the open sled, with a red arrow showing it being lowered into place"><figcaption><p>Align the PCIe module with the sled, and lower it into place</p></figcaption></figure></div>

2. Install the three screws that secure the PCIe module to the sled.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-092.jpg" alt="PCIe module seated in the sled with three screw positions circled"><figcaption><p>Install the three screws that secure the PCIe module to the sled</p></figcaption></figure></div>

3. Reinstall the sled.
4. Return the server to service. See [Prepare a server for maintenance](prepare-a-server-for-maintenance.md).

**Related topics**

[replace-a-sled.md](replace-a-sled.md "mention")

[prepare-a-server-for-maintenance.md](prepare-a-server-for-maintenance.md "mention")
