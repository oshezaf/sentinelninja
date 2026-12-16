# SOC Handbook solution for Microsoft Sentinel

*Solution: SOC Handbook*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="SOC Handbook Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Community |
| **Support Tier** | Community |
| **Support Link** | [https://github.com/Azure/Azure-Sentinel/issues](https://github.com/Azure/Azure-Sentinel/issues) |
| **Categories** | Security - Others |
| **Version** | 3.2.3 |
| **Author** | Community |
| **First Published** | 2022-11-30 |
| **Last Updated** | 2026-12-11 |
| **Solution Folder** | [SOC Handbook](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SOC%20Handbook) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoftsentinelcommunity.azure-sentinel-solution-sochandbook) · Rating: ★★★★★ 5.0/5 (1 ratings) · Popularity: ⚪ Very Low (2%) |

The SOC Handbook solution for Microsoft Sentinel provides a collection of resources that enable and empower SOC Analysts to get better visibility and understanding of point-in-time security posture of organizational resources.

 All content packaged in this solution is built and supported by the Microsoft Sentinel community. For any support, please create an [issue](https://github.com/Azure/Azure-Sentinel/issues) on the Microsoft Sentinel GitHub repository.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Tables Used

This solution queries **27 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | Workbooks |
| [`AuditLogs`](../tables/auditlogs.md) | Workbooks |
| [`AzureActivity`](../tables/azureactivity.md) | Workbooks |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) | Defender Workbook |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | Workbooks |
| [`DeviceEvents`](../tables/deviceevents.md) | Defender Workbook, Workbooks |
| [`DeviceLogonEvents`](../tables/devicelogonevents.md) | Workbooks |
| [`DnsEvents`](../tables/dnsevents.md) | Workbooks |
| [`Heartbeat`](../tables/heartbeat.md) | Workbooks |
| [`HuntingBookmark`](../tables/huntingbookmark.md) | Workbooks |
| [`OfficeActivity`](../tables/officeactivity.md) | Workbooks |
| [`Operation`](../tables/operation.md) | Workbooks |
| [`Perf`](../tables/perf.md) | Workbooks |
| [`ProtectionStatus`](../tables/protectionstatus.md) | Workbooks |
| [`SecurityBaseline`](../tables/securitybaseline.md) | Workbooks |
| [`SecurityBaselineSummary`](../tables/securitybaselinesummary.md) | Workbooks |
| [`SecurityEvent`](../tables/securityevent.md) | Workbooks |
| [`SigninLogs`](../tables/signinlogs.md) | Workbooks |
| [`Syslog`](../tables/syslog.md) | Workbooks |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) | Defender Workbook, Workbooks |
| [`Update`](../tables/update.md) | Workbooks |
| [`UpdateSummary`](../tables/updatesummary.md) | Workbooks |
| [`Usage`](../tables/usage.md) | Defender Workbook, Workbooks |
| [`VMConnection`](../tables/vmconnection.md) | Workbooks |
| [`W3CIISLog`](../tables/w3ciislog.md) | Workbooks |
| [`WindowsFirewall`](../tables/windowsfirewall.md) | Workbooks |
| [`WireData`](../tables/wiredata.md) | Workbooks |

### Internal Tables

The following **6 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`AlertInfo`](../tables/alertinfo.md) | Defender Workbook |
| [`Anomalies`](../tables/anomalies.md) | Defender Workbook, Workbooks |
| [`BehaviorAnalytics`](../tables/behavioranalytics.md) | Workbooks |
| [`IdentityInfo`](../tables/identityinfo.md) | Workbooks |
| [`SecurityAlert`](../tables/securityalert.md) | Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | Workbooks |

## Content Items

This solution includes **20 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Workbooks | 13 |
| Defender Workbook | 7 |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [AnalyticsEfficiency](../content/soc-handbook-analyticsefficiency-ba1ee629.md) | - | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |
| [AnomaliesVisulization](../content/soc-handbook-anomaliesvisulization-20c279b8.md) | A workbook that provides contextual information to a user for better insight on Anomalies and their impact. The workbook will help with investigation of anom... | *Internal use:*<br>[`Anomalies`](../tables/anomalies.md)<br>[`SecurityIncident`](../tables/securityincident.md) |
| [AnomalyData](../content/soc-handbook-anomalydata-44d72d0f.md) | A workbook providing details, related Incident, and related Hunting Workbook for a specific Anomaly. | [`HuntingBookmark`](../tables/huntingbookmark.md)<br>*Internal use:*<br>[`Anomalies`](../tables/anomalies.md)<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |
| [AttackSurfaceReduction](../content/soc-handbook-attacksurfacereduction-52743d4b.md) | - | [`DeviceEvents`](../tables/deviceevents.md) |
| [AzureSentinelCost](../content/soc-handbook-azuresentinelcost-81caaf3b.md) | - | [`Heartbeat`](../tables/heartbeat.md)<br>[`Usage`](../tables/usage.md) |
| [AzureSentinelSecurityAlerts](../content/soc-handbook-azuresentinelsecurityalerts-8f5f1c6c.md) | Security Alerts dashboard for alerts in your Microsoft Sentinel environment. | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |
| [IncidentOverview](../content/soc-handbook-incidentoverview-c120b199.md) | - | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |
| [IntsightsIOCWorkbook](../content/soc-handbook-intsightsiocworkbook-5df8c818.md) | - | [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) | - | [`AWSCloudTrail`](../tables/awscloudtrail.md)<br>[`AuditLogs`](../tables/auditlogs.md)<br>[`AzureActivity`](../tables/azureactivity.md)<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`DeviceLogonEvents`](../tables/devicelogonevents.md)<br>[`DnsEvents`](../tables/dnsevents.md)<br>[`HuntingBookmark`](../tables/huntingbookmark.md)<br>[`OfficeActivity`](../tables/officeactivity.md)<br>[`Operation`](../tables/operation.md)<br>[`ProtectionStatus`](../tables/protectionstatus.md)<br>[`SecurityBaseline`](../tables/securitybaseline.md)<br>[`SecurityBaselineSummary`](../tables/securitybaselinesummary.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>[`Syslog`](../tables/syslog.md)<br>[`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md)<br>[`Update`](../tables/update.md)<br>[`UpdateSummary`](../tables/updatesummary.md)<br>[`Usage`](../tables/usage.md)<br>*Internal use:*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md)<br>[`IdentityInfo`](../tables/identityinfo.md)<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |
| [MITREAttack](../content/soc-handbook-mitreattack-3fb92d64.md) | - | [`Usage`](../tables/usage.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |
| [Security Status](../content/soc-handbook-security-status-c3d0e33b.md) | This workbook gives an overview of Security Settings for VMs and Azure Arc. | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`DnsEvents`](../tables/dnsevents.md)<br>[`Perf`](../tables/perf.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`Syslog`](../tables/syslog.md)<br>[`VMConnection`](../tables/vmconnection.md)<br>[`W3CIISLog`](../tables/w3ciislog.md)<br>[`WindowsFirewall`](../tables/windowsfirewall.md)<br>[`WireData`](../tables/wiredata.md) |
| [SecurityOperationsEfficiency](../content/soc-handbook-securityoperationsefficiency-d083776e.md) | - | *Internal use:*<br>[`SecurityIncident`](../tables/securityincident.md) |
| [SentinelCentral](../content/soc-handbook-sentinelcentral-27b23efc.md) | - | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [AnomaliesVisulization](../content/soc-handbook-anomaliesvisulization-3fd46ee4-5c63-5663-8854-640a0ccd17ed-1994ad69.md) | - | *Internal use:*<br>[`AlertInfo`](../tables/alertinfo.md) *(read)*<br>[`Anomalies`](../tables/anomalies.md) *(read)* |
| [Attack Surface Reduction Dashboard](../content/soc-handbook-attack-surface-reduction-dashboard-0583c5eb-7654-52fd-a337-5b10b9b53e82-3276452f.md) | - | [`DeviceEvents`](../tables/deviceevents.md) *(read)* |
| [IntSights IOC Workbook](../content/soc-handbook-intsights-ioc-workbook-d0cabaee-17fa-5286-ac03-1b2c87bcd9af-ccd05c2a.md) | - | [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) *(read)*<br>*Internal use:*<br>[`AlertInfo`](../tables/alertinfo.md) *(read)* |
| [MITRE ATT&CK Workbook](../content/soc-handbook-mitre-att&ck-workbook-2c6448ee-ca09-5df8-a77f-daf66b0d7e80-e6488a6c.md) | - | [`Usage`](../tables/usage.md) *(read)*<br>*Internal use:*<br>[`AlertInfo`](../tables/alertinfo.md) *(read)* |
| [Microsoft Sentinel Cost](../content/soc-handbook-microsoft-sentinel-cost-dafd4964-dd34-5c98-880a-5181d81f39b5-faae680a.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>[`Usage`](../tables/usage.md) *(read)* |
| [Security Alerts](../content/soc-handbook-security-alerts-3605f837-318a-54b7-b465-bafd7374a7b0-c28b03f0.md) | - | *Internal use:*<br>[`AlertInfo`](../tables/alertinfo.md) *(read)* |
| [Security Operations Efficiency](../content/soc-handbook-security-operations-efficiency-527ca25c-ae98-5e60-aae1-71920771966e-7ad520ec.md) | - | *Internal use:*<br>[`AlertInfo`](../tables/alertinfo.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                  |
|-------------|--------------------------------|-------------------------------------------------------------------------------------|
| 3.2.3       | 06-11-2026                     | Updated the *AzureSentinelCost* **Workbook** (version 1.6.0) and corresponding Defender **XDR Workbook** with default-on Help tips, read-only retention planning, clearer cost and eligibility guidance, accurate partial-window usage allocation, UTC-day grant caps, and improved data-lake and commitment-tier estimates. |
| 3.2.2       | 20-04-2026                     | Added Defender **XDR Workbooks** (*AnomaliesVisualization*, *AttackSurfaceReduction*, *AzureSentinelCost*, *AzureSentinelSecurityAlerts*, *IntsightsIOCWorkbook*, *MITREAttack*, and *SecurityOperationsEfficiency*) and repackaged **Solution** with V3.1. |
| 3.0.8       | 31-08-2026                     | Reorganized *AzureSentinelCost* **Workbook** into collapsible sections and added Free Sentinel Data, Retention, Commitment Tier, and Data Lake cost estimates. Charts now scale their time grain to the selected range, license grants are prorated per interval, the commitment tier recommendation is withheld with a countdown until 31 days of data are available, and Logic App scoping was corrected to use explicit resource IDs.|
| 3.0.7       | 21-07-2026                     | Fixed bugs in *AnalyticsEfficiency* **Workbook** (typo fixes, added MITRE ATT&CK tactics, removed hardcoded timeContext overrides), rebranded 'Azure Sentinel' to 'Microsoft Sentinel' across *SentinelCentral*, *AzureSentinelSecurityAlerts*, and *AnalyticsEfficiency* **Workbooks**, fixed layout issues in *IntsightsIOCWorkbook*, and updated *MITREAttack* **Workbook** tactic mappings.|
| 3.0.6       | 13-01-2026                     | Updated *IncidentOverview* **Workbook** to correct the incident render issue by using ProviderIncidentId with IncidentNumber|
| 3.0.5       | 24-09-2025                     | Updated *SecurityOperationsEfficiency* to fix Mean time to triage |
| 3.0.4       | 22-04-2025                     | Updated *Azure to Sentinel Cost* - **Workbook**.            |
| 3.0.3       | 28-11-2023                     | Changes for rebranding from Azure Active Directory to Microsoft Entra ID.            |
| 3.0.2       | 21-11-2023                     | Updated SecurityOperationsEfficiency **Workbook** to run the query on "set in query".|
| 3.0.1       | 14-07-2023                     | Updated **Workbook** to correctly get the drop down for Subscription and Workspace.  |
| 3.0.0       | 07-07-2023                     | Initial Solution Release.                                                            |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

