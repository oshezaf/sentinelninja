# Maturity Model For Event Log Management M2131

*Solution: MaturityModelForEventLogManagementM2131*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="MaturityModelForEventLogManagementM2131 Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Compliance,Security - Automation (SOAR) |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2021-12-05 |
| **Last Updated** | 2026-10-26 |
| **Solution Folder** | [MaturityModelForEventLogManagementM2131](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/MaturityModelForEventLogManagementM2131) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-maturitymodelforeventlogma) · Popularity: ⚪ Very Low (0%) |

This solution is designed to enable Cloud Architects, Security Engineers, and Governance Risk Compliance Professionals to increase visibility before, during, and after a cybersecurity incident. The solution includes (1) workbook, (1) XDR workbook, (4) hunting queries, (8) analytics rules, (8) XDR detections, and (3) playbooks providing a comprehensive approach to design, build, monitoring, and response in logging architectures. Information from logs on information systems1 (for both on-premises systems and connections hosted by third parties, such as cloud services providers (CSPs) is invaluable in the detection, investigation, and remediation of cyber threats. Executive Order 14028, Improving the Nation's Cybersecurity, directs decisive action to improve the Federal Government’s investigative and remediation capabilities. This memorandum was developed in accordance with and addresses the requirements in section 8 of the Executive Order for logging, log retention, and log management, with a focus on ensuring centralized access and visibility for the highest-level enterprise security operations center (SOC) of each agency. In addition, this memorandum establishes requirements for agencies3 to increase the sharing of such information, as needed and appropriate, to accelerate incident response efforts and to enable more effective defense of Federal information and executive branch departments and agencies. For more information, see (💡[Improving the Federal Government’s Investigative and Remediation Capabilities Related to Cybersecurity Incidents (M-21-31)](https://www.whitehouse.gov/wp-content/uploads/2021/08/M-21-31-Improving-the-Federal-Governments-Investigative-and-Remediation-Capabilities-Related-to-Cybersecurity-Incidents.pdf)).

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Tables Used

This solution queries **47 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AADManagedIdentitySignInLogs`](../tables/aadmanagedidentitysigninlogs.md) | Defender Workbook, Workbooks |
| [`AADServicePrincipalSignInLogs`](../tables/aadserviceprincipalsigninlogs.md) | Defender Workbook, Workbooks |
| [`ASimDnsActivityLogs`](../tables/asimdnsactivitylogs.md) | Defender Workbook |
| [`ASimNetworkSessionLogs`](../tables/asimnetworksessionlogs.md) | Defender Workbook |
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | Defender Workbook, Workbooks |
| [`AWSGuardDuty`](../tables/awsguardduty.md) | Defender Workbook, Workbooks |
| [`AWSVPCFlow`](../tables/awsvpcflow.md) | Defender Workbook, Workbooks |
| [`AppRequests`](../tables/apprequests.md) | Defender Workbook |
| [`AuditLogs`](../tables/auditlogs.md) | Defender Workbook, Workbooks |
| [`AzureActivity`](../tables/azureactivity.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) | Defender Workbook, Workbooks |
| [`CarbonBlack_Alerts_CL`](../tables/carbonblack-alerts-cl.md) | Defender Workbook, Workbooks |
| [`CloudAppEvents`](../tables/cloudappevents.md) | Defender Workbook, Workbooks |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | Defender Workbook, Workbooks |
| [`ConfigurationChange`](../tables/configurationchange.md) | Defender Workbook, Workbooks |
| [`ConfigurationData`](../tables/configurationdata.md) | Defender Workbook, Workbooks |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | Defender Workbook, Workbooks |
| [`DeviceNetworkInfo`](../tables/devicenetworkinfo.md) | Defender Workbook, Workbooks |
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) | Defender Workbook, Workbooks |
| [`DnsEvents`](../tables/dnsevents.md) | Defender Workbook, Workbooks |
| [`Dynamics365Activity`](../tables/dynamics365activity.md) | Defender Workbook, Workbooks |
| [`EmailEvents`](../tables/emailevents.md) | Defender Workbook, Workbooks |
| [`Event`](../tables/event.md) | Custom Detection |
| [`GCP_IAM_CL`](../tables/gcp-iam-cl.md) | Defender Workbook, Workbooks |
| [`Heartbeat`](../tables/heartbeat.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`InformationProtectionLogs_CL`](../tables/informationprotectionlogs-cl.md) | Defender Workbook, Workbooks |
| [`InsightsMetrics`](../tables/insightsmetrics.md) | Defender Workbook, Workbooks |
| [`IntuneAuditLogs`](../tables/intuneauditlogs.md) | Defender Workbook, Workbooks |
| [`IntuneDevices`](../tables/intunedevices.md) | Defender Workbook, Workbooks |
| [`IntuneOperationalLogs`](../tables/intuneoperationallogs.md) | Defender Workbook, Workbooks |
| [`KubeEvents_CL`](../tables/kubeevents-cl.md) | Defender Workbook, Workbooks |
| [`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) | Defender Workbook, Workbooks |
| [`OfficeActivity`](../tables/officeactivity.md) | Defender Workbook, Workbooks |
| [`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) | Defender Workbook, Workbooks |
| [`SecurityEvent`](../tables/securityevent.md) | Defender Workbook, Workbooks |
| [`SecurityRecommendation`](../tables/securityrecommendation.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md) | Defender Workbook, Workbooks |
| [`SigninLogs`](../tables/signinlogs.md) | Defender Workbook, Workbooks |
| [`StorageBlobLogs`](../tables/storagebloblogs.md) | Defender Workbook, Workbooks |
| [`StorageFileLogs`](../tables/storagefilelogs.md) | Defender Workbook, Workbooks |
| [`Syslog`](../tables/syslog.md) | Defender Workbook, Workbooks |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) | Defender Workbook, Workbooks |
| [`Update`](../tables/update.md) | Defender Workbook, Workbooks |
| [`Usage`](../tables/usage.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`VMComputer`](../tables/vmcomputer.md) | Defender Workbook, Workbooks |
| [`VMProcess`](../tables/vmprocess.md) | Defender Workbook, Workbooks |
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

This solution includes **25 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 8 |
| Custom Detection | 8 |
| Hunting Queries | 4 |
| Playbooks | 3 |
| Workbooks | 1 |
| Defender Workbook | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [M2131_AssetStoppedLogging](../content/maturitymodelforeventlogmanagementm2131-m2131-assetstoppedlogging-4be5b645-1d08-49e4-b58d-07294ff19223-416aad3a.md) | Medium | Discovery | [`Heartbeat`](../tables/heartbeat.md) |
| [M2131_DataConnectorAddedChangedRemoved](../content/maturitymodelforeventlogmanagementm2131-m2131-dataconnectoraddedchangedremoved-eeb11b6b-e626-4228-b74d-3e730dca8999-c8fea928.md) | Medium | Discovery | [`AzureActivity`](../tables/azureactivity.md) |
| [M2131_EventLogManagementPostureChanged_EL0](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el0-1f8fcca5-47ed-409d-a8fa-d49ef821feaf-6de8bcbb.md) | Medium | Discovery | [`SecurityRecommendation`](../tables/securityrecommendation.md) |
| [M2131_EventLogManagementPostureChanged_EL1](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el1-036ce0a8-a1ff-4731-a078-02b3207fa4f3-889efbd3.md) | Medium | Discovery | [`SecurityRecommendation`](../tables/securityrecommendation.md) |
| [M2131_EventLogManagementPostureChanged_EL2](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el2-e1bb07c4-066b-4069-9b8e-f5275c592b6d-cf655906.md) | Medium | Discovery | [`SecurityRecommendation`](../tables/securityrecommendation.md) |
| [M2131_EventLogManagementPostureChanged_EL3](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el3-672bfd77-4542-4ef1-acf9-e006dcd70c51-555b450e.md) | Medium | Discovery | [`SecurityRecommendation`](../tables/securityrecommendation.md) |
| [M2131_LogRetentionLessThan1Year](../content/maturitymodelforeventlogmanagementm2131-m2131-logretentionlessthan1year-8178a514-1270-4e31-a1d9-aaafeb40122f-78766cd3.md) | Medium | Discovery | [`SecurityRecommendation`](../tables/securityrecommendation.md) |
| [M2131_RecommendedDatatableUnhealthy](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatableunhealthy-c61b167a-59ae-42af-bc98-36c78c5acb5c-492ca648.md) | Medium | Discovery | [`Usage`](../tables/usage.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [M2131_AssetStoppedLogging](../content/maturitymodelforeventlogmanagementm2131-m2131-assetstoppedlogging-xdr-4be5b645-1d08-49e4-b58d-07294ff19223-74b359e3.md) | 'This alert is designed to monitor assets within the Maturity Model for Event Log Management (M-21-3... | [`Heartbeat`](../tables/heartbeat.md) *(read)* |
| [M2131_DataConnectorAddedChangedRemoved](../content/maturitymodelforeventlogmanagementm2131-m2131-dataconnectoraddedchangedremoved-xdr-eeb11b6b-e626-4228-b74d-3e730dca8999-d8ab5783.md) | 'This alert is designed to monitor data connector configurations. This alert is triggered when a dat... | [`AzureActivity`](../tables/azureactivity.md) *(read)* |
| [M2131_EventLogManagementPostureChanged_EL0](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el0-xdr-1f8fcca5-47ed-409d-a8fa-d49ef821feaf-4e96f536.md) | 'This alert is designed to monitor Azure policies aligned with the Maturity Model for Event Log Mana... | [`Event`](../tables/event.md) *(read)*<br>[`SecurityRecommendation`](../tables/securityrecommendation.md) *(read)* |
| [M2131_EventLogManagementPostureChanged_EL1](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el1-xdr-036ce0a8-a1ff-4731-a078-02b3207fa4f3-e5167e65.md) | 'This alert is designed to monitor Azure policies aligned with the Maturity Model for Event Log Mana... | [`Event`](../tables/event.md) *(read)*<br>[`SecurityRecommendation`](../tables/securityrecommendation.md) *(read)* |
| [M2131_EventLogManagementPostureChanged_EL2](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el2-xdr-e1bb07c4-066b-4069-9b8e-f5275c592b6d-aa39d9cd.md) | 'This alert is designed to monitor Azure policies aligned with the Maturity Model for Event Log Mana... | [`Event`](../tables/event.md) *(read)*<br>[`SecurityRecommendation`](../tables/securityrecommendation.md) *(read)* |
| [M2131_EventLogManagementPostureChanged_EL3](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el3-xdr-672bfd77-4542-4ef1-acf9-e006dcd70c51-c6b69e52.md) | 'This alert is designed to monitor Azure policies aligned with the Maturity Model for Event Log Mana... | [`Event`](../tables/event.md) *(read)*<br>[`SecurityRecommendation`](../tables/securityrecommendation.md) *(read)* |
| [M2131_LogRetentionLessThan1Year](../content/maturitymodelforeventlogmanagementm2131-m2131-logretentionlessthan1year-xdr-8178a514-1270-4e31-a1d9-aaafeb40122f-dc719d2d.md) | 'This alert is designed to monitor log retention within the Maturity Model for Event Log Management ... | [`SecurityRecommendation`](../tables/securityrecommendation.md) *(read)* |
| [M2131_RecommendedDatatableUnhealthy](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatableunhealthy-xdr-c61b167a-59ae-42af-bc98-36c78c5acb5c-5c3b258e.md) | 'This alert is designed to monitor recommended data tables aligned to the Maturity Model for Event L... | [`Usage`](../tables/usage.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [M2131_RecommendedDatatableNotLogged_EL0](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatablenotlogged-el0-b3e0bfd4-52d2-4684-9514-716035cdbff2-0b7d3adf.md) | Discovery | [`Usage`](../tables/usage.md) |
| [M2131_RecommendedDatatableNotLogged_EL1](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatablenotlogged-el1-f9e0ae98-6828-4d5a-b596-7c4586bb14f6-b18b3bbb.md) | Discovery | [`Usage`](../tables/usage.md) |
| [M2131_RecommendedDatatableNotLogged_EL2](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatablenotlogged-el2-76326a24-1223-4066-88a3-3826e3768932-869d983c.md) | Discovery | [`Usage`](../tables/usage.md) |
| [M2131_RecommendedDatatableNotLogged_EL3](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatablenotlogged-el3-8b415f2d-44c1-4edb-8ca6-ddf7d2d28b20-0cceb968.md) | Discovery | [`Usage`](../tables/usage.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) | - | [`AADManagedIdentitySignInLogs`](../tables/aadmanagedidentitysigninlogs.md)<br>[`AADServicePrincipalSignInLogs`](../tables/aadserviceprincipalsigninlogs.md)<br>[`AWSCloudTrail`](../tables/awscloudtrail.md)<br>[`AWSGuardDuty`](../tables/awsguardduty.md)<br>[`AWSVPCFlow`](../tables/awsvpcflow.md)<br>[`AuditLogs`](../tables/auditlogs.md)<br>[`AzureActivity`](../tables/azureactivity.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`CarbonBlack_Alerts_CL`](../tables/carbonblack-alerts-cl.md)<br>[`CloudAppEvents`](../tables/cloudappevents.md)<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`ConfigurationChange`](../tables/configurationchange.md)<br>[`ConfigurationData`](../tables/configurationdata.md)<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`DeviceNetworkInfo`](../tables/devicenetworkinfo.md)<br>[`DeviceProcessEvents`](../tables/deviceprocessevents.md)<br>[`DnsEvents`](../tables/dnsevents.md)<br>[`Dynamics365Activity`](../tables/dynamics365activity.md)<br>[`EmailEvents`](../tables/emailevents.md)<br>[`GCP_IAM_CL`](../tables/gcp-iam-cl.md)<br>[`Heartbeat`](../tables/heartbeat.md)<br>[`InformationProtectionLogs_CL`](../tables/informationprotectionlogs-cl.md)<br>[`InsightsMetrics`](../tables/insightsmetrics.md)<br>[`IntuneAuditLogs`](../tables/intuneauditlogs.md)<br>[`IntuneDevices`](../tables/intunedevices.md)<br>[`IntuneOperationalLogs`](../tables/intuneoperationallogs.md)<br>[`KubeEvents_CL`](../tables/kubeevents-cl.md)<br>[`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md)<br>[`OfficeActivity`](../tables/officeactivity.md)<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`SecurityRecommendation`](../tables/securityrecommendation.md)<br>[`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>[`StorageBlobLogs`](../tables/storagebloblogs.md)<br>[`StorageFileLogs`](../tables/storagefilelogs.md)<br>[`Syslog`](../tables/syslog.md)<br>[`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md)<br>[`Update`](../tables/update.md)<br>[`Usage`](../tables/usage.md)<br>[`VMComputer`](../tables/vmcomputer.md)<br>[`VMProcess`](../tables/vmprocess.md)<br>[`WindowsFirewall`](../tables/windowsfirewall.md)<br>*Internal use:*<br>[`AlertEvidence`](../tables/alertevidence.md)<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md)<br>[`IdentityInfo`](../tables/identityinfo.md)<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) | - | [`AADManagedIdentitySignInLogs`](../tables/aadmanagedidentitysigninlogs.md) *(read)*<br>[`AADServicePrincipalSignInLogs`](../tables/aadserviceprincipalsigninlogs.md) *(read)*<br>[`ASimDnsActivityLogs`](../tables/asimdnsactivitylogs.md) *(read)*<br>[`ASimNetworkSessionLogs`](../tables/asimnetworksessionlogs.md) *(read)*<br>[`AWSCloudTrail`](../tables/awscloudtrail.md) *(read)*<br>[`AWSGuardDuty`](../tables/awsguardduty.md) *(read)*<br>[`AWSVPCFlow`](../tables/awsvpcflow.md) *(read)*<br>[`AppRequests`](../tables/apprequests.md) *(read)*<br>[`AuditLogs`](../tables/auditlogs.md) *(read)*<br>[`AzureActivity`](../tables/azureactivity.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>[`CarbonBlack_Alerts_CL`](../tables/carbonblack-alerts-cl.md) *(read)*<br>[`CloudAppEvents`](../tables/cloudappevents.md) *(read)*<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)*<br>[`ConfigurationChange`](../tables/configurationchange.md) *(read)*<br>[`ConfigurationData`](../tables/configurationdata.md) *(read)*<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md) *(read)*<br>[`DeviceNetworkInfo`](../tables/devicenetworkinfo.md) *(read)*<br>[`DeviceProcessEvents`](../tables/deviceprocessevents.md) *(read)*<br>[`DnsEvents`](../tables/dnsevents.md) *(read)*<br>[`Dynamics365Activity`](../tables/dynamics365activity.md) *(read)*<br>[`EmailEvents`](../tables/emailevents.md) *(read)*<br>[`GCP_IAM_CL`](../tables/gcp-iam-cl.md) *(read)*<br>[`Heartbeat`](../tables/heartbeat.md) *(read)*<br>[`InformationProtectionLogs_CL`](../tables/informationprotectionlogs-cl.md) *(read)*<br>[`InsightsMetrics`](../tables/insightsmetrics.md) *(read)*<br>[`IntuneAuditLogs`](../tables/intuneauditlogs.md) *(read)*<br>[`IntuneDevices`](../tables/intunedevices.md) *(read)*<br>[`IntuneOperationalLogs`](../tables/intuneoperationallogs.md) *(read)*<br>[`KubeEvents_CL`](../tables/kubeevents-cl.md) *(read)*<br>[`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) *(read)*<br>[`OfficeActivity`](../tables/officeactivity.md) *(read)*<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) *(read)*<br>[`SecurityEvent`](../tables/securityevent.md) *(read)*<br>[`SecurityRecommendation`](../tables/securityrecommendation.md) *(read)*<br>[`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)*<br>[`StorageBlobLogs`](../tables/storagebloblogs.md) *(read)*<br>[`StorageFileLogs`](../tables/storagefilelogs.md) *(read)*<br>[`Syslog`](../tables/syslog.md) *(read)*<br>[`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) *(read)*<br>[`Update`](../tables/update.md) *(read)*<br>[`Usage`](../tables/usage.md) *(read)*<br>[`VMComputer`](../tables/vmcomputer.md) *(read)*<br>[`VMProcess`](../tables/vmprocess.md) *(read)*<br>[`WindowsFirewall`](../tables/windowsfirewall.md) *(read)*<br>*Internal use:*<br>[`AlertEvidence`](../tables/alertevidence.md) *(read)*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md) *(read)*<br>[`IdentityInfo`](../tables/identityinfo.md) *(read)*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`SecurityIncident`](../tables/securityincident.md) *(read)* |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Create Jira Issue](../content/maturitymodelforeventlogmanagementm2131-create-jira-issue-02d48e74.md) | This playbook will open a Jira Issue when a new incident is opened in Microsoft Sentinel. | - |
| [Create-AzureDevOpsTask](../content/maturitymodelforeventlogmanagementm2131-create-azuredevopstask-410499f4.md) | This playbook will create the Azure DevOps task filled with the Microsoft Sentinel incident details. | - |
| [Notify-LogManagementTeam](../content/maturitymodelforeventlogmanagementm2131-notify-logmanagementteam-5e7b07e3.md) | This Security Orchestration, Automation, & Response (SOAR) capability is designed for configuration ... | - |

## Additional Documentation

> 📄 *Source: [MaturityModelForEventLogManagementM2131/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/MaturityModelForEventLogManagementM2131/README.md)*

# Overview
---
## Microsoft Sentinel: Maturity Model for Event Log Management (M-21-31) Solution
This solution is designed to enable Cloud Architects, Security Engineers, and Governance Risk Compliance Professionals to increase visibility before, during, and after a cybersecurity incident. The solution includes (1) workbook, (4) hunting queries, (8) analytics rules, and (3) playbooks providing a comprehensive approach to design, build, monitoring, and response in logging architectures. Information from logs on information systems1 (for both on-premises systems and connections hosted by third parties, such as cloud services providers (CSPs) is invaluable in the detection, investigation, and remediation of cyber threats. "Executive Order 14028, Improving the Nation's Cybersecurity, directs decisive action to improve the Federal Government’s investigative and remediation capabilities. This memorandum was developed in accordance with and addresses the requirements in section 8 of the Executive Order for logging, log retention, and log management, with a focus on ensuring centralized access and visibility for the highest-level enterprise security operations center (SOC) of each agency. In addition, this memorandum establishes requirements for agencies3 to increase the sharing of such information, as needed and appropriate, to accelerate incident response efforts and to enable more effective defense of Federal information and executive branch departments and agencies." For more information, see 💡[Improving the Federal Government’s Investigative and Remediation Capabilities Related to Cybersecurity Incidents (M-21-31)](https://www.whitehouse.gov/wp-content/uploads/2021/08/M-21-31-Improving-the-Federal-Governments-Investigative-and-Remediation-Capabilities-Related-to-Cybersecurity-Incidents.pdf).

## Try on Portal
You can deploy the solution by clicking on the buttons below:

<a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FMaturityModelForEventLogManagementM2131%2FPackage%2FmainTemplate.json" target="_blank"><img src="https://aka.ms/deploytoazurebutton"/></a>
<a href="https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FMaturityModelForEventLogManagementM2131%2FPackage%2FmainTemplate.json" target="_blank"><img src="https://aka.ms/deploytoazuregovbutton"/></a>

![Workbook Overview](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/MaturityModelForEventLogManagementM2131/Workbooks/Images/MaturityModelForEventLogManagement_M2131Black.png?raw=true)

## Getting Started

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**    |
|-------------|--------------------------------|-----------------------|
| 3.2.2       | 22-10-2026                     | Added Defender XDR Custom Detections and Defender Workbook for Maturity Model for Event Log Management (M-21-31) |
| 3.0.3       | 26-09-2025                     | Updated the broken metrics in the workbook                      |
| 3.0.2       | 31-01-2024                     | Updated the solution to fix Analytic Rules deployment issue     |
| 3.0.1       | 09-11-2023                     | Changes for rebranding from Azure Active Directory Identity Protection to Microsoft Entra ID Protection    |
| 3.0.0       | 20-07-2023                     | Updated **Workbook** template to remove unused variables.      |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

