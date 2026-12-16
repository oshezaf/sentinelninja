# Symantec ProxySG

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insight into Symantec ProxySG by analyzing, collecting and correlating proxy data.
This workbook provides visibility into ProxySG Access logs

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [SymantecProxySG](../solutions/symantecproxysg.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [SyslogAma](../connectors/syslogama.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SymantecProxySG/Workbooks/SymantecProxySG.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | SymantecProxySGWorkbook |
| **Title** | Symantec ProxySG |
| **Provider** | Symantec |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | Syslog |
| **Data Connector Dependencies** | SyslogAma |
| **Logo** | symantec_logo.svg |
| **Preview Images** | SymantecProxySGWhite.png, SymantecProxySGBlack.png |

## Alternative Source Locations

- [Workbooks/SymantecProxySG.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/SymantecProxySG.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`Syslog`](../tables/syslog.md) | `Computer == "datasource"`<br>`Facility == "local0"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to SymantecProxySG](../solutions/symantecproxysg.md)

