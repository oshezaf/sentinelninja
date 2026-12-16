# Privara Unmask for Microsoft Sentinel

*Solution: Privara Unmask*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/PrivaraUnmask.svg" alt="Privara Unmask Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | TAJ APPS |
| **Support Tier** | Partner |
| **Support Link** | [https://tajapps.com/unmask/](https://tajapps.com/unmask/) |
| **Categories** | Security - Threat Intelligence,Security - Threat Protection |
| **Version** | 3.2.3 |
| **Author** | TAJ APPS - support@tajapps.com |
| **First Published** | 2026-12-04 |
| **Last Updated** | 2026-12-09 |
| **Solution Folder** | [Privara Unmask](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/tajapps.azure-sentinel-solution-privaraunmask) · Popularity: ⚪ Very Low (0%) |

[Privara Unmask](https://tajapps.com/unmask/) is an Android malware sandbox that recovers the command-and-control (C2) server of APK, XAPK, APKM and .apks samples. It detonates each sample on a sandboxed Android 17 phone (with an Android 14 retry), reports every C2 with its evidence, a liveness check and a confidence score, rejects SDK, CDN and analytics hosts, and has an AI verifier double-check the results. You pay per result: $25 for a live C2, $9 for a dead C2, nothing when no C2 is found.

This solution brings the results of your own Privara Unmask analyses into Microsoft Sentinel and puts them to work:

- **Data connector** (Codeless Connector Framework): C2 servers and finished analyses, every five minutes, with a read-only API key.
- **Analytics rules**: network sessions, DNS queries and web requests to a recovered C2 server, and analysed samples seen on devices, through ASIM, plus an informational rule for each new live C2.
- **Hunting queries**: retro hunt for past contact with C2 servers, samples on devices, shared C2 infrastructure, and live C2 servers not yet in public feeds.
- **Workbook**: C2 servers, outcomes, families, matches in your network and spend.
- **Playbooks**: add the analysis of an incident's file hashes as a comment, and import the C2 servers into Microsoft Sentinel threat intelligence as STIX 2.1 indicators.

**Prerequisites:** a Privara Unmask account ([free trial: 10 samples or one C2](https://tajapps.com/unmask/)) and an Unmask API key with the read scope from [app.tajapps.com/dashboard/unmask/api](https://app.tajapps.com/dashboard/unmask/api).

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Codeless Connector Framework (CCF)](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

b. [Azure Logic Apps](https://azure.microsoft.com/pricing/details/logic-apps/)

c. [Azure Key Vault](https://azure.microsoft.com/pricing/details/key-vault/)

d. [Threat intelligence upload API (Preview)](https://learn.microsoft.com/azure/sentinel/stix-objects-api)

e. [Advanced Security Information Model (ASIM)](https://aka.ms/AboutASIM)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Privara Unmask](../connectors/privaraunmaskccfdefinition.md)

## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) | [Privara Unmask](../connectors/privaraunmaskccfdefinition.md) | Analytics, Hunting, Workbooks |
| [`PrivaraUnmaskJobs_CL`](../tables/privaraunmaskjobs-cl.md) | [Privara Unmask](../connectors/privaraunmaskccfdefinition.md) | Hunting, Workbooks |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | - | Playbooks |

## Content Items

This solution includes **12 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 5 |
| Hunting Queries | 4 |
| Playbooks | 2 |
| Workbooks | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Privara Unmask - Android malware sample with a recovered C2 seen on a device (ASIM File Event)](../content/privara-unmask-privara-unmask-android-malware-sample-with-a-recovered-c2-seen-on-a-device-asim-file-even-54b7a9ca-c557-41e5-bb59-9e84a3a1b8b4-6d1bb654.md) | High | Execution, CommandAndControl | [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) |
| [Privara Unmask - DNS query for a recovered Android C2 domain (ASIM DNS)](../content/privara-unmask-privara-unmask-dns-query-for-a-recovered-android-c2-domain-asim-dns-972c145b-a67d-49e4-adb8-4e75e4659244-8022ec8a.md) | Medium | CommandAndControl | [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) |
| [Privara Unmask - Network connection to a recovered Android C2 IP address (ASIM Network Session)](../content/privara-unmask-privara-unmask-network-connection-to-a-recovered-android-c2-ip-address-asim-network-sessi-ea1a48ca-9d80-46f8-abd4-e696d3d02a70-60d1ec5b.md) | Medium | CommandAndControl | [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) |
| [Privara Unmask - New live Android C2 server recovered](../content/privara-unmask-privara-unmask-new-live-android-c2-server-recovered-19fbd69c-6196-4f49-a460-940176c12700-32fb24c5.md) | Informational | CommandAndControl | [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) |
| [Privara Unmask - Web request to a recovered Android C2 host (ASIM Web Session)](../content/privara-unmask-privara-unmask-web-request-to-a-recovered-android-c2-host-asim-web-session-ce8bf310-7738-4ff2-89dd-a056335c54b8-068ea0ed.md) | Medium | CommandAndControl | [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Privara Unmask - Analysed Android samples found on devices](../content/privara-unmask-privara-unmask-analysed-android-samples-found-on-devices-74484039-0b98-4fcf-9721-c8b4dab52ff9-b11d88d5.md) | Execution | [`PrivaraUnmaskJobs_CL`](../tables/privaraunmaskjobs-cl.md) |
| [Privara Unmask - Any contact with recovered Android C2 servers (retro hunt)](../content/privara-unmask-privara-unmask-any-contact-with-recovered-android-c2-servers-retro-hunt-7eefe16d-bf77-43ac-87f6-961b3dbc9f55-e6823b9e.md) | CommandAndControl | [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) |
| [Privara Unmask - C2 servers shared by several samples or families](../content/privara-unmask-privara-unmask-c2-servers-shared-by-several-samples-or-families-f99e6fba-bd44-419f-9708-b34a99bcf75e-e52435e6.md) | CommandAndControl | [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) |
| [Privara Unmask - Live C2 servers not yet in public threat feeds](../content/privara-unmask-privara-unmask-live-c2-servers-not-yet-in-public-threat-feeds-e42c8376-46b4-47a5-9eff-4af76c010a47-e252f858.md) | CommandAndControl | [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [PrivaraUnmask](../content/privara-unmask-privaraunmask-3dacf0ab.md) | - | [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md)<br>[`PrivaraUnmaskJobs_CL`](../tables/privaraunmaskjobs-cl.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Enrich incident with Privara Unmask](../content/privara-unmask-enrich-incident-with-privara-unmask-3845769c.md) | When an incident is created, looks up every SHA-256 file hash on the incident in your Privara Unmask... | - |
| [Import Privara Unmask C2 to Threat Intelligence](../content/privara-unmask-import-privara-unmask-c2-to-threat-intelligence-124acd81.md) | Every hour, reads the C2 servers that Privara Unmask recovered from your finished analyses (GET /ind... | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                              |
|-------------|--------------------------------|-----------------------------------------------------------------|
| 3.2.3       | 04-12-2026                     | **Workbook**: the overview tiles now add up to "Samples analysed" (new tile "Not completed", analyses that did not complete and are not charged), and the spend tile also shows how many C2 results were at no charge. |
| 3.2.2       | 04-12-2026                     | Initial release: Privara Unmask data connector (Codeless Connector Framework, tables `PrivaraUnmaskIndicators_CL` and `PrivaraUnmaskJobs_CL`), 5 analytics rules (ASIM network session, DNS, web session and file event matches, new live C2), 4 hunting queries, the **Privara Unmask** workbook, and 2 playbooks (incident enrichment by SHA-256, C2 import to threat intelligence with the Upload STIX Objects API). A C2 recovered as a dead-drop URL on a shared service (for example a Telegram channel) matches only that exact URL, never the shared host. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

