# Zoom Reports Connector (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `ZoomReportsConnector` |
| **Publisher** | Microsoft |
| **Used in Solutions** | [ZoomReports](../solutions/zoomreports.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ZoomReports/Data%20Connectors/ZoomReports_ccf/ConnectorDefinition.json) |
| **DCR Definition Files** | [DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ZoomReports/Data%20Connectors/ZoomReports_ccf/DCR.json) |
| **CCF Configuration** | [PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ZoomReports/Data%20Connectors/ZoomReports_ccf/PollingConfig.json) |
| **CCF Capabilities** | `JwtToken`, `Paging` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#zoom-reports-connector-via-codeless-connector-framework) |

The [Zoom Reports](https://developers.zoom.us/docs/api/) data connector enables you to ingest Zoom Reports data into Microsoft Sentinel through the Zoom REST API v2, allowing you to monitor and audit Zoom usage across your organization. This connector uses server-to-server OAuth account credentials for authentication and supports ingestion of multiple report types including Daily Usage Reports for meeting statistics and usage metrics, User Reports for active/inactive user host information, Telephony Reports for telephony usage statistics, Cloud Recording Usage Reports for cloud storage and recording usage, Operation Logs for administrative operations and audit trail, and Activity Logs for user sign-in/sign-out activities. Each report type is collected in a separate polling configuration with automatic pagination support using NextPageToken. The data connector is built on Microsoft Sentinel Codeless Connector Platform and supports DCR-based [ingestion time transformations](https://docs.microsoft.com/azure/azure-monitor/logs/custom-logs-overview) for optimized query performance.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`ZoomV2_CL`](../tables/zoomv2-cl.md) | ✗ | ✓ | ✗ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Zoom API access**: Access to Zoom REST API v2 with account credentials

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Zoom Configuration**

Configure Server-to-Server OAuth App and gather credentials
## Step 1: Set up Zoom Server-to-Server OAuth App, follow [Create an app](https://developers.zoom.us/docs/internal-apps/create/). 
Please make sure to add Reports related scopes to your app:
- report:read:list_users:admin
- report:read:cloud_recording:admin
- report:read:daily_usage:admin
- report:read:operation_logs:admin
- report:read:telephone:admin
- report:read:user_activities:admin

For more information, see [Zoom Server-to-Server OAuth Documentation](https://developers.zoom.us/docs/internal-apps/) and [Reports APIs](https://developers.zoom.us/docs/api/rest/reference/zoom-api/methods/#tag/Reports).
## Step 2: Get Your App Credentials

Find your app credentials (Account ID, Client ID and Client Secret) on your `Personal app management` page on the Zoom App Marketplace

## Security Notes

- Store Account ID, Client ID and Client Secret securely
- Regularly rotate credentials for enhanced security

**2. Connections**

Manage Zoom accounts. Each account has six report rows. Existing connections can have empty connection-name and account columns; identify them by report, endpoint, and DCR.
**Connector Management Interface**

This section is an interactive interface in the Microsoft Sentinel portal that allows you to manage your data collectors.

📊 **View Existing Collectors**: A management table displays all currently configured data collectors with the following information:
- **Connection name**
- **Account ID**
- **Report**
- **API endpoint**
- **DCR**

➕ **Add New Collector**: Click the "Add new collector" button to configure a new data collector (see configuration form below).

🔧 **Manage Collectors**: Use the actions menu to delete or modify existing collectors.

> 💡 **Portal-Only Feature**: This configuration interface is only available when viewing the connector in the Microsoft Sentinel portal. You cannot configure data collectors through this static documentation.

**Connect a Zoom account**

*Configure a new connection*

When you click the "Add Zoom account" button in the portal, a configuration form will open. You'll need to provide:

*Connection settings*

- **Connection name** (required): A descriptive name for this account
- **Client ID** (required): Zoom App Client ID
- **Client Secret** (required): Zoom App Client Secret
- **Account ID** (required): Your Zoom Account ID
- **Token Base URL** (required): https://zoom.us/oauth/token
- **API Base URL** (required): Zoom API host api.zoom.us, path /v2, scheme HTTPS

> 💡 **Portal-Only Feature**: This configuration form is only available in the Microsoft Sentinel portal.


**3. Upgrade and monitoring**

Preserve existing collection and monitor your accounts
### Existing connections

The package update does not recreate or rename existing pollers. Do not disconnect an existing account merely
to upgrade the connector. Existing pollers retain their report labels and ingestion configuration; account and
connection attribution is populated only by new connections.

Do not add an already-connected account again to upgrade it: parallel old and new pollers can ingest duplicate
events. A connection is six report rows. If you intentionally remove an account, select only that account's six
rows; do not delete the shared DCR, endpoint, or table.

### Monitoring

Check data arrival using these queries:

**Check all report types:**
```kusto
ZoomV2_CL
| where TimeGenerated > ago(30m)
| summarize Records = count() by EventType
```

**Check specific report type:**
```kusto
ZoomV2_CL
| where EventType == 'dates'
| where TimeGenerated > ago(1h)
| limit 10
```

**Monitor connector health:**
```kusto
ZoomV2_CL
| where TimeGenerated > ago(24h)
| summarize LastRecord = max(TimeGenerated), RecordCount = count() by EventType
| order by LastRecord desc
```

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

