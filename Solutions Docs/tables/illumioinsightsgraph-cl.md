# IllumioInsightsGraph_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)

## Schema (35 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Illumio%20Insight%5CData%20Connectors%5CIllumioInsightsGraph_CCP/table_IllumioInsightsGraph.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| DestCity | string | Destination City |
| DestCountry | string | Destination Country |
| DestIP | string | Destination IP |
| DestIsWellKnown | bool | Destination Severity |
| DestLabel | string | Illumio Label for Destination Resource ID |
| DestPort | int | Destination Port |
| DestRegion | string | Destination Region |
| DestResId | string | Destination Resource ID |
| DestThreatLevel | int | Destination Resource/IP threat Level |
| DestVnetId | string | Destination Vnet ID |
| FlowCount | int | Total Flows |
| IllumioTenantId | string | Illumio Assiged Tenant ID |
| IllumioUrl | string | Illumio URL for the Alert |
| Name | string | Alert Type |
| Port | int | Port used for the communication |
| Proto | string | Protocol used for the communication |
| ResourceInternalId | string | Internal Resource ID |
| ResourceTenantId | string | Resource Cloud Tenant ID |
| Service | string | Service used for the communication |
| SourceSystem | string | Source name |
| SrcCity | string | Source City |
| SrcCountry | string | Source Country |
| SrcIP | string | Source IP |
| SrcIsWellKnown | bool | Source Severity |
| SrcLabel | string | Illumio Label for Source Resource ID |
| SrcPort | int | Source Port |
| SrcRegion | string | Source Region |
| SrcResId | string | Source Resource ID |
| SrcThreatLevel | int | Source Resource/IP threat Level |
| SrcVnetId | string | Source Vnet ID |
| Status | string | Traffic Status |
| TimeGenerated | datetime | Ingested time for the log. |
| TotalReceivedBytes | int | Recieved Bytes |
| TotalSentBytes | int | Sent Bytes |
| UniqueId | string | uniquq traffic indentifier |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Illumio Insight](../solutions/illumio-insight.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Illumio Insights Graph](../connectors/sentinelillumioinsightsgraphccp.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

