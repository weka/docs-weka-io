---
description: >-
  Manage the TLS certificate that secures management access to the WEKA cluster
  over HTTPS.
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/0yXyIrnroN3zIG3qa4W3/security/tls-certificate-management
---

# Manage TLS certificates

### What the TLS certificate protects

The TLS certificate encrypts management traffic and verifies the cluster's identity to management clients. It protects the NeuralMesh GUI, CLI, and REST API over HTTPS (port 14000).

TLS certificates provide two functions:

* **Encryption of management traffic:** protects credentials, commands, and API requests and responses in transit.
* **Authentication:** verifies the cluster's identity to prevent unauthorized access.

{% hint style="info" %}
**The TLS certificate does not encrypt user data in transit between clients and the cluster.** For clients that mount the filesystem with the WEKA client, filesystem encryption also encrypts user data in transit. For other access, configure encryption for the access protocol, such as NFS with Kerberos `krb5p`, SMB encryption, or HTTPS for S3. For details, see [Encryption in transit](../security.md#encryption-in-transit).
{% endhint %}

### Default and custom certificates

By default, the cluster deploys a self-signed TLS certificate. To use your own certificate, provide an unencrypted private key and a certificate, both in PEM format.

The cluster supports TLS 1.2 and later with at least 128-bit ciphers.

### External services and custom CA certificates

The cluster uses well-known CA certificates to establish trust with external services, such as a KMS. If an external service requires a different CA certificate, set a custom CA certificate on the WEKA servers.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/Certificate_topolgy.png" alt="" width="563"><figcaption><p>TLS implementation</p></figcaption></figure></div>

**Related topics**

[manage-the-tls-certificate-using-the-gui.md](manage-the-tls-certificate-using-the-gui.md "mention")

[manage-the-tls-certificate-using-the-cli.md](manage-the-tls-certificate-using-the-cli.md "mention")
