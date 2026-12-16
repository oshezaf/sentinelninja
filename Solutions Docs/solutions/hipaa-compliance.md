# HIPAA Compliance

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="HIPAA Compliance Logo" width="75" height="75">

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
| **First Published** | 2025-10-08 |
| **Last Updated** | 2026-11-03 |
| **Solution Folder** | [HIPAA Compliance](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/HIPAA%20Compliance) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-hipaacompliance) · Popularity: ⚪ Very Low (0%) |

This Solution enables Microsoft Sentinel users to harness the power of their SIEM to assist in meeting HIPAA requirements. This Solution comes with pre-defined dashboards, visualizations, and reports, providing users with immediate insights in their HIPAA environment.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Tables Used

This solution queries **9 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AzureDiagnostics`](../tables/azurediagnostics.md) | Defender Workbook, Workbooks |
| [`DeviceFileEvents`](../tables/devicefileevents.md) | Defender Workbook, Workbooks |
| [`DeviceInfo`](../tables/deviceinfo.md) | Defender Workbook, Workbooks |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | Defender Workbook, Workbooks |
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) | Defender Workbook, Workbooks |
| [`Heartbeat`](../tables/heartbeat.md) | Defender Workbook, Workbooks |
| [`SecurityEvent`](../tables/securityevent.md) | Defender Workbook, Workbooks |
| [`SigninLogs`](../tables/signinlogs.md) | Defender Workbook, Workbooks |
| [`Syslog`](../tables/syslog.md) | Defender Workbook, Workbooks |

### Internal Tables

The following **4 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | Defender Workbook, Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | Defender Workbook, Workbooks |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | Defender Workbook, Workbooks |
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
| [HIPAACompliance](../content/hipaa-compliance-hipaacompliance-3850f8c8.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`DeviceFileEvents`](../tables/devicefileevents.md)<br>[`DeviceInfo`](../tables/deviceinfo.md)<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`DeviceProcessEvents`](../tables/deviceprocessevents.md)<br>[`Heartbeat`](../tables/heartbeat.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>[`Syslog`](../tables/syslog.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md)<br>[`Watchlist`](../tables/watchlist.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [HIPAA Compliance Workbook (Preview)](../content/hipaa-compliance-hipaa-compliance-workbook-preview-30cac020-0a57-5d5b-abeb-282bc1b66a9d-2108bec2.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>[`DeviceFileEvents`](../tables/devicefileevents.md) *(read)*<br>[`DeviceInfo`](../tables/deviceinfo.md) *(read)*<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md) *(read)*<br>[`DeviceProcessEvents`](../tables/deviceprocessevents.md) *(read)*<br>[`Heartbeat`](../tables/heartbeat.md) *(read)*<br>[`SecurityEvent`](../tables/securityevent.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)*<br>[`Syslog`](../tables/syslog.md) *(read)*<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`SecurityIncident`](../tables/securityincident.md) *(read)*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)*<br>[`Watchlist`](../tables/watchlist.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                               |
|-------------|--------------------------------|------------------------------------------------------------------|
|  3.2.2      |  02-11-2026                    | Added Defender XDR Workbook `HIPAACompliance.json` and repackaged to `3.2.2` |
|  3.0.0      |  22-10-2025                    | Initial Solution release 										  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

