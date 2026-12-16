# AIShield_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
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

## Schema (17 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/AIShield_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| asset_id | string |
| attack_name | string |
| Computer | string |
| ManagementGroupName | string |
| MG | string |
| probability | real |
| RawData | string |
| RawMessage | string |
| service_name | string |
| source_name | string |
| SourceSystem | string |
| SuspiciousLevel | string |
| TenantId | string |
| TimeGenerated | datetime |
| timestamp | datetime |
| Type | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [AIShield AI Security Monitoring](../solutions/aishield-ai-security-monitoring.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [AIShield](../connectors/boschaishield.md) |  |

---

## Content Items Using This Table (10)

### Analytic Rules (9)

**In solution [AIShield AI Security Monitoring](../solutions/aishield-ai-security-monitoring.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [AIShield - Image Segmentation AI Model extraction high suspicious vulnerability detection](../content/aishield-ai-security-monitoring-aishield-image-segmentation-ai-model-extraction-high-suspicious-vulnerab-1ed02dcc-0bc9-465e-94b4-bd8969221602-7f56c1e7.md) |  |
| [AIShield - Image classification AI Model Evasion high suspicious vulnerability detection](../content/aishield-ai-security-monitoring-aishield-image-classification-ai-model-evasion-high-suspicious-vulnerabi-76c9e83d-c6f9-4270-ad21-761410f9cc6c-9e4e83a7.md) |  |
| [AIShield - Image classification AI Model Evasion low suspicious vulnerability detection](../content/aishield-ai-security-monitoring-aishield-image-classification-ai-model-evasion-low-suspicious-vulnerabil-c4bedb3c-4fb8-4b1c-af5b-8229bd25f521-275fcc49.md) |  |
| [AIShield - Image classification AI Model extraction high suspicious vulnerability detection](../content/aishield-ai-security-monitoring-aishield-image-classification-ai-model-extraction-high-suspicious-vulner-b4cc5396-2a34-45f5-a726-860e476edf15-1ffc6d77.md) |  |
| [AIShield - Natural language processing AI model extraction high suspicious vulnerability detection](../content/aishield-ai-security-monitoring-aishield-natural-language-processing-ai-model-extraction-high-suspicious-4ec55816-e07b-45fc-b89e-917c93906540-f7f6208d.md) |  |
| [AIShield - Tabular classification AI Model Evasion high suspicious vulnerability detection](../content/aishield-ai-security-monitoring-aishield-tabular-classification-ai-model-evasion-high-suspicious-vulnera-669680fb-91e5-4cbd-9eb6-e5352e0f8af0-5273f4ce.md) |  |
| [AIShield - Tabular classification AI Model Evasion low suspicious vulnerability detection](../content/aishield-ai-security-monitoring-aishield-tabular-classification-ai-model-evasion-low-suspicious-vulnerab-af245eff-0db9-4df8-82e6-998185cac332-86186a3a.md) |  |
| [AIShield - Tabular classification AI Model extraction high suspicious vulnerability detection](../content/aishield-ai-security-monitoring-aishield-tabular-classification-ai-model-extraction-high-suspicious-vuln-8d03e3ff-18eb-497c-a6cb-1c35ccdb0ed3-4e86e8ab.md) |  |
| [AIShield - Timeseries Forecasting AI Model extraction high suspicious vulnerability detection](../content/aishield-ai-security-monitoring-aishield-timeseries-forecasting-ai-model-extraction-high-suspicious-vuln-37118ef6-73b4-49aa-b13b-cdeeeea580df-7a4924d6.md) |  |

### Workbooks (1)

**In solution [AIShield AI Security Monitoring](../solutions/aishield-ai-security-monitoring.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AIShield](../content/aishield-ai-security-monitoring-aishield-af815b41.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [AIShield](../parsers/aishield.md) | [AIShield AI Security Monitoring](../solutions/aishield-ai-security-monitoring.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

