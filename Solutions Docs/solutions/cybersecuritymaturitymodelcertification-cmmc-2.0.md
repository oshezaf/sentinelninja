# Cybersecurity Maturity Model Certification (CMMC) 2.0

*Solution: CybersecurityMaturityModelCertification(CMMC)2.0*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Workbooks/Images/Logos/Azure_Sentinel.svg" alt="CybersecurityMaturityModelCertification(CMMC)2.0 Logo" width="75" height="75">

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
| **First Published** | 2022-01-06 |
| **Last Updated** | 2026-11-02 |
| **Solution Folder** | [CybersecurityMaturityModelCertification(CMMC)2.0](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CybersecurityMaturityModelCertification%28CMMC%292.0) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-cmmcv2) · Popularity: ⚪ Very Low (0%) |

The Microsoft Sentinel Cybersecurity Maturity Model Certification (CMMC) 2.0 solution provides a mechanism for viewing log queries aligned to CMMC 2.0 requirements across the Microsoft portfolio. This solution enables governance and compliance teams to design, build, monitor, and respond to CMMC 2.0 requirements across 25+ Microsoft products. While only Microsoft Sentinel is required to get started, the solution is enhanced with numerous Microsoft offerings. This solution enables Security Architects, Engineers, SecOps Analysts, Managers, and IT Pros to gain situational awareness visibility for the security posture of cloud workloads. There are also recommendations for selecting, designing, deploying, and configuring Microsoft offerings for alignment with respective security best practice.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Tables Used

This solution queries **14 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AuditLogs`](../tables/auditlogs.md) | Defender Workbook, Workbooks |
| [`AzureActivity`](../tables/azureactivity.md) | Defender Workbook, Workbooks |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) | Defender Workbook, Workbooks |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | Defender Workbook, Workbooks |
| [`DeviceEvents`](../tables/deviceevents.md) | Defender Workbook, Workbooks |
| [`DeviceFileEvents`](../tables/devicefileevents.md) | Defender Workbook, Workbooks |
| [`DeviceRegistryEvents`](../tables/deviceregistryevents.md) | Defender Workbook, Workbooks |
| [`DeviceTvmSecureConfigurationAssessment`](../tables/devicetvmsecureconfigurationassessment.md) | Defender Workbook, Workbooks |
| [`Event`](../tables/event.md) | Defender Workbook, Workbooks |
| [`OfficeActivity`](../tables/officeactivity.md) | Defender Workbook, Workbooks |
| [`SecurityEvent`](../tables/securityevent.md) | Defender Workbook, Workbooks |
| [`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md) | Analytics, Custom Detection |
| [`SigninLogs`](../tables/signinlogs.md) | Defender Workbook, Workbooks |
| [`Syslog`](../tables/syslog.md) | Defender Workbook, Workbooks |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`IdentityInfo`](../tables/identityinfo.md) | Defender Workbook, Workbooks |
| [`SecurityAlert`](../tables/securityalert.md) | Defender Workbook, Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | Defender Workbook, Workbooks |

## Content Items

This solution includes **9 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 3 |
| Analytic Rules | 2 |
| Custom Detection | 2 |
| Workbooks | 1 |
| Defender Workbook | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [CMMC 2.0 Level 1 (Foundational) Readiness Posture](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cmmc-2.0-level-1-foundational-readiness-posture-fb127436-e5c4-4e31-85a8-d3507128dd09-3a67e6df.md) | Medium | Discovery | [`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md) |
| [CMMC 2.0 Level 2 (Advanced) Readiness Posture](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cmmc-2.0-level-2-advanced-readiness-posture-7bfe573b-3069-4e81-98fe-9a4cffbcbc24-0a9527c7.md) | Medium | Discovery | [`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [CMMC 2.0 Level 1 (Foundational) Readiness Posture](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cmmc-2.0-level-1-foundational-readiness-posture-xdr-fb127436-e5c4-4e31-85a8-d3507128dd09-94650e13.md) | 'CMMC 2.0 Level 1 (Foundational) assessments have deviated from configured threshold baselines. This... | [`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md) *(read)* |
| [CMMC 2.0 Level 2 (Advanced) Readiness Posture](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cmmc-2.0-level-2-advanced-readiness-posture-xdr-7bfe573b-3069-4e81-98fe-9a4cffbcbc24-311cb35b.md) | 'CMMC 2.0 Level 2 (Advanced) assessments have deviated from configured threshold baselines. This ale... | [`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) | - | [`AuditLogs`](../tables/auditlogs.md)<br>[`AzureActivity`](../tables/azureactivity.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`DeviceEvents`](../tables/deviceevents.md)<br>[`DeviceFileEvents`](../tables/devicefileevents.md)<br>[`DeviceRegistryEvents`](../tables/deviceregistryevents.md)<br>[`DeviceTvmSecureConfigurationAssessment`](../tables/devicetvmsecureconfigurationassessment.md)<br>[`Event`](../tables/event.md)<br>[`OfficeActivity`](../tables/officeactivity.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>[`Syslog`](../tables/syslog.md)<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md)<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) | - | [`AuditLogs`](../tables/auditlogs.md) *(read)*<br>[`AzureActivity`](../tables/azureactivity.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)*<br>[`DeviceEvents`](../tables/deviceevents.md) *(read)*<br>[`DeviceFileEvents`](../tables/devicefileevents.md) *(read)*<br>[`DeviceRegistryEvents`](../tables/deviceregistryevents.md) *(read)*<br>[`DeviceTvmSecureConfigurationAssessment`](../tables/devicetvmsecureconfigurationassessment.md) *(read)*<br>[`Event`](../tables/event.md) *(read)*<br>[`OfficeActivity`](../tables/officeactivity.md) *(read)*<br>[`SecurityEvent`](../tables/securityevent.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)*<br>[`Syslog`](../tables/syslog.md) *(read)*<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md) *(read)*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`SecurityIncident`](../tables/securityincident.md) *(read)* |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Create Jira Issue](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-create-jira-issue-7e686c2d.md) | This playbook will open a Jira Issue when a new incident is opened in Microsoft Sentinel. | - |
| [Create-AzureDevOpsTask](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-create-azuredevopstask-4301bcc7.md) | This playbook will create the Azure DevOps task filled with the Microsoft Sentinel incident details. | - |
| [Notify_GovernanceComplianceTeam](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-notify-governancecomplianceteam-16ba9fc1.md) | This playbook will create the Azure DevOps task filled with the Microsoft Sentinel incident details. | - |

## Additional Documentation

> 📄 *Source: [CybersecurityMaturityModelCertification(CMMC)2.0/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CybersecurityMaturityModelCertification%28CMMC%292.0/README.md)*

# Overview
---
Welcome to the Microsoft Sentinel: Cybersecurity Maturity Model Certification (CMMC) 2.0 Solution. This solution enables Compliance Teams, Architects, SecOps Analysts, and Consultants to gain situational awareness for cloud workload security posture. This solution is designed to augment staffing through automation, visibility, assessment, monitoring and remediation. This solution includes (1) Workbook for build/design/assessment/reporting, (2) Analytics rules for monitoring and (3) Playbooks for response/remediation. CMMC 2.0 model consists of maturity processes and cybersecurity best practices from multiple cybersecurity standards, frameworks, and other references, as well as inputs from the Defense Industrial Base (DIB) and Department of Defense (DoD stakeholders. "CMMC 2.0 is the next iteration of the Department's CMMC cybersecurity model. It streamlines requirements to three levels of cybersecurity - Foundational, Advanced and Expert - and aligns the requirements at each level with well-known and widely accepted NIST cybersecurity standards." For more information, see💡[CMMC 2.0](https://www.acq.osd.mil/cmmc/index.html)

## Try on Portal
You can deploy the solution by clicking on the buttons below:

<a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FCybersecurityMaturityModelCertification(CMMC)2.0%2FPackage%2FmainTemplate.json" target="_blank"><img src="https://aka.ms/deploytoazurebutton"/></a>
<a href="https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FCybersecurityMaturityModelCertification(CMMC)2.0%2FPackage%2FmainTemplate.json" target="_blank"><img src="https://aka.ms/deploytoazuregovernbutton"/></a>

![Workbook Overview](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CybersecurityMaturityModelCertification(CMMC)2.0/Workbooks/Images/CybersecurityMaturityModelCertification(CMMC)Workbook.png?raw=true)

## [Recommended Microsoft Sentinel Roles](https://docs.microsoft.com/azure/sentinel/roles) / [Recommended Microsoft Defender for Cloud Roles](https://docs.microsoft.com/azure/defender-for-cloud/permissions#roles-and-allowed-actions)
| <strong> Roles </strong> | <strong> Rights </strong> | 
|:--|:--|
|Security Reader | View Workbooks, Analytics, Hunting, Security Recommendations |
|Security Contributor| Deploy/Modify Workbooks, Analytics, Hunting Queries, Apply Security Recommendations |
|Owner| Assign Regulatory Compliance Initiatives|

## Prerequisites

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                         	|
|-------------|--------------------------------|----------------------------------------------------------------|
| 3.2.2       | 28-10-2026                     | Added 2 Defender XDR Custom Detections and 1 Defender XDR Workbook (`CybersecurityMaturityModelCertification_CMMCV2`). Updated **Analytic Rules** metadata and entity mappings. |
| 3.1.1       | 13-01-2026                     | Updated non-functional links from Workbook. |
| 3.1.0       | 09-09-2025                     | Removed the network map from the **Workbook**            |
| 3.0.0       | 29-01-2024                     | Updated the solution to fix **Analytic Rules** deployment issue|

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

