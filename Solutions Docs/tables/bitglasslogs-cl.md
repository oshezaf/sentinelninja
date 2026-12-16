# BitglassLogs_CL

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

## Schema (75 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/BitglassLogs_CL.json)

| Column Name | Type |
|:------------|:-----|
| action_s | string |
| activity_s | string |
| application_s | string |
| arguments_s | string |
| bgcategories_s | string |
| bgcloudscore_s | string |
| city_s | string |
| country_s | string |
| countrycode_s | string |
| customcategories_s | string |
| customlocation_s | string |
| destinationip_s | string |
| details_s | string |
| device_s | string |
| deviceguid_g | string |
| deviceguid_s | string |
| devicehostname_s | string |
| dlppattern_s | string |
| docextension_s | string |
| docmd5_s | string |
| docsha1_s | string |
| docsha256_s | string |
| doctype_s | string |
| email_s | string |
| emailbcc_s | string |
| emailcc_s | string |
| emailfrom_s | string |
| emailsenttime_s | string |
| emailsubject_s | string |
| emailto_s | string |
| fileid_g | string |
| fileid_s | string |
| filelink_s | string |
| filename_s | string |
| firstname_s | string |
| folder_s | string |
| indexedtime_s | string |
| IPAddress | string |
| keyword_s | string |
| lastname_s | string |
| lat_s | string |
| location_s | string |
| log_type_s | string |
| long_s | string |
| owner_s | string |
| pagetitle_s | string |
| patterns_s | string |
| policyid_s | string |
| protocol_s | string |
| referrer_s | string |
| region_s | string |
| regioncode_s | string |
| request_s | string |
| requestdomain_s | string |
| requestmethod_s | string |
| responsecode_d | real |
| responsecode_s | string |
| setransactionid_g | string |
| sharedwith_s | string |
| size_s | string |
| status_s | string |
| syslogheader_s | string |
| threatindicator_s | string |
| time_s | string |
| TimeGenerated | datetime |
| transactionid_s | string |
| uploadedbytes_s | string |
| uri_s | string |
| url_s | string |
| user_s | string |
| useragent_s | string |
| usergroup_s | string |
| webcategories_s | string |
| webcategoryclass_s | string |
| webreputation_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Bitglass](../solutions/bitglass.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Bitglass](../connectors/bitglass.md) |  |

---

## Content Items Using This Table (32)

### Analytic Rules (10)

**In solution [Bitglass](../solutions/bitglass.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Bitglass - Impossible travel distance](../content/bitglass-bitglass-impossible-travel-distance-cdb6e4a4-b9bd-4c30-94b9-ecce5a72d528-e3688693.md) |  |
| [Bitglass - Login from new device](../content/bitglass-bitglass-login-from-new-device-bfca0251-1581-4185-906b-4805099e3216-97bd6496.md) |  |
| [Bitglass - Multiple failed logins](../content/bitglass-bitglass-multiple-failed-logins-7c570bfc-9f20-490e-80e8-b898c7ce4bda-f6b50021.md) |  |
| [Bitglass - Multiple files shared with external entity](../content/bitglass-bitglass-multiple-files-shared-with-external-entity-09690f9b-33d1-4372-a6aa-eb7d3b3cdebc-042d49c1.md) |  |
| [Bitglass - New admin user](../content/bitglass-bitglass-new-admin-user-8c8602e6-315d-400f-9d1e-23bbdee1dbfe-c389c4c1.md) |  |
| [Bitglass - New risky user](../content/bitglass-bitglass-new-risky-user-a123668c-d907-41b9-bf3f-8cb4cd7b163a-c7f68800.md) |  |
| [Bitglass - Suspicious file uploads](../content/bitglass-bitglass-suspicious-file-uploads-4b272e82-19f1-40d1-bfdf-74fbb6353e8b-286b1087.md) |  |
| [Bitglass - The SmartEdge endpoint agent was uninstalled](../content/bitglass-bitglass-the-smartedge-endpoint-agent-was-uninstalled-40f69a27-8c68-4c8c-bb7c-7eb0f0a8a1fa-7868fb40.md) |  |
| [Bitglass - User Agent string has changed for user](../content/bitglass-bitglass-user-agent-string-has-changed-for-user-4dd61530-859f-49e7-bd27-a173cb1a4589-16f45a1a.md) |  |
| [Bitglass - User login from new geo location](../content/bitglass-bitglass-user-login-from-new-geo-location-34401e66-9fe9-476b-a443-3a3f89e4f3b0-7cd9f088.md) |  |

### Defender Custom Detections (10)

**In solution [Bitglass](../solutions/bitglass.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Bitglass - Impossible travel distance](../content/bitglass-bitglass-impossible-travel-distance-xdr-cdb6e4a4-b9bd-4c30-94b9-ecce5a72d528-2c617037.md) |  |
| [Bitglass - Login from new device](../content/bitglass-bitglass-login-from-new-device-xdr-bfca0251-1581-4185-906b-4805099e3216-ea224d30.md) |  |
| [Bitglass - Multiple failed logins](../content/bitglass-bitglass-multiple-failed-logins-xdr-7c570bfc-9f20-490e-80e8-b898c7ce4bda-8e33d93a.md) |  |
| [Bitglass - Multiple files shared with external entity](../content/bitglass-bitglass-multiple-files-shared-with-external-entity-xdr-09690f9b-33d1-4372-a6aa-eb7d3b3cdebc-dc6f015a.md) |  |
| [Bitglass - New admin user](../content/bitglass-bitglass-new-admin-user-xdr-8c8602e6-315d-400f-9d1e-23bbdee1dbfe-4170a76f.md) |  |
| [Bitglass - New risky user](../content/bitglass-bitglass-new-risky-user-xdr-a123668c-d907-41b9-bf3f-8cb4cd7b163a-fde43f89.md) |  |
| [Bitglass - Suspicious file uploads](../content/bitglass-bitglass-suspicious-file-uploads-xdr-4b272e82-19f1-40d1-bfdf-74fbb6353e8b-cac91d69.md) |  |
| [Bitglass - The SmartEdge endpoint agent was uninstalled](../content/bitglass-bitglass-the-smartedge-endpoint-agent-was-uninstalled-xdr-40f69a27-8c68-4c8c-bb7c-7eb0f0a8a1fa-c169e022.md) |  |
| [Bitglass - User Agent string has changed for user](../content/bitglass-bitglass-user-agent-string-has-changed-for-user-xdr-4dd61530-859f-49e7-bd27-a173cb1a4589-51d1a408.md) |  |
| [Bitglass - User login from new geo location](../content/bitglass-bitglass-user-login-from-new-geo-location-xdr-34401e66-9fe9-476b-a443-3a3f89e4f3b0-5e4d6f63.md) |  |

### Hunting Queries (10)

**In solution [Bitglass](../solutions/bitglass.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Bitglass - Applications used](../content/bitglass-bitglass-applications-used-8702d847-e540-4a52-a419-6d617eb200ae-ca49fc9c.md) |  |
| [Bitglass - Insecure web protocol](../content/bitglass-bitglass-insecure-web-protocol-5fc73535-738c-46ce-88a2-69bda3fada02-0ab98b6e.md) |  |
| [Bitglass - Login failures](../content/bitglass-bitglass-login-failures-70a04a5c-4a1c-4640-a5b0-20e183c856c8-1f3f9d97.md) |  |
| [Bitglass - New applications](../content/bitglass-bitglass-new-applications-fee15f4d-143f-4a2d-8f3d-dcf9e716f192-a1a00f39.md) |  |
| [Bitglass - New users](../content/bitglass-bitglass-new-users-006f32a7-6c23-4f10-bafc-9eabece8a8de-f0bfa911.md) |  |
| [Bitglass - Privileged login failures](../content/bitglass-bitglass-privileged-login-failures-126de8f9-6c61-44a9-960e-b294e6b12e9b-99ed1b4e.md) |  |
| [Bitglass - Risky users](../content/bitglass-bitglass-risky-users-3f21e7e2-0226-412c-87f0-262700a64db0-f9649a0b.md) |  |
| [Bitglass - Risky users](../content/bitglass-bitglass-risky-users-c862b799-aced-40fd-b600-d85d06d3505c-0f07ba7a.md) |  |
| [Bitglass - Uncategorized resources](../content/bitglass-bitglass-uncategorized-resources-1b45c098-8d65-4c50-9f7b-9108e71ecf60-d71dca18.md) |  |
| [Bitglass - User devices](../content/bitglass-bitglass-user-devices-be63a941-4e04-4e86-af4c-a6b8a0ea5213-217e1909.md) |  |

### Workbooks (1)

**In solution [Bitglass](../solutions/bitglass.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Bitglass](../content/bitglass-bitglass-1a09746b.md) |  |

### Defender Workbooks (1)

**In solution [Bitglass](../solutions/bitglass.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Bitglass](../content/bitglass-bitglass-bb341c5b-d75a-5c11-9501-149ab66b9260-63d7a172.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [Bitglass](../parsers/bitglass.md) | [Bitglass](../solutions/bitglass.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

