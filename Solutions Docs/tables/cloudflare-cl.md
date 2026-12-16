# Cloudflare_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (104 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/Cloudflare_CL.json)

| Column Name | Type |
|:------------|:-----|
| Action_s | string |
| Application_s | string |
| BotScore_d | real |
| BotScoreSrc_s | string |
| CacheCacheStatus_s | string |
| CacheResponseBytes_d | real |
| CacheResponseStatus_d | real |
| CacheTieredFill_b | bool |
| ClientASN_d | real |
| ClientASNDescription_s | string |
| ClientBytes_d | real |
| ClientCountry_s | string |
| ClientDeviceType_s | string |
| ClientIP_s | string |
| ClientIPClass_s | string |
| ClientMatchedIpFirewall_s | string |
| ClientPort_d | real |
| ClientProto_s | string |
| ClientRefererHost_s | string |
| ClientRefererPath_s | string |
| ClientRefererQuery_s | string |
| ClientRefererScheme_s | string |
| ClientRequestBytes_d | real |
| ClientRequestHost_s | string |
| ClientRequestMethod_s | string |
| ClientRequestPath_s | string |
| ClientRequestProtocol_s | string |
| ClientRequestQuery_s | string |
| ClientRequestReferer_s | string |
| ClientRequestScheme_s | string |
| ClientRequestURI_s | string |
| ClientRequestUserAgent_s | string |
| ClientSrcPort_d | real |
| ClientSSLCipher_s | string |
| ClientSSLProtocol_s | string |
| ClientTcpRtt_d | real |
| ClientTlsCipher_s | string |
| ClientTlsClientHelloServerName_s | string |
| ClientTlsProtocol_s | string |
| ClientTlsStatus_s | string |
| ClientXRequestedWith_s | string |
| ColoCode_s | string |
| ConnectTimestamp_t | datetime |
| Datetime_t | datetime |
| DisconnectTimestamp_t | datetime |
| EdgeColoCode_s | string |
| EdgeColoID_d | real |
| EdgeEndTimestamp_t | datetime |
| EdgePathingOp_s | string |
| EdgePathingSrc_s | string |
| EdgePathingStatus_s | string |
| EdgeRateLimitAction_s | string |
| EdgeRateLimitID_d | real |
| EdgeRequestHost_s | string |
| EdgeResponseBytes_d | real |
| EdgeResponseCompressionRatio_d | real |
| EdgeResponseContentType_s | string |
| EdgeResponseStatus_d | real |
| EdgeServerIP_s | string |
| EdgeStartTimestamp_t | datetime |
| Event_s | string |
| FirewallMatchesActions_s | string |
| FirewallMatchesRuleIDs_s | string |
| FirewallMatchesSources_s | string |
| IpFirewall_b | bool |
| Kind_s | string |
| MatchIndex_d | real |
| OriginatorRayID_s | string |
| OriginBytes_d | real |
| OriginIP_s | string |
| OriginPort_d | real |
| OriginProto_s | string |
| OriginResponseBytes_d | real |
| OriginResponseHTTPExpires_s | string |
| OriginResponseHTTPLastModified_s | string |
| OriginResponseStatus_d | real |
| OriginResponseTime_d | real |
| OriginSSLProtocol_s | string |
| OriginTcpRtt_d | real |
| OriginTlsCipher_s | string |
| OriginTlsFingerprint_s | string |
| OriginTlsMode_s | string |
| OriginTlsProtocol_s | string |
| OriginTlsStatus_s | string |
| ParentRayID_s | string |
| ProxyProtocol_s | string |
| RayID_s | string |
| RuleID_s | string |
| SecurityLevel_s | string |
| Source_s | string |
| Status_d | real |
| TimeGenerated | datetime |
| Timestamp_t | datetime |
| WAFAction_s | string |
| WAFFlags_s | string |
| WAFMatchedVar_s | string |
| WAFProfile_s | string |
| WAFRuleID_s | string |
| WAFRuleMessage_s | string |
| WorkerCPUTime_d | real |
| WorkerStatus_s | string |
| WorkerSubrequest_b | bool |
| WorkerSubrequestCount_d | real |
| ZoneID_d | real |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (2)

This table is used by the following solutions:

- [Cloudflare](../solutions/cloudflare.md)
- [Cloudflare CCF](../solutions/cloudflare-ccf.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Cloudflare](../connectors/cloudflaredataconnector.md) |  |

---

## Content Items Using This Table (42)

### Analytic Rules (20)

**In solution [Cloudflare](../solutions/cloudflare.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cloudflare - Bad client IP](../content/cloudflare-cloudflare-bad-client-ip-a7ce6135-9d55-4f14-b058-adc2e920a4fa-e8c60cea.md) |  |
| [Cloudflare - Client request from country in blocklist](../content/cloudflare-cloudflare-client-request-from-country-in-blocklist-40554544-6e4a-4413-8d14-bf2de939c5d9-6c55ff65.md) |  |
| [Cloudflare - Empty user agent](../content/cloudflare-cloudflare-empty-user-agent-729c6d21-fad9-4a6a-9c7f-482393c95957-247a8d68.md) |  |
| [Cloudflare - Multiple error requests from single source](../content/cloudflare-cloudflare-multiple-error-requests-from-single-source-ef877d68-755f-4cf1-ac1d-f336e395667c-f4754265.md) |  |
| [Cloudflare - Multiple user agents for single source](../content/cloudflare-cloudflare-multiple-user-agents-for-single-source-fc50076a-0275-43d5-b9dd-38346c061f67-3b2a6159.md) |  |
| [Cloudflare - Unexpected POST requests](../content/cloudflare-cloudflare-unexpected-post-requests-7313352a-09f6-4a84-88bd-6f17f1cbeb8f-a7e9cc98.md) |  |
| [Cloudflare - Unexpected URI](../content/cloudflare-cloudflare-unexpected-uri-dcb797cd-a4cd-4306-897b-7991f71d7e27-19b10fd2.md) |  |
| [Cloudflare - Unexpected client request](../content/cloudflare-cloudflare-unexpected-client-request-f32142b1-4bcb-45c0-92e4-2ddc18768522-72285e78.md) |  |
| [Cloudflare - WAF Allowed threat](../content/cloudflare-cloudflare-waf-allowed-threat-f53fe2a9-96b5-454c-827e-cf1764a67fb0-3f6f7a35.md) |  |
| [Cloudflare - XSS probing pattern in request](../content/cloudflare-cloudflare-xss-probing-pattern-in-request-4d9d00b9-31a6-49e4-88c1-9e68277053ac-2957f168.md) |  |

**In solution [Cloudflare CCF](../solutions/cloudflare-ccf.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cloudflare - Bad client IP](../content/cloudflare-ccf-cloudflare-bad-client-ip-a7ce6135-9d55-4f14-b058-adc2e920a4fb-c9cbdeda.md) |  |
| [Cloudflare - Client request from country in blocklist](../content/cloudflare-ccf-cloudflare-client-request-from-country-in-blocklist-40554544-6e4a-4413-8d14-bf2de939c5d0-7513ce22.md) |  |
| [Cloudflare - Empty user agent](../content/cloudflare-ccf-cloudflare-empty-user-agent-729c6d21-fad9-4a6a-9c7f-482393c95958-775bd8fd.md) |  |
| [Cloudflare - Multiple error requests from single source](../content/cloudflare-ccf-cloudflare-multiple-error-requests-from-single-source-ef877d68-755f-4cf1-ac1d-f336e395667d-cc6b36ac.md) |  |
| [Cloudflare - Multiple user agents for single source](../content/cloudflare-ccf-cloudflare-multiple-user-agents-for-single-source-fc50076a-0275-43d5-b9dd-38346c061f68-139b38f6.md) |  |
| [Cloudflare - Unexpected POST requests](../content/cloudflare-ccf-cloudflare-unexpected-post-requests-7313352a-09f6-4a84-88bd-6f17f1cbeb88-5c20ac7d.md) |  |
| [Cloudflare - Unexpected URI](../content/cloudflare-ccf-cloudflare-unexpected-uri-dcb797cd-a4cd-4306-897b-7991f71d7e28-54984760.md) |  |
| [Cloudflare - Unexpected client request](../content/cloudflare-ccf-cloudflare-unexpected-client-request-f32142b1-4bcb-45c0-92e4-2ddc18768523-993692f2.md) |  |
| [Cloudflare - WAF Allowed threat](../content/cloudflare-ccf-cloudflare-waf-allowed-threat-f53fe2a9-96b5-454c-827e-cf1764a67fb1-2846dbee.md) |  |
| [Cloudflare - XSS probing pattern in request](../content/cloudflare-ccf-cloudflare-xss-probing-pattern-in-request-4d9d00b9-31a6-49e4-88c1-9e68277053ad-3d9d3245.md) |  |

### Hunting Queries (20)

**In solution [Cloudflare](../solutions/cloudflare.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Cloudflare - Client TLS errors](../content/cloudflare-cloudflare-client-tls-errors-20ef3865-fd1f-44a4-ac8f-8d026cf954e0-9983cefc.md) |  |
| [Cloudflare - Client errors](../content/cloudflare-cloudflare-client-errors-5d72f483-929a-498a-b840-dff7deed2116-1bde1650.md) |  |
| [Cloudflare - Files requested](../content/cloudflare-cloudflare-files-requested-d72d0055-ae52-43b5-859e-db72e5ef183a-ab31ca50.md) |  |
| [Cloudflare - Rare user agents](../content/cloudflare-cloudflare-rare-user-agents-a6f1938f-2f87-446c-83ac-624c277cfd32-39532c83.md) |  |
| [Cloudflare - Server TLS errors](../content/cloudflare-cloudflare-server-tls-errors-e1a9febc-6b37-47e6-b5a7-0eec7638ba82-61464440.md) |  |
| [Cloudflare - Server errors](../content/cloudflare-cloudflare-server-errors-7c8f0bed-b25c-4d48-9afa-c505e141bf4b-5dbc517e.md) |  |
| [Cloudflare - Top Network rules](../content/cloudflare-cloudflare-top-network-rules-eb7b88ab-47b1-483f-95b3-2b315d98d465-c2f97f4a.md) |  |
| [Cloudflare - Top WAF rules](../content/cloudflare-cloudflare-top-waf-rules-8a72cdb0-97d9-4547-9eca-1bdea2ccd796-db855572.md) |  |
| [Cloudflare - Unexpected countries](../content/cloudflare-cloudflare-unexpected-countries-9fc7d945-0e82-4664-aca0-dc121a5cd7be-e55d503a.md) |  |
| [Cloudflare - Unexpected edge response](../content/cloudflare-cloudflare-unexpected-edge-response-0be3ddc1-99db-4153-ba3c-2c1e5c82560d-96da6298.md) |  |

**In solution [Cloudflare CCF](../solutions/cloudflare-ccf.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Cloudflare - Client TLS errors](../content/cloudflare-ccf-cloudflare-client-tls-errors-20ef3865-fd1f-44a4-ac8f-8d026cf954e2-abdbb160.md) |  |
| [Cloudflare - Client errors](../content/cloudflare-ccf-cloudflare-client-errors-5d72f483-929a-498a-b840-dff7deed2117-b06fd403.md) |  |
| [Cloudflare - Files requested](../content/cloudflare-ccf-cloudflare-files-requested-d72d0055-ae52-43b5-859e-db72e5ef183a-1f2533c9.md) |  |
| [Cloudflare - Rare user agents](../content/cloudflare-ccf-cloudflare-rare-user-agents-a6f1938f-2f87-446c-83ac-624c277cfd33-6e33b9bb.md) |  |
| [Cloudflare - Server TLS errors](../content/cloudflare-ccf-cloudflare-server-tls-errors-e1a9febc-6b37-47e6-b5a7-0eec7638ba83-9a2508f3.md) |  |
| [Cloudflare - Server errors](../content/cloudflare-ccf-cloudflare-server-errors-7c8f0bed-b25c-4d48-9afa-c505e141bf4c-9f4f0e8d.md) |  |
| [Cloudflare - Top Network rules](../content/cloudflare-ccf-cloudflare-top-network-rules-eb7b88ab-47b1-483f-95b3-2b315d98d466-7794b849.md) |  |
| [Cloudflare - Top WAF rules](../content/cloudflare-ccf-cloudflare-top-waf-rules-8a72cdb0-97d9-4547-9eca-1bdea2ccd797-8025afb4.md) |  |
| [Cloudflare - Unexpected countries](../content/cloudflare-ccf-cloudflare-unexpected-countries-9fc7d945-0e82-4664-aca0-dc121a5cd7bf-36a738f7.md) |  |
| [Cloudflare - Unexpected edge response](../content/cloudflare-ccf-cloudflare-unexpected-edge-response-0be3ddc1-99db-4153-ba3c-2c1e5c82560e-bf320a11.md) |  |

### Workbooks (2)

**In solution [Cloudflare](../solutions/cloudflare.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Cloudflare](../content/cloudflare-cloudflare-8543aee9.md) |  |

**In solution [Cloudflare CCF](../solutions/cloudflare-ccf.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CloudflareCCF](../content/cloudflare-ccf-cloudflareccf-cd0e56db.md) |  |

## Parsers Using This Table (2)

### Other Parsers (2)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [Cloudflare](../parsers/cloudflare.md) | [Cloudflare](../solutions/cloudflare.md) |  |
| [Cloudflare](../parsers/cloudflare.md) | [Cloudflare CCF](../solutions/cloudflare-ccf.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

