# Threat Intelligence (NEW)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Threat Intelligence (NEW) Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Security - Threat Intelligence |
| **Version** | 3.2.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2025-04-02 |
| **Last Updated** | 2026-12-02 |
| **Solution Folder** | [Threat Intelligence (NEW)](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Threat%20Intelligence%20%28NEW%29) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-threatintelligence-updated) · Popularity: 🔵 Medium (72%) |

Microsoft Sentinel has recently improved its threat intelligence hunting experience by incorporating support for STIX objects like Threat Actor, Attack Pattern, Identity, and Relationship. As a result, we have updated our TI Solutions to leverage the new ThreatIntelIndicator table.
[Work with STIX objects and indicators to enhance threat intelligence and threat hunting in Microsoft Sentinel (Preview) - Microsoft Sentinel | Microsoft Learn](https://learn.microsoft.com/azure/sentinel/work-with-stix-objects-indicators).

 The Threat Intelligence solution contains data connectors for import of supported STIX objects into Microsoft Sentinel, analytic rules for matching TI data with event data, workbook, and hunting queries. Threat indicators can be malicious IP's, URL's, filehashes, domains, email addresses etc.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **5 data connector(s)**:

- [Microsoft Defender Threat Intelligence](../connectors/microsoftdefenderthreatintelligence.md)
- [Threat Intelligence Platforms](../connectors/threatintelligence.md)
- [Threat intelligence - TAXII](../connectors/threatintelligencetaxii.md)
- [Threat intelligence - TAXII Export](../connectors/threatintelligencetaxiiexport.md)
- [Threat Intelligence Upload API (Preview)](../connectors/threatintelligenceuploadindicatorsapi.md)

## Tables Used

This solution uses **29 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) | - | Analytics, Custom Detection |
| [`ASimAuditEventLogs`](../tables/asimauditeventlogs.md) | - | Analytics, Custom Detection |
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | - | Analytics, Custom Detection |
| [`AZFWApplicationRule`](../tables/azfwapplicationrule.md) | - | Analytics, Custom Detection |
| [`AZFWNetworkRule`](../tables/azfwnetworkrule.md) | - | Analytics, Custom Detection |
| [`AppServiceHTTPLogs`](../tables/appservicehttplogs.md) | - | Analytics, Custom Detection |
| [`AuditLogs`](../tables/auditlogs.md) | - | Analytics, Custom Detection |
| [`AzureActivity`](../tables/azureactivity.md) | - | Analytics, Custom Detection |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | - | Analytics, Custom Detection |
| [`AzureNetworkAnalytics_CL`](../tables/azurenetworkanalytics-cl.md) 🔶 | - | Analytics, Custom Detection |
| [`CiscoDuo_CL`](../tables/ciscoduo-cl.md) 🔶 | - | Analytics, Custom Detection |
| [`CloudAppEvents`](../tables/cloudappevents.md) | - | Analytics, Custom Detection |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | [Threat Intelligence Platforms](../connectors/threatintelligence.md) | Analytics, Custom Detection |
| [`DeviceFileEvents`](../tables/devicefileevents.md) | - | Analytics, Custom Detection |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | - | Analytics, Custom Detection |
| [`DnsEvents`](../tables/dnsevents.md) | - | Analytics, Custom Detection |
| [`EmailEvents`](../tables/emailevents.md) | - | Analytics, Custom Detection |
| [`EmailUrlInfo`](../tables/emailurlinfo.md) | - | Analytics, Custom Detection |
| [`GitHub_CL`](../tables/github-cl.md) | - | Analytics, Custom Detection |
| [`OfficeActivity`](../tables/officeactivity.md) | - | Analytics, Custom Detection, Hunting |
| [`SecurityEvent`](../tables/securityevent.md) | - | Analytics, Custom Detection, Hunting |
| [`SigninLogs`](../tables/signinlogs.md) | - | Analytics, Custom Detection |
| [`Syslog`](../tables/syslog.md) | - | Analytics, Custom Detection, Hunting |
| [`ThreatIntelExportOperation`](../tables/threatintelexportoperation.md) | [Threat intelligence - TAXII Export](../connectors/threatintelligencetaxiiexport.md) | - |
| [`ThreatIntelObjects`](../tables/threatintelobjects.md) | [Microsoft Defender Threat Intelligence](../connectors/microsoftdefenderthreatintelligence.md), [Threat Intelligence Platforms](../connectors/threatintelligence.md), [Threat Intelligence Upload API (Preview)](../connectors/threatintelligenceuploadindicatorsapi.md), [Threat intelligence - TAXII](../connectors/threatintelligencetaxii.md) | - |
| [`UrlClickEvents`](../tables/urlclickevents.md) | - | Analytics, Custom Detection |
| [`VMConnection`](../tables/vmconnection.md) | - | Analytics, Custom Detection, Hunting |
| [`W3CIISLog`](../tables/w3ciislog.md) | - | Analytics, Custom Detection |
| [`WindowsEvent`](../tables/windowsevent.md) | - | Analytics, Custom Detection |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | - | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | - | Defender Workbook, Workbooks |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | [Microsoft Defender Threat Intelligence](../connectors/microsoftdefenderthreatintelligence.md), [Threat Intelligence Platforms](../connectors/threatintelligence.md), [Threat Intelligence Upload API (Preview)](../connectors/threatintelligenceuploadindicatorsapi.md), [Threat intelligence - TAXII](../connectors/threatintelligencetaxii.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **112 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 52 |
| Custom Detection | 52 |
| Hunting Queries | 5 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [TI Map Domain Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-devicenetworkevents-1546f3b3-de8a-4e62-bfea-815422154981-be5129ac.md) | Medium | CommandAndControl | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to Cloud App Events](../content/threat-intelligence-new-ti-map-domain-entity-to-cloud-app-events-a7d2b1e4-dd9c-40fd-9651-1a136eb8f0df-4cdc56ef.md) | Medium | CommandAndControl | [`CloudAppEvents`](../tables/cloudappevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to Dns Events (ASIM DNS Schema)](../content/threat-intelligence-new-ti-map-domain-entity-to-dns-events-asim-dns-schema-7c1ea2e6-6210-412c-92e4-180803a741b4-8efee2a8.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to DnsEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-dnsevents-03a8e294-3fc7-4d65-9da2-cff91fb5b6dc-287993a9.md) | Medium | CommandAndControl | [`DnsEvents`](../tables/dnsevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to EmailEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-emailevents-bc3bb047-70b8-4a4b-ac21-e3b1172881a4-0357aaee.md) | Medium | InitialAccess | [`EmailEvents`](../tables/emailevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to EmailUrlInfo](../content/threat-intelligence-new-ti-map-domain-entity-to-emailurlinfo-b56e2290-c65b-45a5-9636-3651e85bbe5d-5336dd53.md) | Medium | InitialAccess | [`EmailEvents`](../tables/emailevents.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to PaloAlto](../content/threat-intelligence-new-ti-map-domain-entity-to-paloalto-418192ba-01b8-4be8-89b7-5b5396a9d062-45633683.md) | Medium | CommandAndControl | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to PaloAlto CommonSecurityLog](../content/threat-intelligence-new-ti-map-domain-entity-to-paloalto-commonsecuritylog-094a4e6e-1a0d-4d49-9d64-cfc3b01a0be1-f0e25fbf.md) | Medium | CommandAndControl | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to SecurityAlert](../content/threat-intelligence-new-ti-map-domain-entity-to-securityalert-df88b403-1cb9-49ea-a43d-b6613051cf7f-3e490430.md) | Medium | CommandAndControl | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to Syslog](../content/threat-intelligence-new-ti-map-domain-entity-to-syslog-cd19434e-10f2-4e2f-b3c1-ce6f08ac5357-130e8485.md) | Medium | CommandAndControl | [`Syslog`](../tables/syslog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Domain entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-domain-entity-to-web-session-events-asim-web-session-schema-afa4cb9e-6fec-4742-a17f-f494b54c01e7-274bce29.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Email entity to AzureActivity](../content/threat-intelligence-new-ti-map-email-entity-to-azureactivity-a9a4d1ee-0f52-4a1f-8def-a2fb4462104c-eea41d96.md) | Medium | InitialAccess | [`AzureActivity`](../tables/azureactivity.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Email entity to Cloud App Events](../content/threat-intelligence-new-ti-map-email-entity-to-cloud-app-events-0385e99c-ae45-45f4-aecf-00104485cd6b-b1b7b44f.md) | Medium | InitialAccess | [`CloudAppEvents`](../tables/cloudappevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Email entity to EmailEvents](../content/threat-intelligence-new-ti-map-email-entity-to-emailevents-18b61c3f-55fa-4eb9-8721-72dabd1eb3cb-40d28216.md) | Medium | InitialAccess | [`EmailEvents`](../tables/emailevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Email entity to OfficeActivity](../content/threat-intelligence-new-ti-map-email-entity-to-officeactivity-795d43a3-6edc-4c99-971f-00d05841e5ac-60dcc528.md) | Medium | InitialAccess | [`OfficeActivity`](../tables/officeactivity.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Email entity to PaloAlto CommonSecurityLog](../content/threat-intelligence-new-ti-map-email-entity-to-paloalto-commonsecuritylog-17fe80fe-072f-44d4-b62c-97a5bce56a64-6e2f6a24.md) | Medium | InitialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Email entity to SecurityAlert](../content/threat-intelligence-new-ti-map-email-entity-to-securityalert-4b451ade-ed28-48e2-8fe7-60ae83ab2fa5-64339c70.md) | Medium | InitialAccess | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Email entity to SecurityEvent](../content/threat-intelligence-new-ti-map-email-entity-to-securityevent-0a59051d-aed4-4fb6-bf84-bc80534482b2-92d02723.md) | Medium | InitialAccess | [`SecurityEvent`](../tables/securityevent.md)<br>[`WindowsEvent`](../tables/windowsevent.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map Email entity to SigninLogs](../content/threat-intelligence-new-ti-map-email-entity-to-signinlogs-4b5a7f32-899d-4d22-8de2-0ec90b911a72-493f3f65.md) | Medium | InitialAccess | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map File Hash to CommonSecurityLog Event](../content/threat-intelligence-new-ti-map-file-hash-to-commonsecuritylog-event-432996e9-8a93-4407-985f-13707b318a0b-2bab40d1.md) | Medium | CommandAndControl | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map File Hash to DeviceFileEvents Event](../content/threat-intelligence-new-ti-map-file-hash-to-devicefileevents-event-d6f04915-4471-4cb3-b163-a8b72997cf72-cf66ebca.md) | Medium | CommandAndControl | [`DeviceFileEvents`](../tables/devicefileevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map File Hash to Security Event](../content/threat-intelligence-new-ti-map-file-hash-to-security-event-9f7dc779-1e51-4925-ae4a-db1db933077f-5a340913.md) | Medium | CommandAndControl | [`SecurityEvent`](../tables/securityevent.md)<br>[`WindowsEvent`](../tables/windowsevent.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP Entity to Azure SQL Security Audit Events](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-sql-security-audit-events-239d987e-ee1b-4c49-b146-e88d682930a4-fb7a1cf3.md) | Medium | CommandAndControl | [`AzureDiagnostics`](../tables/azurediagnostics.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP Entity to AzureActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-azureactivity-7a0c9989-1618-4126-9290-fb77b976d181-f4b651f6.md) | Medium | CommandAndControl | [`AzureActivity`](../tables/azureactivity.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP Entity to CommonSecurityLog](../content/threat-intelligence-new-ti-map-ip-entity-to-commonsecuritylog-cdd1933b-ef94-48a4-b94a-18d45b902751-8a8093d3.md) | Medium | CommandAndControl | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-ip-entity-to-devicenetworkevents-2474343c-9135-42ec-9c40-a1bace43da5c-3e3eda3e.md) | Medium | CommandAndControl | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP Entity to DnsEvents](../content/threat-intelligence-new-ti-map-ip-entity-to-dnsevents-6418fd33-92f2-407b-bd61-91c0d4bbcb8a-5cae9331.md) | Medium | CommandAndControl | [`DnsEvents`](../tables/dnsevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP Entity to Duo Security](../content/threat-intelligence-new-ti-map-ip-entity-to-duo-security-4988c238-a118-442c-80bd-6c689a1b2e97-43e39fdc.md) | Medium | CommandAndControl | [`CiscoDuo_CL`](../tables/ciscoduo-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP Entity to SigninLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-signinlogs-edfc9d8a-6fb3-49e2-80c9-fea15d941799-78ede5a3.md) | Medium | CommandAndControl | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP Entity to VMConnection](../content/threat-intelligence-new-ti-map-ip-entity-to-vmconnection-aed70d71-adb2-4f73-becd-02150b13950b-4964d0d5.md) | Medium | CommandAndControl | [`VMConnection`](../tables/vmconnection.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP Entity to W3CIISLog](../content/threat-intelligence-new-ti-map-ip-entity-to-w3ciislog-888c4736-e604-48eb-b2c7-3462356d9510-ad1df7ff.md) | Medium | CommandAndControl | [`W3CIISLog`](../tables/w3ciislog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to AWSCloudTrail](../content/threat-intelligence-new-ti-map-ip-entity-to-awscloudtrail-69f55be4-1b13-42d0-b975-a1e59c996dd2-11aee680.md) | Medium | CommandAndControl | [`AWSCloudTrail`](../tables/awscloudtrail.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to AppServiceHTTPLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-appservicehttplogs-206277b1-9a2c-4c62-9ee8-a4c888810d3c-5cfb258e.md) | Medium | CommandAndControl | [`AppServiceHTTPLogs`](../tables/appservicehttplogs.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to Azure Key Vault logs](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-key-vault-logs-7c8051a7-3d29-4c0d-a340-893423f7b0a5-07189841.md) | Medium | CommandAndControl | [`AzureDiagnostics`](../tables/azurediagnostics.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to AzureFirewall](../content/threat-intelligence-new-ti-map-ip-entity-to-azurefirewall-4992d2f3-d6c0-4271-adac-b23532ba4492-70beb1df.md) | Medium | CommandAndControl | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to AzureNetworkAnalytics_CL (NSG Flow Logs)](../content/threat-intelligence-new-ti-map-ip-entity-to-azurenetworkanalytics-cl-nsg-flow-logs-929160b7-4449-4307-a3f9-bb742d1b8f01-05442c9a.md) | Medium | CommandAndControl | [`AzureNetworkAnalytics_CL`](../tables/azurenetworkanalytics-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to Cloud App Events](../content/threat-intelligence-new-ti-map-ip-entity-to-cloud-app-events-16a45aee-5e39-4d1b-b508-40f847c99353-3c95cde8.md) | Medium | CommandAndControl | [`CloudAppEvents`](../tables/cloudappevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to DNS Events (ASIM DNS schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-dns-events-asim-dns-schema-b306fba8-1a28-449f-aa24-30362e16d4f5-29196824.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to GitHub_CL](../content/threat-intelligence-new-ti-map-ip-entity-to-github-cl-43d6c173-64c8-4416-b32e-636a9f318d15-783039ce.md) | Medium | CommandAndControl | [`GitHub_CL`](../tables/github-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to Network Session Events (ASIM Network Session schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-network-session-events-asim-network-session-schema-54f4ceb4-fd83-4633-b5b0-c0de9feb8890-ffa2fa5f.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to OfficeActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-officeactivity-f50280e5-5eb1-4e95-99fd-9d584a987bdd-172c25fa.md) | Medium | CommandAndControl | [`OfficeActivity`](../tables/officeactivity.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-web-session-events-asim-web-session-schema-0548be6c-135e-4eb6-b9ff-14a09df62c77-861f2e00.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map IP entity to Workday(ASimAuditEventLogs)](../content/threat-intelligence-new-ti-map-ip-entity-to-workday-asimauditeventlogs-92e8e945-6e99-4e4b-bef8-468b4c19fc3a-b0388bf0.md) | Medium | CommandAndControl | [`ASimAuditEventLogs`](../tables/asimauditeventlogs.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map URL Entity to AuditLogs](../content/threat-intelligence-new-ti-map-url-entity-to-auditlogs-9991c277-e0a1-4079-8c40-fbfca2705615-eddd0de5.md) | Medium | CommandAndControl | [`AuditLogs`](../tables/auditlogs.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map URL Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-url-entity-to-devicenetworkevents-4f0356b2-d344-4c19-9375-31b9575d80cb-edd30654.md) | Medium | CommandAndControl | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map URL Entity to EmailUrlInfo](../content/threat-intelligence-new-ti-map-url-entity-to-emailurlinfo-9e32e545-e60c-47de-9941-f9ca1ada0a42-4894c77c.md) | Medium | CommandAndControl | [`EmailEvents`](../tables/emailevents.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map URL Entity to PaloAlto Data](../content/threat-intelligence-new-ti-map-url-entity-to-paloalto-data-32b437c4-dddb-45b3-9aae-5188e80624b0-bf06198a.md) | Medium | CommandAndControl | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map URL Entity to SecurityAlert Data](../content/threat-intelligence-new-ti-map-url-entity-to-securityalert-data-3b6bdb38-93c5-452f-ab3a-97a3d1320d16-46a3b027.md) | Medium | CommandAndControl | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map URL Entity to Syslog Data](../content/threat-intelligence-new-ti-map-url-entity-to-syslog-data-4de24a28-dcd0-4a0d-bf14-96d8483dc05a-607492d9.md) | Medium | CommandAndControl | [`Syslog`](../tables/syslog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map URL Entity to UrlClickEvents](../content/threat-intelligence-new-ti-map-url-entity-to-urlclickevents-ad4fa1f2-2189-459c-9458-f77d2039d2f5-105aa351.md) | Medium | CommandAndControl | [`UrlClickEvents`](../tables/urlclickevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map URL entity to Cloud App Events](../content/threat-intelligence-new-ti-map-url-entity-to-cloud-app-events-526df43b-f514-477c-af7a-c8d3586457fb-d0a8ae7b.md) | Medium | CommandAndControl | [`CloudAppEvents`](../tables/cloudappevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map URL entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-url-entity-to-web-session-events-asim-web-session-schema-3b4a8c72-5a2e-4f1e-b61a-9d8b2a6d7a21-aba81a50.md) | Medium | CommandAndControl, InitialAccess | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [TI Map Domain Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-devicenetworkevents-xdr-1546f3b3-de8a-4e62-bfea-815422154981-d8223856.md) | 'This query identifies any Domain indicators of compromise (IOCs) from threat intelligence (TI) by s... | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to Cloud App Events](../content/threat-intelligence-new-ti-map-domain-entity-to-cloud-app-events-xdr-a7d2b1e4-dd9c-40fd-9651-1a136eb8f0df-509818ac.md) | 'Identifies compromises and attacks and detect malicious activities in one's domain entity from TI.' | [`CloudAppEvents`](../tables/cloudappevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to Dns Events (ASIM DNS Schema)](../content/threat-intelligence-new-ti-map-domain-entity-to-dns-events-asim-dns-schema-xdr-7c1ea2e6-6210-412c-92e4-180803a741b4-6987c584.md) | Identifies a match in DNS events from any Domain IOC from TI This analytic rule uses [ASIM](https://... | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to DnsEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-dnsevents-xdr-03a8e294-3fc7-4d65-9da2-cff91fb5b6dc-7126d9ab.md) | Identifies a match in DnsEvents from any Domain IOC from TI | [`DnsEvents`](../tables/dnsevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to EmailEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-emailevents-xdr-bc3bb047-70b8-4a4b-ac21-e3b1172881a4-1fc29667.md) | Identifies a match in EmailEvents table from any Domain IOC from TI | [`EmailEvents`](../tables/emailevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to EmailUrlInfo](../content/threat-intelligence-new-ti-map-domain-entity-to-emailurlinfo-xdr-b56e2290-c65b-45a5-9636-3651e85bbe5d-f7fc7397.md) | 'Identifies a match in EmailUrlInfo table from any Domain IOC from TI.' | [`EmailEvents`](../tables/emailevents.md) *(read)*<br>[`EmailUrlInfo`](../tables/emailurlinfo.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to PaloAlto](../content/threat-intelligence-new-ti-map-domain-entity-to-paloalto-xdr-418192ba-01b8-4be8-89b7-5b5396a9d062-e64aaa50.md) | 'Identifies a match in Palo Alto data in CommonSecurityLog table from any Domain IOC from TI' | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to PaloAlto CommonSecurityLog](../content/threat-intelligence-new-ti-map-domain-entity-to-paloalto-commonsecuritylog-xdr-094a4e6e-1a0d-4d49-9d64-cfc3b01a0be1-923ed826.md) | Identifies a match in PaloAlto CommonSecurityLog table from any Domain IOC from TI | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to SecurityAlert](../content/threat-intelligence-new-ti-map-domain-entity-to-securityalert-xdr-df88b403-1cb9-49ea-a43d-b6613051cf7f-947cbe4e.md) | 'Identifies a match in SecurityAlert table from any Domain IOC from TI' | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to Syslog](../content/threat-intelligence-new-ti-map-domain-entity-to-syslog-xdr-cd19434e-10f2-4e2f-b3c1-ce6f08ac5357-7801c9d5.md) | Identifies a match in Syslog table from any Domain IOC from TI | [`Syslog`](../tables/syslog.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Domain entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-domain-entity-to-web-session-events-asim-web-session-schema-xdr-afa4cb9e-6fec-4742-a17f-f494b54c01e7-5da1df54.md) | 'This rule identifies Web Sessions for which the target URL hostname is a known IoC. This rule uses ... | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Email entity to AzureActivity](../content/threat-intelligence-new-ti-map-email-entity-to-azureactivity-xdr-a9a4d1ee-0f52-4a1f-8def-a2fb4462104c-9b656765.md) | 'Identifies a match in AzureActivity table from any Email IOC from TI' | [`AzureActivity`](../tables/azureactivity.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Email entity to Cloud App Events](../content/threat-intelligence-new-ti-map-email-entity-to-cloud-app-events-xdr-0385e99c-ae45-45f4-aecf-00104485cd6b-c0242f5f.md) | 'Identifies compromises and attacks and detect malicious activities in one's email entity from TI' | [`CloudAppEvents`](../tables/cloudappevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Email entity to EmailEvents](../content/threat-intelligence-new-ti-map-email-entity-to-emailevents-xdr-18b61c3f-55fa-4eb9-8721-72dabd1eb3cb-d97d9116.md) | 'Identifies a match in EmailEvents table from any Email IOC from TI' | [`EmailEvents`](../tables/emailevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Email entity to OfficeActivity](../content/threat-intelligence-new-ti-map-email-entity-to-officeactivity-xdr-795d43a3-6edc-4c99-971f-00d05841e5ac-0adf4c22.md) | 'Identifies a match in OfficeActivity table from any Email IOC from TI' | [`OfficeActivity`](../tables/officeactivity.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Email entity to PaloAlto CommonSecurityLog](../content/threat-intelligence-new-ti-map-email-entity-to-paloalto-commonsecuritylog-xdr-17fe80fe-072f-44d4-b62c-97a5bce56a64-d05c3e23.md) | 'Identifies a match in CommonSecurityLog table from any Email IOC from TI' | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Email entity to SecurityAlert](../content/threat-intelligence-new-ti-map-email-entity-to-securityalert-xdr-4b451ade-ed28-48e2-8fe7-60ae83ab2fa5-4fa28206.md) | 'Identifies a match in SecurityAlert table from any Email IOC from TI which will extend coverage to ... | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Email entity to SecurityEvent](../content/threat-intelligence-new-ti-map-email-entity-to-securityevent-xdr-0a59051d-aed4-4fb6-bf84-bc80534482b2-805460d6.md) | 'Identifies a match in SecurityEvent table from any Email IOC from TI' | [`SecurityEvent`](../tables/securityevent.md) *(read)*<br>[`WindowsEvent`](../tables/windowsevent.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map Email entity to SigninLogs](../content/threat-intelligence-new-ti-map-email-entity-to-signinlogs-xdr-4b5a7f32-899d-4d22-8de2-0ec90b911a72-7ff2d8a3.md) | 'Identifies a match in SigninLogs table from any Email IOC from TI' | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map File Hash to CommonSecurityLog Event](../content/threat-intelligence-new-ti-map-file-hash-to-commonsecuritylog-event-xdr-432996e9-8a93-4407-985f-13707b318a0b-b8b5475e.md) | 'Identifies a match in CommonSecurityLog Event data from any FileHash IOC from TI' | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map File Hash to DeviceFileEvents Event](../content/threat-intelligence-new-ti-map-file-hash-to-devicefileevents-event-xdr-d6f04915-4471-4cb3-b163-a8b72997cf72-77a66590.md) | 'Identifies a match in DeviceFileEvents Event data from any FileHash IOC from TI' | [`DeviceFileEvents`](../tables/devicefileevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map File Hash to Security Event](../content/threat-intelligence-new-ti-map-file-hash-to-security-event-xdr-9f7dc779-1e51-4925-ae4a-db1db933077f-909acb2e.md) | 'Identifies a match in Security Event data from any File Hash IOC from TI' | [`SecurityEvent`](../tables/securityevent.md) *(read)*<br>[`WindowsEvent`](../tables/windowsevent.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP Entity to Azure SQL Security Audit Events](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-sql-security-audit-events-xdr-239d987e-ee1b-4c49-b146-e88d682930a4-9dc658bc.md) | This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching f... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP Entity to AzureActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-azureactivity-xdr-7a0c9989-1618-4126-9290-fb77b976d181-16b1e8a9.md) | This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching f... | [`AzureActivity`](../tables/azureactivity.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP Entity to CommonSecurityLog](../content/threat-intelligence-new-ti-map-ip-entity-to-commonsecuritylog-xdr-cdd1933b-ef94-48a4-b94a-18d45b902751-4bbef595.md) | This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching f... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-ip-entity-to-devicenetworkevents-xdr-2474343c-9135-42ec-9c40-a1bace43da5c-bc26289e.md) | 'Identifies a match in DeviceNetworkEvents Event data from any IP Indicator from TI.' | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP Entity to DnsEvents](../content/threat-intelligence-new-ti-map-ip-entity-to-dnsevents-xdr-6418fd33-92f2-407b-bd61-91c0d4bbcb8a-f8fc7a6e.md) | This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching f... | [`DnsEvents`](../tables/dnsevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP Entity to Duo Security](../content/threat-intelligence-new-ti-map-ip-entity-to-duo-security-xdr-4988c238-a118-442c-80bd-6c689a1b2e97-39f02a96.md) | 'This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching ... | [`CiscoDuo_CL`](../tables/ciscoduo-cl.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP Entity to SigninLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-signinlogs-xdr-edfc9d8a-6fb3-49e2-80c9-fea15d941799-a44ccec5.md) | 'This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching ... | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP Entity to VMConnection](../content/threat-intelligence-new-ti-map-ip-entity-to-vmconnection-xdr-aed70d71-adb2-4f73-becd-02150b13950b-04f47400.md) | This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching f... | [`VMConnection`](../tables/vmconnection.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP Entity to W3CIISLog](../content/threat-intelligence-new-ti-map-ip-entity-to-w3ciislog-xdr-888c4736-e604-48eb-b2c7-3462356d9510-02861d8e.md) | This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching f... | [`W3CIISLog`](../tables/w3ciislog.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to AWSCloudTrail](../content/threat-intelligence-new-ti-map-ip-entity-to-awscloudtrail-xdr-69f55be4-1b13-42d0-b975-a1e59c996dd2-09f5e693.md) | Identifies a match in AWSCloudTrail from any IP IOC from TI | [`AWSCloudTrail`](../tables/awscloudtrail.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to AppServiceHTTPLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-appservicehttplogs-xdr-206277b1-9a2c-4c62-9ee8-a4c888810d3c-cc518996.md) | Identifies a match in AppServiceHTTPLogs from any IP IOC from TI | [`AppServiceHTTPLogs`](../tables/appservicehttplogs.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to Azure Key Vault logs](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-key-vault-logs-xdr-7c8051a7-3d29-4c0d-a340-893423f7b0a5-6c37c983.md) | Identifies a match in Azure Key Vault logs from any IP IOC from TI | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to AzureFirewall](../content/threat-intelligence-new-ti-map-ip-entity-to-azurefirewall-xdr-4992d2f3-d6c0-4271-adac-b23532ba4492-c8ac32fc.md) | Identifies a match in AzureFirewall (NetworkRule & ApplicationRule Logs) from any IP IOC from TI | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md) *(read)*<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to AzureNetworkAnalytics_CL (NSG Flow Logs)](../content/threat-intelligence-new-ti-map-ip-entity-to-azurenetworkanalytics-cl-nsg-flow-logs-xdr-929160b7-4449-4307-a3f9-bb742d1b8f01-d40134dd.md) | Identifies a match in AzureNetworkAnalytics_CL (NSG Flow Logs) from any IP IOC from TI that was Allo... | [`AzureNetworkAnalytics_CL`](../tables/azurenetworkanalytics-cl.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to Cloud App Events](../content/threat-intelligence-new-ti-map-ip-entity-to-cloud-app-events-xdr-16a45aee-5e39-4d1b-b508-40f847c99353-dc1d436b.md) | 'Identifies compromises and attacks and detect malicious activities in one's IP entity from TI' | [`CloudAppEvents`](../tables/cloudappevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to DNS Events (ASIM DNS schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-dns-events-asim-dns-schema-xdr-b306fba8-1a28-449f-aa24-30362e16d4f5-673d81a4.md) | 'This rule identifies DNS requests for which response IP address is a known IoC. This analytic rule ... | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to GitHub_CL](../content/threat-intelligence-new-ti-map-ip-entity-to-github-cl-xdr-43d6c173-64c8-4416-b32e-636a9f318d15-9d443aca.md) | 'Identifies a match in GitHub_CL table from any IP IOC from TI' | [`GitHub_CL`](../tables/github-cl.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to Network Session Events (ASIM Network Session schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-network-session-events-asim-network-session-schema-xdr-54f4ceb4-fd83-4633-b5b0-c0de9feb8890-6f2e4aa8.md) | 'This rule identifies a match Network Sessions for which the source or destination IP address is a k... | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to OfficeActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-officeactivity-xdr-f50280e5-5eb1-4e95-99fd-9d584a987bdd-10eb7ada.md) | This query maps any IP indicators of compromise (IOCs) from threat intelligence (TI), by searching f... | [`OfficeActivity`](../tables/officeactivity.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-web-session-events-asim-web-session-schema-xdr-0548be6c-135e-4eb6-b9ff-14a09df62c77-099772f9.md) | This rule identifies Web Sessions for which the source IP address is a known IoC. This rule uses the... | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map IP entity to Workday(ASimAuditEventLogs)](../content/threat-intelligence-new-ti-map-ip-entity-to-workday-asimauditeventlogs-xdr-92e8e945-6e99-4e4b-bef8-468b4c19fc3a-a873d877.md) | Detects a match in Workday activity from any IP Indicator of Compromise (IOC) provided by Threat Int... | [`ASimAuditEventLogs`](../tables/asimauditeventlogs.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map URL Entity to AuditLogs](../content/threat-intelligence-new-ti-map-url-entity-to-auditlogs-xdr-9991c277-e0a1-4079-8c40-fbfca2705615-85157a07.md) | 'This query identifies any URL indicators of compromise (IOCs) from threat intelligence (TI) by sear... | [`AuditLogs`](../tables/auditlogs.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map URL Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-url-entity-to-devicenetworkevents-xdr-4f0356b2-d344-4c19-9375-31b9575d80cb-3851f63a.md) | 'This query identifies any URL indicators of compromise (IOCs) from threat intelligence (TI) by sear... | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map URL Entity to EmailUrlInfo](../content/threat-intelligence-new-ti-map-url-entity-to-emailurlinfo-xdr-9e32e545-e60c-47de-9941-f9ca1ada0a42-e92a84b3.md) | 'This query identifies any URL indicators of compromise (IOCs) from threat intelligence (TI) by sear... | [`EmailEvents`](../tables/emailevents.md) *(read)*<br>[`EmailUrlInfo`](../tables/emailurlinfo.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map URL Entity to PaloAlto Data](../content/threat-intelligence-new-ti-map-url-entity-to-paloalto-data-xdr-32b437c4-dddb-45b3-9aae-5188e80624b0-9a75443e.md) | 'This query identifies any URL indicators of compromise (IOCs) from threat intelligence (TI) by sear... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map URL Entity to SecurityAlert Data](../content/threat-intelligence-new-ti-map-url-entity-to-securityalert-data-xdr-3b6bdb38-93c5-452f-ab3a-97a3d1320d16-34bc687e.md) | 'This query identifies any URL indicators of compromise (IOCs) from threat intelligence (TI) by sear... | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map URL Entity to Syslog Data](../content/threat-intelligence-new-ti-map-url-entity-to-syslog-data-xdr-4de24a28-dcd0-4a0d-bf14-96d8483dc05a-3aeaa660.md) | 'This query identifies any URL indicators of compromise (IOCs) from threat intelligence (TI) by sear... | [`Syslog`](../tables/syslog.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map URL Entity to UrlClickEvents](../content/threat-intelligence-new-ti-map-url-entity-to-urlclickevents-xdr-ad4fa1f2-2189-459c-9458-f77d2039d2f5-bf4dbe06.md) | 'This query identifies any URL indicators of compromise (IOCs) from threat intelligence (TI) by sear... | [`UrlClickEvents`](../tables/urlclickevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map URL entity to Cloud App Events](../content/threat-intelligence-new-ti-map-url-entity-to-cloud-app-events-xdr-526df43b-f514-477c-af7a-c8d3586457fb-943db8df.md) | 'Identifies compromises and attacks and detect malicious activities in one's URL entity from TI' | [`CloudAppEvents`](../tables/cloudappevents.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TI Map URL entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-url-entity-to-web-session-events-asim-web-session-schema-xdr-3b4a8c72-5a2e-4f1e-b61a-9d8b2a6d7a21-d88eebf3.md) | This rule identifies Web Sessions where the full requested URL matches a known malicious URL from Th... | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [TI Map File Entity to OfficeActivity Event](../content/threat-intelligence-new-ti-map-file-entity-to-officeactivity-event-bbdb951c-9aba-4d66-85df-f564a1f86881-bfe1f81a.md) | Impact | [`OfficeActivity`](../tables/officeactivity.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map File Entity to Security Event](../content/threat-intelligence-new-ti-map-file-entity-to-security-event-10f83299-c4e6-4af8-9627-5f9448dee24a-3651af8f.md) | Impact | [`SecurityEvent`](../tables/securityevent.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map File Entity to Syslog Event](../content/threat-intelligence-new-ti-map-file-entity-to-syslog-event-f624417d-9e4e-462e-93e7-53ab7686a479-b72d3476.md) | Impact | [`Syslog`](../tables/syslog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map File Entity to VMConnection Event](../content/threat-intelligence-new-ti-map-file-entity-to-vmconnection-event-f231cbcd-66d9-45be-a6a3-4a915e53d46c-00450027.md) | Impact | [`VMConnection`](../tables/vmconnection.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TI Map File Entity to WireData Event](../content/threat-intelligence-new-ti-map-file-entity-to-wiredata-event-d2fd7661-de21-47ab-a9f9-e6ded983fabe-9e547c28.md) | Impact | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ThreatIntelligenceNew](../content/threat-intelligence-new-threatintelligencenew-535206c7.md) | - | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Threat Intelligence](../content/threat-intelligence-new-threat-intelligence-95ed1b54-3b77-50d2-931c-ec25a70092ba-effb3eca.md) | - | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)*<br>[`SecurityIncident`](../tables/securityincident.md) *(read)*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ThreatIntelIndicatorsv2](../parsers/threatintelindicatorsv2.md) | - | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.2.3       | 23-11-2026                     | Fixed Microsoft Graph validation error in **XDR Detection** (`imDns_DomainEntity_DnsEvents.yaml`) by replacing incomplete DNS entity mapping with `DNSDomainName` in `customDetails`, synchronized `querySha256` in 3 **XDR Detections** (`DomainEntity_CommonSecurityLog.yaml`, `DomainEntity_PaloAlto.yaml`, `URLEntity_PaloAlto.yaml`), and added `GitHubAudit` dataType metadata to `Threat Intel Matches to GitHub Audit Logs.yaml`. |
| 3.2.2       | 26-10-2026                     | Added 52 Defender XDR Custom Detections. Updated **Analytic Rule** (`DomainEntity_PaloAlto.yaml`) and **Workbook** (`ThreatIntelligenceNew.json`).                     |
| 3.0.21      | 29-07-2026                     | Removed the `Premium Microsoft Defender Threat Intelligence` Data Connector from the **Threat Intelligence (NEW)** Solution.  |
| 3.0.20      | 21-07-2026                     | Updated the URLEntity AuditLogs analytic rule to 1.2.11 and refine its URL extraction and lowercase normalization so URL IoC matches in AuditLogs are more reliable. |
| 3.0.19      | 21-06-2026                     | Standardized naming and corrected the incorrect mapping for `dataTypes: EmailEvents` and `dataTypes: EmailUrlInfo` with `connectorId: Office365` and `connectorId: AzureActiveDirectory` across multiple **Analytic Rules**.  |
| 3.0.18      | 04-05-2026                     | Export to TAXII **connector** proceeds to GA.                                                                                                    |
| 3.0.17      | 02-04-2026                     | Updated **TI map Domain entity to SecurityAlert** analytic rule with deduplication and filters                                                   |
| 3.0.16      | 25-03-2026                     | Optimized **TI map Domain entity to EmailUrlInfo** analytic rule with deduplication and filters                                                  |
| 3.0.15      | 09-03-2026                     | Update **IPEntity_DuoSecurity Analytic Rule**                                                                                                    |
| 3.0.14      | 16-02-2026                     | Added **Analytic Rule** for URL IOC                                                                                                              |
| 3.0.13      | 27-01-2026                     | Updated package to include latest query changes.                                                                                                 |
| 3.0.12      | 23-12-2025                     | Replaces the 'AlertPriority' field with 'Severity' in the IPEntity_AppServiceHTTPLogs analytic rule and updates all related references.          |
| 3.0.11      | 02-12-2025                     | Update Threat Intelligence package and release notes                                                                                             |
| 3.0.10      | 20-11-2025                     | Update Syntax for IPEntity_CloudAppEvents_Updated.yaml Rule                                                                                      |
| 3.0.9       | 07-11-2025                     | Updated EmailEntity_CloudAppEvents_Updated.yaml to adjust lookback periods to match the query period and frequency.                              |
| 3.0.8       | 18-10-2025                     | Update IPEntity_AzureFirewall.yaml to use Resource specific tables rather than AzureDiagnostics                                                  |
| 3.0.7       | 16-10-2025                     | Added new connector for **Threat Intelligence TAXII** export and now available in public preview.                                                |
| 3.0.6       | 08-09-2025                     | Fixed the problem related to the **Workbook** query                                                                                              |
| 3.0.5       | 03-09-2025                     | Support for a new data type, `ThreatIntelObjects`, across multiple Threat Intelligence **Data Connector** templates                              |
| 3.0.4       | 08-08-2025                     | Updated **Data Connectors** and **Analytic Rules** to ensures consistency and likely aligns with updated connector schemas or naming conventions |
| 3.0.3       | 25-07-2025                     | Added several new **Data Connectors** for Microsoft Sentinel, aimed at enhancing threat intelligence integration capabilities                    |
| 3.0.2       | 10-07-2025                     | Improve kql query efficiency and accuracy                                                                                                        |
| 3.0.1       | 17-04-2025                     | Updated entity mappings of **Analytic Rules**                                                                                                    |
| 3.0.0       | 02-04-2025                     | Initial solution release                                                                                                                         |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

