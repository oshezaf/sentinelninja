# TrendMicro_XDR_WORKBENCH_CL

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
- [Parsers](#parsers-using-this-table)

## Schema (22 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/TrendMicro_XDR_WORKBENCH_CL.json)

| Column Name | Type |
|:------------|:-----|
| alertProvider_s | string |
| alertTriggerTimestamp_t | datetime |
| createdTime_t | datetime |
| description_s | string |
| FileDirectory_s | string |
| FileName_s | string |
| impactScope_Summary_s | string |
| model_s | string |
| priorityScore_d | int |
| ProcessCommandLine_s | string |
| RegistryKey_s | string |
| RegistryValue_s | string |
| RegistryValueName_s | string |
| severity_s | string |
| SourceSystem | string |
| TenantId | string |
| TimeGenerated | datetime |
| UserAccountName_s | string |
| UserAccountNTDomain_s | string |
| workbenchId_s | string |
| workbenchLink_s | string |
| workbenchName_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Trend Micro Vision One](../solutions/trend-micro-vision-one.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [TrendAI Vision One™](../connectors/trendmicroxdr.md) |  |

---

## Content Items Using This Table (5)

### Analytic Rules (1)

**In solution [Trend Micro Vision One](../solutions/trend-micro-vision-one.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Create Incident for XDR Alerts](../content/trend-micro-vision-one-create-incident-for-xdr-alerts-0febd8cc-1b8d-45ed-87b3-e1e8a57d14cd-cbe34215.md) |  |

### Defender Custom Detections (1)

**In solution [Trend Micro Vision One](../solutions/trend-micro-vision-one.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Create Incident for XDR Alerts](../content/trend-micro-vision-one-create-incident-for-xdr-alerts-xdr-0febd8cc-1b8d-45ed-87b3-e1e8a57d14cd-b177ef57.md) |  |

### Workbooks (2)

**In solution [Trend Micro Vision One](../solutions/trend-micro-vision-one.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [TrendMicroXDROverview](../content/trend-micro-vision-one-trendmicroxdroverview-d7791cc7.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Data Latency Workbook](../content/github-only-data-latency-workbook-16415617.md) |  |

### Defender Workbooks (1)

**In solution [Trend Micro Vision One](../solutions/trend-micro-vision-one.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Trend Vision One Alert Overview](../content/trend-micro-vision-one-trend-vision-one-alert-overview-627d33a2-57d6-54ef-8e8d-0289ff73d46c-19747fa4.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [TrendAIWorkbench_Complete](../parsers/trendaiworkbench-complete.md) | [TrendAI Vision One(CCF)](../solutions/trendai-vision-one-ccf.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

