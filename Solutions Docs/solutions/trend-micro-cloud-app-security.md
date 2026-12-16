# Trend Micro Cloud App Security

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Trend_Micro_Logo.svg" alt="Trend Micro Cloud App Security Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2021-09-28 |
| **Last Updated** | 2026-11-04 |
| **Solution Folder** | [Trend Micro Cloud App Security](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Trend%20Micro%20Cloud%20App%20Security) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.trendmicrocas) · Rating: ★★★★★ 4.5/5 (44 ratings) · Popularity: 🟡 Low (48%) |

The [Trend Micro Cloud App Security](https://www.trendmicro.com/en_be/business/products/user-protection/sps/email-and-collaboration/cloud-app-security.html) data connector provides the capability to retrieve security event logs of the services that Cloud App Security protects and more events into Microsoft Sentinel through the Log Retrieval API. Refer to API [documentation](https://docs.trendmicro.com/enterprise/cloud-app-security-integration-api-online-help/supported-cloud-app-/log-retrieval-api/get-security-logs.aspx) for more information. The connector provides the ability to get events which helps to examine potential security risks, analyze your team's use of collaboration, diagnose configuration problems and more.  
 
 **Underlying Microsoft Technologies used:** 
 
 This solution takes a dependency on the following technologies, and some of these dependencies might result in additional ingestion or operational costs:
 
 a. [Codeless Connector Framework (CCF)](https://learn.microsoft.com/azure/sentinel/create-codeless-connector) 
 
 b. [Log Ingestion API](https://docs.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) 
 
 c. [Data Collection Rules (DCR)](https://docs.microsoft.com/azure/azure-monitor/essentials/data-collection-rule-overview) 
 
 d. [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api) 
 
 e. [Azure Functions ](https://azure.microsoft.com/services/functions/#overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **2 data connector(s)**:

- [Trend Micro Cloud App Security](../connectors/trendmicrocas.md) 🔶
- [Trend Micro Cloud App Security (via Codeless Connector Framework)](../connectors/trendmicrocasconnector.md)

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) | [Trend Micro Cloud App Security (via Codeless Connector Framework)](../connectors/trendmicrocasconnector.md) | Custom Detection |
| [`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) 🔶 | [Trend Micro Cloud App Security](../connectors/trendmicrocas.md) | Custom Detection |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **33 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 10 |
| Custom Detection | 10 |
| Hunting Queries | 10 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Trend Micro CAS - DLP violation](../content/trend-micro-cloud-app-security-trend-micro-cas-dlp-violation-1ddeb8ad-cad9-4db4-b074-f9da003ca3ed-c2ad4a9b.md) | High | Exfiltration | - |
| [Trend Micro CAS - Infected user](../content/trend-micro-cloud-app-security-trend-micro-cas-infected-user-3649dfb8-a5ca-47dd-8965-cd2f633ca533-c328711b.md) | High | InitialAccess | - |
| [Trend Micro CAS - Multiple infected users](../content/trend-micro-cloud-app-security-trend-micro-cas-multiple-infected-users-65c2a6fe-ff7b-46b0-9278-61265f77f3bc-7781315a.md) | High | InitialAccess | - |
| [Trend Micro CAS - Possible phishing mail](../content/trend-micro-cloud-app-security-trend-micro-cas-possible-phishing-mail-9e7b3811-d743-479c-a296-635410562429-957a05f4.md) | Medium | InitialAccess | - |
| [Trend Micro CAS - Ransomware infection](../content/trend-micro-cloud-app-security-trend-micro-cas-ransomware-infection-0bec3f9a-dbe9-4b4c-9ff6-498d64bbef90-22bb1ea1.md) | High | Impact | - |
| [Trend Micro CAS - Ransomware outbreak](../content/trend-micro-cloud-app-security-trend-micro-cas-ransomware-outbreak-38e043ce-a1fd-497b-8d4f-ce5ca2db90cd-6b0de8bc.md) | High | Impact | - |
| [Trend Micro CAS - Suspicious filename](../content/trend-micro-cloud-app-security-trend-micro-cas-suspicious-filename-52c4640a-1e2b-4155-b69e-e1869c9a57c9-66f09287.md) | Medium | InitialAccess | - |
| [Trend Micro CAS - Threat detected and not blocked](../content/trend-micro-cloud-app-security-trend-micro-cas-threat-detected-and-not-blocked-c8e2ad52-bd5f-4f74-a2f7-6c3ab8ba687a-436c2e90.md) | High | DefenseEvasion | - |
| [Trend Micro CAS - Unexpected file on file share](../content/trend-micro-cloud-app-security-trend-micro-cas-unexpected-file-on-file-share-de54f817-f338-46bf-989b-4e016ea6b71b-1f79585f.md) | Medium | InitialAccess | - |
| [Trend Micro CAS - Unexpected file via mail](../content/trend-micro-cloud-app-security-trend-micro-cas-unexpected-file-via-mail-201fd2d1-9131-4b29-bace-ce5d19f3e4ee-d71c6070.md) | Medium | InitialAccess | - |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Trend Micro CAS - DLP violation](../content/trend-micro-cloud-app-security-trend-micro-cas-dlp-violation-xdr-1ddeb8ad-cad9-4db4-b074-f9da003ca3ed-5254b53c.md) | 'Detects when DLP policy violation occurs.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |
| [Trend Micro CAS - Infected user](../content/trend-micro-cloud-app-security-trend-micro-cas-infected-user-xdr-3649dfb8-a5ca-47dd-8965-cd2f633ca533-10b913f5.md) | 'Detects when malware was detected for user account.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |
| [Trend Micro CAS - Multiple infected users](../content/trend-micro-cloud-app-security-trend-micro-cas-multiple-infected-users-xdr-65c2a6fe-ff7b-46b0-9278-61265f77f3bc-e6546c7a.md) | 'Detects when same malware was detected for multiple user account.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |
| [Trend Micro CAS - Possible phishing mail](../content/trend-micro-cloud-app-security-trend-micro-cas-possible-phishing-mail-xdr-9e7b3811-d743-479c-a296-635410562429-59a54a71.md) | 'Detects possible phishing mail.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |
| [Trend Micro CAS - Ransomware infection](../content/trend-micro-cloud-app-security-trend-micro-cas-ransomware-infection-xdr-0bec3f9a-dbe9-4b4c-9ff6-498d64bbef90-4b0c0f4e.md) | 'Triggeres when ransomware was detected.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |
| [Trend Micro CAS - Ransomware outbreak](../content/trend-micro-cloud-app-security-trend-micro-cas-ransomware-outbreak-xdr-38e043ce-a1fd-497b-8d4f-ce5ca2db90cd-97b00abf.md) | 'Triggeres when ransomware was detected on several accounts.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |
| [Trend Micro CAS - Suspicious filename](../content/trend-micro-cloud-app-security-trend-micro-cas-suspicious-filename-xdr-52c4640a-1e2b-4155-b69e-e1869c9a57c9-ccbca6d0.md) | 'Detects unexpected filename.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |
| [Trend Micro CAS - Threat detected and not blocked](../content/trend-micro-cloud-app-security-trend-micro-cas-threat-detected-and-not-blocked-xdr-c8e2ad52-bd5f-4f74-a2f7-6c3ab8ba687a-a32d8537.md) | 'Detects when threat was not blocked by CAS solution.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |
| [Trend Micro CAS - Unexpected file on file share](../content/trend-micro-cloud-app-security-trend-micro-cas-unexpected-file-on-file-share-xdr-de54f817-f338-46bf-989b-4e016ea6b71b-a5a75bba.md) | 'Detects unexpected files on file share.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |
| [Trend Micro CAS - Unexpected file via mail](../content/trend-micro-cloud-app-security-trend-micro-cas-unexpected-file-via-mail-xdr-201fd2d1-9131-4b29-bace-ce5d19f3e4ee-4cd02e45.md) | 'Detects when unexpected file received via mail.' | [`TrendMicroCASV2_CL`](../tables/trendmicrocasv2-cl.md) *(read)*<br>[`TrendMicroCAS_CL`](../tables/trendmicrocas-cl.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Trend Micro CAS - DLP violations](../content/trend-micro-cloud-app-security-trend-micro-cas-dlp-violations-001be88a-e98f-4e9a-ad30-62b9ad8222a5-4cb75935.md) | Exfiltration | - |
| [Trend Micro CAS - Files received via email services](../content/trend-micro-cloud-app-security-trend-micro-cas-files-received-via-email-services-5b2dc14b-a55c-4002-8c2a-94f521baa0f4-954b84fb.md) | InitialAccess | - |
| [Trend Micro CAS - Files stored on cloud fileshare services](../content/trend-micro-cloud-app-security-trend-micro-cas-files-stored-on-cloud-fileshare-services-765f1769-cbe2-4c1a-a708-1769c2c48d79-0a1554e2.md) | InitialAccess | - |
| [Trend Micro CAS - Infected files received via email](../content/trend-micro-cloud-app-security-trend-micro-cas-infected-files-received-via-email-8c386a11-7282-41ae-8181-2bfcafe20aad-c92c7774.md) | InitialAccess | - |
| [Trend Micro CAS - Ransomware threats](../content/trend-micro-cloud-app-security-trend-micro-cas-ransomware-threats-440f5440-e452-4b19-a8a4-5e39b5676657-a6a9f869.md) | InitialAccess | - |
| [Trend Micro CAS - Rare files received via email services](../content/trend-micro-cloud-app-security-trend-micro-cas-rare-files-received-via-email-services-08df251e-56c6-4e06-a41b-2c86344cb383-23c556a9.md) | InitialAccess | - |
| [Trend Micro CAS - Risky users](../content/trend-micro-cloud-app-security-trend-micro-cas-risky-users-496a35f6-bc85-47f9-a48f-9a55d3c9530f-6a42d9e4.md) | InitialAccess | - |
| [Trend Micro CAS - Security risk scan threats](../content/trend-micro-cloud-app-security-trend-micro-cas-security-risk-scan-threats-993ca829-5d6a-4432-b192-e5dcf7bfea0c-f8be4250.md) | InitialAccess | - |
| [Trend Micro CAS - Suspicious files on sharepoint](../content/trend-micro-cloud-app-security-trend-micro-cas-suspicious-files-on-sharepoint-dfd91afc-66f0-4661-90d7-82f9b5bf3d8f-d5aef5bb.md) | InitialAccess | - |
| [Trend Micro CAS - Virtual Analyzer threats](../content/trend-micro-cloud-app-security-trend-micro-cas-virtual-analyzer-threats-5ce1415f-cdea-4740-a481-73c1394248c2-7b62ce38.md) | InitialAccess | - |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [TrendMicroCAS](../content/trend-micro-cloud-app-security-trendmicrocas-43101d68.md) | - | - |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [TrendMicroCAS](../content/trend-micro-cloud-app-security-trendmicrocas-eff1b646-522e-55ff-b064-75b58f08b3ce-9fc3f06f.md) | - | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [TrendMicroCAS](../parsers/trendmicrocas.md) | - | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|---|---|---|
| 3.2.2 | 20-04-2026 | Migrated Analytic Rules and Workbooks to Microsoft Defender XDR detections and workbooks. |
| 3.1.2 | 23-07-2026 | Updated CCF Data Connector graph queries pattern. |
| 3.1.1 | 17-07-2026 | Promoted CCF connector (`TrendMicroCASConnector`) to General Availability: set `isPreview` to `false` and removed Preview disclaimer from solution description. |
| 3.1.0       | 02-07-2026                     | Updated Underlying Microsoft Technologies list in the solution description to include Codeless Connector Framework (CCF), Log Ingestion API, and Data Collection Rules (DCR) for the CCF data connector. |
| 3.0.0       | 29-05-2026 | Added dual-schema parser support for CLv1 (`TrendMicroCAS_CL`) and CLv2 (`TrendMicroCASV2_CL`) data, introduced Codeless Connector Framework (CCF) **Data Connector** alongside the legacy Azure Function connector. |
| 2.0.0 | 23-08-2023 | Initial release. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

