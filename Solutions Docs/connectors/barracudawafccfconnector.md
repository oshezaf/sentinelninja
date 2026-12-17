# Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Workbooks/Images/Logos/barracuda_logo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `BarracudaWAFCCFConnector` |
| **Publisher** | Microsoft |
| **Used in Solutions** | [Barracuda WAF](../solutions/barracuda-waf.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF/Data%20Connectors/BarracudaWAFCCF/ConnectorDefinition.json) |
| **DCR Definition Files** | [DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF/Data%20Connectors/BarracudaWAFCCF/DCR.json) |
| **CCF Configuration** | [PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF/Data%20Connectors/BarracudaWAFCCF/PollingConfig.json) |
| **CCF Capabilities** | `BarracudaWAF`, `Paging` |

Ingest logs from Barracuda Web Application Firewall (WAF) hardware or virtual appliances into Microsoft Sentinel using the [Barracuda WAF REST API v3.2](https://documentation.campus.barracuda.com/wiki/spaces/BWAFv76/pages/2721541). The connector collects web-firewall, access, audit, system, and network-firewall logs. Barracuda WAF-as-a-Service (WAAS) is not supported by this connector.



Microsoft recommends this CCF connector instead of the deprecated legacy agent connector in this solution. It uses five custom tables and query alias parsers, not CommonSecurityLog or barracuda_CL. Migrate existing queries and alerts, verify ingestion, and then disable overlapping legacy collection to avoid duplicate data and costs.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`BarracudaWAFAccessLogs_CL`](../tables/barracudawafaccesslogs-cl.md) | ? | ✓ | ? |
| [`BarracudaWAFAuditLogs_CL`](../tables/barracudawafauditlogs-cl.md) | ? | ✓ | ? |
| [`BarracudaWAFNetworkFirewallLogs_CL`](../tables/barracudawafnetworkfirewalllogs-cl.md) | ? | ✓ | ? |
| [`BarracudaWAFSystemLogs_CL`](../tables/barracudawafsystemlogs-cl.md) | ? | ✓ | ? |
| [`BarracudaWAFWebFirewallLogs_CL`](../tables/barracudawafwebfirewalllogs-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Barracuda WAF REST API Access**: An active Barracuda WAF appliance with REST API enabled. The appliance must be reachable from Microsoft Sentinel's infrastructure. Ensure the configured HTTPS management/API port (default: 8443) is accessible. Refer to the [Barracuda WAF REST API documentation](https://documentation.campus.barracuda.com/wiki/spaces/BWAFv76/pages/2721541) for details.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Prepare your Barracuda WAF appliance**

Enable REST API access and ensure the appliance is reachable from Microsoft Sentinel.
This connector supports Barracuda WAF hardware and virtual appliances only, not Barracuda WAF-as-a-Service (WAAS). Use your appliance's HTTPS management hostname and port, not a Barracuda SSO portal or a protected application's address.
Follow the [Barracuda WAF REST API documentation](https://documentation.campus.barracuda.com/wiki/spaces/BWAFv76/pages/2721541) to enable API access and obtain the appliance URL and administrator credentials.

Use an HTTPS base URL including a custom port when needed (for example, `https://waf.example.com:8443`). Do not include a URL path, query string, fragment, or trailing slash.

The connector sends the username and password to `/restapi/v3.2/login` and uses the returned session token as the HTTP Basic username with an empty password to collect web-firewall, access, audit, system, and network-firewall logs. Use appliance administrator or appropriately permissioned role-based credentials, not your Barracuda SSO credentials.
The appliance must use an HTTPS certificate signed by a trusted certificate authority. Self-signed certificates are not supported.
Keep the Session Expiration Length on the appliance (BASIC > Administration > Web Interface Settings) at 20 minutes or more (the default is 20 minutes). The API session token expires after this period, and shorter values cause periodic gaps in collected logs.

**2. Add and manage connections**

Each instance collects all five log types from one Barracuda WAF appliance.
Select **Add new instance**, enter a unique connection name, appliance URL, username, and password, then select **Connect**. Each instance appears as five log-type entries in the connection grid.

If setup fails, check your credentials, appliance reachability, and certificate trust. After connecting, use the data-received chart and sample queries to verify ingestion.

**3. Connections**

Add an appliance or select connection entries to delete.
**Connector Management Interface**

This section is an interactive interface in the Microsoft Sentinel portal that allows you to manage your data collectors.

📊 **View Existing Collectors**: A management table displays all currently configured data collectors with the following information:
- **Connection name**
- **API endpoint**
- **Data type**

➕ **Add New Collector**: Click the "Add new collector" button to configure a new data collector (see configuration form below).

🔧 **Manage Collectors**: Use the actions menu to delete or modify existing collectors.

> 💡 **Portal-Only Feature**: This configuration interface is only available when viewing the connector in the Microsoft Sentinel portal. You cannot configure data collectors through this static documentation.

**Barracuda WAF connector**

*Add a Barracuda WAF appliance*

When you click the "Add new instance" button in the portal, a configuration form will open. You'll need to provide:

*Connection settings*

- **Connection name** (required): Enter a unique name for this connection
- **WAF appliance API Base URL** (required): https://waf.example.com:8443
- **Username** (required): Enter your WAF administrator username
- **Password** (required): Enter your WAF administrator password

> 💡 **Portal-Only Feature**: This configuration form is only available in the Microsoft Sentinel portal.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

