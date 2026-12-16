# F5 BIG-IP ASM

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into F5 BIG-IP Application Security Manager (ASM), by analyzing traffic and activities.
This workbook provides insight into F5's web application firewall events and identifies attack traffic patterns across multiple ASM instances as well as overall BIG-IP health.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [F5 Big-IP](../solutions/f5-big-ip.md) |
| **Content Version** | `1.1.0` |
| **Required Connectors** | [F5BigIp](../connectors/f5bigip.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/F5%20BIG-IP/Workbooks/F5Networks.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | F5NetworksWorkbook |
| **Title** | F5 BIG-IP ASM |
| **Provider** | F5 Networks |
| **Version** | 1.1.0 |
| **Data Type Dependencies** | F5Telemetry_LTM_CL, F5Telemetry_system_CL, F5Telemetry_ASM_CL |
| **Data Connector Dependencies** | F5BigIp |
| **Logo** | f5_logo.svg |
| **Preview Images** | F5White.png, F5Black.png |

## Alternative Source Locations

- [Workbooks/F5Networks.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/F5Networks.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`F5Telemetry_ASM_CL`](../tables/f5telemetry-asm-cl.md) 🔶 | ✗ | ✓ | ✗ |
| [`F5Telemetry_LTM_CL`](../tables/f5telemetry-ltm-cl.md) 🔶 | ✗ | ✓ | ✗ |
| [`F5Telemetry_system_CL`](../tables/f5telemetry-system-cl.md) 🔶 | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to F5 Big-IP](../solutions/f5-big-ip.md)

