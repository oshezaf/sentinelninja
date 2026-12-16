# PrivaraUnmaskJobs_CL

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

## Schema (27 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/PrivaraUnmaskJobs_CL.json)

| Column Name | Type |
|:------------|:-----|
| Android | dynamic |
| AndroidRanOn | string |
| BatchId | string |
| C2 | dynamic |
| C2Count | int |
| CanceledReason | string |
| ChargeCents | int |
| CompletedAt | datetime |
| ContinuedAs | string |
| CreatedAt | datetime |
| DuplicateOf | string |
| Family | string |
| FamilyConfidence | real |
| FileName | string |
| FinishedAt | datetime |
| IsTrial | bool |
| JobId | string |
| Label | string |
| Outcome | string |
| PackageName | string |
| RejectedCandidates | dynamic |
| RejectedCount | int |
| ReportUrl | string |
| SampleSHA256 | string |
| Status | string |
| TimeGenerated | datetime |
| WebUrl | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Privara Unmask](../solutions/privara-unmask.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Privara Unmask](../connectors/privaraunmaskccfdefinition.md) |  |

---

## Content Items Using This Table (2)

### Hunting Queries (1)

**In solution [Privara Unmask](../solutions/privara-unmask.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Privara Unmask - Analysed Android samples found on devices](../content/privara-unmask-privara-unmask-analysed-android-samples-found-on-devices-74484039-0b98-4fcf-9721-c8b4dab52ff9-b11d88d5.md) |  |

### Workbooks (1)

**In solution [Privara Unmask](../solutions/privara-unmask.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PrivaraUnmask](../content/privara-unmask-privaraunmask-3dacf0ab.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

