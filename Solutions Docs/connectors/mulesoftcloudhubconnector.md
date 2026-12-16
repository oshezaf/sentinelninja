# Mulesoft CloudHub Alerts Connector (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `MulesoftCloudhubConnector` |
| **Publisher** | Microsoft |
| **Used in Solutions** | [Mulesoft](../solutions/mulesoft.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [MuleSoftCloudHubAlerts_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Mulesoft/Data%20Connectors/MulesoftCloudHubAlerts_CCF/MuleSoftCloudHubAlerts_ConnectorDefinition.json) |
| **DCR Definition Files** | [MulesoftCloudHubAlerts_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Mulesoft/Data%20Connectors/MulesoftCloudHubAlerts_CCF/MulesoftCloudHubAlerts_DCR.json) |
| **CCF Configuration** | [MulesoftCloudHubAlerts_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Mulesoft/Data%20Connectors/MulesoftCloudHubAlerts_CCF/MulesoftCloudHubAlerts_PollingConfig.json) |
| **CCF Capabilities** | `OAuth2`, `Paging` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#mulesoft-cloudhub-alerts-connector-via-codeless-connector-framework) |

Collect MuleSoft CloudHub 1.0 or CloudHub 2.0 alert configuration snapshots into Microsoft Sentinel using Connected App OAuth2. Select the CloudHub deployment platform for each connection. CloudHub 1.0 uses the CloudHub API and requires CloudHub 1.0 entitlement; CloudHub 2.0 uses the organization/environment-scoped AMC Application Manager API. API version v2 does not identify the CloudHub deployment platform. Both platforms write to MulesoftCloudhubAlerts_CL, with CloudHubVersion set to 1.0 or 2.0. The connector polls every 24 hours and may collect unchanged configurations again; it does not collect fired-alert history, application logs or on-premises Runtime Manager alerts. The MuleSoftCloudhub parser also retains access to historical data in the former 2.0 table. See the [CloudHub API](https://docs.mulesoft.com/cloudhub/cloudhub-api), [AMC API](https://dev-portal.mulesoft.com/apis/amc-application-manager.html) and [Connected App setup](https://docs.mulesoft.com/access-management/creating-connected-apps-dev).

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`MulesoftCloudhubAlerts_CL`](../tables/mulesoftcloudhubalerts-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Mulesoft CloudHub API access**: Access to the selected CloudHub deployment platform and Read Alerts permission for the target business group/environment are required. CloudHub 1.0 additionally requires CloudHub 1.0 entitlement. Both platforms use Connected App OAuth2 with an app that acts on its own behalf, not environment client credentials. CloudHub 2.0 also requires the organization/business group ID.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Configuration**

This connector supports MuleSoft CloudHub 1.0 and CloudHub 2.0.
## Prerequisites

1. Choose the **CloudHub deployment platform** used by the environment, not the API version. Customers with both platforms can create separate connections for each.
2. Both platforms use **Connected App OAuth2**. Create a Connected App under **Access Management > Connected Apps** with **App acts on its own behalf (client credentials)**. Grant **Runtime Manager > Read Alerts** for the target business group and environment. Use its client ID and secret, not an Anypoint username/password or the environment's client credentials.
3. **CloudHub 1.0** requires CloudHub 1.0 entitlement.
4. **CloudHub 2.0** also requires the ID of the organization/business group owning the environment. It uses the AMC API, not `/cloudhub/api/v2/alerts`.
5. Find the environment ID under **Access Management > Business Groups > Environments**. The environment and business group must match the app's Read Alerts scope.

See [Connected App setup](https://docs.mulesoft.com/access-management/creating-connected-apps-dev).

ℹ️ Both platforms provide alert configuration snapshots, not fired-alert history. Select the platform that owns the environment. CloudHub 2.0-only access does not enable the CloudHub 1.0 API.
**Connector Management Interface**

This section is an interactive interface in the Microsoft Sentinel portal that allows you to manage your data collectors.

📊 **View Existing Collectors**: A management table displays all currently configured data collectors with the following information:
- **Connection Alias**
- **CloudHub Platform**
- **Environment ID**
- **Stream Type**
- **Base URL**

➕ **Add New Collector**: Click the "Add new collector" button to configure a new data collector (see configuration form below).

🔧 **Manage Collectors**: Use the actions menu to delete or modify existing collectors.

> 💡 **Portal-Only Feature**: This configuration interface is only available when viewing the connector in the Microsoft Sentinel portal. You cannot configure data collectors through this static documentation.

**Add Mulesoft CloudHub Connection**

*Configure a connection to a Mulesoft CloudHub environment*

When you click the "Add Connection" button in the portal, a configuration form will open. You'll need to provide:

*Base Configuration*

### Connection Settings

- **Connection Alias** (required): e.g., US-Production
- **Mulesoft API Base URL** (required): https://anypoint.mulesoft.com
*CloudHub Platform*

*Connected App Authentication*

- **Connected App Client ID** (required): Client ID from Access Management > Connected Apps
- **Connected App Client Secret** (required): Connected App secret value
*Environment Configuration*

### Environment Settings

- **Environment ID** (required): CloudHub Environment ID (found in Anypoint Platform)

> 💡 **Portal-Only Feature**: This configuration form is only available in the Microsoft Sentinel portal.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

