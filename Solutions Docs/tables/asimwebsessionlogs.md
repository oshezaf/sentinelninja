# ASimWebSessionLogs

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for ASimWebSessionLogs table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Normalized |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/asimwebsessionlogs) |
| **Azure Monitor Logs Ingestion API** | [View Documentation](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)
- [Resource Types](#resource-types)

## Schema (160 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/asimwebsessionlogs)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| AdditionalEntities | dynamic | Additional entities associated with the event. |
| AdditionalFields | dynamic | Additional information, represented using key/value pairs provided by the source which do not map to ASim. |
| DstAppId | string | The ID of the destination application, as reported by the reporting device. |
| DstApplicationEntityKey | string | The entity key associated with the destination application. |
| DstAppName | string | The name of the destination application. |
| DstAppType | string | The type of the destination application. |
| DstBytes | long | The number of bytes sent from the destination to the source for the connection or session. If the event is aggregated, DstBytes is the sum over all aggregated sessions. |
| DstDeviceType | string | The type of the destination device. |
| DstDomain | string | The domain of the destination device. |
| DstDomainType | string | The type of DstDomain. |
| DstDvcId | string | The ID of the destination device. |
| DstDvcIdType | string | The type of DstDvcId. |
| DstDvcScope | string | The cloud platform scope the destination device belongs to. DvcScope maps to a subscription on Azure and to an account on AWS. |
| DstDvcScopeId | string | The cloud platform scope ID the destination device belongs to. DvcScopeId map to a subscription ID on Azure and to an account ID on AWS. |
| DstFQDN | string | The destination device hostname, including domain information when available. |
| DstGeoCity | string | The city associated with the destination IP address. |
| DstGeoCountry | string | The country associated with the destination IP address. |
| DstGeoLatitude | real | The latitude of the geographical coordinate associated with the destination IP address. |
| DstGeoLongitude | real | The longitude of the geographical coordinate associated with the destination IP address. |
| DstGeoRegion | string | The region, or state, within a country associated with the destination IP address. |
| DstHostname | string | The destination device hostname, excluding domain information. |
| DstIpAddr | string | The IP address of the connection or session destination. |
| DstMacAddr | string | The MAC address of the network interface used for the connection or session by the destination device. |
| DstNatIpAddr | string | The DstNatIpAddr represents either of: The original address of the destination device if network address translation was used or the IP address used by the intermediary device for communication with the source. |
| DstNatPortNumber | int | If reported by an intermediary NAT device, the port used by the NAT device for communication with the source. |
| DstOriginalUserType | string | The original destination user type, if provided by the source. |
| DstPackets | long | The number of packets sent from the destination to the source for the connection or session. The meaning of a packet is defined by the reporting device. If the event is aggregated, DstPackets is the sum over all aggregated sessions. |
| DstPortNumber | int | The destination IP port. |
| DstSystemEntityKey | string | The entity key associated with the destination system. |
| DstUserAdditionalIds | dynamic | Additional identifiers associated with the destination user. |
| DstUserEntityKey | string | The entity key associated with the destination user. |
| DstUserId | string | A machine-readable, alphanumeric, unique representation of the destination user. |
| DstUserIdType | string | The type of the ID stored in the DstUserId field. |
| DstUsername | string | The destination username, including domain information when available. Use the simple form only if domain information isn't available. |
| DstUsernameType | string | Specifies the type of the username stored in the DstUsername field. |
| DstUserType | string | The type of destination user. |
| Dvc | string | A unique identifier of the device on which the event occurred or which reported the event. |
| DvcAction | string | The action taken on the web session. |
| DvcDomain | string | The domain of the device reporting the event. |
| DvcDomainType | string | The type of DvcDomain. Possible values include 'Windows' and 'FQDN'. |
| DvcEntityKey | string | The entity key associated with the device. |
| DvcFQDN | string | The hostname of the device on which the event occurred or which reported the event. |
| DvcHostname | string | The hostname of the device reporting the event. |
| DvcId | string | The unique ID of the device on which the event occurred or which reported the event. |
| DvcIdType | string | The type of DvcId. |
| DvcIpAddr | string | The IP Address of the device reporting the event. |
| DvcOriginalAction | string | The original DvcAction as provided by the reporting device. |
| EventCount | int | This value is used when the source supports aggregation, and a single record may represent multiple events. |
| EventEndTime | datetime | The time in which the event ended. If the source supports aggregation and the record represents multiple events, the time that the last event was generated. If not provided by the source record, this field aliases the TimeGenerated field. |
| EventMessage | string | A general message or description. |
| EventOriginalResultDetails | string | The original result details provided by the source. This value is used to derive EventResultDetails, which should have only one of the values documented for each schema. |
| EventOriginalSeverity | string | The original severity as provided by the reporting device. This value is used to derive EventSeverity. |
| EventOriginalSubType | string | The original event subtype or ID, if provided by the source. For example, this field will be used to store the original Windows logon type. This value is used to derive EventSubType, which should have only one of the values documented for each schema. |
| EventOriginalType | string | The original event type or ID, if provided by the source. |
| EventOriginalUid | string | A unique ID of the original record, if provided by the source. |
| EventOwner | string | The owner of the event, which is usually the department or subsidiary in which it was generated. |
| EventProduct | string | The product generating the event. |
| EventProductVersion | string | The version of the product generating the event. |
| EventReportUrl | string | A URL provided in the event for a resource that provides more information about the event. |
| EventResult | string | The outcome of the event, represented by one of the following values: Success, Partial, Failure, NA (Not Applicable). The value may not be provided directly by the sources, in which case it is derived from other event fields, for example, the EventResultDetails field. |
| EventResultDetails | string | The HTTP status code. |
| EventSchemaVersion | string | The version of the schema. |
| EventSeverity | string | The severity of the event. Valid values are: Informational, Low, Medium, or High. |
| EventStartTime | datetime | The time in which the event started. If the source supports aggregation and the record represents multiple events, the time that the first event was generated. If not provided by the source record, this field aliases the TimeGenerated field. |
| EventSubType | string | Additional description of the event type, if applicable. |
| EventType | string | The operation reported by the record. |
| EventVendor | string | The vendor of the product generating the event. |
| FileContentType | string | For HTTP uploads, the content type of the uploaded file. |
| FileMD5 | string | For HTTP uploads, the MD5 hash of the uploaded file. |
| FileName | string | For HTTP uploads, the name of the uploaded file. |
| FileSHA1 | string | For HTTP uploads, the SHA1 hash of the uploaded file. |
| FileSHA256 | string | For HTTP uploads, the SHA256 hash of the uploaded file. |
| FileSHA512 | string | For HTTP uploads, the SHA512 hash of the uploaded file. |
| FileSize | int | For HTTP uploads, the size in bytes of the uploaded file. |
| HttpContentFormat | string | The content format part of the HttpContentType. |
| HttpContentType | string | The HTTP Response content type header. |
| HttpHost | string | The virtual web server the HTTP request has targeted. |
| HttpReferrer | string | The HTTP referrer header. |
| HttpRequestMethod | string | The HTTP Method. |
| HttpRequestTime | int | The amount of time, in milliseconds, it took to send the request to the server. |
| HttpRequestXff | string | The HTTP X-Forwarded-For header. |
| HttpResponseTime | int | The amount of time, in milliseconds, it took to receive a response in the server. |
| HttpUserAgent | string | The HTTP user agent header. |
| HttpVersion | string | The HTTP Request Version. |
| NetworkApplicationProtocol | string | The application layer protocol used by the connection or session. |
| NetworkBytes | long | Number of bytes sent in both directions. If both BytesReceived and BytesSent exist, BytesTotal should equal their sum. If the event is aggregated, NetworkBytes is the sum over all aggregated sessions. |
| NetworkConnectionHistory | string | TCP flags and other potential IP header information. |
| NetworkDirection | string | The direction of the connection or session. |
| NetworkDuration | int | The amount of time, in milliseconds, for the completion of the web session or connection. |
| NetworkIcmpCode | int | For an ICMP message, the ICMP message type numeric value as described in RFC 2780 for IPv4 network connections, or in RFC 4443 for IPv6 network connections. |
| NetworkIcmpType | string | For an ICMP message, the ICMP message type text representation, as described in RFC 2780 for IPv4 network connections, or in RFC 4443 for IPv6 network connections. |
| NetworkPackets | long | The number of packets sent in both directions. If both PacketsReceived and PacketsSent exist, BytesTotal should equal their sum. The meaning of a packet is defined by the reporting device. If the event is aggregated, NetworkPackets is the sum over all aggregated sessions. |
| NetworkProtocol | string | The IP protocol used by the connection or session as listed in IANA protocol assignment, which is typically TCP, UDP, or ICMP. |
| NetworkProtocolVersion | string | The version of NetworkProtocol. |
| NetworkSessionId | string | The session identifier as reported by the reporting device. |
| Rule | string | Either NetworkRuleName or NetworkRuleNumber. |
| RuleName | string | The name or ID of the rule by which DvcAction was decided upon. Example: AnyAnyDrop. |
| RuleNumber | int | The number of the rule by which DvcAction was decided upon. Example: 23. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| SrcAppId | string | The ID of the source application, as reported by the reporting device. |
| SrcApplicationEntityKey | string | The entity key associated with the source application. |
| SrcAppName | string | The name of the source application. |
| SrcAppType | string | The type of the source application. |
| SrcBytes | long | The number of bytes sent from the source to the destination for the connection or session. If the event is aggregated, SrcBytes is the sum over all aggregated sessions. |
| SrcDeviceType | string | The type of the source device. |
| SrcDomain | string | The domain of the source device. |
| SrcDomainType | string | The type of SrcDomain. |
| SrcDvcId | string | The ID of the source device. |
| SrcDvcIdType | string | The type of SrcDvcId. |
| SrcDvcScope | string | The cloud platform scope the source device belongs to. DvcScope maps to a subscription on Azure and to an account on AWS. |
| SrcDvcScopeId | string | The cloud platform scope ID the source device belongs to. DvcScopeId map to a subscription ID on Azure and to an account ID on AWS. |
| SrcFQDN | string | The source device hostname, including domain information when available. |
| SrcGeoCity | string | The city associated with the source IP address. |
| SrcGeoCountry | string | The country associated with the source IP address. |
| SrcGeoLatitude | real | The latitude of the geographical coordinate associated with the source IP address. |
| SrcGeoLongitude | real | The longitude of the geographical coordinate associated with the source IP address. |
| SrcGeoRegion | string | The region within a country associated with the source IP address. |
| SrcHostname | string | The source device hostname, excluding domain information. If no device name is available, may store the relevant IP address. |
| SrcIpAddr | string | The IP address from which the connection or session originated. |
| SrcMacAddr | string | The MAC address of the network interface from which the connection or session originated. |
| SrcNatIpAddr | string | The SrcNatIpAddr represents either of: The original address of the source device if network address translation was used or the IP address used by the intermediary device for communication with the destination. |
| SrcNatPortNumber | int | If reported by an intermediary NAT device, the port used by the NAT device for communication with the destination. |
| SrcOriginalUserType | string | The original destination user type, if provided by the by the reporting device. |
| SrcPackets | long | The number of packets sent from the source to the destination for the connection or session. The meaning of a packet is defined by the reporting device. If the event is aggregated, SrcPackets is the sum over all aggregated sessions. |
| SrcPortNumber | int | The IP port from which the connection originated. Might not be relevant for a session comprising multiple connections. |
| SrcProcessGuid | string | A generated unique identifier (GUID) of the source process. |
| SrcProcessId | string | The process ID (PID) of the source process. |
| SrcProcessName | string | The name of the source process. |
| SrcSystemEntityKey | string | The entity key associated with the source system. |
| SrcUserAdditionalIds | dynamic | Additional identifiers associated with the source user. |
| SrcUserEntityKey | string | The entity key associated with the source user. |
| SrcUserId | string | A machine-readable, alphanumeric, unique representation of the source user. |
| SrcUserIdType | string | The type of the ID stored in the SrcUserId field. |
| SrcUsername | string | The source username, including domain information when available. |
| SrcUsernameType | string | Specifies the type of the username stored in the SrcUsername field. |
| SrcUserScope | string | The scope, such as Azure AD tenant, in which SrcUserId and SrcUsername are defined. |
| SrcUserScopeId | string | The ID of the scope, such as Azure AD tenant, in which SrcUserId and SrcUsername are defined. |
| SrcUserType | string | The type of the source user. |
| TenantId | string | The Log Analytics workspace ID |
| ThreatCategory | string | The category of the threat or malware identified in the web session. |
| ThreatConfidence | int | The confidence level of the threat identified, normalized to a value between 0 and a 100. |
| ThreatField | string | The field for which a threat was identified. The value is either SrcIpAddr, DstIpAddr, Domain, or DnsResponseName. |
| ThreatFirstReportedTime | datetime | The first time the IP address or domain were identified as a threat. |
| ThreatId | string | The ID of the threat or malware identified in the web session. |
| ThreatIpAddr | string | An IP address for which a threat was identified. The field ThreatField contains the name of the field ThreatIpAddr represents. |
| ThreatIsActive | bool | True ID the threat identified is considered an active threat. |
| ThreatLastReportedTime | datetime | The last time the IP address or domain were identified as a threat. |
| ThreatName | string | The name of the threat or malware identified in the web session. |
| ThreatOriginalConfidence | string | The original confidence level of the threat identified, as reported by the reporting device. |
| ThreatOriginalRiskLevel | string | The risk level as reported by the reporting device. |
| ThreatRiskLevel | int | The risk level associated with the session. The level is a number between 0 to 100. |
| TimeGenerated | datetime | The timestamp (UTC) reflecting the time in which the event was generated. |
| Type | string | The name of the table |
| Url | string | The full HTTP request URL, including parameters. |
| UrlCategory | string | The defined grouping of a URL or the domain part of the URL. |
| UrlOriginal | string | The original value of the URL, when the URL was modified by the reporting device and both values are provided. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [ASimWebSessionLogs Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/asimwebsessionlogs)

## Solutions (6)

This table is used by the following solutions:

- [Cisco Meraki Events via REST API](../solutions/cisco-meraki-events-via-rest-api.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [SAP LogServ](../solutions/sap-logserv.md)
- [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md)

## Connectors (3)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Cisco Meraki Events (using REST API) (via Codeless Connector Framework)](../connectors/ciscomerakiconnector.md) | `EventProduct == "Meraki"`<br>`EventType == "IDS Alert"`<br>`EventVendor == "Cisco"` |
| [SAP LogServ (RISE), S/4HANA Cloud private edition](../connectors/saplogserv.md) | `EventProduct in "AzureVNet,BIND,SAP Web Dispatcher"` |
| [Synqly Integration Connector](../connectors/synqlyintegrationconnector.md) |  |

---

## Content Items Using This Table (3)

### Workbooks (1)

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Lumen-Threat-Feed-Overview](../content/lumen-defender-threat-feed-lumen-threat-feed-overview-139c887c.md) |  |

### Defender Workbooks (2)

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `Type in "microsoft.sql/servers,microsoft.sql/servers/databases"`

| Content Item |
|:-------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `Type in "microsoft.sql/servers,microsoft.sql/servers/databases"`

| Content Item |
|:-------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |

## Parsers Using This Table (1)

### ASIM Parsers (1) — Selection Criteria: `EventType in "EndpointNetworkSession,HTTPSession"`

| Parser | Schema | Product |
|:-------|:-------|:--------|
| [ASimWebSessionNative](../asim/asimwebsessionnative.md) | WebSession | Native |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.securityinsights/websessionlogs`

## Selection Criteria Summary (4 criteria, 5 total references)

References by type: 2 connectors, 2 content items, 1 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Type in "microsoft.sql/servers,microsoft.sql/servers/databases"` | - | 2 | - | - | **2** |
| `EventProduct == "Meraki"`<br>`EventType == "IDS Alert"`<br>`EventVendor == "Cisco"` | 1 | - | - | - | **1** |
| `EventProduct in "AzureVNet,BIND,SAP Web Dispatcher"` | 1 | - | - | - | **1** |
| `EventType in "EndpointNetworkSession,HTTPSession"` | - | - | 1 | - | **1** |
| **Total** | **2** | **2** | **1** | **0** | **5** |

### EventProduct / EventVendor

| EventProduct | EventVendor | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:---------|:---------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Meraki` | `Cisco` | 1 | - | - | - | **1** |
| `AzureVNet` |  | 1 | - | - | - | **1** |
| `BIND` |  | 1 | - | - | - | **1** |
| `SAP Web Dispatcher` |  | 1 | - | - | - | **1** |

### EventType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `IDS Alert` | 1 | - | - | - | **1** |
| `EndpointNetworkSession` | - | - | 1 | - | **1** |
| `HTTPSession` | - | - | 1 | - | **1** |

### Type

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `microsoft.sql/servers` | - | 2 | - | - | **2** |
| `microsoft.sql/servers/databases` | - | 2 | - | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

