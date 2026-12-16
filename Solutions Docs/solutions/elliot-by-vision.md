# Elliot by Vision for Microsoft Sentinel

*Solution: Elliot by Vision*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/ElliotByVision.svg" alt="Elliot by Vision Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Vision |
| **Support Tier** | Partner |
| **Support Link** | [https://vision.security/](https://vision.security/) |
| **Categories** | Security - Threat Intelligence,Security - Automation (SOAR) |
| **Version** | 3.2.2 |
| **Author** | Vision - support@vision.security |
| **First Published** | 2026-12-06 |
| **Last Updated** | 2026-12-14 |
| **Solution Folder** | [Elliot by Vision](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Elliot%20by%20Vision) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/visionheightltd1781679895530.azure-sentinel-solution-elliot) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Threat Intelligence (NEW)](threat-intelligence-new.md) |

Elliot by Vision brings Vision's AI analyst into Microsoft Sentinel. Vision is the ground-truth layer for agentic security: live intelligence on the infrastructure behind every IP, domain and certificate, with Pulse Signal flagging attack infrastructure before conventional indicators exist. The Elliot-Triage playbook sends each new incident to Elliot for a triage verdict, labels the incident with the verdict and the infrastructure class behind it (C2, exploit attempts, scanner, anonymizer, residential proxy, Tor, Halo) and writes a dated assessment comment with an entity table and a link to the incident in Elliot; it never closes an incident and never changes severity unless the customer enables it. The Vision Feeds data connector (codeless, part of this solution) imports the Vision feeds the customer selects into the ThreatIntelIndicators table with one API key; the Microsoft Sentinel Threat Intelligence - TAXII connector can be used instead. The Vision Feeds watchlist sets which feeds raise alerts. Analytic rules detect contact with flagged infrastructure on network sessions (ASIM), DNS resolutions (ASIM) and Entra ID sign-ins. Hunting queries cover relay-context review candidates, sign-ins from customer-classified infrastructure and retrospective matches of newly imported indicators. The workbook shows triage verdicts, detections, indicator store health and playbook run health.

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

This solution provides **1 data connector(s)**:

- [Vision Feeds](../connectors/visionfeedsccfdefinition.md)

Connectors from dependency solutions:

- [Microsoft Defender Threat Intelligence](../connectors/microsoftdefenderthreatintelligence.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*
- [Threat Intelligence Platforms](../connectors/threatintelligence.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*
- [Threat intelligence - TAXII](../connectors/threatintelligencetaxii.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*
- [Threat intelligence - TAXII Export](../connectors/threatintelligencetaxiiexport.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*
- [Threat Intelligence Upload API (Preview)](../connectors/threatintelligenceuploadindicatorsapi.md) *(dependency on [Threat Intelligence (NEW)](threat-intelligence-new.md))*

## Tables Used

This solution uses **9 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) | - | Analytics, Hunting, Workbooks |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | - | Workbooks |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | [Threat Intelligence Platforms](../connectors/threatintelligence.md) (dependency) | - |
| [`Event`](../tables/event.md) | - | Workbooks |
| [`SentinelHealth`](../tables/sentinelhealth.md) | - | Workbooks |
| [`SigninLogs`](../tables/signinlogs.md) | - | Analytics, Hunting, Workbooks |
| [`ThreatIntelExportOperation`](../tables/threatintelexportoperation.md) | [Threat intelligence - TAXII Export](../connectors/threatintelligencetaxiiexport.md) (dependency) | - |
| [`ThreatIntelObjects`](../tables/threatintelobjects.md) | [Microsoft Defender Threat Intelligence](../connectors/microsoftdefenderthreatintelligence.md) (dependency), [Threat Intelligence Platforms](../connectors/threatintelligence.md) (dependency), [Threat Intelligence Upload API (Preview)](../connectors/threatintelligenceuploadindicatorsapi.md) (dependency), [Threat intelligence - TAXII](../connectors/threatintelligencetaxii.md) (dependency) | - |
| [`VisionEvidence_CL`](../tables/visionevidence-cl.md) | - | Workbooks |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | - | Analytics, Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | - | Hunting, Workbooks |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | [Microsoft Defender Threat Intelligence](../connectors/microsoftdefenderthreatintelligence.md) (dependency), [Threat Intelligence Platforms](../connectors/threatintelligence.md) (dependency), [Threat Intelligence Upload API (Preview)](../connectors/threatintelligenceuploadindicatorsapi.md) (dependency), [Threat intelligence - TAXII](../connectors/threatintelligencetaxii.md) (dependency), [Vision Feeds](../connectors/visionfeedsccfdefinition.md) | Analytics, Hunting, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **10 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 3 |
| Hunting Queries | 3 |
| Watchlists | 2 |
| Workbooks | 1 |
| Playbooks | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Vision - DNS resolution of flagged domain (ASIM DNS)](../content/elliot-by-vision-vision-dns-resolution-of-flagged-domain-asim-dns-57b8111f-0f79-4c3f-b43d-df647336b036-dcce7ad2.md) | Medium | CommandAndControl, InitialAccess | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Vision - network contact with flagged infrastructure (ASIM Network Session)](../content/elliot-by-vision-vision-network-contact-with-flagged-infrastructure-asim-network-session-3e74924a-c54c-4128-8f61-d59acfaf7a79-9478b0af.md) | Medium | CommandAndControl, InitialAccess, Reconnaissance | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Vision - sign-in from flagged infrastructure (Entra ID)](../content/elliot-by-vision-vision-sign-in-from-flagged-infrastructure-entra-id-7a0bc7b1-5e64-4594-bde2-aafa4df4d807-cbeeb12c.md) | High | InitialAccess, CredentialAccess | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Vision - location incidents with relay context, for analyst review](../content/elliot-by-vision-vision-location-incidents-with-relay-context,-for-analyst-review-9a4c2f70-1d6b-4b8e-a3f5-2c7e9d0b4a61-2435bad0.md) | InitialAccess | *Internal use:*<br>[`SecurityIncident`](../tables/securityincident.md) |
| [Vision - retrospective match of newly imported indicators against 30 days of sessions](../content/elliot-by-vision-vision-retrospective-match-of-newly-imported-indicators-against-30-days-of-sessions-c3d9f1a8-6b2e-4a7c-9d14-8e5f0b2c7a93-110f700c.md) | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [Vision - sign-ins from infrastructure in the context watchlist](../content/elliot-by-vision-vision-sign-ins-from-infrastructure-in-the-context-watchlist-5b7d3e92-8f1a-4c6d-b0e4-6d2a8c1f7e35-c94b2d3f.md) | InitialAccess | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`SigninLogs`](../tables/signinlogs.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) | - | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`Event`](../tables/event.md)<br>[`SentinelHealth`](../tables/sentinelhealth.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>[`VisionEvidence_CL`](../tables/visionevidence-cl.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Elliot by Vision - Incident Triage](../content/elliot-by-vision-elliot-by-vision-incident-triage-a120ec63.md) | Runs on incident creation (or manually from an incident). Sends the incident to Elliot, Vision's AI ... | - |

### Watchlists

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [VisionFeeds](../content/elliot-by-vision-visionfeeds-69bc2806.md) | - | - |
| [VisionInfrastructureContext](../content/elliot-by-vision-visioninfrastructurecontext-ed96c122.md) | - | - |

## Additional Documentation

> 📄 *Source: [Elliot by Vision/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Elliot%20by%20Vision/README.md)*

# Elliot by Vision for Microsoft Sentinel

Vision is the ground-truth layer for agentic security: live intelligence on the infrastructure behind every IP, domain and certificate, and **Pulse Signal**, which flags attack infrastructure before conventional indicators exist. This solution brings **Elliot**, Vision's AI analyst, into Microsoft Sentinel: every new incident gets a triage verdict, the infrastructure class behind it and a dated assessment comment, and the Vision feeds you connect through the Vision Feeds data connector are matched against your network sessions, DNS resolutions and sign-ins.

## What is in the solution

| Content | Name | What it does |
|---|---|---|
| Data connector | Vision Feeds | Imports the Vision feeds you choose into `ThreatIntelIndicators` with your Vision API key: each feed is read in full when you connect and then once a day. Codeless, hosted by Microsoft Sentinel; nothing to deploy. |
| Playbook | `Elliot-Triage` | On incident creation (and when alerts are added, or on a manual run): sends the incident to Elliot for a **triage verdict** (True positive / False positive / Needs review, confidence, explanation), looks up every public IP and domain entity, writes the labels `Vision: <verdict> (<confidence>)` and up to two class labels (`Vision: C2 (Sliver)`, `Vision: Anonymizer (NordVPN)`, `Vision: Halo (Cloudflare)`, ...), and one dated comment with the entity table and the **Open in Elliot** link. Never closes an incident; never changes severity unless enabled. Identity values are stripped or masked before sending (limits apply; see the install guide). |
| Watchlist | `VisionFeeds` (Vision Feeds) | Which Vision feeds raise alerts: one row per feed by its exact name, `Detect` true or false. Pulse Signal, C2 and High Risk Domains alert by default; the other managed feeds are context only. Edited in Microsoft Sentinel; read by the rules on every run. When it is empty, the three default feeds alert. |
| Watchlist | `VisionInfrastructureContext` | The customer's own classification of addresses and ranges (corporate egress, partner, CDN, VPN concentrator, public resolver) with approval and expiry columns; read by the enrichment and the hunting queries. |
| Analytic rule | Vision - network contact with flagged infrastructure (ASIM Network Session) | Hourly match of ASIM network sessions against the indicators of the feeds marked Detect; High for allowed outbound contact, Low for blocked, Medium otherwise. |
| Analytic rule | Vision - DNS resolution of flagged domain (ASIM DNS) | Hourly match of ASIM DNS queries against the domain indicators of the feeds marked Detect; the alert carries client, count and answers. |
| Analytic rule | Vision - sign-in from flagged infrastructure (Entra ID) | Hourly match of interactive and non-interactive sign-ins; High on success, Medium on failure. |

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|-------------|--------------------------------|--------------------|
| 3.2.2       | 07-12-2026                     | Initial Microsoft Sentinel Content Hub release: **Vision Feeds** codeless data connector (one API key and a list of feed IDs; each feed is read when connected and then once a day into `ThreatIntelIndicators`; the Threat Intelligence - TAXII connector is also supported), 3 analytic rules (ASIM Network Session, ASIM DNS, Microsoft Entra ID sign-ins), 3 hunting queries, the Elliot-Triage playbook (Elliot verdict, labels and an assessment comment on each incident, with its two automation rules), the Vision Feeds and Vision Infrastructure Context watchlists, and an overview workbook. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

