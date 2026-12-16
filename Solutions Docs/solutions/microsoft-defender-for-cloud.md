# Microsoft Defender for Cloud solution for Sentinel

*Solution: Microsoft Defender for Cloud*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Microsoft Defender for Cloud Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-17 |
| **Last Updated** | 2026-10-16 |
| **Solution Folder** | [Microsoft Defender for Cloud](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Microsoft%20Defender%20for%20Cloud) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-microsoftdefenderforcloud) · Rating: ★★☆☆☆ 1.9/5 (7 ratings) · Popularity: 🟢 High (88%) |

The [Microsoft Defender for Cloud](https://docs.microsoft.com/azure/defender-for-cloud/) solution for Microsoft Sentinel allows you to ingest Security alerts reported in Microsoft Defender for Cloud on assessing your hybrid cloud workload's security posture. 

**Underlying Microsoft Technologies used:**

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs: 

 a. [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api)

**Additional Information**

📖 **Setup Guide:** [Microsoft Defender for Cloud connector](https://learn.microsoft.com/azure/sentinel/connect-defender-for-cloud) - Connect Defender for Cloud alerts to Microsoft Sentinel

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **2 data connector(s)**:

- [Subscription-based Microsoft Defender for Cloud (Legacy)](../connectors/azuresecuritycenter.md)
- [Tenant-based Microsoft Defender for Cloud](../connectors/microsoftdefenderforcloudtenantbased.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CoreAzureBackup`](../tables/coreazurebackup.md) | - | Analytics, Custom Detection |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AlertEvidence`](../tables/alertevidence.md) | - | Defender Workbook |
| [`AlertInfo`](../tables/alertinfo.md) | - | Defender Workbook |
| [`SecurityAlert`](../tables/securityalert.md) | - | Analytics, Custom Detection |

## Content Items

This solution includes **5 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Defender Workbook | 3 |
| Analytic Rules | 1 |
| Custom Detection | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Detect CoreBackUp Deletion Activity from related Security Alerts](../content/microsoft-defender-for-cloud-detect-corebackup-deletion-activity-from-related-security-alerts-011c84d8-85f0-4370-b864-24c13455aa94-595b66d7.md) | Medium | Impact | [`CoreAzureBackup`](../tables/coreazurebackup.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Detect CoreBackUp Deletion Activity from related Security Alerts](../content/microsoft-defender-for-cloud-detect-corebackup-deletion-activity-from-related-security-alerts-xdr-011c84d8-85f0-4370-b864-24c13455aa94-a71c10c3.md) | 'The query identifies any efforts by an attacker to delete backup containers, while also searching f... | [`CoreAzureBackup`](../tables/coreazurebackup.md) *(read)*<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)* |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Azure Arc Connected Servers - Multicloud and Hybrid Inventory](../content/microsoft-defender-for-cloud-azure-arc-connected-servers-multicloud-and-hybrid-inventory-9d38c35c-baf0-5bcb-b19e-026a692504b1-17920c3a.md) | - | - |
| [Defender CSPM Posture and Attack Path Analysis](../content/microsoft-defender-for-cloud-defender-cspm-posture-and-attack-path-analysis-a1f655b3-a398-58d5-85c1-efb334e02adc-b4b6c0ed.md) | - | - |
| [Log4j Vulnerability Investigation](../content/microsoft-defender-for-cloud-log4j-vulnerability-investigation-75227e84-ede4-5ec9-8fef-019b27905590-79b0a718.md) | - | *Internal use:*<br>[`AlertEvidence`](../tables/alertevidence.md) *(read)*<br>[`AlertInfo`](../tables/alertinfo.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                              |
|-------------|-------------------------------|-------------------------------------------------|
| 3.2.2 | 09-12-2026 | Added 3 **Defender Native Workbooks** (`ArcMulticloudInventory.json`, `DefenderCSPM.json`, `Log4jVulnerability.json`) under `XDR Workbooks/` and updated the solution package to 3.2.2. |
| 3.2.1 | 15-10-2026 | Added 1 disabled **Defender XDR Custom Detection** (`CoreBackupDeletionwithSecurityAlert.yaml`) alongside the existing Sentinel **Analytic Rule** and updated the solution package to 3.2.1. |
| 3.0.3       |	06-12-2025	                  |Moved MicrosoftDefenderForCloudTenantBased's **Data Connector** from public preview to Global Availability | 
| 3.0.2       |	15-04-2024	                  |Updated **Data Connector** MicrosoftDefenderForCloudTenantBased's kind as GenericUI | 
| 3.0.1       | 03-04-2024                    |Corrected the standard tier in **Data Connector** and Updated MicrosoftDefenderForCloudTenantBased.json to support FFX  |
| 3.0.0       | 08-11-2023                    |New **Data Connector** included		        |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

