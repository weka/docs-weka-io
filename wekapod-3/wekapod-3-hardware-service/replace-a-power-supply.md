---
description: >-
  Replace one of the two redundant power supplies in a WEKApod 3 chassis without
  taking the servers offline.
---

# Replace a power supply

The two power supplies run as a redundant pair, so you can replace one while the other keeps the chassis powered. No NeuralMesh software steps are required.

{% embed url="https://wekaio.wistia.com/s/cm1qnne0rmbtzja" %}
Video: Replace a power supply in a WEKApod 3 chassis
{% endembed %}

### Replace the power supply

1. Disconnect the power cable from the power supply, and release the retention strap.
2. Press the release latch and slide the power supply out of its bay.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-070.jpg" alt="Rear of the chassis with one power supply partly pulled out of its bay and a red arrow pointing away from the chassis"><figcaption><p>Slide the power supply out of its bay</p></figcaption></figure></div>

3. Slide the new power supply into the bay until it seats and the latch clicks.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-071.jpg" alt="Rear of the chassis with a new power supply aligned with its bay and a red arrow pointing into the chassis"><figcaption><p>Slide the new power supply into the bay until it seats</p></figcaption></figure></div>

4. Attach the retention strap to the power supply handle, and reconnect the power cable.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/img-072.jpg" alt="Power supply with a green handle and a retention strap with a cable clip; a red arrow shows the strap pin fitting into the hole next to the handle"><figcaption><p>Clip the retention strap around the power cable, and fit its pin into the hole next to the handle</p></figcaption></figure></div>

### Verify the replacement

Run the following command and confirm that the hardware alert for the power supply clears:

```bash
weka alerts
```

**Related topics**

[replace-a-fan.md](replace-a-fan.md "mention")
