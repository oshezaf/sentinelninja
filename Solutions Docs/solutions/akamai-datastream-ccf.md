# ⚠️ Akamai DataStream CCF

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Akamai DataStream CCF Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Konstantinos Lianos |
| **Support Tier** | Community |
| **Support Link** | [https://github.com/Azure/Azure-Sentinel/issues](https://github.com/Azure/Azure-Sentinel/issues) |
| **Categories** | Networking,Security - Network |
| **Version** | 3.0.0 |
| **Author** | Konstantinos Lianos - Konstantinos_lianos@hotmail.com |
| **First Published** | 2026-12-01 |
| **Solution Folder** | [Akamai DataStream CCF](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Akamai%20DataStream%20CCF) |

The [Akamai DataStream 2](https://techdocs.akamai.com/datastream2/docs) solution provides the capability to ingest Akamai edge HTTP access logs (web logs) into Microsoft Sentinel using the Codeless Connector Framework (CCF) and Azure Blob Storage. Akamai DataStream 2 delivers logs as gzip-compressed JSON blobs to an Azure Storage container, and the connector reads them through the CCF blob pattern. Refer to [Akamai DataStream 2 documentation](https://techdocs.akamai.com/datastream2/docs) for more information.

**Underlying Microsoft Technologies used:**

  a. [Codeless Connector Framework](https://learn.microsoft.com/en-us/azure/sentinel/create-codeless-connector)

  b. [Azure Storage Blob CCF data connector](https://learn.microsoft.com/en-us/azure/sentinel/data-connection-rules-reference-azure-storage)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Akamai DataStream 2 Web Logs (Using Blob Container) (via Codeless Connector Framework)](../connectors/akamaidatastreamdefinition.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AkamaiDataStreamWebLog_CL`](../tables/akamaidatastreamweblog-cl.md) | [Akamai DataStream 2 Web Logs (Using Blob Container) (via Codeless Connector Framework)](../connectors/akamaidatastreamdefinition.md) | - |

## Additional Documentation

> 📄 *Source: [Akamai DataStream CCF/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Akamai%20DataStream%20CCF/README.md)*

# Akamai DataStream 2 Web Logs (CCF) - Implementation Guide

This guide describes how to onboard Akamai DataStream 2 web logs (the Delivery / CDN
edge HTTP access traffic) into Microsoft Sentinel using the Codeless Connector
Framework (CCF) blob pattern.

Akamai DataStream 2 delivers the logs as gzip-compressed JSON blobs to an Azure Storage
container. The connector subscribes to blob-created events through Event Grid and an
Azure Storage queue, fetches each blob, applies a Data Collection Rule (DCR)
transformation, and writes the result to the `AkamaiDataStreamWebLog_CL` table. There is
no agent and no on-premises collector.

> This connector is for the Akamai CDN web logs. It is separate from the Akamai Security
> Events (SIEM) connector, which only carries requests that triggered a security rule.
> The two run side by side and populate different tables.

## Prerequisites

- A Microsoft Sentinel enabled Log Analytics workspace.
- Microsoft Sentinel Contributor or workspace Contributor role.
- Owner or User Access Administrator on the storage account, so the connector service
  principal role assignments can be created at Connect.
- The Azure Storage account and the Microsoft Sentinel workspace must be in the **same
  subscription and the same resource group**. Otherwise Connect fails with
  `CreateDataFlowResources not defined`.
- The storage account must have **hierarchical namespace enabled (ADLS Gen2)**.
- The `Microsoft.EventGrid` resource provider registered on the subscription.
- Akamai Control Center access with DataStream enabled on the contract.

## 1. Create the Azure resources

### 1.1 Create the storage account

1. In the Azure Portal, search for **Storage accounts** and click **Create**.
2. Under **Project details**, select the same subscription and resource group as the
   Sentinel workspace.
3. Enter a **Storage account name** (for example `akamaidatastream1`) and a **Region**.
4. Set **Primary service** to Azure Blob Storage or Azure Data Lake Storage, and
   **Primary workload** to **Big Data Analytics**. This enables hierarchical namespace.
5. Keep **Performance** on Standard and choose a redundancy option.

![Storage account Basics tab with the Big Data Analytics workload

6. On the **Advanced** tab, confirm **Enable hierarchical namespace** is ticked. This is
   the mandatory setting for the CCF blob connector.


7. Click **Review and create**, then **Create**.

### 1.2 Create the blob container

1. Open the storage account, go to **Data storage** then **Containers**.
2. Click **Add container**, name it (for example `akamai-weblogs`), keep access level
   **Private**, and click **Create**.



3. Open the container properties and note the container URL. It is used in both Akamai
   and the Sentinel Connect step:

```
https://akamaidatastream1.blob.core.windows.net/akamai-weblogs
```


### 1.3 Register the Event Grid provider

1. Open the subscription, go to **Settings** then **Resource providers**.

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|------------|-------------------------------|--------------------|
| 3.0.0      | 27-11-2026                    | Initial release. Akamai DataStream 2 web logs CCF connector (StorageAccountBlobContainer) ingesting Akamai edge HTTP access logs from Azure Blob Storage into AkamaiDataStreamWebLog_CL. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

