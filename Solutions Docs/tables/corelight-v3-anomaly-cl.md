# Corelight_v3_anomaly_CL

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

## Schema (62 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/Corelight_v3_anomaly_CL.json)

| Column Name | Type |
|:------------|:-----|
| anomaly_type | string |
| entity | string |
| entity_training_items | dynamic |
| history | real |
| history_days | long |
| ignorable | bool |
| item | string |
| item_assoc_entities | dynamic |
| item_assoc_entities_similarity | dynamic |
| item_score | real |
| nn10_entities | dynamic |
| nn10_entity_similarity | real |
| nn10_pred_items | dynamic |
| nn10_train_items | dynamic |
| nn1_entities | dynamic |
| nn1_entity_similarity | real |
| nn1_pred_items | dynamic |
| nn1_train_items | dynamic |
| nn2_entities | dynamic |
| nn2_entity_similarity | real |
| nn2_pred_items | dynamic |
| nn2_train_items | dynamic |
| nn3_entities | dynamic |
| nn3_entity_similarity | real |
| nn3_pred_items | dynamic |
| nn3_train_items | dynamic |
| nn4_entities | dynamic |
| nn4_entity_similarity | real |
| nn4_pred_items | dynamic |
| nn4_train_items | dynamic |
| nn5_entities | dynamic |
| nn5_entity_similarity | real |
| nn5_pred_items | dynamic |
| nn5_train_items | dynamic |
| nn6_entities | dynamic |
| nn6_entity_similarity | real |
| nn6_pred_items | dynamic |
| nn6_train_items | dynamic |
| nn7_entities | dynamic |
| nn7_entity_similarity | real |
| nn7_pred_items | dynamic |
| nn7_train_items | dynamic |
| nn8_entities | dynamic |
| nn8_entity_similarity | real |
| nn8_pred_items | dynamic |
| nn8_train_items | dynamic |
| nn9_entities | dynamic |
| nn9_entity_similarity | real |
| nn9_pred_items | dynamic |
| nn9_train_items | dynamic |
| original_entity | string |
| path | string |
| system_name | string |
| TimeGenerated | datetime |
| ts | datetime |
| Type | string |
| uid | string |
| use_case | string |
| use_case_description | string |
| usecase | string |
| usecase_description | string |
| write_ts | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Corelight](../solutions/corelight.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Corelight Connector Exporter](../connectors/corelightconnectorexporter.md) |  |

---

## Content Items Using This Table (1)

### Workbooks (1)

**In solution [Corelight](../solutions/corelight.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Corelight_Data_Insights](../content/corelight-corelight-data-insights-e22362fc.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [corelight_anomaly](../parsers/corelight-anomaly.md) | [Corelight](../solutions/corelight.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

