# ⚠️ XposedOrNot Breach Intelligence (via Codeless Connector Framework)

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/XposedOrNot.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `XposedOrNot` |
| **Publisher** | XposedOrNot |
| **Used in Solutions** | [XposedOrNot](../solutions/xposedornot.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [XposedOrNot_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/XposedOrNot/Data%20Connectors/XposedOrNotBreachLogs_ccf/XposedOrNot_ConnectorDefinition.json) |
| **DCR Definition Files** | [XposedOrNot_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/XposedOrNot/Data%20Connectors/XposedOrNotBreachLogs_ccf/XposedOrNot_DCR.json) |
| **CCF Configuration** | [XposedOrNot_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/XposedOrNot/Data%20Connectors/XposedOrNotBreachLogs_ccf/XposedOrNot_PollerConfig.json) |
| **CCF Capabilities** | `APIKey`, `POST` |

The [XposedOrNot](https://xposedornot.com) data connector ingests breach exposure data for your verified domains into Microsoft Sentinel using the Codeless Connector Framework. It polls the XposedOrNot API on the schedule you choose and stores exposed email addresses in `XposedOrNotExposures_CL` and breach details in `XposedOrNotBreachCatalog_CL`. Any domain you verify in XposedOrNot is picked up automatically on the next poll.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`XposedOrNotBreachCatalog_CL`](../tables/xposedornotbreachcatalog-cl.md) | ? | ✓ | ? |
| [`XposedOrNotExposures_CL`](../tables/xposedornotexposures-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **XposedOrNot API key**: An XposedOrNot API key is required. Get one from [xposedornot.com](https://xposedornot.com) (Community) or [plus.xposedornot.com](https://plus.xposedornot.com) (Enterprise).
- **Verified domain**: At least one domain must be verified in your XposedOrNot account. The API returns data only for verified domains.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Get your XposedOrNot API key**

Sign in to the [XposedOrNot dashboard](https://xposedornot.com/dashboard) (Community) or [XposedOrNot Plus](https://plus.xposedornot.com) (Enterprise), verify the domains you want to monitor, and copy your API key. For help, see [how to get an API key for domain breach data](https://xposedornot.com/faq#collapse102).

**2. Connect XposedOrNot to Microsoft Sentinel**

Enter your API key, choose how often Microsoft Sentinel checks for new exposures, and select Connect. The first data can take up to 30 minutes to appear.
- **XposedOrNot API key**: (password field)
- **Refresh schedule** (select)
  - Every hour
  - Every 6 hours
  - Every 12 hours
  - Every day

ℹ️ Each refresh stores a full snapshot of your exposures, so a shorter schedule ingests more data. The XposedOrNot API allows 50 domain breach requests per day and every schedule offered here stays within that limit. To change the API key or schedule later, disconnect and connect again.
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

