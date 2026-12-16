# AnomalyData

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

A workbook providing details, related Incident, and related Hunting Workbook for a specific Anomaly.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [SOC Handbook](../solutions/soc-handbook.md) |
| **Content Version** | `1.0.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SOC%20Handbook/Workbooks/AnomalyData.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | AnomalyDataWorkbook |
| **Title** | AnomalyData |
| **Provider** | Microsoft Sentinel Community |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | Anomalies |
| **Logo** | Azure_Sentinel.svg |
| **Preview Images** | AnomalyDataWorkbookWhite.png, AnomalyDataWorkbookBlack.png |

## Alternative Source Locations

- [Workbooks/AnomalyData.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/AnomalyData.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`Anomalies`](../tables/anomalies.md) | ✓ | ✓ | ✓ |
| [`HuntingBookmark`](../tables/huntingbookmark.md) | ✓ | ✗ | ✗ |
| [`SecurityAlert`](../tables/securityalert.md) | ✓ | ✗ | ✓ |
| [`SecurityIncident`](../tables/securityincident.md) | ✓ | ✗ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to SOC Handbook](../solutions/soc-handbook.md)

