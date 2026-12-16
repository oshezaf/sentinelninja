# ApacheHTTPServer_CL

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

## Schema (8 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/ApacheHTTPServer_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ItemId | string |
| _ResourceId | string |
| Computer | string |
| ItemId | string |
| RawData | string |
| ResourceId | string |
| TimeGenerated | datetime |
| Type | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (2)

This table is used by the following solutions:

- [ApacheHTTPServer](../solutions/apachehttpserver.md)
- [CustomLogsAma](../solutions/customlogsama.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[Deprecated] Apache HTTP Server](../connectors/apachehttpserver.md) |  |
| [Custom logs via AMA](../connectors/customlogsviaama.md) |  |

---

## Content Items Using This Table (32)

### Analytic Rules (10)

**In solution [ApacheHTTPServer](../solutions/apachehttpserver.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Apache - Apache 2.4.49 flaw CVE-2021-41773](../content/apachehttpserver-apache-apache-2.4.49-flaw-cve-2021-41773-767f9dc4-3b01-11ec-8d3d-0242ac130003-0ca20cc4.md) |  |
| [Apache - Command in URI](../content/apachehttpserver-apache-command-in-uri-54da6a42-3b00-11ec-8d3d-0242ac130003-e8de0502.md) |  |
| [Apache - Known malicious user agent](../content/apachehttpserver-apache-known-malicious-user-agent-e9edfe1c-3afd-11ec-8d3d-0242ac130003-2c4bafcb.md) |  |
| [Apache - Multiple client errors from single IP](../content/apachehttpserver-apache-multiple-client-errors-from-single-ip-15f5a956-3af9-11ec-8d3d-0242ac130003-cb481a14.md) |  |
| [Apache - Multiple server errors from single IP](../content/apachehttpserver-apache-multiple-server-errors-from-single-ip-1bf246a2-3af9-11ec-8d3d-0242ac130003-897fd531.md) |  |
| [Apache - Private IP in URL](../content/apachehttpserver-apache-private-ip-in-url-db5f16f0-3afe-11ec-8d3d-0242ac130003-fe445c48.md) |  |
| [Apache - Put suspicious file](../content/apachehttpserver-apache-put-suspicious-file-c5d69e46-3b00-11ec-8d3d-0242ac130003-6d3641ad.md) |  |
| [Apache - Request from private IP](../content/apachehttpserver-apache-request-from-private-ip-a0077556-3aff-11ec-8d3d-0242ac130003-aab89050.md) |  |
| [Apache - Request to sensitive files](../content/apachehttpserver-apache-request-to-sensitive-files-d1c52578-3afc-11ec-8d3d-0242ac130003-bde340ab.md) |  |
| [Apache - Requests to rare files](../content/apachehttpserver-apache-requests-to-rare-files-14d7e15e-3afb-11ec-8d3d-0242ac130003-4ca207f0.md) |  |

### Defender Custom Detections (10)

**In solution [ApacheHTTPServer](../solutions/apachehttpserver.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Apache - Apache 2.4.49 flaw CVE-2021-41773](../content/apachehttpserver-apache-apache-2.4.49-flaw-cve-2021-41773-xdr-767f9dc4-3b01-11ec-8d3d-0242ac130003-48bedf66.md) |  |
| [Apache - Command in URI](../content/apachehttpserver-apache-command-in-uri-xdr-54da6a42-3b00-11ec-8d3d-0242ac130003-c4b3bdaa.md) |  |
| [Apache - Known malicious user agent](../content/apachehttpserver-apache-known-malicious-user-agent-xdr-e9edfe1c-3afd-11ec-8d3d-0242ac130003-2ae03655.md) |  |
| [Apache - Multiple client errors from single IP](../content/apachehttpserver-apache-multiple-client-errors-from-single-ip-xdr-15f5a956-3af9-11ec-8d3d-0242ac130003-1f793d14.md) |  |
| [Apache - Multiple server errors from single IP](../content/apachehttpserver-apache-multiple-server-errors-from-single-ip-xdr-1bf246a2-3af9-11ec-8d3d-0242ac130003-972702ca.md) |  |
| [Apache - Private IP in URL](../content/apachehttpserver-apache-private-ip-in-url-xdr-db5f16f0-3afe-11ec-8d3d-0242ac130003-a65d69d9.md) |  |
| [Apache - Put suspicious file](../content/apachehttpserver-apache-put-suspicious-file-xdr-c5d69e46-3b00-11ec-8d3d-0242ac130003-f1ec33ec.md) |  |
| [Apache - Request from private IP](../content/apachehttpserver-apache-request-from-private-ip-xdr-a0077556-3aff-11ec-8d3d-0242ac130003-ce492583.md) |  |
| [Apache - Request to sensitive files](../content/apachehttpserver-apache-request-to-sensitive-files-xdr-d1c52578-3afc-11ec-8d3d-0242ac130003-8eb5da6c.md) |  |
| [Apache - Requests to rare files](../content/apachehttpserver-apache-requests-to-rare-files-xdr-14d7e15e-3afb-11ec-8d3d-0242ac130003-13a25042.md) |  |

### Hunting Queries (10)

**In solution [ApacheHTTPServer](../solutions/apachehttpserver.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Apache - Rare URLs requested](../content/apachehttpserver-apache-rare-urls-requested-4c1a164e-3ae9-11ec-8d3d-0242ac130003-e7e235de.md) |  |
| [Apache - Rare files requested](../content/apachehttpserver-apache-rare-files-requested-ae48a600-3ae9-11ec-8d3d-0242ac130003-154f06bb.md) |  |
| [Apache - Rare user agents](../content/apachehttpserver-apache-rare-user-agents-d2e85f1a-3ae8-11ec-8d3d-0242ac130003-af20410c.md) |  |
| [Apache - Rare user agents with client errors](../content/apachehttpserver-apache-rare-user-agents-with-client-errors-5ce3f2ed-0c81-407f-ae12-6ea00a6d9873-622d3504.md) |  |
| [Apache - Requests to unexisting files](../content/apachehttpserver-apache-requests-to-unexisting-files-017d1bee-3aea-11ec-8d3d-0242ac130003-99a9b641.md) |  |
| [Apache - Top Top files requested](../content/apachehttpserver-apache-top-top-files-requested-456ab502-38b8-11ec-8d3d-0242ac130003-b6051fd0.md) |  |
| [Apache - Top URLs with client errors](../content/apachehttpserver-apache-top-urls-with-client-errors-28961fc8-3892-11ec-8d3d-0242ac130003-c3caf0ed.md) |  |
| [Apache - Top URLs with server errors](../content/apachehttpserver-apache-top-urls-with-server-errors-ccdd22c6-3896-11ec-8d3d-0242ac130003-1ded7119.md) |  |
| [Apache - Top files requested with errors](../content/apachehttpserver-apache-top-files-requested-with-errors-afe13b7c-38b8-11ec-8d3d-0242ac130003-552d4bde.md) |  |
| [Apache - Unexpected Post Requests](../content/apachehttpserver-apache-unexpected-post-requests-c21ea046-3ae7-11ec-8d3d-0242ac130003-e7427332.md) |  |

### Workbooks (1)

**In solution [ApacheHTTPServer](../solutions/apachehttpserver.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ApacheHTTPServer](../content/apachehttpserver-apachehttpserver-112ebf76.md) |  |

### Defender Workbooks (1)

**In solution [ApacheHTTPServer](../solutions/apachehttpserver.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Apache HTTP Server](../content/apachehttpserver-apache-http-server-1162bc88-5ce6-521a-a76a-c8d1bfce91ee-b170437a.md) |  |

## Parsers Using This Table (2)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimWebSessionApacheHTTPServer](../asim/asimwebsessionapachehttpserver.md) | WebSession | Apache HTTP Server |  |

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [ApacheHTTPServer](../parsers/apachehttpserver.md) | [ApacheHTTPServer](../solutions/apachehttpserver.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

