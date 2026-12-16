# Palo Alto overview

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights and comprehensive monitoring into Palo Alto firewalls by analyzing traffic and activities.
This workbook correlates all Palo Alto data with threat events to identify suspicious entities and relationships.
You can learn about trends across user and data traffic, and drill down into Palo Alto Wildfire and filter results.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.2.0` |
| **Required Connectors** | [CefAma](../connectors/cefama.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/PaloAltoOverview.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | PaloAltoOverviewWorkbook |
| **Title** | Palo Alto overview |
| **Provider** | Microsoft |
| **Version** | 1.2.0 |
| **Data Type Dependencies** | CommonSecurityLog |
| **Data Connector Dependencies** | CefAma |
| **Logo** | paloalto_logo.svg |
| **Preview Images** | PaloAltoOverviewWhite1.png, PaloAltoOverviewBlack1.png, PaloAltoOverviewWhite2.png, PaloAltoOverviewBlack2.png, PaloAltoOverviewWhite3.png, PaloAltoOverviewBlack3.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `Activity in "THREAT,TRAFFIC,Traffic"`<br>`DeviceAction in "alert,block-continue,block-url,continue"`<br>`DeviceAction !contains "block"`<br>`DeviceAction !contains "deny"`<br>`DeviceAction contains "block"`<br>`DeviceAction contains "deny"`<br>`DeviceEventClassID in "end,file,url,wildfire"`<br>`DeviceProduct has "PAN-OS"`<br>`DeviceVendor == "Palo Alto Networks"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

