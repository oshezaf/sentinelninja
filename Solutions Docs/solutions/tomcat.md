# Apache Tomcat

*Solution: Tomcat*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Tomcat Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | DevOps,Application |
| **Version** | 3.0.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-01-31 |
| **Last Updated** | 2026-10-13 |
| **Solution Folder** | [Tomcat](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Tomcat) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-apachetomcat) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [CustomLogsAma](customlogsama.md) |

The Apache Tomcat solution provides the capability to ingest [Apache Tomcat](http://tomcat.apache.org/) events into Microsoft Sentinel. Refer to [Apache Tomcat documentation](http://tomcat.apache.org/tomcat-10.0-doc/logging.html) for more information.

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

- [[Deprecated] Apache Tomcat](../connectors/apachetomcat.md) ⚠️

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
| [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`PostgreSQL_CL`](../tables/postgresql-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`SecurityBridgeLogs_CL`](../tables/securitybridgelogs-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`SquidProxy_CL`](../tables/squidproxy-cl.md) 🔶 | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`Tomcat_CL`](../tables/tomcat-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency), [[Deprecated] Apache Tomcat](../connectors/apachetomcat.md) | Analytics, Hunting, Workbooks |
| [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`VectraStream_CL`](../tables/vectrastream-cl.md) 🔶 | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`ZPA_CL`](../tables/zpa-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`meraki_CL`](../tables/meraki-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`vcenter_CL`](../tables/vcenter-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **23 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Hunting Queries | 11 |
| Analytic Rules | 10 |
| Workbooks | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Tomcat - Commands in URI](../content/tomcat-tomcat-commands-in-uri-91f59cea-486f-11ec-81d3-0242ac130003-51da8e60.md) | High | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Known malicious user agent](../content/tomcat-tomcat-known-malicious-user-agent-5e77a818-5825-4ff6-a901-80891c4774d1-d27417cd.md) | High | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Multiple client errors from single IP address](../content/tomcat-tomcat-multiple-client-errors-from-single-ip-address-4fa66058-4870-11ec-81d3-0242ac130003-b533ed85.md) | Medium | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Multiple empty requests from same IP](../content/tomcat-tomcat-multiple-empty-requests-from-same-ip-7c9a1026-4872-11ec-81d3-0242ac130003-09e46852.md) | Medium | InitialAccess, Impact | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Multiple server errors from single IP address](../content/tomcat-tomcat-multiple-server-errors-from-single-ip-address-de9df79c-4872-11ec-81d3-0242ac130003-69e7967d.md) | Medium | Impact, InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Put file and get file from same IP address](../content/tomcat-tomcat-put-file-and-get-file-from-same-ip-address-103d5ada-4874-11ec-81d3-0242ac130003-797d1317.md) | Medium | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Request from localhost IP address](../content/tomcat-tomcat-request-from-localhost-ip-address-a45dd6ea-4874-11ec-81d3-0242ac130003-60f83877.md) | Medium | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Request to sensitive files](../content/tomcat-tomcat-request-to-sensitive-files-0c851bd4-4875-11ec-81d3-0242ac130003-4714e77e.md) | High | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Server errors after multiple requests from same IP](../content/tomcat-tomcat-server-errors-after-multiple-requests-from-same-ip-875da588-4875-11ec-81d3-0242ac130003-45171295.md) | Medium | Impact, InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Sql injection patterns](../content/tomcat-tomcat-sql-injection-patterns-ce84741e-4875-11ec-81d3-0242ac130003-c09472fa.md) | High | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Tomcat - Abnormal request size](../content/tomcat-tomcat-abnormal-request-size-d5e1eb24-487a-11ec-81d3-0242ac130003-b206dce0.md) | Exfiltration, Collection | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Catalina errors](../content/tomcat-tomcat-catalina-errors-7be944be-487f-11ec-81d3-0242ac130003-ea5fabf7.md) | DefenseEvasion | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Rare URLs requested](../content/tomcat-tomcat-rare-urls-requested-ed6686b4-4880-11ec-81d3-0242ac130003-da74a267.md) | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Rare files requested](../content/tomcat-tomcat-rare-files-requested-c2e8ad40-4880-11ec-81d3-0242ac130003-e159f787.md) | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Rare user agents with client errors](../content/tomcat-tomcat-rare-user-agents-with-client-errors-033d672c-4882-11ec-81d3-0242ac130003-43b7e6bf.md) | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Rare user agents with server errors](../content/tomcat-tomcat-rare-user-agents-with-server-errors-2be563f0-4882-11ec-81d3-0242ac130003-10a3a303.md) | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Request to forbidden file](../content/tomcat-tomcat-request-to-forbidden-file-72ae8a54-4879-11ec-81d3-0242ac130003-4b51809c.md) | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Top URLs client errors](../content/tomcat-tomcat-top-urls-client-errors-60725e58-4881-11ec-81d3-0242ac130003-bc4e910b.md) | Impact, InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Top URLs server errors](../content/tomcat-tomcat-top-urls-server-errors-919725a4-4881-11ec-81d3-0242ac130003-5c154233.md) | Impact, InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Top files with error requests](../content/tomcat-tomcat-top-files-with-error-requests-191bd49e-4881-11ec-81d3-0242ac130003-ec63d37a.md) | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |
| [Tomcat - Uncommon user agent strings](../content/tomcat-tomcat-uncommon-user-agent-strings-d214c244-4881-11ec-81d3-0242ac130003-cf441f7a.md) | InitialAccess | [`Tomcat_CL`](../tables/tomcat-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Tomcat](../content/tomcat-tomcat-588ba946.md) | - | [`Tomcat_CL`](../tables/tomcat-cl.md) |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [TomcatEvent](../parsers/tomcatevent.md) | - | [`Tomcat_CL`](../tables/tomcat-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                  |
|-------------|--------------------------------|-------------------------------------------------------------------------------------|
| 3.0.2       | 10-09-2026                     | Fixed the API version issue |
| 3.0.1       | 09-12-2024                     | Removed Deprecated **Data connector**                                               |
| 3.0.0       | 13-08-2024                     | Deprecating data connectors |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

