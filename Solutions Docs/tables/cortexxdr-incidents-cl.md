# CortexXDR_Incidents_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (43 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/CortexXDR_Incidents_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| aggregated_score_d | real |
| alert_categories_s | string |
| alert_count_d | real |
| alerts_grouping_status_s | string |
| assigned_user_mail_s | string |
| assigned_user_pretty_name_s | string |
| Computer | string |
| creation_time_d | real |
| critical_severity_alert_count_d | real |
| description_s | string |
| high_severity_alert_count_d | real |
| host_count_d | real |
| hosts_s | string |
| incident_id_s | string |
| incident_sources_s | string |
| low_severity_alert_count_d | real |
| ManagementGroupName | string |
| manual_description_s | string |
| manual_severity_s | string |
| med_severity_alert_count_d | real |
| MG | string |
| mitre_tactics_ids_and_names_s | string |
| mitre_techniques_ids_and_names_s | string |
| modification_time_d | real |
| notes_s | string |
| original_tags_s | string |
| predicted_score_d | real |
| RawData | string |
| resolve_comment_s | string |
| resolved_timestamp_d | real |
| severity_s | string |
| SourceSystem | string |
| starred_b | bool |
| status_s | string |
| tags_s | string |
| TenantId | string |
| TimeGenerated | datetime |
| Type | string |
| user_count_d | real |
| users_s | string |
| wildfire_hits_d | real |
| xdr_url_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md)

---

## Content Items Using This Table (3)

### Analytic Rules (3)

**In solution [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cortex XDR Incident - High](../content/palo-alto-cortex-xdr-cortex-xdr-incident-high-06263265-ff65-43ff-8b15-6ac82325a672-38ff1458.md) |  |
| [Cortex XDR Incident - Low](../content/palo-alto-cortex-xdr-cortex-xdr-incident-low-0d3fbeba-f9c9-40c7-9b71-8afb1816d7b2-8a53b87c.md) |  |
| [Cortex XDR Incident - Medium](../content/palo-alto-cortex-xdr-cortex-xdr-incident-medium-2e638f3d-611f-4281-81b1-1fd4aa240ffb-e5042f93.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [PaloAltoCortexXDR_Incidents](../parsers/paloaltocortexxdr-incidents.md) | [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

