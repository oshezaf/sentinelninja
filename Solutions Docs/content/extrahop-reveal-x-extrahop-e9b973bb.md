# ExtraHop

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into ExtraHop Reveal(x) detections by analyzing traffic and activities.
This workbook provides an overview of security detections in your organization's network, including high-risk detections and top participants.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [ExtraHop Reveal(x)](../solutions/extrahop-reveal-x.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [ExtraHopNetworks](../connectors/extrahopnetworks.md), [ExtraHopNetworksAma](../connectors/extrahopnetworksama.md), [CefAma](../connectors/cefama.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ExtraHop%20Reveal%28x%29/Workbooks/ExtraHopDetectionSummary.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | ExtraHopDetectionSummaryWorkbook |
| **Title** | ExtraHop |
| **Provider** | ExtraHop Networks |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | CommonSecurityLog |
| **Data Connector Dependencies** | ExtraHopNetworks, ExtraHopNetworksAma, CefAma |
| **Logo** | extrahop_logo.svg |
| **Preview Images** | ExtrahopWhite.png, ExtrahopBlack.png |

## Alternative Source Locations

- [Workbooks/ExtraHopDetectionSummary.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/ExtraHopDetectionSummary.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `DeviceVendor == "ExtraHop"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to ExtraHop Reveal(x)](../solutions/extrahop-reveal-x.md)

