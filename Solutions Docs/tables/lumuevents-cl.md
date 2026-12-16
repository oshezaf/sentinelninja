# LumuEvents_CL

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

## Schema (19 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Lumu%20Defender%5CData%20Connectors%5CLumuDefender_ccf/LumuDefender_table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| affectedEndpoints | int | Number of endpoints affected by the Lumu detected incident |
| affectedUsers | int | Number of users affected by the Lumu detected incident |
| comment | string | Comment added to the Lumu incident, if any |
| companyName | string | Name of the company / Lumu tenant reporting the event |
| description | string | Short description of the incident reported by Lumu |
| environmentDistribution | dynamic | Incident event's distribution across Lumu labels |
| events | int | Number of related events with the Lumu incident |
| eventType | string | The event type reported by the Lumu integration |
| groupingFields | dynamic | Fields used to group the anomaly detected and reported by Lumu |
| hasPlaybackEvents | bool | Indicates if the incident was detected by Lumu Playback's Retrospective Threat Hunting |
| incidentId | string | Unique incident identifier in Lumu |
| incidentTypes | dynamic | List of the matching incident types reported by Lumu |
| lastEvent | dynamic | Details of the last event associated with the incident |
| offenders | dynamic | List of offenders associated with the activity detected and reported by Lumu |
| otherAffectedEntities | int | Number of other affected entities by the Lumu detected incident |
| status | string | Status of the incident in Lumu |
| targets | dynamic | Entities targeted by the Lumu detected incident |
| TimeGenerated | datetime | The time when the event was ingested by Microsoft Sentinel |
| timestamp | datetime | The time when the event occurred in Lumu |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Lumu Defender](../solutions/lumu-defender.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Lumu Defender](../connectors/lumudefender.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

