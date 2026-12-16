# Perimeter 81 Activity Logs (Push Connector via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Perimeter81_Logo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `Perimeter81PushConnector` |
| **Publisher** | Microsoft Corporation |
| **Used in Solutions** | [Perimeter 81](../solutions/perimeter-81.md) |
| **Collection Method** | [CCF Push](../methods/ccf-push.md) |
| **Connector Definition Files** | [Perimeter81_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Perimeter%2081/Data%20Connectors/Perimeter81PushConnector_CCF/Perimeter81_ConnectorDefinition.json) |
| **DCR Definition Files** | [Perimeter81_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Perimeter%2081/Data%20Connectors/Perimeter81PushConnector_CCF/Perimeter81_DCR.json) |
| **CCF Configuration** | [Perimeter81_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Perimeter%2081/Data%20Connectors/Perimeter81PushConnector_CCF/Perimeter81_PollingConfig.json) |
| **CCF Capabilities** | `Push` |
| **Ingestion API** | [Log Ingestion API](../methods/log-ingestion-api.md) — *CCF Push connectors use DCR-based Log Ingestion API* |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#perimeter-81-activity-logs) |

Connects Perimeter 81 (Check Point SASE) activity logs to Microsoft Sentinel via the Azure Monitor DCE/DCR Logs Ingestion API. Replaces the legacy HTTP Data Collector API connector with Entra ID service principal authentication scoped to the Data Collection Rule.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`Perimeter81ActivityLogsV2_CL`](../tables/perimeter81activitylogsv2-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Microsoft.Insights/dataCollectionEndpoints**: Data Collection Endpoint is required for the modern push connector to receive data from the external security system.
- **Microsoft.Insights/dataCollectionRules**: Data Collection Rule is required to define the schema and transformations for incoming data.
- **Microsoft.Authorization/roleAssignments**: Role assignment is required to grant the Entra application permissions to send data to the Data Collection Rule.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Create ARM Resources and Provide the Required Permissions**

This connector receives data from external security systems that push logs to Microsoft Sentinel. The external system must be configured to send raw event data to the Microsoft Sentinel Ingestion API. Clicking on **Deploy** will trigger the creation of Log Analytics tables and a Data Collection Rule (DCR). It will then create an Entra application, link the DCR to it, and set the entered secret in the application. This setup enables data to be sent securely to the DCR using an Entra token.

[Learn more about the connector setup process](https://review.learn.microsoft.com/azure/sentinel/create-push-codeless-connector)
## Azure Resource Deployment

The deployment process will create the following resources:
- Log Analytics custom table(s)
- Data Collection Endpoint (DCE)
- Data Collection Rule (DCR)
- Entra ID Application Registration
- Role assignments for data ingestion
Deploy Perimeter 81 Activity Logs connector resources
### Configuration Values

After deployment, copy the following values to configure your external security system:
- **Tenant ID (Directory ID)**: `{0}`
- **Entra App Registration Application ID**: `{0}`
- **Entra App Registration Secret**: `{0}`
- **Data Collection Endpoint Url**: `{0}`
- **Data Collection Rule Immutable ID**: `{0}`
- **Stream Name (Perimeter81ActivityLogsV2)**: `Custom-Perimeter81ActivityLogsV2_CL`

ℹ️ Keep these values secure. You will need them to configure your external security system.

**2. Configure your external system to push logs**

Use the following parameters to configure your external security system to send logs to the workspace.

### Configuration Steps

1. Access your external security system's configuration interface.
2. Navigate to the data forwarding, integration, or SIEM settings.
3. Select **Azure Monitor** or **Microsoft Sentinel** as the destination.
4. Select **Data Collection Endpoint** as the authentication method.
5. Configure the required fields using the values from the previous step:
   - **Tenant ID**: Copy from above
   - **Application (Client) ID**: Copy from above
   - **Client Secret**: Copy from above
   - **Data Collection Endpoint**: Copy from above
   - **Data Collection Rule Immutable ID**: Copy from above
   - **Stream Name**: Copy the appropriate stream name from above
6. Save the configuration and enable/start the forwarder.

### Validation

> **Note**: Data will appear in the **Perimeter81ActivityLogsV2** table in your Log Analytics workspace within a few minutes.

To verify data is being received, run the following query in your Log Analytics workspace:

```kusto
Perimeter81ActivityLogsV2
| where TimeGenerated > ago(1h)
| take 10
```

### Troubleshooting

If data is not appearing:
- Verify the configuration values are correct
- Check that the forwarder/integration is enabled and running
- Review logs in your external security system for any errors
- Ensure network connectivity from your system to Azure
- Verify the Entra application has the correct permissions
After deploying the Azure resources, configure **Check Point Portal Event Forwarding** to push activity logs to the new DCE/DCR endpoint using Entra ID app credentials.
### Configure Check Point Portal Event Forwarding

In the Check Point Infinity Portal, go to **Account Settings > Event Forwarding** and create (or edit) a destination:

1. **Forwarding method**: Push to SIEM
2. **SIEM server**: Microsoft Sentinel
3. Enter the values shown above:

| Setting | Value |
|---|---|
| **Azure Tenant ID** | Your Microsoft Entra Directory (tenant) ID |
| **Application (Client) ID** | Entra ID app registration client ID |
| **Client Secret** | Client secret generated for the app registration |
| **Client Secret Expiration Date** | From the app registration's Certificates & secrets page |
| **Data Collection Endpoint** | Data Collection Endpoint URL from Step 1 |
| **DCR Immutable ID** | Data Collection Rule Immutable ID from Step 1 |
| **Stream Name** | Stream Name from Step 1 |

4. Run **Test Connectivity**, then create a **forwarding rule** with **Format: CEF**.
5. Under **Services**, select **both `SASE` and `Infinity Portal`** — administrative and membership actions (logins, sign-outs, group changes) are classified under `Infinity Portal`, not `SASE`, even though they originate from the SASE module. Selecting only `SASE` will show **No traffic detected** indefinitely.
6. Send each CEF event as a separate JSON object with `TimeGenerated` and `RawData`. Do not concatenate multiple CEF events in one `RawData` value; DCR transformations cannot split one input record into multiple output records.

For full instructions, see [Check Point Portal: Push to SIEM](https://sc1.checkpoint.com/documents/Portal/CHKP_Portal/EN/event_forwarding_push/microsoft_sentinel_integration_overview_and_setup.html).
### Important: Connection Status

This is a **push-based connector** - it receives data from Check Point Event Forwarding and does not maintain an active polling connection. The connector shows as **Connected** when data has been received within the last 7 days.

Single-event CEF payloads are parsed into structured columns at ingestion. The original `RawData` is retained. Records containing multiple CEF events are marked `ParseStatus = Batched` and preserved without populating event columns, because DCR KQL cannot split one record into multiple rows. Non-CEF messages (including connectivity tests) and malformed CEF are retained with `NonCef` and `MalformedCef` statuses. Structured event queries exclude these unparsed records; use the batched and unparsed payloads query to inspect them. Legacy CLv1 compatibility remains the responsibility of the marketplace solution's parser.

**1. Uninstall connector**

Use this PowerShell script to delete the connector instance.
### Delete the Connector Instance
Run the following PowerShell commands to remove the data connector instance:

```powershell
$sub = "<subscription-id>"
$rg  = "<resource-group-name>"
$ws  = "<workspace-name>"
$connectorName = "Perimeter81PushConnector"

Write-Host "Deleting $connectorName..." -NoNewline
az rest --method DELETE --uri "/subscriptions/$sub/resourceGroups/$rg/providers/Microsoft.OperationalInsights/workspaces/$ws/providers/Microsoft.SecurityInsights/dataConnectors/$connectorName`?api-version=2024-09-01"
Write-Host " Done" -ForegroundColor Green
```
> NOTE: Replace `<subscription-id>`, `<resource-group-name>`, and `<workspace-name>` with your actual Azure values before running the script.
This removes the push connector instance. Historical data in your Log Analytics workspace will be retained.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

