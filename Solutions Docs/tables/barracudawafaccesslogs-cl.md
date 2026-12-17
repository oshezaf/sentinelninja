# BarracudaWAFAccessLogs_CL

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

## Schema (35 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF%5CData%20Connectors%5CBarracudaWAFCCF/table_BarracudaWAFAccessLogs.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AuthenticatedUser | string | Identity established by appliance authentication for the client request, when available. |
| BytesReceived | long | Request body size in bytes |
| BytesSent | long | Response body size in bytes |
| CacheHit | string | Whether response was from cache |
| ClientIp | string | Client source IP |
| ClientPort | long | Client source port |
| ClientType | string | Appliance classification of the requester, such as browser or automated client. |
| ContentType | string | Request Content-Type |
| Cookie | string | HTTP Cookie header |
| CountryCode | string | GeoIP country code |
| EventDate | string | Date of the event |
| EventTime | string | Time of the event |
| Host | string | Host header |
| HttpMethod | string | Request verb sent by the client, such as GET, POST, or PUT. |
| HttpVersion | string | Protocol version used for the HTTP request, such as HTTP/1.1. |
| LogId | string | Unique log entry identifier |
| Protocol | string | Protocol (HTTP/HTTPS) |
| ProxyIp | string | Proxy IP address |
| ProxyPort | long | Transport port of the intermediary forwarding the client request. |
| QueryString | string | URL query string |
| Referer | string | HTTP Referer header |
| ResponseType | string | Response Content-Type |
| ServerIp | string | Backend server IP |
| ServerPort | long | Backend server port |
| ServiceIp | string | WAF service IP |
| ServiceName | string | WAF service name |
| ServicePort | long | WAF service port |
| SessionId | string | Session identifier |
| StatusCode | long | HTTP response status code |
| TimeGenerated | datetime | UTC event timestamp derived from the appliance event date, time, and log identifier. |
| TimeTaken | long | Request processing time in ms |
| UnitName | string | WAF unit name |
| Url | string | Requested URL path |
| UserAgent | string | Client User-Agent header |
| WfMatched | string | Whether a WAF rule matched |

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
| [BarracudaWAFAccessLogs](../parsers/barracudawafaccesslogs.md) | [Barracuda WAF](../solutions/barracuda-waf.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

