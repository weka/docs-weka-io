---
description: >-
  Identify the WEKApod 3 parts that you can replace yourself. Replace a drive
  and its carrier, convert a carrier between E3.S and E3.L drives, and replace
  the front bezel.
---

# Customer-replaceable parts

## Overview

Some WEKApod 3 parts are customer-replaceable units (CRUs): you replace them yourself. Contact the Customer Success Team (CST) to replace any other part. At a dark site or another restricted-access site, you can replace the other parts yourself, including the power supplies, by following the replacement procedures and the guidance of the CST. WEKA strongly recommends that a field engineer replaces the network adapter, the empty chassis, and the DIMMs. The power supplies, fans, and drives are hot-swappable.

| Part                                                                 | Replaced by |
| -------------------------------------------------------------------- | ----------- |
| Front bezel                                                          | You         |
| NVMe drive and drive carrier                                         | You         |
| Rail kit                                                             | You         |
| Cable management arm                                                 | You         |
| Accessory kit                                                        | You         |
| Server sled, fan, power supply, DIMM, network adapter, empty chassis | CST         |

### Safety

* Follow electrostatic discharge (ESD) precautions. Wear a wrist strap and handle parts by their edges.
* Replace one part at a time, unless the CST instructs you otherwise.
* Before you open a sled or the chassis cover, shut down the server and disconnect its power, as the procedure describes.

{% hint style="warning" %}
The fan is the exception. It is hot-swappable, and you open the center section of the top cover while the servers keep running. See Replace a fan.
{% endhint %}

### Replace a drive

Replace a failed drive in the chassis front. The drive sits in a carrier that you pull out of its bay.

A drive replacement needs software steps before and after the physical replacement. Follow the Replace a failed drive procedure in the operation guide, and use the steps in this topic for the physical replacement.

{% embed url="https://wekaio.wistia.com/s/x20houxf0ezqsop" %}
Video: Replace a drive module in a WEKApod 3 chassis
{% endembed %}

**Before you begin**

* Identify the failed drive. This does not apply to the M.2 boot drives.
* Deactivate the failed drive, and then remove it from the cluster: `weka cluster drive deactivate <uuid>`, and then `weka cluster drive remove <uuid>`.
* Run `weka status rebuild`, and confirm that it reports "No rebuild is currently in progress". This prevents data loss if you pull the wrong drive.
* Locate the drive that the alert or the locate LED identifies.

{% hint style="warning" %}
A removed drive cannot be recovered.
{% endhint %}

**Procedure**

1. Press the carrier release button, and then pull the carrier handle down.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/033-2.5-e3-s-e3-l-ssd-trays-installation-and-removal-1.png" alt="The carrier release button and the handle rotating outward" width="375"><figcaption><p>Press the carrier release button and rotate the handle outward</p></figcaption></figure></div>

2. Pull the carrier out of the bay.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/034-2.5-e3-s-e3-l-ssd-trays-installation-and-removal-2.png" alt="The drive carrier pulled straight out of the chassis" width="318"><figcaption><p>Pull the drive carrier out of the bay</p></figcaption></figure></div>

3. Align the new carrier with the empty bay, and slide it in.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/035-2.5-e3-s-e3-l-ssd-trays-installation-and-removal-3.png" alt="The new drive carrier angled into the empty bay, with the insertion direction marked" width="318"><figcaption><p>Align the new carrier with the empty bay and slide it in</p></figcaption></figure></div>

4. Press the carrier release button, and push the carrier in until it clicks.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/036-2.5-e3-s-e3-l-ssd-trays-installation-and-removal-4.png" alt="The drive carrier pushed fully into the bay" width="375"><figcaption><p>Push the carrier in until it clicks</p></figcaption></figure></div>

5. Contact the Customer Success Team (CST) to add the new drive to the cluster. The steps depend on the drive type and on whether the system runs protocols.

{% hint style="info" %}
The system supports partially populated chassis. Fill each bay that has no drive with an empty carrier, not a blank. Drives are hot-swappable.
{% endhint %}

### Convert a drive carrier between E3.S and E3.L

The WEKApod 3 chassis supports only E3.S and E3.L drives. These drives use the same carrier. To switch between the two drive types, change the adapter in the carrier.

**Procedure**

1. Hold the adapter by the brackets.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/037-2.5-e3-s-e3-l-ssd-trays-installation-and-removal-5.png" alt="The two finger openings on the adapter bracket of the drive carrier" width="375"><figcaption><p>Hold the adapter by the finger openings on the bracket</p></figcaption></figure></div>

2. Pull the adapter outward to disengage it from the carrier.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/038-2.5-e3-s-e3-l-ssd-trays-installation-and-removal-6.png" alt="The adapter lifted outward at the hinge to disengage it from the carrier" width="375"><figcaption><p>Lift the adapter outward at the hinge</p></figcaption></figure></div>

3. Remove the adapter from the carrier.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/039-2.5-e3-s-e3-l-ssd-trays-installation-and-removal-7.png" alt="The adapter lifted off the drive carrier" width="375"><figcaption><p>Lift the adapter off the drive carrier</p></figcaption></figure></div>

### Replace the front bezel

Remove the bezel and fit a new one. See the bezel steps in Install the hardware.

**What to do next?**

If a part that only the CST replaces fails, contact the CST.

When you open a case, include the business impact, the time that the issue started, and the affected environment: cluster version, deployment type, error messages and alerts, and any recent changes. If WEKA Home is enabled, upload diagnostics with `weka diags upload`. To enable WEKA Home, run `weka cloud enable`.
