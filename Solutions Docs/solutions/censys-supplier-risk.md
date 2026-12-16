# ⚠️ Censys Supplier Risk

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Censys.svg" alt="Censys Supplier Risk Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Censys Support |
| **Support Tier** | Partner |
| **Support Link** | [https://docs.censys.com](https://docs.censys.com) |
| **Categories** | Security - Network,Security - Cloud Security |
| **Version** | 3.0.0 |
| **Author** | Censys - support@censys.com |
| **First Published** | 2026-10-29 |
| **Last Updated** | 2026-10-29 |
| **Solution Folder** | [Censys Supplier Risk](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Censys%20Supplier%20Risk) |

Bring Censys Supplier Risk into Microsoft Sentinel. The solution collects supply chain risk events (risks opened, reopened and resolved for your suppliers) from the Censys platform, and provides a parser, a workbook and an analytic rule that raises incidents for new and reopened supplier risks and keeps resolved events with the incident of the same risk.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Censys Supplier Risk (using Azure Functions)](../connectors/censyssrriskeventsfunction.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CensysRiskEvents_CL`](../tables/censysriskevents-cl.md) | [Censys Supplier Risk (using Azure Functions)](../connectors/censyssrriskeventsfunction.md) | Analytics, Workbooks |

## Content Items

This solution includes **4 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Parsers | 2 |
| Analytic Rules | 1 |
| Workbooks | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Censys SR - Risk State Change](../content/censys-supplier-risk-censys-sr-risk-state-change-8a208922-5ef7-4721-ad8b-7f69e2163d79-b1e5f92b.md) | Medium | InitialAccess | [`CensysRiskEvents_CL`](../tables/censysriskevents-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [CensysSupplierRisk](../content/censys-supplier-risk-censyssupplierrisk-2c0c2489.md) | - | [`CensysRiskEvents_CL`](../tables/censysriskevents-cl.md) |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [CensysRiskEvents](../parsers/censysriskevents.md) | string, | [`CensysRiskEvents_CL`](../tables/censysriskevents-cl.md) *(read)* |
| [CensysRisks](../parsers/censysrisks.md) | - | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.0.0       |     29-10-2026                 | Initial Solution Release                    |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

