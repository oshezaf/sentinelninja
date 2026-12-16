# Morphisec Anti Ransomware

*Solution: Morphisec*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Morphisec_Logo.svg" alt="Morphisec Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Morphisec |
| **Support Tier** | Partner |
| **Support Link** | [https://support.morphisec.com/support/home](https://support.morphisec.com/support/home) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.2.0 |
| **Author** | Morphisec |
| **First Published** | 2022-05-05 |
| **Last Updated** | 2026-10-22 |
| **Solution Folder** | [Morphisec](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Morphisec) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/morphisec.morphisec_utpp_mss) · Rating: ★★★★★ 4.8/5 (12 ratings) · Popularity: ⚪ Very Low (0%) |

The [Morphisec](https://www.morphisec.com/) solution for Microsoft Sentinel enables you to integrate vital insights from your security products with the Morphisec Data Connector for Microsoft Sentinel and expand your analytical capabilities with search and correlation, threat intelligence, and customized alerts. With a single, cross-product view, you can make real-time, data-backed decisions to protect your most important assets.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Morphisec API Data Connector (via Codeless Connector Framework)](../connectors/morphisecccf.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`MorphisecAlerts_CL`](../tables/morphisecalerts-cl.md) | [Morphisec API Data Connector (via Codeless Connector Framework)](../connectors/morphisecccf.md) | Analytics |

## Content Items

This solution includes **4 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 3 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Critical Severity Incident](../content/morphisec-critical-severity-incident-4f1c9e6e-8b6b-4d2a-9f3e-123456789abc-ecbf5667.md) | High | Execution, DefenseEvasion | [`MorphisecAlerts_CL`](../tables/morphisecalerts-cl.md) |
| [Device Alert Surge](../content/morphisec-device-alert-surge-5c8e1f2e-9d6b-4f4a-8f3e-123456789abc-7d970dee.md) | High | Execution, DefenseEvasion | [`MorphisecAlerts_CL`](../tables/morphisecalerts-cl.md) |
| [Process-Level Anomaly](../content/morphisec-process-level-anomaly-3fa85f64-5717-4562-b3fc-2c963f66afa6-0c57c06c.md) | Medium | Execution, DefenseEvasion | [`MorphisecAlerts_CL`](../tables/morphisecalerts-cl.md) |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Morphisec](../parsers/morphisec.md) | - | [`MorphisecAlerts_CL`](../tables/morphisecalerts-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                        |
|-------------|--------------------------------|-------------------------------------------------------------------------------------------|
| 3.2.0       | 04-10-2026                     | Added process, parent process, signature and user privilege columns to MorphisecAlerts_CL |
| 3.1.0       | 10-09-2025                     | Adding CCF connector                                                                      |
| 3.0.1       | 26-06-2024                     | Deprecating data connectors                                                               |
| 3.0.0       | 07-09-2023                     | Addition of new Morphisec AMA **Data Connector**                                          |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

