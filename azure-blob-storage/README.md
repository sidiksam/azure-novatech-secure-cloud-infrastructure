# Azure Blob Storage Configuration

## Project Overview

This section documents the deployment and configuration of Azure Blob Storage as part of the **NovaTech Secure Cloud Infrastructure** project.

The objective was to create a storage account, configure secure access, upload test files, explore storage redundancy and access tiers, and implement a lifecycle management rule.

## 1. Storage Account Configuration

| Setting | Configuration |
|---|---|
| Storage account | `stnovatechlab001` |
| Resource group | `rg-novatech-cloud-lab` |
| Region | Spain Central |
| Performance | Standard |
| Redundancy | Locally-redundant storage (LRS) |
| Secure transfer | Enabled |
| Minimum TLS version | TLS 1.2 |
| Anonymous access | Disabled |
| Encryption | Microsoft-managed keys |

The storage account uses LRS, which maintains multiple copies of data within a single physical location in the primary region. It does not provide geographic replication.

## 2. Blob Container and File Uploads

Created a private blob container named:

`novatech-documents`

The container's anonymous access level is set to **Private (no anonymous access)**.

Test files were uploaded successfully to verify that the storage account and container were working correctly.

## 3. Blob Access Tiers

Explored Azure Blob Storage access tiers and changed a test blob's access tier from **Hot** to **Cool**.

- **Hot:** Suitable for frequently accessed data.
- **Cool:** Suitable for data accessed less frequently.
- **Cold:** Suitable for infrequently accessed data.
- **Archive:** Intended for long-term data retention with offline access.

Access tiers have different storage and access costs. Minimum retention periods and early deletion charges may apply.

## 4. Data Protection

The following data protection settings were configured:

| Feature | Configuration |
|---|---|
| Blob soft delete | Enabled, 7 days |
| Container soft delete | Enabled, 7 days |
| Blob versioning | Enabled |
| Point-in-time restore | Disabled |
| Change feed | Disabled |

These settings provide recovery options for deleted blobs and containers and preserve previous blob versions.

## 5. Identity and Access Management

Assigned the **Storage Blob Data Contributor** role to my account at the storage account scope.

This role provides permission to read, write, and delete blob data through Microsoft Entra ID.

The Owner role was also visible in the account's role assignments. Owner provides management permissions but does not automatically grant blob data access through Microsoft Entra ID.

## 6. Lifecycle Management

Created a lifecycle management rule:

`novatech-blob-lifecycle-rule`

The rule applies to block blobs across the storage account.

Configured actions:

| Condition | Action |
|---|---|
| 30 days since last modification | Move to Cool |
| 90 days since last modification | Move to Cold |

No automatic deletion action was configured.

Azure evaluates lifecycle rules periodically, so tier changes do not necessarily happen immediately when a condition is met.

## 7. Network Configuration

Reviewed the storage account's networking settings.

| Setting | Configuration |
|---|---|
| Public network access | Enabled from all networks |
| Network preference | Microsoft network routing |
| Public route specific endpoint | Microsoft network routing |

Although public network access is enabled at the storage account level, the blob container remains private and does not allow anonymous access.

## 8. Security Considerations

- Secure transfer is enabled.
- Minimum TLS version is 1.2.
- Anonymous container access is disabled.
- Microsoft-managed encryption keys are enabled.
- Blob data access is assigned through Azure role-based access control.
- Storage account access keys were inspected but not shared or published.

## 9. Cost Considerations

Storage costs depend on the amount of data stored, redundancy, access tier, transactions, and data retrieval.

Lifecycle transitions, blob versions, and soft-deleted data can also affect costs. These settings should be monitored to avoid unnecessary storage expenses.

## 10. Screenshots

Screenshots will be added to this section as they are uploaded to the repository.

Planned evidence includes:

- Storage account overview
- Blob container and uploaded files
- Blob access tier configuration
- Lifecycle management rule
- Storage Blob Data Contributor role assignment
- Storage networking settings

## Conclusion

This exercise provided practical experience with Azure Blob Storage, including storage account deployment, private containers, file uploads, access tiers, data protection, identity-based access control, lifecycle management, and network configuration.

The work forms part of the NovaTech Secure Cloud Infrastructure portfolio project.
