# KELA_Monitor_Incidents_CL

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

## Schema (31 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KELAMonitor%5CData%20Connectors%5CKELAMonitor_ccf/KELAMonitor_Table.json)

| Column Name | Type |
|:------------|:-----|
| assets | dynamic |
| author | string |
| available_data | dynamic |
| bot_id | string |
| categories | dynamic |
| country | string |
| data_id | string |
| domain | string |
| email | string |
| feed_property_id | string |
| id | string |
| incidentType | string |
| infection_type | string |
| ip | string |
| isp | string |
| media | dynamic |
| password | string |
| password_type | string |
| port | int |
| resource | string |
| service | string |
| severity | int |
| source | string |
| source_url | string |
| sub_type | string |
| sub_type_description | string |
| tags | dynamic |
| text | string |
| TimeGenerated | datetime |
| user_actions | dynamic |
| username | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [KELAMonitor](../solutions/kelamonitor.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [KELA - Monitor Connector](../connectors/kelamonitorccfconnector.md) |  |

---

## Content Items Using This Table (1)

### Analytic Rules (1)

**In solution [KELAMonitor](../solutions/kelamonitor.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [KELA Monitor Unresolved Incident](../content/kelamonitor-kela-monitor-unresolved-incident-f160411a-0351-41d5-bc44-53fc6b0ffc13-e735faaf.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

