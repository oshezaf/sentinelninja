# Onapsis_Defend_CL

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

## Schema (68 columns)

**Source:** [Data Collection Rule definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Onapsis%20Defend/Data%20Connectors/Onapsis_PUSH_CCP/Onapsis_DCR.json)

| Column Name | Type |
|:------------|:-----|
| action | string |
| alarm_name | string |
| alarm_profile_id | real |
| alarm_profile_matches | string |
| anomaly_score | real |
| asset_name | string |
| category | string |
| client | string |
| column_bname | string |
| column_profile | string |
| confidence | real |
| created_at | datetime |
| destination_port | string |
| detected_compliance | string |
| downloaded_table | string |
| dst | string |
| erp_event_source | string |
| erp_host | string |
| erp_time | datetime |
| event_id | real |
| event_type | string |
| events | string |
| failed_ctls | string |
| fqdn | string |
| incident_detail | string |
| incident_name | string |
| incident_type | string |
| job_id | real |
| job_name | string |
| job_type | string |
| logline | string |
| matching_rule | string |
| modified | datetime |
| module_category | string |
| module_description | string |
| module_id | real |
| module_name | string |
| modules | string |
| org_id | real |
| osp_link | string |
| patch_applied | string |
| policy | string |
| policy_name | string |
| program_name | string |
| protocol | string |
| reason | string |
| result | string |
| rolecollection_name | string |
| root_cause | string |
| sap_sec_notes | string |
| severity | string |
| sid | string |
| solution | string |
| source_port | string |
| space_id | real |
| src | string |
| success | string |
| system_type | string |
| task_id | real |
| tenant | string |
| terminal_source | string |
| TimeGenerated | datetime |
| user | string |
| user_id | real |
| user_type | string |
| username | string |
| vulnerability_cvss | string |
| warning_ctls | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Onapsis Defend](../solutions/onapsis-defend.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Onapsis Defend Integration](../connectors/onapsis.md) |  |
| [Onapsis Defend: Integrate Unmatched SAP Threat Detection & Intel with Microsoft Sentinel](../connectors/onapsis.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

