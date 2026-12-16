# Automation health

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Have a holistic overview of your automation health, gain insights about failures, correlate Microsoft Sentinel health with Logic Apps diagnostics logs and deep dive automation details per incident

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `2.0.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/AutomationHealth.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | AutomationHealth |
| **Title** | Automation health |
| **Provider** | Microsoft Sentinel Community |
| **Version** | 2.0.0 |
| **Data Type Dependencies** | SentinelHealth |
| **Logo** | Azure_Sentinel.svg |
| **Preview Images** | AutomationHealthBlack.png, AutomationHealthWhite.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | `ResourceProvider == "MICROSOFT.LOGIC"` | ✗ | ✗ | ✗ |
| [`SentinelHealth`](../tables/sentinelhealth.md) | `SentinelResourceType in "Automation rule,Playbook"` | ✓ | ✗ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

