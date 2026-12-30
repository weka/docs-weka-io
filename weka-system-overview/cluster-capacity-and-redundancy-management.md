---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/0yXyIrnroN3zIG3qa4W3/weka-system-overview/cluster-capacity-and-redundancy-management
---

# Cluster capacity and redundancy management

Effective cluster capacity and redundancy management are crucial for ensuring data protection, availability, and optimal performance in WEKA systems. This involves understanding key capacity metrics, redundancy configurations, and the system's mechanisms for handling failures.

## Key capacity terms

Understanding the terminology related to storage capacity is fundamental:

* **Raw capacity**: This represents the total physical storage capacity of all SSDs assigned to a WEKA cluster. For example, if a cluster has 10 SSDs, each with 1 terabyte of capacity, the raw capacity is 10 terabytes. This figure automatically updates when more SSDs are added (or removed) from the cluster.
* **Net (usable) capacity**: This is the actual space available on the SSDs for storing user data. The net capacity is derived from the raw capacity and is influenced by several factors:
  * The chosen stripe width and protection level, which dedicate some capacity to system protection.
  * The allocation for hot spares, reserved for redundancy and rebuilds.
  * The WEKA cluster reserved capacity, allocated for internal system operations.
* **Provisioned capacity**: This refers to the total capacity that has been assigned to filesystems within the WEKA cluster. It includes capacity from both SSDs and any configured object stores.
* **Available capacity**: This is the remaining net capacity that can be used to allocate additional capacity to existing filesystems and create new filesystems . It is calculated by subtracting the provisioned capacity from the net capacity.

## Redundancy and protection levels

WEKA employs a distributed RAID system that supports a range of redundancy configurations. These are based on a **D+P model**, where D is the number of data blocks and P is the number of parity blocks. Together they form a **stripe**, the unit WEKA protects and rebuilds. A 6+2 configuration, for example, writes every stripe as 6 data blocks and 2 parity blocks.

The **data stripe width** (D) is the number of data blocks per stripe. A configuration written as 6+P has 6 data blocks per stripe, 16+P has 16 data blocks per stripe, and so on, where P is the selected protection level. Data blocks in a stripe are accessed in parallel by the cluster. A higher D value increases the theoretical I/O speed for a file.

The **protection level** (P) is the number of parity blocks written per stripe. A configuration written as D+2 has two parity blocks per stripe, D+3 has three parity blocks per stripe, and so on (where D is equal to whichever number of data blocks you choose).

The number of data blocks must always be greater than the number of parity blocks, so a 3+3 configuration is not allowed.

**What a protection level protects against**

The protection level is the number of **failure domains** that can fail at the same time without data loss. By default, the cluster stays online when up to 2 failure domains fail at the same time, at every protection level. A higher protection level adds data protection: with protection level 4, the data is safe when 4 failure domains fail at the same time. Each block in a stripe is written to exactly one failure domain, so in a 6+2 cluster, when writing a new stripe, data for a file is written to **8** unique failure domains.

## Failure domains

A **failure domain** is a **user-defined set** of WEKA servers that are susceptible to **simultaneous** failure due to a single root cause. This could be, for example, a shared power circuit or a common network switch malfunction.

Usually, each backend server is its own failure domain, so a protection level of 2 means the cluster will survive 2 servers failing simultaneously.

A failure domain can be configured to instead span **several** servers; for example, a rack whose servers share a power circuit and/or a top-of-rack switch. The protection level would then cover the simultaneous failure of that many racks.

This is why the protection level is not a count of drives. A failure domain can hold several servers, and each server holds several drives, so the number of individual drives the cluster can lose within these failure domains is larger than the protection level. With protection level 2, one server per failure domain, and 10 drives per server, the cluster tolerates the simultaneous loss of all 20 drives in those 2 servers.

For instructions on how to define failure domains, see [planning-a-weka-system-installation.md](../planning-and-installation/bare-metal/planning-a-weka-system-installation.md "mention").

### **Choosing a level**

The selection of an appropriate redundancy level is a balance between fault tolerance, usable storage capacity, and system performance:

* **D+2**: This is the recommended level for most environments, providing a standard degree of fault tolerance. A system with protection level 2 survives the simultaneous loss of 2 failure domains (typically 2 servers).
* **D+3**: This level offers increased data protection and is suitable for environments with stricter data protection requirements. A system with protection level 3 keeps the data safe when 3 failure domains (typically 3 servers) fail at the same time.
* **D+4**: Designed for very large-scale clusters (typically 100+ backend servers) or for scenarios involving critical data that demands maximum redundancy. A system with protection level 4 keeps the data safe when 4 failure domains (typically 4 servers) fail at the same time.

Higher protection levels inherently provide better data durability. However, they also consume more raw storage space for parity blocks, and add a small amount of overhead due to the additional parity calculations for each write.

The protection level for a WEKA cluster is determined at the time of its formation and **cannot be changed later**. If no specific protection level is configured, the system defaults to protection level 2.

{% hint style="info" %}
The documentation generally assumes a homogeneous WEKA system deployment, meaning an equal number of servers and identical SSD capacities per server in each failure domain. For guidance on heterogeneous configurations, contact the [Customer Success Team](../support/getting-support-for-your-weka-system.md#contact-customer-success-team).
{% endhint %}

## Stripe width

**Stripe width** refers to the total number of blocks, both data and parity, that constitute a common protection set. In a WEKA cluster, the stripe width can range from 5 to 20 blocks. This total is composed of 3 to 16 data blocks and 2 to 4 parity blocks. For instance, a stripe width of 18 could represent a configuration of 16 data blocks and 2 parity blocks (16+2).

WEKA uses a **distributed any-to-any protection** scheme. This means that instead of data and parity blocks being confined to fixed protection groups - for example, a specific set of drives - they are distributed across multiple **failure domains** in the cluster. For example, in a configuration with a stripe width of 8 (6 data blocks and 2 parity blocks), these 8 blocks are spread across various servers to enhance resilience.

Like the protection level, the stripe width is also determined during the initial cluster formation and **cannot be altered subsequently**. The stripe width has a direct impact on both system performance (especially write throughput) and the usable storage capacity. Larger stripe widths generally improve write throughput because they reduce the proportion of parity overhead in write operations. This is particularly beneficial for high-ingest workloads, such as initial data loading or applications where most of the work involves writing new data.

## Hot spare capacity

WEKA clusters can be configured to proactively reserve a portion of the total storage space as **virtual hot spare capacity** to ensure that sufficient space is immediately available for data rebuilds in the event of component failures.

The **hot spare capacity** represents the number of failure domains the system can afford to lose and still successfully perform a complete data rebuild, whilst maintaining the system's net capacity. All failure domains in the cluster actively contribute to data storage, and this hot spare capacity is evenly distributed among them.

If not explicitly configured by the administrator, the hot spare value is automatically set to 1. While a higher hot spare count provides greater flexibility for IT maintenance and hardware replacements when the cluster is at capacity, it also necessitates additional hardware to achieve the same net usable capacity.

The number of hot spares configured for a cluster is often represented as a third value in the stripe size calculation. For example, a cluster stripe size of 16 + 2 + 1 represents 16 data blocks, 2 parity blocks and 1 hot spare block per stripe. Unlike the other stripe size options, the hot spare configuration can be adjusted after cluster creation.

## Cluster reserved capacity ratio

After accounting for the capacity dedicated to data protection (parity) and hot spares, WEKA reserves a portion of the remaining capacity for cluster internal use. The reserved ratio is 5 percent on clusters that meet the eligibility requirement below and have the reduced ratio in effect, and 10 percent on all other clusters.

A new cluster that meets the eligibility requirement reserves 5 percent from the time it is created. If the cluster does not meet the requirement when it is created, WEKA checks again each time you activate drives, so adding drives can bring the cluster to 5 percent.

A cluster upgraded from a version without the reduced ratio continues to reserve 10 percent, even if it meets the eligibility requirement, until the reduced ratio is enabled. It is not enabled automatically on upgrade because it increases the net capacity, which can require a larger capacity license. To check whether your cluster is eligible and to enable the reduced ratio, contact the [Customer Success Team](../support/getting-support-for-your-weka-system.md).

### Eligibility requirement

A cluster is eligible when it averages at least 80 RAID placements per bucket. A placement is a 128 MiB chunk on each drive of the stripe. The cluster meets this requirement when:

$$
\text{Raw} \times \frac{\text{FD} - \text{HS}}{\text{FD}} \ge \text{RAID buckets} \times 80 \times 128\ \text{MiB} \times (D + P)
$$

Where:

* **Raw**, **FD**, **HS**, **D**, and **P** are as defined in the SSD net storage capacity calculation below.
* **RAID buckets**: the number of buckets in the cluster, shown by `weka status`. Buckets are logical compute units that divide the workload in the cluster. They are unrelated to S3 or object store buckets.

The 80 placements per bucket equal 10 GiB × stripe width of raw SSD capacity per bucket. For example, with a 16+2 stripe, the cluster needs at least 180 GiB of raw SSD capacity per bucket. Narrower stripes require proportionally less.

The cluster must also have enough failure domains: at least the stripe width (D+P) plus the number of hot spares. For example, with a 5+2 stripe and 1 hot spare, the cluster needs at least 8 failure domains. All containers in the cluster must run a version that supports the reduced ratio. Until the last container is upgraded, the cluster reserves 10 percent.

The cluster returns to the 10 percent reserve if you deactivate drives or increase the number of hot spares so that it no longer meets the requirement. Failed drives do not change the reserve. When the cluster meets the requirement again, for example after you activate drives or decrease the number of hot spares, it returns to 5 percent.

{% hint style="info" %}
To find out whether the cluster reserves 5 percent, look for the `RaidMaxFillRatioBoosted` event. A later `RaidMaxFillRatioReverted` event means the cluster reserves 10 percent again. For capacity planning, use the usable capacity that the cluster reports, which reflects the ratio in effect.
{% endhint %}

### SSD net storage capacity calculation

The formula for calculating the SSD net storage capacity is:

$$
\text{Net} = \text{Raw} \times \frac{\text{FD} - \text{HS}}{\text{FD}} \times \frac{D}{D + P} \times (1 - R)
$$

Where:

* **Net**: SSD net capacity
* **Raw**: SSD raw capacity
* **FD**: number of failure domains
* **HS**: number of hot spares
* **D**: number of data blocks per stripe
* **P**: number of parity blocks per stripe (the protection level)
* **R**: cluster reserved capacity ratio (0.05 on a cluster that meets the eligibility requirement and has the reduced ratio in effect; 0.1 on any other cluster)

**Examples**:

The scenarios assume that the cluster reserves 5 percent.

**Scenario 1**: A homogeneous system of 10 servers, each with 1 terabyte of raw SSD capacity (total 10 TB raw capacity). The system is configured with 1 hot spare and a protection scheme of 6+2 (6 data blocks, 2 parity blocks).

$$
\text{SSD net capacity} = 10\,\text{TB} \times \frac{10 - 1}{10} \times \frac{6}{6 + 2} \times (1 - 0.05) = 6.4125\,\text{TB}
$$

**Scenario 2**: A homogeneous system of 20 servers, each with 1 terabyte of raw SSD capacity (total 20TB raw capacity). The system is configured with 2 hot spares and a protection scheme of 16+2 (16 data blocks, 2 parity blocks).

$$
\text{SSD net capacity} = 20\,\text{TB} \times \frac{20 - 2}{20} \times \frac{16}{16 + 2} \times (1 - 0.05) = 15.2\,\text{TB}
$$

On clusters that reserve 10 percent (R = 0.1), the SSD net capacity in these scenarios is 6.075 TB and 14.4 TB.

## Performance and resilience during failures

### **Data rebuilds**

When drives fail either individually or in aggregate (due to a missing or offline component like a drive or server), WEKA initiates a rebuild process to reconstruct the missing data. Rebuild operations are primarily **read-intensive:** the system reads data from the remaining drives in the affected stripes to reconstruct the lost information, which is then written to available failure domain(s).

A key optimization in WEKA's rebuild process is its behavior when a failed component comes back online. If a failed drive or server returns to an operational state **after** a rebuild has commenced, the rebuild is **automatically aborted**, and the cluster will **redistribute** data back to the returned drives at a lower priority.

This intelligent approach prevents unnecessary data movement and allows the system to quickly restore normal operations, especially in cases of transient failures (for example, servers returning from a brief maintenance window). This significantly differentiates WEKA from traditional systems that often continue lengthy rebuild processes even after the underlying fault has been resolved.

### **Resilience to serial failures**

Beyond the configured **simultaneous failure protection** (N+2, N+3, or N+4), a WEKA cluster also exhibits resilience to [**serial failures**](#user-content-fn-1)[^1] of additional failure domains. This means that as long as each data rebuild operation completes successfully **and** there is sufficient **available** SSD capacity in the cluster, the system can tolerate subsequent serial failure domain losses.

For example: consider a cluster of 20 servers with a stripe width of 18 (16+2). After successfully rebuilding from a simultaneous failure of 2 failure domains, the cluster is **again** resilient to two additional simultaneous server failures. If further serial server failures occur, the system attempts to rebuild its data stripes using the remaining healthy servers to maintain the required stripe width (for example, 18).

Theoretically, this process can continue - subject to sufficient available SSD capacity - until a lower limit of healthy servers is reached. Failures beyond this critical threshold will result in the filesystem going offline.

In the event of serial server failures coupled with insufficient SSD capacity to complete rebuilds, the cluster attempts to **tier data** that currently resides on SSD out to its configured object stores. This is called [**backpressure mode**](#user-content-fn-2)[^2] where the tiering does not consider the age of the data (unlike normal, orderly tiering) but instead tiers data in an approximately random fashion. This process prioritizes data integrity by offloading data to an object store when SSD available capacity is critically low.

### Performance in a degraded state

Data protection keeps the filesystem available while one or more servers, containers, or drives are out of service. During that time, the cluster serves the workload with the remaining resources, so performance follows the resources in service.

If the workload uses the full capacity of the cluster, performance decreases in proportion to the resources out of service. For example, when 10% of the resources are out of service, performance decreases by 10%. If the workload uses less than the full capacity, performance stays the same as long as the remaining resources cover it.

The share of resources that one server represents depends on the cluster size. For example, one server is 1/8 of the backend resources of an 8-server cluster and 1/20 of a 20-server cluster. The same applies to planned maintenance that takes servers or containers out of service, such as a [rolling upgrade](../operation-guide/upgrading-weka-versions.md#what-is-a-non-disruptive-upgrade-ndu).

### Failure domain folding

{% hint style="warning" %}
Folded failure domains present additional risk to a cluster's availability beyond the configured protection level. Ensure your cluster contains at least as many failure domains as the cluster stripe width + 1 (for example, **19** for a cluster with stripe size of 16 + 2).
{% endhint %}

In scenarios where hardware failures persist and components are not replaced promptly, WEKA employs a process called **failure domain folding** to maintain write availability. This process temporarily relaxes the standard requirement that each RAID stripe must span only distinct failure domains (for example, one block per backend storage server within a stripe).

By allowing a single failure domain to effectively appear multiple times within a newly allocated stripe, the system can continue to allocate new stripes and accept write operations even when in a degraded state.

Failure domain folding is automatically triggered when the number of active (healthy) failure domains becomes insufficient to satisfy the original stripe width requirement, which typically occurs due to server deactivation or the loss of multiple drives. This adaptive approach ensures that the system can remain operational and continue to accept writes during extended fault conditions, without necessitating immediate hardware replacement.

The process can be visualized in three stages:

1. **Stage A: Normal operation (all drives active)**: In the initial state, all backend storage servers are operational. Each server is treated as a distinct failure domain. RAID stripes, consisting of data (yellow blocks) and parity (purple blocks), span horizontally across all available failure domains. New stripe allocations proceed normally, utilizing free space across all failure domains. The system is configured with hot spare capacity (equivalent to two full servers) allocated across the system.
2. **Stage B: write blocking after a drive failure**: When a single drive fails, any new stripe that must span all failure domains can no longer be allocated if any one domain lacks sufficient space due to the failure. Even though only one drive has failed, this strict allocation requirement can effectively block new writes. This results in a disproportionate loss of writable capacity relative to the actual size of the failure, particularly noticeable in systems with fewer drives per server.
3. **Stage C: Write recovery through failure domain folding**: To mitigate the blocked write condition, the affected storage server (failure domain) can be manually deactivated. This allows WEKA to apply failure domain folding. The system relaxes the one-domain-per-stripe rule, permitting the reuse of the same failure domain within a newly allocated stripe. This mechanism restores write capability without requiring immediate hardware replacement, ensuring continued system operation under degraded conditions.

<div data-with-frame="true"><figure><img src="../.gitbook/assets/failure_domain_folding.png" alt=""><figcaption><p>Failure domain in action (example)</p></figcaption></figure></div>

### Minimum required healthy failure domains

In the event of repeated serial failures, a minimum number of healthy failure domains is required for the cluster to remain operational. This is represented by the following formula:

$$
\text{Healthy failure domains} = \text{Roundup}\left\{\frac{\text{Data blocks} + \text{Parity blocks}}{\text{Parity blocks}}\right\}
$$

**Examples:**

| Stripe data width + protection level | Minimum required healthy failure domains |
| ------------------------------------ | ---------------------------------------- |
| 5+2                                  | 4                                        |
| 16+2                                 | 9                                        |
| 5+4                                  | 3                                        |
| 16+4                                 | 5                                        |

{% hint style="warning" %}
This minimum is theoretical and does not take into account availability of other required cluster resources.
{% endhint %}

[^1]: **Serial failures:** Refers to a sequence where each data rebuild finishes before another server fails, ensuring one-at-a-time failure handling.

[^2]: Backpressure mode is an emergency response that helps a system continue functioning by offloading data to secondary storage when primary storage is insufficient.
