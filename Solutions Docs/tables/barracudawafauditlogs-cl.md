# BarracudaWAFAuditLogs_CL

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

## Schema (18 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF%5CData%20Connectors%5CBarracudaWAFCCF/table_BarracudaWAFAuditLogs.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AdditionalData | string | Additional context about the change |
| AdminName | string | Administrator who made the change |
| ChangeType | string | Type of change (Add, Modify, Delete) |
| CommandName | string | Command executed (Set, Create, Delete, etc.) |
| EventDate | string | Date of the event |
| EventTime | string | Time of the event |
| LogId | string | Unique log entry identifier |
| LoginIp | string | IP address of the admin session |
| LoginPort | long | Port of the admin session |
| NewValue | string | New value after the change |
| ObjectName | string | Name of the object modified |
| ObjectType | string | Type of object modified |
| OldValue | string | Previous value before the change |
| SessionId | string | Admin session identifier |
| TimeGenerated | datetime | UTC event timestamp derived from the appliance event date, time, and log identifier. |
| TransactionId | string | Transaction identifier |
| TransactionType | string | Transaction type (configuration, etc.) |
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
| [BarracudaWAFAuditLogs](../parsers/barracudawafauditlogs.md) | [Barracuda WAF](../solutions/barracuda-waf.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

