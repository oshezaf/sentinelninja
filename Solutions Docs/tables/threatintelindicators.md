# ThreatIntelIndicators

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for ThreatIntelIndicators table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Internal |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/threatintelindicators) |
| **Azure Monitor Logs Ingestion API** | [View Documentation](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)
- [Resource Types](#resource-types)

## Schema (26 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/threatintelindicators)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| AdditionalFields | dynamic | The type specifc fields that Sentinel adds. Contains the TLPLevel: white, green, amber, or red. |
| AzureTenantId | string | The tenant that submitted the indicator. |
| Confidence | int | The confidence that the creator has in the correctness of their data. The value must be a number in the range of 0-100. |
| Created | datetime | The date when the indicator was created. |
| Data | dynamic | All object properties, formatted according to the STIX specification (https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.pdf). |
| Id | string | A value that uniquely identifies the indicator STIX object. This value is usable with Sentinel APIs. |
| IsActive | bool | A value that specifies if an indicator is active and valid for detections. |
| IsDeleted | bool | A value that indicates whether the data was deleted from Sentinel or not. |
| LastUpdateMethod | string | The component that last updated the indicator. |
| Modified | datetime | The date when the indicator was modified. |
| ObservableKey | string | The entire left-hand side of an equality comparison from the pattern. |
| ObservableValue | string | The entire right-hand side of an equality comparison from the pattern. |
| Pattern | string | The detection pattern for this indicator MAY be expressed as a STIX pattern. |
| Revoked | bool | A value that specifies whether the indicator was revoked. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| Tags | string | Sentinel defined tags for the indicator. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The time of indicator ingestion. |
| Type | string | The name of the table |
| ValidFrom | datetime | The time from which this indicator is considered a valid indicator of the behaviors it is related or represents. |
| ValidUntil | datetime | The time at which this indicator should no longer be considered a valid indicator of the bahviors it is related to or represents. |
| WorkspaceId | string | The workspace that submitted the indicator. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [ThreatIntelIndicators Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/threatintelindicators)

## Solutions (35)

This table is used by the following solutions:

- [CiscoMeraki](../solutions/ciscomeraki.md)
- [CofenseTriage](../solutions/cofensetriage.md)
- [CognyteLuminar](../solutions/cognyteluminar.md)
- [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md)
- [Cyble Vision](../solutions/cyble-vision.md)
- [Cyjax](../solutions/cyjax.md)
- [DNS Essentials](../solutions/dns-essentials.md)
- [DORA Compliance](../solutions/dora-compliance.md)
- [Datalake2Sentinel](../solutions/datalake2sentinel.md)
- [Datazag](../solutions/datazag.md)
- [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)
- [Elliot by Vision](../solutions/elliot-by-vision.md)
- [Feedly](../solutions/feedly.md)
- [Global Secure Access](../solutions/global-secure-access.md)
- [Google Threat Intelligence](../solutions/google-threat-intelligence.md)
- [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md)
- [HIPAA Compliance](../solutions/hipaa-compliance.md)
- [HoneyLabs](../solutions/honeylabs.md)
- [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md)
- [Infoblox](../solutions/infoblox.md)
- [JoeSandbox](../solutions/joesandbox.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [MISP2Sentinel](../solutions/misp2sentinel.md)
- [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)
- [PRODAFT USTA - IoC Threat Intelligence](../solutions/prodaft-usta-ioc-threat-intelligence.md)
- [PolySwarm](../solutions/polyswarm.md)
- [Privara Unmask](../solutions/privara-unmask.md)
- [Recorded Future](../solutions/recorded-future.md)
- [ReversingLabs](../solutions/reversinglabs.md)
- [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md)
- [Standalone Content](../solutions/standalone-content.md)
- [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [ThreatConnect](../solutions/threatconnect.md)
- [VMRay](../solutions/vmray.md)

## Connectors (22)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Cognyte Luminar Threat Intelligence](../connectors/cognyteluminar.md) |  |
| [CrowdStrike Falcon Adversary Intelligence ](../connectors/crowdstrikefalconadversaryintelligence.md) | `SourceSystem == "CrowdStrike Falcon Adversary Intelligence"` |
| [Cyble Vision IOC](../connectors/cyblevisionioc.md) | `SourceSystem == "CybleVisionIOC"` |
| [Cyjax Threat Intelligence IOC Connector](../connectors/cyjaxiocapi.md) | `SourceSystem == "Cyjax-IOCs"` |
| [Datalake2Sentinel](../connectors/datalake2sentinelconnector.md) |  |
| [DugganUSA Threat Intelligence (via TAXII)](../connectors/dugganusathreatintelligence.md) | `SourceSystem has "DugganUSA"` |
| [Feedly IoC](../connectors/feedlyccpdefinition.md) | `ObservableKey in "domain-name:value,ipv4-addr:value,url:value"`<br>`SourceSystem == "Feedly"` |
| [GreyNoise Threat Intelligence](../connectors/greynoise2sentinelapi.md) | `SourceSystem == "GreyNoise"` |
| [Infoblox Data Connector via REST API](../connectors/infobloxdataconnector.md) |  |
| [JoeSandboxThreatIntelligence](../connectors/joesandbox.md) |  |
| [Lumen Defender Threat Feed Data Connector V2](../connectors/lumenthreatfeedconnectorv2.md) | `ObservableKey in "domain-name:value,ipv4-addr:value"`<br>`SourceSystem == "Lumen"` |
| [Lumen Defender Threat Feed Data Connector V2 (using Azure Functions Flex Consumption Plan with Private Networking)](../connectors/lumenthreatfeedconnectorv2privatenetworking.md) | `ObservableKey in "domain-name:value,ipv4-addr:value"`<br>`SourceSystem == "Lumen"` |
| [MISP2Sentinel](../connectors/misp2sentinelconnector.md) | `SourceSystem == "MISP"` |
| [Microsoft Defender Threat Intelligence](../connectors/microsoftdefenderthreatintelligence.md) |  |
| [PRODAFT USTA - IoC Threat Intelligence](../connectors/prodaftustaiocuploadindicators.md) | `SourceSystem startswith "PRODAFT USTA"` |
| [PolySwarm Curated Feed](../connectors/polyswarmfeedccfdefinition.md) | `LastUpdateMethod == "PolySwarm curated feed"`<br>`SourceSystem == "PolySwarm"` |
| [PolySwarm Hunting](../connectors/polyswarmhuntingccfdefinition.md) | `LastUpdateMethod == "PolySwarm hunting"`<br>`SourceSystem == "PolySwarm"` |
| [Threat Intelligence Platforms](../connectors/threatintelligence.md) |  |
| [Threat intelligence - TAXII](../connectors/threatintelligencetaxii.md) |  |
| [Threat Intelligence Upload API (Preview)](../connectors/threatintelligenceuploadindicatorsapi.md) |  |
| [VMRayThreatIntelligence](../connectors/vmray.md) | `SourceSystem !contains "VMRay"`<br>`SourceSystem contains "VMRay"` |
| [Vision Feeds](../connectors/visionfeedsccfdefinition.md) |  |

---

## Content Items Using This Table (260)

### Analytic Rules (116)

**In solution [Cyble Vision](../solutions/cyble-vision.md):** `SourceSystem == "CybleVisionIOC"`

| Analytic Rule |
|:-------------|
| [Cyble IOC - Domain](../content/cyble-vision-cyble-ioc-domain-8c4f1e2d-3a5b-4c6d-8e7f-9a0b1c2d3e82-7a3f1dcb.md) |
| [Cyble IOC - Email](../content/cyble-vision-cyble-ioc-email-9e2b4c6d-8f1a-4b3c-a5d7-1f2a3b4c5da4-1b4a50e3.md) |
| [Cyble IOC - File Hash](../content/cyble-vision-cyble-ioc-file-hash-3f6c8a1e-2b4d-4e9f-8c7a-5b6c7d8e9fb5-fa992a81.md) |
| [Cyble IOC - IP](../content/cyble-vision-cyble-ioc-ip-5b0e2c1a-7d34-4f6e-9a1b-2c3d4e5f6a71-58e001e5.md) |
| [Cyble IOC - URL](../content/cyble-vision-cyble-ioc-url-1d7a3b9c-5e2f-4a8b-b6c4-0e1f2a3b4c93-b80d5da7.md) |

**In solution [Datazag](../solutions/datazag.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Datazag - impersonation domain resolved in DNS](../content/datazag-datazag-impersonation-domain-resolved-in-dns-8f3c1a4e-6b52-4d19-9c07-2a5e8d0f7b41-8e84ed00.md) |  |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - IP indicator matched in network sessions (ASIM)](../content/dugganusa-threat-intelligence-dugganusa-ip-indicator-matched-in-network-sessions-asim-c1372b99-168e-4c12-b120-d523bbd995ee-231b51b9.md) |  |
| [DugganUSA - daily digest of failed sign-ins from DugganUSA IP indicators](../content/dugganusa-threat-intelligence-dugganusa-daily-digest-of-failed-sign-ins-from-dugganusa-ip-indicators-d48faa29-0c46-498d-a4d8-0270ae1af1c3-25323b80.md) |  |
| [DugganUSA - domain indicator matched in DNS activity (ASIM)](../content/dugganusa-threat-intelligence-dugganusa-domain-indicator-matched-in-dns-activity-asim-9a82ac5f-d039-4ece-ad02-be2b2376123f-0e34de4f.md) |  |
| [DugganUSA - working credential used from a DugganUSA IP indicator](../content/dugganusa-threat-intelligence-dugganusa-working-credential-used-from-a-dugganusa-ip-indicator-6e914b6e-74f2-4589-ab52-44c06b13eb51-77ea5e27.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Vision - DNS resolution of flagged domain (ASIM DNS)](../content/elliot-by-vision-vision-dns-resolution-of-flagged-domain-asim-dns-57b8111f-0f79-4c3f-b43d-df647336b036-dcce7ad2.md) |  |
| [Vision - network contact with flagged infrastructure (ASIM Network Session)](../content/elliot-by-vision-vision-network-contact-with-flagged-infrastructure-asim-network-session-3e74924a-c54c-4128-8f61-d59acfaf7a79-9478b0af.md) |  |
| [Vision - sign-in from flagged infrastructure (Entra ID)](../content/elliot-by-vision-vision-sign-in-from-flagged-infrastructure-entra-id-7a0bc7b1-5e64-4594-bde2-aafa4df4d807-cbeeb12c.md) |  |

**In solution [Global Secure Access](../solutions/global-secure-access.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [GSA - TI Domain Entity](../content/global-secure-access-gsa-ti-domain-entity-4ef07345-5d89-4f5b-9c64-a180d81a6176-c4743d20.md) |  |
| [GSA - TI IP Entity](../content/global-secure-access-gsa-ti-ip-entity-3ebd25b1-6f54-49f9-b5a5-0246357ce4ca-9601350c.md) |  |
| [GSA - TI URL Entity](../content/global-secure-access-gsa-ti-url-entity-347c6cb3-33d2-4753-b7f6-eab946a8cd51-ab57a79a.md) |  |

**In solution [Google Threat Intelligence](../solutions/google-threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Google Threat Intelligence - Threat Hunting Domain](../content/google-threat-intelligence-google-threat-intelligence-threat-hunting-domain-d9e1646c-dc17-4150-ac85-581f5c9cb41f-473cd3b4.md) | `ObservableKey == "domain-name:value"`<br>`SourceSystem == "Google Threat Intelligence"` |
| [Google Threat Intelligence - Threat Hunting Hash](../content/google-threat-intelligence-google-threat-intelligence-threat-hunting-hash-8f9cd0e5-b4ab-4821-95e2-1082fcd784c7-681b75ff.md) | `ObservableKey contains "file:hashes"`<br>`SourceSystem == "Google Threat Intelligence"` |
| [Google Threat Intelligence - Threat Hunting IP](../content/google-threat-intelligence-google-threat-intelligence-threat-hunting-ip-7edb2abb-7ef7-4685-92eb-a628703ccf9f-694732dc.md) | `ObservableKey == "ipv4-addr:value"`<br>`SourceSystem == "Google Threat Intelligence"` |
| [Google Threat Intelligence - Threat Hunting Url](../content/google-threat-intelligence-google-threat-intelligence-threat-hunting-url-89290690-54c4-4196-91c5-d32b1df5d873-c5fc6b01.md) | `ObservableKey == "url:value"`<br>`SourceSystem == "Google Threat Intelligence"` |

**In solution [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [GreyNoise TI Map IP Entity to CommonSecurityLog](../content/greynoisethreatintelligence-greynoise-ti-map-ip-entity-to-commonsecuritylog-e50657d7-8bca-43ff-a647-d407fae440d6-31126886.md) |  |
| [GreyNoise TI Map IP Entity to DnsEvents](../content/greynoisethreatintelligence-greynoise-ti-map-ip-entity-to-dnsevents-ddf47b6f-870c-5712-a296-1383acb13c82-ac046e7e.md) |  |
| [GreyNoise TI Map IP Entity to SigninLogs](../content/greynoisethreatintelligence-greynoise-ti-map-ip-entity-to-signinlogs-f6c76cc9-218c-5b76-9b82-8607f09ea1b4-318921fb.md) |  |
| [GreyNoise TI map IP entity to Network Session Events (ASIM Network Session schema)](../content/greynoisethreatintelligence-greynoise-ti-map-ip-entity-to-network-session-events-asim-network-session-sc-536e8e5c-ce0e-575e-bcc9-aba8e7bf9316-294d0914.md) |  |
| [GreyNoise TI map IP entity to OfficeActivity](../content/greynoisethreatintelligence-greynoise-ti-map-ip-entity-to-officeactivity-c51628fe-999c-5150-9fd7-660fc4f58ed2-a0b3d699.md) |  |

**In solution [HoneyLabs](../solutions/honeylabs.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [HoneyLabs TI Map IP Entity to CommonSecurityLog](../content/honeylabs-honeylabs-ti-map-ip-entity-to-commonsecuritylog-c7061f05-d0ed-40e1-862e-bc52e454e3a1-fbc903ca.md) |  |
| [HoneyLabs TI Map IP Entity to Network Session (ASIM)](../content/honeylabs-honeylabs-ti-map-ip-entity-to-network-session-asim-5d3a1c77-2b40-4e6c-9f2d-71c0a8e4b912-19be299e.md) |  |
| [HoneyLabs TI Map IP Entity to SigninLogs](../content/honeylabs-honeylabs-ti-map-ip-entity-to-signinlogs-a573396f-06ed-4139-bccc-e0f88a2cf625-0baeb445.md) |  |
| [HoneyLabs TI Map URL Entity to CommonSecurityLog](../content/honeylabs-honeylabs-ti-map-url-entity-to-commonsecuritylog-afe2a5ff-f4fe-4dee-8b6b-fd28d29d6738-cbc43643.md) |  |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Lumen TI IPAddress in CommonSecurityLog](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-commonsecuritylog-bc8a262a-5db3-4ac1-8757-519ed36ed929-6c2a7f14.md) |  |
| [Lumen TI IPAddress in DeviceEvents](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-deviceevents-fa566691-42a2-4136-6a8b-ffa3ea510000-675847d2.md) |  |
| [Lumen TI IPAddress in IdentityLogonEvents](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-identitylogonevents-a7cd18cd-1503-47ec-8dca-65d750540637-db253b1e.md) |  |
| [Lumen TI IPAddress in OfficeActivity](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-officeactivity-0e96c419-68eb-4235-947e-7e86e136cda0-3117094c.md) |  |
| [Lumen TI IPAddress in SecurityEvents](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-securityevents-140a2cb5-4b4a-485c-aab3-2415c24d37e6-27374577.md) |  |
| [Lumen TI IPAddress in SigninLogs](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-signinlogs-1425aea5-a9e5-4288-886e-934b90664a91-470061c8.md) |  |
| [Lumen TI IPAddress in WindowsEvents](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-windowsevents-4776281c-6c49-46ac-8444-4dd8ba2f4565-915cc28f.md) |  |
| [Lumen TI domain in DnsEvents](../content/lumen-defender-threat-feed-lumen-ti-domain-in-dnsevents-29bf5bcd-6795-4c79-a91f-aaef5a618bab-3483c267.md) |  |

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Malanta - DNS query for an active Malanta domain](../content/malanta-pre-attack-intelligence-&-prevention-malanta-dns-query-for-an-active-malanta-domain-ff85acda-55d9-4b5f-a186-f43a70ff5cb1-1e77ef07.md) |  |
| [Malanta - Defender for Endpoint connection with Malanta infrastructure](../content/malanta-pre-attack-intelligence-&-prevention-malanta-defender-for-endpoint-connection-with-malanta-infra-556c4803-bb3a-4ef0-80ea-753a8b396c69-7098ec13.md) |  |
| [Malanta - Email containing a Malanta domain or URL](../content/malanta-pre-attack-intelligence-&-prevention-malanta-email-containing-a-malanta-domain-or-url-ee3cada7-7594-4a1b-b740-ee67411fa5f6-146df908.md) |  |
| [Malanta - IoPA contact not blocked within 24 hours](../content/malanta-pre-attack-intelligence-&-prevention-malanta-iopa-contact-not-blocked-within-24-hours-0f74d49b-3623-4aec-958d-21792b341bb9-43a83ae2.md) |  |
| [Malanta - Network or web session with Malanta infrastructure](../content/malanta-pre-attack-intelligence-&-prevention-malanta-network-or-web-session-with-malanta-infrastructure-32db11bc-032e-460d-87ea-d190eb5c9a29-68539eae.md) |  |
| [Malanta - Several domains of one Malanta cluster contacted](../content/malanta-pre-attack-intelligence-&-prevention-malanta-several-domains-of-one-malanta-cluster-contacted-7c3e9b52-4d1a-4f6e-9a28-5b0d3c8e1f47-756be9c8.md) |  |
| [Malanta - Sign-in from a Malanta-flagged IP address](../content/malanta-pre-attack-intelligence-&-prevention-malanta-sign-in-from-a-malanta-flagged-ip-address-3e4df7e6-6dad-4f05-8dc6-02afacad13d6-c345f11c.md) |  |
| [Malanta - TAXII connector stopped receiving Malanta data](../content/malanta-pre-attack-intelligence-&-prevention-malanta-taxii-connector-stopped-receiving-malanta-data-f6a480ad-4ace-4f47-98c5-348a1efe229d-67a1ed37.md) |  |

**In solution [PRODAFT USTA - IoC Threat Intelligence](../solutions/prodaft-usta-ioc-threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [PRODAFT USTA - TI map Domain to DnsEvents](../content/prodaft-usta-ioc-threat-intelligence-prodaft-usta-ti-map-domain-to-dnsevents-c6f85aff-4ef0-4fde-b90e-e0ba1a9c3df6-268dc5e6.md) |  |
| [PRODAFT USTA - TI map File Hash to CommonSecurityLog](../content/prodaft-usta-ioc-threat-intelligence-prodaft-usta-ti-map-file-hash-to-commonsecuritylog-9c2cef4e-c3a3-4be9-8923-a2f820d4face-8e66187e.md) |  |
| [PRODAFT USTA - TI map URL to Syslog](../content/prodaft-usta-ioc-threat-intelligence-prodaft-usta-ti-map-url-to-syslog-99ae4d06-d352-4926-a1d7-9c28e25b1313-5b2b22cc.md) |  |

**In solution [PolySwarm](../solutions/polyswarm.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [PolySwarm high-confidence hunt hit](../content/polyswarm-polyswarm-high-confidence-hunt-hit-f7db5b10-5bcb-42ce-a9b6-864887de3e7a-97235354.md) | `ObservableKey has "file:hashes"`<br>`SourceSystem == "PolySwarm"` |
| [PolySwarm malicious file observed](../content/polyswarm-polyswarm-malicious-file-observed-8c1ad849-0d24-429f-9b6e-aeb1baa2b470-197a39f1.md) |  |

**In solution [Recorded Future](../solutions/recorded-future.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [RecordedFuture Threat Hunting Domain All Actors](../content/recorded-future-recordedfuture-threat-hunting-domain-all-actors-acbf7ef6-f964-44c3-9031-7834ec68175f-9002c0d5.md) | `ObservableKey == "domain-name:value"` |
| [RecordedFuture Threat Hunting Hash All Actors](../content/recorded-future-recordedfuture-threat-hunting-hash-all-actors-6db6a8e6-2959-440b-ba57-a505875fcb37-f0b99a01.md) |  |
| [RecordedFuture Threat Hunting IP All Actors](../content/recorded-future-recordedfuture-threat-hunting-ip-all-actors-e31bc14e-2b4c-42a4-af34-5bfd7d768aea-57f811e9.md) | `ObservableKey == "ipv4-addr:value"` |
| [RecordedFuture Threat Hunting Url All Actors](../content/recorded-future-recordedfuture-threat-hunting-url-all-actors-3f6f0d1a-f2f9-4e01-881a-c55a4a71905b-8b23fa82.md) | `ObservableKey == "url:value"` |

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TAJ APPS Android C2 Feed - Android malware APK seen on a device or in an email attachment](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-android-malware-apk-seen-on-a-device-or-in-an-email-at-a8060d02-c089-4b26-93f0-e998279af9b3-6517e898.md) |  |
| [TAJ APPS Android C2 Feed - Contact with an Android malware C2 from the feed table (ASIM, fallback)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contact-with-an-android-malware-c2-from-the-feed-table-490933e4-17ed-4854-86b9-4f0920b618b0-31b7ef0b.md) |  |
| [TAJ APPS Android C2 Feed - DNS query for an Android malware C2 domain (ASIM DNS)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-dns-query-for-an-android-malware-c2-domain-asim-dns-4a8e21b6-0062-464f-8b69-fd464ba6f503-b782180f.md) |  |
| [TAJ APPS Android C2 Feed - Device connected to an Android malware C2 (Microsoft Defender for Endpoint)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-device-connected-to-an-android-malware-c2-microsoft-de-211c9f0e-9d81-4817-8476-8864577804c9-c38e875d.md) |  |
| [TAJ APPS Android C2 Feed - Email with a link to an Android malware delivery site](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-email-with-a-link-to-an-android-malware-delivery-site-37256e88-625b-4633-9d71-d1e6e87adae3-07f9adab.md) |  |
| [TAJ APPS Android C2 Feed - Firewall or proxy traffic to an Android malware C2 (CommonSecurityLog)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-firewall-or-proxy-traffic-to-an-android-malware-c2-com-082a0271-c18a-44da-96ee-73a74308007a-fafa0cdb.md) |  |
| [TAJ APPS Android C2 Feed - Network connection to an Android malware C2 IP address (ASIM Network Session)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-network-connection-to-an-android-malware-c2-ip-address-879be53c-3527-4d27-bb80-4d2cc73bc2a7-6dbf550b.md) |  |
| [TAJ APPS Android C2 Feed - New Android malware delivery site impersonating your brand (watchlist)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-new-android-malware-delivery-site-impersonating-your-b-b19199bf-f8d3-477b-9fd0-37938d54d69e-b4c95393.md) |  |
| [TAJ APPS Android C2 Feed - User or device reached an Android malware delivery site](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-user-or-device-reached-an-android-malware-delivery-sit-3923ef28-a329-4d8c-bec0-17229cc21a3d-921c3b02.md) |  |
| [TAJ APPS Android C2 Feed - Web request to an Android malware C2 URL or domain (ASIM Web Session)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-web-request-to-an-android-malware-c2-url-or-domain-asi-5385c772-79d7-49b0-be86-2f94d50c55af-18877690.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Domain Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-devicenetworkevents-1546f3b3-de8a-4e62-bfea-815422154981-be5129ac.md) |  |
| [TI Map Domain entity to Cloud App Events](../content/threat-intelligence-new-ti-map-domain-entity-to-cloud-app-events-a7d2b1e4-dd9c-40fd-9651-1a136eb8f0df-4cdc56ef.md) |  |
| [TI Map Domain entity to Dns Events (ASIM DNS Schema)](../content/threat-intelligence-new-ti-map-domain-entity-to-dns-events-asim-dns-schema-7c1ea2e6-6210-412c-92e4-180803a741b4-8efee2a8.md) |  |
| [TI Map Domain entity to DnsEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-dnsevents-03a8e294-3fc7-4d65-9da2-cff91fb5b6dc-287993a9.md) |  |
| [TI Map Domain entity to EmailEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-emailevents-bc3bb047-70b8-4a4b-ac21-e3b1172881a4-0357aaee.md) |  |
| [TI Map Domain entity to EmailUrlInfo](../content/threat-intelligence-new-ti-map-domain-entity-to-emailurlinfo-b56e2290-c65b-45a5-9636-3651e85bbe5d-5336dd53.md) |  |
| [TI Map Domain entity to PaloAlto](../content/threat-intelligence-new-ti-map-domain-entity-to-paloalto-418192ba-01b8-4be8-89b7-5b5396a9d062-45633683.md) |  |
| [TI Map Domain entity to PaloAlto CommonSecurityLog](../content/threat-intelligence-new-ti-map-domain-entity-to-paloalto-commonsecuritylog-094a4e6e-1a0d-4d49-9d64-cfc3b01a0be1-f0e25fbf.md) |  |
| [TI Map Domain entity to SecurityAlert](../content/threat-intelligence-new-ti-map-domain-entity-to-securityalert-df88b403-1cb9-49ea-a43d-b6613051cf7f-3e490430.md) |  |
| [TI Map Domain entity to Syslog](../content/threat-intelligence-new-ti-map-domain-entity-to-syslog-cd19434e-10f2-4e2f-b3c1-ce6f08ac5357-130e8485.md) |  |
| [TI Map Domain entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-domain-entity-to-web-session-events-asim-web-session-schema-afa4cb9e-6fec-4742-a17f-f494b54c01e7-274bce29.md) |  |
| [TI Map Email entity to AzureActivity](../content/threat-intelligence-new-ti-map-email-entity-to-azureactivity-a9a4d1ee-0f52-4a1f-8def-a2fb4462104c-eea41d96.md) |  |
| [TI Map Email entity to Cloud App Events](../content/threat-intelligence-new-ti-map-email-entity-to-cloud-app-events-0385e99c-ae45-45f4-aecf-00104485cd6b-b1b7b44f.md) |  |
| [TI Map Email entity to EmailEvents](../content/threat-intelligence-new-ti-map-email-entity-to-emailevents-18b61c3f-55fa-4eb9-8721-72dabd1eb3cb-40d28216.md) |  |
| [TI Map Email entity to OfficeActivity](../content/threat-intelligence-new-ti-map-email-entity-to-officeactivity-795d43a3-6edc-4c99-971f-00d05841e5ac-60dcc528.md) |  |
| [TI Map Email entity to PaloAlto CommonSecurityLog](../content/threat-intelligence-new-ti-map-email-entity-to-paloalto-commonsecuritylog-17fe80fe-072f-44d4-b62c-97a5bce56a64-6e2f6a24.md) |  |
| [TI Map Email entity to SecurityAlert](../content/threat-intelligence-new-ti-map-email-entity-to-securityalert-4b451ade-ed28-48e2-8fe7-60ae83ab2fa5-64339c70.md) |  |
| [TI Map Email entity to SecurityEvent](../content/threat-intelligence-new-ti-map-email-entity-to-securityevent-0a59051d-aed4-4fb6-bf84-bc80534482b2-92d02723.md) |  |
| [TI Map Email entity to SigninLogs](../content/threat-intelligence-new-ti-map-email-entity-to-signinlogs-4b5a7f32-899d-4d22-8de2-0ec90b911a72-493f3f65.md) |  |
| [TI Map File Hash to CommonSecurityLog Event](../content/threat-intelligence-new-ti-map-file-hash-to-commonsecuritylog-event-432996e9-8a93-4407-985f-13707b318a0b-2bab40d1.md) |  |
| [TI Map File Hash to DeviceFileEvents Event](../content/threat-intelligence-new-ti-map-file-hash-to-devicefileevents-event-d6f04915-4471-4cb3-b163-a8b72997cf72-cf66ebca.md) |  |
| [TI Map File Hash to Security Event](../content/threat-intelligence-new-ti-map-file-hash-to-security-event-9f7dc779-1e51-4925-ae4a-db1db933077f-5a340913.md) |  |
| [TI Map IP Entity to Azure SQL Security Audit Events](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-sql-security-audit-events-239d987e-ee1b-4c49-b146-e88d682930a4-fb7a1cf3.md) |  |
| [TI Map IP Entity to AzureActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-azureactivity-7a0c9989-1618-4126-9290-fb77b976d181-f4b651f6.md) |  |
| [TI Map IP Entity to CommonSecurityLog](../content/threat-intelligence-new-ti-map-ip-entity-to-commonsecuritylog-cdd1933b-ef94-48a4-b94a-18d45b902751-8a8093d3.md) |  |
| [TI Map IP Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-ip-entity-to-devicenetworkevents-2474343c-9135-42ec-9c40-a1bace43da5c-3e3eda3e.md) |  |
| [TI Map IP Entity to DnsEvents](../content/threat-intelligence-new-ti-map-ip-entity-to-dnsevents-6418fd33-92f2-407b-bd61-91c0d4bbcb8a-5cae9331.md) |  |
| [TI Map IP Entity to Duo Security](../content/threat-intelligence-new-ti-map-ip-entity-to-duo-security-4988c238-a118-442c-80bd-6c689a1b2e97-43e39fdc.md) |  |
| [TI Map IP Entity to SigninLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-signinlogs-edfc9d8a-6fb3-49e2-80c9-fea15d941799-78ede5a3.md) |  |
| [TI Map IP Entity to VMConnection](../content/threat-intelligence-new-ti-map-ip-entity-to-vmconnection-aed70d71-adb2-4f73-becd-02150b13950b-4964d0d5.md) |  |
| [TI Map IP Entity to W3CIISLog](../content/threat-intelligence-new-ti-map-ip-entity-to-w3ciislog-888c4736-e604-48eb-b2c7-3462356d9510-ad1df7ff.md) |  |
| [TI Map IP entity to AWSCloudTrail](../content/threat-intelligence-new-ti-map-ip-entity-to-awscloudtrail-69f55be4-1b13-42d0-b975-a1e59c996dd2-11aee680.md) |  |
| [TI Map IP entity to AppServiceHTTPLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-appservicehttplogs-206277b1-9a2c-4c62-9ee8-a4c888810d3c-5cfb258e.md) |  |
| [TI Map IP entity to Azure Key Vault logs](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-key-vault-logs-7c8051a7-3d29-4c0d-a340-893423f7b0a5-07189841.md) |  |
| [TI Map IP entity to AzureFirewall](../content/threat-intelligence-new-ti-map-ip-entity-to-azurefirewall-4992d2f3-d6c0-4271-adac-b23532ba4492-70beb1df.md) |  |
| [TI Map IP entity to AzureNetworkAnalytics_CL (NSG Flow Logs)](../content/threat-intelligence-new-ti-map-ip-entity-to-azurenetworkanalytics-cl-nsg-flow-logs-929160b7-4449-4307-a3f9-bb742d1b8f01-05442c9a.md) |  |
| [TI Map IP entity to Cloud App Events](../content/threat-intelligence-new-ti-map-ip-entity-to-cloud-app-events-16a45aee-5e39-4d1b-b508-40f847c99353-3c95cde8.md) |  |
| [TI Map IP entity to DNS Events (ASIM DNS schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-dns-events-asim-dns-schema-b306fba8-1a28-449f-aa24-30362e16d4f5-29196824.md) |  |
| [TI Map IP entity to GitHub_CL](../content/threat-intelligence-new-ti-map-ip-entity-to-github-cl-43d6c173-64c8-4416-b32e-636a9f318d15-783039ce.md) |  |
| [TI Map IP entity to Network Session Events (ASIM Network Session schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-network-session-events-asim-network-session-schema-54f4ceb4-fd83-4633-b5b0-c0de9feb8890-ffa2fa5f.md) |  |
| [TI Map IP entity to OfficeActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-officeactivity-f50280e5-5eb1-4e95-99fd-9d584a987bdd-172c25fa.md) |  |
| [TI Map IP entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-web-session-events-asim-web-session-schema-0548be6c-135e-4eb6-b9ff-14a09df62c77-861f2e00.md) |  |
| [TI Map IP entity to Workday(ASimAuditEventLogs)](../content/threat-intelligence-new-ti-map-ip-entity-to-workday-asimauditeventlogs-92e8e945-6e99-4e4b-bef8-468b4c19fc3a-b0388bf0.md) |  |
| [TI Map URL Entity to AuditLogs](../content/threat-intelligence-new-ti-map-url-entity-to-auditlogs-9991c277-e0a1-4079-8c40-fbfca2705615-eddd0de5.md) |  |
| [TI Map URL Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-url-entity-to-devicenetworkevents-4f0356b2-d344-4c19-9375-31b9575d80cb-edd30654.md) |  |
| [TI Map URL Entity to EmailUrlInfo](../content/threat-intelligence-new-ti-map-url-entity-to-emailurlinfo-9e32e545-e60c-47de-9941-f9ca1ada0a42-4894c77c.md) |  |
| [TI Map URL Entity to PaloAlto Data](../content/threat-intelligence-new-ti-map-url-entity-to-paloalto-data-32b437c4-dddb-45b3-9aae-5188e80624b0-bf06198a.md) |  |
| [TI Map URL Entity to SecurityAlert Data](../content/threat-intelligence-new-ti-map-url-entity-to-securityalert-data-3b6bdb38-93c5-452f-ab3a-97a3d1320d16-46a3b027.md) |  |
| [TI Map URL Entity to Syslog Data](../content/threat-intelligence-new-ti-map-url-entity-to-syslog-data-4de24a28-dcd0-4a0d-bf14-96d8483dc05a-607492d9.md) |  |
| [TI Map URL Entity to UrlClickEvents](../content/threat-intelligence-new-ti-map-url-entity-to-urlclickevents-ad4fa1f2-2189-459c-9458-f77d2039d2f5-105aa351.md) |  |
| [TI Map URL entity to Cloud App Events](../content/threat-intelligence-new-ti-map-url-entity-to-cloud-app-events-526df43b-f514-477c-af7a-c8d3586457fb-d0a8ae7b.md) |  |
| [TI Map URL entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-url-entity-to-web-session-events-asim-web-session-schema-3b4a8c72-5a2e-4f1e-b61a-9d8b2a6d7a21-aba81a50.md) |  |

### Defender Custom Detections (55)

**In solution [Global Secure Access](../solutions/global-secure-access.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [GSA - TI Domain Entity](../content/global-secure-access-gsa-ti-domain-entity-xdr-4ef07345-5d89-4f5b-9c64-a180d81a6176-3984c7a4.md) |  |
| [GSA - TI IP Entity](../content/global-secure-access-gsa-ti-ip-entity-xdr-3ebd25b1-6f54-49f9-b5a5-0246357ce4ca-9c5936d3.md) |  |
| [GSA - TI URL Entity](../content/global-secure-access-gsa-ti-url-entity-xdr-347c6cb3-33d2-4753-b7f6-eab946a8cd51-a006f269.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Domain Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-devicenetworkevents-xdr-1546f3b3-de8a-4e62-bfea-815422154981-d8223856.md) |  |
| [TI Map Domain entity to Cloud App Events](../content/threat-intelligence-new-ti-map-domain-entity-to-cloud-app-events-xdr-a7d2b1e4-dd9c-40fd-9651-1a136eb8f0df-509818ac.md) |  |
| [TI Map Domain entity to Dns Events (ASIM DNS Schema)](../content/threat-intelligence-new-ti-map-domain-entity-to-dns-events-asim-dns-schema-xdr-7c1ea2e6-6210-412c-92e4-180803a741b4-6987c584.md) |  |
| [TI Map Domain entity to DnsEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-dnsevents-xdr-03a8e294-3fc7-4d65-9da2-cff91fb5b6dc-7126d9ab.md) |  |
| [TI Map Domain entity to EmailEvents](../content/threat-intelligence-new-ti-map-domain-entity-to-emailevents-xdr-bc3bb047-70b8-4a4b-ac21-e3b1172881a4-1fc29667.md) |  |
| [TI Map Domain entity to EmailUrlInfo](../content/threat-intelligence-new-ti-map-domain-entity-to-emailurlinfo-xdr-b56e2290-c65b-45a5-9636-3651e85bbe5d-f7fc7397.md) |  |
| [TI Map Domain entity to PaloAlto](../content/threat-intelligence-new-ti-map-domain-entity-to-paloalto-xdr-418192ba-01b8-4be8-89b7-5b5396a9d062-e64aaa50.md) |  |
| [TI Map Domain entity to PaloAlto CommonSecurityLog](../content/threat-intelligence-new-ti-map-domain-entity-to-paloalto-commonsecuritylog-xdr-094a4e6e-1a0d-4d49-9d64-cfc3b01a0be1-923ed826.md) |  |
| [TI Map Domain entity to SecurityAlert](../content/threat-intelligence-new-ti-map-domain-entity-to-securityalert-xdr-df88b403-1cb9-49ea-a43d-b6613051cf7f-947cbe4e.md) |  |
| [TI Map Domain entity to Syslog](../content/threat-intelligence-new-ti-map-domain-entity-to-syslog-xdr-cd19434e-10f2-4e2f-b3c1-ce6f08ac5357-7801c9d5.md) |  |
| [TI Map Domain entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-domain-entity-to-web-session-events-asim-web-session-schema-xdr-afa4cb9e-6fec-4742-a17f-f494b54c01e7-5da1df54.md) |  |
| [TI Map Email entity to AzureActivity](../content/threat-intelligence-new-ti-map-email-entity-to-azureactivity-xdr-a9a4d1ee-0f52-4a1f-8def-a2fb4462104c-9b656765.md) |  |
| [TI Map Email entity to Cloud App Events](../content/threat-intelligence-new-ti-map-email-entity-to-cloud-app-events-xdr-0385e99c-ae45-45f4-aecf-00104485cd6b-c0242f5f.md) |  |
| [TI Map Email entity to EmailEvents](../content/threat-intelligence-new-ti-map-email-entity-to-emailevents-xdr-18b61c3f-55fa-4eb9-8721-72dabd1eb3cb-d97d9116.md) |  |
| [TI Map Email entity to OfficeActivity](../content/threat-intelligence-new-ti-map-email-entity-to-officeactivity-xdr-795d43a3-6edc-4c99-971f-00d05841e5ac-0adf4c22.md) |  |
| [TI Map Email entity to PaloAlto CommonSecurityLog](../content/threat-intelligence-new-ti-map-email-entity-to-paloalto-commonsecuritylog-xdr-17fe80fe-072f-44d4-b62c-97a5bce56a64-d05c3e23.md) |  |
| [TI Map Email entity to SecurityAlert](../content/threat-intelligence-new-ti-map-email-entity-to-securityalert-xdr-4b451ade-ed28-48e2-8fe7-60ae83ab2fa5-4fa28206.md) |  |
| [TI Map Email entity to SecurityEvent](../content/threat-intelligence-new-ti-map-email-entity-to-securityevent-xdr-0a59051d-aed4-4fb6-bf84-bc80534482b2-805460d6.md) |  |
| [TI Map Email entity to SigninLogs](../content/threat-intelligence-new-ti-map-email-entity-to-signinlogs-xdr-4b5a7f32-899d-4d22-8de2-0ec90b911a72-7ff2d8a3.md) |  |
| [TI Map File Hash to CommonSecurityLog Event](../content/threat-intelligence-new-ti-map-file-hash-to-commonsecuritylog-event-xdr-432996e9-8a93-4407-985f-13707b318a0b-b8b5475e.md) |  |
| [TI Map File Hash to DeviceFileEvents Event](../content/threat-intelligence-new-ti-map-file-hash-to-devicefileevents-event-xdr-d6f04915-4471-4cb3-b163-a8b72997cf72-77a66590.md) |  |
| [TI Map File Hash to Security Event](../content/threat-intelligence-new-ti-map-file-hash-to-security-event-xdr-9f7dc779-1e51-4925-ae4a-db1db933077f-909acb2e.md) |  |
| [TI Map IP Entity to Azure SQL Security Audit Events](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-sql-security-audit-events-xdr-239d987e-ee1b-4c49-b146-e88d682930a4-9dc658bc.md) |  |
| [TI Map IP Entity to AzureActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-azureactivity-xdr-7a0c9989-1618-4126-9290-fb77b976d181-16b1e8a9.md) |  |
| [TI Map IP Entity to CommonSecurityLog](../content/threat-intelligence-new-ti-map-ip-entity-to-commonsecuritylog-xdr-cdd1933b-ef94-48a4-b94a-18d45b902751-4bbef595.md) |  |
| [TI Map IP Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-ip-entity-to-devicenetworkevents-xdr-2474343c-9135-42ec-9c40-a1bace43da5c-bc26289e.md) |  |
| [TI Map IP Entity to DnsEvents](../content/threat-intelligence-new-ti-map-ip-entity-to-dnsevents-xdr-6418fd33-92f2-407b-bd61-91c0d4bbcb8a-f8fc7a6e.md) |  |
| [TI Map IP Entity to Duo Security](../content/threat-intelligence-new-ti-map-ip-entity-to-duo-security-xdr-4988c238-a118-442c-80bd-6c689a1b2e97-39f02a96.md) |  |
| [TI Map IP Entity to SigninLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-signinlogs-xdr-edfc9d8a-6fb3-49e2-80c9-fea15d941799-a44ccec5.md) |  |
| [TI Map IP Entity to VMConnection](../content/threat-intelligence-new-ti-map-ip-entity-to-vmconnection-xdr-aed70d71-adb2-4f73-becd-02150b13950b-04f47400.md) |  |
| [TI Map IP Entity to W3CIISLog](../content/threat-intelligence-new-ti-map-ip-entity-to-w3ciislog-xdr-888c4736-e604-48eb-b2c7-3462356d9510-02861d8e.md) |  |
| [TI Map IP entity to AWSCloudTrail](../content/threat-intelligence-new-ti-map-ip-entity-to-awscloudtrail-xdr-69f55be4-1b13-42d0-b975-a1e59c996dd2-09f5e693.md) |  |
| [TI Map IP entity to AppServiceHTTPLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-appservicehttplogs-xdr-206277b1-9a2c-4c62-9ee8-a4c888810d3c-cc518996.md) |  |
| [TI Map IP entity to Azure Key Vault logs](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-key-vault-logs-xdr-7c8051a7-3d29-4c0d-a340-893423f7b0a5-6c37c983.md) |  |
| [TI Map IP entity to AzureFirewall](../content/threat-intelligence-new-ti-map-ip-entity-to-azurefirewall-xdr-4992d2f3-d6c0-4271-adac-b23532ba4492-c8ac32fc.md) |  |
| [TI Map IP entity to AzureNetworkAnalytics_CL (NSG Flow Logs)](../content/threat-intelligence-new-ti-map-ip-entity-to-azurenetworkanalytics-cl-nsg-flow-logs-xdr-929160b7-4449-4307-a3f9-bb742d1b8f01-d40134dd.md) |  |
| [TI Map IP entity to Cloud App Events](../content/threat-intelligence-new-ti-map-ip-entity-to-cloud-app-events-xdr-16a45aee-5e39-4d1b-b508-40f847c99353-dc1d436b.md) |  |
| [TI Map IP entity to DNS Events (ASIM DNS schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-dns-events-asim-dns-schema-xdr-b306fba8-1a28-449f-aa24-30362e16d4f5-673d81a4.md) |  |
| [TI Map IP entity to GitHub_CL](../content/threat-intelligence-new-ti-map-ip-entity-to-github-cl-xdr-43d6c173-64c8-4416-b32e-636a9f318d15-9d443aca.md) |  |
| [TI Map IP entity to Network Session Events (ASIM Network Session schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-network-session-events-asim-network-session-schema-xdr-54f4ceb4-fd83-4633-b5b0-c0de9feb8890-6f2e4aa8.md) |  |
| [TI Map IP entity to OfficeActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-officeactivity-xdr-f50280e5-5eb1-4e95-99fd-9d584a987bdd-10eb7ada.md) |  |
| [TI Map IP entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-ip-entity-to-web-session-events-asim-web-session-schema-xdr-0548be6c-135e-4eb6-b9ff-14a09df62c77-099772f9.md) |  |
| [TI Map IP entity to Workday(ASimAuditEventLogs)](../content/threat-intelligence-new-ti-map-ip-entity-to-workday-asimauditeventlogs-xdr-92e8e945-6e99-4e4b-bef8-468b4c19fc3a-a873d877.md) |  |
| [TI Map URL Entity to AuditLogs](../content/threat-intelligence-new-ti-map-url-entity-to-auditlogs-xdr-9991c277-e0a1-4079-8c40-fbfca2705615-85157a07.md) |  |
| [TI Map URL Entity to DeviceNetworkEvents](../content/threat-intelligence-new-ti-map-url-entity-to-devicenetworkevents-xdr-4f0356b2-d344-4c19-9375-31b9575d80cb-3851f63a.md) |  |
| [TI Map URL Entity to EmailUrlInfo](../content/threat-intelligence-new-ti-map-url-entity-to-emailurlinfo-xdr-9e32e545-e60c-47de-9941-f9ca1ada0a42-e92a84b3.md) |  |
| [TI Map URL Entity to PaloAlto Data](../content/threat-intelligence-new-ti-map-url-entity-to-paloalto-data-xdr-32b437c4-dddb-45b3-9aae-5188e80624b0-9a75443e.md) |  |
| [TI Map URL Entity to SecurityAlert Data](../content/threat-intelligence-new-ti-map-url-entity-to-securityalert-data-xdr-3b6bdb38-93c5-452f-ab3a-97a3d1320d16-34bc687e.md) |  |
| [TI Map URL Entity to Syslog Data](../content/threat-intelligence-new-ti-map-url-entity-to-syslog-data-xdr-4de24a28-dcd0-4a0d-bf14-96d8483dc05a-3aeaa660.md) |  |
| [TI Map URL Entity to UrlClickEvents](../content/threat-intelligence-new-ti-map-url-entity-to-urlclickevents-xdr-ad4fa1f2-2189-459c-9458-f77d2039d2f5-bf4dbe06.md) |  |
| [TI Map URL entity to Cloud App Events](../content/threat-intelligence-new-ti-map-url-entity-to-cloud-app-events-xdr-526df43b-f514-477c-af7a-c8d3586457fb-943db8df.md) |  |
| [TI Map URL entity to Web Session Events (ASIM Web Session schema)](../content/threat-intelligence-new-ti-map-url-entity-to-web-session-events-asim-web-session-schema-xdr-3b4a8c72-5a2e-4f1e-b61a-9d8b2a6d7a21-d88eebf3.md) |  |

### Hunting Queries (49)

**In solution [Datazag](../solutions/datazag.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Datazag - retro-hunt historical DNS against impersonation indicators](../content/datazag-datazag-retro-hunt-historical-dns-against-impersonation-indicators-2d7b90c5-41ae-4f83-a6d2-9b1c5e3407fa-3796d418.md) |  |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - IP indicator seen in network sessions](../content/dugganusa-threat-intelligence-dugganusa-ip-indicator-seen-in-network-sessions-0ea80425-2d10-4c67-b546-f8b456a98184-cf8cdb2b.md) |  |
| [DugganUSA - device connected to an IP indicator (Defender for Endpoint)](../content/dugganusa-threat-intelligence-dugganusa-device-connected-to-an-ip-indicator-defender-for-endpoint-dc9dd59e-334f-4c42-a07d-fdc78297f4c4-8d3c31ac.md) |  |
| [DugganUSA - device reached a domain or URL indicator (Defender for Endpoint)](../content/dugganusa-threat-intelligence-dugganusa-device-reached-a-domain-or-url-indicator-defender-for-endpoint-37912a95-3760-43ff-8f29-a0d781fb2218-f381752d.md) |  |
| [DugganUSA - domain indicator resolved in DNS](../content/dugganusa-threat-intelligence-dugganusa-domain-indicator-resolved-in-dns-55c04d14-991c-4a2c-a103-68dea284c8bd-866e4525.md) |  |
| [DugganUSA - email carried an indicator, and who clicked (Defender for Office 365)](../content/dugganusa-threat-intelligence-dugganusa-email-carried-an-indicator,-and-who-clicked-defender-for-office--a952f95b-beae-444d-b308-1e7bcaafb1af-952f6d7e.md) |  |
| [DugganUSA - file or process matched a file-hash indicator (Defender for Endpoint)](../content/dugganusa-threat-intelligence-dugganusa-file-or-process-matched-a-file-hash-indicator-defender-for-endpo-f9398de3-89c5-4fa6-9193-3bc04814d65a-70449c4f.md) |  |
| [DugganUSA - retro-hunt, which indicators already reached you (last 30 days)](../content/dugganusa-threat-intelligence-dugganusa-retro-hunt,-which-indicators-already-reached-you-last-30-days-682a9dc2-0ec5-4959-941a-ba34a19b9c25-635cefd5.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Vision - retrospective match of newly imported indicators against 30 days of sessions](../content/elliot-by-vision-vision-retrospective-match-of-newly-imported-indicators-against-30-days-of-sessions-c3d9f1a8-6b2e-4a7c-9d14-8e5f0b2c7a93-110f700c.md) |  |

**In solution [Google Threat Intelligence](../solutions/google-threat-intelligence.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Google Threat Intelligence - Threat Hunting Domain](../content/google-threat-intelligence-google-threat-intelligence-threat-hunting-domain-34288e97-5194-4f2e-abf2-c2783189f6ae-2dfdacdc.md) | `ObservableKey == "domain-name:value"`<br>`SourceSystem == "Google Threat Intelligence"` |
| [Google Threat Intelligence - Threat Hunting Hash](../content/google-threat-intelligence-google-threat-intelligence-threat-hunting-hash-0051a0d9-684f-4317-abbd-c1e5c24b39cb-5660b61d.md) | `ObservableKey contains "file:hashes"`<br>`SourceSystem == "Google Threat Intelligence"` |
| [Google Threat Intelligence - Threat Hunting IP](../content/google-threat-intelligence-google-threat-intelligence-threat-hunting-ip-faa83502-2763-49ae-9216-e576fa1fdccb-c11a3364.md) | `ObservableKey == "ipv4-addr:value"`<br>`SourceSystem == "Google Threat Intelligence"` |
| [Google Threat Intelligence - Threat Hunting Url](../content/google-threat-intelligence-google-threat-intelligence-threat-hunting-url-a1705fa5-c904-4f1b-9e2d-a4ccb30377a2-b18588af.md) | `ObservableKey == "url:value"`<br>`SourceSystem == "Google Threat Intelligence"` |

**In solution [HoneyLabs](../solutions/honeylabs.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Contact from a source probing a specific CVE](../content/honeylabs-contact-from-a-source-probing-a-specific-cve-6a2f9b58-c31d-4e07-9d84-3f5b1c7e2a90-2596cdb1.md) |  |
| [HoneyLabs high-confidence indicator seen for the first time](../content/honeylabs-honeylabs-high-confidence-indicator-seen-for-the-first-time-9f1c2a44-7d18-4f5b-9c33-2a6e5b8d1c07-5a2fb41f.md) |  |
| [One HoneyLabs indicator contacting several internal hosts](../content/honeylabs-one-honeylabs-indicator-contacting-several-internal-hosts-b7e4d013-9a26-4c8f-bb51-6d3c0f9e2a18-917fcada.md) |  |
| [Outbound contact with a HoneyLabs malware loader or C2 URL](../content/honeylabs-outbound-contact-with-a-honeylabs-malware-loader-or-c2-url-3c8b6e21-45af-4d90-8b17-9e2f7c1a4d55-dc1020f3.md) |  |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Multi-Mailbox Access by Single IP via Cloud App Permissions](../content/hybrid-attack-cloud-&-identity-multi-mailbox-access-by-single-ip-via-cloud-app-permissions-c53bf4ae-bd8b-4c72-b9c3-10baa8c13885-6d487c75.md) | `ObservableKey == "ipv4-addr:value"` |
| [Threat Intelligence Matched IP on Network Appliance Traffic](../content/hybrid-attack-cloud-&-identity-threat-intelligence-matched-ip-on-network-appliance-traffic-68adb008-8ade-469d-a88c-60672a063194-8a62ba53.md) |  |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Lumen TI IPAddress indicator in CommonSecurityLog](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-indicator-in-commonsecuritylog-4e329d3a-9fc0-4be7-9000-e092e7f68011-8e375221.md) |  |

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Malanta - Cluster expansion from an indicator seen internally](../content/malanta-pre-attack-intelligence-&-prevention-malanta-cluster-expansion-from-an-indicator-seen-internally-cd749ace-1d50-4b9c-8a53-ea742e28bd93-ae59cda7.md) |  |
| [Malanta - Newly observed attack infrastructure](../content/malanta-pre-attack-intelligence-&-prevention-malanta-newly-observed-attack-infrastructure-ff8a1ede-087c-4c4f-8b14-578a8206bfee-73f77e78.md) |  |
| [Malanta - Retrospective matches for newly delivered indicators](../content/malanta-pre-attack-intelligence-&-prevention-malanta-retrospective-matches-for-newly-delivered-indicator-376fc0e3-45b9-44e6-8385-ef2450c764af-b5814c13.md) |  |

**In solution [PolySwarm](../solutions/polyswarm.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [PolySwarm - Threat Hunting Domain](../content/polyswarm-polyswarm-threat-hunting-domain-acce9d96-68f1-4d07-a10c-272b43054fbe-f41ab8c9.md) | `ObservableKey == "domain-name:value"`<br>`SourceSystem == "PolySwarm"` |
| [PolySwarm - Threat Hunting Hash](../content/polyswarm-polyswarm-threat-hunting-hash-b3330e16-636e-4f74-8080-848d0d3bf2a4-9e56f18c.md) | `ObservableKey in "file:hashes.,file:hashes.MD5,file:hashes.SHA-1,file:hashes.SHA-256"`<br>`SourceSystem == "PolySwarm"` |
| [PolySwarm - Threat Hunting IP](../content/polyswarm-polyswarm-threat-hunting-ip-031f94d0-f35a-4097-bea8-51e3e97884b9-0b724fda.md) | `ObservableKey == "ipv4-addr:value"`<br>`SourceSystem == "PolySwarm"` |
| [PolySwarm - Threat Hunting URL](../content/polyswarm-polyswarm-threat-hunting-url-b0b68076-7765-42f8-9401-c336551abfc2-34db49e0.md) | `ObservableKey == "url:value"`<br>`SourceSystem == "PolySwarm"` |

**In solution [Recorded Future](../solutions/recorded-future.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [RecordedFuture Threat Hunting Domain All Actors](../content/recorded-future-recordedfuture-threat-hunting-domain-all-actors-d641a534-ead8-41aa-a7c8-2b35e6b64c9f-095de712.md) | `ObservableKey == "domain-name:value"` |
| [RecordedFuture Threat Hunting Hash All Actors](../content/recorded-future-recordedfuture-threat-hunting-hash-all-actors-905da21a-c7d2-4f5b-b8fc-c8321da3ee83-003a7b7a.md) | `ObservableKey contains "file:hashes"` |
| [RecordedFuture Threat Hunting IP All Actors](../content/recorded-future-recordedfuture-threat-hunting-ip-all-actors-7b5eb44d-3533-440e-9774-73a4d99bc2b2-0bac2271.md) | `ObservableKey == "ipv4-addr:value"` |
| [RecordedFuture Threat Hunting URL All Actors](../content/recorded-future-recordedfuture-threat-hunting-url-all-actors-dbc2438a-0d16-4890-aaae-cbe0dc433b08-1c8d9da1.md) | `ObservableKey == "url:value"` |

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [TAJ APPS Android C2 Feed - Android C2 hits by malware family](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-android-c2-hits-by-malware-family-06ce7419-32b4-426e-85a5-c9100884ff07-53954ab1.md) |  |
| [TAJ APPS Android C2 Feed - Contact with Android C2s on non-standard ports](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contact-with-android-c2s-on-non-standard-ports-e584d03e-df4b-4733-b96b-c47cd02c269c-2d2a0e40.md) |  |
| [TAJ APPS Android C2 Feed - Contacts with Android malware infrastructure by impersonated brand](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contacts-with-android-malware-infrastructure-by-impers-7a0aec4e-1904-47ac-b969-52962b39eb5c-fb5e2d81.md) |  |
| [TAJ APPS Android C2 Feed - Contacts with Android malware infrastructure by target country](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contacts-with-android-malware-infrastructure-by-target-ba1b2ede-ef0b-47e7-ab4c-2d091303b3cf-29c7657b.md) |  |
| [TAJ APPS Android C2 Feed - Delivery site to C2 chains seen in your environment](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-delivery-site-to-c2-chains-seen-in-your-environment-7fc6bc10-9b35-4378-84e7-103b03f405d4-165013cc.md) |  |
| [TAJ APPS Android C2 Feed - New Android C2s of the last 24 hours and any contact with them](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-new-android-c2s-of-the-last-24-hours-and-any-contact-w-241cca81-863d-43dc-bbcc-fe923f0b69a2-5e3a10da.md) |  |
| [TAJ APPS Android C2 Feed - New Android malware delivery sites of the last 24 hours for your countries](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-new-android-malware-delivery-sites-of-the-last-24-hour-ab084f4f-25d8-4432-83a0-b2bcb101cd82-6d5f4ed9.md) |  |
| [TAJ APPS Android C2 Feed - Retro hunt of contact with Android C2s in the last 30 days](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-retro-hunt-of-contact-with-android-c2s-in-the-last-30--2a296f97-12fd-450c-b974-85f866de747b-c823a531.md) |  |
| [TAJ APPS Android C2 Feed - Sister sites of Android malware delivery sites contacted from your network](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-sister-sites-of-android-malware-delivery-sites-contact-5a4e1b19-5364-42f9-b0fe-1d5b84ebf593-4732bc7a.md) |  |
| [TAJ APPS Android C2 Feed - Sources contacting C2s of several Android malware families](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-sources-contacting-c2s-of-several-android-malware-fami-9f5d0ea8-e445-4fee-9b15-1f6052386574-0c24a9a7.md) |  |
| [TAJ APPS Android C2 Feed - Top Android malware families in the feed](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-top-android-malware-families-in-the-feed-5f952e43-f55d-4473-b2b7-ff2c931394a1-288e32c7.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [TI Map File Entity to OfficeActivity Event](../content/threat-intelligence-new-ti-map-file-entity-to-officeactivity-event-bbdb951c-9aba-4d66-85df-f564a1f86881-bfe1f81a.md) |  |
| [TI Map File Entity to Security Event](../content/threat-intelligence-new-ti-map-file-entity-to-security-event-10f83299-c4e6-4af8-9627-5f9448dee24a-3651af8f.md) |  |
| [TI Map File Entity to Syslog Event](../content/threat-intelligence-new-ti-map-file-entity-to-syslog-event-f624417d-9e4e-462e-93e7-53ab7686a479-b72d3476.md) |  |
| [TI Map File Entity to VMConnection Event](../content/threat-intelligence-new-ti-map-file-entity-to-vmconnection-event-f231cbcd-66d9-45be-a6a3-4a915e53d46c-00450027.md) |  |
| [TI Map File Entity to WireData Event](../content/threat-intelligence-new-ti-map-file-entity-to-wiredata-event-d2fd7661-de21-47ab-a9f9-e6ded983fabe-9e547c28.md) |  |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Network log IOC matching](../content/standalone-content-network-log-ioc-matching-9bb88c27-ef05-4091-ac14-45ff8604360d-a05f5fd8.md) |  |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Teams Threat Intelligence Indicator Hit for Domain or URL](../content/github-only-teams-threat-intelligence-indicator-hit-for-domain-or-url-2e7cda70-c3cd-4173-945e-6b5c14b05817-afe28fba.md) |  |

### Workbooks (30)

**In solution [CiscoMeraki](../solutions/ciscomeraki.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CiscoMerakiWorkbook](../content/ciscomeraki-ciscomerakiworkbook-efe4feca.md) |  |

**In solution [CofenseTriage](../solutions/cofensetriage.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CofenseTriageThreatIndicators](../content/cofensetriage-cofensetriagethreatindicators-b9ec5acc.md) |  |

**In solution [Cyjax](../solutions/cyjax.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Cyjax](../content/cyjax-cyjax-ba2b870a.md) |  |

**In solution [DNS Essentials](../solutions/dns-essentials.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DNSSolutionWorkbook](../content/dns-essentials-dnssolutionworkbook-9b8ac8e7.md) |  |

**In solution [DORA Compliance](../solutions/dora-compliance.md):** `ObservableKey contains "file:hashes."`<br>`ObservableKey contains "network-traffic"`

| Workbook |
|:-------------|
| [DORACompliance](../content/dora-compliance-doracompliance-21bcc12f.md) |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):** `SourceSystem has "DugganUSA"`

| Workbook |
|:-------------|
| [DugganUSAThreatIntelligence](../content/dugganusa-threat-intelligence-dugganusathreatintelligence-9990ae2d.md) |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) |  |

**In solution [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md):** `ObservableKey startswith "domain-name"`<br>`ObservableKey startswith "email"`<br>`ObservableKey startswith "file"`<br>`ObservableKey startswith "url"`<br>`SourceSystem == "GreyNoise"`

| Workbook |
|:-------------|
| [GreyNoiseOverview](../content/greynoisethreatintelligence-greynoiseoverview-879c7a2d.md) |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [HIPAACompliance](../content/hipaa-compliance-hipaacompliance-3850f8c8.md) |  |

**In solution [HoneyLabs](../solutions/honeylabs.md):** `ObservableKey == "ipv4-addr:value"`<br>`SourceSystem startswith "HoneyLabs"`

| Workbook |
|:-------------|
| [HoneyLabsThreatIntelligence](../content/honeylabs-honeylabsthreatintelligence-d37080fe.md) |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):** `ObservableKey == "ipv4-addr:value"`

| Workbook |
|:-------------|
| [HybridAttack-Cloud&Identity](../content/hybrid-attack-cloud-&-identity-hybridattack-cloud&identity-847f4a4f.md) |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Lumen-Threat-Feed-Overview](../content/lumen-defender-threat-feed-lumen-threat-feed-overview-139c887c.md) |  |

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MalantaThreatIntelligence](../content/malanta-pre-attack-intelligence-&-prevention-malantathreatintelligence-d42afbf5.md) |  |

**In solution [PRODAFT USTA - IoC Threat Intelligence](../solutions/prodaft-usta-ioc-threat-intelligence.md):** `SourceSystem startswith "PRODAFT USTA"`

| Workbook |
|:-------------|
| [PRODAFTUstaIoCOverview](../content/prodaft-usta-ioc-threat-intelligence-prodaftustaiocoverview-c05c3e08.md) |

**In solution [PolySwarm](../solutions/polyswarm.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PolySwarmStatus](../content/polyswarm-polyswarmstatus-3bcb742f.md) |  |

**In solution [Recorded Future](../solutions/recorded-future.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [RecordedFutureDomainCorrelation](../content/recorded-future-recordedfuturedomaincorrelation-be3669be.md) | `ObservableKey == "domain-name:value"` |
| [RecordedFutureHashCorrelation](../content/recorded-future-recordedfuturehashcorrelation-1e41d39d.md) |  |
| [RecordedFutureIPCorrelation](../content/recorded-future-recordedfutureipcorrelation-65ad70f0.md) | `ObservableKey == "ipv4-addr:value"` |
| [RecordedFutureMalwareThreatHunting](../content/recorded-future-recordedfuturemalwarethreathunting-8c8ddaa1.md) |  |
| [RecordedFutureThreatActorHunting](../content/recorded-future-recordedfuturethreatactorhunting-26a6d59e.md) |  |
| [RecordedFutureURLCorrelation](../content/recorded-future-recordedfutureurlcorrelation-7c307c28.md) | `ObservableKey == "url:value"` |

**In solution [ReversingLabs](../solutions/reversinglabs.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ReversingLabs-CapabilitiesOverview](../content/reversinglabs-reversinglabs-capabilitiesoverview-cf6695da.md) |  |

**In solution [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SalesforceServiceCloud](../content/salesforce-service-cloud-salesforceservicecloud-a9451acb.md) |  |

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [TajAppsAndroidC2Feed](../content/taj-apps-android-c2-feed-tajappsandroidc2feed-87467840.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ThreatIntelligenceNew](../content/threat-intelligence-new-threatintelligencenew-535206c7.md) |  |

**In solution [ThreatConnect](../solutions/threatconnect.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ThreatConnectOverview](../content/threatconnect-threatconnectoverview-c70716b8.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [IntSights IOC Workbook](../content/github-only-intsights-ioc-workbook-717ee099.md) |  |
| [Investigation Insights](../content/github-only-investigation-insights-d9dbec57.md) |  |
| [Microsoft Sentinel Optimization Workbook](../content/github-only-microsoft-sentinel-optimization-workbook-4f8d9513.md) |  |
| [Threat Intelligence](../content/github-only-threat-intelligence-f4adda0b.md) |  |

### Defender Workbooks (6)

**In solution [CiscoMeraki](../solutions/ciscomeraki.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [CiscoMerakiWorkbook](../content/ciscomeraki-ciscomerakiworkbook-5004579a-7beb-5ea0-8879-be54e89c62f6-796dcc4c.md) |  |

**In solution [DNS Essentials](../solutions/dns-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [DNS Essentials Workbook](../content/dns-essentials-dns-essentials-workbook-3723d634-8e30-59ff-af78-28d5c00ced0d-a073f454.md) |  |

**In solution [DORA Compliance](../solutions/dora-compliance.md):** `ObservableKey contains "file:hashes."`<br>`ObservableKey contains "network-traffic"`

| Content Item |
|:-------------|
| [DORA Compliance Workbook (Preview)](../content/dora-compliance-dora-compliance-workbook-preview-ee40cbe9-c36a-5a73-80a2-5dadefae5d03-93d521be.md) |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [HIPAA Compliance Workbook (Preview)](../content/hipaa-compliance-hipaa-compliance-workbook-preview-30cac020-0a57-5d5b-abeb-282bc1b66a9d-2108bec2.md) |  |

**In solution [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Salesforce Service Cloud](../content/salesforce-service-cloud-salesforce-service-cloud-79a1dc73-d60d-52f5-b3b3-13089bdb0b4d-06d47293.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Threat Intelligence](../content/threat-intelligence-new-threat-intelligence-95ed1b54-3b77-50d2-931c-ec25a70092ba-effb3eca.md) |  |

## Parsers Using This Table (7)

### Other Parsers (7)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [CybleThreatIntel](../parsers/cyblethreatintel.md) | *(Legacy)* |  |
| [CyjaxCorrelate](../parsers/cyjaxcorrelate.md) | [Cyjax](../solutions/cyjax.md) |  |
| [CyjaxThreatIndicator](../parsers/cyjaxthreatindicator.md) | [Cyjax](../solutions/cyjax.md) |  |
| [MalantaIndicators](../parsers/malantaindicators.md) | [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) |  |
| [TajAppsAndroidC2Delivery](../parsers/tajappsandroidc2delivery.md) | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) | `SourceSystem == "TAJ APPS Android C2 Feed"` |
| [TajAppsAndroidC2Indicators](../parsers/tajappsandroidc2indicators.md) | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) | `SourceSystem == "TAJ APPS Android C2 Feed"` |
| [ThreatIntelIndicatorsv2](../parsers/threatintelindicatorsv2.md) | [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md) |  |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.securityinsights/threatintelligence`

## Selection Criteria Summary (29 criteria, 51 total references)

References by type: 13 connectors, 36 content items, 0 ASIM parsers, 2 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `SourceSystem == "CybleVisionIOC"` | 1 | 5 | - | - | **6** |
| `ObservableKey == "ipv4-addr:value"` | - | 5 | - | - | **5** |
| `ObservableKey == "domain-name:value"` | - | 3 | - | - | **3** |
| `ObservableKey == "url:value"` | - | 3 | - | - | **3** |
| `SourceSystem has "DugganUSA"` | 1 | 1 | - | - | **2** |
| `ObservableKey in "domain-name:value,ipv4-addr:value"`<br>`SourceSystem == "Lumen"` | 2 | - | - | - | **2** |
| `SourceSystem startswith "PRODAFT USTA"` | 1 | 1 | - | - | **2** |
| `ObservableKey == "domain-name:value"`<br>`SourceSystem == "Google Threat Intelligence"` | - | 2 | - | - | **2** |
| `ObservableKey contains "file:hashes"`<br>`SourceSystem == "Google Threat Intelligence"` | - | 2 | - | - | **2** |
| `ObservableKey == "ipv4-addr:value"`<br>`SourceSystem == "Google Threat Intelligence"` | - | 2 | - | - | **2** |
| `ObservableKey == "url:value"`<br>`SourceSystem == "Google Threat Intelligence"` | - | 2 | - | - | **2** |
| `ObservableKey contains "file:hashes."`<br>`ObservableKey contains "network-traffic"` | - | 2 | - | - | **2** |
| `SourceSystem == "TAJ APPS Android C2 Feed"` | - | - | - | 2 | **2** |
| `LastUpdateMethod == "PolySwarm hunting"`<br>`SourceSystem == "PolySwarm"` | 1 | - | - | - | **1** |
| `LastUpdateMethod == "PolySwarm curated feed"`<br>`SourceSystem == "PolySwarm"` | 1 | - | - | - | **1** |
| `SourceSystem == "MISP"` | 1 | - | - | - | **1** |
| `SourceSystem == "Cyjax-IOCs"` | 1 | - | - | - | **1** |
| `SourceSystem == "CrowdStrike Falcon Adversary Intelligence"` | 1 | - | - | - | **1** |
| `ObservableKey in "domain-name:value,ipv4-addr:value,url:value"`<br>`SourceSystem == "Feedly"` | 1 | - | - | - | **1** |
| `SourceSystem == "GreyNoise"` | 1 | - | - | - | **1** |
| `SourceSystem !contains "VMRay"`<br>`SourceSystem contains "VMRay"` | 1 | - | - | - | **1** |
| `ObservableKey has "file:hashes"`<br>`SourceSystem == "PolySwarm"` | - | 1 | - | - | **1** |
| `ObservableKey == "domain-name:value"`<br>`SourceSystem == "PolySwarm"` | - | 1 | - | - | **1** |
| `ObservableKey in "file:hashes.,file:hashes.MD5,file:hashes.SHA-1,file:hashes.SHA-256"`<br>`SourceSystem == "PolySwarm"` | - | 1 | - | - | **1** |
| `ObservableKey == "ipv4-addr:value"`<br>`SourceSystem == "PolySwarm"` | - | 1 | - | - | **1** |
| `ObservableKey == "url:value"`<br>`SourceSystem == "PolySwarm"` | - | 1 | - | - | **1** |
| `ObservableKey contains "file:hashes"` | - | 1 | - | - | **1** |
| `ObservableKey startswith "domain-name"`<br>`ObservableKey startswith "email"`<br>`ObservableKey startswith "file"`<br>`ObservableKey startswith "url"`<br>`SourceSystem == "GreyNoise"` | - | 1 | - | - | **1** |
| `ObservableKey == "ipv4-addr:value"`<br>`SourceSystem startswith "HoneyLabs"` | - | 1 | - | - | **1** |
| **Total** | **13** | **36** | **0** | **2** | **51** |

### LastUpdateMethod

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `PolySwarm hunting` | 1 | - | - | - | **1** |
| `PolySwarm curated feed` | 1 | - | - | - | **1** |

### ObservableKey

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ipv4-addr:value` | 3 | 9 | - | - | **12** |
| `domain-name:value` | 3 | 6 | - | - | **9** |
| `url:value` | 1 | 6 | - | - | **7** |
| `contains file:hashes` | - | 3 | - | - | **3** |
| `contains file:hashes.` | - | 2 | - | - | **2** |
| `contains network-traffic` | - | 2 | - | - | **2** |
| `has file:hashes` | - | 1 | - | - | **1** |
| `file:hashes.` | - | 1 | - | - | **1** |
| `file:hashes.MD5` | - | 1 | - | - | **1** |
| `file:hashes.SHA-1` | - | 1 | - | - | **1** |
| `file:hashes.SHA-256` | - | 1 | - | - | **1** |
| `startswith domain-name` | - | 1 | - | - | **1** |
| `startswith email` | - | 1 | - | - | **1** |
| `startswith file` | - | 1 | - | - | **1** |
| `startswith url` | - | 1 | - | - | **1** |

### SourceSystem

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Google Threat Intelligence` | - | 8 | - | - | **8** |
| `PolySwarm` | 2 | 5 | - | - | **7** |
| `CybleVisionIOC` | 1 | 5 | - | - | **6** |
| `has DugganUSA` | 1 | 1 | - | - | **2** |
| `Lumen` | 2 | - | - | - | **2** |
| `GreyNoise` | 1 | 1 | - | - | **2** |
| `startswith PRODAFT USTA` | 1 | 1 | - | - | **2** |
| `TAJ APPS Android C2 Feed` | - | - | - | 2 | **2** |
| `MISP` | 1 | - | - | - | **1** |
| `Cyjax-IOCs` | 1 | - | - | - | **1** |
| `CrowdStrike Falcon Adversary Intelligence` | 1 | - | - | - | **1** |
| `Feedly` | 1 | - | - | - | **1** |
| `!contains VMRay` | 1 | - | - | - | **1** |
| `contains VMRay` | 1 | - | - | - | **1** |
| `startswith HoneyLabs` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

