# ⚠️ Akamai DataStream 2 Web Logs (Using Blob Container) (via Codeless Connector Framework)

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `AkamaiDataStreamDefinition` |
| **Publisher** | Obrela |
| **Used in Solutions** | [Akamai DataStream CCF](../solutions/akamai-datastream-ccf.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [AkamaiDataStream_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Akamai%20DataStream%20CCF/Data%20Connectors/AkamaiDataStream_CCF/AkamaiDataStream_ConnectorDefinition.json) |
| **DCR Definition Files** | [AkamaiDataStream_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Akamai%20DataStream%20CCF/Data%20Connectors/AkamaiDataStream_CCF/AkamaiDataStream_DCR.json) |
| **CCF Configuration** | [AkamaiDataStream_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Akamai%20DataStream%20CCF/Data%20Connectors/AkamaiDataStream_CCF/AkamaiDataStream_PollerConfig.json) |
| **CCF Capabilities** | `StorageAccountBlobContainer`, `ServicePrincipal` |

The Akamai DataStream 2 Web Logs data connector ingests Akamai edge HTTP access logs into Microsoft Sentinel. Akamai DataStream 2 delivers the logs as gzip-compressed JSON blobs to an Azure Storage container, and this connector reads them through the Codeless Connector Framework blob pattern. Refer to [Akamai DataStream 2 documentation](https://techdocs.akamai.com/datastream2/docs) for more information.



<p><span style='color:red; font-weight:bold;'>NOTE</span>: This connector requires the Azure Blob Storage account and the Microsoft Sentinel workspace to be in the <span style='font-weight:bold;'>same Azure subscription and the same Resource Group</span>. Deploying across different subscriptions or resource groups may result in errors such as <span style='font-weight:bold;'>CreateDataFlowResources not defined</span> during connector configuration.</p>



<p><span style='font-weight:bold;'>NOTE</span>: The storage account must have <span style='font-weight:bold;'>hierarchical namespace enabled (Azure Data Lake Storage Gen2)</span>. In the Akamai DataStream 2 stream, choose the <span style='font-weight:bold;'>Azure Storage</span> destination and the <span style='font-weight:bold;'>JSON</span> log format.</p>

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`AkamaiDataStreamWebLog_CL`](../tables/akamaidatastreamweblog-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Create a storage account (ADLS Gen2) and a container**: Create an Azure Storage account with hierarchical namespace enabled (Azure Data Lake Storage Gen2) and a dedicated container to receive the Akamai log blobs. The storage account and the Microsoft Sentinel workspace must be in the same subscription and resource group. See [Create a storage account](https://learn.microsoft.com/azure/storage/common/storage-account-create?tabs=azure-portal).
- **Configure the Akamai DataStream 2 Azure Storage destination**: In Akamai Control Center, create a DataStream 2 stream for your property. Choose the Azure Storage destination, provide the storage account name, container, access key and a path, select the JSON log format, and select all delivery data set fields. Activate the stream. See [Stream logs to Azure Storage](https://techdocs.akamai.com/datastream2/docs/stream-azure-storage).

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect Akamai DataStream web logs to Microsoft Sentinel**

To enable Akamai DataStream web logs for Microsoft Sentinel, provide the required information below and click on Connect.
>
> 📋 **Additional Configuration Step**: This connector includes a configuration step of type `ServicePrincipalIDTextBox_test`. Please refer to the Microsoft Sentinel portal for detailed configuration options for this step.
- **The Blob container's URL you want to collect data from**
- **The Blob container's storage account resource group name**
- **The Blob container's storage account location**
- **The Blob container's storage account subscription id**
- **The event grid topic name of the blob container's storage account if exist. else keep empty.**
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

