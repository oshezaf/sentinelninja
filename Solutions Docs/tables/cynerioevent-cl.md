# CynerioEvent_CL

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

## Schema (39 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/CynerioEvent_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| asset_asset_type_code_s | string |
| asset_id_g | string |
| asset_id_s | string |
| asset_ip_s | string |
| asset_model_s | string |
| asset_name_s | string |
| asset_type_code_s | string |
| asset_type_s | string |
| browser_s | string |
| client_ip_s | string |
| Computer | string |
| date_t | datetime |
| details_s | string |
| dst_ip_s | string |
| host_s | string |
| id_g | string |
| ManagementGroupName | string |
| MG | string |
| module_s | string |
| new_status_s | string |
| port_d | real |
| RawData | string |
| related_risks_s | string |
| risk_name_s | string |
| server_ip_s | string |
| service_s | string |
| Severity | int |
| severity_s | string |
| SourceSystem | string |
| src_ip_s | string |
| status_code_s | string |
| TenantId | string |
| TimeGenerated | datetime |
| timestamp_d | real |
| title_s | string |
| trans_s | string |
| Type | string |
| uid_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Cynerio](../solutions/cynerio.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Cynerio Security Events](../connectors/cyneriosecurityevents.md) |  |

---

## Content Items Using This Table (6)

### Analytic Rules (5)

**In solution [Cynerio](../solutions/cynerio.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cynerio - Exploitation Attempt of IoT device](../content/cynerio-cynerio-exploitation-attempt-of-iot-device-3d853a88-92d2-4aec-a680-2bf7bb560c56-11f45b91.md) |  |
| [Cynerio - IoT - Default password](../content/cynerio-cynerio-iot-default-password-84e0ea1f-766d-4775-836a-c0c9cca05085-7306adc3.md) |  |
| [Cynerio - IoT - Weak password](../content/cynerio-cynerio-iot-weak-password-65db1346-6435-4079-bbf4-9a7113c98054-794fe555.md) |  |
| [Cynerio - Medical device scanning](../content/cynerio-cynerio-medical-device-scanning-211e9f49-3fca-4598-bc6e-e2c28d86e72c-4c168116.md) |  |
| [Cynerio - Suspicious Connection to External Address](../content/cynerio-cynerio-suspicious-connection-to-external-address-c0756978-baa6-4239-9174-bac1b1ca1a6a-31976555.md) |  |

### Workbooks (1)

**In solution [Cynerio](../solutions/cynerio.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CynerioOverviewWorkbook](../content/cynerio-cyneriooverviewworkbook-b4cbafeb.md) |  |

## Parsers Using This Table (4)

### Other Parsers (4)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [CynerioEvent_Authentication](../parsers/cynerioevent-authentication.md) | [Cynerio](../solutions/cynerio.md) ⚠️ |  |
| [CynerioEvent_Authentication](../parsers/cynerioevent-authentication.md) | [Cynerio](../solutions/cynerio.md) |  |
| [CynerioEvent_NetworkSession](../parsers/cynerioevent-networksession.md) | [Cynerio](../solutions/cynerio.md) ⚠️ |  |
| [CynerioEvent_NetworkSession](../parsers/cynerioevent-networksession.md) | [Cynerio](../solutions/cynerio.md) |  |

> ⚠️ Parsers marked with ⚠️ are not listed in their Solution JSON file.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

