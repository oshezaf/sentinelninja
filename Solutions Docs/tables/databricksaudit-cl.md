# DatabricksAudit_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (21 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Databricks%5CData%20Connectors%5CDatabricksAuditLogs_CCF/DatabricksAuditLogs_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AccountId | string | Databricks account ID. |
| ActionName | string | Action within the service, for example login, createCluster, getSecret. |
| AuditLevel | string | ACCOUNT_LEVEL or WORKSPACE_LEVEL. |
| EventTime | datetime | Time of the audit event as recorded by Databricks. |
| OrgId | string | Databricks workspace (organisation) ID; 0 for account-level events. |
| RequestId | string | Unique request ID. |
| RequestParams | dynamic | Request parameters as delivered by Databricks. |
| ResponseErrorMessage | string | Error message when the request failed. |
| ResponseResult | dynamic | Response result object. |
| ResponseStatusCode | int | HTTP status code of the response. |
| SchemaVersion | string | Databricks audit log schema version. |
| ServiceName | string | Databricks service that emitted the event, for example accounts, clusters, secrets, unityCatalog. |
| SessionId | string | Identifier of the Databricks session in which the request was made. |
| ShardName | string | Databricks shard (deployment) name. |
| SourceIPAddress | string | Source IP address of the request. |
| TimeGenerated | datetime | Event time when it is within the ingestion window, otherwise ingestion time. |
| UserAgent | string | User agent of the request. |
| UserEmail | string | Email of the user or service principal that made the request. |
| UserIdentity | dynamic | Full userIdentity object. |
| UserSubjectName | string | Subject name from the identity. |
| WorkspaceId | string | Workspace ID the event belongs to. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Databricks](../solutions/databricks.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Databricks Audit Logs via Amazon S3 (via Codeless Connector Framework)](../connectors/databricksauditlogs.md) |  |

---

## Content Items Using This Table (7)

### Analytic Rules (4)

**In solution [Databricks](../solutions/databricks.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Databricks - Account or workspace admin privilege granted](../content/databricks-databricks-account-or-workspace-admin-privilege-granted-9e2d4c7a-3b1f-4e8d-a6c5-2d9f0b1e7c43-72b44434.md) |  |
| [Databricks - IP access list or network setting changed](../content/databricks-databricks-ip-access-list-or-network-setting-changed-c1f7a9d3-6e4b-4a2c-8f1d-5b3e9c0a7d26-f5d838ba.md) |  |
| [Databricks - Multiple failed logins from a single IP](../content/databricks-databricks-multiple-failed-logins-from-a-single-ip-4b8f6b1e-5a3c-4d7e-9c2a-1f0e8d7c6b5a-2d07e304.md) |  |
| [Databricks - Personal access token created with long or no expiry](../content/databricks-databricks-personal-access-token-created-with-long-or-no-expiry-7a5c3e1b-9d2f-4b6a-8c4e-0f1d7b9a3e58-78edfd30.md) |  |

### Hunting Queries (3)

**In solution [Databricks](../solutions/databricks.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Databricks - Notebook exports and large result downloads](../content/databricks-databricks-notebook-exports-and-large-result-downloads-8c1b3d5f-7e9a-4f2c-a1d6-3b5e7c9f0a12-489cabeb.md) |  |
| [Databricks - Secret reads outside business hours](../content/databricks-databricks-secret-reads-outside-business-hours-2d6e8f1a-4c7b-4e9d-b3a5-6f0c1e2d9b74-30631f33.md) |  |
| [Databricks - User activity from a source IP not seen in the previous 14 days](../content/databricks-databricks-user-activity-from-a-source-ip-not-seen-in-the-previous-14-days-5f3a7c9e-1b4d-4e6f-9a2c-8d0b2f4e6a91-cdc1c03a.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

