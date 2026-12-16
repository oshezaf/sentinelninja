# Armorblox_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (28 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/Armorblox_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| app_name_s | string |
| attachment_list_s | string |
| Computer | string |
| date_t | datetime |
| external_senders_s | string |
| external_users_s | string |
| folder_categories_s | string |
| id_s | string |
| ManagementGroupName | string |
| MG | string |
| object_type_s | string |
| policy_names_s | string |
| priority_s | string |
| RawData | string |
| remediation_actions_s | string |
| research_status_s | string |
| resolution_state_s | string |
| SourceSystem | string |
| status_counts_done_count_s | string |
| status_counts_error_count_s | string |
| status_counts_process_count_s | string |
| tagged_b | bool |
| TenantId | string |
| TimeGenerated | datetime |
| title_s | string |
| Type | string |
| users_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Armorblox](../solutions/armorblox.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Armorblox](../connectors/armorblox.md) |  |

---

## Content Items Using This Table (2)

### Analytic Rules (1)

**In solution [Armorblox](../solutions/armorblox.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Armorblox Needs Review Alert](../content/armorblox-armorblox-needs-review-alert-322d4765-be6b-4868-9e3f-138a4f339dd6-4344e5d8.md) |  |

### Workbooks (1)

**In solution [Armorblox](../solutions/armorblox.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ArmorbloxOverview](../content/armorblox-armorbloxoverview-181ded5b.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

