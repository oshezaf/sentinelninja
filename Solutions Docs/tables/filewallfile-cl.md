# FilewallFile_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (27 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/FilewallFile_CL.json)

| Column Name | Type |
|:------------|:-----|
| application | string |
| block_reason | string |
| drive_name | string |
| event_id | string |
| event_type | string |
| file_type | string |
| name | string |
| new_sha1 | string |
| new_sha256 | string |
| original_sha1 | string |
| original_sha256 | string |
| owner | string |
| path | string |
| policy_id | string |
| policy_name | string |
| release_by_admin | string |
| release_reason | string |
| release_timestamp | string |
| report_url | string |
| site_name | string |
| size | string |
| state | string |
| status | string |
| summary | string |
| TimeGenerated | datetime |
| timestamp | string |
| version | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Filewall for Microsoft 365](../solutions/filewall-for-microsoft-365.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Filewall for Microsoft 365](../connectors/filewallm365.md) |  |

---

## Content Items Using This Table (3)

### Analytic Rules (1)

**In solution [Filewall for Microsoft 365](../solutions/filewall-for-microsoft-365.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Filewall - Malicious or suspicious file blocked in SharePoint, OneDrive or Teams](../content/filewall-for-microsoft-365-filewall-malicious-or-suspicious-file-blocked-in-sharepoint,-onedrive-or-team-86e7f6fd-5c29-4a3a-bced-3eca3fb0c621-34209432.md) |  |

### Workbooks (2)

**In solution [Filewall for Microsoft 365](../solutions/filewall-for-microsoft-365.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Filewall for Microsoft 365 - Overview](../content/filewall-for-microsoft-365-filewall-for-microsoft-365-overview-9da1333c.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Filewall for Microsoft 365 - Overview](../content/github-only-filewall-for-microsoft-365-overview-312a8461.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [FilewallM365FileEvent](../parsers/filewallm365fileevent.md) | [Filewall for Microsoft 365](../solutions/filewall-for-microsoft-365.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

