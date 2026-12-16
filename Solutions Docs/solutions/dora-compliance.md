# DORA Compliance

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="DORA Compliance Logo" width="75" height="75">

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
| **Last Updated** | 2026-11-10 |
| **Solution Folder** | [DORA Compliance](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/DORA%20Compliance) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-doracompliance) · Popularity: ⚪ Very Low (0%) |

This Solution enables Microsoft Sentinel users to harness the power of their SIEM to assist in meeting DORA requirements. This Solution comes with pre-defined dashboards, visualizations, and reports, providing users with immediate insights in their DORA environment.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Tables Used

This solution queries **4 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`DeviceFileEvents`](../tables/devicefileevents.md) | Defender Workbook, Workbooks |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | Defender Workbook, Workbooks |
| [`Event`](../tables/event.md) | Defender Workbook, Workbooks |
| [`Heartbeat`](../tables/heartbeat.md) | Defender Workbook, Workbooks |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | Defender Workbook, Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | Defender Workbook, Workbooks |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | Defender Workbook, Workbooks |

## Content Items

This solution includes **2 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Workbooks | 1 |
| Defender Workbook | 1 |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [DORACompliance](../content/dora-compliance-doracompliance-21bcc12f.md) | - | [`DeviceFileEvents`](../tables/devicefileevents.md)<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`Event`](../tables/event.md)<br>[`Heartbeat`](../tables/heartbeat.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [DORA Compliance Workbook (Preview)](../content/dora-compliance-dora-compliance-workbook-preview-ee40cbe9-c36a-5a73-80a2-5dadefae5d03-93d521be.md) | - | [`DeviceFileEvents`](../tables/devicefileevents.md) *(read)*<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md) *(read)*<br>[`Event`](../tables/event.md) *(read)*<br>[`Heartbeat`](../tables/heartbeat.md) *(read)*<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`SecurityIncident`](../tables/securityincident.md) *(read)*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                               |
|-------------|--------------------------------|------------------------------------------------------------------|
|  3.2.2      |  04-11-2026                    | Added Defender XDR **Workbook** (`DORACompliance.json`).         |
|  3.0.0      |  16-12-2025                    | Initial Solution release 										  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

