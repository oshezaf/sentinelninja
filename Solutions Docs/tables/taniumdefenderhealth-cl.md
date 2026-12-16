# TaniumDefenderHealth_CL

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

## Schema (22 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Tanium%5CData%20Connectors/Table_DefenderHealth.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AntiMalware_Engine_Version_s | string |  |
| AntiMalware_Product_Version_s | string |  |
| AntiMalware_Service_State_s | string |  |
| AntiSpyware_Signature_Days_Age_s | string |  |
| AntiSpyware_Signature_Update_Date_s | string |  |
| AntiSpyware_Signature_Version_s | string |  |
| Computer_ID_s | string |  |
| Computer_Name_s | string |  |
| Count_d | real |  |
| Health_Issues_s | string |  |
| IP_Address_s | string |  |
| Is_AntiMalware_Service_Enabled_s | string |  |
| Is_AntiSpyware_Service_Enabled_s | string |  |
| Is_Defender_Healthy_s | string |  |
| Is_Defender_Installed_s | string |  |
| OS_Platform_s | string |  |
| QuickScan_Age_s | string |  |
| QuickScan_Overdue_s | string |  |
| QuickScan_Signature_Version_s | string |  |
| QuickScan_Start_Time_s | string |  |
| QuickScan_Stop_Time_s | string |  |
| TimeGenerated | datetime | The time at which the data was generated |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Tanium](../solutions/tanium.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Tanium's CCF Push Connector](../connectors/taniumconnector.md) |  |

---

## Content Items Using This Table (1)

### Workbooks (1)

**In solution [Tanium](../solutions/tanium.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [TaniumWorkbook](../content/tanium-taniumworkbook-97052723.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

