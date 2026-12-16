# ⚠️ Lumu Defender

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Lumu.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `LumuDefender` |
| **Publisher** | Lumu Technologies |
| **Used in Solutions** | [Lumu Defender](../solutions/lumu-defender.md) |
| **Collection Method** | [CCF Push](../methods/ccf-push.md) |
| **Connector Definition Files** | [LumuDefender_Definition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Lumu%20Defender/Data%20Connectors/LumuDefender_ccf/LumuDefender_Definition.json) |
| **DCR Definition Files** | [LumuDefender_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Lumu%20Defender/Data%20Connectors/LumuDefender_ccf/LumuDefender_DCR.json) |
| **CCF Configuration** | [dataConnector.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Lumu%20Defender/Data%20Connectors/LumuDefender_ccf/dataConnector.json) |
| **CCF Capabilities** | `Push` |
| **Ingestion API** | [Log Ingestion API](../methods/log-ingestion-api.md) — *CCF Push connectors use DCR-based Log Ingestion API* |

Lumu Defender connector seamlessly incorporates Lumu's Continuous Compromise Assessment data into your Microsoft Sentinel SIEM security workflows. Ingest Lumu incident alerts and operating events, giving your security team unified, cross-domain visibility and the actionable context needed to neutralize threats faster.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`LumuEvents_CL`](../tables/lumuevents-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and write permissions are required.

**Custom Permissions:**
- **Lumu Defender**: An active Lumu Insights or Lumu Defender subscription

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Deploy connector resources**

This connector enables Lumu to push real-time detections and operating events directly to Microsoft Sentinel via the Azure Monitor Ingestion API.
#### Automated Configuration and Secure Data Ingestion with Entra Application 
Clicking on **"Deploy"** will create:
- Log Analytics table for Lumu events
- Data Collection Rule (DCR)
- Data Collection Endpoint (DCE) for ingestion
- Microsoft Entra application with OAuth credentials
- Required IAM role assignments (Monitoring Metrics Publisher)
This enables Lumu to securely push events using OAuth 2.0 client.
Deploy Lumu Defender Connector

**2. Configure Lumu**

Use the following parameters to configure your Lumu integration to push events to the workspace.
- **Tenant ID**: `TenantId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Application ID**: `ApplicationId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Client Secret**: `ApplicationSecret`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Data Collection Endpoint URI**: `DataCollectionEndpoint`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Data Collection Rule Immutable ID**: `DataCollectionRuleId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Stream Name**: `Custom-LumuEvents_CL`
#### Create Lumu Integration
1. Log in to [Lumu Portal](https://portal.lumu.io)
2. Navigate to **Apps > Available Apps > SecOpsSIEM**
3. Click the **Add** button in the **Microsoft Sentinel** tile. Then click **Activate**
4. Select the **Content Hub Template** integration mode
5. Enter all 6 values from above. Click **Next**
6. Select the **Events** you want to send to Microsoft Sentinel
7. Click **Activate** to enable the integration

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

