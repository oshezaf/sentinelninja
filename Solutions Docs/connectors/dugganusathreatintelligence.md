# ⚠️ DugganUSA Threat Intelligence (via TAXII)

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/DugganUSA.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `DugganUSAThreatIntelligence` |
| **Publisher** | DugganUSA |
| **Used in Solutions** | [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md) |
| **Collection Method** | [Unknown](../methods/unknown.md) |
| **Connector Definition Files** | [DugganUSA_ThreatIntelligence_TAXII.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/DugganUSA%20Threat%20Intelligence/Data%20Connectors/DugganUSA_ThreatIntelligence_TAXII.json) |

The DugganUSA Threat Intelligence connector brings DugganUSA STIX 2.1 indicators (IPv4 and IPv6 addresses, domains, URLs, file hashes and X.509 certificate hashes, each with a confidence score) into Microsoft Sentinel. Ingestion runs on Microsoft Sentinel's built-in **Threat Intelligence - TAXII** connector polling the DugganUSA TAXII 2.1 server, so indicators land in the `ThreatIntelIndicators` table and the Threat intelligence page. This page sets that connection up for you: paste your DugganUSA API key into a one-step deployment, or enter the values below in the TAXII connector by hand. Indicators from third-party sources we redistribute are labeled as such, never as our own observations.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | `SourceSystem has "DugganUSA"` | ✓ | ✓ | ✗ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): read and write permissions on the workspace are required.

**Custom Permissions:**
- **DugganUSA API key**: A DugganUSA API key is the TAXII password. Register at [analytics.dugganusa.com/stix/register](https://analytics.dugganusa.com/stix/register). The free tier includes 24 feed pulls a day per TAXII collection, apart from its 10 daily queries, so hourly polling fits. Tiers: [analytics.dugganusa.com/pricing](https://analytics.dugganusa.com/pricing).
- **Microsoft Sentinel Contributor**: Creating the TAXII connection needs the **Microsoft Sentinel Contributor** role on the workspace's resource group.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Get a DugganUSA API key**

Register at [analytics.dugganusa.com/stix/register](https://analytics.dugganusa.com/stix/register). Already have a key for the DugganUSA feed, API or MCP servers? It is the same key. Keep it out of chat, tickets and URLs: it is the TAXII password.

**2. Connect DugganUSA (recommended: one-step deployment)**

Select **Deploy to Azure**, choose the resource group of this workspace, type the workspace name, paste your API key and choose a polling frequency: **OnceAnHour** or **OnceADay**; both fit the free tier. The key is a secure parameter: the portal masks it and Azure does not return it in deployment history. The deployment creates the **Threat Intelligence - TAXII** connection for the DugganUSA collection (importing the last 7 days by default) and three DugganUSA hunting queries.

[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FDugganUSA%2520Threat%2520Intelligence%2FData%2520Connectors%2Fazuredeploy_DugganUSA_ThreatIntelligence_TAXII.json)

To rotate the key later, run the same deployment again with the new key: it updates the existing connection in place.

**3. Or connect by hand in the Threat Intelligence - TAXII connector**

Install the **Threat Intelligence** solution by Microsoft from the Content hub if it is not installed, open the **Threat Intelligence - TAXII** data connector, select **Add**, and enter these values. Microsoft Sentinel rejects spaces in the friendly name.
- **Friendly name**: `DugganUSA`
- **API root URL**: `https://analytics.dugganusa.com/api/v1/taxii/`
- **Collection ID**: `dugganusa-threat-intel`
- **Username (any value)**: `sentinel`

**4. Confirm indicators arrived**

After the first poll, this page shows **Connected** and the graph above starts to fill. Open the **DugganUSA Threat Intelligence** workbook for indicator counts, confidence and matches, then enable the two DugganUSA analytic rules (IP indicator in ASIM network sessions, domain indicator in ASIM DNS activity) from **Analytics > Rule templates**. Indicators carry an expiry (`ValidUntil`): IPs and URLs 30 days, domains 60, file hashes 120, refreshed while they stay listed. Setup guide: [docs.dugganusa.com/siem/sentinel/](https://docs.dugganusa.com/siem/sentinel/).

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

