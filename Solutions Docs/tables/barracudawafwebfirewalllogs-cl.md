# BarracudaWAFWebFirewallLogs_CL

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

## Schema (34 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF%5CData%20Connectors%5CBarracudaWAFCCF/table_BarracudaWAFWebFirewallLogs.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| Action | string | Action taken by the WAF (LOG, DENY, etc.) |
| Attack | string | Attack name/type detected |
| AttackCategory | string | Category of the attack (e.g., SQL Injection) |
| AttackDetail | string | Detailed description of the attack |
| AuthenticatedUser | string | Authenticated user name if applicable |
| ClientFingerprint | string | Client fingerprint identifier |
| ClientIp | string | Source IP address of the client |
| ClientPort | long | Source port of the client |
| ClientRiskScore | long | Cumulative client risk score |
| ClientType | string | Client type classification |
| CountryCode | string | GeoIP country code of client |
| EventDate | string | Date of the event (YYYY-MM-DD) |
| EventTime | string | Time of the event (HH:mm:ss.ff) |
| FollowUpAction | string | Follow-up action taken |
| Host | string | Target host header |
| HttpMethod | string | HTTP method (GET, POST, etc.) |
| LogId | string | Unique log entry identifier |
| Protocol | string | Protocol (HTTP or HTTPS) |
| ProxyIp | string | Proxy IP address |
| ProxyPort | long | Proxy port number |
| QueryString | string | URL query string |
| Referer | string | HTTP Referer header |
| RiskScore | long | Risk score assigned to the event |
| Rule | string | Rule that matched |
| RuleType | string | Type of rule that matched |
| ServiceAppId | string | WAF service application/rule ID |
| ServiceIp | string | WAF service IP address |
| ServiceName | string | WAF service that received the request |
| ServicePort | long | WAF service port |
| SessionId | string | Session identifier |
| Severity | string | Severity level (Alert, Warning, etc.) |
| TimeGenerated | datetime | UTC event timestamp derived from the appliance event date, time, and log identifier. |
| Url | string | Requested URL path |
| UserAgent | string | Client User-Agent header |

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
| [BarracudaWAFWebFirewallLogs](../parsers/barracudawafwebfirewalllogs.md) | [Barracuda WAF](../solutions/barracuda-waf.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

