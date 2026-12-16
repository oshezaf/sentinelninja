# ⚠️ CylusOne (via Codeless Connector Framework)

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Cylus.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `CylusOnePush` |
| **Publisher** | Cylus |
| **Used in Solutions** | [Cylus](../solutions/cylus.md) |
| **Collection Method** | [CCF Push](../methods/ccf-push.md) |
| **Connector Definition Files** | [CylusOne_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cylus/Data%20Connectors/CylusOne_ccf/CylusOne_ConnectorDefinition.json) |
| **DCR Definition Files** | [CylusOne_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cylus/Data%20Connectors/CylusOne_ccf/CylusOne_DCR.json) |
| **CCF Configuration** | [CylusOne_dataconnector.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cylus/Data%20Connectors/CylusOne_ccf/CylusOne_dataconnector.json) |
| **CCF Capabilities** | `Push` |
| **Ingestion API** | [Log Ingestion API](../methods/log-ingestion-api.md) — *CCF Push connectors use DCR-based Log Ingestion API* |

The [CylusOne](https://www.cylus.com/) data connector lets the CylusOne rail cybersecurity platform push security alerts, audit logs and system health logs into Microsoft Sentinel. It uses the Codeless Connector Framework push pattern and the Azure Monitor Logs Ingestion API. No log forwarder is necessary. The events go to the **CommonSecurityLog** table, in the same format as the **CylusOne via AMA** connector.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `DeviceEventCategory == "CylusOneAlert"`<br>`DeviceProduct == "CylusOne Platform"`<br>`DeviceVendor == "Cylus"` | ✓ | ✓ | ✓ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Microsoft Entra**: Permission to create an app registration in Microsoft Entra ID. Typically requires the Application Developer role or higher.
- **Microsoft Azure**: Permission to assign the Monitoring Metrics Publisher role on the data collection rule. Typically requires Azure RBAC Owner or User Access Administrator.
- **CylusOne**: An administrator account in the CylusOne web console, and outbound HTTPS access from CylusOne to Azure Monitor.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Create connector resources**

Deploy the resources that CylusOne uses to send events to this workspace.
#### Automated configuration and secure data ingestion
Clicking **Deploy** creates the Data Collection Rule (DCR), Data Collection Endpoint (DCE), Microsoft Entra application, application secret, and role assignment required to ingest CylusOne events through the Azure Monitor Logs Ingestion API. The DCR writes to the standard **CommonSecurityLog** table.
Deploy CylusOne connector resources

**2. Configure CylusOne**

Use these values to configure the **Sentinel API** integration in CylusOne.
- **Tenant ID (Directory ID)**: `TenantId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Entra App Registration Application ID**: `ApplicationId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Entra App Registration Secret**: `ApplicationSecret`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Data Collection Endpoint URI**: `DataCollectionEndpoint`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Data Collection Rule Immutable ID**: `DataCollectionRuleId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Stream ID**: `Custom-CylusOneEvents`
In the CylusOne web console, go to **Settings** > **Integrations**.

1. In the **Secret Management** tab, add a secret with the **Entra App Registration Secret** value from above. Copy the secret now: the portal shows it only once.
2. In the **Library** tab, click **Add** on the **Sentinel API** card. Fill in the form:
    - **URL**: the **Data Collection Endpoint URI**.
    - **Tenant**: the **Tenant ID**.
    - **Client ID**: the **Entra App Registration Application ID**.
    - **DCR**: the **Data Collection Rule Immutable ID**.
    - **Password**: select the secret that you added in the **Secret Management** tab.
    - **Certificate**: leave empty.
    - **Stream ID**: **Custom-CylusOneEvents**.
    - **Integration Name**: enter a name.
    - **Content Types**: make sure that **Security Alerts**, **System Health Logs** and **Audit Logs** are selected.
    - **Filters**: select **Alert Description** and **Affected Assets**. Without these filters, alerts arrive without a description and affected assets.
3. Click **Confirm**.

In the **My Integrations** tab, click **Test Integration** to send a test message.

For help, contact Cylus support at [support@cylus.com](mailto:support@cylus.com).

**3. Validate the connection**

Allow up to 20 minutes for the first events to appear. Run this query to make sure that events arrive:

```kql
CylusOneAlerts
| take 10
```

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

