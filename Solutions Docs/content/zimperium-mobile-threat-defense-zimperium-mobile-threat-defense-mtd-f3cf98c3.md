# Zimperium Mobile Threat Defense (MTD)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This workbook provides insights on Zimperium Mobile Threat Defense (MTD) threats and mitigations.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Zimperium Mobile Threat Defense](../solutions/zimperium-mobile-threat-defense.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [ZimperiumMtdAlerts](../connectors/zimperiummtdalerts.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Zimperium%20Mobile%20Threat%20Defense/Workbooks/ZimperiumWorkbooks.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | ZimperiumMTDWorkbook |
| **Title** | Zimperium Mobile Threat Defense (MTD) |
| **Provider** | Zimperium |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | ZimperiumThreatLog_CL, ZimperiumMitigationLog_CL |
| **Data Connector Dependencies** | ZimperiumMtdAlerts |
| **Logo** | ZIMPERIUM-logo_square2.svg |
| **Preview Images** | ZimperiumWhite.png, ZimperiumBlack.png |

## Alternative Source Locations

- [Workbooks/ZimperiumWorkbooks.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/ZimperiumWorkbooks.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`ZimperiumThreatLog_CL`](../tables/zimperiumthreatlog-cl.md) 🔶 | ✗ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Zimperium Mobile Threat Defense](../solutions/zimperium-mobile-threat-defense.md)

