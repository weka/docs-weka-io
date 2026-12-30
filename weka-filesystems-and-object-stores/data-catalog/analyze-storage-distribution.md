---
description: >-
  Analyze storage distribution with the data catalog. Explore directory
  hierarchies, visualize file statistics, and perform granular metadata
  discovery.
---

# Analyze storage distribution

Explore filesystem metadata to identify usage patterns and discover specific data sets through the Filesystem Analytics dashboard. Powered by the data catalog, these tools provide macro-level insights and granular discovery to eliminate reliance on external capacity monitoring systems.

* **Analyze capacity usage:** Explore the directory hierarchy and identify storage consumption.
* **Visualize file distribution:** Review file statistics by extension, user, or group.
* **Monitor storage distribution and trends:** Observe how files are distributed by size and age, and track capacity growth.
* **Search files with discovery queries:** Build custom queries to locate files based on metadata attributes.
* **Use discovery templates:** Apply pre-defined query patterns for common analysis tasks.
* **Export catalog data:** Save capacity reports and query results as CSV files.
* **Compare storage activity:** Compare added, modified, and deleted files and directories between two points in time using the Comparison Insights tab.

## Analyze capacity usage

Explore the distribution of storage across different directory levels to identify large data sets and review high-level filesystem metrics.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-fs-analytics-capacity (1).png" alt=""><figcaption><p>Capacity usage: Directory Hierarchy and File Statistics charts</p></figcaption></figure></div>

**Before you begin**

Verify that the target filesystem is indexed by the data catalog.

**Procedure**

1. Select **Investigate > Filesystem Analytics**.
2. Select the **Capacity Usage** tab.
3. Select the target filesystem from the **Filesystem** dropdown menu.
4. Select a specific point in time from the **Data Collection** dropdown menu.
5. To display the chart from a custom file path, click the pencil icon and enter the desired path.\
   All chart information will relate to this file path.
6. Review the high-level metrics:
   * **Filesystem Capacity:** Displays used and total provisioned space. Hover over the info icon to view the actual block-level occupancy.
   * **File and Directory counts:** Displays the total number of files and directories indexed in the filesystem.
7. Interact with the sunburst chart to navigate the directory hierarchy:
   * Select a sector to zoom into a specific directory.
   * Hover over a sector to view the directory path, total size, and percentage of the total filesystem capacity. Dark purple sectors represent directories, while light purple sectors represent individual files or groups of smaller items.
   * Select the center of the chart to move up one directory level.
8.  Use the **File Statistics** chart to view data distribution.

    1. Select an option from the dropdown menu:
       * File Count by Extension
       * Usage Statistics by Group
       * Usage Statistics by User
    2.  Select a bar, then select **Deep Dive** to explore the individual files within that segment.



        *   **Deep Dive** appears only after you select a bar. It leaves the **Capacity Usage** report, opens **Discovery** with the relevant query parameters populated, and runs the query. The results appear without further action.


        *   To refine the results, select **Build a query**, adjust the conditions or the **Limit rows** setting, and select **Run Query**.


        * The same **Deep Dive** action is available on the **File Size Distribution** and **Capacity by File Age** charts described below.



<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog_file_stats.png" alt=""><figcaption><p>File Statistics chart: Select a statistic from the dropdown menu</p></figcaption></figure></div>

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-fs-analytics-drilldown.png" alt=""><figcaption><p>Directory Hierarchy chart: Drill down into a directory</p></figcaption></figure></div>

## Monitor storage distribution and trends

Observe how files are distributed by size and age, and track capacity growth over time to forecast future storage needs.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-fs-analytics-files.png" alt=""><figcaption><p>File Size Distribution and Capacity by File Age charts</p></figcaption></figure></div>

**Before you begin**

Access the **Capacity Usage** tab and scroll to the **Filesystem Analytics** section.

Scroll down to view additional distribution metrics.

**Procedure**

1. Review the **File Size Distribution** chart:
   * Identify the number of files within specific size ranges (for example: 1MB-10MB).
   * Hover over a bar to view the exact File Count for that range.
   * Select a bar, then select **Deep Dive** to open **Discovery** with that size range applied as a query condition.
2. Review the **Capacity by File Age** chart:
   * Identify the volume of data based on the time elapsed since the last modification (for example: < 1 week or 5+ years).
   * Hover over a bar to view the Total Size of the files in that age category.
   * Select a bar, then select **Deep Dive** to open **Discovery** with that age range applied as a query condition.
3. Analyze the **Filesystem Capacity Over Time** chart:
   * Observe historical trends for Total Capacity and Used Capacity.
   * Toggle the **Forecast** switch to ON to view projected storage needs. The chart displays Total Forecast and Used Forecast lines based on current data patterns. This requires at least 24 hours of historical snapshot data.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog_fs_forecast.png" alt=""><figcaption><p>Filesystem Capacity Over Time and Forecast chart</p></figcaption></figure></div>

5. Select the **Download** icon in the top right corner of any chart to export the specific chart data as a CSV file.

## Search files with discovery queries

Filter and locate specific files by defining complex metadata conditions such as file size, access time, or owner.

<figure><img src="../../.gitbook/assets/catalog-build-a-query-dialog.png" alt=""><figcaption><p>Build A Query dialog</p></figcaption></figure>

**Before you begin**

Access the **Discovery** tab within the **Filesystem Analytics** view.

**Procedure**

1. Select the **Filesystem** and **Data Collection** date.
2. Select **Build a query**.
3. In the **Build A Query** dialog, under **Conditions**, define the search criteria:
   * Select a metadata field (for example: File Size, Access Time, or UID).
   * Select an operation (for example: In, Between, >, or Regular File).
   * Enter or select the value for the condition.
4. Select the **+** icon to add more conditions. Use the Operator dropdown to select AND or OR logic between conditions.
5. In **Limit rows**, select the maximum number of rows to return.
6. Select **Run Query**.
7. Review the results in the **Query Results** tab. To save the results, select **Download CSV**.

To reuse the query in scripts, select **cURL** in the **Build A Query** dialog. The **cURL** option saves the query as a script that contains the REST API request with the query in JSON format. Set the WEKA\_TOKEN environment variable to a valid access token before you run the script.

To review the conditions, row limit, and run time of a completed query, select **Query info** above the results table.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-query-info.png" alt=""><figcaption><p>Query info panel</p></figcaption></figure></div>

## Compare storage insights

Compare a filesystem between two points in time to identify what changed and which directories drove the change.

Comparison Insights reads about 20 million objects per minute on average. The more data that changes between the two points in time, the longer the results take.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-comparison-insights.png" alt=""><figcaption><p>Comparison Insights tab</p></figcaption></figure></div>

**Before you begin**

Verify that the target filesystem is indexed by the data catalog and has at least two point-in-time snapshots available.

**Procedure**

1. Select **Investigate > Filesystem Analytics**.
2. Select the **Comparison Insights** tab.
3. Select the target filesystem from the **Filesystem** dropdown menu.
4. Select the **Baseline** and **Compare to** points in time. The elapsed time between the two points appears next to the selectors.
5. Select **Compare** to run the comparison.
6. Review the summary cards. Each card shows the number of affected files and directories, plus the associated capacity:
   * **Added:** New files and directories, with the total size of new data.
   * **Modified:** Changed files and directories, with the net size change.
   * **Deleted:** Removed files and directories, with the capacity freed.
   * **Net Storage Delta:** The overall capacity change and the total number of entries changed.
7. Review the **Storage Impact by Directory** chart to identify which directories contributed most to the change. Each bar is color-coded by change type (added, modified, or deleted) and shows the net capacity delta and number of changed entries.
8. Select a directory row to view its detailed breakdown, including added, modified, and deleted capacity, net delta, total entries changed, and the number of files and directories in that path.
   * Use the copy icon next to a directory path. Paste the path into **Discovery** to analyze its directory structure without retyping it.
9. Use the download icon to export the comparison results as a CSV file.

## Apply discovery query templates

Use pre-configured templates to quickly identify common file categories like cold data or recently modified files.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-query-templates.png" alt=""><figcaption><p>Discovery query templates</p></figcaption></figure></div>

**Before you begin**

Access the **Discovery** tab within the **Filesystem Analytics** view.

**Procedure**

1. Select **Build a query**, and then select **Templates** in the **Build A Query** dialog.
2. Select a template from the list, for example: Files Not Accessed in Last 90 Days (Cold Data).
3. Review the auto-populated conditions.
4. Modify the values if required, for example: change the date range or the file size threshold.
5. Select **Run Query**.

**Query results handling**

The query results table supports full filesystems exploration through pagination. Navigate across pages to review the complete result set.

The GUI exports up to 10,000 records per query. To retrieve more records, use the REST API. See [#catalog](../../getting-started-with-weka/weka-rest-api-and-equivalent-cli-commands.md#catalog "mention").

## Export catalog data

Save the results of a capacity analysis or a discovery query for external reporting or further processing.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Capacity_download_CSV_icons.png" alt=""><figcaption></figcaption></figure></div>

**Before you begin**

Generate a visualization in the **Capacity Usage** tab or run a query in the **Discovery** tab.

**To export capacity data:**

1. Navigate to the **Capacity Usage** tab.
2. Select the **Download CSV** icon located above the sunburst or distribution charts.

The exported CSV reflects the current visualization scope. It includes the top-level directory statistics displayed in the chart. The “**...**” entry represents an aggregated summary of additional directories outside the top view.

**To export discovery results:**

1. Navigate to the **Discovery** tab.
2. Build and run a query. The results appear in the **Query Results** tab.
3. Select **Download CSV** above the results table.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-query-results-download-csv.png" alt=""><figcaption><p>Query results exported as a CSV file</p></figcaption></figure></div>

Retrieve the file from the default downloads folder of the browser.

The Comparison Insights tab and the Background jobs tab also provide a download icon to export their results as CSV files.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-comparison-export-csv.png" alt=""><figcaption><p>Comparison Insights results exported as a CSV file</p></figcaption></figure></div>
