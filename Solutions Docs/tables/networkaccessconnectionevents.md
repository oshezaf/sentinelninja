# NetworkAccessConnectionEvents

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for NetworkAccessConnectionEvents table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | IT & Management Tools, Network, Security |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/networkaccessconnectionevents) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Content Items](#content-items-using-this-table)

## Schema (65 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/networkaccessconnectionevents)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable is `false` ingestion isn't billed to your Azure account |
| AgentVersion | string | The version of the agent connecting. |
| AIAgentId | string | The unique identifier of the AI agent associated with the connection. |
| AIAgentName | string | The name of the AI agent associated with the connection. |
| AppId | string | Destination Application ID accessed in Azure AD during the transaction. |
| ApplicationObjectId | string | Microsoft Entra directory object ID of the Enterprise Application for the Private Access connection. Distinct from AppId (the application appId/clientId). |
| AppLoginDeviceId | string | Identifier of the device associated with the Private Access connection. |
| AppLoginUserId | string | Identifier of the login user associated with the Private Access connection. |
| ClientDeviceName | string | The name of the client device making the connection. |
| ConnectionId | string | Unique identifier representing the connection this traffic log was initiated from. |
| ConnectorGroupId | string | Identifier of the connector group that served the Private Access connection. |
| CrossTenantAccessType | string | Indication of B2B connection. |
| DestinationFqdn | string | The destination device hostname, including domain information when available. |
| DestinationIp | string | The IP address of the connection or session destination. |
| DestinationPort | int | The destination IP port. |
| DeviceCategory | string | Device type the transaction originated from. Client, Branch, Secure Enterprise Browser. |
| DeviceId | string | The ID of the source device as reported in the record. |
| DeviceJoinType | string | Device registration type, for BYOD scenarios. |
| DeviceOperatingSystem | string | The client connecting operating system type. |
| DeviceOperatingSystemVersion | string | The client connecting operating system version. |
| EventType | string | The type of the connection event. |
| ForwardingProfileId | string | The ID of the forwarding profile that matched the connection. |
| ForwardingProfileName | string | The name of the forwarding profile that matched the connection. |
| HomeTenantId | string | The home tenant ID for B2B scenarios. |
| InitiatingProcessName | string | The process initiating the traffic transaction. |
| IsAgentic | bool | Indicates whether the connection was detected as agentic. |
| IsLocal | bool | Represents if the connection was triggered by Intelligent Local Access. |
| IsTokenAgentic | bool | Indicates whether the token used in the connection was issued to an AI agent. |
| NetworkProtocol | string | The network protocol, IPv6 or IPv4. |
| PopProcessingRegion | string | Region where the request was processed by the backend service. |
| PrivateSourceIp | string | The private source IP address of the inner flow from which the connection originated. |
| RemoteNetworkId | string | The ID from which traffic was sent or received, providing visibility into the origin of the traffic. |
| RemoteNetworkSourceIp | string | The Remote Network IP address from which the connection or session originated. |
| SecurityPolicyId | string | The ID of the security policy within the security profile. |
| SecurityPolicyName | string | The name of the security policy within the security profile. |
| SecurityPolicyVersion | string | The version of the security policy within the security profile. |
| SecurityPrincipalType | string | The type of the security principal that initiated the connection. User, Device. |
| SecurityProfileId | string | The ID of the security profile that blocked the connection. |
| SecurityProfileName | string | The name of the security profile that blocked the connection. |
| SecurityProfileVersion | string | The version of the security profile that blocked the connection. |
| SecurityRuleId | string | The ID of the rule that determined the action. |
| SourceIp | string | The IP address from which the connection or session originated. |
| SourceIpAutonomousSystemNumber | string | The autonomous system number (ASN) associated with the source IP address. |
| SourceIpCarrier | string | The network carrier associated with the source IP address. |
| SourceIpCity | string | The city associated with the source IP address. |
| SourceIpCountryCode | string | The two-letter country code associated with the source IP address. |
| SourceIpLatitude | real | The latitude coordinate associated with the source IP address. |
| SourceIpLongitude | real | The longitude coordinate associated with the source IP address. |
| SourceIpState | string | The state or region associated with the source IP address. |
| SourceIpStateCode | string | The source IP state or region code. |
| SourcePort | int | The IP port from which the connection originated. |
| SourcePrivateIp | string | The private IP address from which the connection or session originated. |
| SourceSystem | string | The type of agent the event was collected by. For example, `OpsManager` for Windows agent, either direct connect or Operations Manager, `Linux` for all Linux agents, or `Azure` for Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The date and time (UTC) that the event was generated. |
| Token3PExpiry | datetime | The expiry date of the access token used to access the private access application. |
| Token3PIssuedAt | datetime | The issued date of the access token used to access the private access application. |
| Token3PUniqueId | string | The unique token identifier of the access token used to access the private access application. |
| Token3PValidFrom | datetime | The validity date of the access token used to access the private access application. |
| TrafficType | string | The type of the target destination traffic. |
| TransportProtocol | string | The IP protocol used by the connection or session as listed in IANA protocol assignment. |
| Type | string | The name of the table |
| UserId | string | A machine-readable, alphanumeric, unique representation of the source user. |
| UserPrincipalName | string | The source username, including domain information when available. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [NetworkAccessConnectionEvents Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/networkaccessconnectionevents)

---

## Content Items Using This Table (1)

### Workbooks (1)

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AIGovernance](../content/github-only-aigovernance-b2429b32.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

