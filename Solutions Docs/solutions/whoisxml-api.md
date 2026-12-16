# WhoisXML API Domain Feeds for Microsoft Sentinel

*Solution: WhoisXML API*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/whoisxmlapi.svg" alt="WhoisXML API Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | WhoisXML API |
| **Support Tier** | Partner |
| **Support Link** | [https://whoisxmlapi.com/contact-us](https://whoisxmlapi.com/contact-us) |
| **Categories** | Security - Threat Intelligence |
| **Version** | 3.0.0 |
| **Author** | WhoisXML API - support@whoisxmlapi.com |
| **First Published** | 2026-11-25 |
| **Last Updated** | 2026-12-07 |
| **Solution Folder** | [WhoisXML API](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/whoisapiinc1761643950029.azure-sentinel-solution-whoisxmlapi) · Popularity: ⚪ Very Low (0%) |

The WhoisXML API solution for Microsoft Sentinel ingests three WhoisXML API feeds (Newly Registered Domains 2.0, Threat Intelligence and Bulk Registration Risk) and matches them against your DNS, web proxy, endpoint and email logs.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

 a. [Codeless Connector Framework](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

 b. [Data Collection Rules](https://learn.microsoft.com/azure/azure-monitor/essentials/data-collection-rule-overview)

**Prerequisites:** a WhoisXML API key with a subscription to the feeds you enable. Rules use the ASIM DNS and Web Session parsers and Microsoft Defender XDR tables where present.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **1 data connector(s)**:

- [WhoisXML API Domain Feeds (via Codeless Connector Framework)](../connectors/whoisxmlapifeeds.md)

## Tables Used

This solution uses **8 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | - | Analytics |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | - | Analytics |
| [`EmailEvents`](../tables/emailevents.md) | - | Analytics |
| [`EmailUrlInfo`](../tables/emailurlinfo.md) | - | Analytics |
| [`UrlClickEvents`](../tables/urlclickevents.md) | - | Analytics |
| [`WhoisXMLNRD_CL`](../tables/whoisxmlnrd-cl.md) | [WhoisXML API Domain Feeds (via Codeless Connector Framework)](../connectors/whoisxmlapifeeds.md) | Analytics, Hunting |
| [`WhoisXMLThreatDomains_CL`](../tables/whoisxmlthreatdomains-cl.md) | [WhoisXML API Domain Feeds (via Codeless Connector Framework)](../connectors/whoisxmlapifeeds.md) | Analytics |
| [`WhoisXMLTyposquatting_CL`](../tables/whoisxmltyposquatting-cl.md) | [WhoisXML API Domain Feeds (via Codeless Connector Framework)](../connectors/whoisxmlapifeeds.md) | Analytics, Hunting |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | - | Analytics |

## Content Items

This solution includes **12 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 6 |
| Hunting Queries | 3 |
| Watchlists | 3 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [WhoisXML API - Connection to threat intelligence domain from endpoint or proxy](../content/whoisxml-api-whoisxml-api-connection-to-threat-intelligence-domain-from-endpoint-or-proxy-4f0bbc9b-ad3b-4649-8535-1b5e4e9dacd7-4aef1785.md) | Medium | CommandAndControl, InitialAccess | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`WhoisXMLThreatDomains_CL`](../tables/whoisxmlthreatdomains-cl.md) |
| [WhoisXML API - Lookalike of your brand resolved by internal host](../content/whoisxml-api-whoisxml-api-lookalike-of-your-brand-resolved-by-internal-host-ea7fe4e0-c9a5-47b8-ac0d-08cc22cd43f5-294c6de6.md) | High | InitialAccess, ResourceDevelopment | [`WhoisXMLTyposquatting_CL`](../tables/whoisxmltyposquatting-cl.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |
| [WhoisXML API - Newly registered domain linked in delivered email](../content/whoisxml-api-whoisxml-api-newly-registered-domain-linked-in-delivered-email-bd394636-d5f2-4011-9c94-e2eb9c0fb3b2-39e67e64.md) | Medium | InitialAccess, ResourceDevelopment | [`EmailEvents`](../tables/emailevents.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md)<br>[`WhoisXMLNRD_CL`](../tables/whoisxmlnrd-cl.md) |
| [WhoisXML API - Newly registered domain resolved by internal host](../content/whoisxml-api-whoisxml-api-newly-registered-domain-resolved-by-internal-host-d8ff49bd-f76d-43de-8256-bdb84683965b-6e152573.md) | Medium | CommandAndControl, InitialAccess, ResourceDevelopment | [`WhoisXMLNRD_CL`](../tables/whoisxmlnrd-cl.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |
| [WhoisXML API - Threat intelligence domain resolved by internal host](../content/whoisxml-api-whoisxml-api-threat-intelligence-domain-resolved-by-internal-host-01629fe7-a28a-49c3-9ef6-e06fc7af7e83-c3e18bd6.md) | Medium | CommandAndControl, InitialAccess | [`WhoisXMLThreatDomains_CL`](../tables/whoisxmlthreatdomains-cl.md) |
| [WhoisXML API - User clicked link to newly registered domain](../content/whoisxml-api-whoisxml-api-user-clicked-link-to-newly-registered-domain-b2f6c507-a28a-40d2-a6de-f5482ce484a3-43d556c1.md) | High | InitialAccess, Execution | [`UrlClickEvents`](../tables/urlclickevents.md)<br>[`WhoisXMLNRD_CL`](../tables/whoisxmlnrd-cl.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [WhoisXML API - Bulk registration groups resolved from your estate](../content/whoisxml-api-whoisxml-api-bulk-registration-groups-resolved-from-your-estate-a12e8e34-d2a7-4003-8e01-926e3dd7bb70-426d6333.md) | ResourceDevelopment, InitialAccess | [`WhoisXMLTyposquatting_CL`](../tables/whoisxmltyposquatting-cl.md) |
| [WhoisXML API - DNS lookups that preceded a domain's listing as newly registered](../content/whoisxml-api-whoisxml-api-dns-lookups-that-preceded-a-domain's-listing-as-newly-registered-eaccce72-968c-43a8-aa51-3f2dc7dd0474-8c0c571e.md) | CommandAndControl, InitialAccess | [`WhoisXMLNRD_CL`](../tables/whoisxmlnrd-cl.md) |
| [WhoisXML API - Lookalikes of your brand in the typosquatting feed](../content/whoisxml-api-whoisxml-api-lookalikes-of-your-brand-in-the-typosquatting-feed-e472307f-dee6-4a17-9ffa-f2bb9613aa2b-d0f22937.md) | ResourceDevelopment | [`WhoisXMLTyposquatting_CL`](../tables/whoisxmltyposquatting-cl.md) |

### Watchlists

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [WhoisXMLBrandKeywords](../content/whoisxml-api-whoisxmlbrandkeywords-98ca86c1.md) | - | - |
| [WhoisXMLDomainAllowlist](../content/whoisxml-api-whoisxmldomainallowlist-115e3982.md) | - | - |
| [WhoisXMLHostingPlatforms](../content/whoisxml-api-whoisxmlhostingplatforms-3090f3b4.md) | - | - |

## Additional Documentation

> 📄 *Source: [WhoisXML API/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API/README.md)*

This solution brings three WhoisXML API domain feeds into Microsoft Sentinel and matches them against your own DNS, web proxy, endpoint and email logs:

- **Newly Registered Domains 2.0** (NRD): domains registered in the last day or so.
- **Threat Intelligence**: domains WhoisXML API lists as malicious, with a threat type.
- **Bulk Registration Risk** (typosquatting): groups of similar domains that started to resolve on the same day.

It installs a codeless data connector, three custom tables, six analytics rules, three hunting queries, two example watchlists and a list of hosting platforms.

## Prerequisites

- A WhoisXML API key with a subscription to each feed you enable. For Newly Registered Domains 2.0, you also need to know your subscription tier (Lite, Basic, Professional, Enterprise or Ultimate).
- For the rules: the ASIM DNS and Web Session parsers, and Microsoft Defender XDR tables where you have them. Each rule uses only the log sources it names below.

## How the connector works

The connector polls WhoisXML API's feed service at `feeds-api.whoisxmlapi.com` once an hour per feed. Your API key travels in the `X-Api-Key` header. Before the service returns any rows, it checks your key with WhoisXML API's download server for the exact files those rows come from, so you receive only the feeds and tier your subscription includes. The service does not store your key.

Each feed is released once a day. Rows usually reach your tables 15 to 90 minutes after WhoisXML API releases them.

**IP allowlist.** If your WhoisXML API account restricts its API key to an IP allowlist, add the feed service's address to that allowlist before you connect. The connector page shows the address. Requests reach WhoisXML API from that address on your behalf, so once it is on your allowlist, anyone who holds your key can retrieve your feeds through this connector. Keep the key secret. WhoisXML API will tell you before the address changes. The feed service's public status page, `https://feeds-api.whoisxmlapi.com/v1/status`, lists the current addresses and the latest release of each feed.

## Connect, change or stop feeds

1. In Microsoft Sentinel, open **Data connectors**, then **WhoisXML API Domain Feeds (via Codeless Connector Framework)**.
2. Enter your API key, select the feeds your subscription includes and your Newly Registered Domains 2.0 tier, then select **Connect**.

The connector page does not read your feed and tier selections back after the page reloads. The **Data received** chart shows one line per feed. To change feeds or tier, or to stop a feed's ingestion, select **Disconnect**, change the selections, then select **Connect**. Disconnecting stops new rows; rows already ingested stay until their retention ends.

## Tables


*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|---|---|---|
| 3.0.0 | 25-11-2026 | Initial release: CCF data connector for Newly Registered Domains 2.0, Threat Intelligence and Bulk Registration Risk; 6 analytic rules matching them against DNS, web proxy, endpoint and email logs; 3 hunting queries; 3 watchlists. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

