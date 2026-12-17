# Barracuda WAF Sentinel Solution

*Solution: Barracuda WAF*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Workbooks/Images/Logos/barracuda_logo.svg" alt="Barracuda WAF Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft |
| **Support Tier** | Community |
| **Support Link** | [https://github.com/Azure/Azure-Sentinel/issues](https://github.com/Azure/Azure-Sentinel/issues) |
| **Categories** | Security - Network |
| **Version** | 3.1.0 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-13 |
| **Solution Folder** | [Barracuda WAF](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/barracudanetworks.barracuda_waf_sentinel_solution) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Common Event Format](common-event-format.md) |

The [Barracuda WAF](https://www.barracuda.com/products/application-protection/web-application-firewall) solution ingests appliance web firewall, access, audit, system, and network firewall logs into Microsoft Sentinel.

**NOTE:** Microsoft recommends the new Codeless Connector Framework (CCF) connector using REST API v3.2. The legacy agent connector is deprecated. CCF uses five custom tables; existing CEF queries require migration. Disable overlapping collection after verifying CCF ingestion to avoid duplicate data and costs. WAF-as-a-Service is not supported.

**Underlying Microsoft Technologies used:**

Preview features and ingestion or operational costs may apply.

a. [Codeless Connector Framework](https://learn.microsoft.com/azure/sentinel/isv/create-codeless-connector)

b. [Azure Monitor Logs ingestion](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)

c. [CEF via AMA](https://learn.microsoft.com/azure/sentinel/connect-cef-syslog-ama)

**Additional Information**

📖 **Vendor Documentation:** [Barracuda WAF Export Logs](https://campus.barracuda.com/product/webapplicationfirewall/doc/168300161/how-to-export-logs-from-the-barracuda-web-application-firewall) - How to configure syslog and log settings

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [Common Event Format](common-event-format.md) |

## Data Connectors

This solution provides **2 data connector(s)**:

- [[Deprecated] Barracuda Web Application Firewall via Legacy Agent](../connectors/barracuda.md) 🔶
- [Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework)](../connectors/barracudawafccfconnector.md)

Connectors from dependency solutions:

- [Common Event Format (CEF)](../connectors/cef.md) *(dependency on [Common Event Format](common-event-format.md))*
- [Common Event Format (CEF) via AMA](../connectors/cefama.md) *(dependency on [Common Event Format](common-event-format.md))*

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **8 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`BarracudaWAFAccessLogs_CL`](../tables/barracudawafaccesslogs-cl.md) | [Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework)](../connectors/barracudawafccfconnector.md) | - |
| [`BarracudaWAFAuditLogs_CL`](../tables/barracudawafauditlogs-cl.md) | [Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework)](../connectors/barracudawafccfconnector.md) | - |
| [`BarracudaWAFNetworkFirewallLogs_CL`](../tables/barracudawafnetworkfirewalllogs-cl.md) | [Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework)](../connectors/barracudawafccfconnector.md) | - |
| [`BarracudaWAFSystemLogs_CL`](../tables/barracudawafsystemlogs-cl.md) | [Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework)](../connectors/barracudawafccfconnector.md) | - |
| [`BarracudaWAFWebFirewallLogs_CL`](../tables/barracudawafwebfirewalllogs-cl.md) | [Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework)](../connectors/barracudawafccfconnector.md) | - |
| [`Barracuda_CL`](../tables/barracuda-cl.md) 🔶 | [[Deprecated] Barracuda Web Application Firewall via Legacy Agent](../connectors/barracuda.md) | - |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | [Common Event Format (CEF)](../connectors/cef.md) (dependency), [Common Event Format (CEF) via AMA](../connectors/cefama.md) (dependency), [[Deprecated] Barracuda Web Application Firewall via Legacy Agent](../connectors/barracuda.md) | - |
| [`barracuda_CL`](../tables/barracuda-cl.md) 🔶 | [[Deprecated] Barracuda Web Application Firewall via Legacy Agent](../connectors/barracuda.md) | - |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **5 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Parsers | 5 |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [BarracudaWAFAccessLogs](../parsers/barracudawafaccesslogs.md) | - | [`BarracudaWAFAccessLogs_CL`](../tables/barracudawafaccesslogs-cl.md) *(read)* |
| [BarracudaWAFAuditLogs](../parsers/barracudawafauditlogs.md) | - | [`BarracudaWAFAuditLogs_CL`](../tables/barracudawafauditlogs-cl.md) *(read)* |
| [BarracudaWAFNetworkFirewallLogs](../parsers/barracudawafnetworkfirewalllogs.md) | - | [`BarracudaWAFNetworkFirewallLogs_CL`](../tables/barracudawafnetworkfirewalllogs-cl.md) *(read)* |
| [BarracudaWAFSystemLogs](../parsers/barracudawafsystemlogs.md) | - | [`BarracudaWAFSystemLogs_CL`](../tables/barracudawafsystemlogs-cl.md) *(read)* |
| [BarracudaWAFWebFirewallLogs](../parsers/barracudawafwebfirewalllogs.md) | - | [`BarracudaWAFWebFirewallLogs_CL`](../tables/barracudawafwebfirewalllogs-cl.md) *(read)* |

## Additional Documentation

> 📄 *Source: [Barracuda WAF/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF/README.md)*

This solution collects logs from Barracuda Web Application Firewall hardware and virtual appliances through REST API v3.2 using the Microsoft Sentinel Codeless Connector Framework (CCF). It does not require a log forwarder, agent, or Azure Functions.

Barracuda WAF-as-a-Service (WAAS) is **not supported** by the CCF connector. The CCF connector and the deprecated legacy agent connector are included in this single solution. Microsoft recommends the CCF connector for appliance REST API collection; CEF via AMA remains available through the dependent Common Event Format solution.

## Contents

- One customizable CCF connector with multi-appliance connections.
- Five REST API pollers, one for each log type, using five-minute query windows and offset pagination.
- A data collection rule (DCR), ingestion transformations, and five custom tables.
- Five query alias parsers.
- The deprecated legacy agent connector, retained for migration guidance.
- Generated deployment assets in [Package](./Package), including `mainTemplate.json`, `createUiDefinition.json`, and the versioned solution ZIP.

| Log type | Destination table | Query alias |
|---|---|---|
| Web firewall | `BarracudaWAFWebFirewallLogs_CL` | `BarracudaWAFWebFirewallLogs` |
| Access | `BarracudaWAFAccessLogs_CL` | `BarracudaWAFAccessLogs` |
| Audit | `BarracudaWAFAuditLogs_CL` | `BarracudaWAFAuditLogs` |
| System | `BarracudaWAFSystemLogs_CL` | `BarracudaWAFSystemLogs` |
| Network firewall | `BarracudaWAFNetworkFirewallLogs_CL` | `BarracudaWAFNetworkFirewallLogs` |

## Migrate from legacy collection

The legacy agent connector remains marked **[Deprecated]**. Do not configure new deployments with the retired Log Analytics agent.

1. Connect the appliance using the CCF connector below and verify all required log types.
2. Update queries, alerts, and workbooks that reference `CommonSecurityLog` or `barracuda_CL` to use the appropriate custom tables or query aliases. CCF does not migrate historical data or existing analytics automatically.
3. Disable overlapping legacy collection after verification to avoid duplicate ingestion and additional costs. Do not disable shared forwarding used by other sources.

For deployments that need CEF rather than the appliance REST API, use **CEF via AMA** from the **Common Event Format** solution. That dependency is retained; CCF itself does not require an agent or forwarder.

## Publishing identity

The solution source declares Microsoft publishing with `publisherId` `azuresentinel` and `offerId` `azure-sentinel-solution-barracuda-waf`. This differs from the historical `barracudanetworks.barracuda_web_application_firewall_mss` offer. Changing repository metadata does not transfer Marketplace ownership or automatically upgrade existing installations; publication and any transition from the historical offer require Marketplace coordination.

## Prerequisites


*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                             |
|-------------|--------------------------------|------------------------------------------------|
| 3.1.0       | 11-12-2026                     | Added the REST API v3.2 CCF **Data Connector** and five **Parsers**, with migration guidance for the deprecated legacy agent connector. Updated solution publishing metadata to Microsoft. |
| 3.0.0       | 09-07-2024                     | Deprecating data connectors.                   |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

