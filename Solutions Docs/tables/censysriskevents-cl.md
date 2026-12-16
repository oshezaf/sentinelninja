# CensysRiskEvents_CL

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
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (36 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/CensysRiskEvents_CL.json)

| Column Name | Type |
|:------------|:-----|
| AssetHostname | string |
| AssetIp | string |
| AssetPort | int |
| AssetType | string |
| ChangeType | string |
| Confidence | real |
| CreatedAt | datetime |
| CveId | string |
| Description | string |
| EventId | string |
| Evidence | string |
| FirstDetectedAt | datetime |
| InsertedAt | datetime |
| LastDetectedAt | datetime |
| OccurredAt | datetime |
| PlatformUrl | string |
| RapidResponse | bool |
| Remediations | dynamic |
| ResolveReason | string |
| ResolveTime | datetime |
| RiskCategory | string |
| RiskInstanceId | string |
| RiskName | string |
| RiskTypeId | string |
| Score | real |
| ServicePort | int |
| ServiceProtocol | string |
| ServiceTransportProtocol | string |
| Severity | string |
| Status | string |
| SupplierDisplayName | string |
| SupplierId | string |
| Suppliers | dynamic |
| SupplyChainId | string |
| Tags | dynamic |
| TimeGenerated | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Censys Supplier Risk](../solutions/censys-supplier-risk.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Censys Supplier Risk (using Azure Functions)](../connectors/censyssrriskeventsfunction.md) |  |

---

## Content Items Using This Table (2)

### Analytic Rules (1)

**In solution [Censys Supplier Risk](../solutions/censys-supplier-risk.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Censys SR - Risk State Change](../content/censys-supplier-risk-censys-sr-risk-state-change-8a208922-5ef7-4721-ad8b-7f69e2163d79-b1e5f92b.md) |  |

### Workbooks (1)

**In solution [Censys Supplier Risk](../solutions/censys-supplier-risk.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CensysSupplierRisk](../content/censys-supplier-risk-censyssupplierrisk-2c0c2489.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [CensysRiskEvents](../parsers/censysriskevents.md) | [Censys Supplier Risk](../solutions/censys-supplier-risk.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

