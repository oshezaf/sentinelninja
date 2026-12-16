# SQL Database on Azure for Sentinel

*Solution: Azure SQL Database solution for sentinel*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/AzureSQL.svg" alt="Azure SQL Database solution for sentinel Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Cloud Provider,IT Operations |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-08-19 |
| **Last Updated** | 2026-10-29 |
| **Solution Folder** | [Azure SQL Database solution for sentinel](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Azure%20SQL%20Database%20solution%20for%20sentinel) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/sentinel4sql.sentinel4sql) · Popularity: ⚪ Very Low (0%) |

The [Azure SQL Database](https://azure.microsoft.com/products/azure-sql/) solution for Microsoft Sentinel enables you to stream Azure SQL database audit and diagnostic logs into Microsoft Sentinel, allowing you to continuously monitor activity in all your instances. 
  
  **Underlying Microsoft Technologies used:** 

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

  a. [Azure Monitor Resource Diagnostics ](https://docs.microsoft.com/azure/azure-monitor/essentials/diagnostic-settings?tabs=portal)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Azure SQL Databases](../connectors/azuresql.md) 🔶

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **3 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AzureActivity`](../tables/azureactivity.md) | - | Workbooks |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | [Azure SQL Databases](../connectors/azuresql.md) | Analytics, Custom Detection, Hunting, Workbooks |
| [`Operation`](../tables/operation.md) | - | Workbooks |

### Internal Tables

The following **2 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | - | Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | - | Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **29 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 10 |
| Custom Detection | 10 |
| Hunting Queries | 8 |
| Workbooks | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Affected rows stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-affected-rows-stateful-anomaly-on-database-2a632013-379d-4993-956f-615063d31e10-11212897.md) | Medium | Impact | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Credential errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-credential-errors-stateful-anomaly-on-database-daa32afa-b5b6-427d-93e9-e32f3f359dd7-ce884545.md) | Medium | InitialAccess, CredentialAccess | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Drop attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-drop-attempts-stateful-anomaly-on-database-237c3855-138c-4588-a68f-b870abd3bfc9-7ce4340f.md) | Medium | Impact | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Execution attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-execution-attempts-stateful-anomaly-on-database-3367fd5e-44b3-4746-a9a5-dc15c8202490-1b031009.md) | Medium | Execution | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Firewall errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-firewall-errors-stateful-anomaly-on-database-20f87813-3de0-4a9f-a8c0-6aaa3187be08-b973d4ce.md) | Medium | InitialAccess | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Firewall rule manipulation attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-firewall-rule-manipulation-attempts-stateful-anomaly-on-databas-05030ca6-ef66-42ca-b672-2e84d4aaf5d7-c6bd8fb4.md) | Medium | DefenseEvasion, Persistence | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [OLE object manipulation attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-ole-object-manipulation-attempts-stateful-anomaly-on-database-dabd7284-004b-4237-b5ee-a22acab19eb2-08386257.md) | Medium | InitialAccess | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Outgoing connection attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-outgoing-connection-attempts-stateful-anomaly-on-database-c105513d-e398-4a02-bd91-54b9b2d6fa7d-be32ef2f.md) | Medium | CommandAndControl | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Response rows stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-response-rows-stateful-anomaly-on-database-9851c360-5fd5-4bae-a117-b66d8476bf5e-50984d5e.md) | Medium | Collection | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Syntax errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-syntax-errors-stateful-anomaly-on-database-c815008d-f4d1-4645-b13b-8b4bc188d5de-75deac2f.md) | Medium | InitialAccess | [`AzureDiagnostics`](../tables/azurediagnostics.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Affected rows stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-affected-rows-stateful-anomaly-on-database-xdr-2a632013-379d-4993-956f-615063d31e10-fa503721.md) | 'Goal: To detect anomalous data change/deletion. This query detects SQL queries that changed/deleted... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Credential errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-credential-errors-stateful-anomaly-on-database-xdr-daa32afa-b5b6-427d-93e9-e32f3f359dd7-4ceabae5.md) | 'This query batches of distinct SQL queries that failed with error codes that might indicate malicio... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Drop attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-drop-attempts-stateful-anomaly-on-database-xdr-237c3855-138c-4588-a68f-b870abd3bfc9-a7f18b0f.md) | 'This query detects batches of distinct SQL queries that execute (or attempt to) commands that could... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Execution attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-execution-attempts-stateful-anomaly-on-database-xdr-3367fd5e-44b3-4746-a9a5-dc15c8202490-5bc3e825.md) | 'This query detects batches of distinct SQL queries that execute (or attempt to) commands that could... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Firewall errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-firewall-errors-stateful-anomaly-on-database-xdr-20f87813-3de0-4a9f-a8c0-6aaa3187be08-d6fa2b27.md) | 'This query batches of distinct SQL queries that failed with error codes that might indicate malicio... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Firewall rule manipulation attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-firewall-rule-manipulation-attempts-stateful-anomaly-on-dat-xdr-05030ca6-ef66-42ca-b672-2e84d4aaf5d7-ce4878e3.md) | 'This query detects batches of distinct SQL queries that execute (or attempt to) commands that could... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [OLE object manipulation attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-ole-object-manipulation-attempts-stateful-anomaly-on-databa-xdr-dabd7284-004b-4237-b5ee-a22acab19eb2-b2a46c2f.md) | 'This query detects batches of distinct SQL queries that execute (or attempt to) commands that could... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Outgoing connection attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-outgoing-connection-attempts-stateful-anomaly-on-database-xdr-c105513d-e398-4a02-bd91-54b9b2d6fa7d-400a4272.md) | 'This query detects batches of distinct SQL queries that execute (or attempt to) commands that could... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Response rows stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-response-rows-stateful-anomaly-on-database-xdr-9851c360-5fd5-4bae-a117-b66d8476bf5e-908929a0.md) | 'Goal: To detect anomalous data exfiltration. This query detects SQL queries that accessed a large n... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Syntax errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-syntax-errors-stateful-anomaly-on-database-xdr-c815008d-f4d1-4645-b13b-8b4bc188d5de-3ec9d848.md) | 'This query batches of distinct SQL queries that failed with error codes that might indicate malicio... | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Affected rows stateful anomaly on database - hunting query](../content/azure-sql-database-solution-for-sentinel-affected-rows-stateful-anomaly-on-database-hunting-query-9670ac84-e035-47f5-8eb5-9d863a8a7893-66ffcc6c.md) | Impact | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Anomalous Query Execution Time](../content/azure-sql-database-solution-for-sentinel-anomalous-query-execution-time-724c7010-0afe-4d46-95ab-32f6737e658b-6f211c62.md) | Impact | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Anomalous Query Execution Time](../content/azure-sql-database-solution-for-sentinel-anomalous-query-execution-time-af55d5b0-6b4a-4874-8299-9d845bf7c1fd-21c7b493.md) | InitialAccess | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Boolean Blind SQL Injection](../content/azure-sql-database-solution-for-sentinel-boolean-blind-sql-injection-4cda0673-37f9-4765-af1f-556de2295cd7-513f1aae.md) | InitialAccess | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Prevalence Based SQL Query Size Anomaly](../content/azure-sql-database-solution-for-sentinel-prevalence-based-sql-query-size-anomaly-2a21303e-be48-404f-a6f6-883a6acfe5ad-c554d854.md) | InitialAccess | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Response rows stateful anomaly on database - hunting query](../content/azure-sql-database-solution-for-sentinel-response-rows-stateful-anomaly-on-database-hunting-query-137tyi7c-7225-434b-8bfc-fea28v95ebd8-78e08eb9.md) | Collection | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Suspicious SQL Stored Procedures](../content/azure-sql-database-solution-for-sentinel-suspicious-sql-stored-procedures-db5b0a77-1b1d-4a31-8ebb-c508ebc3bb38-4ec8f8ae.md) | Execution | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Time Based SQL Query Size Anomaly](../content/azure-sql-database-solution-for-sentinel-time-based-sql-query-size-anomaly-e0944dec-3c92-4b2d-8e81-a950afeaba69-50b245a5.md) | InitialAccess | [`AzureDiagnostics`](../tables/azurediagnostics.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Workbook-AzureSQLSecurity](../content/azure-sql-database-solution-for-sentinel-workbook-azuresqlsecurity-2448278c.md) | - | [`AzureActivity`](../tables/azureactivity.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`Operation`](../tables/operation.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md) |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                       |
|-------------|--------------------------------|--------------------------------------------------------------------------|
| 3.2.2       | 20-10-2026                     | Added Defender XDR **Custom Detections** migrated from **Analytic Rules**. |
| 3.0.0       | 11-06-2026                     | Updated description of CreateUi <br/> updates Azure SQL **Hunting Queries** and **Analytic Rule**					  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

