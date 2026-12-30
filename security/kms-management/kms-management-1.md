---
description: >-
  Explore commands for managing Key Management System (KMS) integration with the
  cluster using the CLI.
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/0yXyIrnroN3zIG3qa4W3/security/kms-management/kms-management-1
---

# Manage KMS using CLI

Using the CLI, you can:

* [Configure the KMS](kms-management-1.md#configure-the-kms)
* [View the KMS configuration](kms-management-1.md#view-the-kms-configuration)
* [Remove the KMS configuration](kms-management-1.md#remove-the-kms-configuration)
* [Rewrap filesystem keys](kms-management-1.md#rewrap-filesystem-keys)
* [Migrate filesystems between KMS configurations](kms-management-1.md#migrate-filesystems-between-kms-configurations)
* [Set up vault configuration](kms-management-1.md#set-up-vault-configuration)
* [Configure AWS KMS](kms-management-1.md#configure-aws-kms)
* [Obtain a certificate for a KMIP-based KMS](kms-management-1.md#obtain-a-certificate-for-a-kmip-based-kms)

## Configure the KMS

**Command:** `weka security kms set`

Use this command to add or update the KMS configuration. For HashiCorp Vault, you can configure a single cluster-wide encryption key or enable per-filesystem encryption keys.

Per-filesystem encryption requires using Vault's [AppRole](https://developer.hashicorp.com/vault/docs/auth/approle) authentication method, which you configure using the `--role-id` and `--secret-id` parameters.

Run the following command to establish a connection between the WEKA system and the configured Vault KMS.

`weka security kms set <type> <address> <key-identifier> [--token token] [--role-id role-id] [--secret-id secret-id] [--kubernetes-role kubernetes-role] [--namespace namespace]`\
`[--client-cert client-cert] [--client-key client-key] [--ca-cert ca-cert] [--transit-path transit-path] [--auth-path auth-path] [--convert-to-cluster-key-on-fs]`

**Parameters**

<table><thead><tr><th width="209">Name</th><th>Value</th></tr></thead><tbody><tr><td><code>type</code>*</td><td>Type of the KMS.<br>Values: <code>vault</code>, <code>kmip</code>, or <code>aws-kms</code></td></tr><tr><td><code>address</code>*</td><td><p>KMS server address.<br>Values:<br><code>URL</code> for <code>vault</code></p><p><code>hostname:port</code> for <code>kmip</code></p></td></tr><tr><td><code>key-identifier</code>*</td><td><p>Key name for <code>vault</code></p><p>UID for <code>kmip</code> to secure filesystem keys.</p></td></tr><tr><td><code>token</code></td><td><p>The API token for authenticating with a HashiCorp Vault KMS.</p><p>This parameter applies only to <strong>Vault</strong> and is used for <strong>cluster-wide encryption</strong>. It cannot be used with the <code>role-id</code> or <code>secret-id</code> parameters, which are used for AppRole authentication.</p><p>The access token must have the following permissions in Vault:</p><ul><li><p>Read access to</p><p><code>transit/keys/&#x3C;master-key-name></code></p></li><li><p>Write access to</p><p><code>transit/encrypt/&#x3C;master-key-name></code> and <code>transit/decrypt/&#x3C;master-key-name></code></p></li><li><p>Permissions for</p><p><code>/transit/rewrap</code> and <code>auth/token/lookup</code></p></li></ul></td></tr><tr><td><code>role-id</code></td><td>Role ID for HashiCorp Vault's AppRole authentication method, which is provided by the Vault administrator. This parameter must be used with <code>secret-id</code> and cannot be used with <code>token</code>.</td></tr><tr><td><code>secret-id</code></td><td><p>Secret ID for HashiCorp Vault's AppRole authentication, which is provided by the Vault administrator. This parameter must be used with <code>role-id</code>. Alternatively, you can set this value using the</p><p><code>WEKA_KMS_SECRET_ID</code> environment variable.</p></td></tr><tr><td><code>kubernetes-role</code></td><td>The Kubernetes role used for authentication with HashiCorp Vault.</td></tr><tr><td><code>namespace</code></td><td>The namespace name in HashiCorp Vault.<br>Namespace names must not end with "/", avoid spaces, and refrain from using reserved names like <code>root</code>, <code>sys</code>, <code>audit</code>, <code>auth</code>, <code>cubbyhole</code>, and <code>identity</code>.</td></tr><tr><td><code>client-cert</code></td><td><p>Path to the client certificate PEM file.<br>Must permit <code>encrypt</code> and <code>decrypt</code> permissions.<br>Mandatory for <code>kmip</code> .</p><p>Prohibited for <code>vault</code>.</p></td></tr><tr><td><code>client-key</code></td><td><p>Path to the client key PEM file.<br>Mandatory for <code>kmip</code> .</p><p>Prohibited for <code>vault</code>.</p></td></tr><tr><td><code>ca-cert</code></td><td><p>Path to the CA certificate PEM file.<br>Optional for <code>kmip</code>.</p><p>Prohibited for <code>vault</code>.</p></td></tr><tr><td><code>transit-path</code></td><td>The custom path where the HashiCorp Vault transit secrets engine is enabled.</td></tr><tr><td><code>auth-path</code></td><td>The custom path where the HashiCorp Vault authentication method is enabled.</td></tr><tr><td><code>convert-to-cluster-key-on-fs</code></td><td>Convert all encrypted filesystems to use cluster key.</td></tr></tbody></table>

### Obtain `role-id` and `secret-id` from HashiCorp Vault

Use this procedure when configuring HashiCorp Vault with AppRole authentication. This method is required for per-filesystem encryption and is an option for cluster-wide encryption. The Vault administrator provides the `role-id` and `secret-id` needed for access.

#### **Recommendation: use batch tokens for per-filesystem encryption**

For per-filesystem encryption, it is recommended to configure the AppRole with **batch tokens** to ensure optimal performance and scalability in your HashiCorp Vault environment.

Unlike standard service tokens, which generate a new lease for each authentication request, batch tokens are designed for high-volume, automated workflows. They do not create new leases upon use, which is critical for maintaining efficiency in environments with many filesystems.

While batch tokens can be used multiple times, their lifetime is limited by a Time-to-Live (TTL). It is recommended to set a short TTL (for example, 20 minutes) to align with security best practices.

Batch tokens are not single-use but are limited by their TTL, and they do not create new leases upon use, which prevents this scalability problem. To implement this, create your AppRole with the `token_type` set to `batch`.

For more information, refer to the official HashiCorp Vault documentation.

{% hint style="warning" %}
**Disclaimer**: The following example is provided as a courtesy to illustrate possible integration with **HashiCorp Vault** and is not part of our product.
{% endhint %}

#### Set up roles for cluster access

Enable AppRole authentication:

```
$ vault auth enable approle
```

Role for cluster:

```shell
$ vault write -f auth/approle/role/weka-role-cluster
Success! Data written to: auth/approle/role/weka-role-cluster

$ vault write -f auth/approle/role/weka-role-cluster token_policies="weka_cluster_role_key_policy"
Success! Data written to: auth/approle/role/weka-role-cluster
```

Retrieve the **role-id**:

```shell
$ vault read auth/approle/role/weka-role-cluster/role-id
```

Role for **Key1**:

```shell
$ vault write -f auth/approle/role/weka-role-1
Success! Data written to: auth/approle/role/weka-role-1

$ vault write -f auth/approle/role/weka-role-1 token_policies="weka_fs_role_key1_policy"
Success! Data written to: auth/approle/role/weka-role-1
```

Retrieve the **role-id** and generate a **secret-id**:

```bash
$ vault read auth/approle/role/weka-role-1/role-id
Key        Value
---        -----
role_id    5a574437-72b8-17b0-dbce-f36731d77663

$ vault write -f auth/approle/role/weka-role-1/secret-id
Key                   Value
---                   -----
secret_id             69c26538-27cb-bcce-1ac2-27d4de590d5b
secret_id_accessor    a3b885ff-ba25-560d-cc56-58df99962b2d
secret_id_num_uses    0
secret_id_ttl         0s 
```

### **Examples**

**Setting the WEKA system with a HashiCorp Vault KMS for cluster-wide encryption:**

{% code overflow="wrap" %}
```bash
weka security kms set vault https://vault-dns:8200 weka_cluster_key --token s.nRucA9Gtb3yNVmLUK221234
```
{% endcode %}

**Setting the WEKA system with a HashiCorp Vault KMS for per-filesystem encryption:**

{% code overflow="wrap" %}
```bash
weka security kms set  vault  https://vault-dns:8200 weka_cluster_key --role-id 26e2576f-cb9d-b48a-057d-e37d8956b00c --secret-id 44797329-e729-6j80-m9d4-b1825037cha6
```
{% endcode %}

**Setting the WEKA system with a KMIP complaint KMS (SmartKey example):**

{% code overflow="wrap" %}
```bash
weka security kms set kmip amer.smartkey.io:5996 b2f81634-c0f6-4y63-b5b3-84a82e231634 --client-cert smartkey_cert.pem --client-key smartkey_key.pem
```
{% endcode %}

## View the KMS configuration

**Command:** `weka security kms`

Use this command to show the details of the configured KMS.

## Remove the KMS configuration

**Command:** `weka security kms unset`

Use this command to remove the KMS from the WEKA system. It is only possible to remove a KMS configuration if no encrypted filesystems exist.

{% hint style="warning" %}
To force remove a KMS even if encrypted filesystems exist, use the `--allow-downgrade` attribute. In such cases, the encrypted filesystem keys are re-encrypted with local encryption and may be compromised.
{% endhint %}

## **Rewrap filesystem keys**

**Command:** `weka security kms rewrap`

If the KMS key is compromised or requires rotation, the KMS administrator can rotate the key in the KMS. In such cases, this command is used to re-encrypt the encrypted filesystem keys with the new KMS cluster key.

For filesystems encrypted with AWS KMS that use an alias for a configured key, the rewrap moves the filesystems to the key the alias points to now. Run the rewrap after you change the alias, and keep the old key enabled until the rewrap is complete.

`weka security kms rewrap [--new-key-uid new-key-uid] [--all] [--convert-to-cluster-key-on-fs]`

**Parameters**

<table><thead><tr><th width="273.8984375">Name</th><th>Value</th></tr></thead><tbody><tr><td><code>new-key-uid</code>*</td><td>Unique identifier for the new key to be used to wrap filesystem keys.<br>Mandatory for <code>kmip</code> only.<br>Do not specify any value for <code>vault</code>.</td></tr><tr><td><code>all</code></td><td>Rewrap all the filesystem encryption keys. Applicable when using HashiCorp Vault for per-filesystem encryption keys.<br>Without the <code>--all</code> option, the command re-encrypts only the keys of filesystems that use the cluster key for encryption.</td></tr><tr><td><code>convert-to-cluster-key-on-fs</code></td><td>Convert all encrypted filesystems to use the KMS cluster key.</td></tr></tbody></table>

{% hint style="info" %}
WEKA does not automatically re-encrypt existing filesystem keys with the new KMS key for snapshots that were previously uploaded with the old encrypted keys.
{% endhint %}

{% hint style="warning" %}
Unlike HashiCorp Vault KMS, re-wrapping a KMIP-based KMS necessitates generating a new key within the KMS rather than rotating the existing one. Therefore, it is essential to retain the old key in the KMS to ensure the decryption of older Snap-to-Object snapshots.
{% endhint %}

## Migrate filesystems between KMS configurations

**Commands:** `weka security kms set-migration-config`, `weka fs kms-switch-config`, `weka security kms finish-migration`, `weka security kms abort-migration`

Use a migration to move encrypted filesystems from one KMS to another, one filesystem at a time, without downtime. Unlike `weka security kms set`, which rewraps every filesystem key in a single all-or-nothing operation, a migration lets you move, retry, or roll back each filesystem on its own.

During a migration, each tenant, including the cluster-wide root tenant, has two KMS configurations:

* **main:** The current KMS configuration.
* **migration:** The temporary target configuration that you set for the migration.

Each encrypted filesystem uses one of the two. To see which one, run `weka fs -v` and check the **KMS Config** column (`main` or `migration`). A migration works for any pair of KMS types, such as Vault to Vault, Vault to KMIP, or local encryption to Vault.

**Before you begin**

* No upgrade is in progress. The migration commands are refused during an upgrade.
* A tenant that has no KMS configuration of its own uses the cluster-wide configuration and migrates together with the root tenant. You cannot run `set-migration-config` for such a tenant.
* New filesystems, filesystems downloaded from a snapshot, and filesystems created by replication always start on the main configuration. Switch them to the migration configuration before you finish the migration.
* Snapshot download and a new replica unwrap the filesystem key with the main configuration only.

**Procedure**

1.  Configure the migration target. In this example, `weka-master-key` is the transit key on the new Vault.

    ```bash
    weka security kms set-migration-config vault https://vault-new:8200 weka-master-key --role-id <role-id> --secret-id <secret-id>
    ```

    For a tenant, add `--tenant <tenant-id>`. If you omit `--tenant`, the command applies to the current user's tenant.
2.  Move the filesystems one at a time:

    ```bash
    weka fs kms-switch-config fs1 --kms-config migration
    weka fs kms-switch-config fs2 --kms-config migration --kms-key-identifier fs2-key
    weka fs kms-switch-config fs3 --kms-config migration --kms-key-identifier fs3-key --kms-role-id <role-id> --kms-secret-id <secret-id>
    ```

* Use `--kms-key-identifier` to give a filesystem its own key in the new Vault, and `--kms-role-id` and `--kms-secret-id` to give it its own credentials.
* To use these options, the migration configuration must use AppRole authentication (`--role-id` and `--secret-id`). A token is not accepted.
* KMIP has no per-filesystem keys. When you move a filesystem to a KMIP configuration, any filesystem-specific Vault key is dropped.
* The filesystem name is looked up in the tenant of the user running the command. To switch a tenant filesystem, run the command as the tenant administrator, or as a cluster administrator working in the tenant context.

3.  Check the **KMS Config** column to confirm the result:

    ```bash
    weka fs -v
    ```
4.  Finish the migration when every filesystem uses the migration configuration. The migration configuration becomes the new main configuration:

    ```bash
    weka security kms finish-migration
    ```

    For a tenant, add `--tenant <tenant-id>`. The command asks for confirmation. To skip it, add `-f`.

**Roll back a filesystem**

To move a single filesystem back to the main configuration:

1.  Switch the filesystem to the main configuration. If it has its own key, specify its original key identifier.

    ```bash
    weka fs kms-switch-config fs2 --kms-config main --kms-key-identifier fs2-old-key
    ```

**Abort a migration**

To abort a migration:

1. Switch every migrated filesystem back to the main configuration.
2.  Run the following command:

    ```bash
    weka security kms abort-migration
    ```

For a tenant, add `--tenant <tenant-id>`. The command removes the migration configuration and leaves the main configuration as it was. The command asks for confirmation. To skip it, add `-f`.

{% hint style="warning" %}
While a migration configuration exists for a tenant, even if no filesystem uses it yet, the commands `weka security kms set`, `weka security kms unset`, `weka security kms rewrap`, and `weka tenant chown fs` are refused for that tenant until you run `finish-migration` or `abort-migration`.
{% endhint %}

## Set up vault configuration

### Enable 'Transit' secret engine in vault

The WEKA system uses [encryption-as-a-service](https://learn.hashicorp.com/vault/encryption-as-a-service/eaas-transit) capabilities of the KMS to encrypt/decrypt the filesystem keys. This requires the configuration of Vault with the `transit` secret engine with this command:

```bash
vault secrets enable transit
```

The expected output is:

<pre class="language-bash"><code class="lang-bash"><strong>Success! Enabled the transit secrets engine at: transit/
</strong></code></pre>

### Set up a master key for the WEKA system

Once the `transit` secret engine is set up, a master key for use with the WEKA system must be created with this command:

```bash
vault write -f transit/keys/weka-key
```

The expected output is:

```bash
Success! Data written to: transit/keys/weka-key
```

{% hint style="info" %}
It is possible to either create a different key for each WEKA cluster or to share the key between different WEKA clusters.
{% endhint %}

**Related information:**

[Vault transit secret-engine documentation](https://www.vaultproject.io/docs/secrets/transit/index.html)

### Create a policy for master key permissions

* Create a `weka_policy.hcl` file with the following content:

```bash
path "transit/+/weka-key" {
  capabilities = ["read", "create", "update"]
}
path "transit/keys/weka-key" {
  capabilities = ["read"]
}
```

This limits the capabilities so there is no permission to destroy the key, using this policy. This protection is important when creating an API token.

* Create the policy using the following command:

```bash
vault policy write weka weka_policy.hcl
```

### Obtain an API token from the vault

Authentication from the WEKA system to Vault relies on an API token. Since the WEKA system must always be able to communicate with the KMS, a [periodic service token](https://www.vaultproject.io/docs/concepts/tokens.html#periodic-tokens) must be used.

* Verify that the`token` authentication method in Vault is enabled. This can be performed using the following command:

```bash
vault auth list
```

The expected output is:

```bash
vault auth list

Path         Type        Description
----         ----        -----------
token/       token       token based credentials
```

* To enable the token authentication method use the following command:

```bash
vault auth enable token
```

* Log into the KMS system using any of the identity methods Vault supports. The identity must have permission to use the previously set master key.
* Create a token role for the identity using the following command:

{% code overflow="wrap" %}
```bash
vault write auth/token/roles/weka allowed_policies="weka" period="768h"
```
{% endcode %}

{% hint style="info" %}
The `period` is the designated timeframe for a renewal request. If a renewal is not requested within this period, the token is revoked, necessitating the retrieval of a new token from the Vault and its configuration in the WEKA system.
{% endhint %}

* Generate a token for the logged-in identity using the following command:

```
vault token create -role=weka
```

The expected output is:

```bash
vault token create -role=weka

Key                  Value
---                  -----
token                s.nRucA9Gtb3yNVmLUK221234
token_accessor       4Nm9BvIVS4HWCgLATc3r1234
token_duration       768h
token_renewable      true
token_policies       ["default"]
identity_policies    []
policies             ["default"]
```

For more information on obtaining an API token, refer to [Vault Tokens documentation](https://learn.hashicorp.com/vault/security/tokens).

{% hint style="warning" %}
The WEKA system does not automatically renew the API token lease. It can be renewed using the [Vault CLI/API](https://learn.hashicorp.com/vault/security/tokens#step-3-renew-service-tokens). It is also possible to define a higher maximum token value (`max_lease_ttl)`by changing the [Vault Configuration file](https://www.vaultproject.io/docs/configuration/index.html#max_lease_ttl).
{% endhint %}

## Configure AWS KMS

**Command:** `weka security kms set aws-kms`

Use AWS Key Management Service (AWS KMS) to protect the filesystem keys. The WEKA system wraps each filesystem key with an AWS KMS key (a customer managed key) and unwraps it when needed. You can use one AWS KMS key for the whole cluster and, optionally, a separate key for individual filesystems.

**Before you begin**

* Create a symmetric AWS KMS key with the usage **Encrypt and decrypt**. The key must be enabled.
* Grant the identity that WEKA uses (an IAM user, a role, or an instance profile) these permissions on every key that WEKA uses: `kms:Encrypt`, `kms:Decrypt`, `kms:ReEncrypt*`, and `kms:DescribeKey`.
* If WEKA assumes a role, also grant `sts:AssumeRole` to the identity that assumes it.
* Grant the permissions on every backend server.

**Procedure**

1. Run the command with the key and an authentication method. You can combine `--role-arn` with `--access-key-id` and `--secret-access-key`. WEKA then uses the access keys to assume the role.

{% tabs %}
{% tab title="Static access keys" %}
```bash
weka security kms set aws-kms arn:aws:kms:us-east-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab --access-key-id <access-key-id> --secret-access-key <secret-access-key>
```
{% endtab %}

{% tab title="Assume a role" %}
Use this method for a key in another AWS account.

```bash
weka security kms set aws-kms arn:aws:kms:eu-west-1:444455556666:alias/weka --role-arn arn:aws:iam::444455556666:role/weka-kms --external-id <external-id>
```
{% endtab %}

{% tab title="Default credential chain" %}
Use the default credential chain of the servers, such as an instance profile. Do not set `--access-key-id`.

```bash
weka security kms set aws-kms alias/weka --region us-east-1
```
{% endtab %}
{% endtabs %}

2. Verify the configuration:

```bash
weka security kms
```

**Parameters**

| Parameter             | Description                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `key-id`              | The AWS KMS key ID, key ARN, or alias. WEKA stores the key ID as given. Each filesystem key records the ARN of the key that wrapped it. If you move an alias to another key, existing filesystems keep using the old key and new filesystems use the new key. To move existing filesystems to the new key, run `weka security kms rewrap`. Keep the old key for snapshots taken before the change. |
| `--region`            | The AWS Region of the key. Required when `key-id` is a key ID or an alias. Not needed with a key ARN, which includes the Region.                                                                                                                                                                                                                                                                   |
| `--endpoint`          | A custom AWS KMS endpoint URL, for example a VPC endpoint.                                                                                                                                                                                                                                                                                                                                         |
| `--access-key-id`     | The AWS access key ID. Without it, WEKA uses the default AWS credential chain of the cluster servers. A tenant other than the root tenant must set it.                                                                                                                                                                                                                                             |
| `--secret-access-key` | The AWS secret access key. Required with `--access-key-id`. If you omit the value, the command prompts for it.                                                                                                                                                                                                                                                                                     |
| `--role-arn`          | The ARN of an AWS role for WEKA to assume.                                                                                                                                                                                                                                                                                                                                                         |
| `--external-id`       | The external ID for assuming the role. Requires `--role-arn`.                                                                                                                                                                                                                                                                                                                                      |

{% hint style="info" %}
The default AWS credential chain is a per-server setting. Configure every backend server the same way.
{% endhint %}

### Use a separate AWS KMS key for a filesystem

By default, every encrypted filesystem uses the cluster-wide key. To protect a filesystem with its own key, add the AWS KMS options when you create, update, or download the filesystem.

```bash
weka fs create fs1 <group-name> 1TiB --encrypted --kms-key-identifier arn:aws:kms:us-east-1:111122223333:key/aaaa1111-bb22-cc33-dd44-eeee55556666
```

To also give the filesystem its own credentials, add one or both of the following:

* `--kms-role-arn` and, optionally, `--kms-external-id`
* `--kms-access-key-id` and `--kms-secret-access-key`

A filesystem access key replaces all the cluster-wide credentials, including the role. A filesystem role alone replaces only the cluster-wide role. WEKA assumes it using the cluster-wide access key, or the default credential chain if there is none. If you set both, WEKA assumes the filesystem role using the filesystem access key. To return a filesystem to the cluster-wide key and credentials, run:

```bash
weka fs update fs1 --use-cluster-kms-key-identifier
```

The `--kms-namespace` option is not supported with AWS KMS.

### AWS KMS restrictions and considerations&#x20;

* The system does not allow AWS KMS when any filesystem uses its own HashiCorp Vault key, or Vault or KMIP when any filesystem uses its own AWS KMS key. Reset those filesystems first.
* To restore a snapshot that another cluster encrypted with AWS KMS, grant `kms:Decrypt` on the original key. WEKA decrypts the filesystem key in the Region of the original key, and then wraps it with the key of the restoring cluster.
* AWS charges for each key and each request. Many filesystems with their own keys increase both. WEKA checks the health of each key every 10 minutes.
* To move filesystems between a Vault or KMIP configuration and AWS KMS, use `weka security kms set-migration-config aws-kms` with the same procedure as in the migration section.

**Related topics**

[Migrate filesystems between KMS configurations](kms-management-1.md#migrate-filesystems-between-kms-configurations)

[Rewrap filesystem keys](kms-management-1.md#rewrap-filesystem-keys)

[View the KMS configuration](kms-management-1.md#view-the-kms-configuration)

## Obtain a certificate for a KMIP-based KMS

Each KMS employs a unique process for obtaining a client certificate and key and configuring it through the KMS. The certificate is generated using OpenSSL and utilizes a UID obtained from the KMS.

**Example**:

{% code overflow="wrap" %}
```bash
openssl req -x509 -newkey rsa:4096 -keyout client-key.pem -out client-cert.pem -days 365 -nodes -subj '/CN=f283c99b-f173-4371-babc-572961161234'
```
{% endcode %}

Refer to the specific KMS documentation to create a certificate and associate it with the WEKA cluster within the KMS, ensuring it has the necessary privileges for encryption and decryption.
