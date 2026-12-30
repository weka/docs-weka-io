---
description: >-
  Explore the four-server, 2U hardware platform for NeuralMesh cluster
  deployments.
---

# WEKApod 3 overview

WEKApod 3 is a 2U chassis that holds four independent server sleds and up to 56 NVMe drives. Each sled is a separate server and is configured as Nitro, Prime, or Protocol. The chassis shares two redundant power supplies and its cooling fans between the sleds. All four sleds in a chassis must be the same type. Mixing Nitro, Prime, and Protocol sleds in one chassis is not supported.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/01-wekapod-3-front-render.png" alt="The front of a WEKApod 3 chassis with the WEKA bezel"><figcaption><p>WEKApod 3 chassis, front view</p></figcaption></figure></div>

### Scope

You install WEKApod 3 in a standard 19-inch rack in your datacenter. You then deploy the WEKA software on the servers and form a cluster, as you do for other WEKA backend servers.

WEKApod 3 is available with WEKA 5.1.60 release.

### Chassis

The chassis holds four independent server sleds that share the two power supplies and the fans.

You can replace power supplies, fans, NVMe drives, and M.2 boot drives without removing the chassis from the rack.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/A02-wekapod-3-cutaway-render.png" alt="A cutaway of the chassis showing the front drive bays, the fans, and the server sleds"><figcaption><p>WEKApod 3 chassis cutaway: drive bays, fans, and server sleds</p></figcaption></figure></div>

#### Chassis components

| Component                         | Description                                                                                                            |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Server sleds                      | Four independent servers. Each sled has one processor, 14 NVMe drive bays, two M.2 boot drives, and a network adapter. |
| Drive bays                        | 56 NVMe bays per chassis, 14 for each sled: 10 at the front and 4 at the rear.                                         |
| Power supplies                    | Two redundant (1 + 1) power supplies at the rear of the chassis.                                                       |
| Fans                              | Redundant fans with front-to-rear airflow.                                                                             |
| Front bezel                       | A lockable cover for the front of the chassis.                                                                         |
| Rail kit and cable management arm | Mount the chassis in the rack and hold the cables.                                                                     |

#### Sled positions

The sleds are numbered 1 to 4. Viewed from the rear, sled 1 is the lower right sled.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/img-001.png" alt="Front drive-bay map: bays 01 to 40, color-coded by sled"><figcaption><p>Front drive-bay map: bays 01 to 40, color-coded by sled</p></figcaption></figure></div>

A sled is supported only in the slots on its own side of the chassis: left-side servers in the left slots, and right-side servers in the right slots. A chassis with fewer than four sleds ships with a dummy cover in each empty sled bay.

Looking at the front of the chassis, sled 3 is at the top left, sled 4 at the top right, sled 1 at the bottom left, and sled 2 at the bottom right. From the rear, the positions are mirrored.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/Figure_007_R-01-R-04.png" alt="Where the sleds are, seen from the front and from the rear"><figcaption><p>Sleds location: seen from the front and from the rear</p></figcaption></figure></div>

Each sled has its own power button, USB-C port, DisplayPort connector, and status LEDs on the front ear of the chassis. Sleds 3 and 1 are on the left ear, and sleds 4 and 2 are on the right ear.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/Figure_002.png" alt="The front of the chassis with the drive bays numbered by sled, and the front ears of sleds 1 to 4 with the power button, USB-C port, DisplayPort connector, and status LEDs"><figcaption><p>Front of the chassis: drive bays by sled, and the controls on each front ear</p></figcaption></figure></div>

At the rear, each sled has a network adapter, a management port, two M.2 boot drive slots, a Mini IO connector, an ID LED, and four rear drive bays.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/img-003.png" alt="The rear of the chassis with the four sleds and the two power supplies, and one sled in detail with the PCIe ports, M.2 slots, Mini IO connectors, ID LED, and rear drive bays R-01 to R-04"><figcaption><p>Rear panel of the standard chassis, with one sled in detail</p></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../.gitbook/assets/rear-protocol.png" alt="Rear panel of the protocol server chassis, showing four sleds, two power supplies, and one sled in detail with the protocol server network adapter layout."><figcaption><p>Rear panel of the protocol server chassis, with one sled in detail</p></figcaption></figure></div>

#### Drive bays by sled

Each sled owns 10 front bays and 4 rear bays (R-01 to R-04), for 14 drives per sled. The front bays are numbered 01 to 40 and color-coded to match their sled. Every drive bay must hold a drive or an empty drive carrier. Never leave a drive bay empty.

| Sled   | Label color | Front bays | Rear bays |
| ------ | ----------- | ---------- | --------- |
| Sled 1 | Red         | 01–10      | 4         |
| Sled 3 | Blue        | 11–20      | 4         |
| Sled 2 | Yellow      | 21–30      | 4         |
| Sled 4 | Green       | 31–40      | 4         |

### Server types

WEKApod 3 comes in three server types. All four sleds in a chassis are the same type. You cannot mix server types in one chassis.

| Server type | Description                                                                           | Data Drives                        |
| ----------- | ------------------------------------------------------------------------------------- | ---------------------------------- |
| Nitro       | An all-TLC model for performance.                                                     | Up to 14 TLC                       |
| Prime       | A mixed QLC and TLC model for density, managed by AlloyFlash.                         | Up to 13 QLC and 1 TLC cache drive |
| Protocol    | A diskless front-end server that runs the NFS, SMB, and S3 containers of the cluster. | None (diskless)                    |

A Protocol sled has no data drives and carries two network adapters, so the rear of a Protocol chassis differs from the standard rear panel.

A protocol server runs the NFS, SMB, and S3 containers of the WEKA NeuralMesh cluster. It is a full cluster member: it connects to the data network like any other server and serves clients over the data network or a separate client network. Protocol containers need a dedicated configuration filesystem of 100 GB. See Additional protocols.

### Management

Each sled has its own baseboard management controller (BMC) with a 1 GbE port for remote management. The chassis itself has no BMC.

### Accessory kit

The accessory kit has the parts that you use to install and service the chassis:

* Rail kit and cable management arm.
* USB-C multiport adapters and Mini DP to VGA adapters, to connect a keyboard, a mouse, and a monitor to the front ears.
* Mini IO to RJ45 adapters, to connect to the RJ45 ports at the rear of each sled.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/Figure_008.png" alt="The front of the chassis with the USB-C multiport adapters and the Mini DP to VGA adapters that connect to the front ears"><figcaption><p>Front adapters in the accessory kit: USB-C multiport and Mini DP to VGA</p></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../.gitbook/assets/Figure_009.png" alt="The rear of the chassis with the Mini IO to RJ45 adapters that connect to the rear ports of a sled"><figcaption><p>Rear adapter in the accessory kit: Mini IO to RJ45</p></figcaption></figure></div>
