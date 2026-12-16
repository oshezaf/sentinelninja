# SentinelOne

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="SentinelOne Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.2.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2024-11-26 |
| **Last Updated** | 2026-11-12 |
| **Solution Folder** | [SentinelOne](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SentinelOne) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-sentinelone) · Rating: ★★★★★ 5.0/5 (1 ratings) · Popularity: 🔵 Medium (56%) |

The [SentinelOne](https://www.sentinelone.com/) solution provides ability to bring SentinelOne events to your Microsoft Sentinel Workspace to inform and to examine potential security risks, analyze your team's use of collaboration, diagnose configuration problems and more. 
 
 
 
 **Underlying Microsoft Technologies used:** 
 
 
 
 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:
 
 
 
 a. [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api) 
 
 
 
 b. [Azure Functions](https://azure.microsoft.com/services/functions/#overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **2 data connector(s)** (plus 1 discovered⚠️):

- [[DEPRECATED] SentinelOne (using Azure Function)](../connectors/sentinelone.md) ⚠️ 🔶
- [SentinelOne (via Codeless Connector Framework)](../connectors/sentineloneccp.md)
- [SentinelOne V2 (via Codeless Connector Framework)](../connectors/sentinelonev2connector.md)

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **13 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`OneActivities_CL`](../tables/oneactivities-cl.md) | [SentinelOne (via Codeless Connector Framework)](../connectors/sentineloneccp.md), [SentinelOne V2 (via Codeless Connector Framework)](../connectors/sentinelonev2connector.md) | - |
| [`OneAgents_CL`](../tables/oneagents-cl.md) | [SentinelOne (via Codeless Connector Framework)](../connectors/sentineloneccp.md), [SentinelOne V2 (via Codeless Connector Framework)](../connectors/sentinelonev2connector.md) | - |
| [`OneAlertsV2_CL`](../tables/onealertsv2-cl.md) | [SentinelOne V2 (via Codeless Connector Framework)](../connectors/sentinelonev2connector.md) | - |
| [`OneAlerts_CL`](../tables/onealerts-cl.md) | [SentinelOne (via Codeless Connector Framework)](../connectors/sentineloneccp.md) | - |
| [`OneGroups_CL`](../tables/onegroups-cl.md) | [SentinelOne (via Codeless Connector Framework)](../connectors/sentineloneccp.md), [SentinelOne V2 (via Codeless Connector Framework)](../connectors/sentinelonev2connector.md) | - |
| [`OneThreats_CL`](../tables/onethreats-cl.md) | [SentinelOne (via Codeless Connector Framework)](../connectors/sentineloneccp.md), [SentinelOne V2 (via Codeless Connector Framework)](../connectors/sentinelonev2connector.md) | - |
| [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) | [[DEPRECATED] SentinelOne (using Azure Function)](../connectors/sentinelone.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) | [[DEPRECATED] SentinelOne (using Azure Function)](../connectors/sentinelone.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md) | [[DEPRECATED] SentinelOne (using Azure Function)](../connectors/sentinelone.md) | Analytics, Defender Workbook, Hunting, Workbooks |
| [`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) | [[DEPRECATED] SentinelOne (using Azure Function)](../connectors/sentinelone.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) | [[DEPRECATED] SentinelOne (using Azure Function)](../connectors/sentinelone.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) | [[DEPRECATED] SentinelOne (using Azure Function)](../connectors/sentinelone.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`SentinelOne_CL`](../tables/sentinelone-cl.md) 🔶 | [[DEPRECATED] SentinelOne (using Azure Function)](../connectors/sentinelone.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **35 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 11 |
| Custom Detection | 11 |
| Hunting Queries | 10 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Sentinel One - Admin login from new location](../content/sentinelone-sentinel-one-admin-login-from-new-location-382f37b3-b49a-492f-b436-a4717c8c5c3e-e7ec747e.md) | High | InitialAccess, PrivilegeEscalation | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Agent uninstalled from multiple hosts](../content/sentinelone-sentinel-one-agent-uninstalled-from-multiple-hosts-4ad87e4a-d045-4c6b-9652-c9de27fcb442-10a3603c.md) | High | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Alert from custom rule](../content/sentinelone-sentinel-one-alert-from-custom-rule-5f37de91-ff2b-45fb-9eda-49e9f76a3942-7cb8d841.md) | High | InitialAccess | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Blacklist hash deleted](../content/sentinelone-sentinel-one-blacklist-hash-deleted-de339761-2298-4b37-8f1b-80ebd4f0b5f6-8fa631c1.md) | Medium | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Exclusion added](../content/sentinelone-sentinel-one-exclusion-added-4224409f-a7bf-45eb-a931-922d79575a05-c94db4fe.md) | Medium | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Multiple alerts on host](../content/sentinelone-sentinel-one-multiple-alerts-on-host-47e427e6-61bc-4e24-8d16-a12871b9f939-a9644e81.md) | High | InitialAccess | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - New admin created](../content/sentinelone-sentinel-one-new-admin-created-e73d293d-966c-47ec-b8e0-95255755f12c-c6c1cb15.md) | Medium | PrivilegeEscalation | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Rule deleted](../content/sentinelone-sentinel-one-rule-deleted-e171b587-22bd-46ec-b96c-7c99024847a7-13809a6c.md) | Medium | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Rule disabled](../content/sentinelone-sentinel-one-rule-disabled-84e210dd-8982-4398-b6f3-264fd72d036c-8dd4a965.md) | Medium | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Same custom rule triggered on different hosts](../content/sentinelone-sentinel-one-same-custom-rule-triggered-on-different-hosts-5586d378-1bce-4d9b-9ac8-e7271c9d5a9a-6f74484f.md) | High | InitialAccess, LateralMovement | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - User viewed agent's passphrase](../content/sentinelone-sentinel-one-user-viewed-agent's-passphrase-51999097-60f4-42c0-bee8-fa28160e5583-1188d485.md) | Medium | CredentialAccess | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Sentinel One - Admin login from new location](../content/sentinelone-sentinel-one-admin-login-from-new-location-xdr-382f37b3-b49a-492f-b436-a4717c8c5c3e-8a3981de.md) | 'Detects admin user login from new location (IP address).' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - Agent uninstalled from multiple hosts](../content/sentinelone-sentinel-one-agent-uninstalled-from-multiple-hosts-xdr-4ad87e4a-d045-4c6b-9652-c9de27fcb442-b5ae492e.md) | 'Detects when agent was uninstalled from multiple hosts.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - Alert from custom rule](../content/sentinelone-sentinel-one-alert-from-custom-rule-xdr-5f37de91-ff2b-45fb-9eda-49e9f76a3942-a5c980d9.md) | 'Detects when alert from custom rule received.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - Blacklist hash deleted](../content/sentinelone-sentinel-one-blacklist-hash-deleted-xdr-de339761-2298-4b37-8f1b-80ebd4f0b5f6-8eb44d9b.md) | 'Detects when blacklist hash was deleted.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - Exclusion added](../content/sentinelone-sentinel-one-exclusion-added-xdr-4224409f-a7bf-45eb-a931-922d79575a05-bc3ba6bf.md) | 'Detects when new exclusion added.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - Multiple alerts on host](../content/sentinelone-sentinel-one-multiple-alerts-on-host-xdr-47e427e6-61bc-4e24-8d16-a12871b9f939-6b332dc7.md) | 'Detects when multiple alerts received from same host.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - New admin created](../content/sentinelone-sentinel-one-new-admin-created-xdr-e73d293d-966c-47ec-b8e0-95255755f12c-b2825ad6.md) | 'Detects when new admin user is created.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - Rule deleted](../content/sentinelone-sentinel-one-rule-deleted-xdr-e171b587-22bd-46ec-b96c-7c99024847a7-86e52d71.md) | 'Detects when a rule was deleted.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - Rule disabled](../content/sentinelone-sentinel-one-rule-disabled-xdr-84e210dd-8982-4398-b6f3-264fd72d036c-44c31e61.md) | 'Detects when a rule was disabled.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - Same custom rule triggered on different hosts](../content/sentinelone-sentinel-one-same-custom-rule-triggered-on-different-hosts-xdr-5586d378-1bce-4d9b-9ac8-e7271c9d5a9a-7db1a946.md) | 'Detects when same custom rule was triggered on different hosts.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |
| [Sentinel One - User viewed agent's passphrase](../content/sentinelone-sentinel-one-user-viewed-agent's-passphrase-xdr-51999097-60f4-42c0-bee8-fa28160e5583-de564065.md) | 'Detects when a user viewed agent's passphrase.' | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Sentinel One - Agent not updated](../content/sentinelone-sentinel-one-agent-not-updated-7fc83c11-1d80-4d1e-9d4b-4f48bbf77abe-d8920f73.md) | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Agent status](../content/sentinelone-sentinel-one-agent-status-4b2ed4b6-10bf-4b2c-b31e-ae51b575dfd4-ecfcfb9d.md) | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Alert triggers (files, processes, strings)](../content/sentinelone-sentinel-one-alert-triggers-files,-processes,-strings-660e92b5-1ef6-471f-b753-44a34af82c41-3e9fb5c4.md) | InitialAccess | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Deleted rules](../content/sentinelone-sentinel-one-deleted-rules-8d1ca735-e29a-4bea-a2ec-93162790b686-ccd750bf.md) | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Hosts not scanned recently](../content/sentinelone-sentinel-one-hosts-not-scanned-recently-e45ff570-e8a6-4f8e-9c08-7ee92ef86060-f02435bd.md) | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - New rules](../content/sentinelone-sentinel-one-new-rules-9c3a38e4-0975-4f96-82ee-90ce68bec76a-83965701.md) | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Scanned hosts](../content/sentinelone-sentinel-one-scanned-hosts-17c77743-8bdb-4d29-a3cb-a7a08676122f-33d8fd36.md) | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Sources by alert count](../content/sentinelone-sentinel-one-sources-by-alert-count-acd0a127-461e-48c8-96fa-27d14595abe0-e0f215ff.md) | InitialAccess | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Uninstalled agents](../content/sentinelone-sentinel-one-uninstalled-agents-f3a7cedd-6fc3-4661-a0ad-c1738e531917-9f651695.md) | DefenseEvasion | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |
| [Sentinel One - Users by alert count](../content/sentinelone-sentinel-one-users-by-alert-count-56500e23-4e64-45a5-a444-98a1acb2f700-01daf4b9.md) | InitialAccess | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SentinelOne](../content/sentinelone-sentinelone-8f12ec76.md) | - | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md)<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md)<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md)<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md)<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md)<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md)<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SentinelOneWorkbook](../content/sentinelone-sentineloneworkbook-4062f7ba-34e5-5514-975c-69a518e69d6d-5b901b44.md) | - | [`SentinelOneActivities_CL`](../tables/sentineloneactivities-cl.md) *(read)*<br>[`SentinelOneAgents_CL`](../tables/sentineloneagents-cl.md) *(read)*<br>[`SentinelOneAlertsV2_CL`](../tables/sentinelonealertsv2-cl.md) *(read)*<br>[`SentinelOneAlerts_CL`](../tables/sentinelonealerts-cl.md) *(read)*<br>[`SentinelOneGroups_CL`](../tables/sentinelonegroups-cl.md) *(read)*<br>[`SentinelOneThreats_CL`](../tables/sentinelonethreats-cl.md) *(read)*<br>[`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SentinelOne](../parsers/sentinelone.md) | - | [`SentinelOne_CL`](../tables/sentinelone-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.2.3       | 11-11-2026                     | Updated **Analytic Rules**, **XDR Detections**, and **Parser** and repackaged **Solution** |
| 3.2.2       | 03-11-2026                     | Added **XDR Detections** and **XDR Workbooks** and repackaged **Solution** for Defender XDR migration |
| 3.1.4       | 28-09-2026                     | Removed the deprecated SentinelOne Azure Function **Data Connector** from the solution package |
| 3.1.3       | 25-08-2026                     | Fixed the SentinelOne parser to restore ActivityType and CCF records while preserving SentinelOne V2 alerts |
| 3.1.2       | 17-08-2026                     | Fix V2 parser type mismatch and fallback.   |
| 3.1.1       | 10-08-2026                     | Advanced **SentinelOne V2 (via Codeless Connector Framework)** **Data Connector** from Public Preview to Global Availability and added the **AlertDescription** field to the alerts stream |
| 3.1.0       | 01-07-2026                     | Added new **SentinelOne V2 (via Codeless Connector Framework)** **Data Connector** (ingests alerts via the GraphQL API) |
| 3.0.10      | 03-06-2026                     | Updated CCP **Data Connector** to support multiple instances (multi-connection) for MSSP scenarios |
| 3.0.9       | 14-04-2026                     | Deprecate SentinelOne (using Azure Function) |
| 3.0.8       | 24-03-2026                     | Rename CCF solution to SentinelOne (via Codeless Connector Framework) |
| 3.0.7       | 09-01-2026                     | Updated broken URL and bumped the SentinelOne solution version |
| 3.0.6       | 10-02-2025                     | Advancing CCP **Data Connector** from Public preview to Global Availability.|
| 3.0.5       | 20-01-2025                     | Updated "Sentinel One - Agent uninstalled from multiple hosts" **Analytic Rule** with  ActivityType  |
| 3.0.4       | 15-01-2025                     | Added older Function app **Data Connector** again to SOlution until final deprecation of Function app happens  |
| 3.0.3       | 12-12-2024                     | Added new CCP **Data Connector** and Updated **Parser**  |
| 3.0.2       | 11-09-2024                     | Updated the python runtime version to 3.11 in **Data Connector** Function App  |
| 3.0.1       | 03-05-2024                     | Repackaged for **Parser** issue fix             |
| 3.0.0       | 28-07-2023                     | Bug fixes in API version.                   |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

