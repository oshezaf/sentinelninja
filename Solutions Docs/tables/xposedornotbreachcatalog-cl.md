# XposedOrNotBreachCatalog_CL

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
- [Parsers](#parsers-using-this-table)

## Schema (16 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/XposedOrNot%5CData%20Connectors%5CXposedOrNotBreachLogs_ccf/XposedOrNotBreachCatalog_CL_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AddedDate | datetime | Date the breach was added to XposedOrNot. |
| BreachDescription | string | Description of the breach. |
| BreachDomain | string | Domain of the breached organization. |
| BreachedDate | datetime | Date the breach occurred. |
| BreachName | string | XposedOrNot breach identifier. |
| BreachType | string | Type of breach. |
| ExposedData | dynamic | List of data types exposed in the breach. |
| ExposedRecords | long | Total number of records exposed in the breach. |
| Industry | string | Industry of the breached organization. |
| IsSearchable | bool | Whether the breach is searchable in XposedOrNot. |
| IsSensitive | bool | Whether the breach is flagged as sensitive. |
| IsVerified | bool | Whether the breach is verified. |
| LogoUrl | string | Logo of the breached organization. |
| PasswordRisk | string | Password risk level: plaintext, easytocrack, hardtocrack or unknown. |
| ReferenceUrl | string | Reference link for the breach. |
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

## Content Items Using This Table (2)

### Analytic Rules (1)

**In solution [XposedOrNot](../solutions/xposedornot.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [XposedOrNot - New Breach Exposure Detected](../content/xposedornot-xposedornot-new-breach-exposure-detected-4fefb861-f370-4196-a9fd-07fe1ddbdcfc-b4b8f9c7.md) |  |

### Workbooks (1)

**In solution [XposedOrNot](../solutions/xposedornot.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [XposedOrNotBreachIntelligence](../content/xposedornot-xposedornotbreachintelligence-085e0ed8.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [XposedOrNotBreachExposures](../parsers/xposedornotbreachexposures.md) | [XposedOrNot](../solutions/xposedornot.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

