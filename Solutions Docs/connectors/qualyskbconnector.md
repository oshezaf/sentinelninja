# Qualys Knowledge Base (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qualys_logo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `QualysKbConnector` |
| **Publisher** | Qualys |
| **Used in Solutions** | [Qualys VM Knowledgebase](../solutions/qualys-vm-knowledgebase.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [QualysKB_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Qualys%20VM%20Knowledgebase/Data%20Connectors/QualysKB_ccf/QualysKB_ConnectorDefinition.json) |
| **DCR Definition Files** | [QualysKB_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Qualys%20VM%20Knowledgebase/Data%20Connectors/QualysKB_ccf/QualysKB_DCR.json) |
| **CCF Configuration** | [QualysKB_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Qualys%20VM%20Knowledgebase/Data%20Connectors/QualysKB_ccf/QualysKB_PollingConfig.json) |
| **CCF Capabilities** | `Basic` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#qualys-knowledge-base-via-codeless-connector-framework) |

Ingest Qualys Knowledge Base Vulnerability Data into Microsoft Sentinel using version 4.0 of the Qualys API. Add independent connections for multiple Qualys instances, each with its own API endpoint, credentials, and filters.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`QualysKnowledgeBase`](../tables/qualysknowledgebase.md) | ✓ | ✓ | ✓ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Qualys API access**: Requires a Qualys User Account with read access to the Knowledge Base endpoints.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Upgrade an existing connection**
Before upgrading, open the existing Qualys KB connector page, select **Disconnect Qualys KB**, and confirm the legacy connection is disconnected. After upgrading, select **Add Connection** and reconnect using a unique **Connection Alias**.

If you already upgraded and cannot see or manage the legacy connection, an empty grid does not mean it stopped. Do not add a connection for the same source until the legacy connection is confirmed disconnected.

**2. Qualys KB connections**

Add a connection for each Qualys instance. Select connections in the grid to delete them without affecting other connections.
**Connector Management Interface**

This section is an interactive interface in the Microsoft Sentinel portal that allows you to manage your data collectors.

📊 **View Existing Collectors**: A management table displays all currently configured data collectors with the following information:
- **Connection Alias**
- **API Server URL**

➕ **Add New Collector**: Click the "Add new collector" button to configure a new data collector (see configuration form below).

🔧 **Manage Collectors**: Use the actions menu to delete or modify existing collectors.

> 💡 **Portal-Only Feature**: This configuration interface is only available when viewing the connector in the Microsoft Sentinel portal. You cannot configure data collectors through this static documentation.

**Add Qualys KB connection**

*Configure a Qualys instance*

When you click the "Add Connection" button in the portal, a configuration form will open. You'll need to provide:

*Connection settings*

- **Connection Alias** (required): Enter a unique alias for this connection
## Step 1: Set Credentials
Provide your Qualys API credentials to enable data ingestion from the Qualys Knowledge Base.

To gather data from Qualys VM, you need to provide the following resources:

- **API Credentials**: username and password for an account with read access to the Knowledge Base API. You can find the exact permissions needed in the [Qualys API documentation](https://docs.qualys.com/en/vm/qweb-all-api/get_started/get_started.htm).

- **API Server URL**: the Qualys API server URL specific to your region. You can find the exact API server URL for your region [here](https://www.qualys.com/platform-identification/#api-urls)

- **API Server URL** (required): Enter API Server URL
- **Username** (required): Enter Qualys username
- **Password** (required): Enter your Qualys password or token
## Step 2: Set Any Optional Filters

Configure optional filters to customize which vulnerabilities are ingested. Learn more about available filters in the [Qualys API documentation](https://docs.qualys.com/en/vm/qweb-all-api/get_started/get_started.htm).

### 2a. Filter by Patch Status 
Choose to only show vulnerabilities that are patchable or not patchable.

- **Include vulnerabilities that are:** (required): Select from available options
  - Both patchable and unpatchable (default)
  - Patchable only
  - Unpatchable only
### 2b. Filter by Discovery Method and Authentication Types 
Choose to only receive vulnerabilities assigned a certain discovery method or having specific authentication types.

- **Discovery Method** (required): Select from available options
  - All methods (default)
  - Remote
  - Authenticated
  - Remote Only
  - Authenticated Only
  - ... and 1 more options
- **Discovery Authentication Types** (optional): e.g., Windows, Oracle, Unix, SNMP (comma-separated)
## Step 3: Review and Connect
Review this instance's API endpoint, credentials, and filters, then connect to start ingesting Qualys Knowledge Base data into Microsoft Sentinel.


> 💡 **Portal-Only Feature**: This configuration form is only available in the Microsoft Sentinel portal.


**3. Complete Azure Function migration**
After validating that CCF & Azure Function (if applicable) records are available in 'QualysKB', disable the legacy Azure Function for the migrated source to prevent duplicate ingestion.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

