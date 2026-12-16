# Illumio for Microsoft Sentinel Data Lake Connector

*Solution: Illumio Insight*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Workbooks/Images/Logos/Azure_Sentinel.svg" alt="Illumio Insight Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Illumio |
| **Support Tier** | Partner |
| **Support Link** | [https://www.illumio.com/support/support](https://www.illumio.com/support/support) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.3.4 |
| **Author** | Microsoft |
| **First Published** | 2025-08-10 |
| **Last Updated** | 2026-12-14 |
| **Solution Folder** | [Illumio Insight](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Illumio%20Insight) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/illumioinc1629822633689.azure-sentinel-solution-illumioinsight) · Popularity: 🟡 Low (39%) |

The Illumio Insights data connector allows ingesting logs from the Illumio API into Microsoft Sentinel. The data connector is built on Microsoft Sentinel Codeless Connector Platform. It uses the Illumio API to fetch logs and it supports DCR-based ingestion time transformations that parses the received security data into a custom table so that queries don't need to parse it again, thus resulting in better performance.

## Data Connectors

This solution provides **3 data connector(s)**:

- [Illumio Insights](../connectors/illumioinsightsdefinition.md)
- [Illumio Insights Summary](../connectors/illumioinsightssummaryccp.md)
- [Illumio Insights Graph](../connectors/sentinelillumioinsightsgraphccp.md)

## Tables Used

This solution uses **3 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`IllumioInsightsGraph_CL`](../tables/illumioinsightsgraph-cl.md) | [Illumio Insights Graph](../connectors/sentinelillumioinsightsgraphccp.md) | - |
| [`IllumioInsightsSummary_CL`](../tables/illumioinsightssummary-cl.md) | [Illumio Insights Summary](../connectors/illumioinsightssummaryccp.md) | - |
| [`IlumioInsights`](../tables/ilumioinsights.md) | [Illumio Insights](../connectors/illumioinsightsdefinition.md) | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                  |
|-------------|--------------------------------|-----------------------------------------------------|
| 3.3.4       | 25-11-2026                     | Change of data type for **CCF Data Connector**. |
| 3.3.3       | 17-05-2026                     | Description , Polling api and Table columns changes for **CCF Data Connector**. |
|3.3.2        | 29-09-2025                     | Dsecription , Instruction changes for **CCF Data Connector** , changing ps script to change desriptions in UiDefnition. |
| 3.3.1       | 12-09-2025                     | Adding iIlumio InsightsSummary **CCF Data Connector** to Illumio Insights Solution, changing URL of Illumio Resources to `gw.console.illum.io` |
| 3.0.0       | 10-08-2025                     | Corrected the links in the solution. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

