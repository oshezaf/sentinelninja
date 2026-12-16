# WVDConnections

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for WVDConnections table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Azure Virtual Desktop |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/wvdconnections) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Resource Types](#resource-types)

## Schema (33 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/wvdconnections)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| AadTenantId | string | The AAD tenant Id of the user. |
| ClientOS | string | The OS of the client that is connecting (if available). |
| ClientSideIPAddress | string | The remote IP address from the client side. |
| ClientType | string | The type of the client that is connecting (if available). |
| ClientVersion | string | The version of the client that is connecting (if available). |
| ConnectionType | string | The type of connection - either RAIL (RemoteApp Integrated Locally) or Desktop. |
| CorrelationId | string | The activity Id. |
| GatewayRegion | string | The region of the WVD Gateway for the server side user connection. |
| IsClientPrivateLink | string | True if the client side of this connection used a private link endpoint during orchestration. |
| IsSessionHostPrivateLink | string | True if the session host side of this connection used a private link endpoint during orchestration. |
| PredecessorConnectionId | string | The predecessor Correlation Id of the connection, if the current connection is an auto-reconnect. |
| ResourceAlias | string | The alias of the app that the user attempted to connect to. |
| SessionHostAgentVersion | string | The version of the WVD Agent running on the machine where the user connection was orchestrated. |
| SessionHostAzureVmId | string | The Azure VM Id of the machine where the user connection was orchestrated. |
| SessionHostIPAddress | string | The IP address of the machine where the user connection was orchestrated. |
| SessionHostJoinType | string | The type of the domain join for the Session Host - either DomainJoined, HybridAzureADJoined or AzureADJoined. |
| SessionHostName | string | The FQDN of the machine where the user connection was orchestrated. |
| SessionHostOSDescription | string | The OS SKU description of the machine where the user connection was orchestrated. |
| SessionHostOSVersion | string | The OS version of the machine where the user connection was orchestrated. |
| SessionHostPoolType | string | The type of session host pool - either SharedDesktop or PersonalDesktop. |
| SessionHostSessionId | string | The Session Id of WVD RDP Stack running on the machine where the user connection was orchestrated. |
| SessionHostSxSStackVersion | string | The version of the WVD RDP Stack running on the machine where the user connection was orchestrated. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| State | string | The state of the connection. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The timestamp (UTC) of the event. |
| TransportType | string | The type of transport used by the RDP connection: Shortpath, TURN, Websocket. |
| Type | string | The name of the table |
| UserName | string | The user who initiated the connection. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [WVDConnections Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/wvdconnections)

---

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.desktopvirtualization/hostpools`

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

