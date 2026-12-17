# BarracudaWAFSystemLogs_CL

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

## Schema (14 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Barracuda%20WAF%5CData%20Connectors%5CBarracudaWAFCCF/table_BarracudaWAFSystemLogs.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AdditionalData | string | Additional event context |
| EventDate | string | Date of the event |
| EventId | string | System event identifier |
| EventMessage | string | Descriptive event message |
| EventTime | string | Time of the event |
| LogId | string | Unique log entry identifier |
| LogType | string | Log type classification |
| ModuleName | string | System module that generated the log |
| NotificationName | string | Alert notification name if triggered |
| Severity | string | Severity level |
| SourceIp | string | Source IP if applicable |
| TimeGenerated | datetime | UTC event timestamp derived from the appliance event date, time, and log identifier. |
| UnitName | string | WAF unit name |
| UserName | string | User associated with the event |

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
| [BarracudaWAFSystemLogs](../parsers/barracudawafsystemlogs.md) | [Barracuda WAF](../solutions/barracuda-waf.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

