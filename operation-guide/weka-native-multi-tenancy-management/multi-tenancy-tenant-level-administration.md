---
description: >-
  Manage isolated storage, users, and security within a specific tenant
  boundary.
---

# Multi-tenancy tenant-level administration

After a Cluster Admin creates a tenant and assigns a Tenant Admin, that administrator is responsible for managing the isolated resources within their specific isolated space.

The following procedures describe how the Tenant Admin (or a Cluster Admin for the Root tenant) manages isolated storage, users, and security within a specific tenant boundary.

## Manage tenant filesystems

Tenant Admins are responsible for the lifecycle of storage volumes and their associated policies within their tenant container.

* **Create and manage filesystems:** Define and configure storage volumes that are strictly tenant-owned.
* **Set filesystem-level policies:** Manage snapshots, encryption, and QoS for tenant-owned data.

For additional guidance on related topics, consult the standard procedures. These also pertain to a tenant context, including:

[managing-filesystems](../../weka-filesystems-and-object-stores/managing-filesystems/ "mention")

[manage-cidr-based-security-policies.md](../../security/manage-cidr-based-security-policies.md "mention")

[snapshots](../../weka-filesystems-and-object-stores/snapshots/ "mention")

## Manage tenant users and access

Administrators maintain control over identity providers and user credentials to ensure secure access to tenant resources.

* **Configure LDAP or Active Directory:** As Tenant Admin, you can configure and reset LDAP/AD at the tenant scope, for tenant user accounts.
* **Local user management:** Create, update, and delete regular users belonging to the tenant.
* **Credential management:** Manage API tokens and passwords for the tenant's users.

{% hint style="warning" %}
**This is not the same LDAP that NFS uses.**

The LDAP configured here authenticates tenant **user accounts**. NFS group resolution — the configuration that supports more than 16 user groups — is a separate setting, available only in the root organization. A Tenant Admin cannot configure it.

As a result, NFS requests from a tenant always use numeric owner and group strings. Names are not resolved, and unknown names map to `anon`. On a tenant NFS mount, `ls -l` shows numeric UIDs and GIDs unless the client performs its own mapping.

Configuring tenant LDAP successfully does not change NFS identity behavior. See [manage-nfs-for-tenants.md](manage-nfs-for-tenants.md "mention").
{% endhint %}

For additional guidance on related topics, consult the standard procedures. These also apply in a tenant-specific context, including:

[user-management](../user-management/ "mention")

## Manage tenant NFS resources

When NFS multi-tenancy is enabled, a Tenant Admin manages the tenant's own NFS objects but cannot see or change cluster-level NFS configuration.

| Task                                                              | Tenant Admin                       |
| ----------------------------------------------------------------- | ---------------------------------- |
| Create and manage the tenant's NFS exports and client groups      | Yes                                |
| List interface groups                                             | No                                 |
| Change NFS global configuration                                   | No                                 |
| Assign the tenant to an interface group                           | No — a Cluster Admin performs this |
| Use Kerberos, ACLs, Manage GIDs, or name-based (DNS) client rules | No — root organization only        |

Kerberos flavors are removed from the tenant view of `weka nfs global-config`, so a Cluster Admin and a Tenant Admin running that command see different output.

Per-tenant NFS limits are lower than the root organization's: 8 client groups, 16 client group rules counted across the tenant, and 64 exports.

**Related topic**

[manage-nfs-for-tenants.md](manage-nfs-for-tenants.md "mention")

## View alerts for a tenant

Tenant Admins see only the alerts that are scoped to their own tenant. Every other alert is visible to Cluster Admins only. The alert text is written for cluster administrators, so it may refer to cluster-wide context that a tenant cannot act on.

The following alerts are visible to Tenant Admins:

* `FilesystemsThinProvisioningLowSpace`
* `GroupQuotasHardLimitReached`
* `GroupQuotasSoftLimitReached`
* `JoinTokenExpired`
* `JoinTokenExpiresSoon`
* `KMSError`
* `QuotasHardLimitReached`
* `QuotasSoftLimitReached`
* `TenantClockSkew`
* `TieredFilesystemOverfillingSSD`
* `UserQuotasHardLimitReached`
* `UserQuotasSoftLimitReached`

For what each alert means and the recommended corrective action, see [List of alerts and corrective actions](../alerts/list-of-alerts-and-corrective-actions.md).

Two of the tenant-visible alerts have DEBUG severity, so they are informational and do not appear in that list:

| Alert Name                                  | Description                                            | Corrective Action                                                                        |
| ------------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `FilesystemKMSError`                        | Filesystem KMS error                                   | Review the filesystem's KMS customization and the KMS configuration and connectivity.    |
| `FilesystemsThinProvisioningReserveReached` | Filesystems thin provisioning capacity reserve reached | Create a new filesystem or expand the filesystem's capacity using the reserved capacity. |

A Cluster Admin can view the alert list exactly as a Tenant Admin sees it. See [View alerts as a tenant](multi-tenancy-cluster-level-administration.md#view-alerts-as-a-tenant).

### Manage tenant privacy

Prevent Cluster Admins from accessing a tenant's contents.

By default, a Cluster Admin can assume a tenant and read or change its contents. When a tenant is private, the Cluster Admin cannot do either.

A tenant's contents are its users, filesystems, S3 policies, events, and alerts.

While a tenant is private:

* A Cluster Admin cannot assume the tenant with `weka user assume-tenant`.
* A Cluster Admin cannot read or change the tenant's contents with the `--tenant` option.
* The tenant's contents are omitted from cross-tenant listings.
* A Cluster Admin still manages the tenant's name, quotas, QoS, network spaces, and deletion.

Enabling or disabling privacy, and denied attempts to assume the tenant, raise audit events that the tenant can see.

{% hint style="warning" %}
Only the Tenant Admin can disable privacy. A Cluster Admin can only enable it.
{% endhint %}

#### Enable tenant privacy

Mark the tenant as private so that Cluster Admins cannot access its contents.

**Procedure**

1.  Run the following command:

    ```bash
    weka tenant security privacy enable
    ```

A Cluster Admin can also enable privacy by using the `--private` option on `weka tenant create` or `weka tenant update`.

#### View the privacy state

Check whether a tenant is private.

**Procedure**

1.  Run the following command:

    ```bash
    weka tenant security privacy show
    ```

Alternatively, run `weka tenant list` and check the **Private** column.

#### Disable tenant privacy

Restore Cluster Admin access to the tenant.

**Before you begin**

Sign in as the Tenant Admin. A Cluster Admin cannot disable privacy.

**Procedure**

1.  Run the following command:

    ```bash
    weka tenant security privacy disable
    ```

**Related topics**

[Multi-tenancy cluster-level administration](https://docs.weka.io/operation-guide/weka-native-multi-tenancy-management/multi-tenancy-cluster-level-administration.md)

## Mount authentication for tenant filesystems

The authentication process guarantees that only authorized users from a particular tenant can access their data. This approach enforces strict separation, blocking users from other tenants and even the Cluster Admin from accessing the filesystems of a specific tenant.

**Key requirements for tenant mounts:**

* **Stateless clients:** Mounting tenant filesystems (other than in the Root tenant) is only supported using stateless clients.
* **Authentication tokens:** Users must obtain a mount token and include it in the mount command.
* **Login requirement:** A login prompt appears during the mount command if the user is not already logged in.

### Authenticate and mount a filesystem

To securely mount a tenant filesystem, users must first authenticate to generate a token.

**Procedure**

1.  **Log in to the system:** Use the CLI to create an authentication token.

    ```bash
    weka user login <username> <password> --tenant <tenant> --HOST <backend-host>
    ```
2. **Mount the filesystem:** Once authenticated, the mount command automatically uses the saved token.

* If the client has a single network interface:

{% code overflow="wrap" %}
```bash
mount -t wekafs <backend-host>/<filesystem_name> /mnt/weka/<mount_point>
```
{% endcode %}

* If the client has more than one network interface, specify the interface connected to the tenant's VLAN:

```bash
mount -t wekafs <backend-host>/<filesystem_name> /mnt/weka/<mount_point> -o net=<interface_name>
```

Where `<interface_name>` is the network interface that carries the tenant's VLAN traffic (for example, `eth1`).

### Advanced token management

In environments where multiple filesystems for different users or tenants must be mounted on the same server, specify custom token paths using the `auth_token_path` mount option or the `WEKA_TOKEN` environment variable.

{% code overflow="wrap" %}
```bash
mount -t wekafs <backend-host>/<fs_name> /mnt/weka/<mount_point> -o auth_token_path=<path_to_token>
```
{% endcode %}

### Enforce tenant security

Administrators can proactively manage security by revoking access or attaching security guardrails.

#### Revoke user access

Revoking access is a critical security measure when a user leaves the tenant or when a token is suspected of being compromised. This results in:

* **Session termination:** The user is immediately logged out of the tenant.
* **Mount prevention:** Previously saved authentication tokens are no longer valid for new mounts.
* **Data integrity:** Ensures only active, authorized users interact with tenant data.

**Procedure**

1. Identify the user whose access must be revoked within the tenant.
2.  Run the following command to revoke all API tokens for that user:

    ```bash
    weka user revoke-tokens <username>
    ```

**Related topics**

[obtain-authentication-tokens.md](../../security/obtain-authentication-tokens.md "mention")
