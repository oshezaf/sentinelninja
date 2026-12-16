# AI Analyst Darktrace Model Breach Summary

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

A workbook containing relevant KQL queries to help you visualise the data in model breaches from the Darktrace Connector

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [AI Analyst Darktrace](../solutions/ai-analyst-darktrace.md) |
| **Content Version** | `1.1.0` |
| **Required Connectors** | [Darktrace](../connectors/darktrace.md), [DarktraceAma](../connectors/darktraceama.md), [CefAma](../connectors/cefama.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/AI%20Analyst%20Darktrace/Workbooks/AIA-Darktrace.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | DarktraceSummaryWorkbook |
| **Title** | AI Analyst Darktrace Model Breach Summary |
| **Provider** | Darktrace |
| **Version** | 1.1.0 |
| **Data Type Dependencies** | CommonSecurityLog |
| **Data Connector Dependencies** | Darktrace, DarktraceAma, CefAma |
| **Logo** | Darktrace.svg |
| **Preview Images** | AIA-DarktraceSummaryWhite.png, AIA-DarktraceSummaryBlack.png |

## Alternative Source Locations

- [Workbooks/AIA-Darktrace.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/AIA-Darktrace.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `Activity !contains "saas"`<br>`Activity contains "Antigena"`<br>`Activity contains "Compliance"`<br>`Activity contains "iaas"`<br>`Activity contains "saas"`<br>`DestinationIP !startswith "10"`<br>`DestinationIP !startswith "172"`<br>`DestinationIP !startswith "192"`<br>`DeviceName contains "#"`<br>`DeviceProduct in "AI Analyst,Enterprise Immune System"`<br>`DeviceVendor == "Darktrace"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to AI Analyst Darktrace](../solutions/ai-analyst-darktrace.md)

