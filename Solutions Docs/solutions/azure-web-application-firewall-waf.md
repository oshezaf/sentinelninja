# Azure Web Application Firewall solution for Sentinel

*Solution: Azure Web Application Firewall (WAF)*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Workbooks/Images/Logos/waf_logo.svg" alt="Azure Web Application Firewall (WAF) Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Security - Network |
| **Version** | 3.2.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-18 |
| **Last Updated** | 2026-11-23 |
| **Solution Folder** | [Azure Web Application Firewall (WAF)](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Azure%20Web%20Application%20Firewall%20%28WAF%29) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-azurewebapplicationfirewal) · Popularity: 🔵 Medium (62%) |

The Azure Web Application Firewall (WAF) solution for Microsoft Sentinel allows you to ingest Diagnostic Metrics from Application Gateway, Front Door and CDN into Microsoft Sentinel.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Azure Web Application Firewall (WAF)](../connectors/waf.md) 🔶

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **4 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AGWAccessLogs`](../tables/agwaccesslogs.md) | - | Analytics, Custom Detection |
| [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) | - | Analytics, Custom Detection |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | [Azure Web Application Firewall (WAF)](../connectors/waf.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`Event`](../tables/event.md) | - | Defender Workbook, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **28 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 10 |
| Custom Detection | 10 |
| Workbooks | 4 |
| Defender Workbook | 4 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [A potentially malicious web request was executed against a web server](../content/azure-web-application-firewall-waf-a-potentially-malicious-web-request-was-executed-against-a-web-server-46ac55ae-47b8-414a-8f94-89ccd1962178-ef0d4240.md) | Medium | InitialAccess | [`AGWAccessLogs`](../tables/agwaccesslogs.md)<br>[`AGWFirewallLogs`](../tables/agwfirewalllogs.md) |
| [AFD WAF - Code Injection](../content/azure-web-application-firewall-waf-afd-waf-code-injection-ded8168e-c806-4772-af30-10576e0a7529-19ad7bff.md) | High | DefenseEvasion, Execution, InitialAccess, PrivilegeEscalation | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [AFD WAF - Path Traversal Attack](../content/azure-web-application-firewall-waf-afd-waf-path-traversal-attack-a4d99328-e4e6-493d-b0d5-57e6f9ddae77-2344821e.md) | High | DefenseEvasion, Execution, InitialAccess, PrivilegeEscalation, Discovery | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [App GW WAF - Code Injection](../content/azure-web-application-firewall-waf-app-gw-waf-code-injection-912a18fc-6165-446b-8740-81ae6c3f75ee-5ee99e9c.md) | High | DefenseEvasion, Execution, InitialAccess, PrivilegeEscalation | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) |
| [App GW WAF - Path Traversal Attack](../content/azure-web-application-firewall-waf-app-gw-waf-path-traversal-attack-b6c3a8a6-d22c-4882-9c57-abc01690938b-ce8dc4ad.md) | High | DefenseEvasion, Execution, InitialAccess, PrivilegeEscalation, Discovery | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) |
| [App Gateway WAF - SQLi Detection](../content/azure-web-application-firewall-waf-app-gateway-waf-sqli-detection-bdb2cd63-99f2-472e-b1b9-acba473b6744-280638ed.md) | High | DefenseEvasion, Execution, InitialAccess, PrivilegeEscalation | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) |
| [App Gateway WAF - Scanner Detection](../content/azure-web-application-firewall-waf-app-gateway-waf-scanner-detection-9b8dd8fd-f192-42eb-84f6-541920400a7a-40d3fac2.md) | High | DefenseEvasion, Execution, InitialAccess, Reconnaissance, Discovery | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) |
| [App Gateway WAF - XSS Detection](../content/azure-web-application-firewall-waf-app-gateway-waf-xss-detection-1c7ff502-2ad4-4970-9d29-9210c6753138-cf69ab37.md) | High | InitialAccess, Execution | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) |
| [Front Door Premium WAF - SQLi Detection](../content/azure-web-application-firewall-waf-front-door-premium-waf-sqli-detection-16da3a2a-af29-48a0-8606-d467c180fe18-3acd0e4e.md) | High | DefenseEvasion, Execution, InitialAccess, PrivilegeEscalation | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Front Door Premium WAF - XSS Detection](../content/azure-web-application-firewall-waf-front-door-premium-waf-xss-detection-b7643904-5081-4920-917e-a559ddc3448f-f46a8943.md) | High | InitialAccess, Execution | [`AzureDiagnostics`](../tables/azurediagnostics.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [A potentially malicious web request was executed against a web server](../content/azure-web-application-firewall-waf-a-potentially-malicious-web-request-was-executed-against-a-web-se-xdr-46ac55ae-47b8-414a-8f94-89ccd1962178-28a7c86d.md) | 'Detects unobstructed Web Application Firewall (WAF) activity in sessions where the WAF blocked inco... | [`AGWAccessLogs`](../tables/agwaccesslogs.md) *(read)*<br>[`AGWFirewallLogs`](../tables/agwfirewalllogs.md) *(read)* |
| [AFD WAF - Code Injection](../content/azure-web-application-firewall-waf-afd-waf-code-injection-xdr-ded8168e-c806-4772-af30-10576e0a7529-6cfe05b2.md) | 'Identifies a Code Injection or File Inclusion match on a request blocked by the managed anomaly-sco... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [AFD WAF - Path Traversal Attack](../content/azure-web-application-firewall-waf-afd-waf-path-traversal-attack-xdr-a4d99328-e4e6-493d-b0d5-57e6f9ddae77-56d6c0b6.md) | 'Identifies a Path Traversal match on a request blocked by the managed anomaly-score threshold rule ... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [App GW WAF - Code Injection](../content/azure-web-application-firewall-waf-app-gw-waf-code-injection-xdr-912a18fc-6165-446b-8740-81ae6c3f75ee-0de5846a.md) | 'Identifies a match for a Code Injection based attack in the App Gateway WAF logs. The threshold val... | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) *(read)* |
| [App GW WAF - Path Traversal Attack](../content/azure-web-application-firewall-waf-app-gw-waf-path-traversal-attack-xdr-b6c3a8a6-d22c-4882-9c57-abc01690938b-dafbf528.md) | 'Identifies a Path Traversal match on a request blocked by the managed anomaly-score threshold rule.... | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) *(read)* |
| [App Gateway WAF - SQLi Detection](../content/azure-web-application-firewall-waf-app-gateway-waf-sqli-detection-xdr-bdb2cd63-99f2-472e-b1b9-acba473b6744-8c9ebf12.md) | 'Identifies a match for a SQL Injection attack in the App Gateway WAF logs. The threshold value in t... | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) *(read)* |
| [App Gateway WAF - Scanner Detection](../content/azure-web-application-firewall-waf-app-gateway-waf-scanner-detection-xdr-9b8dd8fd-f192-42eb-84f6-541920400a7a-937854f7.md) | 'Identifies a match for a Scanner detection user agent based attack in the App Gateway WAF logs. The... | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) *(read)* |
| [App Gateway WAF - XSS Detection](../content/azure-web-application-firewall-waf-app-gateway-waf-xss-detection-xdr-1c7ff502-2ad4-4970-9d29-9210c6753138-4b956bcd.md) | 'Identifies a match for an XSS attack in the App Gateway WAF logs. The threshold value in the query ... | [`AGWFirewallLogs`](../tables/agwfirewalllogs.md) *(read)* |
| [Front Door Premium WAF - SQLi Detection](../content/azure-web-application-firewall-waf-front-door-premium-waf-sqli-detection-xdr-16da3a2a-af29-48a0-8606-d467c180fe18-58391f46.md) | 'Identifies a SQL Injection match on a request blocked by the managed anomaly-score threshold rule i... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Front Door Premium WAF - XSS Detection](../content/azure-web-application-firewall-waf-front-door-premium-waf-xss-detection-xdr-b7643904-5081-4920-917e-a559ddc3448f-c6acf62a.md) | 'Identifies an XSS match on a request blocked by the managed anomaly-score threshold rule in Prevent... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Microsoft Web Application Firewall (WAF) - gateway access events](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-gateway-access-events-9c1584c8.md) | Gain insights into your organization's Azure web application firewall (WAF). You will get visibility in to your application gateway access events. You can vi... | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [WebApplicationFirewallFirewallEvents](../content/azure-web-application-firewall-waf-webapplicationfirewallfirewallevents-fffe3907.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [WebApplicationFirewallOverview](../content/azure-web-application-firewall-waf-webapplicationfirewalloverview-724b5122.md) | Gain insights into your organization's Azure web application firewall (WAF). You will get a general overview of your application gateway firewall and applica... | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [WebApplicationFirewallWAFTypeEvents](../content/azure-web-application-firewall-waf-webapplicationfirewallwaftypeevents-bc7c447b.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`Event`](../tables/event.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Microsoft Web Application Firewall (WAF) - Azure WAF](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-azure-waf-a374c3f4-babb-5520-8832-366fe8bd6071-3ef66539.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)*<br>[`Event`](../tables/event.md) *(read)* |
| [Microsoft Web Application Firewall (WAF) - firewall events](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-firewall-events-da2b058d-fac5-5924-9e7f-da781ce9aa5b-60ee3825.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Microsoft Web Application Firewall (WAF) - gateway access events](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-gateway-access-events-8d7aabc2-f97c-5cfe-bd53-4f9478e1b4e8-05947172.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Microsoft Web Application Firewall (WAF) - overview](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-overview-b6b63aa4-e7c8-557a-b87a-2566588ed8cf-f67d59fa.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                        |
|-------------|--------------------------------|---------------------------------------------------------------------------|
| 3.2.3       | 19-04-2026                     | Updated **Analytic Rules** and **XDR Detections** to correlate WAF detections with anomaly-score blocks. |
| 3.2.2       | 17-04-2026                     | Added Defender XDR detections and workbooks for V3.1 packaging.           |
| 3.0.2       | 06-02-2025                     | Extracting transactionId_g and hostname_s from the AdditionalFields column using parse_json and Removing the now unavailable details_message_s and details_data_s fields from **Analytic Rules** App Gateway WAF - SQLi Detection and App Gateway WAF - XSS Detection.|
| 3.0.1       | 10-06-2024                     | Added new **Analytic Rules** [App Gateway WAF - SQLi Detection and App Gateway WAF - XSS Detection]    |  
| 3.0.0       | 21-12-2023                     | Added ResourceProvide condition as it is standard for Application Gateway WAF logs  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

