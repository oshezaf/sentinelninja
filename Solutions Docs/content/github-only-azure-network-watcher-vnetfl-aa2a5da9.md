# Azure Network Watcher-VnetFL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain deeper understanding of your organization's Azure network traffic by analyzing, and correlating Virtual Network flow logs. 
You can trace malicious traffic flows, and drill down into their protocols, source and destination IP addresses, machines, countries, and subnets. 
This workbook also helps you protect your network by identifying weak VNet rules.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/AzureNetworkWatcher-VnetFL.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | AzureNetworkWatcher-VnetFLWorkbook |
| **Title** | Azure Network Watcher-VnetFL |
| **Provider** | Microsoft |
| **Version** | 1.0 |
| **Data Type Dependencies** | NTANetAnalytics |
| **Logo** | networkwatcher_logo.svg |
| **Preview Images** | AzureNetworkWatcher-VNetFLWhite.png, AzureNetworkWatcher-VNetFLBlack.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`NTANetAnalytics`](../tables/ntanetanalytics.md) | `FlowDirection == "Inbound"`<br>`FlowType == "MaliciousFlow"`<br>`SubType == "FlowLog"` | ✓ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

