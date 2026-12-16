# Symantec ProxySG Solution

*Solution: SymantecProxySG*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/symantec_logo.svg" alt="SymantecProxySG Logo" width="75" height="75">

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
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2021-05-25 |
| **Last Updated** | 2026-11-04 |
| **Solution Folder** | [SymantecProxySG](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SymantecProxySG) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-symantec-proxysg) · Rating: ★☆☆☆☆ 1.0/5 (1 ratings) · Popularity: 🟡 Low (24%) |
| **Pre-requisites** | [Syslog](syslog.md) |

The [Symantec ProxySG](https://www.broadcom.com/products/cyber-security/network/web-protection#our-swg-solution) solution for Microsoft Sentinel enables you to ingest Symantec ProxySG’s network proxy traffic logs into Microsoft Sentinel.

This solution is dependent on the Syslog solution containing the Syslog via AMA connector to collect the logs. The Syslog  solution will be installed as part of this solution installation. 

 **NOTE**: Microsoft recommends installation of Syslog via AMA Connector. Legacy connector uses the Log Analytics agent which were deprecated on **Aug 31, 2024.** Using MMA and AMA on same machine can cause log duplication and extra ingestion cost [more details](https://learn.microsoft.com/en-us/azure/sentinel/ama-migrate).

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

- [[Deprecated] Symantec ProxySG](../connectors/symantecproxysg.md) ⚠️

Connectors from dependency solutions:

- [Syslog via Legacy Agent](../connectors/syslog.md) *(dependency on [Syslog](syslog.md))*
- [Syslog via AMA](../connectors/syslogama.md) *(dependency on [Syslog](syslog.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`Syslog`](../tables/syslog.md) | [Syslog via AMA](../connectors/syslogama.md) (dependency), [Syslog via Legacy Agent](../connectors/syslog.md) (dependency), [[Deprecated] Symantec ProxySG](../connectors/symantecproxysg.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |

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
| [Excessive Denied Proxy Traffic](../content/symantecproxysg-excessive-denied-proxy-traffic-7a58b253-0ef2-4248-b4e5-c350f15a8346-3c74e5a4.md) | Low | DefenseEvasion, CommandAndControl | [`Syslog`](../tables/syslog.md) |
| [User Accessed Suspicious URL Categories](../content/symantecproxysg-user-accessed-suspicious-url-categories-fb0f4a93-d8ad-4b54-9931-85bdb7550f90-b9a254cd.md) | Medium | InitialAccess, CommandAndControl | [`Syslog`](../tables/syslog.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Excessive Denied Proxy Traffic](../content/symantecproxysg-excessive-denied-proxy-traffic-xdr-7a58b253-0ef2-4248-b4e5-c350f15a8346-093e0960.md) | 'This alert creates an incident when a client generates an excessive amounts of denied proxy traffic... | [`Syslog`](../tables/syslog.md) *(read)* |
| [User Accessed Suspicious URL Categories](../content/symantecproxysg-user-accessed-suspicious-url-categories-xdr-fb0f4a93-d8ad-4b54-9931-85bdb7550f90-4396e314.md) | 'Creates an incident in the event the requested URL accessed by the user has been identified as Susp... | [`Syslog`](../tables/syslog.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Symantec ProxySG](../content/symantecproxysg-symantec-proxysg-1ff88d72.md) | Gain insight into Symantec ProxySG by analyzing, collecting and correlating proxy data. This workbook provides visibility into ProxySG Access logs | [`Syslog`](../tables/syslog.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Symantec ProxySG](../content/symantecproxysg-symantec-proxysg-0e0046b1-1422-53be-9088-f166cea640c0-7fe10488.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SymantecProxySG](../parsers/symantecproxysg.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.2.2       | 28-10-2026                     | Added Defender XDR custom detections and **XDR Workbooks**, and updated **Analytic Rules** connector schema |
| 3.0.3       | 20-01-2025                     | Removed Custom Entity mappings from **Analytic rules**          |
| 3.0.2       | 24-12-2024                     |Removed Deprecated **Data Connector**        |
| 3.0.1       | 01-08-2024                     |Update **Parser** as part of Syslog migration                         |
|             |                                |Deprecating data connectors                                           |
| 3.0.0       | 06-11-2023                     | Modified the **Data Connector** with improved onboarding instructions and Optimized the **Parser** to process the logs with improved performance |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

