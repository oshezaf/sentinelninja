# PolySwarmSandbox_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)

## Schema (19 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/PolySwarmSandbox_CL.json)

| Column Name | Type |
|:------------|:-----|
| ArtifactType | string |
| Community | string |
| CompletedAt | datetime |
| CreatedAt | datetime |
| Family | string |
| FileName | string |
| IncidentArmId | string |
| Provider | string |
| ReportUrl | string |
| Score | real |
| Sha256 | string |
| Source | string |
| TaskId | string |
| Techniques | dynamic |
| TenantId | string |
| TimeGenerated | datetime |
| Type | string |
| Url | string |
| Verdict | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [PolySwarm](../solutions/polyswarm.md)

---

## Content Items Using This Table (3)

### Analytic Rules (1)

**In solution [PolySwarm](../solutions/polyswarm.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [PolySwarm sandbox detonation malicious](../content/polyswarm-polyswarm-sandbox-detonation-malicious-901521a4-09b6-43e4-85f2-b915e4898d4b-9145d042.md) |  |

### Workbooks (2)

**In solution [PolySwarm](../solutions/polyswarm.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PolySwarmStatus](../content/polyswarm-polyswarmstatus-3bcb742f.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PolySwarmStatus](../content/github-only-polyswarmstatus-e3dff4dd.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

