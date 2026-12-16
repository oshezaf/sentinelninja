# NetskopeEventsDLP_CL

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
- [Parsers](#parsers-using-this-table)

## Schema (61 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/NetskopeEventsDLP_CL.json)

| Column Name | Type |
|:------------|:-----|
| access_method | string |
| acting_user | string |
| activity | string |
| app | string |
| app_sessionid | string |
| assignee | string |
| bcc | string |
| cc | string |
| channel | string |
| classification | string |
| connectionid | string |
| created | int |
| destination_app | string |
| destination_instance_id | string |
| destination_site | string |
| device | string |
| dlp_file | string |
| dlp_incidentid | string |
| dlp_match_info | dynamic |
| dlp_parentid | string |
| dst_location | string |
| endpoint_policy_match | dynamic |
| endpoint_policy_match_desired_action | string |
| exposure | string |
| ext_labels | dynamic |
| file_lang | string |
| file_path | string |
| file_size | int |
| file_type | string |
| from_user | string |
| inline_dlp_match_info | dynamic |
| instance | string |
| instance_id | string |
| justification | string |
| latest_incidentid | string |
| md5 | string |
| modified | int |
| object | string |
| object_id | string |
| object_type | string |
| original_file_snapshot_id | string |
| owner | string |
| owner_pdl | string |
| record_type | string |
| referer | string |
| severity | string |
| shared_with | string |
| site | string |
| src_location | string |
| status | string |
| TimeGenerated | datetime |
| timestamp | int |
| title_s | string |
| to_user | string |
| true_obj_category | string |
| true_obj_type | string |
| url | string |
| usb_device | string |
| user | string |
| user_id | string |
| zip_file_id | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Netskopev2](../solutions/netskopev2.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Netskope Alerts and Events](../connectors/netskopealertsevents.md) |  |

---

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [NetskopeEventsDLP](../parsers/netskopeeventsdlp.md) | [Netskopev2](../solutions/netskopev2.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

