# NetworkAccessTraffic

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for NetworkAccessTraffic table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | IT & Management Tools, Network, Security |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/networkaccesstraffic) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (120 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/networkaccesstraffic)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable is `false` ingestion isn't billed to your Azure account |
| AccessType | string | Type of accessed application. Access type options: QuickAccess, PrivateAccess. |
| Action | string | The action taken on the network session. Allowed, Denied, Redirect. |
| AgenticSessionId | string | The identifier of the agentic session associated with the traffic. |
| AgentPlatform | string | The platform hosting the AI agent that initiated the transaction. Local, BedrockAws, MicrosoftFoundry, MicrosoftCopilotStudio. Populated for agentic traffic only; null otherwise. |
| AgentTypeId | string | The identifier of the agent type associated with the traffic. |
| AgentTypeName | string | The name of the agent type associated with the traffic. |
| AgentVersion | string | The version of the agent connecting. |
| AgentVirtualId | string | The virtual identifier of the agent associated with the traffic. |
| AIAgentId | string | The unique identifier of the AI agent associated with the traffic. |
| AIAgentName | string | The name of the AI agent associated with the traffic. |
| AIDetectionConfidence | int | Confidence level of the AI detection result. |
| AIDetectionEvidence | string | Evidence details for the AI detection result. |
| AppId | string | Destination Application ID accessed in Azure AD during the transaction. |
| ApplicationObjectId | string | Microsoft Entra directory object ID of the Enterprise Application. Distinct from AppId (the application appId/clientId). Applies to Private Access traffic only; null for other transaction types. |
| AppLoginDeviceId | string | Identifier of the device associated with the transaction. Applies to Private Access traffic only; null for other transaction types. |
| AppLoginUserId | string | Identifier of the login user associated with the transaction. Applies to Private Access traffic only; null for other transaction types. |
| AppSegmentId | string | Destination Application segment ID from Azure AD accessed during the transaction. |
| CloudAppActivity | string | The activity performed in the cloud application. |
| CloudAppCatalogId | string | The id of the application in the saas application catalog. |
| CloudAppCategories | string | The category list of the cloud application (i.e social media, search, generative AI). |
| CloudAppCategory | string | The category of the cloud application (i.e social media, search, generative AI). |
| CloudAppComplianceScore | int | The compliance score of the application. |
| CloudAppGeneralScore | int | The general score of the application. |
| CloudAppLegalScore | int | The legal score of the application. |
| CloudAppLoginUser | string | The username that was used to log into the application. |
| CloudAppName | string | The name of the application (i.e chatGPT, SalesForce, Bing). |
| CloudAppRiskScore | int | The risk score of the application. |
| CloudAppSecurityScore | int | The security score of the cloud application. |
| CloudAppSubActivity | string | The sub-activity performed in the cloud application. |
| ConnectionCreatedTime | datetime | The date and time (UTC) when the connection associated with the traffic was created. |
| ConnectionId | string | Unique identifier representing the connection this traffic log was initiated from. |
| ConnectionStatus | string | Status of a connection. Status options: Open, Active, Closed. |
| ConnectorGroupId | string | Identifier of the connector group that served the Private Access transaction. Applies to Private Access traffic only; null for other transaction types. |
| ConnectorId | string | Private access connector ID. |
| ConnectorIp | string | Private access connector IP. |
| ConnectorName | string | Private access connector name. |
| CustomHeaders | dynamic | The custom HTTP headers applied to the transaction, as a JSON array where each element contains HeaderName, PreviousValue and NewValue. |
| Description | string | Additional details describing the traffic. |
| DestinationFqdn | string | The destination device hostname, including domain information when available. |
| DestinationIp | string | The IP address of the connection or session destination. |
| DestinationPort | int | The destination IP port. |
| DestinationUrl | string | The Url link of the connection or session destination. |
| DestinationWebCategories | string | The destination FQDN's Web Categories. |
| DeviceCategory | string | Device type the transaction originated from. Client, Branch, Secure Enterprise Browser. |
| DeviceId | string | The ID of the source device as reported in the record. |
| DeviceOperatingSystem | string | The client connecting operating system type. |
| DeviceOperatingSystemVersion | string | The client connecting operating system version. |
| DnsQueryName | string | The domain name requested in the DNS query. |
| DnsRecordType | string | The type of DNS record requested. |
| DnsResponseCode | string | The response code returned for the DNS query. |
| DnsResponseOrigin | string | The origin of the DNS response for the traffic. Possible values: Cache, Onprem. |
| DnsResponseTime | long | The DNS response time reported by the DNS proxy. |
| DnsTtl | long | The time to live reported for the DNS response. |
| FilteringProfileId | string | The ID of the Filtering Profile associated with the action performed on traffic. |
| FilteringProfileName | string | The name of the Filtering Profile associated with the action performed on traffic. |
| HttpMethod | string | The http method used in the request. |
| HttpRequestContentType | string | The content type specified in the HTTP request header. |
| HttpResponseContentType | string | The content type specified in the HTTP response header. |
| HttpUserAgent | string | The user agent string from the HTTP request header. |
| InitiatingProcessName | string | The process initiating the traffic transaction. |
| IsAgentic | bool | Indicates whether the traffic was detected as agentic. |
| IsTokenAgentic | bool | Indicates whether the token used in the traffic was issued to an AI agent. |
| KerberosClientName | string | Name associated with client during authentication. |
| KerberosErrorCode | int | Kerberos error code (0-81). See KerberosErrorCodeName for corresponding error name. |
| KerberosErrorCodeName | string | Kerberos error code name. Possible values: KDC_ERR_NONE (0), KDC_ERR_NAME_EXP (1), KDC_ERR_SERVICE_EXP (2), KDC_ERR_BAD_PVNO (3), KDC_ERR_C_OLD_MAST_KVNO (4), KDC_ERR_S_OLD_MAST_KVNO (5), KDC_ERR_C_PRINCIPAL_UNKNOWN (6), KDC_ERR_S_PRINCIPAL_UNKNOWN (7), KDC_ERR_PRINCIPAL_NOT_UNIQUE (8), KDC_ERR_NULL_KEY (9), KDC_ERR_CANNOT_POSTDATE (10), KDC_ERR_NEVER_VALID (11), KDC_ERR_POLICY (12), KDC_ERR_BADOPTION (13), KDC_ERR_ETYPE_NOSUPP (14), KDC_ERR_SUMTYPE_NOSUPP (15), KDC_ERR_PADATA_TYPE_NOSUPP (16), KDC_ERR_TRTYPE_NOSUPP (17), KDC_ERR_CLIENT_REVOKED (18), KDC_ERR_SERVICE_REVOKED (19), KDC_ERR_TGT_REVOKED (20), KDC_ERR_CLIENT_NOTYET (21), KDC_ERR_SERVICE_NOTYET (22), KDC_ERR_KEY_EXPIRED (23), KDC_ERR_PREAUTH_FAILED (24), KDC_ERR_PREAUTH_REQUIRED (25), KDC_ERR_SERVER_NOMATCH (26), KDC_ERR_MUST_USE_USER2USER (27), KDC_ERR_PATH_NOT_ACCEPTED (28), KDC_ERR_SVC_UNAVAILABLE (29), KRB_AP_ERR_BAD_INTEGRITY (31), KRB_AP_ERR_TKT_EXPIRED (32), KRB_AP_ERR_TKT_NYV (33), KRB_AP_ERR_REPEAT (34), KRB_AP_ERR_NOT_US (35), KRB_AP_ERR_BADMATCH (36), KRB_AP_ERR_SKEW (37), KRB_AP_ERR_BADADDR (38), KRB_AP_ERR_BADVERSION (39), KRB_AP_ERR_MSG_TYPE (40), KRB_AP_ERR_MODIFIED (41), KRB_AP_ERR_BADORDER (42), KRB_AP_ERR_BADKEYVER (44), KRB_AP_ERR_NOKEY (45), KRB_AP_ERR_MUT_FAIL (46), KRB_AP_ERR_BADDIRECTION (47), KRB_AP_ERR_METHOD (48), KRB_AP_ERR_BADSEQ (49), KRB_AP_ERR_INAPP_CKSUM (50), KRB_AP_PATH_NOT_ACCEPTED (51), KRB_ERR_RESPONSE_TOO_BIG (52), KRB_ERR_GENERIC (60), KRB_ERR_FIELD_TOOLONG (61), KDC_ERR_CLIENT_NOT_TRUSTED (62), KDC_ERR_KDC_NOT_TRUSTED (63), KDC_ERR_INVALID_SIG (64), KDC_ERR_DH_KEY_PARAMETERS_NOT_ACCEPTED (65), KDC_ERR_CERTIFICATE_MISMATCH (66), KRB_AP_ERR_NO_TGT (67), KDC_ERR_WRONG_REALM (68), KRB_AP_ERR_USER_TO_USER_REQUIRED (69), KDC_ERR_CANT_VERIFY_CERTIFICATE (70), KDC_ERR_INVALID_CERTIFICATE (71), KDC_ERR_REVOKED_CERTIFICATE (72), KDC_ERR_REVOCATION_STATUS_UNKNOWN (73), KDC_ERR_REVOCATION_STATUS_UNAVAILABLE (74), KDC_ERR_CLIENT_NAME_MISMATCH (75), KDC_ERR_KDC_NAME_MISMATCH (76), KDC_ERR_INCONSISTENT_KEY_PURPOSE (77), KDC_ERR_DIGEST_IN_CERT_NOT_ACCEPTED (78), KDC_ERR_PA_CHECKSUM_MUST_BE_INCLUDED (79), KDC_ERR_DIGEST_IN_SIGNED_DATA_NOT_ACCEPTED (80), KDC_ERR_PUBLIC_KEY_ENCRYPTION_NOT_SUPPORTED (81). |
| KerberosErrorText | string | Kerberos error text description. |
| KerberosMsgType | string | Kerberos message type number (AS/TGS). Possible values: 10 (AS_REQ), 11 (AS_REP), 12 (TGS_REQ), 13 (TGS_REP). |
| KerberosNonce | int | Random number for request/reply matching. |
| McpPrimitiveName | string | The name of the MCP tool, resource, or prompt invoked (for example, delete_file). |
| McpProtocolVersion | string | The negotiated MCP protocol version (for example, 2025-06-18). |
| NetworkProtocol | string | The network protocol, IPv6 or IPv4. |
| OnPremAccount | string | Client principal name requesting the ticket. |
| OriginHeader | string | The origin header value. |
| PolicyId | string | The ID of the policy for which the request was denied by its rule. |
| PolicyName | string | The name of the filtering policy associated with the action performed on traffic. |
| PolicyRuleId | string | The ID of the rule for which the request was denied by. |
| PolicyType | string | The type of policy that evaluated the traffic. Possible values: mcpFirewall, promptProtection, threatIntelligence, webContentFiltering. |
| ProcessArgs | string | The process arguments associated with the network request. |
| ProcessingRegion | string | Region where the request was processed by the backend service. |
| ProcessTree | string | The process tree associated with the network request. |
| Realm | string | Kerberos realm of the target service. |
| ReceivedBytes | long | The number of bytes received. |
| RedirectDestination | string | The destination the transaction was redirected to. Populated when the action taken on the network session is Redirect; null otherwise. |
| ReferrerHeader | string | The Referer header value. |
| RemoteNetworkId | string | The ID from which traffic was sent or received, providing visibility into the origin of the traffic. |
| ResolvedIp | string | The IP address or addresses returned for the DNS query, preserved as a string. |
| ResourceTenantId | string | Tenant ID that owns the resource. |
| ResponseCode | int | The response code returned from the server. |
| RuleName | string | The name of the rule associated with the action performed on traffic. |
| SecurityPrincipalType | string | The type of the security principal that initiated the transaction. User, Device. |
| SentBytes | long | The number of bytes sent. |
| ServicePrincipalName | string | Target service the client is trying to access. |
| SessionId | string | Unique identifier representing the session. |
| SourceIp | string | The IP address from which the connection or session originated. |
| SourcePort | int | The IP port from which the connection originated. |
| SourceSystem | string | The type of agent the event was collected by. For example, `OpsManager` for Windows agent, either direct connect or Operations Manager, `Linux` for all Linux agents, or `Azure` for Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| ThreatType | string | The identified threat type associated with the traffic. |
| TimeGenerated | datetime | The date and time (UTC) that the event was generated. |
| TlsAction | string | The TLS action taken on the traffic. |
| TlsPolicyId | string | The unique token identifier of the TLS policy applied to the traffic. |
| TlsPolicyName | string | The name for the TLS policy applied to the traffic. |
| TlsRuleId | string | The unique identifier of the TLS rule applied to the traffic. |
| TlsRuleName | string | The name of the TLS rule applied to the traffic. |
| TlsStatus | string | The status of the Tls option. |
| Token3PExpiry | datetime | The expiry date of the access token used to access the private access application. |
| Token3PIssuedAt | datetime | The issued date of the access token used to access the private access application. |
| Token3PUniqueId | string | The unique token identifier of the access token used to access the private access application. |
| Token3PValidFrom | datetime | The validity date of the access token used to access the private access application. |
| TrafficType | string | The type of the target destination traffic. |
| TransactionId | string | Unique identifier that representing a roundtrip of request response. |
| TransportProtocol | string | The IP protocol used by the connection or session as listed in IANA protocol assignment. |
| Type | string | The name of the table |
| UniqueTokenId | string | The unique token identifier. |
| UserId | string | A machine-readable, alphanumeric, unique representation of the source user. |
| UserPrincipalName | string | The source username, including domain information when available. |
| VendorNames | string | The name of the vendors who detected the threat. |
| XForwardedFor | string | X-Forwarded-For header of the HTTP request. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [NetworkAccessTraffic Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/networkaccesstraffic)

## Solutions (2)

This table is used by the following solutions:

- [Global Secure Access](../solutions/global-secure-access.md)
- [Microsoft Entra ID](../solutions/microsoft-entra-id.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Entra ID](../connectors/azureactivedirectory.md) |  |

---

## Content Items Using This Table (18)

### Analytic Rules (7)

**In solution [Global Secure Access](../solutions/global-secure-access.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [GSA - Detect Abnormal Deny Rate for Source to Destination IP](../content/global-secure-access-gsa-detect-abnormal-deny-rate-for-source-to-destination-ip-e3b6a9e7-4c3a-45e6-8baf-1d3bfa8e0c2b-aebab9fd.md) |  |
| [GSA - Detect Connections Outside Operational Hours](../content/global-secure-access-gsa-detect-connections-outside-operational-hours-4c9f0a9e-44d7-4c9b-b7f0-f6a6e0d8f8fa-4e59bfee.md) |  |
| [GSA - Detect Protocol Changes for Destination Ports](../content/global-secure-access-gsa-detect-protocol-changes-for-destination-ports-f6a8d6a5-3e9f-47c8-a8d5-1b2b9d3b7d6a-c17b64bc.md) |  |
| [GSA - Detect Source IP Scanning Multiple Open Ports](../content/global-secure-access-gsa-detect-source-ip-scanning-multiple-open-ports-82cfa6b9-5f7e-4b8b-8b2f-a63f21b7a7d1-5a266ab8.md) | `Action == "Allowed"` |
| [GSA - TI Domain Entity](../content/global-secure-access-gsa-ti-domain-entity-4ef07345-5d89-4f5b-9c64-a180d81a6176-c4743d20.md) |  |
| [GSA - TI IP Entity](../content/global-secure-access-gsa-ti-ip-entity-3ebd25b1-6f54-49f9-b5a5-0246357ce4ca-9601350c.md) |  |
| [GSA - TI URL Entity](../content/global-secure-access-gsa-ti-url-entity-347c6cb3-33d2-4753-b7f6-eab946a8cd51-ab57a79a.md) |  |

### Defender Custom Detections (7)

**In solution [Global Secure Access](../solutions/global-secure-access.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [GSA - Detect Abnormal Deny Rate for Source to Destination IP](../content/global-secure-access-gsa-detect-abnormal-deny-rate-for-source-to-destination-ip-xdr-e3b6a9e7-4c3a-45e6-8baf-1d3bfa8e0c2b-ddbbfc3f.md) |  |
| [GSA - Detect Connections Outside Operational Hours](../content/global-secure-access-gsa-detect-connections-outside-operational-hours-xdr-4c9f0a9e-44d7-4c9b-b7f0-f6a6e0d8f8fa-a99c1504.md) |  |
| [GSA - Detect Protocol Changes for Destination Ports](../content/global-secure-access-gsa-detect-protocol-changes-for-destination-ports-xdr-f6a8d6a5-3e9f-47c8-a8d5-1b2b9d3b7d6a-900e0f5b.md) |  |
| [GSA - Detect Source IP Scanning Multiple Open Ports](../content/global-secure-access-gsa-detect-source-ip-scanning-multiple-open-ports-xdr-82cfa6b9-5f7e-4b8b-8b2f-a63f21b7a7d1-1d17be78.md) | `Action == "Allowed"` |
| [GSA - TI Domain Entity](../content/global-secure-access-gsa-ti-domain-entity-xdr-4ef07345-5d89-4f5b-9c64-a180d81a6176-3984c7a4.md) |  |
| [GSA - TI IP Entity](../content/global-secure-access-gsa-ti-ip-entity-xdr-3ebd25b1-6f54-49f9-b5a5-0246357ce4ca-9c5936d3.md) |  |
| [GSA - TI URL Entity](../content/global-secure-access-gsa-ti-url-entity-xdr-347c6cb3-33d2-4753-b7f6-eab946a8cd51-a006f269.md) |  |

### Workbooks (2)

**In solution [Global Secure Access](../solutions/global-secure-access.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [GSAM365EnrichedEvents](../content/global-secure-access-gsam365enrichedevents-b8162378.md) | `TrafficType in "entra,microsoft365"` |
| [GSANetworkTraffic](../content/global-secure-access-gsanetworktraffic-b1c45294.md) | `Action in "Allow,Block"` |

### Defender Workbooks (2)

**In solution [Global Secure Access](../solutions/global-secure-access.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Enriched Microsoft 365 logs Workbook](../content/global-secure-access-enriched-microsoft-365-logs-workbook-9644d19f-1564-5c13-aa58-e18154a34367-d4d4eb8e.md) | `TrafficType in "entra,microsoft365"` |
| [Network Traffic Insights](../content/global-secure-access-network-traffic-insights-6a3b856c-b1cc-5220-9e0c-2fb02c806c6e-f2d016ba.md) | `Action in "Allow,Block"` |

## Selection Criteria Summary (3 criteria, 6 total references)

References by type: 0 connectors, 6 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Action == "Allowed"` | - | 2 | - | - | **2** |
| `TrafficType in "entra,microsoft365"` | - | 2 | - | - | **2** |
| `Action in "Allow,Block"` | - | 2 | - | - | **2** |
| **Total** | **0** | **6** | **0** | **0** | **6** |

### Action

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Allowed` | - | 2 | - | - | **2** |
| `Allow` | - | 2 | - | - | **2** |
| `Block` | - | 2 | - | - | **2** |

### TrafficType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `entra` | - | 2 | - | - | **2** |
| `microsoft365` | - | 2 | - | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

