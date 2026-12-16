# NTANetAnalytics

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for NTANetAnalytics table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Network |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/ntanetanalytics) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Additional Information](#additional-information)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (93 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/ntanetanalytics)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AclGroup | string | Access control list group refers to the network security group associated with the network security group rule name (or) the network group associated with the security admin configuration which allowed or denied the connection. |
| AclRule | string | Access control list rule refers to the network security group rule name or the security admin rule name which allowed or denied the connection. |
| Action | string | Action taken for the record. For network flow records this would indicate whether the flow was allowed or denied. For example: Allow/Deny for Firewall logs. |
| AllowedInFlows | long | Count of inbound flows that were allowed. This represents the number of flows that shared the same four-tuple inbound to the network interface at which the flow was captured. |
| AllowedOutFlows | long | Count of outbound flows that were allowed(Outbound to the network interface at which the flow was captured). |
| AzureRegion | string | Azure region locations. |
| BytesDestToSrc | long | Represents bytes sent from the destination to the source of the flow. |
| BytesSrcToDest | long | Represents bytes sent from the source to the destination of the flow. |
| CompletedFlows | long | This is populated with non-zero value when a flow gets a Completed event. |
| ConnectingVnets | string | Space separated list of virtual network names. |
| ConnectionName | string | Connection Name. |
| ConnectionType | string | Type of the connection. Possible values are VNetPeering, VpnGateway, and ExpressRoute. |
| Country | string | Two letter country code (ISO 3166-1 alpha-2). |
| DeniedInFlows | long | Count of inbound flows that were denied(Inbound to the network interface at which the flow was captured). |
| DeniedOutFlows | long | Count of outbound flows that were denied(Outbound to the network interface at which the flow was captured). |
| Description | string | Additional information about the record, if required. For Firewall logs this would contain the ActionReason from the firewall. |
| DestApplicationGateway | string | Application gateway associated with the destination IP in the flow. |
| DestCloud | string | Cloud associated with the source IP in the flow. Possible values can be Public, Mooncake and Fairfax. |
| DestEnvironment | string | Environment associated with the destination IP in the flow. Possible values can be Prod and NonProd. |
| DestExpressRouteCircuit | string | Express route circuit associated with the destination IP in the flow. |
| DestIp | string | Destination IP address. |
| DestLoadBalancer | string | Load balancer associated with the destination IP in the flow. |
| DestLocalNetworkGateway | string | Local network gateway associated with the destination IP in the flow. |
| DestNetworkGroups | string | In case destination is tagged with a vnet, this is networkgroups that vnet belongs to. |
| DestNic | string | NIC associated with the destination IP in the flow. |
| DestPort | int | Destination port. |
| DestPublicIps | string | Destination public IP addresses flow information. |
| DestRegion | string | Azure region of virtual network/ network interface/ virtual machine to which the destination IP in the flow belongs to. |
| DestServiceId | string | Service ID associated with the destination IP in the flow. |
| DestServiceName | string | Service Name associated with the destination IP in the flow. |
| DestServiceTags | string | Service tag of DestPublicIps in format <Space separated list of destination public ips grouped by service tag>|<ServiceTag> |
| DestSubnet | string | Subnet associated with the destination IP in the flow. |
| DestSubscription | string | Subscription Id of virtual network/ network interface/ virtual machine to which the destination IP in the flow belongs to. |
| DestTenantId | string | Tenant ID associated with the destination IP in the flow. |
| DestTenantName | string | Tenant Name associated with the destination IP in the flow. |
| DestVm | string | Virtual machine associated with the destination IP in the flow. |
| ExpressRouteCircuitPeeringType | string | The peering type of the associated express route circuit for the flow. |
| FaSchemaVersion | string | Schema version for ingestion. |
| FlowDirection | string | Direction of the flow which can be inbound or outbound. |
| FlowEncryption | string | The type of flow encryption. |
| FlowEndTime | datetime | Last occurrence of the flow (which will get aggregated) in the flow log processing interval between "FlowIntervalStartTime_t" and "FlowIntervalEndTime_t". In terms of flow log v2, this field contains the time when the last flow with the same four-tuple started (marked as "B" in the raw flow record). |
| FlowIntervalEndTime | datetime | Ending time(in UTC) of the flow log processing interval. |
| FlowIntervalStartTime | datetime | Starting time(in UTC) of the flow log processing interval. This is time from which flow interval is measured. |
| FlowLogResourceId | string | The resource Id for the flow log |
| FlowStartTime | datetime | First occurrence of the flow (which will get aggregated) in the flow log processing interval between "FlowIntervalStartTime_t" and "FlowIntervalEndTime_t". |
| FlowStatus | string | Status of flow which can be allowed or denied. |
| FlowType | string | Category of the flows(allowed values are IntraVNet, InterVNet, S2S, P2S, AzurePublic, ExternalPublic, MaliciousFlow, Unknown Private, Unknown) based on IP addresses involved in flow. |
| IsFlowCapturedAtUdrHop | bool | True if flow gets captured at a UDR hop. |
| L4Protocol | string | Transport Protocol,T = TCP, U = UDP. |
| L7Protocol | string | Application Layer protocol name. |
| LogResourceId | string | The resource ID of the resource responsible for the log generation. Eg. flow log ID for VNet flow logs, firewall diagnostic log ID for firewall logs, etc. |
| MacAddress | string | MAC address of the network interface at which the flow was captured. |
| NsgList | string | Network Security Group(NSG) associated with the flow. This is a placeholder for NSG flow logging. |
| NsgRule | string | NSG rule that allowed or denied this flow. This is a placeholder for NSG flow logging. |
| NsgRuleType | string | The type of Network Security Group(NSG) rule used by the flow. This is a placeholder for NSG flow logging. |
| PacketsDestToSrc | long | Represents packets sent from the destination to the source of the flow. |
| PacketsSrcToDest | long | Represents packets sent from the source to the destination of the flow. |
| PrivateEndpointResourceId | string | Resource ID of the private endpoint resource. |
| PrivateLinkResourceId | string | Resource ID of the private link service. |
| PrivateLinkResourceName | string | Resource name of the private link service. |
| RecordCount | long | Count of individual records that were aggregated into this record. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| SrcApplicationGateway | string | Application gateway associated with the source IP in the flow. |
| SrcCloud | string | Cloud associated with the source IP in the flow. Possible values can be Public, Mooncake and Fairfax. |
| SrcEnvironment | string | Environment associated with the source IP in the flow. Possible values can be Prod and NonProd. |
| SrcExpressRouteCircuit | string | Express route circuit associated with the source IP in the flow. |
| SrcIp | string | Source IP address. |
| SrcLoadBalancer | string | Load balancer associated with the source IP in the flow. |
| SrcLocalNetworkGateway | string | Local network gateway associated with the source IP in the flow. |
| SrcNetworkGroups | string | In case source is tagged with a vnet, this is networkgroups that vnet belongs to. |
| SrcNic | string | NIC associated with the source IP in the flow. |
| SrcPorts | string | Pipe Separated Source Ports. |
| SrcPublicIps | string | Source public IP addresses flow information. |
| SrcRegion | string | Azure region of virtual network/ network interface/ virtual machine to which the source IP in the flow belongs to. |
| SrcServiceId | string | Service ID associated with the source IP in the flow. |
| SrcServiceName | string | Service Name associated with the source IP in the flow. |
| SrcServiceTags | string | Service tag of SrcPublicIps in format <Space separated list of source public ips grouped by service tag>|<ServiceTag> |
| SrcSubnet | string | Subnet associated with the source IP in the flow. |
| SrcSubscription | string | Subscription of the Azure virtual network/ network interface/ virtual machine to which the source IP in the flow belongs to. |
| SrcTenantId | string | Tenant ID associated with the source IP in the flow. |
| SrcTenantName | string | Tenant Name associated with the source IP in the flow. |
| SrcVm | string | Virtual machine associated with the source IP in the flow. |
| Status | string | Status of the ingestion. Possible values can be Completed, Partial or Failed. |
| SubType | string | Subtype of the ingestion. Values can be Flowlog and StatusMessage. |
| TargetResourceId | string | Target Resource Id for the resource where flow logging has been enabled. |
| TargetResourceType | string | Target Resource Type where flow logging is enabled. It can be virtual network(VNET)/subnet(SUBNET)/network interface(NIC). |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The time when the data gets ingested into the log analytics workspace. |
| TimeProcessed | datetime | Time(in UTC) at which the traffic analytics processed the raw flow logs from the storage account. |
| TrafficAnalyticsResourceId | string | Resource ID of the Traffic Analytics resource that is responsible for Traffic Analytics processing for this log source. |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [NTANetAnalytics Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/ntanetanalytics)

## Additional Information

📖 **Related Documentation:** [Traffic Analytics schema](https://learn.microsoft.com/azure/network-watcher/traffic-analytics-schema) - NSG and VNet flow log schema and data aggregation

---

## Content Items Using This Table (1)

### Workbooks (1)

**GitHub Only:** `FlowDirection == "Inbound"`<br>`FlowType == "MaliciousFlow"`<br>`SubType == "FlowLog"`

| Workbook |
|:-------------|
| [Azure Network Watcher-VnetFL](../content/github-only-azure-network-watcher-vnetfl-aa2a5da9.md) |

## Parsers Using This Table (1)

### ASIM Parsers (1) — Selection Criteria: `CompletedFlows != "0"`<br>`SubType == "FlowLog"`

| Parser | Schema | Product |
|:-------|:-------|:--------|
| [ASimNetworkSessionNTANetAnalytics](../asim/asimnetworksessionntanetanalytics.md) | NetworkSession | Azure NTANetAnalytics |

## Selection Criteria Summary (2 criteria, 2 total references)

References by type: 0 connectors, 1 content items, 1 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `FlowDirection == "Inbound"`<br>`FlowType == "MaliciousFlow"`<br>`SubType == "FlowLog"` | - | 1 | - | - | **1** |
| `CompletedFlows != "0"`<br>`SubType == "FlowLog"` | - | - | 1 | - | **1** |
| **Total** | **0** | **1** | **1** | **0** | **2** |

### CompletedFlows

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= 0` | - | - | 1 | - | **1** |

### FlowDirection

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Inbound` | - | 1 | - | - | **1** |

### FlowType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `MaliciousFlow` | - | 1 | - | - | **1** |

### SubType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `FlowLog` | - | 1 | 1 | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

