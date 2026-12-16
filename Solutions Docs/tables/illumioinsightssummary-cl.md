# IllumioInsightsSummary_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)

## Schema (12 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Illumio%20Insight%5CData%20Connectors%5CIllumioInsightsSummaryConnector_CCP/table_IllumioInsightsSummary.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| ComparisonEndDate | string | Comparision end date for the investigation |
| ComparisonStartDate | string | Comparision start date for the investigation |
| CreatedAt | long | Report created time |
| DataSources | dynamic | Data sources for the report |
| IllumioTenantId | string | Report tenant id |
| Persona | string | Report Persona |
| ReportId | string | Unique Report Identifier |
| ReportPayload | dynamic | Illumio Insights Agent Threat Report |
| SummaryEndDate | string | End date for the investigation |
| SummaryStartDate | string | Start date of the investigation |
| Tags | dynamic | Report Tags |
| TimeGenerated | datetime | Ingested Time |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Illumio Insight](../solutions/illumio-insight.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Illumio Insights Summary](../connectors/illumioinsightssummaryccp.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

