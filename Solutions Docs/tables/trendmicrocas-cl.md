# TrendMicroCAS_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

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
- [Connectors](#connectors)

## Schema (30 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/TrendMicroCAS_CL.json)

| Column Name | Type |
|:------------|:-----|
| event_s | string |
| log_item_id_g | string |
| message_action_result_s | string |
| message_action_s | string |
| message_affected_user_s | string |
| message_detected_by_s | string |
| message_detection_time_t | datetime |
| message_detection_type_s | string |
| message_file_name_s | string |
| message_file_sha1_s | string |
| message_file_sha256_s | string |
| message_file_upload_time_t | datetime |
| message_location_s | string |
| message_mail_message_delivery_time_t | datetime |
| message_mail_message_file_name_s | string |
| message_mail_message_id_g | string |
| message_mail_message_recipient_d | real |
| message_mail_message_sender_s | string |
| message_mail_message_subject_s | string |
| message_mail_message_submit_time_t | datetime |
| message_ransomware_name_s | string |
| message_risk_level_s | string |
| message_scan_type_s | string |
| message_security_risk_name_s | string |
| message_triggered_dlp_template_d | real |
| message_triggered_policy_name_s | string |
| message_triggered_security_filter_s | string |
| message_virus_name_s | string |
| service_s | string |
| TimeGenerated | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Trend Micro Cloud App Security](../solutions/trend-micro-cloud-app-security.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Trend Micro Cloud App Security](../connectors/trendmicrocas.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

