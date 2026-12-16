# Salesforce Service Cloud

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/salesforce_logo.svg" alt="Salesforce Service Cloud Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Cloud Provider |
| **Version** | 3.7.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-16 |
| **Last Updated** | 2026-10-29 |
| **Solution Folder** | [Salesforce Service Cloud](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Salesforce%20Service%20Cloud) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-salesforceservicecloud) · Popularity: 🟢 High (81%) |

The [Salesforce Service Cloud](https://www.salesforce.com/in/products/service-cloud/overview/) solution for Microsoft Sentinel enables you to ingest Service Cloud events and Salesforce Marketing Cloud audit and security events into Microsoft Sentinel.
  
  **Underlying Microsoft Technologies used:** 

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

 • [Microsoft Sentinel Codeless Connector Framework](https://aka.ms/Sentinel-CCP_Platform)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **4 data connector(s)** (plus 1 discovered⚠️):

- [SalesForce Real-Time Event Monitoring Connector (via Codeless Connector Framework)](../connectors/salesforcertemconnector.md)
- [Salesforce Audit Logs (via Codeless Connector Framework)](../connectors/salesforceauditlogsconnector.md)
- [Salesforce Service Cloud (via Codeless Connector Framework)](../connectors/salesforceeventlogconnector.md)
- [Salesforce Marketing Cloud (via Codeless Connector Framework)](../connectors/salesforcemktcloudconnector.md)
- [[DEPRECATED] Salesforce Service Cloud](../connectors/salesforceservicecloud.md) ⚠️ 🔶

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **8 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SalesForceRealTimeEventMonitoring_CL`](../tables/salesforcerealtimeeventmonitoring-cl.md) | [SalesForce Real-Time Event Monitoring Connector (via Codeless Connector Framework)](../connectors/salesforcertemconnector.md) | - |
| [`SalesforceAuditTrailV2_CL`](../tables/salesforceaudittrailv2-cl.md) | [Salesforce Audit Logs (via Codeless Connector Framework)](../connectors/salesforceauditlogsconnector.md) | - |
| [`SalesforceLoginHistoryV2_CL`](../tables/salesforceloginhistoryv2-cl.md) | [Salesforce Audit Logs (via Codeless Connector Framework)](../connectors/salesforceauditlogsconnector.md) | - |
| [`SalesforceMarketingCloudAuditEvents_CL`](../tables/salesforcemarketingcloudauditevents-cl.md) | [Salesforce Marketing Cloud (via Codeless Connector Framework)](../connectors/salesforcemktcloudconnector.md) | - |
| [`SalesforceMarketingCloudSecurityEvents_CL`](../tables/salesforcemarketingcloudsecurityevents-cl.md) | [Salesforce Marketing Cloud (via Codeless Connector Framework)](../connectors/salesforcemktcloudconnector.md) | - |
| [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md) | [[DEPRECATED] Salesforce Service Cloud](../connectors/salesforceservicecloud.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md) | [Salesforce Service Cloud (via Codeless Connector Framework)](../connectors/salesforceeventlogconnector.md), [[DEPRECATED] Salesforce Service Cloud](../connectors/salesforceservicecloud.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md) 🔶 | [[DEPRECATED] Salesforce Service Cloud](../connectors/salesforceservicecloud.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | - | Defender Workbook, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **10 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 3 |
| Custom Detection | 3 |
| Parsers | 2 |
| Workbooks | 1 |
| Defender Workbook | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Brute force attack against user credentials](../content/salesforce-service-cloud-brute-force-attack-against-user-credentials-5a6ce089-e756-40fb-b022-c8e8864a973a-39827da6.md) | Medium | CredentialAccess | [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md)<br>[`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md)<br>[`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md) |
| [Potential Password Spray Attack](../content/salesforce-service-cloud-potential-password-spray-attack-64d16e62-1a17-4a35-9ea7-2b9fe6f07118-5b230e48.md) | Medium | CredentialAccess | [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md)<br>[`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md)<br>[`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md) |
| [User Sign in from different countries](../content/salesforce-service-cloud-user-sign-in-from-different-countries-3094e036-e5ae-4d6e-8626-b0f86ebc71f2-a92654f0.md) | Medium | InitialAccess | [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md)<br>[`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md)<br>[`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Brute force attack against user credentials](../content/salesforce-service-cloud-brute-force-attack-against-user-credentials-xdr-5a6ce089-e756-40fb-b022-c8e8864a973a-f4651a7e.md) | 'Identifies evidence of brute force activity against a user based on multiple authentication failure... | [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md) *(read)*<br>[`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md) *(read)*<br>[`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md) *(read)* |
| [Salesforce - Potential Password Spray Attack](../content/salesforce-service-cloud-salesforce-potential-password-spray-attack-xdr-64d16e62-1a17-4a35-9ea7-2b9fe6f07118-0c3f3199.md) | 'This query searches for failed attempts to log in from more than 15 various users within a 5 minute... | [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md) *(read)*<br>[`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md) *(read)*<br>[`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md) *(read)* |
| [User Sign in from different countries](../content/salesforce-service-cloud-user-sign-in-from-different-countries-xdr-3094e036-e5ae-4d6e-8626-b0f86ebc71f2-6c5038a9.md) | 'This query searches for successful user logins from different countries within 30 mins.' | [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md) *(read)*<br>[`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md) *(read)*<br>[`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SalesforceServiceCloud](../content/salesforce-service-cloud-salesforceservicecloud-a9451acb.md) | - | [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md)<br>[`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md)<br>[`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Salesforce Service Cloud](../content/salesforce-service-cloud-salesforce-service-cloud-79a1dc73-d60d-52f5-b3b3-13089bdb0b4d-06d47293.md) | - | [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md) *(read)*<br>[`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md) *(read)*<br>[`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SalesforceAuditLogs](../parsers/salesforceauditlogs.md) | - | [`SalesforceAuditTrail`](../tables/salesforceaudittrail.md) *(read)*<br>[`SalesforceAuditTrailV2_CL`](../tables/salesforceaudittrailv2-cl.md) *(read)*<br>[`SalesforceLoginHistory`](../tables/salesforceloginhistory.md) *(read)*<br>[`SalesforceLoginHistoryV2_CL`](../tables/salesforceloginhistoryv2-cl.md) *(read)* |
| [SalesforceServiceCloud](../parsers/salesforceservicecloud.md) | - | [`SalesforceServiceCloudV2_CL`](../tables/salesforceservicecloudv2-cl.md) *(read)*<br>[`SalesforceServiceCloudV3_CL`](../tables/salesforceservicecloudv3-cl.md) *(read)*<br>[`SalesforceServiceCloud_CL`](../tables/salesforceservicecloud-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 |
|-------------|--------------------------------|--------------------------------------------------------------------|
| 3.7.2       | 21-10-2026                     | Added Microsoft Defender XDR custom detections and an XDR workbook migrated from the solution's Microsoft Sentinel analytic rules and workbook; updated the **Brute force attack against user credentials** analytic rule custom details to reference projected output columns |
| 3.7.1       | 01-10-2026                     | Promoted the Salesforce Marketing Cloud connector to GA |
| 3.7.0       | 01-09-2026                     | Added the Salesforce Marketing Cloud CCF connector with audit and security event ingestion, custom tables, DCR transformations, and parser aliases. |
| 3.6.1       | 26-08-2026                     | Corrected the Salesforce Service Cloud parser metadata version |
| 3.6.0       | 18-08-2026                     | Added Salesforce Audit Logs parser and table definitions, and updated Salesforce connector configurations. |
| 3.5.1       | 13-08-2026                     | Updated **Salesforce RTEM connector** to include the API URL in ingested events and promote the connector to GA |
| 3.5.0       | 23-07-2026                     | Marked Salesforce Audit Logs connector as GA and made poller resource names unique per connection. |
| 3.4.2       | 22-07-2026                     | Updated **SalesforceRTEM connector** to use SELECT FIELDS(STANDARD) with corresponding DCR updates. |
| 3.4.1       | 22-07-2026                     | Added SecureConnectionStart column to **Salesforce event log file CCP data connector** table schema and DCR transform. |
| 3.4.0       | 26-05-2026                     | Added new **Real time event monitoring data connector** with 19 event types |
| 3.3.0       | 07-05-2026                     | Add new **Salesforce Audit logs CCF Data Connector** to pull **SetupAuditTrails** and **LoginHistory** logs. |
| 3.2.0       | 01-05-2026                     | Updated **CCF Data Connector** to include new V3 table that includes additional fields and support for multiple domains. |
| 3.1.0       | 27-04-2026                     | Updated CCP data connector with expanded DCR, table definitions, and polling configuration |
| 3.0.10      | 23-01-2026                     | Update the Salesforce data connector with instructions for the Salesforce Shield Event Monitoring license requirement     |
| 3.0.9       | 17-11-2025                     | Resolved bug in **CCF Data Connector** related to column names     |
| 3.0.8       | 04-11-2025                     | Resolved bugs in **Analytic rules** related to TimestampDerived field.         |
| 3.0.7       | 02-11-2025                     | Updated CCF Data Connector polling config to v65.0.                |
| 3.0.6       | 17-10-2025                     | Updated KQL transformation logic to map USER_NAME to the UserEmail column instead of USER_EMAIL.|
| 3.0.5       | 20-08-2025                     | Moving Salesforce Service cloud **CCF Data Connector** to GA.		|
| 3.0.4       | 11-07-2025                     | Salesforce **Workbook** updated with new ThreatIntelIndicators.	|
| 3.0.3       | 03-07-2025                     | Added Preview tag to CCF Connector title.<br/>Deprecated Function app Connector.		|
| 3.0.2       | 24-03-2025                     | Updated **Analytic rules** query to use TimeStampDerived column rather than TimeGenerated. |
| 3.0.1       | 06-02-2025                     | Updated timeframes for Salesforce cloud **Analytic rules**.			|
| 3.0.0       | 05-09-2023                     | Manual deployment instructions updated for **Data Connector**.		|

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

