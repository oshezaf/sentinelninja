# BitwardenEventLogs_CL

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

## Schema (11 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/BitwardenEventLogs_CL.json)

| Column Name | Type |
|:------------|:-----|
| actingUserId | string |
| collectionId | string |
| device | int |
| eventType | int |
| groupId | string |
| installationId | string |
| ipAddress | string |
| itemId | string |
| memberId | string |
| policyId | string |
| TimeGenerated | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Bitwarden](../solutions/bitwarden.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Bitwarden Event Logs](../connectors/bitwardeneventlogs.md) |  |

---

## Content Items Using This Table (3)

### Workbooks (3)

**In solution [Bitwarden](../solutions/bitwarden.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [BitwardenEventLogsAuthentication](../content/bitwarden-bitwardeneventlogsauthentication-7af40b22.md) |  |
| [BitwardenEventLogsOrganization](../content/bitwarden-bitwardeneventlogsorganization-9dd85e37.md) |  |
| [BitwardenEventLogsVaultItems](../content/bitwarden-bitwardeneventlogsvaultitems-df3fce0f.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [BitwardenEventLogs](../parsers/bitwardeneventlogs.md) | [Bitwarden](../solutions/bitwarden.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

