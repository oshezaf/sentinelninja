# Claroty

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Claroty Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Internet of Things (IoT),Security - Others |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2021-10-23 |
| **Last Updated** | 2026-11-03 |
| **Solution Folder** | [Claroty](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Claroty) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-claroty) · Rating: ★★★★★ 5.0/5 (1 ratings) · Popularity: 🔵 Medium (64%) |
| **Pre-requisites** | [Common Event Format](common-event-format.md) |

The [Claroty](https://claroty.com/) solution for Microsoft Sentinel enables ingestion of  [Continuous Threat Detection](https://claroty.com/resources/datasheets/continuous-threat-detection) and [Secure Remote Access](https://claroty.com/industrial-cybersecurity/sra) events into Microsoft Sentinel. 

This solution is dependent on the Common Event Format solution containing the CEF via AMA connector to collect the logs. The CEF solution will be installed as part of this solution installation.

**NOTE:** Microsoft recommends installation of CEF via AMA Connector. The existing connectors were deprecated on **Aug 31, 2024**.

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [Common Event Format](common-event-format.md) |

## Data Connectors

This solution has **2 discovered data connector(s)⚠️** (not in Solution definition):

- [[Deprecated] Claroty via Legacy Agent](../connectors/claroty.md) ⚠️
- [[Deprecated] Claroty via AMA](../connectors/clarotyama.md) ⚠️

Connectors from dependency solutions:

- [Common Event Format (CEF)](../connectors/cef.md) *(dependency on [Common Event Format](common-event-format.md))*
- [Common Event Format (CEF) via AMA](../connectors/cefama.md) *(dependency on [Common Event Format](common-event-format.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | [Common Event Format (CEF)](../connectors/cef.md) (dependency), [Common Event Format (CEF) via AMA](../connectors/cefama.md) (dependency), [[Deprecated] Claroty via AMA](../connectors/clarotyama.md), [[Deprecated] Claroty via Legacy Agent](../connectors/claroty.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |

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
| [Claroty - Asset Down](../content/claroty-claroty-asset-down-fd6e3416-0421-4166-adb9-186e555a7008-cba265d2.md) | High | Impact | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Critical baseline deviation](../content/claroty-claroty-critical-baseline-deviation-9a8b4321-e2be-449b-8227-a78227441b2a-96c7d22a.md) | High | Impact | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Login to uncommon location](../content/claroty-claroty-login-to-uncommon-location-e7dbcbc3-b18f-4635-b27c-718195c369f1-286dbcdd.md) | Medium | InitialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Multiple failed logins by user](../content/claroty-claroty-multiple-failed-logins-by-user-4b5bb3fc-c690-4f54-9a74-016213d699b4-4fbe665b.md) | High | CredentialAccess, InitialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Multiple failed logins to same destinations](../content/claroty-claroty-multiple-failed-logins-to-same-destinations-1c2310ef-19bf-4caf-b2b0-a4c983932fa5-2c96b616.md) | High | InitialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - New Asset](../content/claroty-claroty-new-asset-6c29b611-ce69-4016-bf99-eca639fee1f5-83fc6e1d.md) | High | InitialAccess, Discovery | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Policy violation](../content/claroty-claroty-policy-violation-3b22ac47-e02c-4599-a37a-57f965de17be-0b548fc4.md) | High | Discovery | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Suspicious activity](../content/claroty-claroty-suspicious-activity-99ad9f3c-304c-44c5-a61f-3a17f8b58218-64471eca.md) | High | Discovery | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Suspicious file transfer](../content/claroty-claroty-suspicious-file-transfer-5cf35bad-677f-4c23-8927-1611e7ff6f28-b144365c.md) | High | Discovery, Exfiltration | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Threat detected](../content/claroty-claroty-threat-detected-731e5ac4-7fe1-4b06-9941-532f2e008bb3-84acea52.md) | High | Discovery, Reconnaissance | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Claroty - Asset Down](../content/claroty-claroty-asset-down-xdr-fd6e3416-0421-4166-adb9-186e555a7008-5e13d094.md) | 'Triggers asset is down.' | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Claroty - Critical baseline deviation](../content/claroty-claroty-critical-baseline-deviation-xdr-9a8b4321-e2be-449b-8227-a78227441b2a-761ab490.md) | Detects Claroty events where EventOriginalType or EventType indicates a Baseline Deviation and Event... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Claroty - Login to uncommon location](../content/claroty-claroty-login-to-uncommon-location-xdr-e7dbcbc3-b18f-4635-b27c-718195c369f1-7423413d.md) | Detects user login to uncommon location. | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Claroty - Multiple failed logins by user](../content/claroty-claroty-multiple-failed-logins-by-user-xdr-4b5bb3fc-c690-4f54-9a74-016213d699b4-be21cb86.md) | Detects multiple failed logins by the same user in Claroty SRA event logs. The rule looks for failed... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Claroty - Multiple failed logins to same destinations](../content/claroty-claroty-multiple-failed-logins-to-same-destinations-xdr-1c2310ef-19bf-4caf-b2b0-a4c983932fa5-79553488.md) | Detects multiple failed login attempts to the same Claroty SRA destination site within a 5-minute wi... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Claroty - New Asset](../content/claroty-claroty-new-asset-xdr-6c29b611-ce69-4016-bf99-eca639fee1f5-b0238f0f.md) | 'Triggers when Claroty reports a new asset event in the environment, indicating that a previously un... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Claroty - Policy violation](../content/claroty-claroty-policy-violation-xdr-3b22ac47-e02c-4599-a37a-57f965de17be-d33e7dfe.md) | 'Detects Claroty policy violation events from ClarotyEvent when EventOriginalType or EventType conta... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Claroty - Suspicious activity](../content/claroty-claroty-suspicious-activity-xdr-99ad9f3c-304c-44c5-a61f-3a17f8b58218-ac3cf495.md) | Detects suspicious behavior that is generally indicative of malware. | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Claroty - Suspicious file transfer](../content/claroty-claroty-suspicious-file-transfer-xdr-5cf35bad-677f-4c23-8927-1611e7ff6f28-4113cf8c.md) | Detects Claroty events where EventOriginalType or EventType contains Suspicious File Transfer and ma... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Claroty - Threat detected](../content/claroty-claroty-threat-detected-xdr-731e5ac4-7fe1-4b06-9941-532f2e008bb3-af07839a.md) | Detects Claroty events where EventOriginalType or EventType contains 'Threat', identifying Threat-re... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Claroty - Baseline deviation](../content/claroty-claroty-baseline-deviation-6b24f3aa-01db-4d26-9d60-538dd9a56391-8531ba45.md) | InitialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Conflict assets](../content/claroty-claroty-conflict-assets-8038c683-f4dc-481e-94c6-f906d880b0ec-65ea2c65.md) | InitialAccess, Discovery | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Critical Events](../content/claroty-claroty-critical-events-a81f3a44-049c-409d-8b98-b78aa256dacf-39a2f0b4.md) | InitialAccess, Impact | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Network scan sources](../content/claroty-claroty-network-scan-sources-6c43a50e-2e59-48d9-848b-825f50927bbf-07e5f692.md) | Reconnaissance, InitialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Network scan targets](../content/claroty-claroty-network-scan-targets-8e70ddf9-32c3-4acd-9cb9-59570344335e-d9fbab3a.md) | InitialAccess, Reconnaissance | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - PLC logins](../content/claroty-claroty-plc-logins-15569b45-4c34-4693-bf99-841e76b5da65-ce51ab47.md) | InitialAccess, CredentialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Unapproved access](../content/claroty-claroty-unapproved-access-de0fca32-85f3-45df-872e-41e980e5d8d3-d0ee72f9.md) | InitialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Unresolved alerts](../content/claroty-claroty-unresolved-alerts-fad6cb81-9a05-4acb-9c5b-a7c62af28034-0c927404.md) | InitialAccess, Discovery, Impact | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - User failed logins](../content/claroty-claroty-user-failed-logins-917364b7-2925-4c5d-a27c-64137a3b75b5-050519b3.md) | InitialAccess, CredentialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Claroty - Write and Execute operations](../content/claroty-claroty-write-and-execute-operations-3882ffbf-6228-4e1f-ab8f-8d79a26da0fb-6e35713e.md) | InitialAccess, Execution, Impact | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ClarotyOverview](../content/claroty-clarotyoverview-724141ff.md) | - | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Claroty](../content/claroty-claroty-36078a11-6f22-5b31-85e8-e652cb2d2e4c-2435af9f.md) | - | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ClarotyEvent](../parsers/clarotyevent.md) | - | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                             |
| ----------- | ------------------------------ | ---------------------------------------------- |
| 3.2.2       | 28-10-2026                     | Added Defender XDR Custom Detection **Analytic Rules** and migrated **Workbooks** to Defender XDR. |
| 3.0.5       | 05-05-2026                     | Updated **analytical rule** and **Hunting Queries**.|
| 3.0.4       | 03-04-2026                     | Fixed typo error in analytical rule            |
| 3.0.3       | 18-11-2024                     | Removed Deprecated **Data Connectors**         |
| 3.0.2       | 10-07-2024                     | Deprecated **Data Connector**                  |
| 3.0.1       | 11-09-2023                     | Addition of new Claroty AMA **Data Connector** |
| 3.0.0       | 27-07-2023                     | Corrected the links in the solution.           |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

