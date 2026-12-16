# Sophos XG Firewall Solution

*Solution: Sophos XG Firewall*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/sophos_logo.svg" alt="Sophos XG Firewall Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Security - Network |
| **Version** | 3.2.2 |
| **Author** | SophosXGFirewall |
| **First Published** | 2021-10-20 |
| **Last Updated** | 2026-10-29 |
| **Solution Folder** | [Sophos XG Firewall](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Sophos%20XG%20Firewall) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-sophosxgfirewall) · Popularity: 🟢 High (86%) |
| **Pre-requisites** | [Syslog](syslog.md) |

The [Sophos XG Firewall](https://www.sophos.com/products/next-gen-firewall) solution for Microsoft Sentinel enables you to ingest Sophos XG Firewall logs into Microsoft Sentinel.

 This solution is dependent on the Syslog solution containing the Syslog via AMA connector to collect the logs. The Syslog  solution will be installed as part of this solution installation. 

 **NOTE**: Microsoft recommends installation of Syslog via AMA Connector. Legacy connector uses the Log Analytics agent which were deprecated on **Aug 31, 2024.**. Using MMA and AMA on same machine can cause log duplication and extra ingestion cost [more details](https://learn.microsoft.com/en-us/azure/sentinel/ama-migrate).

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [Syslog](syslog.md) |

## Data Connectors

This solution has **1 discovered data connector(s)⚠️** (not in Solution definition):

- [[Deprecated] Sophos XG Firewall](../connectors/sophosxgfirewall.md) ⚠️

Connectors from dependency solutions:

- [Syslog via Legacy Agent](../connectors/syslog.md) *(dependency on [Syslog](syslog.md))*
- [Syslog via AMA](../connectors/syslogama.md) *(dependency on [Syslog](syslog.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`Syslog`](../tables/syslog.md) | [Syslog via AMA](../connectors/syslogama.md) (dependency), [Syslog via Legacy Agent](../connectors/syslog.md) (dependency), [[Deprecated] Sophos XG Firewall](../connectors/sophosxgfirewall.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |

## Content Items

This solution includes **7 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 2 |
| Custom Detection | 2 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Excessive Amount of Denied Connections from a Single Source](../content/sophos-xg-firewall-excessive-amount-of-denied-connections-from-a-single-source-3d645a88-2724-41a7-adea-db74c439cf79-2b4e4307.md) | Medium | Impact | [`Syslog`](../tables/syslog.md) |
| [Port Scan Detected](../content/sophos-xg-firewall-port-scan-detected-427e4c9e-8cf4-4094-a684-a2d060dbca38-b0e76aa0.md) | Medium | Discovery | [`Syslog`](../tables/syslog.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Excessive Amount of Denied Connections from a Single Source](../content/sophos-xg-firewall-excessive-amount-of-denied-connections-from-a-single-source-xdr-3d645a88-2724-41a7-adea-db74c439cf79-10809469.md) | 'This creates an incident in the event that a single source IP address generates a excessive amount ... | [`Syslog`](../tables/syslog.md) *(read)* |
| [Port Scan Detected](../content/sophos-xg-firewall-port-scan-detected-xdr-427e4c9e-8cf4-4094-a684-a2d060dbca38-4f9ea5b3.md) | 'This alert creates an incident when a source IP addresses attempt to communicate with a large amoun... | [`Syslog`](../tables/syslog.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SophosXGFirewall](../content/sophos-xg-firewall-sophosxgfirewall-c77fae3a.md) | - | [`Syslog`](../tables/syslog.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Sophos XG Firewall](../content/sophos-xg-firewall-sophos-xg-firewall-8bf8ddf8-307c-5612-aa62-201e9b606459-80cf2853.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SophosXGFirewall](../parsers/sophosxgfirewall.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                  |
|-------------|--------------------------------|-------------------------------------------------------------------------------------|
| 3.2.2       | 21-10-2026                     | Added Defender XDR **Custom Detections** for both **Analytic Rules** and a Defender XDR **Workbook** (Sentinel to XDR migration) |
| 3.0.2       | 05-10-2026                     | Fixed an issue related to the API version                                           |
| 3.0.1       | 09-12-2024                     | Removed Deprecated **Data Connector**                                               |
|             |                                | Updated SophosXGFirewall.json **Workbook** to fix missing fields                    |
| 3.0.0       | 01-08-2024                     | Update **Parser** as part of Syslog migration </br> Deprecating **Data Connectors** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

