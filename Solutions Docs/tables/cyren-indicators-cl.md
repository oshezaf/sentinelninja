# Cyren_Indicators_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (19 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CyrenThreatIntelligence%5CData%20Connectors%5CCyrenThreatIntel_CCF/Cyren_Table.json)

| Column Name | Type |
|:------------|:-----|
| action_s | string |
| category_s | string |
| detection_methods_s | string |
| detection_ts_t | datetime |
| domain_s | string |
| fileHash_s | string |
| firstSeen_t | datetime |
| identifier_s | string |
| ip_s | string |
| lastSeen_t | datetime |
| object_type_s | string |
| port_d | int |
| protocol_s | string |
| relationships_s | string |
| risk_d | int |
| source_s | string |
| TimeGenerated | datetime |
| type_s | string |
| url_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [CyrenThreatIntelligence](../solutions/cyrenthreatintelligence.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Cyren Threat Intelligence](../connectors/cyrenthreatintel.md) |  |

---

## Content Items Using This Table (4)

### Analytic Rules (3)

**In solution [CyrenThreatIntelligence](../solutions/cyrenthreatintelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cyren Feed Outage Detection](../content/cyrenthreatintelligence-cyren-feed-outage-detection-7f9a0d5c-3b4c-6d7e-1f2a-e3f4a5b6c7d8-a7fce6c8.md) |  |
| [Cyren High-Risk IP Indicators](../content/cyrenthreatintelligence-cyren-high-risk-ip-indicators-5d7e8b3a-1f2c-4e5d-9a0b-c1d2e3f4a5b6-c726fd74.md) |  |
| [Cyren High-Risk URL Indicators](../content/cyrenthreatintelligence-cyren-high-risk-url-indicators-6e8f9c4b-2a3b-5c6d-0e1f-d2e3f4a5b6c7-78e6d5f5.md) |  |

### Workbooks (1)

**In solution [CyrenThreatIntelligence](../solutions/cyrenthreatintelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CyrenThreatIntelligenceDashboard](../content/cyrenthreatintelligence-cyrenthreatintelligencedashboard-f33799ef.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

