# ImpervaWAFCloudV2_CL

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

## Schema (54 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/ImpervaWAFCloudV2_CL.json)

| Column Name | Type |
|:------------|:-----|
| Act | string |
| AdditionalReqHeaders | string |
| AdditionalResHeaders | string |
| AdditionalRuleInfo | string |
| App | string |
| AttackName | string |
| AttackSeverity | string |
| CapSupport | string |
| CCode | string |
| CiCode | string |
| ClApp | string |
| ClAppSig | string |
| Cn1 | string |
| CoSupport | string |
| Cpt | string |
| Customer | string |
| DeliveryRuleDetails | string |
| DeviceExternalId | string |
| DeviceFacility | string |
| DeviceVersion | string |
| Dproc | string |
| End | string |
| EventProduct | string |
| EventType | string |
| EventVendor | string |
| FileId | string |
| FilePermission | string |
| FileType | string |
| In | string |
| JavascriptSupport | string |
| Latitude | string |
| LogVersion | string |
| Longitude | string |
| PostBody | string |
| QStr | string |
| Ref | string |
| Request | string |
| RequestClientApplication | string |
| RequestMethod | string |
| RuleName | string |
| SignatureId | string |
| SIP | string |
| SiteId | string |
| SiteTag | string |
| SourceServiceName | string |
| Spt | string |
| Src | string |
| Start | string |
| Suid | string |
| Tag | string |
| TimeGenerated | datetime |
| Ver | string |
| VID | string |
| Xff | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [ImpervaCloudWAF](../solutions/impervacloudwaf.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Imperva Cloud WAF (via Codeless Connector Framework)](../connectors/impervacloudwaflogsccfdefinition.md) |  |
| [Imperva Cloud WAF](../connectors/impervawafcloudapi.md) |  |

---

## Content Items Using This Table (21)

### Analytic Rules (10)

**In solution [ImpervaCloudWAF](../solutions/impervacloudwaf.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Imperva - Abnormal protocol usage](../content/impervacloudwaf-imperva-abnormal-protocol-usage-363307f6-09ba-4926-ad52-03aadfd24b5e-608dd6d1.md) |  |
| [Imperva - Critical severity event not blocked](../content/impervacloudwaf-imperva-critical-severity-event-not-blocked-4d365217-f96a-437c-9c57-53594fa261c3-92c36a8a.md) |  |
| [Imperva - Forbidden HTTP request method in request](../content/impervacloudwaf-imperva-forbidden-http-request-method-in-request-7ebc9e24-319c-4786-9151-c898240463bc-263ced93.md) |  |
| [Imperva - Malicious Client](../content/impervacloudwaf-imperva-malicious-client-2ff35ed4-b26a-4cad-93a6-f67adb00e919-fbe5c7e5.md) |  |
| [Imperva - Malicious user agent](../content/impervacloudwaf-imperva-malicious-user-agent-905794a9-bc46-42b9-974d-5a2dd58110c5-227b4f7f.md) |  |
| [Imperva - Multiple user agents from same source](../content/impervacloudwaf-imperva-multiple-user-agents-from-same-source-4e8032eb-f04d-4a30-85d3-b74bf2c8f204-1941af4e.md) |  |
| [Imperva - Possible command injection](../content/impervacloudwaf-imperva-possible-command-injection-6214f187-5840-4cf7-a174-0cf9a72bfd29-6559c17f.md) |  |
| [Imperva - Request from unexpected IP address to admin panel](../content/impervacloudwaf-imperva-request-from-unexpected-ip-address-to-admin-panel-427c025d-c068-4844-8205-66879e89bcfa-660e22b0.md) |  |
| [Imperva - Request from unexpected countries](../content/impervacloudwaf-imperva-request-from-unexpected-countries-58300723-22e0-4096-b33a-aa9b992c3564-5720b4f7.md) |  |
| [Imperva - Request to unexpected destination port](../content/impervacloudwaf-imperva-request-to-unexpected-destination-port-0ba78922-033c-468c-82de-2974d7b1797d-c749ee63.md) |  |

### Hunting Queries (10)

**In solution [ImpervaCloudWAF](../solutions/impervacloudwaf.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Imperva - Applications with insecure web protocol version](../content/impervacloudwaf-imperva-applications-with-insecure-web-protocol-version-4cf72a93-537a-4c1f-83a3-0a5b743fe93e-fe436403.md) |  |
| [Imperva - Non HTTP/HTTPs applications](../content/impervacloudwaf-imperva-non-http-https-applications-1f99e54f-0e75-474e-8232-90963207f02b-66fb02b4.md) |  |
| [Imperva - Rare applications](../content/impervacloudwaf-imperva-rare-applications-426a8b59-41ad-4022-bb01-cf914fd5687a-809a8cc4.md) |  |
| [Imperva - Rare client applications](../content/impervacloudwaf-imperva-rare-client-applications-4a8a88af-4f40-40bd-aca8-e016dd6960de-7c21c8ad.md) |  |
| [Imperva - Rare destination ports](../content/impervacloudwaf-imperva-rare-destination-ports-e68c3b84-7895-41d5-a9af-4ef776e82408-86772308.md) |  |
| [Imperva - Top applications with error requests](../content/impervacloudwaf-imperva-top-applications-with-error-requests-934f19a5-f4bc-47eb-a213-db918b097434-9172946a.md) |  |
| [Imperva - Top destinations with blocked requests](../content/impervacloudwaf-imperva-top-destinations-with-blocked-requests-e360c980-b515-4c27-921c-19d411bd059d-8a8f6785.md) |  |
| [Imperva - Top sources with blocked requests](../content/impervacloudwaf-imperva-top-sources-with-blocked-requests-ec5b9eb6-f43a-40fc-ae65-2af9ae1e77ae-b6c19538.md) |  |
| [Imperva - Top sources with error requests](../content/impervacloudwaf-imperva-top-sources-with-error-requests-c359e40f-3a56-4e75-8dbb-41e5057bba64-ca203e65.md) |  |
| [Imperva - request from known bots](../content/impervacloudwaf-imperva-request-from-known-bots-4cb3088c-445a-4a99-a90f-d583fe253a7d-2db1a351.md) |  |

### Workbooks (1)

**In solution [ImpervaCloudWAF](../solutions/impervacloudwaf.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Imperva WAF Cloud Overview](../content/impervacloudwaf-imperva-waf-cloud-overview-84f383d0.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [ImpervaWAFCloud](../parsers/impervawafcloud.md) | [ImpervaCloudWAF](../solutions/impervacloudwaf.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

