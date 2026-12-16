# Snowflake_CL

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
- [Parsers](#parsers-using-this-table)

## Schema (75 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/Snowflake_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| BYTES_DELETED_d | real |
| BYTES_READ_FROM_RESULT_d | real |
| BYTES_SCANNED_d | real |
| BYTES_SENT_OVER_THE_NETWORK_d | real |
| BYTES_SPILLED_TO_LOCAL_STORAGE_d | real |
| BYTES_SPILLED_TO_REMOTE_STORAGE_d | real |
| BYTES_WRITTEN_d | real |
| BYTES_WRITTEN_TO_RESULT_d | real |
| CLIENT_IP_s | string |
| CLUSTER_NUMBER_d | real |
| COMPILATION_TIME_d | real |
| Computer | string |
| CREDITS_USED_CLOUD_SERVICES_d | real |
| DATABASE_ID_d | real |
| DATABASE_NAME_s | string |
| END_TIME_t | datetime |
| ERROR_CODE_s | string |
| ERROR_MESSAGE_s | string |
| EVENT_ID_d | real |
| EVENT_TIMESTAMP_t | datetime |
| EVENT_TYPE_s | string |
| EXECUTION_STATUS_s | string |
| EXECUTION_TIME_s | string |
| EXTERNAL_FUNCTION_TOTAL_INVOCATIONS_s | string |
| EXTERNAL_FUNCTION_TOTAL_RECEIVED_BYTES_s | string |
| EXTERNAL_FUNCTION_TOTAL_RECEIVED_ROWS_s | string |
| EXTERNAL_FUNCTION_TOTAL_SENT_BYTES_s | string |
| EXTERNAL_FUNCTION_TOTAL_SENT_ROWS_s | string |
| FIRST_AUTHENTICATION_FACTOR_s | string |
| INBOUND_DATA_TRANSFER_BYTES_s | string |
| IS_CLIENT_GENERATED_STATEMENT_b | bool |
| IS_SUCCESS_s | string |
| LIST_EXTERNAL_FILES_TIME_t | datetime |
| ManagementGroupName | string |
| MG | string |
| OUTBOUND_DATA_TRANSFER_BYTES_d | real |
| PARTITIONS_SCANNED_s | string |
| PARTITIONS_TOTAL_d | real |
| PERCENTAGE_SCANNED_FROM_CACHE_d | real |
| QUERY_ID_g | string |
| QUERY_LOAD_PERCENT_d | real |
| QUERY_TAG_s | string |
| QUERY_TEXT_s | string |
| QUERY_TYPE_s | string |
| QUEUED_OVERLOAD_TIME_d | real |
| QUEUED_PROVISIONING_TIME_d | real |
| QUEUED_REPAIR_TIME_d | real |
| RawData | string |
| RELATED_EVENT_ID_s | string |
| RELEASE_VERSION_s | string |
| REPORTED_CLIENT_TYPE_s | string |
| REPORTED_CLIENT_VERSION_s | string |
| ROLE_NAME_s | string |
| ROWS_DELETED_d | real |
| ROWS_INSERTED_d | real |
| ROWS_PRODUCED_d | real |
| ROWS_UNLOADED_s | string |
| ROWS_UPDATED_s | string |
| SCHEMA_ID_s | string |
| SCHEMA_NAME_s | string |
| SESSION_ID_d | real |
| source_table_s | string |
| SourceSystem | string |
| START_TIME_t | datetime |
| TenantId | string |
| TimeGenerated | datetime |
| TOTAL_ELAPSED_TIME_s | string |
| TRANSACTION_BLOCKED_TIME_s | string |
| Type | string |
| USER_NAME_s | string |
| WAREHOUSE_ID_s | string |
| WAREHOUSE_NAME_s | string |
| WAREHOUSE_SIZE_s | string |
| WAREHOUSE_TYPE_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Snowflake](../solutions/snowflake.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Snowflake](../connectors/snowflakedataconnector.md) |  |

---

## Content Items Using This Table (32)

### Analytic Rules (10)

**In solution [Snowflake](../solutions/snowflake.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Snowflake - Abnormal query process time](../content/snowflake-snowflake-abnormal-query-process-time-1376f5e5-855a-4f88-8591-19eba4575a0f-cec38277.md) |  |
| [Snowflake - Multiple failed queries](../content/snowflake-snowflake-multiple-failed-queries-5f8a81d9-7d27-4ff5-a0ce-4285ee02c2c8-558c4df2.md) |  |
| [Snowflake - Multiple login failures by user](../content/snowflake-snowflake-multiple-login-failures-by-user-e05cc333-d499-430f-907c-7f28a9e4d1b5-20cf8b77.md) |  |
| [Snowflake - Multiple login failures from single IP](../content/snowflake-snowflake-multiple-login-failures-from-single-ip-b7d22407-1391-4256-b09a-414a9719443c-3c21fedb.md) |  |
| [Snowflake - Possible data destraction](../content/snowflake-snowflake-possible-data-destraction-c2f93727-e4b0-4cb9-8f80-f52ebbd96ece-232a1869.md) |  |
| [Snowflake - Possible discovery activity](../content/snowflake-snowflake-possible-discovery-activity-09b8dfc7-87b0-4215-b34b-bab363d685cb-60c7f551.md) |  |
| [Snowflake - Possible privileges discovery activity](../content/snowflake-snowflake-possible-privileges-discovery-activity-627a4ff1-036b-4375-a9f9-288d5e1d7d37-fb25b66d.md) |  |
| [Snowflake - Query on sensitive or restricted table](../content/snowflake-snowflake-query-on-sensitive-or-restricted-table-f258fa0c-e26c-4e2b-94fb-88b6cef0ca6e-4abe0d65.md) |  |
| [Snowflake - Unusual query](../content/snowflake-snowflake-unusual-query-1dd1d9e5-3ebf-43cb-be07-6082d5eabe79-ce037070.md) |  |
| [Snowflake - User granted admin privileges](../content/snowflake-snowflake-user-granted-admin-privileges-5ed33eee-0ab6-4bf5-9e9b-6100db83d39a-6efd7f60.md) |  |

### Defender Custom Detections (10)

**In solution [Snowflake](../solutions/snowflake.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Snowflake - Abnormal query process time](../content/snowflake-snowflake-abnormal-query-process-time-xdr-1376f5e5-855a-4f88-8591-19eba4575a0f-b04a6c9d.md) |  |
| [Snowflake - Multiple failed queries](../content/snowflake-snowflake-multiple-failed-queries-xdr-5f8a81d9-7d27-4ff5-a0ce-4285ee02c2c8-7a7535b1.md) |  |
| [Snowflake - Multiple login failures by user](../content/snowflake-snowflake-multiple-login-failures-by-user-xdr-e05cc333-d499-430f-907c-7f28a9e4d1b5-a91163d4.md) |  |
| [Snowflake - Multiple login failures from single IP](../content/snowflake-snowflake-multiple-login-failures-from-single-ip-xdr-b7d22407-1391-4256-b09a-414a9719443c-edfd10c3.md) |  |
| [Snowflake - Possible data destraction](../content/snowflake-snowflake-possible-data-destraction-xdr-c2f93727-e4b0-4cb9-8f80-f52ebbd96ece-91ab5675.md) |  |
| [Snowflake - Possible discovery activity](../content/snowflake-snowflake-possible-discovery-activity-xdr-09b8dfc7-87b0-4215-b34b-bab363d685cb-1083af92.md) |  |
| [Snowflake - Possible privileges discovery activity](../content/snowflake-snowflake-possible-privileges-discovery-activity-xdr-627a4ff1-036b-4375-a9f9-288d5e1d7d37-7d8d8449.md) |  |
| [Snowflake - Query on sensitive or restricted table](../content/snowflake-snowflake-query-on-sensitive-or-restricted-table-xdr-f258fa0c-e26c-4e2b-94fb-88b6cef0ca6e-02574b5a.md) |  |
| [Snowflake - Unusual query](../content/snowflake-snowflake-unusual-query-xdr-1dd1d9e5-3ebf-43cb-be07-6082d5eabe79-26f7d080.md) |  |
| [Snowflake - User granted admin privileges](../content/snowflake-snowflake-user-granted-admin-privileges-xdr-5ed33eee-0ab6-4bf5-9e9b-6100db83d39a-7886a2d9.md) |  |

### Hunting Queries (10)

**In solution [Snowflake](../solutions/snowflake.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Snowflake - Credit consuming queries](../content/snowflake-snowflake-credit-consuming-queries-6e8315eb-86a0-4a15-925d-a36c29d13bbd-9287cd1e.md) |  |
| [Snowflake - Deleted databases](../content/snowflake-snowflake-deleted-databases-09cc7b43-2ea1-464f-a72c-2ec187405505-c3576198.md) |  |
| [Snowflake - Deleted tables](../content/snowflake-snowflake-deleted-tables-5736df91-ec99-4fb2-b162-a17607d20ee8-5bc16bd8.md) |  |
| [Snowflake - Failed logins](../content/snowflake-snowflake-failed-logins-b4a062d1-c95b-4b55-b984-a7efbc2e3a0f-8b684bf6.md) |  |
| [Snowflake - Privileged users' source IP addresses](../content/snowflake-snowflake-privileged-users'-source-ip-addresses-6aae5700-79da-4b41-98cc-f77bf7489f01-ba938487.md) |  |
| [Snowflake - Rarely used account](../content/snowflake-snowflake-rarely-used-account-fcc5f12b-bfa7-45f1-8722-a72eb77a5a4a-c2ce979f.md) |  |
| [Snowflake - Rarely used privileged users](../content/snowflake-snowflake-rarely-used-privileged-users-112311cc-6361-4c56-9520-1147371b01ac-d9dcdee8.md) |  |
| [Snowflake - Time consuming queries](../content/snowflake-snowflake-time-consuming-queries-8f8a8ac1-82aa-4569-b3ec-46dbf2676bf0-25538b42.md) |  |
| [Snowflake - Unknown query type](../content/snowflake-snowflake-unknown-query-type-98f57314-b6d3-4f3a-8e10-c691d8c946d5-c054f18f.md) |  |
| [Snowflake - Users' source IP addresses](../content/snowflake-snowflake-users'-source-ip-addresses-169b4c88-10f5-42c2-a45f-0959689ca22a-e121838b.md) |  |

### Workbooks (1)

**In solution [Snowflake](../solutions/snowflake.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Snowflake](../content/snowflake-snowflake-757ff347.md) |  |

### Defender Workbooks (1)

**In solution [Snowflake](../solutions/snowflake.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Snowflake](../content/snowflake-snowflake-0655465e-3100-5b02-a522-c05654cca0a6-0e200cd6.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [Snowflake](../parsers/snowflake.md) | [Snowflake](../solutions/snowflake.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

