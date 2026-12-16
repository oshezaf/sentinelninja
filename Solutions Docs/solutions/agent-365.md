# Agent 365 solution for Sentinel (Preview)

*Solution: Agent 365*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/A365.svg" alt="Agent 365 Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Cloud Provider |
| **Version** | 3.1.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2026-02-25 |
| **Last Updated** | 2026-07-14 |
| **Solution Folder** | [Agent 365](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Agent%20365) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-a365observability) · Popularity: 🔵 Medium (65%) |

The Agent 365 solution unifies Agent 365 telemetry and Microsoft Agent Identities asset data for investigating AI agent activity in Microsoft Sentinel. The Agent 365 data connector brings AI agent telemetry from Agent 365, AI Foundry, and Copilot into the Microsoft Sentinel data lake for behavior, tool-usage, and execution analysis. The Microsoft Agent Identities (Preview) data connector ingests agent and agent blueprint identities so you can understand ownership, analyze relationships, and correlate identity assets with activity and risk signals.

## Data Connectors

This solution provides **2 data connector(s)**:

- [Agent 365](../connectors/a365.md)
- [Microsoft Agent Identities](../connectors/entranhiassets.md)

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 |
|-------------|--------------------------------|--------------------------------------------------------------------|
| 3.1.3       | 06-07-2026                     | Fixed the Microsoft Agent Identities data connector query parsing issue. |
| 3.1.2       | 29-06-2026                     | Bumped the Microsoft Agent Identities data connector version so Content Hub applies the latest connector content on solution update. |
| 3.1.1       | 08-06-2026                     | Restored the stable Agent 365 solution content ID to align installed packages with the Content Hub catalog. |
| 3.1.0       | 21-05-2026                     | Added the **Microsoft Agent Identities** **Data Connector** in Public Preview. This version is not recommended due to an incorrect solution ID that prevents update detection in Content Hub; use version 3.1.1 or later. |
| 3.0.1       | 13-05-2026                     | Renamed solution and connector from A365 Observability to Agent 365. |
| 3.0.0       | 01-04-2026                     | Releasing a new A365 Observability connector solution.<br> Remove security admin from A365 solution. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

