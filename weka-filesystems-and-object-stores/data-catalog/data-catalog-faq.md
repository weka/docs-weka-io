---
description: >-
  Find answers to common questions about data catalog capacity, performance,
  upgrades, and deployment limits.
---

# Data catalog FAQ

Browse common answers about data catalog capacity, performance, upgrades, and deployment limits.

<details>

<summary>What happens if <code>.indexfs</code> runs out of space?</summary>

Catalog ingestion can stall and then fail until you add space to the index filesystem.

After capacity is available again, ingestion resumes on the next catalog ingest cycle.

Check these events on the affected filesystem:

```bash
Event: CatalogIndexFsCapacityCritical
Event: CatalogIngestionFailed
```

</details>

<details>

<summary>What IO overhead does data catalog add?</summary>

Internal testing with typical workloads shows up to 10% overhead on client IO.

For environments with high IO load, run data catalog on dedicated servers instead of sharing servers with backend workloads.

</details>

<details>

<summary>What happens if you upgrade with catalog indexing enabled?</summary>

A new precheck blocks the upgrade if a catalog cluster from the previous catalog version exists. Before you upgrade, remove the existing catalog metadata and catalog cluster, and then rebuild the catalog cluster after the upgrade. For the full procedure, see [upgrading-weka-versions.md](../../operation-guide/upgrading-weka-versions.md "mention").

</details>

<details>

<summary>Can you deploy all data service containers on one server?</summary>

No. Deploy one data service container per server, and size the deployment based on the number of objects and expected growth rate.

</details>

<details>

<summary>Can I deploy NFS or other protocol containers on the same data server containers as the Data Catalog?</summary>

No. Co-locating protocol containers (such as NFS) with Data Catalog services on the same data server container is not currently supported.

</details>

<details>

<summary>Does the catalog need more memory for more files or a bigger filesystem?</summary>

No. The catalog uses the fixed amount that `--memory` sets. More files make ingest and queries take longer, and queries write more temporary data to disk. They do not increase memory use.

</details>

<details>

<summary>Do queries need memory on top of the catalog memory?</summary>

No. Queries, ingest, and the catalog API (the GUI and REST) share the catalog memory.

</details>

<details>

<summary>How many queries can run at the same time?</summary>

Up to 10 queries in the whole cluster, counting queued and running queries together. Queries, exports, diffs, integrity checks, and statistics jobs share these 10. The cluster refuses an 11th query with HTTP 503 ("Too many query jobs"), and you must send it again after one finishes. More catalog memory does not raise this limit.

</details>

<details>

<summary>Is 4 GiB all that a server needs for the catalog?</summary>

No. 4 GiB is the extra memory that the catalog takes for each DataService process. The start check also requires 6 GiB of free memory for the operating system, so a server with one process needs 10 GiB free by default.

</details>

<details>

<summary>What happens if a server does not have enough free memory for the catalog?</summary>

The DataService process stops and is not restarted. Run `weka local status` on the server and look for `CatalogMemoryShort` as the container's last failure. Free memory on the server, and then run `weka local restart <DataService container name>`.

</details>

<details>

<summary>Why does a file name in a catalog API response contain codes such as <code>\udcc0</code>?</summary>

The file name contains bytes that are not valid UTF-8 text. The API shows each such byte as a code so that the name is not lost. For example, S3 folder markers appear this way.

To query the file, send the name exactly as you received it. Some tools, such as `jq`, replace these codes, so the query no longer finds the file.

</details>

**Related topics**

For deployment steps and sizing guidance, see [Configure data catalog](configure-data-catalog.md).

For UI workflows, see [Analyze storage distribution](analyze-storage-distribution.md).
