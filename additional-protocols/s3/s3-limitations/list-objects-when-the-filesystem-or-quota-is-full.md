---
description: >-
  Learn how S3 object listings behave when filesystem or bucket quota capacity
  is exhausted.
---

# List objects when the filesystem or quota is full

WEKA S3 uses an index to return sorted object listings for large prefixes. A full filesystem or bucket quota can prevent that index from rebuilding.

## Sorted listings and indexes

For a prefix with at least 20,000 direct entries, WEKA S3 returns sorted `ListObjects` results from an index. Direct entries include objects and sub-prefixes under the same `/`-delimited prefix. You can configure the threshold for each bucket.

WEKA rebuilds the index when the prefix changes and the index exceeds the bucket index TTL. The default TTL is 30 minutes.

If the filesystem or bucket hard quota is full, the rebuild fails:

* A prefix with an existing index returns its last complete results. Objects created after that index build are absent.
* A prefix without an index returns HTTP 507 `StorageFull`.

Each sorted `ListObjects` request retries the rebuild. After you free capacity, the next request rebuilds the index.

## Unsorted listings

Unsorted `ListObjects` requests do not use an index. They work when the filesystem is full, but return unordered results.

Send the `x-weka-list-order: unsorted` header on every `ListObjects` V1 or V2 request. Include it on continuation requests.

* Start a new listing. Do not reuse a marker or continuation token from a sorted listing.
* `start-after` and `ListObjectVersions` do not support unsorted listings.

## Restore sorted listings

Expand the filesystem or bucket hard quota when possible. Otherwise, delete objects through S3, NFS, SMB, or POSIX. Use an unsorted listing to identify objects to remove.

{% hint style="danger" %}
On a versioned bucket, delete specific object versions to free capacity. A `DELETE` request without a version ID adds a delete marker. It does not free capacity and can fail when storage is full.
{% endhint %}

Free enough capacity for the index rebuild and new writes. The rebuild retains the old index until the new index completes. Index files also count toward the bucket quota.

**Related topics**

[#edit-a-bucket-hard-quota](../s3-buckets-management/s3-buckets-management.md#edit-a-bucket-hard-quota "mention")

[s3-versioning.md](../s3-versioning.md "mention")

[configure-s3-performance-buckets.md](../configure-s3-performance-buckets.md "mention")
