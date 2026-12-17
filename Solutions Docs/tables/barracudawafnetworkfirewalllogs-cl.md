# BarracudaWAFNetworkFirewallLogs_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Parsers](#parsers-using-this-table)

## Schema (19 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF%5CData%20Connectors%5CBarracudaWAFCCF/table_BarracudaWAFNetworkFirewallLogs.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AclName | string | ACL rule name that matched |
| Action | string | Action taken (DENY, LOG, ALLOW) |
| AdditionalData | string | Additional event context |
| ByteCount | long | Number of bytes |
| CountryCode | string | GeoIP country code |
| DestinationIp | string | Destination IP address |
| DestinationPort | long | Transport-layer port targeted on the receiving endpoint of the network connection. |
| EventDate | string | Date of the event |
| EventTime | string | Time of the event |
| Interface | string | Network interface (WAN, LAN) |
| LogId | string | Unique log entry identifier |
| PacketCount | long | Number of packets |
| Protocol | string | Network protocol (TCP, UDP, ICMP) |
| RuleName | string | Firewall rule name |
| Severity | string | Severity level |
| SourceIp | string | Source IP address |
| SourcePort | long | Transport-layer port used by the initiating endpoint of the network connection. |
| TimeGenerated | datetime | UTC event timestamp derived from the appliance event date, time, and log identifier. |
| UnitName | string | WAF unit name |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Barracuda WAF](../solutions/barracuda-waf.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Barracuda Web Application Firewall (WAF) (via Codeless Connector Framework)](../connectors/barracudawafccfconnector.md) |  |

---

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [BarracudaWAFNetworkFirewallLogs](../parsers/barracudawafnetworkfirewalllogs.md) | [Barracuda WAF](../solutions/barracuda-waf.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

