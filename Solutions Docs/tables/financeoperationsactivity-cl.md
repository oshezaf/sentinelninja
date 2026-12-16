# FinanceOperationsActivity_CL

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

## Schema (18 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/FinanceOperationsActivity_CL.json)

| Column Name | Type |
|:------------|:-----|
| Data | dynamic |
| Description | string |
| FormattedData | dynamic |
| InstanceName | string |
| LogCreatedBy | string |
| LogCreatedDateTime | datetime |
| LogCreatedTransactionId | string |
| LogDataAreaId | string |
| LogPartition | long |
| LogRecId | long |
| LogType | string |
| SequenceNumber | int |
| TableIdNumber | int |
| TableName | string |
| TableRecId | long |
| TableRecVersion | int |
| TimeGenerated | datetime |
| Username | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Microsoft Business Applications](../solutions/microsoft-business-applications.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Dynamics 365 Finance and Operations](../connectors/dynamics365finance.md) |  |

---

## Content Items Using This Table (8)

### Analytic Rules (4)

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [F&O - Bank account change following network alias reassignment](../content/microsoft-business-applications-f&o-bank-account-change-following-network-alias-reassignment-dccbdb5b-2ce7-4931-bfbe-f1ad6523ee64-3345fbe4.md) |  |
| [F&O - Mass update or deletion of user records](../content/microsoft-business-applications-f&o-mass-update-or-deletion-of-user-records-5ab00fbb-ba2c-44dc-b02e-f119639b9a11-e077e1c5.md) |  |
| [F&O - Non-interactive account mapped to self or sensitive privileged user](../content/microsoft-business-applications-f&o-non-interactive-account-mapped-to-self-or-sensitive-privileged-user-5b7cc7f9-fe54-4138-9fb0-d650807345d3-cbeb2e4b.md) |  |
| [F&O - Reverted bank account number modifications](../content/microsoft-business-applications-f&o-reverted-bank-account-number-modifications-44b1021c-d517-4b7a-9ba6-a91eab94e632-ecab7c77.md) |  |

### Defender Custom Detections (4)

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [F&O - Bank account change following network alias reassignment](../content/microsoft-business-applications-f&o-bank-account-change-following-network-alias-reassignment-xdr-dccbdb5b-2ce7-4931-bfbe-f1ad6523ee64-c437df3d.md) |  |
| [F&O - Mass update or deletion of user records](../content/microsoft-business-applications-f&o-mass-update-or-deletion-of-user-records-xdr-5ab00fbb-ba2c-44dc-b02e-f119639b9a11-99668952.md) |  |
| [F&O - Non-interactive account mapped to self or sensitive privileged user](../content/microsoft-business-applications-f&o-non-interactive-account-mapped-to-self-or-sensitive-privileged-u-xdr-5b7cc7f9-fe54-4138-9fb0-d650807345d3-1e924827.md) |  |
| [F&O - Reverted bank account number modifications](../content/microsoft-business-applications-f&o-reverted-bank-account-number-modifications-xdr-44b1021c-d517-4b7a-9ba6-a91eab94e632-9f428074.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

