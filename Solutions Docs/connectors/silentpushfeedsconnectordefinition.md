# SilentPush Feeds

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/SilentPush.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `SilentPushFeedsConnectorDefinition` |
| **Publisher** | Silent Push |
| **Used in Solutions** | [SilentPush](../solutions/silentpush.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [Connector_SilentPush_Feeds_Definition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SilentPush/Data%20Connectors/SilentPushFeeds/Connector_SilentPush_Feeds_Definition.json) |
| **DCR Definition Files** | [Connector_SilentPush_Feeds_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SilentPush/Data%20Connectors/SilentPushFeeds/Connector_SilentPush_Feeds_DCR.json) |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#silentpush-feeds) |

Native codeless data connector for monitoring Silent Push threat actor feeds. Supports feed exports in CSV format with a header row (e.g. `*_enriched.csv`). Not compatible with headerless plaintext indicator lists (e.g. `*_ips.txt`, `*_domains.txt`) -- use the SilentPush Export Enrichment playbooks for those instead. You can add several feeds: each one gets its own poller and all of them write to SLP_Feeds_CL (the `feed` column names the feed of each row). Each feed is polled once every 24 hours and each poll ingests the full export, so ingestion grows with every feed you add and the same indicator can appear once per day (or more, if two exports share a feed). To get the latest row per indicator and feed, use `SLP_Feeds_CL | summarize arg_max(TimeGenerated, *) by indicator, feed`. The SLP_Feeds_CL table uses the workspace's retention settings. If you change the table's retention by hand, reconnecting the connector resets it to the workspace default.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`SLP_Feeds_CL`](../tables/slp-feeds-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Silent Push API access**: sign up to https://app.silentpush.com

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect Silent Push feeds**

Select **Add feed** and provide your Silent Push API key, the data source and the feed export file name. Repeat for every feed you want to collect. Each feed must export as a CSV file with a header row (e.g. an *_enriched.csv export) -- headerless plaintext indicator lists (e.g. *_ips.txt, *_domains.txt) are not supported here, use the SilentPush Export Enrichment playbooks for those instead. To change a feed or rotate its API key, delete it from the list and add it again.
**Connector Management Interface**

This section is an interactive interface in the Microsoft Sentinel portal that allows you to manage your data collectors.

📊 **View Existing Collectors**: A management table displays all currently configured data collectors with the following information:
- **Data source**
- **Feed export**
- **Endpoint**

➕ **Add New Collector**: Click the "Add new collector" button to configure a new data collector (see configuration form below).

🔧 **Manage Collectors**: Use the actions menu to delete or modify existing collectors.

> 💡 **Portal-Only Feature**: This configuration interface is only available when viewing the connector in the Microsoft Sentinel portal. You cannot configure data collectors through this static documentation.

**Add a Silent Push feed export**

*Each feed gets its own poller. All feeds write to SLP_Feeds_CL.*

When you click the "Add feed" button in the portal, a configuration form will open. You'll need to provide:

- **API key** (required): YOUR-SILENT-PUSH-API-KEY
- **Data source** (required): organization-exports
- **Feed file name** (required): e.g. 01234567-0123-4567-8901-012345678901_enriched.csv

> 💡 **Portal-Only Feature**: This configuration form is only available in the Microsoft Sentinel portal.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

