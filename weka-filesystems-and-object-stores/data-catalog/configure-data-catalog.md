---
description: >-
  Deploy and configure data catalog to enable high-performance data indexing and
  metadata management across filesystems.
---

# Configure data catalog

## Data catalog architecture

Gain insights into how data catalog components collaboratively function to index and query filesystem metadata at scale. By deploying dedicated catalog services, the system concurrently scans modified files and stores searchable metadata in a centralized index database.

#### Catalog components

The catalog feature integrates several components within the WEKA cluster to manage and query metadata:

* **Data service containers:** The compute units that power catalog services. The catalog runs on every data service container: one serves as the coordinator and the others function as workers.
* **Difflist:** A service that runs on the data service containers to detect changes in the filesystems.
* **Data manager:** The component that manages rolling snapshots used by the difflist to track data changes.
* **Index database:** The central repository that receives indexed fields and stores results for metadata queries.
* **Index filesystem (.indexfs):** A dedicated filesystem that stores catalog index data.
* **Query API and GUI:** Interfaces used to access and visualize the indexed metadata.

**Related topics**

[set-up-a-data-services-container-for-background-tasks.md](../../operation-guide/set-up-a-data-services-container-for-background-tasks.md "mention")

[#track-filesystem-changes-with-the-difflist-rest-api](../snapshots/#track-filesystem-changes-with-the-difflist-rest-api "mention")

#### Catalog workflow

The data catalog maintains synchronization through a structured three-step process:

1. **Snapshot management:** The Data manager creates rolling snapshots of the filesystems to provide a reference point for the Difflist.
2. **Parallel scanning:** The system identifies changed files and scans them in parallel across the data service containers to maintain high performance.
3. **Indexing and storage:** The service indexes common metadata fields and sends the results to the Index database. This data is stored on the **index filesystem** for long-term retention and querying.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Data_catalog_arch.png" alt=""><figcaption><p>Catalog architecture</p></figcaption></figure></div>

## Access by role

The data catalog works in the Root tenant. It indexes the filesystems of the Root tenant, and only users in the Root tenant query the indexed metadata.

What you can do with the data catalog depends on your role:

* **Cluster Admin:** Read catalog data, change indexing, delete metadata and query jobs, and change the catalog configuration.
* **Tenant Admin of the Root tenant:** Read catalog data, change indexing, and delete the metadata of one filesystem at a time.
* **Read-only:** Read catalog data, including the query results of other users.
* **Tenant Admin of another tenant:** View the catalog status and configuration.

The Regular, S3, and CSI roles have no access to the data catalog.

## Deploy the catalog services

Configure the infrastructure and filesystems required to activate catalog services for your data.

#### Before you begin

* The catalog runs on every data service container.&#x20;
* Each DataService process on a server needs free memory for the catalog: 4.5 GB by default, up to 64 GB, set with `--memory`. Each core of a data service container runs one DataService process. If a server runs more than one DataService process, it needs the catalog memory for each process.
* In addition, each data service container requires at least 6.5 GB of free memory for the operating system. With the default setting, a server with 1 core needs 11 GB of free memory, and a server with 4 cores needs 24 GB. A process that does not find enough free memory stops and is not restarted. For 1 core, the recommended total is 16 GB, including the free memory for the operating system. Leave this memory free on the server, and do not add it to the memory of the data service container.
* Each process takes it when it starts and holds it for as long as the catalog exists. We don't recommend installing on protocol servers where you are running NFS, SMB and S3.&#x20;
* The catalog memory that you set with `--memory` is in addition to the memory already allocated to the data service container.
* On Kubernetes, the operator adds 16 GB to the container memory. Set the catalog memory with `spec.additionalMemory.dataServices`.
* The catalog does not require frontend containers.
* For optimal operation, ensure a minimum of 500 GB of available storage for the index filesystem (`.indexfs`). See [#sizing-guidelines](configure-data-catalog.md#sizing-guidelines "mention").

#### Procedure

1. **Create the configuration filesystem:** New clusters do not create `.config_fs` by default. Create it if it does not already exist. Existing clusters already include this filesystem.

```bash
weka fs add .config_fs default 55GB
```

{% hint style="info" %}
The catalog runs on Data Services containers, which need 22 GB in `.config_fs` for background tasks, so 55 GB is enough for a cluster that runs only the catalog. If the cluster also runs protocol containers, set `.config_fs` to at least 122 GB.
{% endhint %}

2. **Create the index filesystem:** Add the `.indexfs` filesystem. Use the command that matches your environment. Do not attach an object store to it. Tiering `.indexfs` is not supported.

**Test and development clusters:** Use 500 GB.

<pre class="language-bash"><code class="lang-bash"><strong>weka fs add .indexfs default 500GB
</strong></code></pre>

**Production clusters:** Size the filesystem according to the [sizing guideline](configure-data-catalog.md#sizing-guidelines). Use thin provisioning to make better use of SSD capacity and leave room for data growth. The following example suits up to 1 billion objects:

<pre class="language-bash"><code class="lang-bash"><strong>weka fs add .indexfs default 5TB --thin-provision-min-ssd 3TB --thin-provision-max-ssd 5TB
</strong></code></pre>

3. **Deploy data service containers:**

Run the following command on each server that runs catalog services. To improve catalog performance:

* Configure every Data Services container with the same number of cores. Increase the allocation from 1 to N cores (maximum 4 cores).
* Set the DPDK network interface by using the `--net` option. For details, see [Networking](../../weka-system-overview/networking-in-wekaio.md).

```bash
sudo weka local setup container \
  --name dataservN \
  --base-port 14400 \
  --join-ips <CLUSTER_LEADER_IP> \
  --only-dataserv-cores \
  --allow-mix-setting \
  --cores 1 \
  --net <INTERFACE>
```

You can use the same name on all servers or increment it across servers (for example, `dataserv0`, `dataserv1`, and so on).Run the container setup command again after removal.

4. Set **global configuration of data service** container by running the following command on any of the cluster servers.

{% code overflow="wrap" %}
```bash
weka dataservice global-config set --config-fs .config_fs
```
{% endcode %}

5. **Initialize the catalog services:**
   1.  Create the catalog cluster on the index filesystem. The catalog runs on every data service container, so you do not specify containers. Optionally, use `--memory` to set the memory that each DataService process sets aside for the catalog. The default is 4 GiB (about 4.5 GB), and the maximum is 64 GiB.

       ```bash
       weka catalog cluster add .indexfs
       ```
6.  Wait for 30 seconds and then check if the catalog services are active:

    <pre class="language-bash"><code class="lang-bash"><strong>weka catalog cluster status
    </strong></code></pre>

    Output example:

    ```bash
    SERVICE NAME         CONTAINER ID HOSTNAME                    CONTAINER IP          STATUS ROLE        MEMORY MEMORY REASON MEMORY TARGET MEMORY MAPPED
    catalog-coordinator  18           ip-10-0-14-241.ec2.internal dataserv  10.0.14.241 active COORDINATOR UP     NONE          4 GiB     4 GiB
    catalog-worker-2     19           ip-10-0-7-231.ec2.internal  dataserv  10.0.7.231  active WORKER      UP     NONE          4 GiB     4 GiB
    ```
7. **Enable indexing:**
   1.  Enable the catalog feature on your specified filesystem. Replace `fs-name` with the name of the filesystem you want to index.

       ```bash
       weka fs update <fs-name> --index-enabled true
       ```
   2.  View the filesystem listing as seen from the catalog perspective:

       ```bash
       weka catalog fs status
       ```

       Output example:

       ```bash
       FILESYSTEM  INDEXING  HAS METADATA  SNAPSHOTS  LATEST SNAPSHOT          OLDEST SNAPSHOT          LAST INGEST          LAST ERROR
       fs1         Enabled   Yes                  10  cat-ingest-2.2612241402  cat-ingest-2.2612241059  2026-12-24 12:03:02  -
       ```
   3.  Verify catalog configuration:

       ```bash
       weka catalog config show
       ```

       Output example:

       ```bash
       Indexing enabled: true
         Index filesystem: .indexfs (ID: FSId<2>)
              Coordinator: ip-10-0-14-241.ec2.internal (ID: HostId<18>)
                       IP: 10.0.14.241
                   Memory: 4 GiB
        Indexing interval: 1d 0:00:00h
                Retention: hourly 6, daily 6, weekly 2, monthly 6
       Max retained points: 32
         Max ingest tasks: 1
       Query jobs at once: 10
         Results capacity: unset (no limit)
          Max result size (diffs): 1 GiB 
       ```
8.  **Configure index interval and snapshot retention period:** Adjust these settings to match your workload needs. They determine how often data is indexed and how many point-in-time access points are kept. By default, the index interval is 1 day, and the catalog keeps 6 hourly, 6 daily, 2 weekly, and 6 monthly points, up to a maximum of 32 retained points. Use the following command to update these configurations:

    ```shell
    weka catalog config update --index-interval <time> --keep-hourly <hours> --keep-daily <days> --keep-weekly <weeks> --keep-monthly <months>
    ```

    Supported time units:

    * `--index-interval`: Accepts values in minutes, hours, days, or weeks (for example: `2h`, `1d5h` , `3d8h30m`, `7d`). Valid range: 1h–7d. Default: 1d.
    * `--keep-hourly`, `--keep-daily`, `--keep-weekly`, `--keep-monthly`: The number of the newest hours, days, weeks, or months whose last access point is kept. The defaults are 6, 6, 2, and 6.

{% hint style="info" %}
The duration of the initial Data Catalog snapshot creation is proportional to the total number of objects (files and directories) in the filesystem. For approximate baseline and differential snapshot creation times, refer to **Sizing for baseline indexing time** below. The Data Catalog UI remains unpopulated until the first snapshot has been successfully created.
{% endhint %}

### Troubleshoot catalog deployment issues

Resolve issues related to container deployment and catalog services operations by following these resolution steps.

#### Troubleshoot container deployment

<details>

<summary>Container with name already exists</summary>

**Resolution:**

1. If a container exists but is not functional, remove it manually by running `weka local stop <name>` and `weka local rm <name>`.
2. Run the container setup command again after removal.

</details>

<details>

<summary>Container not found after creation</summary>

**Resolution:** Wait 30 seconds, and then check again. If containers do not appear in `weka cluster container`, verify the following:

* Network connectivity to the cluster leader process.
* The accuracy of the `--join-ips` value.

</details>

#### Troubleshoot catalog cluster operations

<details>

<summary>Catalog cluster status shows inactive</summary>

**Resolution:**

1. Check the cluster state:

```bash
weka catalog cluster status
```

2. Verify that all data service containers are in the `UP` state:

```bash
weka cluster container
```

3. For any failed container, SSH to the server and restart it:

```bash
weka local stop <name>
weka local start <name>
```

</details>

<details>

<summary>Indexing does not progress</summary>

**Resolution:**

1. Verify indexing is enabled by checking the `Indexing` column in `weka catalog fs status`.
2. Check the index interval with `weka catalog config show`.
3. Ensure the catalog services have a sufficient number of servers configured and running with active status.

</details>

<details>

<summary>Catalog tasks are stuck or slow</summary>

**Resolution:**

1. Run `weka cluster task --show-catalog` to view the progress of each ingestion phase.
2. Identify the phase with the longest elapsed time and investigate resource availability on those specific containers.

</details>

<details>

<summary>Queries are refused when too many run at once</summary>

The cluster runs or queues up to 10 query jobs at once. A further query is refused with HTTP 503 and the message `Too many query jobs: 10 queued or running (at most 10); retry later`. Send the query again after one of the running queries finishes.

Repeating a query that is still running does not start a second job. The repeated request joins the one already in progress and returns the same result.

</details>

<details>

<summary>Adding memory does not increase how many queries run at once</summary>

Queries run inside the catalog memory. They do not need memory beyond it.

Raising `--memory` lets each server run more query work and more ingests at the same time. It does not change the limit of 10 query jobs at once.

</details>

### Catalog diagnostic command reference

To monitor and diagnose the health of the catalog cluster, use these CLI commands. Review the example outputs to understand the expected results for these diagnostic commands.

#### Display catalog cluster status

`weka catalog cluster status`

Check the overall health of the catalog services. Ensure each container displays a status of `active` during normal operation. Use this as the initial step when troubleshooting catalog-related issues.

<details>

<summary>Example</summary>

```bash
$ weka catalog cluster status
SERVICE NAME         CONTAINER ID  HOSTNAME                     CONTAINER  IP           STATUS  ROLE         MEMORY  MEMORY REASON  MEMORY TARGET  MEMORY MAPPED
catalog-coordinator  18            ip-10-0-14-241.ec2.internal  dataserv   10.0.14.241  active  COORDINATOR  UP      NONE           4 GiB          4 GiB
catalog-worker-2     19            ip-10-0-7-231.ec2.internal   dataserv   10.0.7.231   active  WORKER       UP      NONE           4 GiB          4 GiB
```

</details>

#### List cluster containers

`weka cluster container`

This section details all containers within the cluster, including data service (`dataserv`) containers. It provides information on the status, host, and resource allocation for each container. This is useful for verifying that all `dataserv` containers are running and properly registered.

<details>

<summary>Example</summary>

{% code fullWidth="true" %}
```bash
$ weka cluster container
CONTAINER ID  HOSTNAME         CONTAINER  IPS             STATUS  REQUESTED ACTION  RELEASE                                      FAILURE DOMAIN  CORES  MEMORY   UPTIME     LAST FAILURE  REQUESTED ACTION FAILURE
0             sphere-0  drives0     10.121.113.136  UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-000         2      3.14 GB  4:29:43h  
1             sphere-1  drives0     10.121.40.40    UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-001         2      3.14 GB  4:29:49h  
2             sphere-2  drives0     10.121.74.183   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-002         2      3.14 GB  4:29:48h  
3             sphere-3  drives0     10.121.43.123   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-003         2      3.14 GB  4:29:43h  
4             sphere-4  drives0     10.121.101.84   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-004         2      3.14 GB  4:29:50h  
5             sphere-5  drives0     10.121.10.21    UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-005         2      3.14 GB  4:29:49h  
6             sphere-6  drives0     10.121.97.143   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-006         2      3.14 GB  4:29:42h  
7             sphere-6  compute0    10.121.97.143   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-006         3      6.81 GB  4:27:25h  
8             sphere-0  compute0    10.121.113.136  UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-000         3      6.81 GB  4:27:25h  
9             sphere-1  compute0    10.121.40.40    UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-001         3      6.81 GB  4:27:26h  
10            sphere-5  compute0    10.121.10.21    UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-005         3      6.81 GB  4:27:25h  
11            sphere-4  compute0    10.121.101.84   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-004         3      6.81 GB  4:27:24h  
12            sphere-2  compute0    10.121.74.183   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-002         3      6.81 GB  4:27:24h  
13            sphere-3  compute0    10.121.43.123   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-003         3      6.81 GB  4:27:24h  
14            sphere-5  frontend0   10.121.10.21    UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-005         1      1.48 GB  4:27:14h  
15            sphere-4  frontend0   10.121.101.84   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-004         1      1.48 GB  4:27:13h  
16            sphere-1  frontend0   10.121.40.40    UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-001         1      1.48 GB  4:27:15h  
17            sphere-3  frontend0   10.121.43.123   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-003         1      1.48 GB  4:27:13h  
18            sphere-0  frontend0   10.121.113.136  UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-000         1      1.48 GB  4:27:13h  
19            sphere-6  frontend0   10.121.97.143   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-006         1      1.48 GB  4:27:14h  
20            sphere-2  frontend0   10.121.74.183   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7  DOM-002         1      1.48 GB  4:27:13h  
21            sphere-5  dataserv0   10.121.10.21    UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7                     0              1:58:39h  
22            sphere-4  dataserv0   10.121.101.84   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7                     0              1:58:39h  
23            sphere-3  dataserv0   10.121.43.123   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7                     0              1:58:39h  
24            sphere-6  dataserv0   10.121.97.143   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7                     0              1:58:39h  
25            sphere-2  dataserv0   10.121.74.183   UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7                     0              1:58:39h  
26            sphere-0  dataserv0   10.121.113.136  UP      NONE            5.1.2.787-17c29aa703f2bc560f787173130a15b7                     0
```
{% endcode %}

</details>

#### Show catalog configuration

`weka catalog config show`

Displays the catalog configuration settings, including the index filesystem status, snapshot scheduling frequency, retention period, and the maximum number of concurrent ingest tasks.

<details>

<summary>Example</summary>

```bash
$ weka catalog config show
Indexing enabled: true
  Index filesystem: .indexfs (ID: FSId<2>)
       Coordinator: ip-10-0-14-241.ec2.internal (ID: HostId<18>)
                IP: 10.0.14.241
            Memory: 4 GiB
 Indexing interval: 1d 0:00:00h
         Retention: hourly 6, daily 6, weekly 2, monthly 6
Max retained points: 32
  Max ingest tasks: 1
Query jobs at once: 10
  Results capacity: unset (no limit)
   Max result size (diffs): 1 GiB
```

</details>

#### List filesystem snapshots

`weka catalog metadata show <fs-name>`

Lists all catalog point-in-time snapshots (not filesystem snapshots) for a specified filesystem. These snapshots are essential for the catalog's data ingestion strategy, as they help discover changes between point-in-time snapshot names. This understanding is crucial for the catalog indexing pipeline.

<details>

<summary>Example</summary>

```bash
$ weka catalog metadata show catalogtest
SEQ  SNAPSHOT                ACCESS POINT           SNAPSHOT TIME         REFERENCE             STARTED              COMPLETED            TASK ID       EVENTS ID          VIEW ID              FS META ID           METRICS ID
40   cat-ingest-3.2604061605 @GMT-2026.04.06-13.06.01 2026-04-06T13:06:02 cat-ingest-3.2604061603 2026-04-06T13:06:03 2026-04-06T13:06:12 CWTaskId<327> 25459437255425818 7342889946016094527 2236839568792752410 8008097189329068864
39   cat-ingest-3.2604061603 @GMT-2026.04.06-13.04.01 2026-04-06T13:04:02 cat-ingest-3.2604061601 2026-04-06T13:04:03 2026-04-06T13:04:12 CWTaskId<321> 25459437255425818 7342889946016094527 5380056034073099149 5760528872397688708
38   cat-ingest-3.2604061601 @GMT-2026.04.06-13.02.01 2026-04-06T13:02:02 cat-ingest-3.2604061559 2026-04-06T13:02:03 2026-04-06T13:02:12 CWTaskId<314> 25459437255425818 7342889946016094527 8978198626367922268 7109968065680670082
37   cat-ingest-3.2604061559 @GMT-2026.04.06-13.00.01 2026-04-06T13:00:02 cat-ingest-3.2604061557 2026-04-06T13:00:03 2026-04-06T13:00:11 CWTaskId<307> 25459437255425818 7342889946016094527 5670197150205091422 1674236124679297555
36   cat-ingest-3.2604061557 @GMT-2026.04.06-12.58.01 2026-04-06T12:58:02 cat-ingest-3.2604061555 2026-04-06T12:58:02 2026-04-06T12:58:11 CWTaskId<301> 25459437255425818 7342889946016094527 2326292917784777347 853921236900376655
35   cat-ingest-3.2604061555 @GMT-2026.04.06-12.56.01 2026-04-06T12:56:02 cat-ingest-3.2604061553 2026-04-06T12:56:02 2026-04-06T12:56:12 CWTaskId<294> 25459437255425818 7342889946016094527 3516686023505608780 520645449336946985
34   cat-ingest-3.2604061553 @GMT-2026.04.06-12.54.01 2026-04-06T12:54:03 cat-ingest-3.2604061551 2026-04-06T12:54:03 2026-04-06T12:54:13 CWTaskId<288> 25459437255425818 7342889946016094527 3385908729197653719 4551599420237089072
```

</details>

#### Monitor ingestion tasks

`weka cluster task --show-catalog`

Use this essential diagnostic command to monitor catalog ingestion progress. It displays the ongoing ingestion phases, elapsed time for each phase, and the percentage of completion. Use this data to pinpoint bottlenecks and track overall catalog data processing advancement effectively.

<details>

<summary>Example</summary>

```bash
$ weka cluster task --show-catalog
TASK ID  TYPE            STATE    PHASE          PROGRESS  USER PAUSED  DESCRIPTION                                                   TIME
245      CATALOG_INGEST  RUNNING  RESOLVING 2/6        0%  False        Indexing snapshot changes of filesystem fs1 into the catalog  3.35s
```

</details>

## Sizing guidelines

Use the following guidelines to determine the hardware resources required for the catalog deployment before enabling indexing. Resource requirements scale with the number of filesystem objects and the anticipated data growth rate.

#### Find the filesystem statistics

If you already have current filesystem statistics, skip this section and continue to [Sizing for the catalog deployment](configure-data-catalog.md#sizing-for-the-catalog-deployment).

{% hint style="info" %}
Run this script on smaller filesystems. For filesystems at terabyte or petabyte scale, estimate the object count from the used capacity instead. See the capacity estimate in Sizing for the catalog deployment.
{% endhint %}

Save the following script as `filestats.sh`, and then run it on a filesystem to measure its object count and directory-to-file ratio:

<details>

<summary>filestats.sh</summary>

{% code title="filestats.sh" overflow="wrap" %}
```bash
#!/bin/bash

# Check if a directory path is provided
TARGET_DIR="${1:-.}"

if [ ! -d "$TARGET_DIR" ]; then
    echo "Error: Directory '$TARGET_DIR' does not exist."
    exit 1
fi

echo "Analyzing file system structure for: $TARGET_DIR"
echo "Please wait, scanning (Optimized Single-Pass)..."
echo "------------------------------------------------"

# 1 & 2. Single-Pass Scan for Files, Directories, and Depth
# We use 'find' to output type (%y) and depth (%d) exactly once.
# 'awk' processes this stream in RAM to tally everything instantly.
read total_files total_dirs max_depth <<< $(find "$TARGET_DIR" -mindepth 0 -printf '%y %d\n' 2>/dev/null | awk '
    $1 == "f" { files++ }
    $1 == "d" { 
        dirs++; 
        if ($2 > max_d) max_d = $2 
    }
    END { print files+0, dirs+0, max_d+0 }
')

# Calculate Total Items (Files + Directories)
total_items=$((total_dirs + total_files))

# 3. Perform Calculations (Using awk for floating point math)

# Formula 1.A: Average Breadth (Fan-out)
# B_avg = Total Items / Total Directories
if [ "$total_dirs" -gt 0 ]; then
    avg_breadth=$(awk "BEGIN {printf \"%.2f\", $total_items / $total_dirs}")
else
    avg_breadth="0"
fi

# Formula 1.C: Directory-to-File Ratio
# R_df = Total Directories / Total Files
if [ "$total_files" -gt 0 ]; then
    dir_file_ratio=$(awk "BEGIN {printf \"%.4f\", $total_dirs / $total_files}")
else
    dir_file_ratio="Infinite (No files)"
fi

# 4. Output Results

echo "### Raw Statistics"
echo "Total number of files exist in the input folder path: $total_files"
echo "Total Directories:                                    $total_dirs"
echo "Total Items (Files + Dirs):                           $total_items"
echo ""
echo "### Complexity Metrics"
echo "------------------------------------------------"
echo "1.A Average Breadth (Fan-out):  $avg_breadth"
echo "    (Formula: Items / Dirs)"
echo "    -> Interpretation: On average, each folder contains $avg_breadth items."
echo ""
echo "1.B Maximum Depth:              $max_depth levels"
echo "    (Formula: Longest path segment count)"
echo "    -> Interpretation: The deepest nesting level relative to start."
echo ""
echo "1.C Dir-to-File Ratio:          $dir_file_ratio"
echo "    (Formula: Dirs / Files)"
echo "    -> Interpretation: value > 0.5 implies deep/sparse nesting."
echo "                       value near 0 implies flat/dense structure."
echo "------------------------------------------------"

# 5. Generalization / Classification
echo "### Generalized Classification"
echo -n "Structure Type: "

# Simple logic to classify based on the metrics
# We use 'bc' for floating point comparison. If 'bc' is missing, it defaults to a basic check.
if command -v bc >/dev/null 2>&1; then
    if (( $(echo "$avg_breadth > 500" | bc -l) )); then
        echo "FLAT / PARKING LOT (High Breadth)"
    elif [ "$max_depth" -gt 10 ]; then
        echo "DEEP / SKYSCRAPER (High Depth)"
    elif (( $(echo "$dir_file_ratio > 0.5" | bc -l) )); then
        echo "SPARSE MESH (High Overhead)"
    else
        echo "BALANCED TREE"
    fi
else
    # Fallback if 'bc' is not installed
    echo "BALANCED TREE (Install 'bc' for precise classification)"
fi
```
{% endcode %}

</details>

```bash
chmod +x filestats.sh
./filestats.sh /mnt/weka/<filesystem_name>
```

**Script example output**

Use the **Total Items** count from the script output to find the matching filesystem size in the sizing tables below. For example, 40 million objects falls in the smallest size (up to 200 million objects).

{% code overflow="wrap" %}
```
Analyzing file system structure for: /home/
Please wait, scanning (Optimized Single-Pass)...
------------------------------------------------
### Raw Statistics
Total number of files exist in the input folder path: 38269000
Total Directories:                                    2255000
Total Items (Files + Dirs):                           40524000
### Complexity Metrics
------------------------------------------------
1.A Average Breadth (Fan-out):  17.97
    (Formula: Items / Dirs)
    -> Interpretation: On average, each folder contains 17.97 items.
1.B Maximum Depth:              27 levels
    (Formula: Longest path segment count)
    -> Interpretation: The deepest nesting level relative to start.
1.C Dir-to-File Ratio:          0.0589
    (Formula: Dirs / Files)
    -> Interpretation: value > 0.5 implies deep/sparse nesting.
                       value near 0 implies flat/dense structure.
------------------------------------------------
### Generalized Classification
Structure Type: DEEP / SKYSCRAPER (High Depth)
```
{% endcode %}

### Sizing for the catalog deployment

The table below maps filesystem scale to the minimum recommended resources. These values are tested sizing guidance based on a typical dataset (files and directories).

Each specification assumes approximately 10% monthly data growth over a 6-month horizon and an average directory-to-file ratio of either 1:10 (best case) or 1:1 (worst case).

* 1:10 means that each directory has 10 files on average.
* 1:1 means that each directory has 1 file on average.

Review and adjust catalog resource allocations every 6 months to account for filesystem growth. For example, add data service containers or increase the index filesystem size.

{% hint style="info" %}
**Capacity estimate:** With an average file size of 1 MB, 1 TB holds approximately 1 million files. Directories add to the total object count. The capacity values in the table are based on this estimate.
{% endhint %}

| Filesystem size                    | Data service containers | Index filesystem disk |
| ---------------------------------- | ----------------------- | --------------------- |
| Up to 500 million objects (500 TB) | 4                       | 1.5 TB – 2.5 TB       |
| Up to 1 billion objects (1 PB)     | 6                       | 3 TB – 5 TB           |
| Up to 5 billion objects (5 PB)     | 6-8                     | 15 TB – 25 TB         |
| Up to 10 billion objects (10 PB)   | 6-10                    | 30 TB – 50 TB         |

Memory requirements are the same for every filesystem size and depend on the number of cores. With 1 core and the default catalog memory, a dedicated server needs 16 GB, and a backend server needs 11 GB of free memory: 4.5 GB for the catalog and 6.5 GB for the operating system. Each additional core needs another 4.5 GB.

**Re-baseline:** The catalog indexes a filesystem again from the start because it cannot continue from an earlier snapshot, for example, because the snapshot was deleted, accidentally or on purpose. Catalog snapshot names start with `cat-ingest-`. A re-baseline needs extra index filesystem space: about 1 TB for every 1 billion objects (1 PB of data).

Apply these guidelines when you size the deployment:

* **CPU cores:** Each server requires at least 1 dedicated CPU core. For better performance, use up to 4 cores. Each core needs its own catalog memory.
* **Containers per server:** Deploy one data service container on each server.
* **Container assignment:** The catalog uses all data service containers and assigns the coordinator and worker roles automatically. You cannot select containers manually.
* **Index filesystem size:** The disk range in the table assumes 6 months of snapshot retention. The lower value applies to a 1:10 directory-to-file ratio, and the upper value to a 1:1 ratio.
* **Query result space:** Query results are stored on the index filesystem, and no space is reserved for them. The catalog runs or queues up to 10 query jobs at once and keeps the last 64 finished jobs. When the index filesystem is 80% full, the catalog deletes old results, and at 90% full it refuses new query jobs. For 64 kept results, results of up to 10 million rows each need 10–50 GB in total. If every query returns the entire index of 1 billion objects, the results need 1–5 TB in total. By default, diff results are limited to 1 GiB per job, so they need up to 64 GiB in total.
* **Larger filesystems:** For filesystems larger than 10 PB, use the 10 PB row as the baseline and scale proportionally. For example, 20 PB requires twice the 10 PB resources.

### Sizing for baseline indexing time

The table below provides estimated durations for the initial full ingest and ongoing incremental (delta) indexing.

* Baseline ingest time depends on the directory-to-file ratio: a lower ratio means fewer directory scans and faster ingestion.
* Delta estimates assume 2% change per day.

| Operation                                                          | Up to 1 billion objects | Up to 5 billion objects | Up to 10 billion objects |
| ------------------------------------------------------------------ | ----------------------- | ----------------------- | ------------------------ |
| <p><strong>Baseline</strong><br><strong>(full ingest)</strong></p> | 30 minutes              | 5 hours                 | 18 hours                 |
| **Delta (incremental changes)**                                    | 5 minutes               | 20 minutes              | 2 hours                  |

To monitor ingest progress in real time, run:

```bash
weka cluster task --show-catalog
```
