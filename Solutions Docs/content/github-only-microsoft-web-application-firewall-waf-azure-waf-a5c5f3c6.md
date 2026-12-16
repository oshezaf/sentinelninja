# Microsoft Web Application Firewall (WAF) - Azure WAF

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into your organization's Azure web application firewall (WAF) across various services such as Azure Front Door Service and Application Gateway. You can view event triggers, full messages, attacks over time, among other data. Several aspects of the workbook are interactable to allow users to further understand their data

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.1.0` |
| **Required Connectors** | [WAF](../connectors/waf.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/WebApplicationFirewallWAFTypeEvents.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | WebApplicationFirewallWAFTypeEventsWorkbook |
| **Title** | Microsoft Web Application Firewall (WAF) - Azure WAF |
| **Provider** | Microsoft |
| **Version** | 1.1.0 |
| **Data Type Dependencies** | AzureDiagnostics |
| **Data Connector Dependencies** | WAF |
| **Logo** | webapplicationfirewall(WAF)_logo.svg |
| **Preview Images** | WAFFirewallWAFTypeEventsBlack1.PNG, WAFFirewallWAFTypeEventsBlack2.PNG, WAFFirewallWAFTypeEventsBlack3.PNG, WAFFirewallWAFTypeEventsBlack4.PNG, WAFFirewallWAFTypeEventsWhite1.png, WAFFirewallWAFTypeEventsWhite2.PNG, WAFFirewallWAFTypeEventsWhite3.PNG, WAFFirewallWAFTypeEventsWhite4.PNG |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | `Message contains "attack"` | ✗ | ✗ | ✗ |
| [`Event`](../tables/event.md) |  | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

