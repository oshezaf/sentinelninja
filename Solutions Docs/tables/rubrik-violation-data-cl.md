# Rubrik_Violation_Data_CL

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

## Schema (31 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/Rubrik_Violation_Data_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| class_s | string |
| Computer | string |
| custom_details_auditUserId_s | string |
| custom_details_auditUserName_s | string |
| custom_details_clusterId_g | string |
| custom_details_clusterName_s | string |
| custom_details_eventName_s | string |
| custom_details_id_g | string |
| custom_details_location_s | string |
| custom_details_objectId_g | string |
| custom_details_objectId_s | string |
| custom_details_objectName_s | string |
| custom_details_objectType_s | string |
| custom_details_seriesId_g | string |
| custom_details_seriesId_s | string |
| custom_details_snapshotId_s | string |
| custom_details_status_s | string |
| custom_details_type_s | string |
| custom_details_url_s | string |
| ManagementGroupName | string |
| MG | string |
| RawData | string |
| severity_s | string |
| source_s | string |
| SourceSystem | string |
| summary_s | string |
| TenantId | string |
| TimeGenerated | datetime |
| timestamp_s | datetime |
| timestamp_t | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [RubrikSecurityCloud](../solutions/rubriksecuritycloud.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Rubrik Security Cloud data connector](../connectors/rubriksecuritycloudazurefunctions.md) |  |

---

## Content Items Using This Table (3)

### Analytic Rules (3)

**In solution [RubrikSecurityCloud](../solutions/rubriksecuritycloud.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Create Incident for Classification events for non DSPM license users](../content/rubriksecuritycloud-create-incident-for-classification-events-for-non-dspm-license-users-9563dc15-ea0a-438a-9d50-7ab243378241-56b33746.md) |  |
| [Create Incident for Data Security Violation events for DSPM license users](../content/rubriksecuritycloud-create-incident-for-data-security-violation-events-for-dspm-license-users-5b70b78e-397c-474c-a556-f6c37fccbb18-9b5b2cab.md) |  |
| [Create Incident for Identity Security Violation and Identity Alerts events for IR violations](../content/rubriksecuritycloud-create-incident-for-identity-security-violation-and-identity-alerts-events-for-ir-vi-77e7519f-be7e-41fc-8f02-76bb0a7d5496-9309d2bd.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

