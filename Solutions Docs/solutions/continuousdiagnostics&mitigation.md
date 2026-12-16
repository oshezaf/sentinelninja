# Continuous Diagnostics& Mitigation

*Solution: ContinuousDiagnostics&Mitigation*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="ContinuousDiagnostics&Mitigation Logo" width="75" height="75">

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
| **First Published** | 2022-08-24 |
| **Last Updated** | 2026-10-28 |
| **Solution Folder** | [ContinuousDiagnostics&Mitigation](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ContinuousDiagnostics%26Mitigation) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-continuousdiagnostics) · Popularity: ⚪ Very Low (0%) |

This solution enables Compliance Teams, Architects, SecOps Analysts, and Consultants to gain situational awareness for cloud workload security posture. This solution is designed to augment staffing through automation, visibility, assessment, monitoring and remediation. This solution includes (1) Workbook for build/design/reporting, (1) Analytics rule for monitoring and (1) Hunting query for assessment. 

 The Cybersecurity and Infrastructure Security Agency (CISA) Continuous Diagnostics and Mitigation (CDM) Program is a dynamic approach to fortifying the cybersecurity of government networks and systems. The CDM Program provides cybersecurity tools, integration services, and dashboards to participating agencies to help them improve their respective security postures by delivering better visibility and awareness of their networks and defending against cyber adversaries.For more information, see [Continuous Diagnostics and Mitigation (CDM)](https://www.cisa.gov/cdm).

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Tables Used

This solution queries **30 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | Defender Workbook, Workbooks |
| [`AWSVPCFlow`](../tables/awsvpcflow.md) | Defender Workbook, Workbooks |
| [`AuditLogs`](../tables/auditlogs.md) | Defender Workbook, Workbooks |
| [`AzureActivity`](../tables/azureactivity.md) | Defender Workbook, Workbooks |
| [`AzureDevOpsAuditing_CL`](../tables/azuredevopsauditing-cl.md) | Defender Workbook, Workbooks |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) | Defender Workbook, Workbooks |
| [`CarbonBlack_Alerts_CL`](../tables/carbonblack-alerts-cl.md) | Defender Workbook, Workbooks |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | Defender Workbook, Workbooks |
| [`ConfigurationData`](../tables/configurationdata.md) | Defender Workbook, Workbooks |
| [`DeviceEvents`](../tables/deviceevents.md) | Defender Workbook, Workbooks |
| [`DeviceFileEvents`](../tables/devicefileevents.md) | Defender Workbook, Workbooks |
| [`DeviceLogonEvents`](../tables/devicelogonevents.md) | Defender Workbook, Workbooks |
| [`DnsEvents`](../tables/dnsevents.md) | Defender Workbook, Workbooks |
| [`Dynamics365Activity`](../tables/dynamics365activity.md) | Defender Workbook, Workbooks |
| [`GCP_IAM_CL`](../tables/gcp-iam-cl.md) | Defender Workbook, Workbooks |
| [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) | Defender Workbook, Workbooks |
| [`InformationProtectionLogs_CL`](../tables/informationprotectionlogs-cl.md) | Defender Workbook, Workbooks |
| [`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) | Defender Workbook, Workbooks |
| [`OfficeActivity`](../tables/officeactivity.md) | Defender Workbook, Workbooks |
| [`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) | Defender Workbook, Workbooks |
| [`SecurityBaseline`](../tables/securitybaseline.md) | Defender Workbook, Workbooks |
| [`SecurityEvent`](../tables/securityevent.md) | Defender Workbook, Workbooks |
| [`SecurityNestedRecommendation`](../tables/securitynestedrecommendation.md) | Defender Workbook, Workbooks |
| [`SecurityRecommendation`](../tables/securityrecommendation.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`SigninLogs`](../tables/signinlogs.md) | Defender Workbook, Workbooks |
| [`StorageBlobLogs`](../tables/storagebloblogs.md) | Defender Workbook, Workbooks |
| [`Syslog`](../tables/syslog.md) | Defender Workbook, Workbooks |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) | Defender Workbook, Workbooks |
| [`W3CIISLog`](../tables/w3ciislog.md) | Defender Workbook, Workbooks |
| [`WindowsFirewall`](../tables/windowsfirewall.md) | Defender Workbook, Workbooks |

### Internal Tables

The following **5 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`AlertEvidence`](../tables/alertevidence.md) | Defender Workbook, Workbooks |
| [`BehaviorAnalytics`](../tables/behavioranalytics.md) | Defender Workbook, Workbooks |
| [`IdentityInfo`](../tables/identityinfo.md) | Defender Workbook, Workbooks |
| [`SecurityAlert`](../tables/securityalert.md) | Defender Workbook, Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | Defender Workbook, Workbooks |

## Content Items

This solution includes **5 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 1 |
| Custom Detection | 1 |
| Hunting Queries | 1 |
| Workbooks | 1 |
| Defender Workbook | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [CDM_ContinuousDiagnostics&Mitigation_PostureChanged](../content/continuousdiagnostics&mitigation-cdm-continuousdiagnostics&mitigation-posturechanged-fd950af9-d9db-4879-a60a-7267cc041beb-ff19a723.md) | Medium | Discovery | [`SecurityRecommendation`](../tables/securityrecommendation.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [CDM_ContinuousDiagnostics&Mitigation_PostureChanged](../content/continuousdiagnostics&mitigation-cdm-continuousdiagnostics&mitigation-posturechanged-xdr-fd950af9-d9db-4879-a60a-7267cc041beb-de2d5ab9.md) | This alert is designed to monitor Azure policies aligned with the Continuous Diagnostics & Mitigatio... | [`SecurityRecommendation`](../tables/securityrecommendation.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [CDM_ContinuousDiagnostics&Mitigation_Posture](../content/continuousdiagnostics&mitigation-cdm-continuousdiagnostics&mitigation-posture-e15944a8-4172-4208-a928-631e01920d9c-8130a499.md) | Discovery | [`SecurityRecommendation`](../tables/securityrecommendation.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) | - | [`AWSCloudTrail`](../tables/awscloudtrail.md)<br>[`AWSVPCFlow`](../tables/awsvpcflow.md)<br>[`AuditLogs`](../tables/auditlogs.md)<br>[`AzureActivity`](../tables/azureactivity.md)<br>[`AzureDevOpsAuditing_CL`](../tables/azuredevopsauditing-cl.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`CarbonBlack_Alerts_CL`](../tables/carbonblack-alerts-cl.md)<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`ConfigurationData`](../tables/configurationdata.md)<br>[`DeviceEvents`](../tables/deviceevents.md)<br>[`DeviceFileEvents`](../tables/devicefileevents.md)<br>[`DeviceLogonEvents`](../tables/devicelogonevents.md)<br>[`DnsEvents`](../tables/dnsevents.md)<br>[`Dynamics365Activity`](../tables/dynamics365activity.md)<br>[`GCP_IAM_CL`](../tables/gcp-iam-cl.md)<br>[`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`InformationProtectionLogs_CL`](../tables/informationprotectionlogs-cl.md)<br>[`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md)<br>[`OfficeActivity`](../tables/officeactivity.md)<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md)<br>[`SecurityBaseline`](../tables/securitybaseline.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`SecurityNestedRecommendation`](../tables/securitynestedrecommendation.md)<br>[`SecurityRecommendation`](../tables/securityrecommendation.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>[`StorageBlobLogs`](../tables/storagebloblogs.md)<br>[`Syslog`](../tables/syslog.md)<br>[`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md)<br>[`W3CIISLog`](../tables/w3ciislog.md)<br>[`WindowsFirewall`](../tables/windowsfirewall.md)<br>*Internal use:*<br>[`AlertEvidence`](../tables/alertevidence.md)<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md)<br>[`IdentityInfo`](../tables/identityinfo.md)<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) | - | [`AWSCloudTrail`](../tables/awscloudtrail.md) *(read)*<br>[`AWSVPCFlow`](../tables/awsvpcflow.md) *(read)*<br>[`AuditLogs`](../tables/auditlogs.md) *(read)*<br>[`AzureActivity`](../tables/azureactivity.md) *(read)*<br>[`AzureDevOpsAuditing_CL`](../tables/azuredevopsauditing-cl.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>[`CarbonBlack_Alerts_CL`](../tables/carbonblack-alerts-cl.md) *(read)*<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)*<br>[`ConfigurationData`](../tables/configurationdata.md) *(read)*<br>[`DeviceEvents`](../tables/deviceevents.md) *(read)*<br>[`DeviceFileEvents`](../tables/devicefileevents.md) *(read)*<br>[`DeviceLogonEvents`](../tables/devicelogonevents.md) *(read)*<br>[`DnsEvents`](../tables/dnsevents.md) *(read)*<br>[`Dynamics365Activity`](../tables/dynamics365activity.md) *(read)*<br>[`GCP_IAM_CL`](../tables/gcp-iam-cl.md) *(read)*<br>[`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`InformationProtectionLogs_CL`](../tables/informationprotectionlogs-cl.md) *(read)*<br>[`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) *(read)*<br>[`OfficeActivity`](../tables/officeactivity.md) *(read)*<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) *(read)*<br>[`SecurityBaseline`](../tables/securitybaseline.md) *(read)*<br>[`SecurityEvent`](../tables/securityevent.md) *(read)*<br>[`SecurityNestedRecommendation`](../tables/securitynestedrecommendation.md) *(read)*<br>[`SecurityRecommendation`](../tables/securityrecommendation.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)*<br>[`StorageBlobLogs`](../tables/storagebloblogs.md) *(read)*<br>[`Syslog`](../tables/syslog.md) *(read)*<br>[`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) *(read)*<br>[`W3CIISLog`](../tables/w3ciislog.md) *(read)*<br>[`WindowsFirewall`](../tables/windowsfirewall.md) *(read)*<br>*Internal use:*<br>[`AlertEvidence`](../tables/alertevidence.md) *(read)*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md) *(read)*<br>[`IdentityInfo`](../tables/identityinfo.md) *(read)*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`SecurityIncident`](../tables/securityincident.md) *(read)* |

## Additional Documentation

> 📄 *Source: [ContinuousDiagnostics&Mitigation/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ContinuousDiagnostics%26Mitigation/README.md)*

# Overview
---
## Microsoft Sentinel: Continuous Diagnostics & Mitigation (CDM) Solution
This Solution enables Compliance Teams, Architects, SecOps Analysts, and Consultants to gain situational awareness for cloud workload security posture. This solution is designed to augment staffing through automation, visibility, assessment, monitoring and remediation. This solution includes (1) Workbook for build/design/reporting, (1) Analytics rule for monitoring and (1) Hunting query for assessment. "The Cybersecurity and Infrastructure Security Agency (CISA) Continuous Diagnostics and Mitigation (CDM) Program is a dynamic approach to fortifying the cybersecurity of government networks and systems. The CDM Program provides cybersecurity tools, integration services, and dashboards to participating agencies to help them improve their respective security postures by delivering better visibility and awareness of their 
networks and defending against cyber adversaries." For more information, see 💡[Continuous Diagnostics and Mitigation (CDM)](https://www.cisa.gov/cdm).

## Try on Portal
You can deploy the solution by clicking on the buttons below:

<a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FContinuousDiagnostics&Mitigation%2FPackage%2FmainTemplate.json" target="_blank"><img src="https://aka.ms/deploytoazurebutton"/></a>
<a href="https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FContinuousDiagnostics&Mitigation%2FPackage%2FmainTemplate.json" target="_blank"><img src="https://aka.ms/deploytoazuregovbutton"/></a>

![Workbook Overview](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ContinuousDiagnostics&Mitigation/Workbooks/Images/ContinuousDiagnostics&MitigationBlack.png?raw=true)

## Getting Started
This Solution enables Compliance Teams, Architects, SecOps Analysts, and Consultants to gain situational awareness for cloud workload security posture. This solution is designed to augment staffing through automation, visibility, assessment, monitoring and remediation. This Solution demonstrates best practice guidance, but Microsoft does not guarantee nor imply compliance. All CDM requirements, validations, and controls are governed by the 💡[Cybersecurity & Infrastructure Security Agency](https://www.cisa.gov/cdm). This solution provides visibility and situational awareness for security capabilities delivered with Microsoft technologies in predominantly cloud-based environments. Customer experience will vary by user and some panels may require additional configurations for operation. Recommendations do not imply coverage of respective controls as they are often one of several courses of action for approaching requirements which is unique to each customer.<br>


*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                            |
|-------------|--------------------------------|-----------------------------------------------------------------------------------------------|
| 3.2.2       | 25-10-2026                     | Added Defender XDR Custom Detection and Defender Workbook for Continuous Diagnostics & Mitigation (CDM) |
| 3.0.2       | 29-09-2025                     |	Updated the broken metrics in the workbook                  |
| 3.0.1       | 29-01-2024                     |	Updated the solution to fix Analytic Rules deployment issue |
| 3.0.0       | 09-11-2023                     |	Changes for rebranding from Azure Active Directory Identity Protection to Microsoft Entra ID Protection |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

