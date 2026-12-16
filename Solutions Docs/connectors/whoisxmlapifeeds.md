# WhoisXML API Domain Feeds (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/whoisxmlapi.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `WhoisXMLAPIFeeds` |
| **Publisher** | WhoisXML API |
| **Used in Solutions** | [WhoisXML API](../solutions/whoisxml-api.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [WhoisXMLAPI_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API/Data%20Connectors/WhoisXMLAPI_CCF/WhoisXMLAPI_ConnectorDefinition.json) |
| **DCR Definition Files** | [WhoisXMLAPI_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API/Data%20Connectors/WhoisXMLAPI_CCF/WhoisXMLAPI_DCR.json) |
| **CCF Configuration** | [WhoisXMLAPI_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API/Data%20Connectors/WhoisXMLAPI_CCF/WhoisXMLAPI_PollerConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#whoisxml-api-domain-feeds-via-codeless-connector-framework) |

Brings three WhoisXML API data feeds into Microsoft Sentinel: **Newly Registered Domains 2.0**, **Threat Intelligence** (malicious domains) and **Bulk Registration Risk** (typosquatting groups). The solution's analytics rules match them against your DNS, web proxy, endpoint and email logs.



The connector polls WhoisXML API's feed service at `feeds-api.whoisxmlapi.com`, which checks your API key with WhoisXML API's download server on every delivery, so you receive only the feeds your subscription includes.



Newly registered domains usually reach the feed within one to two days of registration. The Threat Intelligence feed is delivered as daily changes, with every active domain re-sent at least every 10 days so the rules always see the full list. Its listings carry a threat type but no confidence score, and a domain stays listed for up to 90 days after WhoisXML API last observed it, so the rules grade severity by threat type and by how recently the domain was seen.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`WhoisXMLNRD_CL`](../tables/whoisxmlnrd-cl.md) | ? | ✓ | ? |
| [`WhoisXMLThreatDomains_CL`](../tables/whoisxmlthreatdomains-cl.md) | ? | ✓ | ? |
| [`WhoisXMLTyposquatting_CL`](../tables/whoisxmltyposquatting-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and write permissions on the workspace are required.

**Custom Permissions:**
- **WhoisXML API key**: Your WhoisXML API account API key with a subscription to each feed you select.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect WhoisXML API feeds to Microsoft Sentinel**

Enter your API key, select the feeds your subscription includes, then select Connect. Only the selected feeds are provisioned.

ℹ️ IP allowlist: if your WhoisXML API account restricts its API key to an IP allowlist, add 44.194.11.104 to it first. Requests reach WhoisXML API from that address on your behalf, so anyone who holds your key can then retrieve your feeds through this connector. Keep the key secret. WhoisXML API will tell you before this address changes.

ℹ️ Cost: with all three feeds enabled, expect about 0.12 GB of ingestion a day, plus about 1 GB of history spread over the first day after you connect. The Threat Intelligence feed is most of it. Use a separate API key for each workspace. History is kept per API key, not per workspace: a workspace connected with a key that another workspace already polls for the same feeds and tier receives no history of its own, only whatever of that key's history is still being sent when it connects; one that reconnects while another keeps polling does not receive what it missed; and an outage of more than about 30 minutes can cost one of them a whole day's release. The Ingestion volume by table sample query shows your actual volume. To stop a feed's ingestion, select Disconnect, clear that feed, then select Connect.

ℹ️ Trial: to request a trial key for the WhoisXML API feeds, write to sales@whoisxmlapi.com.
- **WhoisXML API key**: (password field)
- **Feeds to enable** (multi-select)
  - Newly Registered Domains 2.0
  - Threat Intelligence (malicious domains)
  - Bulk Registration Risk (typosquatting)
- **Newly Registered Domains 2.0 subscription tier** (select)
  - Lite
  - Basic
  - Professional
  - Enterprise
  - Ultimate

ℹ️ Your lists: the rules read your brand keywords from a watchlist named WhoisXMLBrandKeywordsCustom, domains to ignore from WhoisXMLDomainAllowlistCustom and any hosting platforms you add from WhoisXMLHostingPlatformsCustom, which you create. The WhoisXMLBrandKeywords and WhoisXMLDomainAllowlist lists installed with the solution are examples, and WhoisXMLHostingPlatforms is WhoisXML API's list of hosting platforms; all three are reset on every update.

ℹ️ The feed and tier selections are not read back after the page reloads. The Data received chart shows one line per feed. To change them, select Disconnect, change the selections, then select Connect.
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

