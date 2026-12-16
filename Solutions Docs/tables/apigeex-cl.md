# ApigeeX_CL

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
- [Parsers](#parsers-using-this-table)

## Schema (72 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/CybleVisionAlerts_CL.json)

| Column Name | Type |
|:------------|:-----|
| Alert_Type | string |
| Application_Name | string |
| ArchiveDate | string |
| Article_Name | string |
| Asset | string |
| AssigneeID | string |
| AssignmentDate | string |
| Breach_Date | string |
| Breach_Source | string |
| BucketID | int |
| BucketName | string |
| Category | string |
| Channel_Name | string |
| Chat_Title | string |
| CompanyID | int |
| Compromised_Date | string |
| Content_Added_On | string |
| Content_Updated_On | string |
| Created_At | datetime |
| CreatedBy | string |
| CVE | string |
| Data | string |
| DataID | string |
| Deleted_At | string |
| Description | string |
| Discussion_By | string |
| Discussion_Date | string |
| Domain | string |
| EntityID | int |
| EntityType | int |
| Extension | string |
| Filename | string |
| First_Seen_On | string |
| Host | string |
| ID | string |
| IOC | string |
| IP | dynamic |
| KeywordName | string |
| Last_Detected_At | string |
| Last_Seen_On | string |
| LLMExplanation | string |
| LLMProcessed | bool |
| Market_Source | string |
| Marketplace | string |
| Name | string |
| New_Risk_Score | string |
| Old_Risk_Score | string |
| OwnerName | string |
| Port | int |
| RepositoryName | string |
| RiskScore_c | string |
| RiskScore_e | string |
| RiskScore_s | string |
| Search_Engine | string |
| Sentiment | string |
| Server_Name | string |
| Service | string |
| Severity | string |
| Source | string |
| Source_Name | string |
| Status | string |
| Stealer | string |
| Subdomain | string |
| Tags | dynamic |
| TimeGenerated | datetime |
| Topic_Name | string |
| TruePositive | bool |
| Updated_At | datetime |
| UpdatedBy | string |
| Uploaded_At | string |
| Username | string |
| UserSeverity | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Google Apigee](../solutions/google-apigee.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Google ApigeeX](../connectors/apigeexdataconnector.md) |  |

---

## Parsers Using This Table (2)

### Other Parsers (2)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [ApigeeX](../parsers/apigeex.md) | [Google Apigee](../solutions/google-apigee.md) |  |
| [Unified_ApigeeX](../parsers/unified-apigeex.md) | [Google Apigee](../solutions/google-apigee.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

