# RedSiftApiActivity_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)

## Schema (26 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Red%20Sift%5CData%20Connectors%5CRedSift_ccp/RedSift_ApiActivity_table.json)

| Column Name | Type |
|:------------|:-----|
| ActivityId | int |
| ActivityName | string |
| ActorUserEmail | string |
| ActorUserType | string |
| ActorUserUid | string |
| ApiOperation | string |
| CategoryName | string |
| CategoryUid | int |
| ClassName | string |
| ClassUid | int |
| EventService | string |
| EventSubcategory | string |
| EventTime | datetime |
| HttpUserAgent | string |
| Id | string |
| ProductName | string |
| ResourceType | string |
| ResourceValue | string |
| SchemaVersion | string |
| Severity | string |
| SeverityId | int |
| SiftId | string |
| SrcIp | string |
| TimeGenerated | datetime |
| TypeUid | int |
| UnmappedFields | dynamic |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Red Sift](../solutions/red-sift.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Red Sift Events (CCP Push)](../connectors/redsiftpush.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

