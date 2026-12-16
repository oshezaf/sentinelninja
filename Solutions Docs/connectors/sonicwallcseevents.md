# SonicWall Cloud Secure Edge Events

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/sonicwall_logo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `SonicWallCSEEvents` |
| **Publisher** | SonicWall |
| **Used in Solutions** | [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [SonicWallCSEEvents_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SonicWall%20Cloud%20Secure%20Edge/Data%20Connectors/SonicWallCSEEventsLogs_ccf/SonicWallCSEEvents_ConnectorDefinition.json) |
| **DCR Definition Files** | [SonicWallCSEEvents_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SonicWall%20Cloud%20Secure%20Edge/Data%20Connectors/SonicWallCSEEventsLogs_ccf/SonicWallCSEEvents_DCR.json) |
| **CCF Configuration** | [SonicWallCSEEvents_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SonicWall%20Cloud%20Secure%20Edge/Data%20Connectors/SonicWallCSEEventsLogs_ccf/SonicWallCSEEvents_PollerConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#sonicwall-cloud-secure-edge-events) |

The SonicWall Cloud Secure Edge (CSE) connector ingests CSE events (sign-ins, private access, device trust, Internet Access, malware protection, and Command Center sign-ins) from the CSE events API into the `CSEEvents_CL` table, using the Codeless Connector Framework. Events are polled every 5 minutes by default (10, 15, 30, 45, or 60 can be selected when connecting) and, with the default, usually reach Microsoft Sentinel within 10 minutes. All event types are collected by default; one or more types can be selected instead when connecting.



Events that occur while the connector is disconnected, being reconnected, or failing (for example after the API key is changed or deleted) are not fetched later. Use the SonicWall CSE backfill tool after any of these to fill the gap.



Each workspace connects to one CSE organization. To collect events from more than one CSE organization, use a separate workspace for each.



Query the data with the `CSEEvents` function installed with this solution.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`CSEEvents_CL`](../tables/cseevents-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **CSE API key**: A CSE Command Center API key with read access to events.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect SonicWall Cloud Secure Edge to Microsoft Sentinel**

Select the Command Center region, the polling interval, and the event types, enter the CSE API key, and select Connect. To change these later, select Disconnect and connect again; events in between are not fetched, so run the backfill tool afterwards.
- **Command Center API host (US: net.banyanops.com, EU: eucc.console.banyanops.com)** (select)
  - net.banyanops.com
  - eucc.console.banyanops.com
- **Polling interval in minutes (5 is recommended; a longer interval delays events)** (select)
  - 5
  - 10
  - 15
  - 30
  - 45
  - ... and 1 more options
- **Event types to collect (select one or more; All types is recommended)** (multi-select)
  - All types (recommended; includes types CSE adds later)
  - Identity (user sign-ins and device checks)
  - Registration (device registrations)
  - TrustScoring (device trust levels)
  - Access (resource connections and Service Tunnel)
  - ... and 7 more options
- **CSE API key**: (password field)
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

