# Corelight_v3_http_red_CL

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

## Schema (42 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/Corelight_v3_http_red_CL.json)

| Column Name | Type |
|:------------|:-----|
| client_headers | string |
| encoding | string |
| host | string |
| id_orig_h | string |
| id_orig_p | int |
| id_resp_h | string |
| id_resp_p | int |
| id_vlan | real |
| info_code | long |
| info_msg | string |
| method | string |
| orig_filenames | dynamic |
| orig_fuids | dynamic |
| orig_mime_types | dynamic |
| origin | string |
| password | string |
| path | string |
| post_body | string |
| proxied | dynamic |
| push | string |
| referrer | string |
| request_body_len | long |
| resp_filenames | dynamic |
| resp_fuids | dynamic |
| resp_mime_types | dynamic |
| response_body_len | long |
| server_headers | string |
| status_code | long |
| status_msg | string |
| stream_id | real |
| system_name | string |
| tags | dynamic |
| TimeGenerated | datetime |
| trans_depth | long |
| ts | datetime |
| Type | string |
| uid | string |
| uri | string |
| user_agent | string |
| username | string |
| version | string |
| write_ts | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Corelight](../solutions/corelight.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Corelight Connector Exporter](../connectors/corelightconnectorexporter.md) |  |

---

## Content Items Using This Table (14)

### Analytic Rules (6)

**In solution [Corelight](../solutions/corelight.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Corelight - External Proxy Detected](../content/corelight-corelight-external-proxy-detected-05850746-9ae4-412f-838b-844f0903f4a9-ddace3ce.md) |  |
| [Corelight - Multiple Compressed Files Transferred over HTTP](../content/corelight-corelight-multiple-compressed-files-transferred-over-http-4e55e306-3022-43a1-870a-41c4d5116079-08a06d64.md) |  |
| [Corelight - Multiple files sent over HTTP with abnormal requests](../content/corelight-corelight-multiple-files-sent-over-http-with-abnormal-requests-7226d37b-50ee-4e3b-9f80-5b74080d8f2c-a74bb743.md) |  |
| [Corelight - Possible Typo Squatting or Punycode Phishing HTTP Request](../content/corelight-corelight-possible-typo-squatting-or-punycode-phishing-http-request-6b579e98-abc9-4e7a-9efc-2f3408ba16c9-8c086033.md) |  |
| [Corelight - Possible Webshell](../content/corelight-corelight-possible-webshell-f3245aa1-1ca1-471c-a0b7-97ea6b791d5d-53a9b40c.md) |  |
| [Corelight - Possible Webshell (Rare PUT or POST)](../content/corelight-corelight-possible-webshell-rare-put-or-post-db662e49-6e34-4d10-9d3c-5d04b5479658-85d9b33d.md) |  |

### Hunting Queries (5)

**In solution [Corelight](../solutions/corelight.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Corelight - Compressed Files Transferred over HTTP](../content/corelight-corelight-compressed-files-transferred-over-http-f37e076e-69f6-4fcf-81dc-ca2bc5929eb5-09dc7d94.md) |  |
| [Corelight - File uploads by source](../content/corelight-corelight-file-uploads-by-source-887e648f-32d7-4803-8cd4-2ceef7995872-c9abbff0.md) |  |
| [Corelight - Obfuscated binary filenames](../content/corelight-corelight-obfuscated-binary-filenames-a518ea0c-f87a-4a79-8f45-2b5b6f44bd7f-faf14a09.md) |  |
| [Corelight - Rare PUT or POST](../content/corelight-corelight-rare-put-or-post-9aab6aac-6dad-4749-b8cf-46840b6d978f-dfc675f6.md) |  |
| [Corelight - Top sources of data transferred](../content/corelight-corelight-top-sources-of-data-transferred-c5f3974b-f411-4a06-a3f8-ee14fcadd0e1-363c440b.md) |  |

### Workbooks (3)

**In solution [Corelight](../solutions/corelight.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Corelight](../content/corelight-corelight-90dad195.md) |  |
| [Corelight_Data_Explorer](../content/corelight-corelight-data-explorer-258d9f06.md) |  |
| [Corelight_Security_Workflow](../content/corelight-corelight-security-workflow-7c756761.md) |  |

## Parsers Using This Table (2)

### Other Parsers (2)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [corelight_http](../parsers/corelight-http.md) | [Corelight](../solutions/corelight.md) |  |
| [corelight_http_red](../parsers/corelight-http-red.md) | [Corelight](../solutions/corelight.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

