# XposedOrNotExposures_CL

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
- [Content Items](#content-items-using-this-table)

## Schema (5 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/XposedOrNot%5CData%20Connectors%5CXposedOrNotBreachLogs_ccf/XposedOrNotExposures_CL_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| BreachName | string | XposedOrNot breach identifier. |
| Domain | string | Verified domain monitored in XposedOrNot. |
| Email | string | Exposed email address on a monitored domain. |
| EmailDomain | string | Domain part of the exposed email address. |
| TimeGenerated | datetime | Time the record was ingested into the workspace. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [XposedOrNot](../solutions/xposedornot.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [XposedOrNot Breach Intelligence (via Codeless Connector Framework)](../connectors/xposedornot.md) |  |

---

## Content Items Using This Table (1)

### Analytic Rules (1)

**In solution [XposedOrNot](../solutions/xposedornot.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [XposedOrNot - New Breach Exposure Detected](../content/xposedornot-xposedornot-new-breach-exposure-detected-4fefb861-f370-4196-a9fd-07fe1ddbdcfc-b4b8f9c7.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

