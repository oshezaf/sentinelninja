# secRMM_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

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

## Schema (27 columns)

**Source:** [Data Collection Rule definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Squadra%20Technologies%20SecRmm/Data%20Connectors/secRMM_ccf/secRMM_DCR.json)

| Column Name | Type |
|:------------|:-----|
| AdditionalProgramInfo_s | string |
| Computer | string |
| ConfigurationTarget_s | string |
| DeviceDescription_s | string |
| Drive_s | string |
| Event_s | string |
| InternalID_s | string |
| Message_s | string |
| Model_s | string |
| PreviousPropertyValue_s | string |
| ProgramName_s | string |
| ProgramPID_s | string |
| PropertyAction_s | string |
| PropertyName_s | string |
| PropertyOperationStatus_s | string |
| PropertyValue_s | string |
| RawData | string |
| SerialNumber_s | string |
| SourceFile_s | string |
| SourceFileLastWrite_s | string |
| SourceFileSize_s | string |
| TargetFile_s | string |
| Time_s | string |
| TimeGenerated | datetime |
| User_s | string |
| UserSID_s | string |
| Volume_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Squadra Technologies SecRmm](../solutions/squadra-technologies-secrmm.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Squadra Technologies secRMM](../connectors/squadratechnologiessecrmm.md) |  |
| [Squadra Technologies secRMM (via Codeless Connector Framework)](../connectors/squadratechnologiessecrmmpush.md) |  |

---

## Content Items Using This Table (3)

### Analytic Rules (1)

**In solution [Squadra Technologies SecRmm](../solutions/squadra-technologies-secrmm.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Removable storage ONLINE event from secRMM](../content/squadra-technologies-secrmm-removable-storage-online-event-from-secrmm-a22b2ecf-1478-4400-877e-07a32e53a897-c1870014.md) |  |

### Workbooks (2)

**In solution [Squadra Technologies SecRmm](../solutions/squadra-technologies-secrmm.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureSentinelWorkbookForRemovableStorageSecurityEvents](../content/squadra-technologies-secrmm-azuresentinelworkbookforremovablestoragesecurityevents-c1ab5ac4.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SquadraTechnologiesSecRMM](../content/github-only-squadratechnologiessecrmm-3e33bcf1.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

