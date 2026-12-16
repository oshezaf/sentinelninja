# Barracuda CloudGen FW

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into your Barracuda CloudGen Firewall by analyzing firewall operations and events.
This workbook provides insights into rule enforcement, network activities, including number of connections, top users, and helps you identify applications that are popular on your network.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Barracuda CloudGen Firewall](../solutions/barracuda-cloudgen-firewall.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [SyslogAma](../connectors/syslogama.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20CloudGen%20Firewall/Workbooks/Barracuda.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | BarracudaCloudFirewallWorkbook |
| **Title** | Barracuda CloudGen FW |
| **Provider** | Barracuda |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | CommonSecurityLog, Syslog |
| **Data Connector Dependencies** | SyslogAma |
| **Logo** | barracuda_logo.svg |
| **Preview Images** | BarracudaWhite1.png, BarracudaBlack1.png, BarracudaWhite2.png, BarracudaBlack2.png |

## Alternative Source Locations

- [Workbooks/Barracuda.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/Barracuda.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `found_not_selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

> ⚠️ **Not listed in Solution JSON:** This content item was discovered by scanning the solution folder but is not included in the official Solution JSON file. It may be a legacy item, under development, or excluded from the official solution package.

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `DeviceVendor == "Barracuda"` | ✓ | ✓ | ✓ |
| [`Perf`](../tables/perf.md) | `InstanceName == "BNGF"`<br>`ObjectName == "Connections_New"` | ✓ | ✗ | ✗ |
| [`Syslog`](../tables/syslog.md) | `ProcessName == "box_Firewall_Activity"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Barracuda CloudGen Firewall](../solutions/barracuda-cloudgen-firewall.md)

