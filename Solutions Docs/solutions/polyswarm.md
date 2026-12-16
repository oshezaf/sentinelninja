# ⚠️ PolySwarm

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/PolySwarm.svg" alt="PolySwarm Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | PolySwarm |
| **Support Tier** | Partner |
| **Support Link** | [https://polyswarm.io/contact](https://polyswarm.io/contact) |
| **Categories** | Security - Threat Intelligence,Security - Automation (SOAR) |
| **Version** | 3.0.0 |
| **Author** | PolySwarm - customersuccess@polyswarm.io |
| **First Published** | 2026-10-21 |
| **Solution Folder** | [PolySwarm](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm) |

[PolySwarm](https://polyswarm.io) scores files, URLs, IP addresses and domains with many competing detection engines and a sandbox. This solution brings PolySwarm indicators from your hunts and the curated feed into Microsoft Sentinel threat intelligence, adds PolySwarm verdicts to incident entities, and detonates links and files in the PolySwarm sandbox, with analytics rules, hunting queries and a status workbook.

Underlying Microsoft Technologies used:
This solution depends on underlying Microsoft technologies. Some of these dependencies either may be in Preview state or might result in additional ingestion or operational costs:
* [Logic Apps](https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-pricing)
* [Microsoft Sentinel Codeless Connector Framework](https://learn.microsoft.com/en-us/azure/sentinel/create-codeless-connector)
* [Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/pricing)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **2 data connector(s)**:

- [PolySwarm Curated Feed](../connectors/polyswarmfeedccfdefinition.md)
- [PolySwarm Hunting](../connectors/polyswarmhuntingccfdefinition.md)

## Tables Used

This solution uses **6 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | - | Analytics |
| [`DeviceFileEvents`](../tables/devicefileevents.md) | - | Analytics |
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) | - | Analytics |
| [`PolySwarmSandbox_CL`](../tables/polyswarmsandbox-cl.md) | - | Analytics, Workbooks |
| [`SecurityEvent`](../tables/securityevent.md) | - | Analytics |
| [`SentinelHealth`](../tables/sentinelhealth.md) | - | Workbooks |

### Internal Tables

The following **2 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | - | Workbooks |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | [PolySwarm Curated Feed](../connectors/polyswarmfeedccfdefinition.md), [PolySwarm Hunting](../connectors/polyswarmhuntingccfdefinition.md) | Analytics, Hunting, Workbooks |

## Content Items

This solution includes **23 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 15 |
| Hunting Queries | 4 |
| Analytic Rules | 3 |
| Workbooks | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [PolySwarm high-confidence hunt hit](../content/polyswarm-polyswarm-high-confidence-hunt-hit-f7db5b10-5bcb-42ce-a9b6-864887de3e7a-97235354.md) | Medium | Execution | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [PolySwarm malicious file observed](../content/polyswarm-polyswarm-malicious-file-observed-8c1ad849-0d24-429f-9b6e-aeb1baa2b470-197a39f1.md) | High | Execution | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`DeviceFileEvents`](../tables/devicefileevents.md)<br>[`DeviceProcessEvents`](../tables/deviceprocessevents.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [PolySwarm sandbox detonation malicious](../content/polyswarm-polyswarm-sandbox-detonation-malicious-901521a4-09b6-43e4-85f2-b915e4898d4b-9145d042.md) | High | Execution | [`PolySwarmSandbox_CL`](../tables/polyswarmsandbox-cl.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [PolySwarm - Threat Hunting Domain](../content/polyswarm-polyswarm-threat-hunting-domain-acce9d96-68f1-4d07-a10c-272b43054fbe-f41ab8c9.md) | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [PolySwarm - Threat Hunting Hash](../content/polyswarm-polyswarm-threat-hunting-hash-b3330e16-636e-4f74-8080-848d0d3bf2a4-9e56f18c.md) | Execution | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [PolySwarm - Threat Hunting IP](../content/polyswarm-polyswarm-threat-hunting-ip-031f94d0-f35a-4097-bea8-51e3e97884b9-0b724fda.md) | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [PolySwarm - Threat Hunting URL](../content/polyswarm-polyswarm-threat-hunting-url-b0b68076-7765-42f8-9401-c336551abfc2-34db49e0.md) | CommandAndControl, InitialAccess | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [PolySwarm status](../content/polyswarm-polyswarm-status-08033598.md) | See what PolySwarm has delivered to this workspace: indicators from hunt results and the curated feed over time, connector health, sandbox detonations by ver... | [`PolySwarmSandbox_CL`](../tables/polyswarmsandbox-cl.md)<br>[`SentinelHealth`](../tables/sentinelhealth.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [PolySwarm - Check Quota](../content/polyswarm-polyswarm-check-quota-33cea5fd.md) | Reads PolySwarm account features and remaining API and sandbox uses from GET /v3/public/accounts and... | - |
| [PolySwarm - Domain Association Enrichment - Entity Triggered](../content/polyswarm-polyswarm-domain-association-enrichment-entity-triggered-c7d77589.md) | Asks PolySwarm which analysed artifacts have been observed in association with a single DNS resoluti... | - |
| [PolySwarm - Domain Association Enrichment - Incident Triggered](../content/polyswarm-polyswarm-domain-association-enrichment-incident-triggered-b277aeb4.md) | Takes every DNS resolution (domain) entity on a Microsoft Sentinel incident and asks PolySwarm which... | - |
| [PolySwarm - FileHash Enrichment - Entity Triggered](../content/polyswarm-polyswarm-filehash-enrichment-entity-triggered-b46651be.md) | Enriches a single FileHash entity selected from a Microsoft Sentinel incident (or run directly from ... | - |
| [PolySwarm - FileHash Enrichment - Incident Triggered](../content/polyswarm-polyswarm-filehash-enrichment-incident-triggered-125af72c.md) | Takes every FileHash entity on a Microsoft Sentinel incident, looks it up in the PolySwarm REST API ... | - |
| [PolySwarm - IP Association Enrichment - Entity Triggered](../content/polyswarm-polyswarm-ip-association-enrichment-entity-triggered-a5f8a12e.md) | Asks PolySwarm which analysed artifacts have been observed in association with a single IP entity se... | - |
| [PolySwarm - IP Association Enrichment - Incident Triggered](../content/polyswarm-polyswarm-ip-association-enrichment-incident-triggered-981206d1.md) | Takes every IP entity on a Microsoft Sentinel incident and asks PolySwarm which analysed artifacts h... | - |
| [PolySwarm - Sandbox Defender File Detonation - Entity Triggered (Preview)](../content/polyswarm-polyswarm-sandbox-defender-file-detonation-entity-triggered-preview-0329075f.md) | Preview: deploys and passes every local check, but has not yet been run against a live Defender for ... | - |
| [PolySwarm - Sandbox Defender File Detonation - Incident Triggered (Preview)](../content/polyswarm-polyswarm-sandbox-defender-file-detonation-incident-triggered-preview-5e36130f.md) | Preview: deploys and passes every local check, but has not yet been run against a live Defender for ... | - |
| [PolySwarm - Sandbox Outlook Attachment Detonation - Incident Triggered (Preview)](../content/polyswarm-polyswarm-sandbox-outlook-attachment-detonation-incident-triggered-preview-2a2faac0.md) | Preview: deploys and passes every local check, but has not yet been run against a live Exchange Onli... | - |
| [PolySwarm - Sandbox Storage Blob Detonation - Incident Triggered](../content/polyswarm-polyswarm-sandbox-storage-blob-detonation-incident-triggered-9b61906e.md) | For every File entity on a Microsoft Sentinel incident, reads the matching blob from a fixed Azure S... | - |
| [PolySwarm - Sandbox URL Detonation - Entity Triggered](../content/polyswarm-polyswarm-sandbox-url-detonation-entity-triggered-31225268.md) | Entity-trigger variant of PolySwarm-Sandbox-Url. An analyst runs this directly from a Url entity on ... | - |
| [PolySwarm - Sandbox URL Detonation - Incident Triggered](../content/polyswarm-polyswarm-sandbox-url-detonation-incident-triggered-99b9209a.md) | Detonates every URL entity on a Microsoft Sentinel incident in the PolySwarm sandbox (CAPE or Triage... | - |
| [PolySwarm - URL Enrichment - Entity Triggered](../content/polyswarm-polyswarm-url-enrichment-entity-triggered-577ff949.md) | Enriches a single URL entity selected from a Microsoft Sentinel incident (or run directly from the e... | - |
| [PolySwarm - URL Enrichment - Incident Triggered](../content/polyswarm-polyswarm-url-enrichment-incident-triggered-270d0d95.md) | Takes every URL entity on a Microsoft Sentinel incident, looks it up in the PolySwarm REST API v3, a... | - |

## Additional Documentation

> 📄 *Source: [PolySwarm/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/README.md)*

# PolySwarm for Microsoft Sentinel

PolySwarm's solution for the Microsoft Sentinel Content Hub. It brings multi-engine
malware verdicts, sandbox detonation and threat intelligence from PolySwarm into
Microsoft Sentinel, so an analyst can enrich, detonate and hunt against PolySwarm data
without hand-building Logic Apps against the PolySwarm API.

## Status

Version 3.0.0. Both data connectors, the analytics rules, the workbook and every
playbook except two have been installed and run in a live Microsoft Sentinel
workspace.

Two playbooks ship as **preview**: the Defender for Endpoint file detonation playbook
and the Outlook attachment detonation playbook. Both deploy cleanly and pass every
local check, but they have not yet been run against a live Defender for Endpoint
tenant or Exchange Online mailbox. If you try either one, please tell us how it went
at customersuccess@polyswarm.io.

## What the solution does

- **Enrichment.** Incident and entity-triggered playbooks look up a file hash, URL, IP
  address or domain against PolySwarm and post the verdict, PolyScore, the names of the
  engines that agreed, malware family and (where available) sandbox and MITRE ATT&CK
  detail as a comment on the incident.
- **Threat intelligence.** Two data connectors bring PolySwarm indicators into
  Microsoft Sentinel's native `ThreatIntelIndicators` table: one from your own
  PolySwarm hunting results, one from the PolySwarm curated feed. Because the
  indicators are native, Microsoft's threat intelligence matching rules can use them
  alongside the analytics rules this solution ships. Use the "TI Map" rules from
  Microsoft's Threat Intelligence solution that read `ThreatIntelIndicators`; older
  rules that read the legacy `ThreatIntelligenceIndicator` table do not see PolySwarm
  indicators. With the curated feed connected (about 500,000 indicators a day), shorten
  those rules' lookback to a day or two, since a 14-day lookback over that volume can
  run out of query memory and return nothing.
- **Sandbox detonation.** An analyst can submit a URL, an email attachment, a file in
  Azure Storage, or a file retrieved directly from an endpoint through Microsoft
  Defender for Endpoint, to the PolySwarm sandbox, and get a score-derived verdict,
  malware family, MITRE ATT&CK techniques and a best-effort report link back on the
  incident. Each detonating playbook writes its own result to a dedicated table, so an
  analytics rule can turn a malicious detonation into an incident.
- **Hunting.** Hunting queries join PolySwarm indicators against your own log tables.
  Both connectors deliver file-hash indicators, so alerts are on known-malicious files.
  The URL, IP address and domain hunting queries are ready for network indicators but
  return nothing from the shipped connectors.
- **Status.** A small PolySwarm status workbook shows what has arrived from each
  connector and each rule. It reads only tables in your workspace, never calls

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|-------------|--------------------------------|--------------------|
| 3.0.0       | 21-10-2026                     | Initial solution release. Two codeless **Data Connectors** bring PolySwarm indicators into ThreatIntelIndicators: one from your PolySwarm hunt results, one from the PolySwarm curated feed. Enrichment **Playbooks** for file hash, URL, IP address and domain entities, each with incident- and entity-triggered variants. Sandbox detonation **Playbooks** for URLs and Azure Storage blobs, plus two in preview: Outlook attachments and files retrieved through Microsoft Defender for Endpoint. A check quota **Playbook**. The sandbox playbooks create their results table, Data Collection Endpoint and Data Collection Rule themselves when deployed. Three **Analytic Rules**, four **Hunting Queries**, and a status **Workbook** that shows what has arrived from each connector and rule, reading only your own workspace. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

