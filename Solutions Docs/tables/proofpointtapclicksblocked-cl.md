# ProofPointTAPClicksBlocked_CL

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
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (24 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/ProofPointTAPClicksBlocked_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| campaignId_s | string |
| classification_s | string |
| clickIP_s | real |
| clickTime_t | datetime |
| Computer | string |
| GUID_s | string |
| ManagementGroupName | string |
| messageID_s | string |
| MG | string |
| RawData | string |
| recipient_s | string |
| sender_s | string |
| senderIP_s | string |
| SourceSystem | string |
| TenantId | string |
| threatID_s | string |
| threatStatus_s | string |
| threatTime_t | datetime |
| threatURL_s | string |
| TimeGenerated | datetime |
| Type | string |
| url_s | string |
| userAgent_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [ProofPointTap](../solutions/proofpointtap.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[Deprecated] Proofpoint TAP](../connectors/proofpointtap.md) |  |

---

## Content Items Using This Table (2)

### Workbooks (2)

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ProofPoint Threat Dashboard](../content/github-only-proofpoint-threat-dashboard-f8ab8b46.md) |  |
| [Proofpoint TAP](../content/github-only-proofpoint-tap-64ed4450.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [ProofpointTAPEvent](../parsers/proofpointtapevent.md) | [ProofPointTap](../solutions/proofpointtap.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

