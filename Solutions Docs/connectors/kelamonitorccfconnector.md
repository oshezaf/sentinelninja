# ⚠️ KELA - Monitor Connector

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/kela-logo-72px.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `KELAMonitorCCFConnector` |
| **Publisher** | KELA Cyber |
| **Used in Solutions** | [KELAMonitor](../solutions/kelamonitor.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [KELAMonitor_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KELAMonitor/Data%20Connectors/KELAMonitor_ccf/KELAMonitor_ConnectorDefinition.json) |
| **DCR Definition Files** | [KELAMonitor_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KELAMonitor/Data%20Connectors/KELAMonitor_ccf/KELAMonitor_DCR.json) |
| **CCF Configuration** | [KELAMonitor_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KELAMonitor/Data%20Connectors/KELAMonitor_ccf/KELAMonitor_PollerConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |

This connector ingests incidents from KELA Monitor using Microsoft Sentinel's Codeless Connector Framework (CCF).

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`KELA_Monitor_Incidents_CL`](../tables/kela-monitor-incidents-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and write permissions required in the Workspace.

**Custom Permissions:**
- **KELA Credentials**: You'll need your API key and the source workspace ID.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Configure the API connection**

Please enter the required parameters to authenticate yourself and specify the time period from which to retrieve the data.
- **Monitor ID**: E.g. 0001...
- **API Key (Token)**: (password field)
- **Enable Botnets Incidents** (select)
  - Yes
  - No
- **Enable Hacking Discussions Incidents** (select)
  - Yes
  - No
- **Enable Instant Messaging Incidents** (select)
  - Yes
  - No
- **Enable Leaked Credentials Incidents** (select)
  - Yes
  - No
- **Enable Network Vulnerabilities Incidents** (select)
  - Yes
  - No
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

