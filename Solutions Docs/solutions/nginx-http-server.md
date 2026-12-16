# Nginx

*Solution: NGINX HTTP Server*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="NGINX HTTP Server Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Network,Networking,DevOps |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2021-12-16 |
| **Last Updated** | 2026-11-04 |
| **Solution Folder** | [NGINX HTTP Server](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/NGINX%20HTTP%20Server) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-nginx) · Popularity: 🔵 Medium (60%) |
| **Pre-requisites** | [CustomLogsAma](customlogsama.md) |

The [NGINX](https://nginx.org/) HTTP Server data connector provides the capability to ingest [NGINX HTTP Server](https://nginx.org/#basic_http_features) events into Microsoft Sentinel. Refer to [NGINX Logs documentation](https://nginx.org/en/docs/http/ngx_http_log_module.html) for more information.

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

- [[Deprecated] NGINX HTTP Server](../connectors/nginxhttpserver.md) ⚠️

Connectors from dependency solutions:

- [Custom logs via AMA](../connectors/customlogsviaama.md) 🔶 *(dependency on [CustomLogsAma](customlogsama.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **16 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`JBossEvent_CL`](../tables/jbossevent-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`JuniperIDP_CL`](../tables/juniperidp-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`MarkLogicAudit_CL`](../tables/marklogicaudit-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`MongoDBAudit_CL`](../tables/mongodbaudit-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`NGINX_CL`](../tables/nginx-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency), [[Deprecated] NGINX HTTP Server](../connectors/nginxhttpserver.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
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
| [NGINX - Command in URI](../content/nginx-http-server-nginx-command-in-uri-d84739ce-2f46-4391-b25e-a2edbea19d7e-3ba09d43.md) | High | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Core Dump](../content/nginx-http-server-nginx-core-dump-9a7f5a97-354b-4eac-b407-a1cc7fc4b4ec-6203a6f6.md) | High | Impact | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Known malicious user agent](../content/nginx-http-server-nginx-known-malicious-user-agent-a10c6551-bbf2-492c-aa8a-fe6efd8c9cc1-c8ea7b2d.md) | High | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Multiple client errors from single IP address](../content/nginx-http-server-nginx-multiple-client-errors-from-single-ip-address-42771afe-edb3-4330-bc4a-abf6a5714454-a9f1d27f.md) | Medium | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Multiple server errors from single IP address](../content/nginx-http-server-nginx-multiple-server-errors-from-single-ip-address-b3ae0033-552e-4c3c-b493-3edffb4473bb-0700c1e8.md) | Medium | Impact, InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Multiple user agents for single source](../content/nginx-http-server-nginx-multiple-user-agents-for-single-source-83a0b48f-1cb7-4b4f-a018-23c3203a239b-831eaeeb.md) | Medium | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Private IP address in URL](../content/nginx-http-server-nginx-private-ip-address-in-url-1aa6bfed-f11b-402f-9007-0dccc1152ede-8b1bf9df.md) | Medium | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Put file and get file from same IP address](../content/nginx-http-server-nginx-put-file-and-get-file-from-same-ip-address-e04fa38e-9fb7-438d-887a-381d5dd235e6-e2c9edd8.md) | Medium | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Request to sensitive files](../content/nginx-http-server-nginx-request-to-sensitive-files-2141ef6c-d158-4d44-b739-b145a4c21947-563a14f1.md) | Medium | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Sql injection patterns](../content/nginx-http-server-nginx-sql-injection-patterns-3bac451d-f919-4c92-9be7-694990e0ca4b-5af0860e.md) | High | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [NGINX - Command in URI](../content/nginx-http-server-nginx-command-in-uri-xdr-d84739ce-2f46-4391-b25e-a2edbea19d7e-2e0403a8.md) | 'Detects command in URI' | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |
| [NGINX - Core Dump](../content/nginx-http-server-nginx-core-dump-xdr-9a7f5a97-354b-4eac-b407-a1cc7fc4b4ec-346636f7.md) | 'Detects a core dump of a crashing Nginx worker process, which could be a signal of a serious proble... | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |
| [NGINX - Known malicious user agent](../content/nginx-http-server-nginx-known-malicious-user-agent-xdr-a10c6551-bbf2-492c-aa8a-fe6efd8c9cc1-04e4f463.md) | 'Detects known malicious user agents' | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |
| [NGINX - Multiple client errors from single IP address](../content/nginx-http-server-nginx-multiple-client-errors-from-single-ip-address-xdr-42771afe-edb3-4330-bc4a-abf6a5714454-ca2b76e8.md) | 'Detects multiple client errors from one source in short timeframe' | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |
| [NGINX - Multiple server errors from single IP address](../content/nginx-http-server-nginx-multiple-server-errors-from-single-ip-address-xdr-b3ae0033-552e-4c3c-b493-3edffb4473bb-51569aa0.md) | 'Detects multiple server errors from one source in short timeframe' | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |
| [NGINX - Multiple user agents for single source](../content/nginx-http-server-nginx-multiple-user-agents-for-single-source-xdr-83a0b48f-1cb7-4b4f-a018-23c3203a239b-150bbacc.md) | 'Detects requests with different user agents from one source in short timeframe.' | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |
| [NGINX - Private IP address in URL](../content/nginx-http-server-nginx-private-ip-address-in-url-xdr-1aa6bfed-f11b-402f-9007-0dccc1152ede-2ced210b.md) | 'Detects requests to unusual URL' | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |
| [NGINX - Put file and get file from same IP address](../content/nginx-http-server-nginx-put-file-and-get-file-from-same-ip-address-xdr-e04fa38e-9fb7-438d-887a-381d5dd235e6-9fc56e22.md) | 'Detects put or get files from one source in short timeframe' | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |
| [NGINX - Request to sensitive files](../content/nginx-http-server-nginx-request-to-sensitive-files-xdr-2141ef6c-d158-4d44-b739-b145a4c21947-f7f29fba.md) | 'Detects request to sensitive files.' | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |
| [NGINX - Sql injection patterns](../content/nginx-http-server-nginx-sql-injection-patterns-xdr-3bac451d-f919-4c92-9be7-694990e0ca4b-6a89a3c4.md) | 'Detects possible sql injection patterns' | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [NGINX - Abnormal request size](../content/nginx-http-server-nginx-abnormal-request-size-930f8b54-3bef-11ec-8d3d-0242ac130003-1293beec.md) | Exfiltration, Collection | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Rare URLs requested](../content/nginx-http-server-nginx-rare-urls-requested-fd2ae5f6-3bea-11ec-8d3d-0242ac130003-186d0095.md) | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Rare files requested](../content/nginx-http-server-nginx-rare-files-requested-aaacb354-3bea-11ec-8d3d-0242ac130003-f6d57f25.md) | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Requests from bots and crawlers](../content/nginx-http-server-nginx-requests-from-bots-and-crawlers-39406080-fd5f-4236-99bf-7f26ea9a89d6-de346549.md) | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Requests to unexisting files](../content/nginx-http-server-nginx-requests-to-unexisting-files-51d7d596-3beb-11ec-8d3d-0242ac130003-6eb6a9c8.md) | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Top URLs client errors](../content/nginx-http-server-nginx-top-urls-client-errors-d8dd00ec-3bec-11ec-8d3d-0242ac130003-074d3e22.md) | Impact, InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Top URLs server errors](../content/nginx-http-server-nginx-top-urls-server-errors-58ad26ee-3bed-11ec-8d3d-0242ac130003-a5b070ac.md) | Impact, InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Top files requested](../content/nginx-http-server-nginx-top-files-requested-168428b8-3bec-11ec-8d3d-0242ac130003-f5e4b1a1.md) | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Top files with error requests](../content/nginx-http-server-nginx-top-files-with-error-requests-a7d4b6f2-3bec-11ec-8d3d-0242ac130003-30589f20.md) | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |
| [NGINX - Uncommon user agent strings](../content/nginx-http-server-nginx-uncommon-user-agent-strings-c8b5ce46-6f84-4944-ac89-ecaac8749b98-0734f87c.md) | InitialAccess | [`NGINX_CL`](../tables/nginx-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [NGINX](../content/nginx-http-server-nginx-b8b7e921.md) | - | [`NGINX_CL`](../tables/nginx-cl.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [NGINX HTTP Server](../content/nginx-http-server-nginx-http-server-3a4879a1-dfee-55fa-81d9-e906d9fe894c-5d72486a.md) | - | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [NGINXHTTPServer](../parsers/nginxhttpserver.md) | - | [`NGINX_CL`](../tables/nginx-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.2.2       |  02-11-2026                    | Added Defender XDR **Custom Detections** and **XDR Workbook** for NGINX HTTP Server migration, and repackaged the V3.1 solution. |
| 3.0.1       |  13-12-2024                    | Removed Deprecated **Data connector**       |
| 3.0.0       |  08-08-2024                    | Deprecating data connectors                 |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

