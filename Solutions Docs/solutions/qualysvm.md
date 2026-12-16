# Qualys VM Solution

*Solution: QualysVM*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qualys_logo.svg" alt="QualysVM Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Vulnerability Management,Security - Automation (SOAR) |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2020-12-14 |
| **Last Updated** | 2026-10-29 |
| **Solution Folder** | [QualysVM](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QualysVM) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-qualysvm) · Popularity: 🟡 Low (12%) |

The [Qualys Vulnerability Management](https://www.qualys.com/apps/vulnerability-management-detection-response/) solution for Microsoft Sentinel enables you to ingest host vulnerability detection data into Microsoft Sentinel.

  **Underlying Microsoft Technologies used:** 

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

• [Microsoft Sentinel Codeless Connector Framework](https://aka.ms/Sentinel-CCP_Platform)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)** (plus 1 discovered⚠️):

- [Qualys Vulnerability Management (via Codeless Connector Framework)](../connectors/qualysvmlogsccpdefinition.md)
- [[DEPRECATED] Qualys Vulnerability Management](../connectors/qualysvulnerabilitymanagement.md) ⚠️ 🔶

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **3 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`QualysHostDetectionV2_CL`](../tables/qualyshostdetectionv2-cl.md) 🔶 | [[DEPRECATED] Qualys Vulnerability Management](../connectors/qualysvulnerabilitymanagement.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) | [Qualys Vulnerability Management (via Codeless Connector Framework)](../connectors/qualysvmlogsccpdefinition.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`QualysHostDetection_CL`](../tables/qualyshostdetection-cl.md) 🔶 | [[DEPRECATED] Qualys Vulnerability Management](../connectors/qualysvulnerabilitymanagement.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **11 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 4 |
| Analytic Rules | 2 |
| Custom Detection | 2 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [High Number of Urgent Vulnerabilities Detected](../content/qualysvm-high-number-of-urgent-vulnerabilities-detected-3edb7215-250b-40c0-8b46-79093949242d-7adbb1bc.md) | Medium | InitialAccess | [`QualysHostDetectionV2_CL`](../tables/qualyshostdetectionv2-cl.md)<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md)<br>[`QualysHostDetection_CL`](../tables/qualyshostdetection-cl.md) |
| [New High Severity Vulnerability Detected Across Multiple Hosts](../content/qualysvm-new-high-severity-vulnerability-detected-across-multiple-hosts-6116dc19-475a-4148-84b2-efe89c073e27-fbfde951.md) | Medium | InitialAccess | [`QualysHostDetectionV2_CL`](../tables/qualyshostdetectionv2-cl.md)<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md)<br>[`QualysHostDetection_CL`](../tables/qualyshostdetection-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [High Number of Urgent Vulnerabilities Detected](../content/qualysvm-high-number-of-urgent-vulnerabilities-detected-xdr-3edb7215-250b-40c0-8b46-79093949242d-be7d302a.md) | 'This creates an incident when a host has a high number of urgent, severity 5, vulnerabilities detec... | [`QualysHostDetectionV2_CL`](../tables/qualyshostdetectionv2-cl.md) *(read)*<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) *(read)*<br>[`QualysHostDetection_CL`](../tables/qualyshostdetection-cl.md) *(read)* |
| [New High Severity Vulnerability Detected Across Multiple Hosts](../content/qualysvm-new-high-severity-vulnerability-detected-across-multiple-hosts-xdr-6116dc19-475a-4148-84b2-efe89c073e27-3437947c.md) | 'This creates an incident when a new high severity vulnerability is detected across multiple hosts' | [`QualysHostDetectionV2_CL`](../tables/qualyshostdetectionv2-cl.md) *(read)*<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) *(read)*<br>[`QualysHostDetection_CL`](../tables/qualyshostdetection-cl.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QualysVMv2](../content/qualysvm-qualysvmv2-0981091b.md) | - | [`QualysHostDetectionV2_CL`](../tables/qualyshostdetectionv2-cl.md)<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md)<br>[`QualysHostDetection_CL`](../tables/qualyshostdetection-cl.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Qualys Vulnerability Management](../content/qualysvm-qualys-vulnerability-management-79ea68a3-5281-5214-b75b-fa80030a85cb-486219c2.md) | - | [`QualysHostDetectionV2_CL`](../tables/qualyshostdetectionv2-cl.md) *(read)*<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) *(read)*<br>[`QualysHostDetection_CL`](../tables/qualyshostdetection-cl.md) *(read)* |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QualysVM-GetAssetDetails](../content/qualysvm-qualysvm-getassetdetails-0f1ab8e4.md) | When a new sentinel incident is created, this playbook gets triggered and performs the following act... | - |
| [QualysVM-GetAssets-ByCVEID](../content/qualysvm-qualysvm-getassets-bycveid-c760c473.md) | When a new sentinel incident is created, this playbook gets triggered and performs the following act... | - |
| [QualysVM-GetAssets-ByOpenPort](../content/qualysvm-qualysvm-getassets-byopenport-f3f9bb94.md) | When a new sentinel incident is created, this playbook gets triggered and performs the following act... | - |
| [QualysVM-LaunchVMScan-GenerateReport](../content/qualysvm-qualysvm-launchvmscan-generatereport-a0439575.md) | When a new sentinel incident is created, this playbook gets triggered and performs the following act... | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QualysHostDetection](../parsers/qualyshostdetection.md) | - | [`QualysHostDetectionV2_CL`](../tables/qualyshostdetectionv2-cl.md) *(read)*<br>[`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) *(read)*<br>[`QualysHostDetection_CL`](../tables/qualyshostdetection-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                            	|
|-------------|--------------------------------|----------------------------------------------------------------|
| 3.2.2       | 21-10-2026                     | Added Microsoft Defender XDR Custom Detections migrated from the **Analytic Rules** and a Defender XDR version of the **Workbook**; updated **Analytic Rule** New High Severity Vulnerability Detected Across Multiple Hosts. |
| 3.1.1       | 22-09-2026                     | Updated the Playbooks to fix the Azure deploy button issue for GOV and corrected the parameter value for Service Endpoint. |
| 3.1.0       | 14-09-2026                     | Updated the **QualysHostDetection Parser** to reliably parse both single-object and array detection responses from the CCF connector. |
| 3.0.11       | 10-09-2026                     | Updated the Qualys Host Detection Parser to deduplicate repeated V3 snapshots using stable vulnerability content and lifecycle fields, preserve ingestion TimeGenerated, and expose the source timestamp as DetectionTime. Updated the CCP Data Connector to use explicit table references for Defender portal query compatibility. |
| 3.0.10      | 22-06-2026                     | Increased **CCP Connector** request timeout to 300s (platform max), reduced query window to 10 min, added a connectivity check using the `/msp/about.php` endpoint, and clarified Truncation Limit options to reduce timeouts on large environments. |
| 3.0.9       | 29-05-2026                     | Adding new query string parameter                              |
| 3.0.8       | 14-05-2026                     | Bumping API version                                            |
| 3.0.7       | 18-11-2025                     | Adding adjustable API partition limit & rate limit protection. |
| 3.0.6       | 18-09-2025                     | Updated Analytic rules, Parsers, and Workbooks in Sentinel solution content for **CCF connector** compatibility.     |
| 3.0.5       | 29-07-2025                     | Removed Deprecated **Data Connector**.							|  
| 3.0.4 	  | 30-06-2025 					   | QualysVM **CCF Data Connector** moving to GA 					|
| 3.0.3       | 27-05-2025                     | New **CCP Connector** added to the Solution.                   |
| 3.0.2       | 08-04-2025                     | Add HostTags to **Data Connector** and **Parsers**.            |
| 3.0.1       | 07-01-2025                     | Removed Custom Entity mappings from **Analytic Rule**.         |
| 3.0.0       | 16-04-2024                     | Added Deploy to Azure Goverment button for Government portal in **Dataconnector**.   |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

