# ⚠️ Cyolo Activity

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Cyolo_Logo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `CyoloActivityCCFDefinition` |
| **Publisher** | Cyolo |
| **Used in Solutions** | [Cyolo](../solutions/cyolo.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [CyoloActivityLogs_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyolo/Data%20Connectors/CyoloActivityLogs_ccf/CyoloActivityLogs_ConnectorDefinition.json) |
| **DCR Definition Files** | [CyoloActivityLogs_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyolo/Data%20Connectors/CyoloActivityLogs_ccf/CyoloActivityLogs_DCR.json) |
| **CCF Configuration** | [CyoloActivityLogs_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyolo/Data%20Connectors/CyoloActivityLogs_ccf/CyoloActivityLogs_PollingConfig.json) |
| **CCF Capabilities** | `Basic`, `Paging` |

The Cyolo Activity data connector allows you to connect to your Cyolo instance and ingest activity logs into Microsoft Sentinel. The connector is built on Microsoft Sentinel's Codeless Connector Platform and uses the Cyolo REST API to fetch user access, authentication, and session events. DCR-based ingestion-time transformations parse the received events into custom columns for better query performance.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`CyoloActivity_CL`](../tables/cyoloactivity-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and write permissions are required to ingest data into the Log Analytics workspace.

**Custom Permissions:**
- **Cyolo API Key**: A Cyolo API Key ID and Secret with the Log Admin role are required. See the Cyolo Admin Console documentation to learn more about the Cyolo SIEM API.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect Cyolo Activity Logs to Microsoft Sentinel**

To enable the Cyolo Activity Logs connector, provide the required information below and click Connect.

1. Log in to the Cyolo Admin Console with an Admin user.
2. Go to **Identities** > **API Keys** and create a new key.
3. Under **Roles** > **Admin**, assign the **Log Admin** role to the API key.
4. Enter your base API URL, API Key ID, and API Secret below.
- **Base API URL**: https://console.{tenant}.cyolo.io
- **API Key ID**: Cyolo API Key ID
- **API Secret**: (password field)
- Click 'connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

