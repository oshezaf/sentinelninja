# Armis Audit Logs (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Armis.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `ArmisAuditLogCCPConnectorDefinition` |
| **Publisher** | Armis |
| **Used in Solutions** | [Armis](../solutions/armis.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [ArmisCCP_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Armis/Data%20Connectors/ArmisAuditLogs/ArmisCCP_ConnectorDefinition.json) |
| **DCR Definition Files** | [ArmisCCP_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Armis/Data%20Connectors/ArmisAuditLogs/ArmisCCP_DCR.json) |
| **CCF Configuration** | [ArmisCCP_Poller.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Armis/Data%20Connectors/ArmisAuditLogs/ArmisCCP_Poller.json) |
| **CCF Capabilities** | `APIKey`, `POST`, `Nested` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#armis-audit-logs-via-codeless-connector-framework) |

The [Armis](https://www.armis.com/) Audit Logs data connector enables you to ingest audit logs from your Armis instance into Microsoft Sentinel through the Armis REST API using the Codeless Connector Framework (CCF). The connector polls for new audit logs every 15 minutes.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`ArmisAuditLog_CL`](../tables/armisauditlog-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Armis Base URL**: The URL of your Armis instance (for example, https://your-tenant.armis.com).
- **Armis Secret Key**: An Armis API secret key, created in Armis under Settings -> API Management.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. STEP 1 - Configuration steps for the Armis API**

Follow these instructions to create an Armis API secret key.
1. Log into your Armis instance
2. Navigate to **Settings -> API Management**
3. If the secret key has not already been created, press the **Create** button to create the secret key
4. To access the secret key, press the **Show** button
5. The secret key can now be copied and used during the Armis Audit Logs connector configuration

**2. STEP 2 - Connect Armis Audit Logs to Microsoft Sentinel**

Provide the following details to start collecting Armis audit logs:

1. **Armis Base URL** - The URL of your Armis instance, for example `https://your-tenant.armis.com`, without a trailing slash.
2. **Armis Secret Key** - The API secret key created in STEP 1.
- **Armis Base URL**: Enter your Armis instance URL (e.g. https://your-tenant.armis.com)
- **Armis Secret Key**: (password field)
- Click 'Connect' to establish connection

**3. STEP 3 - Validate data collection**

Confirm that Armis audit logs are flowing into Microsoft Sentinel.
1. **Check the connection status**: Once connected, the connector shows as **Connected** on this page.
2. **Validate the data**: Use the sample queries on this page to confirm that audit logs are being received. The connector polls every 15 minutes, so the first logs can take a few minutes to appear.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

