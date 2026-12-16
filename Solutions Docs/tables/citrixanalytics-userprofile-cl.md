# CitrixAnalytics_userProfile_CL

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

## Schema (21 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/CitrixAnalytics_userProfile_CL.json)

| Column Name | Type |
|:------------|:-----|
| app_s | string |
| city_s | string |
| cnt_d | real |
| country_s | string |
| cur_riskscore_d | real |
| data_usage_bytes_d | real |
| deleted_file_cnt_d | real |
| device_s | string |
| downloaded_bytes_d | real |
| downloaded_file_cnt_d | real |
| entity_id_s | string |
| entity_type_s | string |
| event_type_s | string |
| session_domain_s | string |
| shared_file_cnt_d | real |
| tenant_id_s | string |
| TimeGenerated | datetime |
| uploaded_bytes_d | real |
| uploaded_file_cnt_d | real |
| user_samaccountname_s | string |
| version_d | real |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Citrix Analytics for Security](../solutions/citrix-analytics-for-security.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [CITRIX SECURITY ANALYTICS](../connectors/citrix.md) |  |

---

## Content Items Using This Table (1)

### Workbooks (1)

**In solution [Citrix Analytics for Security](../solutions/citrix-analytics-for-security.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Citrix](../content/citrix-analytics-for-security-citrix-7f228429.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

