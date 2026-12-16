# Global Secure Access solution for Sentinel

*Solution: Global Secure Access*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/gsa.svg" alt="Global Secure Access Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access) |
| **Categories** | Identity |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2024-04-08 |
| **Last Updated** | 2026-10-28 |
| **Solution Folder** | [Global Secure Access](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Global%20Secure%20Access) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-globalsecureaccess) · Popularity: 🔵 Medium (68%) |

[Global Secure Access](https://aka.ms/GlobalSecureAccess) is a [domain solution](https://learn.microsoft.com/en-us/azure/sentinel/sentinel-solutions-catalog#domain-solutions) and does not include any data connectors. The content in this solution requires one of the product solutions below.

**Prerequisite:**

Install one or more of the listed solutions to unlock the value provided by this solution.
1. Microsoft Entra ID 

**Underlying Microsoft Technologies used:**

This solution depends on the following technologies, and some of these dependencies may either be in Preview state or might result in additional ingestion or operational costs:
1. Product solutions as described above


## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Tables Used

This solution queries **5 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`EnrichedMicrosoft365AuditLogs`](../tables/enrichedmicrosoft365auditlogs.md) | Defender Workbook, Workbooks |
| [`NetworkAccessGenerativeAIInsights`](../tables/networkaccessgenerativeaiinsights.md) | Defender Workbook, Workbooks |
| [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`OfficeActivity`](../tables/officeactivity.md) | Defender Workbook, Workbooks |
| [`SigninLogs`](../tables/signinlogs.md) | Defender Workbook, Workbooks |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | Analytics, Custom Detection |

## Content Items

This solution includes **20 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 7 |
| Custom Detection | 7 |
| Workbooks | 3 |
| Defender Workbook | 3 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [GSA - Detect Abnormal Deny Rate for Source to Destination IP](../content/global-secure-access-gsa-detect-abnormal-deny-rate-for-source-to-destination-ip-e3b6a9e7-4c3a-45e6-8baf-1d3bfa8e0c2b-aebab9fd.md) | Medium | InitialAccess, Exfiltration, CommandAndControl | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) |
| [GSA - Detect Connections Outside Operational Hours](../content/global-secure-access-gsa-detect-connections-outside-operational-hours-4c9f0a9e-44d7-4c9b-b7f0-f6a6e0d8f8fa-4e59bfee.md) | High | InitialAccess | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) |
| [GSA - Detect Protocol Changes for Destination Ports](../content/global-secure-access-gsa-detect-protocol-changes-for-destination-ports-f6a8d6a5-3e9f-47c8-a8d5-1b2b9d3b7d6a-c17b64bc.md) | Medium | DefenseEvasion, Exfiltration, CommandAndControl | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) |
| [GSA - Detect Source IP Scanning Multiple Open Ports](../content/global-secure-access-gsa-detect-source-ip-scanning-multiple-open-ports-82cfa6b9-5f7e-4b8b-8b2f-a63f21b7a7d1-5a266ab8.md) | Medium | Discovery | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) |
| [GSA - TI Domain Entity](../content/global-secure-access-gsa-ti-domain-entity-4ef07345-5d89-4f5b-9c64-a180d81a6176-c4743d20.md) | Medium | CommandAndControl | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [GSA - TI IP Entity](../content/global-secure-access-gsa-ti-ip-entity-3ebd25b1-6f54-49f9-b5a5-0246357ce4ca-9601350c.md) | Medium | CommandAndControl | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [GSA - TI URL Entity](../content/global-secure-access-gsa-ti-url-entity-347c6cb3-33d2-4753-b7f6-eab946a8cd51-ab57a79a.md) | Medium | CommandAndControl | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [GSA - Detect Abnormal Deny Rate for Source to Destination IP](../content/global-secure-access-gsa-detect-abnormal-deny-rate-for-source-to-destination-ip-xdr-e3b6a9e7-4c3a-45e6-8baf-1d3bfa8e0c2b-ddbbfc3f.md) | Identifies abnormal deny rate for specific source IP to destination IP based on the normal average a... | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) *(read)* |
| [GSA - Detect Connections Outside Operational Hours](../content/global-secure-access-gsa-detect-connections-outside-operational-hours-xdr-4c9f0a9e-44d7-4c9b-b7f0-f6a6e0d8f8fa-a99c1504.md) | This query identifies connections that occur outside of the defined operational hours. It helps in m... | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) *(read)* |
| [GSA - Detect Protocol Changes for Destination Ports](../content/global-secure-access-gsa-detect-protocol-changes-for-destination-ports-xdr-f6a8d6a5-3e9f-47c8-a8d5-1b2b9d3b7d6a-900e0f5b.md) | Identifies changes in the protocol used for specific destination ports, comparing the current runtim... | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) *(read)* |
| [GSA - Detect Source IP Scanning Multiple Open Ports](../content/global-secure-access-gsa-detect-source-ip-scanning-multiple-open-ports-xdr-82cfa6b9-5f7e-4b8b-8b2f-a63f21b7a7d1-1d17be78.md) | Identifies a source IP scanning multiple open ports on Global Secure Access Firewall. This can indic... | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) *(read)* |
| [GSA - TI Domain Entity](../content/global-secure-access-gsa-ti-domain-entity-xdr-4ef07345-5d89-4f5b-9c64-a180d81a6176-3984c7a4.md) | This query identifies Domain indicators of compromise (IOCs) from threat intelligence (TI) by search... | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [GSA - TI IP Entity](../content/global-secure-access-gsa-ti-ip-entity-xdr-3ebd25b1-6f54-49f9-b5a5-0246357ce4ca-9c5936d3.md) | This query identifies IP indicators of compromise (IOCs) from threat intelligence (TI) by searching ... | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [GSA - TI URL Entity](../content/global-secure-access-gsa-ti-url-entity-xdr-347c6cb3-33d2-4753-b7f6-eab946a8cd51-a006f269.md) | This query identifies URL indicators of compromise (IOCs) from threat intelligence (TI) by searching... | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [GSAM365EnrichedEvents](../content/global-secure-access-gsam365enrichedevents-b8162378.md) | - | [`EnrichedMicrosoft365AuditLogs`](../tables/enrichedmicrosoft365auditlogs.md)<br>[`NetworkAccessTraffic`](../tables/networkaccesstraffic.md)<br>[`OfficeActivity`](../tables/officeactivity.md) |
| [GSAMCPInsights](../content/global-secure-access-gsamcpinsights-87ae8ba3.md) | - | [`NetworkAccessGenerativeAIInsights`](../tables/networkaccessgenerativeaiinsights.md) |
| [GSANetworkTraffic](../content/global-secure-access-gsanetworktraffic-b1c45294.md) | - | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md)<br>[`SigninLogs`](../tables/signinlogs.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Enriched Microsoft 365 logs Workbook](../content/global-secure-access-enriched-microsoft-365-logs-workbook-9644d19f-1564-5c13-aa58-e18154a34367-d4d4eb8e.md) | - | [`EnrichedMicrosoft365AuditLogs`](../tables/enrichedmicrosoft365auditlogs.md) *(read)*<br>[`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) *(read)*<br>[`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [MCP Servers Dashboard](../content/global-secure-access-mcp-servers-dashboard-ce30d61e-8240-56d5-9776-1d73427c12cd-8934b0e6.md) | - | [`NetworkAccessGenerativeAIInsights`](../tables/networkaccessgenerativeaiinsights.md) *(read)* |
| [Network Traffic Insights](../content/global-secure-access-network-traffic-insights-6a3b856c-b1cc-5220-9e0c-2fb02c806c6e-f2d016ba.md) | - | [`NetworkAccessTraffic`](../tables/networkaccesstraffic.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                       |
|-------------|--------------------------------|------------------------------------------------------------------------------------------|
| 3.2.2       | 25-10-2026                     | Added Defender XDR Custom Detection **Analytic Rules** and migrated **Workbooks** to Defender XDR. |
| 3.0.4       | 15-04-2026                     | Updated workbooks to support the new Entra traffic type; Fixed regex in **GSA - TI URL Entity** analytic rule for correct URL indicator matching |
| 3.0.3       | 25-02-2026                     | Modified the query period for the Analytic Rule: [GSA - Detect Abnormal Deny Rate for Source to Destination IP] |
| 3.0.2       | 04-02-2026                     | Added new **Analytic Rules** |
| 3.0.1       | 16-09-2025                     | Made an update to the logic of the Abnormal Port-to-Protocol **Analytic Rule** |
| 3.0.0       | 01-08-2025                     | Updates to the workbook to improve the clarity and consistency of titles for visualizations |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

