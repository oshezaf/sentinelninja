# Vision Feeds

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/ElliotByVision.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `VisionFeedsCCFDefinition` |
| **Publisher** | Vision |
| **Used in Solutions** | [Elliot by Vision](../solutions/elliot-by-vision.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [VisionFeeds_CCF_DataConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Elliot%20by%20Vision/Data%20Connectors/VisionFeeds_CCF/VisionFeeds_CCF_DataConnectorDefinition.json) |
| **DCR Definition Files** | [VisionFeeds_CCF_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Elliot%20by%20Vision/Data%20Connectors/VisionFeeds_CCF/VisionFeeds_CCF_DCR.json) |
| **CCF Configuration** | [VisionFeeds_CCF_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Elliot%20by%20Vision/Data%20Connectors/VisionFeeds_CCF/VisionFeeds_CCF_PollerConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |

Brings Vision feeds into Microsoft Sentinel as threat indicators: **Pulse Signal**, which flags attack infrastructure before conventional indicators exist, C2, High Risk Domains and Vision's context feeds (commercial VPNs, scanners, honeypots, TOR exit nodes and more).



The indicators go into the [ThreatIntelIndicators](https://learn.microsoft.com/azure/azure-monitor/reference/tables/threatintelindicators) table, where the Elliot by Vision analytic rules match them against your network sessions, DNS queries and sign-ins. Which feeds raise alerts is set in the **VisionFeeds** watchlist; the others are context.



Each connected feed is read in full from Vision's TAXII 2.1 server when you connect and then once a day, so every live indicator stays current in the table; an indicator that leaves a feed arrives revoked. Vision rebuilds its feeds once a day.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | ✓ | ✓ | ✗ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and write permissions are required.

**Custom Permissions:**
- **A Vision API key**: Create one in the Elliot dashboard under Settings. The feeds you connect must be included in your Vision plan.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect Vision feeds**

Paste your Vision API key and the IDs of the feeds you want, separated by commas. Pulse Signal and C2 are filled in. Each feed is read in full when you connect and then once a day.

| Feed | Feed ID | In the rules |
|---|---|---|
| Pulse Signal | `d81b7f0d-45ec-445d-a9ed-9470dbd8d991` | alerts by default |
| C2 | `d81b7f0d-45ec-445f-a9ed-9470dbd8d991` | alerts by default |
| High Risk Domains | `cb91b8e2-4a94-4e26-8b86-5e08f9fa2085` | alerts by default; millions of indicators, read in full every day: check the ingestion cost first |
| Commercial VPNs | `d81b7f0d-45ec-445f-a5ed-9570dbd8d999` | context |
| Crawlers | `e5f353d8-3544-4392-b920-973e9599c7d5` | context |
| Cyber Ops | `8b28dde2-d536-430f-9040-4dd6b64b41e8` | context |
| Halo: Github | `b81b7f0d-45ec-445f-a9ed-9470dbd8d991` | context |
| Honeypots | `d81b7f0d-45ec-445f-a2ed-9470dbd8d995` | context |
| Java4Shell Exploiters | `020a4634-a1e9-4591-8e94-873e7cbfec6f` | context |
| Scanners | `d81b7f0d-45ec-445f-a5ed-9470dbd8d995` | context |
| Noisy Scanners | `bb858953-b3e3-4379-8ecd-066d524482b0` | context |
| Crypto Hosting | `a81b7f0d-45ec-445f-a9ed-9470dbd8d991` | context |
| TOR Exit Nodes | `d81b7f0d-45ec-475f-a9ed-9470dbd8d991` | context |

Which feeds raise alerts is set in the **VisionFeeds** watchlist (Pulse Signal, C2 and High Risk Domains by default); a feed you connect but do not mark there is context for investigations and hunting.
- **Vision API key**: (password field)
- **Feed IDs**: Feed IDs, separated by commas
- Click 'Connect' to establish connection

**2. What to expect after you connect**

**Fields look empty after you connect.** That is normal: Azure never shows a saved key.

**First indicators.** Each feed is read in full right after you connect; the indicators appear in Logs within about 15 minutes. After that every feed is read again once a day.

**Check the data.** Run in Logs:

`ThreatIntelIndicators | where SourceSystem == "Vision" and LastUpdateMethod == "Vision connector" | summarize count() by tostring(Data.created_by_ref)`

**Add or remove a feed.** Disconnect, edit the feed IDs and connect again; indicators already imported stay until they expire.

**Nothing arrives.** Usually the API key is wrong or a feed is not in your plan. Turn on health monitoring in the workspace settings and run `SentinelHealth | where SentinelResourceType == "Data connector" and SentinelResourceName contains "Vision"`, or write to support@vision.security.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

