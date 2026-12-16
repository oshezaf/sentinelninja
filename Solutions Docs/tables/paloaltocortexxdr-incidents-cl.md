# PaloAltoCortexXDR_Incidents_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (38 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Palo%20Alto%20Cortex%20XDR%5CData%20Connectors%5CCortexXDR_ccp/table_incidents.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AlertCategories | dynamic | Alert categories |
| AlertCount | int | Alert count |
| AlertsGroupingStatus | string | Alerts grouping status |
| AssignedUserMail | string | Assigned user mail |
| assignedUserPrettyName | string | Assigned user pretty name |
| ConnectorName | string | Connector name |
| CreationTime | datetime | Creation time |
| CriticalSeverityAlertCount | int | Critical severity alert count |
| Description | string | Description |
| DetectionTime | datetime | Detection time |
| HighSeverityAlertCount | int | High severity alert count |
| HostCount | int | Host count |
| Hosts | dynamic | Hosts |
| IncidentId | string | Incident id |
| IncidentName | string | Incident name |
| IncidentSources | dynamic | Incident sources |
| LowSeverityAlertCount | int | Low severity alert count |
| ManualDescription | string | Manual description |
| ManualScore | int | Manual score |
| ManualSeverity | string | Manual severity |
| MedSeverityAlertCount | int | Med severity alert count |
| MitreTacticsIdsAndNames | dynamic | Mitre tactics ids and names |
| MitreTechniquesIdsAndNames | dynamic | Mitre techniques ids and names |
| ModificationTime | datetime | Modification time |
| Notes | string | Notes |
| OriginalTags | dynamic | Original tags |
| ResolveComment | string | Resolve comment |
| ResolvedTimestamp | datetime | Resolved timestamp |
| RuleBasedScore | int | Rule based score |
| Severity | string | Severity |
| Starred | bool | Starred |
| Status | string | Status |
| Tags | dynamic | Tags |
| TimeGenerated | datetime |  |
| UserCount | int | User count |
| Users | dynamic | Users |
| WildfireHits | int | Wildfire hits |
| XdrUrl | string | Xdr url |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Palo Alto Cortex XDR (via Codeless Connector Framework)](../connectors/cortexxdrdataconnector.md) |  |

---

## Content Items Using This Table (3)

### Analytic Rules (3)

**In solution [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cortex XDR Incident - High](../content/palo-alto-cortex-xdr-cortex-xdr-incident-high-06263265-ff65-43ff-8b15-6ac82325a672-38ff1458.md) |  |
| [Cortex XDR Incident - Low](../content/palo-alto-cortex-xdr-cortex-xdr-incident-low-0d3fbeba-f9c9-40c7-9b71-8afb1816d7b2-8a53b87c.md) |  |
| [Cortex XDR Incident - Medium](../content/palo-alto-cortex-xdr-cortex-xdr-incident-medium-2e638f3d-611f-4281-81b1-1fd4aa240ffb-e5042f93.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [PaloAltoCortexXDR_Incidents](../parsers/paloaltocortexxdr-incidents.md) | [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

