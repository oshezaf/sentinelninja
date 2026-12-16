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
- [Content Items](#content-items-using-this-table)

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

## Content Items Using This Table (10)

### Defender Custom Detections (10)

**In solution [Trend Micro Cloud App Security](../solutions/trend-micro-cloud-app-security.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Trend Micro CAS - DLP violation](../content/trend-micro-cloud-app-security-trend-micro-cas-dlp-violation-xdr-1ddeb8ad-cad9-4db4-b074-f9da003ca3ed-5254b53c.md) |  |
| [Trend Micro CAS - Infected user](../content/trend-micro-cloud-app-security-trend-micro-cas-infected-user-xdr-3649dfb8-a5ca-47dd-8965-cd2f633ca533-10b913f5.md) |  |
| [Trend Micro CAS - Multiple infected users](../content/trend-micro-cloud-app-security-trend-micro-cas-multiple-infected-users-xdr-65c2a6fe-ff7b-46b0-9278-61265f77f3bc-e6546c7a.md) |  |
| [Trend Micro CAS - Possible phishing mail](../content/trend-micro-cloud-app-security-trend-micro-cas-possible-phishing-mail-xdr-9e7b3811-d743-479c-a296-635410562429-59a54a71.md) |  |
| [Trend Micro CAS - Ransomware infection](../content/trend-micro-cloud-app-security-trend-micro-cas-ransomware-infection-xdr-0bec3f9a-dbe9-4b4c-9ff6-498d64bbef90-4b0c0f4e.md) |  |
| [Trend Micro CAS - Ransomware outbreak](../content/trend-micro-cloud-app-security-trend-micro-cas-ransomware-outbreak-xdr-38e043ce-a1fd-497b-8d4f-ce5ca2db90cd-97b00abf.md) |  |
| [Trend Micro CAS - Suspicious filename](../content/trend-micro-cloud-app-security-trend-micro-cas-suspicious-filename-xdr-52c4640a-1e2b-4155-b69e-e1869c9a57c9-ccbca6d0.md) |  |
| [Trend Micro CAS - Threat detected and not blocked](../content/trend-micro-cloud-app-security-trend-micro-cas-threat-detected-and-not-blocked-xdr-c8e2ad52-bd5f-4f74-a2f7-6c3ab8ba687a-a32d8537.md) |  |
| [Trend Micro CAS - Unexpected file on file share](../content/trend-micro-cloud-app-security-trend-micro-cas-unexpected-file-on-file-share-xdr-de54f817-f338-46bf-989b-4e016ea6b71b-a5a75bba.md) |  |
| [Trend Micro CAS - Unexpected file via mail](../content/trend-micro-cloud-app-security-trend-micro-cas-unexpected-file-via-mail-xdr-201fd2d1-9131-4b29-bace-ce5d19f3e4ee-4cd02e45.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

