# BETTER Mobile Threat Defense (MTD)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Workbook using the BETTER Mobile Threat Defense (MTD) connector, to give insights into your mobile devices, installed application and overall device security posture.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [BETTER Mobile Threat Defense (MTD)](../solutions/better-mobile-threat-defense-mtd.md) |
| **Content Version** | `1.1.0` |
| **Required Connectors** | [BetterMTD](../connectors/bettermtd.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/BETTER%20Mobile%20Threat%20Defense%20%28MTD%29/Workbooks/BETTER_MTD_Workbook.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | BETTERMTDWorkbook |
| **Title** | BETTER Mobile Threat Defense (MTD) |
| **Provider** | BETTER Mobile |
| **Version** | 1.1.0 |
| **Data Type Dependencies** | BetterMTDDeviceLog_CL, BetterMTDAppLog_CL, BetterMTDIncidentLog_CL, BetterMTDNetflowLog_CL |
| **Data Connector Dependencies** | BetterMTD |
| **Logo** | BETTER_MTD_logo.svg |
| **Preview Images** | BetterMTDWorkbookPreviewWhite1.png, BetterMTDWorkbookPreviewWhite2.png, BetterMTDWorkbookPreviewWhite3.png, BetterMTDWorkbookPreviewBlack1.png, BetterMTDWorkbookPreviewBlack2.png, BetterMTDWorkbookPreviewBlack3.png |

## Alternative Source Locations

- [Workbooks/BETTER_MTD_Workbook.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/BETTER_MTD_Workbook.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`BetterMTDAppLog_CL`](../tables/bettermtdapplog-cl.md) 🔶 |  | ✗ | ✓ | ✗ |
| [`BetterMTDDeviceLog_CL`](../tables/bettermtddevicelog-cl.md) |  | ✗ | ✓ | ✗ |
| [`BetterMTDIncidentLog_CL`](../tables/bettermtdincidentlog-cl.md) |  | ✗ | ✓ | ✗ |
| [`BetterMTDNetflowLog_CL`](../tables/bettermtdnetflowlog-cl.md) 🔶 |  | ✗ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to BETTER Mobile Threat Defense (MTD)](../solutions/better-mobile-threat-defense-mtd.md)

