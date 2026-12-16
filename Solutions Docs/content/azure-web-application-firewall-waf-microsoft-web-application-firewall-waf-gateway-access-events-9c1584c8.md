# Microsoft Web Application Firewall (WAF) - gateway access events

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into your organization's Azure web application firewall (WAF). You will get visibility in to your application gateway access events. You can view anomalies and trends across received and sent data, client IP addresses, URL addresses and more, and drill down into details.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md) |
| **Content Version** | `1.2.0` |
| **Required Connectors** | [WAF](../connectors/waf.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Azure%20Web%20Application%20Firewall%20%28WAF%29/Workbooks/WebApplicationFirewallGatewayAccessEvents.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | WebApplicationFirewallGatewayAccessEventsWorkbook |
| **Title** | Microsoft Web Application Firewall (WAF) - gateway access events |
| **Provider** | Microsoft |
| **Version** | 1.2.0 |
| **Data Type Dependencies** | AzureDiagnostics |
| **Data Connector Dependencies** | WAF |
| **Logo** | waf_logo.svg |
| **Preview Images** | WAFGatewayAccessEventsBlack1.png, WAFGatewayAccessEventsBlack2.png, WAFGatewayAccessEventsWhite1.png, WAFGatewayAccessEventsWhite2.png |

## Alternative Source Locations

- [Workbooks/WebApplicationFirewallGatewayAccessEvents.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/WebApplicationFirewallGatewayAccessEvents.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | `ResourceType == "APPLICATIONGATEWAYS"` | ✗ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md)

