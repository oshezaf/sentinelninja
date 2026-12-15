# MiroContentLogs_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)

## Schema (15 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Miro%5CData%20Connectors%5CMiroContentLogs_CCF/MiroContentLogs_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| actionTime | datetime | Timestamp when the action was performed |
| actionType | string | Type of action performed (create, update, delete, etc.) |
| actor | dynamic | User who performed the action, as returned by the API, in JSON format |
| actor_email | string | Email address of the user who performed the action |
| actor_id | string | Unique identifier of the user who performed the action |
| actor_name | string | Name of the user who performed the action |
| ai | dynamic | AI-related information about the action, as returned by the API, in JSON format |
| ai_assisted | bool | Whether the action was performed with AI assistance (ai.assisted) |
| contentId | string | Unique identifier of the content affected |
| id | string | Unique identifier of the content log event |
| itemId | string | Unique identifier of the item affected |
| itemType | string | Type of the content item |
| relationships | dynamic | Relationships of the content item in JSON format |
| state | dynamic | State information of the content item in JSON format |
| TimeGenerated | datetime | The timestamp (UTC) reflecting the time when the event was ingested |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Miro](../solutions/miro.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Miro Content Logs (Enterprise Plan + Enterprise Guard)](../connectors/mirocontentlogsdataconnector.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

