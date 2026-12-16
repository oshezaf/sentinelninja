# ⚠️ Databricks

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Databricks Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | David Broggy, LevelBlue |
| **Support Tier** | Community |
| **Support Link** | [https://github.com/Azure/Azure-Sentinel/issues](https://github.com/Azure/Azure-Sentinel/issues) |
| **Categories** | Security - Cloud Security,Platform,Application |
| **Version** | 3.0.0 |
| **Author** | David Broggy - david.broggy@levelblue.com |
| **First Published** | 2026-10-08 |
| **Last Updated** | 2026-10-08 |
| **Solution Folder** | [Databricks](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Databricks) |

The [Databricks](https://www.databricks.com/) solution for Microsoft Sentinel ingests the account and workspace [audit logs](https://docs.databricks.com/aws/en/admin/account-settings/audit-logs) that Databricks on AWS delivers to Amazon S3, using the Codeless Connector Framework S3 poller. No Function App or AWS access keys are needed.

**Underlying Microsoft Technologies used:**

a. [Codeless Connector Framework](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

**Pre-requisites:**

1. Databricks Premium or Enterprise tier with audit log delivery to S3 (JSON).

2. Rights to deploy the solution's two CloudFormation templates and add an S3 event notification.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Databricks Audit Logs via Amazon S3 (via Codeless Connector Framework)](../connectors/databricksauditlogs.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`DatabricksAudit_CL`](../tables/databricksaudit-cl.md) | [Databricks Audit Logs via Amazon S3 (via Codeless Connector Framework)](../connectors/databricksauditlogs.md) | Analytics, Hunting |

## Content Items

This solution includes **7 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 4 |
| Hunting Queries | 3 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Databricks - Account or workspace admin privilege granted](../content/databricks-databricks-account-or-workspace-admin-privilege-granted-9e2d4c7a-3b1f-4e8d-a6c5-2d9f0b1e7c43-72b44434.md) | Medium | PrivilegeEscalation, Persistence | [`DatabricksAudit_CL`](../tables/databricksaudit-cl.md) |
| [Databricks - IP access list or network setting changed](../content/databricks-databricks-ip-access-list-or-network-setting-changed-c1f7a9d3-6e4b-4a2c-8f1d-5b3e9c0a7d26-f5d838ba.md) | Medium | DefenseEvasion | [`DatabricksAudit_CL`](../tables/databricksaudit-cl.md) |
| [Databricks - Multiple failed logins from a single IP](../content/databricks-databricks-multiple-failed-logins-from-a-single-ip-4b8f6b1e-5a3c-4d7e-9c2a-1f0e8d7c6b5a-2d07e304.md) | Medium | CredentialAccess | [`DatabricksAudit_CL`](../tables/databricksaudit-cl.md) |
| [Databricks - Personal access token created with long or no expiry](../content/databricks-databricks-personal-access-token-created-with-long-or-no-expiry-7a5c3e1b-9d2f-4b6a-8c4e-0f1d7b9a3e58-78edfd30.md) | Low | Persistence, CredentialAccess | [`DatabricksAudit_CL`](../tables/databricksaudit-cl.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Databricks - Notebook exports and large result downloads](../content/databricks-databricks-notebook-exports-and-large-result-downloads-8c1b3d5f-7e9a-4f2c-a1d6-3b5e7c9f0a12-489cabeb.md) | Exfiltration, Collection | [`DatabricksAudit_CL`](../tables/databricksaudit-cl.md) |
| [Databricks - Secret reads outside business hours](../content/databricks-databricks-secret-reads-outside-business-hours-2d6e8f1a-4c7b-4e9d-b3a5-6f0c1e2d9b74-30631f33.md) | CredentialAccess | [`DatabricksAudit_CL`](../tables/databricksaudit-cl.md) |
| [Databricks - User activity from a source IP not seen in the previous 14 days](../content/databricks-databricks-user-activity-from-a-source-ip-not-seen-in-the-previous-14-days-5f3a7c9e-1b4d-4e6f-9a2c-8d0b2f4e6a91-cdc1c03a.md) | InitialAccess | [`DatabricksAudit_CL`](../tables/databricksaudit-cl.md) |

## Additional Documentation

> 📄 *Source: [Databricks/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Databricks/README.md)*

# Databricks audit logs for Microsoft Sentinel

Ingests the account and workspace audit logs that Databricks on AWS delivers to an Amazon S3 bucket into the custom table `DatabricksAudit_CL`, using the Codeless Connector Framework and Microsoft Sentinel's Amazon S3 poller. Nothing runs in your subscription; no AWS keys are stored.

Azure Databricks is not covered by this solution. It writes to Log Analytics through diagnostic settings.

## What is in the solution

| Item | Purpose |
|---|---|
| Data connector `DatabricksAuditLogs_CCF` | Gallery tile, "Add new collector" form, S3 poller, data collection rule with transform, and the `DatabricksAudit_CL` table |
| `Data Connectors/CloudFormationTemplates/` | Two templates for the AWS side: the OpenID Connect provider for Microsoft Sentinel, and the IAM role, SQS queue, dead-letter queue and queue policy |
| Analytic rules (4) | Failed logins from one IP, admin privilege granted, IP access list changed, long-lived token created |
| Hunting queries (3) | Secret reads outside business hours, notebook exports and result downloads, new source IP per user |

## Setup

See `Data Connectors/README.md`. In short:

1. Databricks: enable audit log delivery to S3 (Premium or Enterprise tier), output format JSON, optionally with a delivery path prefix.
2. AWS: deploy `OIDCWebIdProvider.json` (once per account) and `DatabricksAuditLogsResources.json` with your Workspace ID, bucket and prefix (empty if there is none). Add an ObjectCreated notification on the bucket to the queue, filtered on the stack output `NotificationPrefix`, if the bucket already exists.
3. Microsoft Sentinel: install the solution, open the connector page, click **Add new collector**, paste the Role ARN and Queue URL.

Rows appear within 5 to 15 minutes of the next Databricks file landing in S3. Objects that were already in the bucket are not read.

## Table

`DatabricksAudit_CL` has one row per audit event. `EventTime` is the Databricks timestamp. `TimeGenerated` equals `EventTime` when the event is less than 47 hours old at ingestion, otherwise the ingestion time (Log Analytics does not accept older `TimeGenerated` values on custom tables). Query on `EventTime` for historical analysis.

| Column | From |
|---|---|
| ServiceName, ActionName | `serviceName`, `actionName` |
| UserEmail, UserSubjectName, UserIdentity | `userIdentity.email`, `userIdentity.subjectName`, `userIdentity` |
| SourceIPAddress, UserAgent, SessionId, RequestId | same names |
| WorkspaceId, OrgId, AccountId, ShardName, AuditLevel, SchemaVersion | `workspaceId` (or `orgId` when empty), `orgId`, `accountId`, `shardName`, `auditLevel`, `version` |
| RequestParams, ResponseStatusCode, ResponseErrorMessage, ResponseResult | `requestParams`, `response.statusCode`, `response.errorMessage`, `response.result` |

## Validation


*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|-------------|--------------------------------|--------------------|
| 3.0.0       | 09-12-2026                     | Initial Solution Release. New CCF **Data Connector** 'DatabricksAuditLogs_CCF' for Databricks on AWS audit logs delivered to Amazon S3; 4 **Analytic Rules**; 3 **Hunting Queries**. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

