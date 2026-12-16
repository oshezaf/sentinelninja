# DPDP Compliance

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="DPDP Compliance Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Compliance |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2026-01-26 |
| **Last Updated** | 2026-11-04 |
| **Solution Folder** | [DPDP Compliance](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/DPDP%20Compliance) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-dpdp-compliance) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Microsoft Defender XDR](microsoft-defender-xdr.md), [Microsoft Purview](microsoft-purview.md), [Microsoft Purview Information Protection](microsoft-purview-information-protection.md), [Azure SQL Database solution for sentinel](azure-sql-database-solution-for-sentinel.md), [Microsoft 365](microsoft-365.md), [Microsoft Entra ID](microsoft-entra-id.md) |

This workbook helps you track, visualize and monitor DPDP (Digital Personal Data Protection) related requirements across your enterprise. It consolidates data from Defender XDR, Microsoft Purview, Azure SQL Databases, Microsoft 365, UEBA and Entra ID solution.

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **5 other solution(s)**:

| Solution |
|:---------|
| [Microsoft 365](microsoft-365.md) |
| [Microsoft Defender XDR](microsoft-defender-xdr.md) |
| [Microsoft Entra ID](microsoft-entra-id.md) |
| [Microsoft Purview](microsoft-purview.md) |
| [Microsoft Purview Information Protection](microsoft-purview-information-protection.md) |

## Data Connectors

**This solution does not include its own data connectors** but uses connectors from dependency solutions:

- [Microsoft Entra ID](../connectors/azureactivedirectory.md) *(dependency on [Microsoft Entra ID](microsoft-entra-id.md))*
- [Microsoft Purview](../connectors/microsoftazurepurview.md) *(dependency on [Microsoft Purview](microsoft-purview.md))*
- [Microsoft Purview Information Protection](../connectors/microsoftpurviewinformationprotection.md) *(dependency on [Microsoft Purview Information Protection](microsoft-purview-information-protection.md))*
- [Microsoft Defender XDR](../connectors/microsoftthreatprotection.md) *(dependency on [Microsoft Defender XDR](microsoft-defender-xdr.md))*
- [Microsoft 365 (formerly, Office 365)](../connectors/office365.md) *(dependency on [Microsoft 365](microsoft-365.md))*

## Tables Used

This solution queries **13 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) | Defender Workbook, Workbooks |
| [`AADUserRiskEvents`](../tables/aaduserriskevents.md) | Defender Workbook, Workbooks |
| [`ASimWebSessionLogs`](../tables/asimwebsessionlogs.md) | Defender Workbook |
| [`AuditLogs`](../tables/auditlogs.md) | Defender Workbook, Workbooks |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) | Defender Workbook, Workbooks |
| [`LAQueryLogs`](../tables/laquerylogs.md) | Defender Workbook, Workbooks |
| [`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) | Defender Workbook, Workbooks |
| [`OfficeActivity`](../tables/officeactivity.md) | Defender Workbook, Workbooks |
| [`Operation`](../tables/operation.md) | Workbooks |
| [`PurviewDataSensitivityLogs`](../tables/purviewdatasensitivitylogs.md) | Defender Workbook, Workbooks |
| [`SecurityEvent`](../tables/securityevent.md) | Defender Workbook, Workbooks |
| [`SigninLogs`](../tables/signinlogs.md) | Defender Workbook, Workbooks |
| [`Syslog`](../tables/syslog.md) | Defender Workbook, Workbooks |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`BehaviorAnalytics`](../tables/behavioranalytics.md) | Defender Workbook, Workbooks |
| [`SecurityAlert`](../tables/securityalert.md) | Defender Workbook, Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | Defender Workbook, Workbooks |

## Content Items

This solution includes **2 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Workbooks | 1 |
| Defender Workbook | 1 |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) | - | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`AADUserRiskEvents`](../tables/aaduserriskevents.md)<br>[`AuditLogs`](../tables/auditlogs.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`LAQueryLogs`](../tables/laquerylogs.md)<br>[`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md)<br>[`OfficeActivity`](../tables/officeactivity.md)<br>[`Operation`](../tables/operation.md)<br>[`PurviewDataSensitivityLogs`](../tables/purviewdatasensitivitylogs.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>[`Syslog`](../tables/syslog.md)<br>*Internal use:*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md)<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) | - | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) *(read)*<br>[`AADUserRiskEvents`](../tables/aaduserriskevents.md) *(read)*<br>[`ASimWebSessionLogs`](../tables/asimwebsessionlogs.md) *(read)*<br>[`AuditLogs`](../tables/auditlogs.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>[`LAQueryLogs`](../tables/laquerylogs.md) *(read)*<br>[`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) *(read)*<br>[`OfficeActivity`](../tables/officeactivity.md) *(read)*<br>[`PurviewDataSensitivityLogs`](../tables/purviewdatasensitivitylogs.md) *(read)*<br>[`SecurityEvent`](../tables/securityevent.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)*<br>[`Syslog`](../tables/syslog.md) *(read)*<br>*Internal use:*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md) *(read)*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`SecurityIncident`](../tables/securityincident.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 								 |
|-------------|--------------------------------|-----------------------------------------------------------------------------------------------------|
| 3.2.2       | 01-11-2026                     | Migrated 1 Workbook (`DPDPCompliance.json`) to Defender XDR (`XDR Workbooks/DPDPCompliance.json`) and repackaged solution to v3.2.2. |
| 3.0.0       | 26-01-2026                     | Initial Solution Release						     |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

