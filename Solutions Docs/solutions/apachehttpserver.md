# Apache Http Server

*Solution: ApacheHTTPServer*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Solutions/ApacheHTTPServer/Workbooks/Images/Logo/apache.svg" alt="ApacheHTTPServer Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | IT Operations |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2021-10-27 |
| **Last Updated** | 2026-11-04 |
| **Solution Folder** | [ApacheHTTPServer](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ApacheHTTPServer) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-apachehttpserver) · Popularity: ⚪ Very Low (4%) |
| **Pre-requisites** | [CustomLogsAma](customlogsama.md) |

The Apache HTTP Server solution provides the capability to ingest [Apache HTTP Server](https://httpd.apache.org/) events into Microsoft Sentinel. Refer to [Apache Logs documentation](https://httpd.apache.org/docs/2.4/logs.html) for more information.

 This solution is dependent on the Custom logs via AMA connector to collect the logs. The Custom logs solution will be installed as part of this solution installation. 

 **NOTE**: Microsoft recommends installation of Custom logs via AMA Connector. Legacy connector uses the Log Analytics agent which were deprecated on **Aug 31, 2024.** Using MMA and AMA on same machine can cause log duplication and extra ingestion cost [more details](https://learn.microsoft.com/azure/sentinel/ama-migrate?WT.mc_id=Portal-fx).

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [CustomLogsAma](customlogsama.md) |

## Data Connectors

This solution has **1 discovered data connector(s)⚠️** (not in Solution definition):

- [[Deprecated] Apache HTTP Server](../connectors/apachehttpserver.md) ⚠️

Connectors from dependency solutions:

- [Custom logs via AMA](../connectors/customlogsviaama.md) 🔶 *(dependency on [CustomLogsAma](customlogsama.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **16 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency), [[Deprecated] Apache HTTP Server](../connectors/apachehttpserver.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`JBossEvent_CL`](../tables/jbossevent-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`JuniperIDP_CL`](../tables/juniperidp-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`MarkLogicAudit_CL`](../tables/marklogicaudit-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`MongoDBAudit_CL`](../tables/mongodbaudit-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`NGINX_CL`](../tables/nginx-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`PostgreSQL_CL`](../tables/postgresql-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`SecurityBridgeLogs_CL`](../tables/securitybridgelogs-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`SquidProxy_CL`](../tables/squidproxy-cl.md) 🔶 | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`Tomcat_CL`](../tables/tomcat-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`VectraStream_CL`](../tables/vectrastream-cl.md) 🔶 | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`ZPA_CL`](../tables/zpa-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`meraki_CL`](../tables/meraki-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`vcenter_CL`](../tables/vcenter-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **33 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 10 |
| Custom Detection | 10 |
| Hunting Queries | 10 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Apache - Apache 2.4.49 flaw CVE-2021-41773](../content/apachehttpserver-apache-apache-2.4.49-flaw-cve-2021-41773-767f9dc4-3b01-11ec-8d3d-0242ac130003-0ca20cc4.md) | High | InitialAccess, LateralMovement | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Command in URI](../content/apachehttpserver-apache-command-in-uri-54da6a42-3b00-11ec-8d3d-0242ac130003-e8de0502.md) | High | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Known malicious user agent](../content/apachehttpserver-apache-known-malicious-user-agent-e9edfe1c-3afd-11ec-8d3d-0242ac130003-2c4bafcb.md) | High | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Multiple client errors from single IP](../content/apachehttpserver-apache-multiple-client-errors-from-single-ip-15f5a956-3af9-11ec-8d3d-0242ac130003-cb481a14.md) | Medium | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Multiple server errors from single IP](../content/apachehttpserver-apache-multiple-server-errors-from-single-ip-1bf246a2-3af9-11ec-8d3d-0242ac130003-897fd531.md) | Medium | Impact, InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Private IP in URL](../content/apachehttpserver-apache-private-ip-in-url-db5f16f0-3afe-11ec-8d3d-0242ac130003-fe445c48.md) | Medium | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Put suspicious file](../content/apachehttpserver-apache-put-suspicious-file-c5d69e46-3b00-11ec-8d3d-0242ac130003-6d3641ad.md) | Medium | InitialAccess, Exfiltration | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Request from private IP](../content/apachehttpserver-apache-request-from-private-ip-a0077556-3aff-11ec-8d3d-0242ac130003-aab89050.md) | Medium | Impact, InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Request to sensitive files](../content/apachehttpserver-apache-request-to-sensitive-files-d1c52578-3afc-11ec-8d3d-0242ac130003-bde340ab.md) | Medium | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Requests to rare files](../content/apachehttpserver-apache-requests-to-rare-files-14d7e15e-3afb-11ec-8d3d-0242ac130003-4ca207f0.md) | Medium | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Apache - Apache 2.4.49 flaw CVE-2021-41773](../content/apachehttpserver-apache-apache-2.4.49-flaw-cve-2021-41773-xdr-767f9dc4-3b01-11ec-8d3d-0242ac130003-48bedf66.md) | 'Detects using Apache 2.4.49 flaw CVE-2021-41773' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |
| [Apache - Command in URI](../content/apachehttpserver-apache-command-in-uri-xdr-54da6a42-3b00-11ec-8d3d-0242ac130003-c4b3bdaa.md) | 'Detects command in URI' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |
| [Apache - Known malicious user agent](../content/apachehttpserver-apache-known-malicious-user-agent-xdr-e9edfe1c-3afd-11ec-8d3d-0242ac130003-2ae03655.md) | 'Detects known malicious user agents' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |
| [Apache - Multiple client errors from single IP](../content/apachehttpserver-apache-multiple-client-errors-from-single-ip-xdr-15f5a956-3af9-11ec-8d3d-0242ac130003-1f793d14.md) | 'Detects multiple client errors from one source in short timeframe' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |
| [Apache - Multiple server errors from single IP](../content/apachehttpserver-apache-multiple-server-errors-from-single-ip-xdr-1bf246a2-3af9-11ec-8d3d-0242ac130003-972702ca.md) | 'Detects multiple server errors from one source in short timeframe' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |
| [Apache - Private IP in URL](../content/apachehttpserver-apache-private-ip-in-url-xdr-db5f16f0-3afe-11ec-8d3d-0242ac130003-a65d69d9.md) | 'Detects requests to unusual URL' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |
| [Apache - Put suspicious file](../content/apachehttpserver-apache-put-suspicious-file-xdr-c5d69e46-3b00-11ec-8d3d-0242ac130003-f1ec33ec.md) | 'Detects PUT or POST of suspicious file' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |
| [Apache - Request from private IP](../content/apachehttpserver-apache-request-from-private-ip-xdr-a0077556-3aff-11ec-8d3d-0242ac130003-ce492583.md) | 'Detects requests from private IP' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |
| [Apache - Request to sensitive files](../content/apachehttpserver-apache-request-to-sensitive-files-xdr-d1c52578-3afc-11ec-8d3d-0242ac130003-8eb5da6c.md) | 'Detects request to sensitive files.' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |
| [Apache - Requests to rare files](../content/apachehttpserver-apache-requests-to-rare-files-xdr-14d7e15e-3afb-11ec-8d3d-0242ac130003-13a25042.md) | 'Shows requests to rare files' | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Apache - Rare URLs requested](../content/apachehttpserver-apache-rare-urls-requested-4c1a164e-3ae9-11ec-8d3d-0242ac130003-e7e235de.md) | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Rare files requested](../content/apachehttpserver-apache-rare-files-requested-ae48a600-3ae9-11ec-8d3d-0242ac130003-154f06bb.md) | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Rare user agents](../content/apachehttpserver-apache-rare-user-agents-d2e85f1a-3ae8-11ec-8d3d-0242ac130003-af20410c.md) | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Rare user agents with client errors](../content/apachehttpserver-apache-rare-user-agents-with-client-errors-5ce3f2ed-0c81-407f-ae12-6ea00a6d9873-622d3504.md) | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Requests to unexisting files](../content/apachehttpserver-apache-requests-to-unexisting-files-017d1bee-3aea-11ec-8d3d-0242ac130003-99a9b641.md) | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Top Top files requested](../content/apachehttpserver-apache-top-top-files-requested-456ab502-38b8-11ec-8d3d-0242ac130003-b6051fd0.md) | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Top URLs with client errors](../content/apachehttpserver-apache-top-urls-with-client-errors-28961fc8-3892-11ec-8d3d-0242ac130003-c3caf0ed.md) | Impact, InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Top URLs with server errors](../content/apachehttpserver-apache-top-urls-with-server-errors-ccdd22c6-3896-11ec-8d3d-0242ac130003-1ded7119.md) | Impact, InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Top files requested with errors](../content/apachehttpserver-apache-top-files-requested-with-errors-afe13b7c-38b8-11ec-8d3d-0242ac130003-552d4bde.md) | InitialAccess | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |
| [Apache - Unexpected Post Requests](../content/apachehttpserver-apache-unexpected-post-requests-c21ea046-3ae7-11ec-8d3d-0242ac130003-e7427332.md) | Persistence, CommandAndControl | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ApacheHTTPServer](../content/apachehttpserver-apachehttpserver-112ebf76.md) | - | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Apache HTTP Server](../content/apachehttpserver-apache-http-server-1162bc88-5ce6-521a-a76a-c8d1bfce91ee-b170437a.md) | - | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ApacheHTTPServer](../parsers/apachehttpserver.md) | - | [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 |
|-------------|--------------------------------|--------------------------------------------------------------------|
| 3.2.2       | 03-11-2026                     | Added Defender XDR **Custom Detections** and **XDR Workbook** for Apache HTTP Server migration, and repackaged the V3.1 solution. |
| 3.0.3       | 23-09-2026                     | Updated the Workbook JSON and refreshed its description.           |
| 3.0.2       | 23-07-2026                     | Fixed **Parser** (ApacheHTTPServer) to correctly parse negative timezone offsets and honor the offset when setting EventStartTime |
| 3.0.1       | 05-12-2024                     | Removed Deprecated **Data connectors**                             |
| 3.0.0       | 13-08-2024                     | Deprecating data connectors                                        |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

