---
description: Manage the data catalog service and indexed filesystem metadata.
---

# weka catalog

Manage the Data Catalog service and indexed filesystem data.

```sh
weka catalog
```

## weka catalog cluster

Manage the catalog cluster infrastructure and status.

```sh
weka catalog cluster
```

### weka catalog cluster add

Create a catalog cluster.

```sh
weka catalog cluster add <indexfs> [--all-servers] [--containers <container-ids>…] [--memory <size>]
```

| Parameter                       | Description                                                                                                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `indexfs*`                      | Name of the filesystem to store the catalog metadata.                                                                                                                                                               |
| `--all-servers`                 | Use all DataService containers to form the catalog cluster. A backend that runs the catalog on every DataService container ignores this option.                                                                     |
| `--containers <container-ids>…` | The DataService containers that form the catalog cluster. Multiple values can be separated by commas, or the option can be repeated. A backend that runs the catalog on every DataService container refuses a list. |
| `--memory <size>`               | The memory that the DataService process of each catalog container holds for the catalog. Range: 4 GiB (default) to 64 GiB.                                                                                          |

### weka catalog cluster remove

Destroy the catalog cluster.

```sh
weka catalog cluster remove [--force]
```

| Parameter       | Description                                                     |
| --------------- | --------------------------------------------------------------- |
| `-f`, `--force` | Force action. Perform this action without further confirmation. |

### weka catalog cluster status

Get catalog cluster status.

```sh
weka catalog cluster status
```

**Columns:** `servicename`, `id`, `hostname`, `container`, `ip`, `status`, `role, memory, memoryreason, memorytarget, memorymapped`

### weka catalog cluster update

Update an existing catalog cluster.

```sh
weka catalog cluster update [--add-containers <container-ids>…] [--memory <size>] [--remove-containers <container-ids>…]
```

| Parameter                              | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--add-containers <container-ids>…`    | Add specific DataService containers to the catalog cluster. Multiple values can be separated by commas, or the option can be repeated. A backend that runs the catalog on every DataService container refuses a list.                                                                                                                                                                                                                    |
| `--memory <size>`                      | The memory that the DataService process of each catalog container holds for the catalog. Range: 4 GiB to 64 GiB. The new value takes effect when the DataService processes restart, one container at a time, each after its ingests finish. Run this operation with indexing disabled and no ingest running. Before you increase the memory, verify that the memory limit of each catalog container, if it has one, covers the new size. |
| `--remove-containers <container-ids>…` | Remove specific DataService containers from the catalog cluster. Multiple values can be separated by commas, or the option can be repeated. A backend that runs the catalog on every DataService container refuses a list.                                                                                                                                                                                                               |

## weka catalog config

Manage the configuration settings for the Data Catalog service.

```sh
weka catalog config
```

### weka catalog config show

View the current catalog cluster settings and indexing policies.

```sh
weka catalog config show
```

### weka catalog config update

Update catalog configuration including index policy. Set index policy options and query job options in separate commands.

```sh
weka catalog config update [--index-enabled <yes|no>] [--index-interval <duration>] [--max-ingest-tasks <number>] [--keep-hourly <hours>] [--keep-daily <days>] [--keep-weekly <weeks>] [--keep-monthly <months>] [--query-job-max-result-size <size>] [--query-job-results-capacity <size>]
```

| Parameter                             | Description                                                                                                                                                                                                                                                                                                        |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `--index-enabled`                     | Enable or disable catalog indexing.                                                                                                                                                                                                                                                                                |
| `--index-interval <duration>`         | The time between ingests of each filesystem. Range: 1 hour to 7 days. Default: 1 day. Time units: m (minutes), h (hours), d (days), w (weeks).                                                                                                                                                                     |
| `--max-ingest-tasks <number>`         | The maximum number of ingest tasks that run at once. One task runs for each 4 GiB of catalog memory, up to this value. Range: 0 to 16. Default: 0 (no additional limit).                                                                                                                                           |
| `--keep-hourly <hours>`               | The number of the newest hours whose last access point is kept. Default: 6. Set 0 to turn off this tier. The four tiers together keep at most 32 access points.                                                                                                                                                    |
| `--keep-daily <days>`                 | The number of the newest days whose last access point is kept. Default: 6. Set 0 to turn off this tier. The four tiers together keep at most 32 access points.                                                                                                                                                     |
| `--keep-weekly <weeks>`               | The number of the newest weeks whose last access point is kept. Default: 2. Set 0 to turn off this tier. The four tiers together keep at most 32 access points.                                                                                                                                                    |
| `--keep-monthly <months>`             | The number of the newest months whose last access point is kept. Default: 6. Set 0 to turn off this tier. The four tiers together keep at most 32 access points.                                                                                                                                                   |
| `--query-job-max-result-size <size>`  | Applies to diffs only: the size at which the result of a diff is split into pages. The cookie of the last page continues from there. A query result has no size limit. Range: 1 MiB to 1 TiB. Default: 1 GiB. Set 0 to restore the default.                                                                        |
| `--query-job-results-capacity <size>` | Optional upper limit on the space that all finished query job results use. When the limit is exceeded, the oldest results are deleted. The results of GUI views are not counted. The value must be at least the maximum result size. Range: 1 GiB to 20 TiB. Default: unset (no limit). Set 0 to remove the limit. |

## weka catalog fs

Manage filesystem catalog status and metadata.

```sh
weka catalog fs
```

### weka catalog fs status

Show which filesystems have catalog enabled, which have metadata, last ingested time, and last ingest task errors.

```sh
weka catalog fs status
```

**Columns:** `name`, `indexing`, `metadata`, `snapshots`, `latest`, `oldest`, `last_ingest`, `error`

## weka catalog metadata

Manage catalog metadata on a per-filesystem basis.

```sh
weka catalog metadata
```

### weka catalog metadata remove

Delete catalog metadata for a filesystem.

```sh
weka catalog metadata remove <fs-name> [--force]
```

| Parameter       | Description                                                     |
| --------------- | --------------------------------------------------------------- |
| `fs-name`\*     | Filesystem name.                                                |
| `-f`, `--force` | Force action. Perform this action without further confirmation. |

### weka catalog metadata show

Show ingestion history for a filesystem.

```sh
weka catalog metadata show <fs-name>
```

| Parameter   | Description      |
| ----------- | ---------------- |
| `fs-name`\* | Filesystem name. |

**Columns:** `seq`, `snap`, `access`, `snaptime`, `ref`, `start`, `done`, `task`, `events_id`, `view_id`, `fsmeta_id`, `metrics_id`
