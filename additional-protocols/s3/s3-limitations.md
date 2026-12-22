---
description: Review WEKA S3 API support, URL styles, limits, and naming requirements.
---

# S3 supported APIs and limitations

## Supported URL styles for API requests to S3 buckets

WEKA supports two URL styles for API requests to S3 buckets: _path-style_ and _virtual-hosted-style_.

| Style                | URL format                                           |
| -------------------- | ---------------------------------------------------- |
| Path-style           | `https://s3.domain-name.com/bucket-name/object-name` |
| Virtual-hosted-style | `https://bucket-name.s3.domain-name.com/object-name` |

The difference between the styles is subtle but significant. When using a URL to reference an object, the DNS resolution maps the subdomain name to an IP address. With the path style, the subdomain is always `s3.domain-name.com`. With the virtual-hosted-style, the subdomain is specific to the bucket.

The addressing style used to construct the request is determined by the S3 client sending the request.

{% hint style="info" %}
Ensure S3 clients support HTTP 1.1 or higher. WEKA S3 requires this protocol version for compatibility.
{% endhint %}

## URL-formatted object keys in WEKA S3

WEKA S3 supports non-posix compliant object keys (for example, [`https://company.com/id`](https://company.com/id)), expanding compatibility with AWS S3–native applications.

* **Standard keys:** Maintain full multi-protocol interoperability; keys map directly to standard posix filenames in the WEKA filesystem..
* **Non-posix compliant keys:** Keys cannot be represented with identical names in the filesystem view. These objects also remain fully accessible as POSIX files and other protocols, however under alternative naming convention that represents and is derived from the original S3 keys.

This allows organizations to integrate applications using non-posix compliant keys as identifiers, without requiring changes to naming conventions, while still preserving cross-protocol access.

## Supported S3 APIs

The following standard S3 APIs are supported for bucket and object management:

* **Bucket APIs:**
  * [HeadBucket](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadBucket.html)
  * [CreateBucket](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CreateBucket.html)
  * [DeleteBucket](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteBucket.html)
  * [ListObjects](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjects.html) (For listing behavior on large prefixes when the filesystem or quota is full, see [list-objects-when-the-filesystem-or-quota-is-full.md](s3-limitations/list-objects-when-the-filesystem-or-quota-is-full.md "mention").)
  * [ListObjectsV2](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html)
  * [ListBuckets](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListBuckets.html)
* **Bucket Lifecycle APIs:**
  * [GetBucketLifecycleConfiguration](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketLifecycleConfiguration.html)
  * [PutBucketLifecycleConfiguration](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketLifecycleConfiguration.html)
  * [DeleteBucketLifecycle](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteBucketLifecycle.html)
* **Bucket Policy APIs:**
  * [GetBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketPolicy.html)
  * [PutBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketPolicy.html)
  * [DeleteBucketPolicy](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteBucketPolicy.html)
* **Bucket Tagging APIs:**
  * [GetBucketTagging](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketTagging.html)
  * [PutBucketTagging](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketTagging.html)
  * [DeleteBucketTagging](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteBucketTagging.html)
* **Object APIs:**
  * [GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)
  * [PutObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html)
  * [DeleteObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteObject.html)
  * [DeleteObjects](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteObjects.html)
  * [CopyObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CopyObject.html)
  * [HeadObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html)
* **Object Tagging APIs:**
  * [GetObjectTagging](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObjectTagging.html)
  * [PutObjectTagging](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObjectTagging.html)
  * [DeleteObjectTagging](https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteObjectTagging.html)
* **Object Multipart APIs:**
  * [CreateMultipartUpload](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CreateMultipartUpload.html)
  * [CompleteMultipartUpload](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CompleteMultipartUpload.html)
  * [ListParts](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListParts.html)
  * [UploadPart](https://docs.aws.amazon.com/AmazonS3/latest/API/API_UploadPart.html)
  * [AbortMultipartUpload](https://docs.aws.amazon.com/AmazonS3/latest/API/API_AbortMultipartUpload.html)
* **Bucket Notification APIs:**
  * [GETBucketNotification](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketNotification.html)
  * [GETBucketNotificationConfiguration](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketNotificationConfiguration.html)
  * [PUTBucketNotification](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketNotification.html)
  * [PUTBucketNotificationConfiguration](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketNotificationConfiguration.html)
* **Versioning APIs:**
  * [PutBucketVersioning](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketVersioning.html)
  * [GetBucketVersioning](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketVersioning.html)
  * [ListObjectVersions](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectVersions.html)
* **Object Lock APIs:**
  * [PutObjectRetention](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObjectRetention.html)
  * [GetObjectRetention](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObjectRetention.html)
  * [PutObjectLegalHold](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObjectLegalHold.html)
  * [GetObjectLegalHold](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObjectLegalHold.html)

{% hint style="info" %}
**Listing large folders on a full filesystem:** From 6.1.1, ListObjects, ListObjectsV2, and ListObjectVersions return `507 StorageFull` for a large folder (tens of thousands of entries) that has no up-to-date index. Free space on the filesystem and retry. For ListObjects and ListObjectsV2, you can also retry with the header `x-weka-list-order: unsorted`, which returns results in no particular key order.
{% endhint %}

## Maximums

| Item                                                                             | Limits                                               |
| -------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Maximum number of buckets                                                        | 10000                                                |
| Maximum object size (single PUT)                                                 | 5 TiB                                                |
| Maximum object size (multipart upload)                                           | 50 TB                                                |
| Maximum number of parts per upload                                               | 10000                                                |
| Part numbers                                                                     | 1 to 10000 (inclusive)                               |
| Part size                                                                        | 5 MiB to 5 GiB. The last part can be less than 5 MiB |
| Maximum number of parts returned for a list parts request                        | 1000                                                 |
| Maximum number of multipart uploads returned in a list multipart uploads request | 1000                                                 |
| User-defined metadata per object                                                 | 2 KB                                                 |
| Maximum number of tags per object                                                | 10                                                   |
| Maximum length of an object tag key                                              | 128 characters                                       |
| Maximum length of an object tag value                                            | 256 characters                                       |
| Maximum connections per server                                                   | 2048                                                 |
| Maximum length of an S3 IAM user policy                                          | 2048                                                 |
| Maximum length of the list of policy names attached to a user or group           | 128 characters                                       |
| Maximum number of S3 IAM user policies                                           | 1024                                                 |
| Maximum number of S3 regular users                                               | 1024                                                 |
| Maximum number of S3 service accounts                                            | 5000                                                 |
| Maximum number of S3 STS credentials                                             | 5000                                                 |

## Bucket naming limitations

* **Length:** Bucket names must be between 3 and 63 characters long.
* **Characters:** Names can consist only of lowercase letters, numbers, dots (`.`), and hyphens (`-`).
* **Structure:** Names must begin and end with a letter or number.
* **Format:** Do not format bucket names as IP addresses, for example, `192.168.5.4`.
* **Uniqueness:** Bucket names must be unique across the cluster.

## Object naming limitations

WEKA follows AWS S3 object naming conventions with the following limitations.

* **Key length:** Object key names can be up to 1024 characters long.
* **Nested objects:** An object and a slash-extended variant of its name cannot coexist. For example, `a` and `a/b` cannot exist in the same bucket at the same time.

{% hint style="info" %}
- For AWS naming convention details, see [Creating object key names](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html) (AWS portal).
- Ensure the object key name is also compatible with protocols other than S3. Specifically, avoid special characters that might be unsupported in the other protocols.
{% endhint %}

## Supported S3 policy actions

The S3 protocol implementation supports the following policy actions:

* **Wildcard**
  * s3:\* (supported for IAM policies only)
* **Bucket**
  * s3:CreateBucket
  * s3:DeleteBucket
  * s3:GetBucketLocation
  * s3:ListAllMyBuckets
  * s3:ListBucket
* **Object**
  * s3:GetObject
  * s3:PutObject
  * s3:DeleteObject
* **Multipart Upload**
  * s3:AbortMultipartUpload
  * s3:ListBucketMultipartUploads
  * s3:ListMultipartUploadParts
* **Bucket Policy**
  * s3:GetBucketPolicy
  * s3:PutBucketPolicy
  * s3:DeleteBucketPolicy
* **Lifecycle**
  * s3:GetLifecycleConfiguration
  * s3:PutLifecycleConfiguration
* **Bucket Tagging**
  * s3:GetBucketTagging
  * s3:PutBucketTagging
* **Object Tagging**
  * s3:GetObjectTagging
  * s3:PutObjectTagging
  * s3:DeleteObjectTagging
* **Object Lock**
  * s3:PutObjectRetention
  * s3:GetObjectRetention
  * s3:PutObjectLegalHold
  * s3:GetObjectLegalHold
  * s3:BypassGovernanceRetention
  * s3:PutBucketObjectLockConfiguration
  * s3:GetBucketObjectLockConfiguration
* **Versioning**
  * s3:PutBucketVersioning
  * s3:GetBucketVersioning
  * s3:GetObjectVersion
  * s3:DeleteObjectVersion
  * s3:GetObjectVersionTagging
  * s3:PutObjectVersionTagging
  * s3:DeleteObjectVersionTagging
* **Notifications**
  * s3:GetBucketNotification
  * s3:PutBucketNotification

## Supported AWS-aligned integrity algorithms

The system supports end-to-end checksum validation for S3 data integrity protections. The following AWS-aligned integrity algorithms are supported:

* CRC32
* CRC32C
* CRC64NVME
* SHA1
* SHA256

The system provides validation at the whole-object (`FULL_OBJECT`) and part-level, and supports trailer-based signed chunked uploads. Clients can select the desired algorithm on a per-request basis.

For multipart uploads, each algorithm supports specific checksum types:

* CRC32 and CRC32C: `FULL_OBJECT` or `COMPOSITE`.
* CRC64NVME: `FULL_OBJECT`, applied by default.
* SHA1 and SHA256: `COMPOSITE`.

{% hint style="info" %}
For optimal performance, CRC32 or CRC32C is recommended.
{% endhint %}

## ETag handling in WEKA S3

The WEKA S3 cluster manages the S3 object ETag field using the MD5 algorithm to generate checksums based on the specific upload method. For standard single-part uploads, the returned ETag represents the MD5 checksum of the uploaded data.

In multipart uploads, the system generates an MD5 ETag for each part and ensures sequential validation, deriving the final object ETag from a checksum calculated across the individual parts' ETags.

## Lifecycle configuration

WEKA supports the [Amazon S3 Lifecycle Configuration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html) elements and definitions, with the limitation of only supporting the lifecycle `Expiration` action.

