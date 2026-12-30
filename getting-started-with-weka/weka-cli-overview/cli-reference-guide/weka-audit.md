---
description: Manage WEKA filesystem and cluster auditing.
---

# weka audit

Manage filesystem and cluster audit services.

```sh
weka audit
```

## weka audit cluster

Manage cluster-wide audit settings.

```sh
weka audit cluster
```

### weka audit cluster decrypt-filename

Manage decryption of filenames in audit traces.

```sh
weka audit cluster decrypt-filename
```

#### weka audit cluster decrypt-filename disable

Disable decrypting filenames in audit traces.

```sh
weka audit cluster decrypt-filename disable
```

#### weka audit cluster decrypt-filename enable

Enable decrypting filenames in audit traces.

```sh
weka audit cluster decrypt-filename enable
```

### weka audit cluster decrypt-fullpath

Manage decryption of full file paths in audit traces.

```sh
weka audit cluster decrypt-fullpath
```

#### weka audit cluster decrypt-fullpath disable

Disable decrypting full file paths in audit traces.

```sh
weka audit cluster decrypt-fullpath disable
```

#### weka audit cluster decrypt-fullpath enable

Enable decrypting full file paths in audit traces.

```sh
weka audit cluster decrypt-fullpath enable
```

### weka audit cluster disable

Disable audit logging cluster-wide. Audit is telemetry's only consumer, so this also disables cluster-wide telemetry.

```sh
weka audit cluster disable
```

### weka audit cluster enable

Enable audit logging cluster-wide. Audit is telemetry's only consumer, so this also enables cluster-wide telemetry.

```sh
weka audit cluster enable
```

### weka audit cluster enhancer

Manage audit logging enhancement.

```sh
weka audit cluster enhancer
```

#### weka audit cluster enhancer disable

Disable audit logging enhancement cluster-wide.

```sh
weka audit cluster enhancer disable
```

#### weka audit cluster enhancer enable

Enable audit logging enhancement cluster-wide.

```sh
weka audit cluster enhancer enable
```

### weka audit cluster resolve-paths

Manage resolution of full file paths in audit traces.

```sh
weka audit cluster resolve-paths
```

#### weka audit cluster resolve-paths disable

Disable resolving full file paths in audit traces.

```sh
weka audit cluster resolve-paths disable
```

#### weka audit cluster resolve-paths enable

Enable resolving full file paths in audit traces.

```sh
weka audit cluster resolve-paths enable
```

### weka audit cluster set-global-operations

Set which operations are audited cluster-wide. This replaces the operations set before.

```sh
weka audit cluster set-global-operations <operations>…
```

| Parameter       | Description                                                                                                                                               |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `operations`\*… | Operations to audit, or 'All', or 'None' to audit nothing. Valid values: open, create, read, modify, delete, rename, close, sessionmanagement, all, none. |

### weka audit cluster stats

Show cluster-wide audit statistics.

```sh
weka audit cluster stats
```

| Parameter                              | Description                                                           |
| -------------------------------------- | --------------------------------------------------------------------- |
| `--accumulated`                        | Show accumulated values instead of per-interval values.               |
| `--aggregate-by <grouping>`            | Aggregate the statistics by one of: process, role, container, server. |
| `--end-time <time>`                    | End of the time range.                                                |
| `--exclude-process-ids <process-ids>…` | Exclude the specified process IDs. Multiple values may be supplied.   |
| `--histogram`                          | Show histogram statistics.                                            |
| `--interval <duration>`                | Interval between data points.                                         |
| `--no-units`                           | Omit units from the output.                                           |
| `--no-zeros`                           | Omit zero values from the output.                                     |
| `--param <strings>…`                   | Filter by statistic parameter. Multiple values may be supplied.       |
| `--per-process`                        | Show statistics per process.                                          |
| `--per-role`                           | Show statistics per role.                                             |
| `--process-ids <process-ids>…`         | Show statistics only for the specified process IDs.                   |
| `--query-timeout <duration>`           | Maximum time to wait for the query to complete.                       |
| `--resolution-secs <duration>`         | Resolution of the returned data points.                               |
| `--role <process-role>`                | Show statistics only for the specified process role.                  |
| `--start-time <time>`                  | Start of the time range.                                              |

### weka audit cluster status

Show the cluster-wide audit configuration.

```sh
weka audit cluster status
```

**Columns:** `enabled`, `audit_traces_enabled`, `operations`, `resolve_full_file_paths`, `audit_enhancement_enabled`, `decrypt_fullpath`, `decrypt_filename`

## weka audit fs

Manage per-filesystem audit settings.

```sh
weka audit fs
```

### weka audit fs disable

Disable audit logging on a filesystem.

```sh
weka audit fs disable <name>
```

| Parameter | Description             |
| --------- | ----------------------- |
| `name`\*  | Name of the filesystem. |

### weka audit fs enable

Enable audit logging on a filesystem.

```sh
weka audit fs enable <name>
```

| Parameter | Description             |
| --------- | ----------------------- |
| `name`\*  | Name of the filesystem. |

### weka audit fs set-operations

Set which operations are audited on a filesystem. This replaces the operations set before.

```sh
weka audit fs set-operations <name> <operations>…
```

| Parameter       | Description                                                                                                                                               |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`\*        | Name of the filesystem.                                                                                                                                   |
| `operations`\*… | Operations to audit, or 'All', or 'None' to audit nothing. Valid values: open, create, read, modify, delete, rename, close, sessionmanagement, all, none. |

### weka audit fs status

Show the audit settings of each filesystem.

```sh
weka audit fs status [--name <filesystem>]
```

| Parameter              | Description                |
| ---------------------- | -------------------------- |
| `--name` \<filesystem> | Show only this filesystem. |

**Columns:** `uid`, `id`, `name`, `audit`, `audit_open_close`, `audit_operations`
