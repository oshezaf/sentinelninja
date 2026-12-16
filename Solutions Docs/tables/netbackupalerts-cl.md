# NetBackupAlerts_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)

## Schema (18 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/NetBackupAlerts_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| auditAttributes_s | string |
| auditDateTime_d | string |
| auditDateTime_t [UTC] | datetime |
| Category | string |
| Computer | string |
| ManagementGroupName | string |
| Message | string |
| MG | string |
| operation_s | string |
| RawData | string |
| reason_s | string |
| SourceSystem | string |
| TenantId | string |
| tenantId_g | string |
| TimeGenerated [UTC] | datetime |
| Type | string |
| userName_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Veritas NetBackup](../solutions/veritas-netbackup.md)

---

## Content Items Using This Table (2)

### Analytic Rules (2)

**In solution [Veritas NetBackup](../solutions/veritas-netbackup.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Alarming number of anomalies generated in NetBackup](../content/veritas-netbackup-alarming-number-of-anomalies-generated-in-netbackup-2e0efcd4-56d2-41df-9098-d6898a58c62b-8fe77028.md) |  |
| [Multiple failed attempts of NetBackup login](../content/veritas-netbackup-multiple-failed-attempts-of-netbackup-login-d39f0c47-2e85-49b9-a686-388c2eb7062c-027f832e.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

