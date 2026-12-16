# Azure DDoS Protection Workbook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This workbook visualizes security-relevant Azure DDoS events across several filterable panels. Offering a summary tab, metrics and a investigate tabs across multiple workspaces.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.2` |
| **Required Connectors** | [DDOS](../connectors/ddos.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/AzDDoSStandardWorkbook.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | AzureDDoSStandardProtection |
| **Title** | Azure DDoS Protection Workbook |
| **Provider** | Microsoft |
| **Version** | 1.0.2 |
| **Data Type Dependencies** | AzureDiagnostics |
| **Data Connector Dependencies** | DDOS |
| **Logo** | AzDDoS.svg |
| **Preview Images** | AzureDDoSWhite1.PNG, AzureDDoSBlack1.PNG, AzureDDoSWhite2.PNG, AzureDDoSBlack2.PNG, AzureDDoSWhite2.PNG, AzureDDoSBlack2.PNG |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | `Category in "DDoSMitigationFlowLogs,DDoSMitigationReports,DDoSProtectionNotifications"`<br>`Message == "Packet was forwarded to service"`<br>`Message startswith "Protocol violation"`<br>`Resource in ",{Resource:label}"` | ✗ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

