# NGINX_CL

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

## Schema (2 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/NGINX_CL.json)

| Column Name | Type |
|:------------|:-----|
| RawData | string |
| TimeGenerated | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (2)

This table is used by the following solutions:

- [CustomLogsAma](../solutions/customlogsama.md)
- [NGINX HTTP Server](../solutions/nginx-http-server.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Custom logs via AMA](../connectors/customlogsviaama.md) |  |
| [[Deprecated] NGINX HTTP Server](../connectors/nginxhttpserver.md) |  |

---

## Content Items Using This Table (32)

### Analytic Rules (10)

**In solution [NGINX HTTP Server](../solutions/nginx-http-server.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [NGINX - Command in URI](../content/nginx-http-server-nginx-command-in-uri-d84739ce-2f46-4391-b25e-a2edbea19d7e-3ba09d43.md) |  |
| [NGINX - Core Dump](../content/nginx-http-server-nginx-core-dump-9a7f5a97-354b-4eac-b407-a1cc7fc4b4ec-6203a6f6.md) |  |
| [NGINX - Known malicious user agent](../content/nginx-http-server-nginx-known-malicious-user-agent-a10c6551-bbf2-492c-aa8a-fe6efd8c9cc1-c8ea7b2d.md) |  |
| [NGINX - Multiple client errors from single IP address](../content/nginx-http-server-nginx-multiple-client-errors-from-single-ip-address-42771afe-edb3-4330-bc4a-abf6a5714454-a9f1d27f.md) |  |
| [NGINX - Multiple server errors from single IP address](../content/nginx-http-server-nginx-multiple-server-errors-from-single-ip-address-b3ae0033-552e-4c3c-b493-3edffb4473bb-0700c1e8.md) |  |
| [NGINX - Multiple user agents for single source](../content/nginx-http-server-nginx-multiple-user-agents-for-single-source-83a0b48f-1cb7-4b4f-a018-23c3203a239b-831eaeeb.md) |  |
| [NGINX - Private IP address in URL](../content/nginx-http-server-nginx-private-ip-address-in-url-1aa6bfed-f11b-402f-9007-0dccc1152ede-8b1bf9df.md) |  |
| [NGINX - Put file and get file from same IP address](../content/nginx-http-server-nginx-put-file-and-get-file-from-same-ip-address-e04fa38e-9fb7-438d-887a-381d5dd235e6-e2c9edd8.md) |  |
| [NGINX - Request to sensitive files](../content/nginx-http-server-nginx-request-to-sensitive-files-2141ef6c-d158-4d44-b739-b145a4c21947-563a14f1.md) |  |
| [NGINX - Sql injection patterns](../content/nginx-http-server-nginx-sql-injection-patterns-3bac451d-f919-4c92-9be7-694990e0ca4b-5af0860e.md) |  |

### Defender Custom Detections (10)

**In solution [NGINX HTTP Server](../solutions/nginx-http-server.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NGINX - Command in URI](../content/nginx-http-server-nginx-command-in-uri-xdr-d84739ce-2f46-4391-b25e-a2edbea19d7e-2e0403a8.md) |  |
| [NGINX - Core Dump](../content/nginx-http-server-nginx-core-dump-xdr-9a7f5a97-354b-4eac-b407-a1cc7fc4b4ec-346636f7.md) |  |
| [NGINX - Known malicious user agent](../content/nginx-http-server-nginx-known-malicious-user-agent-xdr-a10c6551-bbf2-492c-aa8a-fe6efd8c9cc1-04e4f463.md) |  |
| [NGINX - Multiple client errors from single IP address](../content/nginx-http-server-nginx-multiple-client-errors-from-single-ip-address-xdr-42771afe-edb3-4330-bc4a-abf6a5714454-ca2b76e8.md) |  |
| [NGINX - Multiple server errors from single IP address](../content/nginx-http-server-nginx-multiple-server-errors-from-single-ip-address-xdr-b3ae0033-552e-4c3c-b493-3edffb4473bb-51569aa0.md) |  |
| [NGINX - Multiple user agents for single source](../content/nginx-http-server-nginx-multiple-user-agents-for-single-source-xdr-83a0b48f-1cb7-4b4f-a018-23c3203a239b-150bbacc.md) |  |
| [NGINX - Private IP address in URL](../content/nginx-http-server-nginx-private-ip-address-in-url-xdr-1aa6bfed-f11b-402f-9007-0dccc1152ede-2ced210b.md) |  |
| [NGINX - Put file and get file from same IP address](../content/nginx-http-server-nginx-put-file-and-get-file-from-same-ip-address-xdr-e04fa38e-9fb7-438d-887a-381d5dd235e6-9fc56e22.md) |  |
| [NGINX - Request to sensitive files](../content/nginx-http-server-nginx-request-to-sensitive-files-xdr-2141ef6c-d158-4d44-b739-b145a4c21947-f7f29fba.md) |  |
| [NGINX - Sql injection patterns](../content/nginx-http-server-nginx-sql-injection-patterns-xdr-3bac451d-f919-4c92-9be7-694990e0ca4b-6a89a3c4.md) |  |

### Hunting Queries (10)

**In solution [NGINX HTTP Server](../solutions/nginx-http-server.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [NGINX - Abnormal request size](../content/nginx-http-server-nginx-abnormal-request-size-930f8b54-3bef-11ec-8d3d-0242ac130003-1293beec.md) |  |
| [NGINX - Rare URLs requested](../content/nginx-http-server-nginx-rare-urls-requested-fd2ae5f6-3bea-11ec-8d3d-0242ac130003-186d0095.md) |  |
| [NGINX - Rare files requested](../content/nginx-http-server-nginx-rare-files-requested-aaacb354-3bea-11ec-8d3d-0242ac130003-f6d57f25.md) |  |
| [NGINX - Requests from bots and crawlers](../content/nginx-http-server-nginx-requests-from-bots-and-crawlers-39406080-fd5f-4236-99bf-7f26ea9a89d6-de346549.md) |  |
| [NGINX - Requests to unexisting files](../content/nginx-http-server-nginx-requests-to-unexisting-files-51d7d596-3beb-11ec-8d3d-0242ac130003-6eb6a9c8.md) |  |
| [NGINX - Top URLs client errors](../content/nginx-http-server-nginx-top-urls-client-errors-d8dd00ec-3bec-11ec-8d3d-0242ac130003-074d3e22.md) |  |
| [NGINX - Top URLs server errors](../content/nginx-http-server-nginx-top-urls-server-errors-58ad26ee-3bed-11ec-8d3d-0242ac130003-a5b070ac.md) |  |
| [NGINX - Top files requested](../content/nginx-http-server-nginx-top-files-requested-168428b8-3bec-11ec-8d3d-0242ac130003-f5e4b1a1.md) |  |
| [NGINX - Top files with error requests](../content/nginx-http-server-nginx-top-files-with-error-requests-a7d4b6f2-3bec-11ec-8d3d-0242ac130003-30589f20.md) |  |
| [NGINX - Uncommon user agent strings](../content/nginx-http-server-nginx-uncommon-user-agent-strings-c8b5ce46-6f84-4944-ac89-ecaac8749b98-0734f87c.md) |  |

### Workbooks (1)

**In solution [NGINX HTTP Server](../solutions/nginx-http-server.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [NGINX](../content/nginx-http-server-nginx-b8b7e921.md) |  |

### Defender Workbooks (1)

**In solution [NGINX HTTP Server](../solutions/nginx-http-server.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NGINX HTTP Server](../content/nginx-http-server-nginx-http-server-3a4879a1-dfee-55fa-81d9-e906d9fe894c-5d72486a.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [NGINXHTTPServer](../parsers/nginxhttpserver.md) | [NGINX HTTP Server](../solutions/nginx-http-server.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

