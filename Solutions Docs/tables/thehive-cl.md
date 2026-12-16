# TheHive_CL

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
- [Parsers](#parsers-using-this-table)

## Schema (34 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/TheHive_CL.json)

| Column Name | Type |
|:------------|:-----|
| base_b | bool |
| details_caseId_d | real |
| details_description_s | string |
| details_flag_b | bool |
| details_owner_s | string |
| details_severity_d | real |
| details_startDate_d | real |
| details_status_s | string |
| details_tags_s | string |
| details_title_s | string |
| details_tlp_d | real |
| iobject_updatedBy_s | string |
| object__type_s | string |
| object_caseId_d | real |
| object_createdAt_d | real |
| object_createdBy_s | string |
| object_description_s | string |
| object_flag_b | bool |
| object_id_s | string |
| object_owner_s | string |
| object_severity_d | real |
| object_startDate_d | real |
| object_status_s | string |
| object_tags_s | string |
| object_title_s | string |
| object_tlp_d | real |
| object_updatedAt_d | real |
| object_user_s | string |
| objectType_s | string |
| operation_s | string |
| requestId_s | string |
| rootId_s | string |
| startDate_d | real |
| TimeGenerated | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [TheHive](../solutions/thehive.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [TheHive Project - TheHive](../connectors/thehiveprojectthehive.md) |  |

---

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [TheHive](../parsers/thehive.md) | [TheHive](../solutions/thehive.md) ⚠️ |  |

> ⚠️ Parsers marked with ⚠️ are not listed in their Solution JSON file.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

