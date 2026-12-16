# KELA_BrandControl_Incidents_CL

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

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KELABrandControl%5CData%20Connectors%5CKELABrandControl_ccf/KELABrandControl_Table.json)

| Column Name | Type |
|:------------|:-----|
| analysis | dynamic |
| description | string |
| detectedEntity | dynamic |
| domainName | string |
| impersonatedAsset | string |
| incidentCreatedDate | datetime |
| incidentDate | long |
| incidentId | string |
| incidentType | string |
| incidentUpdateDate | long |
| incidentUpdatedDate | datetime |
| indicators | dynamic |
| isArchived | bool |
| isDeleted | bool |
| isTakedownRequested | string |
| lastVisited | long |
| lastVisitedDate | datetime |
| reasons | dynamic |
| registrationDate | datetime |
| screenshots | dynamic |
| severity | string |
| status | string |
| TimeGenerated | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [KELABrandControl](../solutions/kelabrandcontrol.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [KELA - Brand Control Connector](../connectors/kelabrandcontrolccfconnector.md) |  |

---

## Content Items Using This Table (1)

### Analytic Rules (1)

**In solution [KELABrandControl](../solutions/kelabrandcontrol.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [KELA Brand Control Unresolved Incident](../content/kelabrandcontrol-kela-brand-control-unresolved-incident-6fbb40c8-2a65-460c-9e3e-2ddec6bbce54-a58e3c82.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

