# Rapid7 Insight Platform Vulnerability Management Reports (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `Rapid7InsightVMConnector` |
| **Publisher** | Microsoft |
| **Used in Solutions** | [Rapid7InsightVM](../solutions/rapid7insightvm.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [Rapid7InsightVM_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Rapid7InsightVM/Data%20Connectors/Rapid7InsightVM_CCP/Rapid7InsightVM_ConnectorDefinition.json) |
| **DCR Definition Files** | [Rapid7InsightVM_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Rapid7InsightVM/Data%20Connectors/Rapid7InsightVM_CCP/Rapid7InsightVM_DCR.json) |
| **CCF Configuration** | [Rapid7InsightVM_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Rapid7InsightVM/Data%20Connectors/Rapid7InsightVM_CCP/Rapid7InsightVM_PollingConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging`, `POST`, `Nested` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#rapid7-insight-platform-vulnerability-management-reports-via-codeless-connector-framework) |

The [Rapid7 Insight VM](https://www.rapid7.com/products/insightvm/) Report data connector provides the capability to ingest Scan reports and vulnerability data into Microsoft Sentinel through the REST API from the Rapid7 Insight platform (Managed in the cloud). Refer to [API documentation](https://docs.rapid7.com/insight/api-overview/) for more information. The connector provides ability to get events which helps to examine potential security risks, analyze your team's use of collaboration, diagnose configuration problems and more.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`Rapid7InsightVMCloudAssets`](../tables/rapid7insightvmcloudassets.md) | ✓ | ✓ | ✓ |
| [`Rapid7InsightVMCloudVulnerabilities`](../tables/rapid7insightvmcloudvulnerabilities.md) | ✓ | ✓ | ✓ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.
- **Keys** (Workspace): read permissions to shared keys for the workspace are required. [See the documentation to learn more about workspace keys](https://docs.microsoft.com/azure/azure-monitor/platform/agent-windows#obtain-workspace-id-and-key).

**Custom Permissions:**
- **REST API Credentials**: **InsightVMAPIKey** is required for REST API. [See the documentation to learn more about API](https://docs.rapid7.com/insight/api-overview/). Check all [requirements and follow the instructions](https://docs.rapid7.com/insight/managing-platform-api-keys/) for obtaining credentials

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

Follow the instructions to configure the Rapid7 InsightVM connector.

ℹ️ **Note:** This data connector depends on a parsers based on a Kusto Function to work as expected **[InsightVMAssets](https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Solutions/Rapid7InsightVM/Parsers/InsightVMAssets.yaml)** and **[InsightVMVulnerabilities](https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Solutions/Rapid7InsightVM/Parsers/InsightVMVulnerabilities.yaml)** which is deployed with the Microsoft Sentinel Solution.
**Important:** The Rapid7 v4 API endpoint may not consistently return all expected logs. To improve results, set the query window with an appropriate buffer beyond your scan interval. For example, if scans run every 60 minutes, set the query window to 75 minutes. The optimal buffer depends on your environment and should be adjusted as needed. We are actively working with the Rapid7 support team to address this API reliability issue.

**2. Existing connections**
This connector now supports multiple instances. Existing pollers continue running but may not appear in the grid. We recommend disconnecting the old version and connect this new version for proper operation. Verify ingestion by querying the `Rapid7InsightVMCloudAssets` and `Rapid7InsightVMCloudVulnerabilities` tables in Log Analytics.

**3. Rapid7 Insight VM connections**

Add a connection for each Rapid7 instance or account. Each connection has an Assets and a Vulnerabilities row. To remove a whole connection, select both of its rows and delete them. Deleting a row removes only that poller.
**Connector Management Interface**

This section is an interactive interface in the Microsoft Sentinel portal that allows you to manage your data collectors.

📊 **View Existing Collectors**: A management table displays all currently configured data collectors with the following information:
- **Connection Alias**
- **Region**
- **Data Type**
- **API Endpoint**

➕ **Add New Collector**: Click the "Add new collector" button to configure a new data collector (see configuration form below).

🔧 **Manage Collectors**: Use the actions menu to delete or modify existing collectors.

> 💡 **Portal-Only Feature**: This configuration interface is only available when viewing the connector in the Microsoft Sentinel portal. You cannot configure data collectors through this static documentation.

**Add Rapid7 Insight VM connection**

*Configure a new connection*

When you click the "Add Connection" button in the portal, a configuration form will open. You'll need to provide:

*Connection settings*

- **Connection Alias** (required): Enter a unique alias for this connection
[Follow the instructions](https://docs.rapid7.com/insight/managing-platform-api-keys/) to obtain the credentials. 
 1. In Rapid7 InsightVM, generate an **API Key**. 
 2. Note your **Region** and **API Key**.

- **Region** (required): us, eu, etc.
- **API Key** (required): API Key
- **Query window (minutes)** (required): Select from available options
  - 15 mins
  - 40 mins
  - 1 hour + 15 mins
  - 24 hours + 15 mins

> 💡 **Portal-Only Feature**: This configuration form is only available in the Microsoft Sentinel portal.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

