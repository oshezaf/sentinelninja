# Pulse Connect Secure

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insight into Pulse Secure VPN by analyzing, collecting and correlating vulnerability data.
This workbook provides visibility into user VPN activities

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Pulse Connect Secure](../solutions/pulse-connect-secure.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [SyslogAma](../connectors/syslogama.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Pulse%20Connect%20Secure/Workbooks/PulseConnectSecure.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | PulseConnectSecureWorkbook |
| **Title** | Pulse Connect Secure |
| **Provider** | Pulse Secure |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | Syslog |
| **Data Connector Dependencies** | SyslogAma |
| **Logo** | Azure_Sentinel.svg |
| **Preview Images** | PulseConnectSecureWhite.png, PulseConnectSecureBlack.png |

## Alternative Source Locations

- [Workbooks/PulseConnectSecure.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/PulseConnectSecure.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`Syslog`](../tables/syslog.md) | `Facility == "local7"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Pulse Connect Secure](../solutions/pulse-connect-secure.md)

