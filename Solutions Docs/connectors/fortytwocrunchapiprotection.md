# 42Crunch API Protection (Push Connector via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/42CrunchLogo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `FortyTwoCrunchAPIProtection` |
| **Publisher** | Microsoft Corporation |
| **Used in Solutions** | [42Crunch API Protection](../solutions/42crunch-api-protection.md) |
| **Collection Method** | [CCF Push](../methods/ccf-push.md) |
| **Connector Definition Files** | [42CrunchAPIProtection_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/42Crunch%20API%20Protection/Data%20Connectors/42Crunch_CCF/42CrunchAPIProtection_ConnectorDefinition.json) |
| **DCR Definition Files** | [42CrunchAPIProtection_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/42Crunch%20API%20Protection/Data%20Connectors/42Crunch_CCF/42CrunchAPIProtection_DCR.json) |
| **CCF Configuration** | [42CrunchAPIProtection_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/42Crunch%20API%20Protection/Data%20Connectors/42Crunch_CCF/42CrunchAPIProtection_PollerConfig.json) |
| **CCF Capabilities** | `Push` |
| **Ingestion API** | [Log Ingestion API](../methods/log-ingestion-api.md) — *CCF Push connectors use DCR-based Log Ingestion API* |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#42crunch-api-protection-push-connector-via-codeless-connector-framework) |

Connects the 42Crunch API protection to Microsoft Sentinel via the Azure Monitor DCE/DCR REST API interface. The integration uses Docker containers (API Firewall and Log Forwarder) to forward API traffic logs to Microsoft Sentinel for threat detection and analysis.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`FortyTwoCrunchAPIProtectionV2_CL`](../tables/fortytwocrunchapiprotectionv2-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Microsoft.Insights/dataCollectionEndpoints**: Data Collection Endpoint is required for the modern push connector to receive data from the external security system.
- **Microsoft.Insights/dataCollectionRules**: Data Collection Rule is required to define the schema and transformations for incoming data.
- **Microsoft.Authorization/roleAssignments**: Role assignment is required to grant the Entra application permissions to send data to the Data Collection Rule.
- **42Crunch API Firewall requirement**: The 42Crunch API Firewall and Log Forwarder Docker containers must be deployed and running. Obtain your API Firewall token (42C_FIREWALL_TOKEN) and platform URL (42C_PLATFORM_URL) from the 42Crunch platform at https://platform.42crunch.com. Full deployment instructions are available at https://github.com/42Crunch/azure-sentinel-integration.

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
Deploy 42Crunch API Protection connector resources
### Configuration Values

After deployment, copy the following values to configure your external security system:
- **Tenant ID (Directory ID)**: `{0}`
- **Entra App Registration Application ID**: `{0}`
- **Entra App Registration Secret**: `{0}`
- **Data Collection Endpoint Url**: `{0}`
- **Data Collection Rule Immutable ID**: `{0}`
- **Stream Name (FortyTwoCrunchAPIProtectionV2)**: `Custom-FortyTwoCrunchAPIProtectionV2_CL`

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

> **Note**: Data will appear in the **FortyTwoCrunchAPIProtectionV2** table in your Log Analytics workspace within a few minutes.

To verify data is being received, run the following query in your Log Analytics workspace:

```kusto
FortyTwoCrunchAPIProtectionV2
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
After deploying the Azure resources, configure the **42Crunch Log Forwarder** Docker container to send data to the deployed DCE/DCR endpoints instead of the legacy HTTP Data Collector API.
### Update Docker Compose / Helm Chart Environment Variables

> **Note:** This step applies if you already have an existing 42Crunch Log Forwarder deployment using the legacy HTTP Data Collector API. Migrate it by replacing the legacy `WORKSPACE_ID` and `WORKSPACE_KEY` environment variables with the new DCE/DCR configuration:

```yaml
environment:
  # Legacy (remove these):
  # - WORKSPACE_ID=<workspace-id>
  # - WORKSPACE_KEY=<primary-key>

  # New CCF Push Connector configuration:
  - DCE_ENDPOINT=<data-collection-endpoint-url>
  - DCR_IMMUTABLE_ID=<data-collection-rule-immutable-id>
  - DCR_STREAM_NAME=Custom-FortyTwoCrunchAPIProtectionV2_CL

  # 42Crunch platform credentials (unchanged):
  - 42C_FIREWALL_TOKEN=<your-firewall-token>
  - 42C_PLATFORM_URL=<your-platform-url>
```
> **Note:** If you don't have an existing Docker deployment or need an example to follow, use the steps below.
### 1. Download the sample deployment

Download the [`sample-deployment`](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/42Crunch%20API%20Protection/sample-deployment) folder from the Azure-Sentinel repository. It contains the `docker-compose.yml`, `.env.example`, and log forwarder used to send data to Microsoft Sentinel.
### 2. Create your `.env` file

Copy `.env.example` to `.env` and fill in your values before running `docker compose up`.

- By default this sample runs in **online mode** and requires a 42Crunch platform token.
- To run in **offline mode** (no token required), set `PROTECTION_TOKEN=NOTUSED` and uncomment `PLATFORM_CONNECTIVITY=NONE` in `docker-compose.yml`.

> **SECURITY:** Do **NOT** put `CLIENT_SECRET` in the `.env` file. Pass it as a shell environment variable instead. Docker Compose merges shell environment variables with the `.env` file automatically.

```powershell
# PowerShell
$env:CLIENT_SECRET = (Read-Host -Prompt "CLIENT_SECRET" -AsSecureString | ConvertFrom-SecureString -AsPlainText)
docker compose up --build
```

```bash
# Bash/Linux
read -rs CLIENT_SECRET && export CLIENT_SECRET
docker compose up --build
```
### 3. Obtain your 42Crunch protection token

From the 42Crunch platform ([platform.42crunch.com](https://platform.42crunch.com)):

- **Online mode:** get the token from **Protect > your API > Protection > Firewall Instances > Add instance**.
- **Offline mode** (no platform account): set `PROTECTION_TOKEN=NOTUSED` and uncomment `PLATFORM_CONNECTIVITY=NONE` in `docker-compose.yml`.
The DCE endpoint URL and DCR immutable ID are displayed after deploying the ARM resources in Step 1. For full configuration details, refer to the [42Crunch Microsoft Sentinel Integration](https://github.com/42Crunch/azure-sentinel-integration) documentation.
For a complete migration guide, see the [42Crunch API Protection Migration Guide](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/42Crunch%20API%20Protection/Migration_Guide.md).
### Important: Connection Status

This is a **push-based connector** - it receives data from the 42Crunch Log Forwarder and does not maintain an active polling connection. The connector shows as **Connected** when data has been received within the last 7 days.

**1. Uninstall connector**

Follow these steps to disconnect and delete the connector instance.
### Delete the Connector Instance
1. To disconnect the connector and revoke its access, select the **Revoke access** button.
2. Return to the **Data connectors** page, select the connector's overflow menu (the three dots), and choose **Delete** to remove the connector instance.
3. Navigate to the **Content hub**, locate the corresponding solution, and delete it to complete the removal.
This removes the push connector instance. Historical data in your Log Analytics workspace will be retained.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

