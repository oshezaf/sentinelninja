# ThreatIntelObjects

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for ThreatIntelObjects table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Security |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/threatintelobjects) |
| **Azure Monitor Logs Ingestion API** | [View Documentation](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)
- [Resource Types](#resource-types)

## Schema (16 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/threatintelobjects)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| AdditionalFields | dynamic | The type specifc fields that Sentinel adds. Contains the TLPLevel: white, green, amber, or red. |
| AzureTenantId | string | The tenant that submitted the STIX object. |
| Data | dynamic | All object properties, formatted according to STIX specification (https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.pdf). |
| Id | string | A value that uniquely identifies the STIX object. This value is usable with Sentinel APIs. |
| IsDeleted | bool | A value that indicates whether the data was deleted from Sentinel or not. |
| LastUpdateMethod | string | The component that last updated the record. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| StixType | string | The name of this STIX Object. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The time of STIX object ingestion. |
| Type | string | The name of the table |
| WorkspaceId | string | The workspace that submitted the STIX object. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [ThreatIntelObjects Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/threatintelobjects)

## Solutions (14)

This table is used by the following solutions:

- [CognyteLuminar](../solutions/cognyteluminar.md)
- [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md)
- [Cyjax](../solutions/cyjax.md)
- [Datalake2Sentinel](../solutions/datalake2sentinel.md)
- [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md)
- [Infoblox](../solutions/infoblox.md)
- [JoeSandbox](../solutions/joesandbox.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [MISP2Sentinel](../solutions/misp2sentinel.md)
- [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)
- [PRODAFT USTA - IoC Threat Intelligence](../solutions/prodaft-usta-ioc-threat-intelligence.md)
- [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [VMRay](../solutions/vmray.md)

## Connectors (16)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Cognyte Luminar Threat Intelligence](../connectors/cognyteluminar.md) |  |
| [CrowdStrike Falcon Adversary Intelligence ](../connectors/crowdstrikefalconadversaryintelligence.md) |  |
| [Cyjax Threat Intelligence IOC Connector](../connectors/cyjaxiocapi.md) |  |
| [Datalake2Sentinel](../connectors/datalake2sentinelconnector.md) |  |
| [GreyNoise Threat Intelligence](../connectors/greynoise2sentinelapi.md) |  |
| [Infoblox Data Connector via REST API](../connectors/infobloxdataconnector.md) |  |
| [JoeSandboxThreatIntelligence](../connectors/joesandbox.md) |  |
| [Lumen Defender Threat Feed Data Connector V2](../connectors/lumenthreatfeedconnectorv2.md) |  |
| [Lumen Defender Threat Feed Data Connector V2 (using Azure Functions Flex Consumption Plan with Private Networking)](../connectors/lumenthreatfeedconnectorv2privatenetworking.md) |  |
| [MISP2Sentinel](../connectors/misp2sentinelconnector.md) |  |
| [Microsoft Defender Threat Intelligence](../connectors/microsoftdefenderthreatintelligence.md) |  |
| [PRODAFT USTA - IoC Threat Intelligence](../connectors/prodaftustaiocuploadindicators.md) |  |
| [Threat Intelligence Platforms](../connectors/threatintelligence.md) |  |
| [Threat intelligence - TAXII](../connectors/threatintelligencetaxii.md) |  |
| [Threat Intelligence Upload API (Preview)](../connectors/threatintelligenceuploadindicatorsapi.md) |  |
| [VMRayThreatIntelligence](../connectors/vmray.md) |  |

---

## Content Items Using This Table (12)

### Analytic Rules (7)

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Malanta - DNS query for an active Malanta domain](../content/malanta-pre-attack-intelligence-&-prevention-malanta-dns-query-for-an-active-malanta-domain-ff85acda-55d9-4b5f-a186-f43a70ff5cb1-1e77ef07.md) |  |
| [Malanta - Defender for Endpoint connection with Malanta infrastructure](../content/malanta-pre-attack-intelligence-&-prevention-malanta-defender-for-endpoint-connection-with-malanta-infra-556c4803-bb3a-4ef0-80ea-753a8b396c69-7098ec13.md) |  |
| [Malanta - Email containing a Malanta domain or URL](../content/malanta-pre-attack-intelligence-&-prevention-malanta-email-containing-a-malanta-domain-or-url-ee3cada7-7594-4a1b-b740-ee67411fa5f6-146df908.md) |  |
| [Malanta - Network or web session with Malanta infrastructure](../content/malanta-pre-attack-intelligence-&-prevention-malanta-network-or-web-session-with-malanta-infrastructure-32db11bc-032e-460d-87ea-d190eb5c9a29-68539eae.md) |  |
| [Malanta - Several domains of one Malanta cluster contacted](../content/malanta-pre-attack-intelligence-&-prevention-malanta-several-domains-of-one-malanta-cluster-contacted-7c3e9b52-4d1a-4f6e-9a28-5b0d3c8e1f47-756be9c8.md) |  |
| [Malanta - TAXII connector stopped receiving Malanta data](../content/malanta-pre-attack-intelligence-&-prevention-malanta-taxii-connector-stopped-receiving-malanta-data-f6a480ad-4ace-4f47-98c5-348a1efe229d-67a1ed37.md) |  |

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TAJ APPS Android C2 Feed - Android malware APK seen on a device or in an email attachment](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-android-malware-apk-seen-on-a-device-or-in-an-email-at-a8060d02-c089-4b26-93f0-e998279af9b3-6517e898.md) |  |

### Hunting Queries (3)

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Malanta - Cluster expansion from an indicator seen internally](../content/malanta-pre-attack-intelligence-&-prevention-malanta-cluster-expansion-from-an-indicator-seen-internally-cd749ace-1d50-4b9c-8a53-ea742e28bd93-ae59cda7.md) |  |

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [TAJ APPS Android C2 Feed - Delivery site to C2 chains seen in your environment](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-delivery-site-to-c2-chains-seen-in-your-environment-7fc6bc10-9b35-4378-84e7-103b03f405d4-165013cc.md) |  |
| [TAJ APPS Android C2 Feed - Sister sites of Android malware delivery sites contacted from your network](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-sister-sites-of-android-malware-delivery-sites-contact-5a4e1b19-5364-42f9-b0fe-1d5b84ebf593-4732bc7a.md) |  |

### Workbooks (2)

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MalantaThreatIntelligence](../content/malanta-pre-attack-intelligence-&-prevention-malantathreatintelligence-d42afbf5.md) |  |

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [TajAppsAndroidC2Feed](../content/taj-apps-android-c2-feed-tajappsandroidc2feed-87467840.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [MalantaClusterMembership](../parsers/malantaclustermembership.md) | [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) |  |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.securityinsights/threatintelligence`

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

