# Malanta Pre-Attack Intelligence & Prevention

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Malanta_Logo.svg" alt="Malanta Pre-Attack Intelligence & Prevention Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Malanta |
| **Support Tier** | Partner |
| **Support Link** | [https://www.malanta.ai/](https://www.malanta.ai/) |
| **Categories** | Security - Threat Intelligence |
| **Version** | 3.2.2 |
| **Author** | Malanta - support@malanta.ai |
| **First Published** | 2026-11-24 |
| **Last Updated** | 2026-12-03 |
| **Solution Folder** | [Malanta Pre-Attack Intelligence & Prevention](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/malanta.azure-sentinel-solution-malanta) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Threat Intelligence (NEW)](threat-intelligence-new.md) |

Before an attack, adversaries acquire and stage infrastructure: MITRE ATT&CK Resource Development (TA0042). Malanta finds it as Indicators of Pre-Attack (IoPA). This solution matches them in Microsoft Sentinel and blocks them via Microsoft Defender for Endpoint, after analyst approval.

**After installing,** run the [Malanta setup](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention/Setup) to connect the feed and enable rules and playbooks.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Threat Intelligence - TAXII](https://learn.microsoft.com/azure/sentinel/connect-threat-intelligence-taxii)

b. [Azure Logic Apps](https://learn.microsoft.com/azure/logic-apps/)

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [Threat Intelligence (NEW)](threat-intelligence-new.md) |

## Data Connectors

**This solution does not include its own data connectors** but uses connectors from dependency solutions:

- [Microsoft Defender Threat Intelligence](../connectors/microsoftdefenderthreatintelligence.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*
- [Threat Intelligence Platforms](../connectors/threatintelligence.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*
- [Threat intelligence - TAXII](../connectors/threatintelligencetaxii.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*
- [Threat intelligence - TAXII Export](../connectors/threatintelligencetaxiiexport.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*
- [Threat Intelligence Upload API (Preview)](../connectors/threatintelligenceuploadindicatorsapi.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*

## Tables Used

This solution queries **8 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) | Analytics |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | Analytics, Workbooks |
| [`EmailEvents`](../tables/emailevents.md) | Analytics |
| [`EmailUrlInfo`](../tables/emailurlinfo.md) | Analytics, Workbooks |
| [`MalantaPlaybookAudit_CL`](../tables/malantaplaybookaudit-cl.md) | Analytics, Workbooks |
| [`SigninLogs`](../tables/signinlogs.md) | Analytics |
| [`ThreatIntelObjects`](../tables/threatintelobjects.md) | Analytics, Hunting, Workbooks |
| [`Usage`](../tables/usage.md) | Workbooks |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | Analytics, Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | Analytics, Workbooks |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | Analytics, Hunting, Workbooks |

## Content Items

This solution includes **27 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 8 |
| Parsers | 8 |
| Hunting Queries | 6 |
| Playbooks | 3 |
| Workbooks | 1 |
| Watchlists | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Malanta - DNS query for an active Malanta domain](../content/malanta-pre-attack-intelligence-&-prevention-malanta-dns-query-for-an-active-malanta-domain-ff85acda-55d9-4b5f-a186-f43a70ff5cb1-1e77ef07.md) | Medium | ResourceDevelopment, CommandAndControl | [`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Malanta - Defender for Endpoint connection with Malanta infrastructure](../content/malanta-pre-attack-intelligence-&-prevention-malanta-defender-for-endpoint-connection-with-malanta-infra-556c4803-bb3a-4ef0-80ea-753a8b396c69-7098ec13.md) | Medium | Reconnaissance, ResourceDevelopment, CommandAndControl | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Malanta - Email containing a Malanta domain or URL](../content/malanta-pre-attack-intelligence-&-prevention-malanta-email-containing-a-malanta-domain-or-url-ee3cada7-7594-4a1b-b740-ee67411fa5f6-146df908.md) | Medium | Reconnaissance, ResourceDevelopment, InitialAccess, LateralMovement | [`EmailEvents`](../tables/emailevents.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md)<br>[`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Malanta - IoPA contact not blocked within 24 hours](../content/malanta-pre-attack-intelligence-&-prevention-malanta-iopa-contact-not-blocked-within-24-hours-0f74d49b-3623-4aec-958d-21792b341bb9-43a83ae2.md) | Medium | - | [`MalantaPlaybookAudit_CL`](../tables/malantaplaybookaudit-cl.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Malanta - Network or web session with Malanta infrastructure](../content/malanta-pre-attack-intelligence-&-prevention-malanta-network-or-web-session-with-malanta-infrastructure-32db11bc-032e-460d-87ea-d190eb5c9a29-68539eae.md) | Medium | Reconnaissance, ResourceDevelopment, CommandAndControl | [`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Malanta - Several domains of one Malanta cluster contacted](../content/malanta-pre-attack-intelligence-&-prevention-malanta-several-domains-of-one-malanta-cluster-contacted-7c3e9b52-4d1a-4f6e-9a28-5b0d3c8e1f47-756be9c8.md) | Medium | ResourceDevelopment, CommandAndControl | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Malanta - Sign-in from a Malanta-flagged IP address](../content/malanta-pre-attack-intelligence-&-prevention-malanta-sign-in-from-a-malanta-flagged-ip-address-3e4df7e6-6dad-4f05-8dc6-02afacad13d6-c345f11c.md) | Medium | InitialAccess, ResourceDevelopment | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Malanta - TAXII connector stopped receiving Malanta data](../content/malanta-pre-attack-intelligence-&-prevention-malanta-taxii-connector-stopped-receiving-malanta-data-f6a480ad-4ace-4f47-98c5-348a1efe229d-67a1ed37.md) | Medium | - | [`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Malanta - Cluster expansion from an indicator seen internally](../content/malanta-pre-attack-intelligence-&-prevention-malanta-cluster-expansion-from-an-indicator-seen-internally-cd749ace-1d50-4b9c-8a53-ea742e28bd93-ae59cda7.md) | ResourceDevelopment | [`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Malanta - Host querying several domains of one Malanta cluster](../content/malanta-pre-attack-intelligence-&-prevention-malanta-host-querying-several-domains-of-one-malanta-cluste-b36509b2-a84c-48ea-abbf-d1b6f3a1249c-37c80620.md) | ResourceDevelopment | - |
| [Malanta - Internal matches by source-provided actor label](../content/malanta-pre-attack-intelligence-&-prevention-malanta-internal-matches-by-source-provided-actor-label-97ab0a73-4bf0-4c5b-9ca8-eaee927c5a72-ebde57c9.md) | ResourceDevelopment | - |
| [Malanta - Lead time between Malanta's first observation and first internal contact](../content/malanta-pre-attack-intelligence-&-prevention-malanta-lead-time-between-malanta's-first-observation-and-f-9604f30c-049b-4483-8cd8-ab2cf6242ff9-97cd4a8d.md) | ResourceDevelopment | - |
| [Malanta - Newly observed attack infrastructure](../content/malanta-pre-attack-intelligence-&-prevention-malanta-newly-observed-attack-infrastructure-ff8a1ede-087c-4c4f-8b14-578a8206bfee-73f77e78.md) | ResourceDevelopment | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Malanta - Retrospective matches for newly delivered indicators](../content/malanta-pre-attack-intelligence-&-prevention-malanta-retrospective-matches-for-newly-delivered-indicator-376fc0e3-45b9-44e6-8385-ef2450c764af-b5814c13.md) | ResourceDevelopment | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [MalantaThreatIntelligence](../content/malanta-pre-attack-intelligence-&-prevention-malantathreatintelligence-d42afbf5.md) | - | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md)<br>[`MalantaPlaybookAudit_CL`](../tables/malantaplaybookaudit-cl.md)<br>[`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>[`Usage`](../tables/usage.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Malanta - Enrich incident](../content/malanta-pre-attack-intelligence-&-prevention-malanta-enrich-incident-ad1de9fd.md) | Adds Malanta context to a Microsoft Sentinel incident, from the live Malanta API: for each IP, domai... | - |
| [Malanta - Look up a domain or IP](../content/malanta-pre-attack-intelligence-&-prevention-malanta-look-up-a-domain-or-ip-8a93cf4b.md) | On-demand Malanta lookup of one domain or IP address, without an incident: the same live Malanta API... | - |
| [Malanta - Preventive response (Defender for Endpoint)](../content/malanta-pre-attack-intelligence-&-prevention-malanta-preventive-response-defender-for-endpoint-61873079.md) | Decides, per domain or IP in an incident, whether Malanta intelligence justifies a preventive Micros... | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [MalantaClusterEdges](../parsers/malantaclusteredges.md) | - | [`MalantaPlaybookAudit_CL`](../tables/malantaplaybookaudit-cl.md) *(read)* |
| [MalantaClusterMembership](../parsers/malantaclustermembership.md) | - | [`ThreatIntelObjects`](../tables/threatintelobjects.md) *(read)* |
| [MalantaClusters](../parsers/malantaclusters.md) | - | - |
| [MalantaEnrichment](../parsers/malantaenrichment.md) | - | [`MalantaPlaybookAudit_CL`](../tables/malantaplaybookaudit-cl.md) *(read)* |
| [MalantaIndicators](../parsers/malantaindicators.md) | - | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [MalantaMTTP](../parsers/malantamttp.md) | - | [`MalantaPlaybookAudit_CL`](../tables/malantaplaybookaudit-cl.md) *(read)* |
| [MalantaMatches](../parsers/malantamatches.md) | - | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) *(read)*<br>[`EmailUrlInfo`](../tables/emailurlinfo.md) *(read)* |
| [MalantaResponseDecision](../parsers/malantaresponsedecision.md) | - | [`MalantaPlaybookAudit_CL`](../tables/malantaplaybookaudit-cl.md) *(read)*<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)* |

### Watchlists

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [MalantaAllowlist](../content/malanta-pre-attack-intelligence-&-prevention-malantaallowlist-c7095639.md) | - | - |

## Additional Documentation

> 📄 *Source: [Malanta Pre-Attack Intelligence & Prevention/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention/README.md)*

# Malanta Pre-Attack Intelligence & Prevention for Microsoft Sentinel

Before a campaign launches, operators acquire or compromise resources, configure hosting, stage capabilities and connect delivery infrastructure. That preparation is a defensive opportunity: MITRE ATT&CK Resource Development (TA0042). This is where pre-attack prevention belongs: a security layer that continuously discovers and correlates evidence of adversary preparation, then turns validated findings into blocking through the controls you already run.

This solution brings that layer into Microsoft Sentinel:

- **Know.** Malanta's Indicators of Pre-Attack, correlated into infrastructure clusters, arrive in Microsoft Sentinel threat intelligence through the built-in Threat Intelligence - TAXII connector, where analysts manage them in the Intel explorer like any other feed.
- **Detect.** Analytics rules match them against your DNS, web and network sessions, Microsoft Defender for Endpoint connections and email; with Malanta's IP indicator feed (planned), also Microsoft Entra ID sign-ins and connections from those addresses. Every alert carries its pre-attack origin (Resource Development or Reconnaissance) and the tactic of the contact, and alerts for one Malanta cluster become one incident.
- **Act.** Playbooks add live Malanta context to each incident, and recommend, or with analyst approval create, Microsoft Defender for Endpoint indicators that audit or block the infrastructure (Audit by default).
- **Measure.** The workbook shows matches, clusters, feed health and outcomes: Mean Time to Preempt (Malanta's first observation of an IoPA to its Defender for Endpoint block, an indicator with action Block), lead time to the first contact in your logs, and the preventive actions taken; a rule flags IoPA contacts still unblocked after 24 hours.

Terms used throughout:

- **IoPA** (Indicator of Pre-Attack): infrastructure Malanta observed while an adversary was preparing it, before any attack is known. The feed, rules and workbook label these indicators `IOPA`.
- **IOC**: known malicious infrastructure.
- **Infrastructure clusters**: groups of indicators Malanta links as one adversary infrastructure. A cluster is an infrastructure grouping, **not** a threat actor.
- **Actor labels** (`apt:<name>`): attribution Malanta provides on individual indicators. It is shown with its source and is never inferred from cluster membership.

## What the solution contains

| Content | Name | Purpose |
|---|---|---|
| Feed | Malanta's TAXII 2.1 feed, read by Microsoft Sentinel's built-in **Threat Intelligence - TAXII** data connector (from Microsoft's Threat Intelligence (NEW) solution, installed with this one; the setup form adds Malanta's server to it) | Brings Malanta's indicators into Microsoft Sentinel's threat intelligence (`ThreatIntelIndicators`), with their links to Malanta's infrastructure clusters (`ThreatIntelObjects`). |

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                       |
|-------------|--------------------------------|--------------------------------------------------------------------------|
| 3.2.2       | 26-11-2026                     | Initial solution release: indicators through Microsoft Sentinel's built-in **Threat Intelligence - TAXII** data connector from Malanta's TAXII 2.1 server; 8 **Parsers**, 8 **Analytic Rules**, 6 **Hunting Queries**, 1 **Workbook**, 1 **Watchlist** and 3 **Playbooks** (incident enrichment, on-demand lookup of a domain or IP, preventive response with Microsoft Defender for Endpoint). |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

