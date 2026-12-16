# Perimeter81ActivityLogsV2_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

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

## Schema (12 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Perimeter%2081%5CData%20Connectors%5CPerimeter81PushConnector_CCF/table_Perimeter81ActivityLogsV2.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| ActorEmail | string | Actor from the CEF createdBy extension; may be an email address or a system identity. |
| CefExtensions | dynamic | Parsed CEF extensions. Semicolons are replaced with spaces for CEF parsing; RawData is unchanged. |
| EventCategory | string | Activity category from category, falling back to product_family for SASE events. |
| EventId | string | Event identifier from the CEF id extension. |
| EventName | string | Activity name from event, falling back to product for SASE events. |
| EventTime | datetime | Event timestamp from createdAt, falling back to time for SASE events. |
| Message | string | Activity details from eventData, falling back to the message in the SASE data JSON extension. |
| Module | string | Originating module, such as HarmonySASE or CLOUDINFRA. |
| ParseStatus | string | Parsed, Batched, NonCef, or MalformedCef. Batched and unparsed payloads remain in RawData. |
| RawData | string | Original Check Point payload, preserved unchanged including Syslog framing and batched events. |
| Severity | string | Severity from the CEF severity extension. |
| TimeGenerated | datetime | Required source timestamp supplied by Check Point Event Forwarding |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Perimeter 81](../solutions/perimeter-81.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Perimeter 81 Activity Logs (Push Connector via Codeless Connector Framework)](../connectors/perimeter81pushconnector.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

