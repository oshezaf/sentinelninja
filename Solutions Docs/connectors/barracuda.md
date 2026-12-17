# 🚫 [Deprecated] Barracuda Web Application Firewall via Legacy Agent

> 🚫 **Deprecated:** This connector has been deprecated and may be removed in future versions.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Workbooks/Images/Logos/barracuda_logo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `Barracuda` |
| **Publisher** | Microsoft |
| **Used in Solutions** | [Barracuda WAF](../solutions/barracuda-waf.md) |
| **Collection Method** | [AMA](../methods/ama.md) |
| **Connector Definition Files** | [template_Barracuda.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF/Data%20Connectors/template_Barracuda.json) |
| **Custom Log V1 Tables** | Yes 🔶 — ingests into tables with type-suffixed columns |

The Barracuda Web Application Firewall (WAF) connector allows you to easily connect your Barracuda logs with Microsoft Sentinel, to view dashboards, create custom alerts, and improve investigation. This gives you more insight into your organization’s network and improves your security operation capabilities.



[For more information >​](https://aka.ms/CEF-Barracuda)



<p><span style='color:red; font-weight:bold;'>NOTE</span>: This legacy agent data connector is deprecated. Microsoft recommends the Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework) connector available in this solution. The CCF connector collects appliance logs through REST API v3.2 into five custom tables, rather than CommonSecurityLog or barracuda_CL. Update queries and alerts before switching, verify CCF ingestion, and then disable overlapping legacy collection to avoid duplicate data and costs. For CEF-based collection, use the CEF via AMA connector from the Common Event Format solution. Barracuda WAF-as-a-Service is not supported by the CCF connector.</p>

## Additional Information

📖 **Vendor Documentation:** [Barracuda WAF Export Logs](https://campus.barracuda.com/product/webapplicationfirewall/doc/168300161/how-to-export-logs-from-the-barracuda-web-application-firewall) - How to configure syslog and log settings

## Tables Ingested

This connector ingests data into the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`Barracuda_CL`](../tables/barracuda-cl.md) 🔶 |  | ? | ✓ | ? |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `DeviceVendor == "Barracuda"` | ✓ | ✓ | ✓ |
| [`barracuda_CL`](../tables/barracuda-cl.md) 🔶 |  | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): read and write permissions are required.
- **Keys** (Workspace): read permissions to shared keys for the workspace are required. [See the documentation to learn more about workspace keys](https://docs.microsoft.com/azure/azure-monitor/platform/agent-windows#obtain-workspace-id-and-key).

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Migrate from the deprecated legacy agent connector**

Do not configure new deployments with the retired Log Analytics agent. Open the Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework) connector in this solution and follow its appliance setup instructions. Verify ingestion into the five custom tables and update existing queries and alerts before disabling overlapping legacy collection.

For CEF-based collection, install the Common Event Format solution and follow the [CEF via AMA setup instructions](https://learn.microsoft.com/azure/sentinel/connect-cef-syslog-ama). Do not disable shared forwarding used by other sources.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

