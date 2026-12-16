# Oracle WebLogic Server

*Solution: OracleWebLogicServer*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="OracleWebLogicServer Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | IT Operations |
| **Version** | 3.2.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-01-06 |
| **Last Updated** | 2026-11-03 |
| **Solution Folder** | [OracleWebLogicServer](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/OracleWebLogicServer) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-oracleweblogicserver) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [CustomLogsAma](customlogsama.md) |

The [Oracle](https://www.oracle.com/index.html) WebLogic Server solution for Microsoft Sentinel provides the capability to ingest [Oracle Web Logic Server](https://docs.oracle.com/en/middleware/standalone/weblogic-server/index.html) events into Microsoft Sentinel. Oracle WebLogic Server is a server for building and deploying enterprise Java EE applications with support for new features for lowering cost of operations, improving performance, enhancing scalability, and supporting the Oracle Applications portfolio.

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

- [[Deprecated] Oracle WebLogic Server](../connectors/oracleweblogicserver.md) ⚠️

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
| [`NGINX_CL`](../tables/nginx-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency), [[Deprecated] Oracle WebLogic Server](../connectors/oracleweblogicserver.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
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
| [Oracle - Command in URI](../content/oracleweblogicserver-oracle-command-in-uri-6ae36a5e-573f-11ec-bf63-0242ac130002-be93cbec.md) | High | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Malicious user agent](../content/oracleweblogicserver-oracle-malicious-user-agent-51d050ee-5740-11ec-bf63-0242ac130002-7d04739d.md) | High | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Multiple client errors from single IP](../content/oracleweblogicserver-oracle-multiple-client-errors-from-single-ip-41775080-5740-11ec-bf63-0242ac130002-336c64ba.md) | Medium | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Multiple server errors from single IP](../content/oracleweblogicserver-oracle-multiple-server-errors-from-single-ip-268f4fde-5740-11ec-bf63-0242ac130002-6fc1a6eb.md) | Medium | Impact, InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Multiple user agents for single source](../content/oracleweblogicserver-oracle-multiple-user-agents-for-single-source-44c7d12a-573f-11ec-bf63-0242ac130002-2c896ca5.md) | Medium | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Oracle WebLogic Exploit CVE-2021-2109](../content/oracleweblogicserver-oracle-oracle-weblogic-exploit-cve-2021-2109-67950168-5740-11ec-bf63-0242ac130002-0147f6e7.md) | High | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Private IP in URL](../content/oracleweblogicserver-oracle-private-ip-in-url-153ce6d8-5740-11ec-bf63-0242ac130002-f7d8820f.md) | Medium | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Put file and get file from same IP address](../content/oracleweblogicserver-oracle-put-file-and-get-file-from-same-ip-address-033e98d2-5740-11ec-bf63-0242ac130002-3a782d67.md) | Medium | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Put suspicious file](../content/oracleweblogicserver-oracle-put-suspicious-file-edc2f2b4-573f-11ec-bf63-0242ac130002-ad5063a6.md) | Medium | InitialAccess, Exfiltration | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Request to sensitive files](../content/oracleweblogicserver-oracle-request-to-sensitive-files-9cc9ed36-573f-11ec-bf63-0242ac130002-d086dba1.md) | High | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Oracle - Command in URI](../content/oracleweblogicserver-oracle-command-in-uri-xdr-6ae36a5e-573f-11ec-bf63-0242ac130002-93145bdb.md) | 'Detects command in URI' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |
| [Oracle - Malicious user agent](../content/oracleweblogicserver-oracle-malicious-user-agent-xdr-51d050ee-5740-11ec-bf63-0242ac130002-42529d5a.md) | 'Detects known malicious user agent strings' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |
| [Oracle - Multiple client errors from single IP](../content/oracleweblogicserver-oracle-multiple-client-errors-from-single-ip-xdr-41775080-5740-11ec-bf63-0242ac130002-4723e27d.md) | 'Detects multiple client errors from one source in short timeframe' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |
| [Oracle - Multiple server errors from single IP](../content/oracleweblogicserver-oracle-multiple-server-errors-from-single-ip-xdr-268f4fde-5740-11ec-bf63-0242ac130002-2f02b658.md) | 'Detects multiple server errors from one source in short timeframe' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |
| [Oracle - Multiple user agents for single source](../content/oracleweblogicserver-oracle-multiple-user-agents-for-single-source-xdr-44c7d12a-573f-11ec-bf63-0242ac130002-e321df40.md) | 'Detects requests with different user agents from one source in short timeframe.' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |
| [Oracle - Oracle WebLogic Exploit CVE-2021-2109](../content/oracleweblogicserver-oracle-oracle-weblogic-exploit-cve-2021-2109-xdr-67950168-5740-11ec-bf63-0242ac130002-20c038b8.md) | 'Detects exploitation of Oracle WebLogic vulnerability CVE-2021-2109' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |
| [Oracle - Private IP in URL](../content/oracleweblogicserver-oracle-private-ip-in-url-xdr-153ce6d8-5740-11ec-bf63-0242ac130002-9333074d.md) | 'Detects requests to unusual URL' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |
| [Oracle - Put file and get file from same IP address](../content/oracleweblogicserver-oracle-put-file-and-get-file-from-same-ip-address-xdr-033e98d2-5740-11ec-bf63-0242ac130002-9e321f1f.md) | 'Detects put or get files from one source in short timeframe' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |
| [Oracle - Put suspicious file](../content/oracleweblogicserver-oracle-put-suspicious-file-xdr-edc2f2b4-573f-11ec-bf63-0242ac130002-cee38f17.md) | 'Detects PUT or POST of suspicious file' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |
| [Oracle - Request to sensitive files](../content/oracleweblogicserver-oracle-request-to-sensitive-files-xdr-9cc9ed36-573f-11ec-bf63-0242ac130002-81f7b9da.md) | 'Detects request to sensitive files.' | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Oracle - Abnormal request size](../content/oracleweblogicserver-oracle-abnormal-request-size-419a91d4-5741-11ec-bf63-0242ac130002-e2be3c41.md) | Exfiltration, Collection | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Critical event severity](../content/oracleweblogicserver-oracle-critical-event-severity-877125e6-5779-11ec-bf63-0242ac130002-25c60ae0.md) | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Error messages](../content/oracleweblogicserver-oracle-error-messages-41aec744-5778-11ec-bf63-0242ac130002-6a135c99.md) | DefenseEvasion | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Rare URLs requested](../content/oracleweblogicserver-oracle-rare-urls-requested-f917b23e-5740-11ec-bf63-0242ac130002-863f8177.md) | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Rare user agents](../content/oracleweblogicserver-oracle-rare-user-agents-e6c42fe0-5740-11ec-bf63-0242ac130002-0304aefd.md) | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Rare user agents with client errors](../content/oracleweblogicserver-oracle-rare-user-agents-with-client-errors-0a58d21c-5741-11ec-bf63-0242ac130002-02a76951.md) | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Request to forbidden files](../content/oracleweblogicserver-oracle-request-to-forbidden-files-5c2f090d-2072-4ad9-a749-394593d7091b-bdd12128.md) | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Top URLs client errors](../content/oracleweblogicserver-oracle-top-urls-client-errors-b89b3474-5740-11ec-bf63-0242ac130002-ea4c0610.md) | Impact, InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Top URLs server errors](../content/oracleweblogicserver-oracle-top-urls-server-errors-a5767caa-5740-11ec-bf63-0242ac130002-e3d9c452.md) | Impact, InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |
| [Oracle - Top files requested by users with error](../content/oracleweblogicserver-oracle-top-files-requested-by-users-with-error-34d32bf0-5741-11ec-bf63-0242ac130002-c2e1d6cd.md) | InitialAccess | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [OracleWorkbook](../content/oracleweblogicserver-oracleworkbook-2039f357.md) | - | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Oracle WebLogic Server](../content/oracleweblogicserver-oracle-weblogic-server-c4fe915d-fba8-50bf-9095-ee4fb7319012-75e0b834.md) | - | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [OracleWebLogicServerEvent](../parsers/oracleweblogicserverevent.md) | - | [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                           |
|-------------|--------------------------------|------------------------------------------------------------------------------|
| 3.2.3       | 17-04-2026                     | Added **XDR Detections** and **XDR Workbooks** and repackaged **Solution** for Defender XDR migration |
| 3.0.2       | 23-12-2024                     | Removed Deprecated **Data connector**                                        |
| 3.0.1       | 09-08-2024                     | Deprecating data connectors                                                  |
| 3.0.0       | 15-12-2023                     | Updated the **Parser** field TreadId to ThreadId                             |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

