# PCI DSS Compliance

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="PCI DSS Compliance Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Compliance |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-06-29 |
| **Last Updated** | 2026-11-06 |
| **Solution Folder** | [PCI DSS Compliance](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PCI%20DSS%20Compliance) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-pcidsscompliance) · Rating: ★★★★★ 5.0/5 (1 ratings) · Popularity: ⚪ Very Low (0%) |

This Solution enables Microsoft Sentinel users to harness the power of their SIEM to assist in meeting PCI-DSS 3.2.1 requirements. This Solution comes with pre-defined dashboards, visualizations, and reports, providing users with immediate insights in their PCI environment.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Tables Used

This solution queries **6 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AzureDiagnostics`](../tables/azurediagnostics.md) | Defender Workbook, Workbooks |
| [`AzureMetrics`](../tables/azuremetrics.md) | Defender Workbook, Workbooks |
| [`Event`](../tables/event.md) | Defender Workbook, Workbooks |
| [`Heartbeat`](../tables/heartbeat.md) | Defender Workbook, Workbooks |
| [`SecurityEvent`](../tables/securityevent.md) | Defender Workbook, Workbooks |
| [`Syslog`](../tables/syslog.md) | Defender Workbook, Workbooks |

### Internal Tables

The following **2 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`Anomalies`](../tables/anomalies.md) | Defender Workbook, Workbooks |
| [`Watchlist`](../tables/watchlist.md) | Defender Workbook, Workbooks |

## Content Items

This solution includes **2 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Workbooks | 1 |
| Defender Workbook | 1 |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [PCIDSSCompliance](../content/pci-dss-compliance-pcidsscompliance-b201eb3d.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`AzureMetrics`](../tables/azuremetrics.md)<br>[`Event`](../tables/event.md)<br>[`Heartbeat`](../tables/heartbeat.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`Syslog`](../tables/syslog.md)<br>*Internal use:*<br>[`Anomalies`](../tables/anomalies.md)<br>[`Watchlist`](../tables/watchlist.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [PCI DSS Compliance](../content/pci-dss-compliance-pci-dss-compliance-741b5044-a5e9-5460-b64c-697e2d9be3b0-bdc175fa.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>[`AzureMetrics`](../tables/azuremetrics.md) *(read)*<br>[`Event`](../tables/event.md) *(read)*<br>[`Heartbeat`](../tables/heartbeat.md) *(read)*<br>[`SecurityEvent`](../tables/securityevent.md) *(read)*<br>[`Syslog`](../tables/syslog.md) *(read)*<br>*Internal use:*<br>[`Anomalies`](../tables/anomalies.md) *(read)*<br>[`Watchlist`](../tables/watchlist.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 |
|-------------|--------------------------------|--------------------------------------------------------------------|
| 3.2.2       | 04-11-2026                     | Added Defender XDR **XDR Workbook** and updated **Workbook** query |
| 3.0.0       | 16-10-2024                     |   Updated solution to fix content issue and data type for **Workbook** issue                                        |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

