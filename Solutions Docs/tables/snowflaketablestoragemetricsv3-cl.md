# SnowflakeTableStorageMetricsV3_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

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
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (32 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Snowflake%5CData%20Connectors%5CSnowflakeLogs_ccp/SnowflakeTableStorageMetricsV3_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| ActiveBytes | string | Storage consumed by the table's active data, in bytes. |
| ArchiveStorageColdActiveBytes | string | Active data held in cold archive storage, in bytes. |
| ArchiveStorageColdEarlyDeletionPenaltyBytes | string | Volume charged as an early deletion penalty in cold archive storage, in bytes. |
| ArchiveStorageColdFailsafeBytes | string | Fail-safe data held in cold archive storage, in bytes. |
| ArchiveStorageColdTimeTravelBytes | string | Time Travel data held in cold archive storage, in bytes. |
| ArchiveStorageCoolActiveBytes | string | Active data held in cool archive storage, in bytes. |
| ArchiveStorageCoolEarlyDeletionPenaltyBytes | string | Volume charged as an early deletion penalty in cool archive storage, in bytes. |
| ArchiveStorageCoolFailsafeBytes | string | Fail-safe data held in cool archive storage, in bytes. |
| ArchiveStorageCoolTimeTravelBytes | string | Time Travel data held in cool archive storage, in bytes. |
| CatalogCreated | string | Time the containing database was created. |
| CatalogDropped | string | Time the containing database was dropped, if applicable. |
| CloneGroupId | string | Identifier shared by tables that are clones of one another. |
| Comment | string | Free-text comment recorded against the table. |
| Deleted | string | Whether the table has been dropped. |
| FailsafeBytes | string | Storage retained in Fail-safe for the table, in bytes. |
| Id | string | Internal identifier of the table these storage metrics describe. |
| InstanceId | string | Identifier of the instance the table belongs to. |
| IsTransient | string | Whether the table is transient and therefore has no Fail-safe period. |
| RetainedForCloneBytes | string | Storage retained because clones still reference the data, in bytes. |
| SchemaCreated | string | Time the containing schema was created. |
| SchemaDropped | string | Time the containing schema was dropped, if applicable. |
| SnowflakeAccountIdentifier | string | Snowflake account identifier configured for this connection; hard-coded on every record so it can be differentiated. |
| TableCatalog | string | Database containing the table. |
| TableCatalogId | string | Internal identifier of the database containing the table. |
| TableCreated | string | Time the table was created. |
| TableDropped | string | Time the table was dropped, if applicable. |
| TableEnteredFailsafe | string | Time the table's data entered Fail-safe. |
| TableName | string | Name of the table these storage metrics describe. |
| TableSchema | string | Schema containing the table. |
| TableSchemaId | string | Internal identifier of the schema containing the table. |
| TimeGenerated | datetime | Time the record was ingested into the workspace; set by the data collection rule at ingestion, not the Snowflake event time. |
| TimeTravelBytes | string | Storage retained for Time Travel on the table, in bytes. |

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
| [Snowflake (via Codeless Connector Framework)](../connectors/snowflakeconnector.md) |  |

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

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

