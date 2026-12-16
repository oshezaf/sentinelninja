# DragosAlerts_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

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
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (26 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Dragos%5CData%20Connectors%5CDragosSiteStore_CCP/table.json)

| Column Name | Type |
|:------------|:-----|
| analyticEventId | string |
| analyticEventIndex | string |
| assets | dynamic |
| collectors | dynamic |
| content | string |
| count | int |
| createdAt | datetime |
| detectionQuads | dynamic |
| detectorId | string |
| firstSeenAt | datetime |
| id | int |
| lastSeenAt | datetime |
| matchedRuleIds | dynamic |
| notificationType | string |
| occurredAt | datetime |
| retained | bool |
| reviewed | bool |
| severity | int |
| source | string |
| sourceIdField | string |
| sourceIds | dynamic |
| sourceIndex | string |
| state | string |
| summary | string |
| threatInfo | dynamic |
| TimeGenerated | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Dragos](../solutions/dragos.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [ Dragos Notifications via Cloud Sitestore](../connectors/dragossitestoreccp.md) |  |

---

## Content Items Using This Table (1)

### Workbooks (1)

**In solution [Dragos](../solutions/dragos.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DragosNotificationsDashboard](../content/dragos-dragosnotificationsdashboard-128d4d6b.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [DragosPullNotificationsToSentinel](../parsers/dragospullnotificationstosentinel.md) | [Dragos](../solutions/dragos.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

