# KELA_IdentityGuard_Incidents_CL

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

## Schema (23 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KELAIdentityGuard%5CData%20Connectors%5CKELAIdentityGuard_ccf/KELAIdentityGuard_Table.json)

| Column Name | Type |
|:------------|:-----|
| accountServiceHostname | string |
| accountServiceName | string |
| accountUserName | string |
| accountUsernameEmailDomain | string |
| createdDate | datetime |
| detection | string |
| fileName | string |
| hasCookies | bool |
| incidentId | string |
| isArchived | bool |
| isDeleted | bool |
| link | string |
| passwordPolicy | string |
| severity | string |
| sourceCategory | string |
| sourceDate | datetime |
| sourceName | string |
| sourceType | string |
| status | string |
| TimeGenerated | datetime |
| updatedDate | datetime |
| userClassification | string |
| workspaceId | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [KELAIdentityGuard](../solutions/kelaidentityguard.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [KELA - Identity Guard Connector](../connectors/kelaidentityguardccfconnector.md) |  |

---

## Content Items Using This Table (1)

### Analytic Rules (1)

**In solution [KELAIdentityGuard](../solutions/kelaidentityguard.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [KELA Identity Guard Unresolved Incident](../content/kelaidentityguard-kela-identity-guard-unresolved-incident-1399a2aa-f54d-4265-a405-3cce11be226c-dfcc6c1e.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

