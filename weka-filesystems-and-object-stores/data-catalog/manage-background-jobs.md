---
description: >-
  Run catalog queries as background jobs, and monitor, view, download, discard,
  or stop them.
---

# Manage background jobs

Catalog queries run as background jobs. A query that runs longer than 5 seconds continues in the Background jobs tab, so you can keep working while the query completes.

### Job limits

* **Concurrent jobs:** The catalog supports 10 concurrent jobs per cluster. Each queued or running job uses one slot. Completed, failed, and stopped jobs do not use a slot. If 10 jobs are already queued or running, the catalog refuses a new query with HTTP 503. Send the query again after a job finishes.
* **Job history:** The catalog keeps the history of the last 64 jobs. When the history is full, the oldest jobs are deleted along with their results.

### Monitor background jobs

1. From the top menu, select **Investigate** > **Filesystem Analytics**.
2. Select **Discovery**, and then select the **Background jobs** tab.
3. Review the concurrent job slots in use and the number of failed, completed, and stopped jobs.
4. Review each job in the job list: the job ID, the query, the filesystem, the start and completion times, the progress (rows and size on disk), and the status.

Use the filter above the list to show all jobs, concurrent jobs, or finished jobs.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-background-jobs-list.png" alt=""><figcaption><p>Background jobs tab</p></figcaption></figure></div>

### Manage a job

Select the actions menu at the end of a job row.

* **View results:** Display the results of a completed job in the Query results tab.
* **Download CSV:** Download the results of a completed job as a CSV file.
* **Discard results:** Delete the results of a completed job to free space on the index filesystem.
* **Stop:** Stop a running job that you no longer need or started by mistake. A stopped job keeps its place in the job history.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-background-jobs-detail.png" alt=""><figcaption><p>Query results of a background job</p></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-background-jobs-download-csv.png" alt=""><figcaption><p>Background job results exported as a CSV file</p></figcaption></figure></div>

### Configure notifications

1. In the Background jobs tab, select the settings icon.
2. Turn on or off the notifications for completed and failed background jobs.
3. Select **Save**.

### Configure job result limits

Use the weka catalog config update command to limit the space that query job results use on the index filesystem.

* `--query-job-max-result-size`: The size at which the result of a diff is split into pages. The range is 1 MiB to 1 TiB, and the default is 1 GiB. A query result has no size limit.
* `--query-job-results-capacity`: The upper limit on the space that all finished job results use. When the limit is exceeded, the oldest results are deleted. The range is 1 GiB to 20 TiB. By default, no limit is set.

Each time the catalog deletes query results to free space on the index filesystem, it generates the CatalogQueryResultsRemovedForSpace event.

### Manage background jobs using the REST API

Use the catalog query job endpoints to list, inspect, download, and delete background jobs. The endpoints are under /api/v2/catalog/query/jobs. For the full list, see [WEKA REST API and equivalent CLI commands](../../getting-started-with-weka/weka-rest-api-and-equivalent-cli-commands.md). The CLI has no equivalent commands for managing background jobs.

A result removed to free space is listed as failed with error\_status 410.
