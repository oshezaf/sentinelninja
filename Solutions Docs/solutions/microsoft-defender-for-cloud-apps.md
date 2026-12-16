# Microsoft Defender for Cloud Apps solution for Sentinel

*Solution: Microsoft Defender for Cloud Apps*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Microsoft Defender for Cloud Apps Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Cloud Security |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-02 |
| **Last Updated** | 2026-10-28 |
| **Solution Folder** | [Microsoft Defender for Cloud Apps](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Microsoft%20Defender%20for%20Cloud%20Apps) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-microsoftdefendercloudapps) · Popularity: 🔵 Medium (75%) |

The [Microsoft Defender for Cloud Apps](https://docs.microsoft.com/defender-cloud-apps/) solution for Microsoft Sentinel enables you to ingest security alerts and discovery logs from the Defender for Cloud Apps platform, providing visibility into threats in your cloud app environment, including coverage for shadow IT, impossible travel, ransomware, and data exfiltration use cases.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Microsoft Defender for Cloud Apps](../connectors/microsoftcloudappsecurity.md)

## Tables Used

This solution uses **3 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`McasShadowItReporting`](../tables/mcasshadowitreporting.md) | [Microsoft Defender for Cloud Apps](../connectors/microsoftcloudappsecurity.md) | Defender Workbook, Workbooks |
| [`StorageBlobLogs`](../tables/storagebloblogs.md) | - | Analytics, Custom Detection |
| [`StorageFileLogs`](../tables/storagefilelogs.md) | - | Analytics, Custom Detection |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AlertEvidence`](../tables/alertevidence.md) | - | Custom Detection |
| [`AlertInfo`](../tables/alertinfo.md) | - | Defender Workbook |
| [`SecurityAlert`](../tables/securityalert.md) | - | Analytics, Workbooks |

## Content Items

This solution includes **4 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 1 |
| Custom Detection | 1 |
| Workbooks | 1 |
| Defender Workbook | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Linked Malicious Storage Artifacts](../content/microsoft-defender-for-cloud-apps-linked-malicious-storage-artifacts-b9e3b9f8-a406-4151-9891-e5ff1ddd8c1d-6de5b72c.md) | Medium | CommandAndControl, Exfiltration | [`StorageBlobLogs`](../tables/storagebloblogs.md)<br>[`StorageFileLogs`](../tables/storagefilelogs.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Linked Malicious Storage Artifacts](../content/microsoft-defender-for-cloud-apps-linked-malicious-storage-artifacts-xdr-b9e3b9f8-a406-4151-9891-e5ff1ddd8c1d-e45f5a72.md) | 'This query identifies the additional files uploaded by the same IP address which triggered a malwar... | [`StorageBlobLogs`](../tables/storagebloblogs.md) *(read)*<br>[`StorageFileLogs`](../tables/storagefilelogs.md) *(read)*<br>*Internal use:*<br>[`AlertEvidence`](../tables/alertevidence.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [MicrosoftCloudAppSecurity](../content/microsoft-defender-for-cloud-apps-microsoftcloudappsecurity-0234df86.md) | - | [`McasShadowItReporting`](../tables/mcasshadowitreporting.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Microsoft Cloud App Security - discovery logs](../content/microsoft-defender-for-cloud-apps-microsoft-cloud-app-security-discovery-logs-1627240b-1542-5b7b-8dd3-1b77b712b5f5-6c822a01.md) | - | [`McasShadowItReporting`](../tables/mcasshadowitreporting.md) *(read)*<br>*Internal use:*<br>[`AlertInfo`](../tables/alertinfo.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                     |
|-------------|--------------------------------|----------------------------------------|
| 3.2.2       | 25-10-2026                     | Added Defender XDR **Custom Detections** and **XDR Workbooks** for Microsoft Defender for Cloud Apps migration, and repackaged the V3.1 solution. |
| 3.0.0       | 07-04-2025                     | Updated ConnectivityCriteria Type in **Data Connector**.				   |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

