# NordPassEventLogs_CL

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

## Schema (17 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/NordPassEventLogs_CL.json)

| Column Name | Type |
|:------------|:-----|
| action | string |
| application | dynamic |
| category | string |
| client_type | string |
| device | dynamic |
| event_type | string |
| initiator | string |
| inserted_at | long |
| ip_address | string |
| metadata | dynamic |
| mode | string |
| organization_uuid | string |
| schema_version | int |
| TimeGenerated | datetime |
| timestamp | long |
| user_email | string |
| user_uuid | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [NordPass](../solutions/nordpass.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [NordPass](../connectors/nordpass.md) |  |

---

## Content Items Using This Table (9)

### Analytic Rules (9)

**In solution [NordPass](../solutions/nordpass.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [NordPass - Activity token revoked](../content/nordpass-nordpass-activity-token-revoked-800314a6-759a-4575-93e2-1e080b1d33f9-240568f9.md) |  |
| [NordPass - Bulk item deletion](../content/nordpass-nordpass-bulk-item-deletion-f72f630f-c890-49fe-b747-80f4fb3b6348-0ae9933e.md) |  |
| [NordPass - Domain found in breach](../content/nordpass-nordpass-domain-found-in-breach-e3f2b6c9-df0c-4b36-a376-bb2762e4dbdc-d950cecb.md) |  |
| [NordPass - Invitation declined](../content/nordpass-nordpass-invitation-declined-283d7506-f3c6-419a-ae9c-d9afe6a15d6d-1433e25a.md) |  |
| [NordPass - Member data found in breach](../content/nordpass-nordpass-member-data-found-in-breach-c4d2eb42-a4ab-4db6-a270-3d2ed7e057a0-b1f16f4b.md) |  |
| [NordPass - Member status changed](../content/nordpass-nordpass-member-status-changed-693c5217-e840-427f-9661-3fa0ef266040-8e2bdfd1.md) |  |
| [NordPass - Repeated login failure](../content/nordpass-nordpass-repeated-login-failure-27b261dc-68f3-489a-944f-bc252e0c1960-bcf05432.md) |  |
| [NordPass - Unassigned items deleted](../content/nordpass-nordpass-unassigned-items-deleted-0068dca4-dea0-46a3-a970-655e067a145f-8e94fc84.md) |  |
| [NordPass - Vault exported](../content/nordpass-nordpass-vault-exported-c7f14b43-7625-4516-b137-30b7fda65bcf-92f8b27b.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [NordPassActivities](../parsers/nordpassactivities.md) | [NordPass](../solutions/nordpass.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

