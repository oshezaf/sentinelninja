# OracleWebLogicServer_CL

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
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (9 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/OracleWebLogicServer.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| Computer | string |
| ManagementGroupName | string |
| MG | string |
| RawData | string |
| SourceSystem | string |
| TenantId | string |
| TimeGenerated [UTC] | datetime |
| Type | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (2)

This table is used by the following solutions:

- [CustomLogsAma](../solutions/customlogsama.md)
- [OracleWebLogicServer](../solutions/oracleweblogicserver.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Custom logs via AMA](../connectors/customlogsviaama.md) |  |
| [[Deprecated] Oracle WebLogic Server](../connectors/oracleweblogicserver.md) |  |

---

## Content Items Using This Table (32)

### Analytic Rules (10)

**In solution [OracleWebLogicServer](../solutions/oracleweblogicserver.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Oracle - Command in URI](../content/oracleweblogicserver-oracle-command-in-uri-6ae36a5e-573f-11ec-bf63-0242ac130002-be93cbec.md) |  |
| [Oracle - Malicious user agent](../content/oracleweblogicserver-oracle-malicious-user-agent-51d050ee-5740-11ec-bf63-0242ac130002-7d04739d.md) |  |
| [Oracle - Multiple client errors from single IP](../content/oracleweblogicserver-oracle-multiple-client-errors-from-single-ip-41775080-5740-11ec-bf63-0242ac130002-336c64ba.md) |  |
| [Oracle - Multiple server errors from single IP](../content/oracleweblogicserver-oracle-multiple-server-errors-from-single-ip-268f4fde-5740-11ec-bf63-0242ac130002-6fc1a6eb.md) |  |
| [Oracle - Multiple user agents for single source](../content/oracleweblogicserver-oracle-multiple-user-agents-for-single-source-44c7d12a-573f-11ec-bf63-0242ac130002-2c896ca5.md) |  |
| [Oracle - Oracle WebLogic Exploit CVE-2021-2109](../content/oracleweblogicserver-oracle-oracle-weblogic-exploit-cve-2021-2109-67950168-5740-11ec-bf63-0242ac130002-0147f6e7.md) |  |
| [Oracle - Private IP in URL](../content/oracleweblogicserver-oracle-private-ip-in-url-153ce6d8-5740-11ec-bf63-0242ac130002-f7d8820f.md) |  |
| [Oracle - Put file and get file from same IP address](../content/oracleweblogicserver-oracle-put-file-and-get-file-from-same-ip-address-033e98d2-5740-11ec-bf63-0242ac130002-3a782d67.md) |  |
| [Oracle - Put suspicious file](../content/oracleweblogicserver-oracle-put-suspicious-file-edc2f2b4-573f-11ec-bf63-0242ac130002-ad5063a6.md) |  |
| [Oracle - Request to sensitive files](../content/oracleweblogicserver-oracle-request-to-sensitive-files-9cc9ed36-573f-11ec-bf63-0242ac130002-d086dba1.md) |  |

### Defender Custom Detections (10)

**In solution [OracleWebLogicServer](../solutions/oracleweblogicserver.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Oracle - Command in URI](../content/oracleweblogicserver-oracle-command-in-uri-xdr-6ae36a5e-573f-11ec-bf63-0242ac130002-93145bdb.md) |  |
| [Oracle - Malicious user agent](../content/oracleweblogicserver-oracle-malicious-user-agent-xdr-51d050ee-5740-11ec-bf63-0242ac130002-42529d5a.md) |  |
| [Oracle - Multiple client errors from single IP](../content/oracleweblogicserver-oracle-multiple-client-errors-from-single-ip-xdr-41775080-5740-11ec-bf63-0242ac130002-4723e27d.md) |  |
| [Oracle - Multiple server errors from single IP](../content/oracleweblogicserver-oracle-multiple-server-errors-from-single-ip-xdr-268f4fde-5740-11ec-bf63-0242ac130002-2f02b658.md) |  |
| [Oracle - Multiple user agents for single source](../content/oracleweblogicserver-oracle-multiple-user-agents-for-single-source-xdr-44c7d12a-573f-11ec-bf63-0242ac130002-e321df40.md) |  |
| [Oracle - Oracle WebLogic Exploit CVE-2021-2109](../content/oracleweblogicserver-oracle-oracle-weblogic-exploit-cve-2021-2109-xdr-67950168-5740-11ec-bf63-0242ac130002-20c038b8.md) |  |
| [Oracle - Private IP in URL](../content/oracleweblogicserver-oracle-private-ip-in-url-xdr-153ce6d8-5740-11ec-bf63-0242ac130002-9333074d.md) |  |
| [Oracle - Put file and get file from same IP address](../content/oracleweblogicserver-oracle-put-file-and-get-file-from-same-ip-address-xdr-033e98d2-5740-11ec-bf63-0242ac130002-9e321f1f.md) |  |
| [Oracle - Put suspicious file](../content/oracleweblogicserver-oracle-put-suspicious-file-xdr-edc2f2b4-573f-11ec-bf63-0242ac130002-cee38f17.md) |  |
| [Oracle - Request to sensitive files](../content/oracleweblogicserver-oracle-request-to-sensitive-files-xdr-9cc9ed36-573f-11ec-bf63-0242ac130002-81f7b9da.md) |  |

### Hunting Queries (10)

**In solution [OracleWebLogicServer](../solutions/oracleweblogicserver.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Oracle - Abnormal request size](../content/oracleweblogicserver-oracle-abnormal-request-size-419a91d4-5741-11ec-bf63-0242ac130002-e2be3c41.md) |  |
| [Oracle - Critical event severity](../content/oracleweblogicserver-oracle-critical-event-severity-877125e6-5779-11ec-bf63-0242ac130002-25c60ae0.md) |  |
| [Oracle - Error messages](../content/oracleweblogicserver-oracle-error-messages-41aec744-5778-11ec-bf63-0242ac130002-6a135c99.md) |  |
| [Oracle - Rare URLs requested](../content/oracleweblogicserver-oracle-rare-urls-requested-f917b23e-5740-11ec-bf63-0242ac130002-863f8177.md) |  |
| [Oracle - Rare user agents](../content/oracleweblogicserver-oracle-rare-user-agents-e6c42fe0-5740-11ec-bf63-0242ac130002-0304aefd.md) |  |
| [Oracle - Rare user agents with client errors](../content/oracleweblogicserver-oracle-rare-user-agents-with-client-errors-0a58d21c-5741-11ec-bf63-0242ac130002-02a76951.md) |  |
| [Oracle - Request to forbidden files](../content/oracleweblogicserver-oracle-request-to-forbidden-files-5c2f090d-2072-4ad9-a749-394593d7091b-bdd12128.md) |  |
| [Oracle - Top URLs client errors](../content/oracleweblogicserver-oracle-top-urls-client-errors-b89b3474-5740-11ec-bf63-0242ac130002-ea4c0610.md) |  |
| [Oracle - Top URLs server errors](../content/oracleweblogicserver-oracle-top-urls-server-errors-a5767caa-5740-11ec-bf63-0242ac130002-e3d9c452.md) |  |
| [Oracle - Top files requested by users with error](../content/oracleweblogicserver-oracle-top-files-requested-by-users-with-error-34d32bf0-5741-11ec-bf63-0242ac130002-c2e1d6cd.md) |  |

### Workbooks (1)

**In solution [OracleWebLogicServer](../solutions/oracleweblogicserver.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [OracleWorkbook](../content/oracleweblogicserver-oracleworkbook-2039f357.md) |  |

### Defender Workbooks (1)

**In solution [OracleWebLogicServer](../solutions/oracleweblogicserver.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Oracle WebLogic Server](../content/oracleweblogicserver-oracle-weblogic-server-c4fe915d-fba8-50bf-9095-ee4fb7319012-75e0b834.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [OracleWebLogicServerEvent](../parsers/oracleweblogicserverevent.md) | [OracleWebLogicServer](../solutions/oracleweblogicserver.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

