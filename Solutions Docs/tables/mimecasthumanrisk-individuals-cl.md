# MimecastHumanRisk_Individuals_CL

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

## Schema (23 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/MimecastHumanRisk_Individuals_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| AttackFactor | string |
| Attacks | dynamic |
| AttackScore | int |
| Behaviors | dynamic |
| Department | string |
| DisplayName | string |
| EmailAddress | string |
| FirstName | string |
| HumanRiskFactor | string |
| HumanRiskScore | int |
| IndividualId | string |
| JobTitle | string |
| LastName | string |
| Location | string |
| ManagerId | string |
| ManagerName | string |
| StartDateTime | datetime |
| TenantId | string |
| TenureMonths | int |
| TenureStatus | string |
| TimeGenerated | datetime |
| Type | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Mimecast](../solutions/mimecast.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Mimecast Human Risk (via Codeless Connector Framework)](../connectors/mimecasthumanriskccf.md) |  |

---

## Content Items Using This Table (1)

### Workbooks (1)

**In solution [Mimecast](../solutions/mimecast.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MimecastHumanRisk](../content/mimecast-mimecasthumanrisk-1d7281b5.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [MimecastHumanRiskIndividuals](../parsers/mimecasthumanriskindividuals.md) | [Mimecast](../solutions/mimecast.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

