---
description: >-
  Look up the WEKApod 3 chassis and server specifications, the drive options,
  and the power, size, and temperature requirements.
---

# Specifications

## Chassis

| Item                        | Specification                                                                         |
| --------------------------- | ------------------------------------------------------------------------------------- |
| Form factor                 | 2U rack-mount chassis with 4 independent servers                                      |
| Internal fabric             | PCIe Gen 6-ready populated with PCIe Gen 5 components                                 |
| Drive bays                  | 56 NVMe: 40 front and 16 rear (14 per sled)                                           |
| Management                  | BMC with Redfish support on each server                                               |
| Height                      | 2U (3.5 in, 8.9 cm), standard EIA-310 rack unit                                       |
| Width                       | 19 in, standard rack width                                                            |
| Depth                       | 885 mm (34.8 in)                                                                      |
| Power                       | 2 x 3600 W redundant (1 + 1) Titanium level power supplies, IEC 60320 C20 inlet       |
| Cooling                     | Forced air from front to rear, redundant fans that run up to approximately 25,000 RPM |
| Weight, without drives      | 54.4 kg (120 lb) net, 63.1 kg (139 lb) gross                                          |
| Weight, with drives         | 67.1 kg (148 lb) net, 76.2 kg (168 lb) gross                                          |
| Chassis model               | WPC324L                                                                               |
| Input voltage and frequency | 100–240 VAC, 50–60 Hz                                                                 |
| Compliance                  | CE, FCC, UL, CB. Canada UL certification is in progress                               |

<div data-with-frame="true"><figure><img src="../.gitbook/assets/Figure_010.png" alt="The chassis dimensions: 885 mm deep, 438 mm wide, and 87 mm high"><figcaption><p>Chassis dimensions</p></figcaption></figure></div>

## Server sleds

| Item            | Nitro                                         | Prime                                                                                             | Protocol                                      |
| --------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| Processor       | 1 x Intel Xeon 6710E, 64 cores                | 1 x Intel Xeon 6710E, 64 cores                                                                    | 1 x Intel Xeon 6710E, 64 cores                |
| Memory          | 512 GB DDR5 (8 x 64 GB)                       | 512 GB DDR5 (8 x 64 GB), or 1 TB DDR5 (8 x 128 GB). Prime servers with 122.88 TB drives require 1 TB | 256 GB DDR5 (4 x 64 GB)                       |
| Network adapter | 1 x NVIDIA ConnectX-8 (CX8), dual-port 400G   | 1 x NVIDIA ConnectX-8 (CX8), dual-port 400G                                                       | 2 x NVIDIA ConnectX-8 (CX8), dual-port 400G   |
| Drive bays      | 14 NVMe                                       | 14 NVMe                                                                                           | None (diskless)                               |
| Drive type      | E3.S or E3.L, all TLC                         | E3.S or E3.L, mixed QLC and TLC, managed by AlloyFlash                                            | Not applicable                                |
| Boot drives     | 2 x M.2 1.92 TB NVMe                          | 2 x M.2 1.92 TB NVMe                                                                              | 2 x M.2 1.92 TB NVMe                          |
| Management      | 1 x 1 GbE management port, 1 x 1 GbE BMC port | 1 x 1 GbE management port, 1 x 1 GbE BMC port                                                     | 1 x 1 GbE management port, 1 x 1 GbE BMC port |

{% hint style="warning" %}
Do not mix x4 and x8 DIMMs in a server. Do not mix DIMM densities or frequencies.
{% endhint %}

## Drive options

The front drive trays are E3.L trays. An adapter in each tray holds an E3.S drive. To convert a tray, see Customer-replaceable parts.

| Model       | Drives in each server                      |
| ----------- | ------------------------------------------ |
| Nitro 8TB   | 7 or 14 x 7.68 TB TLC                      |
| Nitro 15TB  | 7 or 14 x 15.36 TB TLC                     |
| Nitro 30TB  | 7 or 14 x 30.72 TB TLC                     |
| Prime 30TB  | 6 to 13 x 30.72 TB QLC and 1 x 6.4 TB TLC  |
| Prime 61TB  | 6 to 13 x 61.44 TB QLC and 1 x 6.4 TB TLC  |
| Prime 122TB | 6 to 13 x 122.88 TB QLC and 1 x 6.4 TB TLC |

## Packaging

The packaged chassis is 1210 mm long, 615 mm wide, and 330 mm high, and weighs 63.1 kg.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/015-1.1-features-8.png" alt="The packaged chassis dimensions: 1210 mm long, 615 mm wide, 330 mm high, 63.1 kg" width="563"><figcaption><p>Packaged chassis dimensions</p></figcaption></figure></div>

## Safety and environmental requirements

* Install the chassis only in a restricted-access location.
* Fill every drive bay with a drive or an empty drive carrier, and every module bay with a module or a dummy cover. Never leave a bay empty.
* Do not cover the ventilation openings.

| Item                  | Requirement                                 |
| --------------------- | ------------------------------------------- |
| Operating temperature | 10°C to 30°C (50°F to 86°F)                 |
| Operating humidity    | 8% to 90% relative humidity, non-condensing |
| Storage humidity      | 5% to 95% relative humidity, non-condensing |
