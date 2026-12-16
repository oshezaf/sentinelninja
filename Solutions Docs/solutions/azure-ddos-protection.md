# Azure DDoS Protection solution for Sentinel

*Solution: Azure DDoS Protection*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/AzDDoS.svg" alt="Azure DDoS Protection Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Network,Cloud Provider |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-13 |
| **Last Updated** | 2026-10-27 |
| **Solution Folder** | [Azure DDoS Protection](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Azure%20DDoS%20Protection) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-azureddosprotection) · Popularity: ⚪ Very Low (0%) |

The [Azure DDoS Protection](https://docs.microsoft.com/azure/virtual-network/ddos-protection-overview) Solution for Microsoft Sentinel enables you to easily ingest Azure DDoS Protection Standard logs to Microsoft Sentinel. This enables you to view and analyze this data in your workbooks, query it to create custom alerts, and incorporate it to improve your investigation process, giving you more insight into your platform security.

 To enable automated response to threats detected, consider deploying the [Remediation-IP Playbook](https://github.com/Azure/Azure-Sentinel/tree/master/MasterPlaybooks/Remediation-IP). 

**Underlying Microsoft Technologies used:**

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs: 

 a. [Azure Monitor Resource Diagnostics](https://docs.microsoft.com/azure/azure-monitor/essentials/diagnostic-settings) 

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Azure DDoS Protection](../connectors/ddos.md) 🔶

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | [Azure DDoS Protection](../connectors/ddos.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **6 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 2 |
| Custom Detection | 2 |
| Workbooks | 1 |
| Defender Workbook | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [DDoS Attack IP Addresses - PPS Threshold](../content/azure-ddos-protection-ddos-attack-ip-addresses-pps-threshold-6e76fd9d-8104-41eb-bad3-26054a3ad5f0-19898f82.md) | Medium | Impact | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [DDoS Attack IP Addresses - Percent Threshold](../content/azure-ddos-protection-ddos-attack-ip-addresses-percent-threshold-402a42ad-f31c-48d1-8f80-0200846b7f25-45798bda.md) | Medium | Impact | [`AzureDiagnostics`](../tables/azurediagnostics.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [DDoS Attack IP Addresses - PPS Threshold](../content/azure-ddos-protection-ddos-attack-ip-addresses-pps-threshold-xdr-6e76fd9d-8104-41eb-bad3-26054a3ad5f0-8d7c967a.md) | Identifies IP addresses that generates maximal traffic rate over 10k PPS during DDoS attack mitigati... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [DDoS Attack IP Addresses - Percent Threshold](../content/azure-ddos-protection-ddos-attack-ip-addresses-percent-threshold-xdr-402a42ad-f31c-48d1-8f80-0200846b7f25-903a9f03.md) | Identifies IP addresses that generate over 5% of traffic during DDoS attack mitigation | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [AzDDoSStandardWorkbook](../content/azure-ddos-protection-azddosstandardworkbook-5256dfab.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Azure DDoS Protection Workbook](../content/azure-ddos-protection-azure-ddos-protection-workbook-84ac055c-4250-51b1-b4f6-1bb654d1add0-f8d186a9.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|---|---|---|
| 3.2.2 | 19-10-2026 | Added Defender XDR **Custom Detections** (`AttackSourcesPPSThreshold.yaml`, `AttackSourcesPercentThreshold.yaml`) and Defender XDR **Workbook** (`AzDDoSStandardWorkbook.json`) migrated to Advanced Hunting with preserved Azure Resource Graph queries and cross-surface `AzureDiagnostics` field resolution. |
| 2.0.4 | 15-05-2024 | Updated **Workbook** (`AzDDoSStandardWorkbook.json`) and **Solution** package metadata. |
| 2.0.3 | 01-02-2024 | Updated **Analytic Rules** and **Workbook** queries for Azure DDoS Protection. |
| 2.0.2 | 10-10-2023 | Updated **Data Connector** and **Workbook** definitions. |
| 2.0.1 | 15-06-2023 | Minor updates to **Analytic Rules** and **Workbook** template. |
| 2.0.0 | 13-05-2022 | Initial **Solution** release for Azure DDoS Protection with **Data Connector**, **Workbook**, and **Analytic Rules**. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

