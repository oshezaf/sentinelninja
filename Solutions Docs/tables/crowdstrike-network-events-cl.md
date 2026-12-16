# CrowdStrike_Network_Events_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Category** | Crowdstrike |
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Parsers](#parsers-using-this-table)

## Schema (64 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection%5CData%20Connectors%5CCrowdStrikeS3FDR_ccp/CrowdStrike_Network_Events_CL.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AdditionalFields | dynamic |  |
| aid | string |  |
| aip | string |  |
| BoundingLimitCount | long |  |
| BoundingLimitDuration | string |  |
| cid | string |  |
| CommandLine | string |  |
| ConfigBuild | string |  |
| ConfigStateHash | string |  |
| ConnectionDirection | string |  |
| ConnectionFlags | string |  |
| ContextProcessId | string |  |
| ContextThreadId | string |  |
| ContextTimeStamp | real |  |
| CrowdStrikeId | string |  |
| EffectiveTransmissionClass | string |  |
| Entitlements | string |  |
| event_platform | string |  |
| event_simpleName | string |  |
| EventOrigin | string |  |
| FirewallAction | string |  |
| HbfwRuleFlags | string |  |
| HbfwRuleId | string |  |
| IcmpCode | string |  |
| IcmpType | string |  |
| ImageFileName | string |  |
| InContext | string |  |
| InterfaceAlias | string |  |
| InterfaceIndex | long |  |
| IsUnique | string |  |
| LocalAddressIP4 | string |  |
| LocalAddressIP6 | string |  |
| LocalAddressMaskIP4 | string |  |
| LocalAddressMaskIP6 | string |  |
| LocalPort | long |  |
| LocalPortRangeOperation | string |  |
| LocalPortRangeStart | string |  |
| name | string |  |
| NegateInterface | string |  |
| NegateLocalAddress | string |  |
| NegateRemoteAddress | string |  |
| NeighborList | string |  |
| NetLuidIndex | long |  |
| NetworkProfile | string |  |
| OciContainerId | string |  |
| PhysicalAddress | string |  |
| PolicyIdentifier | string |  |
| Protocol | string |  |
| RemoteAddressIP4 | string |  |
| RemoteAddressIP6 | string |  |
| RemoteAddressMaskIP4 | string |  |
| RemoteAddressMaskIP6 | string |  |
| RemoteAddressString | string |  |
| RemotePort | long |  |
| RemotePortRangeOperation | string |  |
| RemotePortRangeStart | string |  |
| RuleAction | string |  |
| RuleMatchCount | long |  |
| RuleMatchCountSinceLastReport | long |  |
| TcpConnectErrorCode | string |  |
| TimeGenerated | datetime | The timestamp (UTC) reflecting the time in which the event was generated. |
| timestamp | long |  |
| TreeId | string |  |
| UserName | string |  |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [CrowdStrike Falcon Data Replicator (User Managed AWS-S3) (via Codeless Connector Framework)](../connectors/crowdstrikefalcons3ccpdefinition.md) |  |

---

## Parsers Using This Table (1)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimNetworkSessionCrowdStrikeFalconDataReplicator](../asim/asimnetworksessioncrowdstrikefalcondatareplicator.md) | NetworkSession | CrowdStrike Falcon Data Replicator |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

