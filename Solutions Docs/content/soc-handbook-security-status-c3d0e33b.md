# Security Status

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This workbook gives an overview of Security Settings for VMs and Azure Arc.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [SOC Handbook](../solutions/soc-handbook.md) |
| **Content Version** | `1.3.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SOC%20Handbook/Workbooks/SecurityStatus.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | SecurityStatusWorkbook |
| **Title** | Security Status |
| **Provider** | Microsoft |
| **Version** | 1.3.0 |
| **Data Type Dependencies** | CommonSecurityLog, SecurityEvent, Syslog |
| **Logo** | Azure_Sentinel.svg |
| **Preview Images** | AzureSentinelSecurityStatusBlack.png, AzureSentinelSecurityStatusWhite.png |

## Alternative Source Locations

- [Workbooks/SecurityStatus.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/SecurityStatus.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) |  | ✓ | ✓ | ✓ |
| [`DnsEvents`](../tables/dnsevents.md) |  | ✓ | ✗ | ✓ |
| [`Perf`](../tables/perf.md) |  | ✓ | ✗ | ✗ |
| [`SecurityEvent`](../tables/securityevent.md) |  | ✓ | ✓ | ✓ |
| [`Syslog`](../tables/syslog.md) |  | ✓ | ✓ | ✓ |
| [`VMConnection`](../tables/vmconnection.md) |  | ✗ | ✗ | ✗ |
| [`W3CIISLog`](../tables/w3ciislog.md) |  | ✓ | ✗ | ✗ |
| [`WindowsFirewall`](../tables/windowsfirewall.md) |  | ✓ | ✗ | ✓ |
| [`WireData`](../tables/wiredata.md) |  | ✓ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to SOC Handbook](../solutions/soc-handbook.md)

