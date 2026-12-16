# Silent Push for Microsoft Sentinel

*Solution: SilentPush*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/SilentPush.svg" alt="SilentPush Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | SilentPush |
| **Support Tier** | Partner |
| **Support Link** | [https://www.silentpush.com](https://www.silentpush.com) |
| **Categories** | Security - Threat Intelligence,Security - Automation (SOAR) |
| **Version** | 3.2.0 |
| **Author** | SilentPush - support@silentpush.com |
| **First Published** | 2026-08-20 |
| **Last Updated** | 2026-12-11 |
| **Solution Folder** | [SilentPush](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SilentPush) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/silentpushinc1618175309468.azure-sentinel-solution-silentpush) · Popularity: ⚪ Very Low (0%) |

The Silent Push platform focuses on proactive threat intelligence and threat hunting. It offers a comprehensive view of global internet-facing infrastructure, helping organizations detect and counteract cyber threats before they manifest.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [SilentPush Feeds](../connectors/silentpushfeedsconnectordefinition.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SLP_Feeds_CL`](../tables/slp-feeds-cl.md) | [SilentPush Feeds](../connectors/silentpushfeedsconnectordefinition.md) | - |

## Content Items

This solution includes **4 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 4 |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SilentPush-DomainExportEnrichment-Full](../content/silentpush-silentpush-domainexportenrichment-full-12dc3b20.md) | Silent Push domains export with enrichment and TI upload. Flow: Every 24 hours -> Export (needs user... | - |
| [SilentPush-DomainExportEnrichment-Sample](../content/silentpush-silentpush-domainexportenrichment-sample-a0489986.md) | Silent Push domains export with enrichment. Flow: Every 24 hours -> Export (needs user input) -> Enr... | - |
| [SilentPush-IPExportEnrichment-Full](../content/silentpush-silentpush-ipexportenrichment-full-dc1b4017.md) | Silent Push IPs export with enrichment and TI upload. Flow: Every 24 hours -> Export (needs user inp... | - |
| [SilentPush-IPExportEnrichment-Sample](../content/silentpush-silentpush-ipexportenrichment-sample-c4239c43.md) | Silent Push IPs export with enrichment. Flow: Every 24 hours -> Export (needs user input) -> Enrich ... | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
| ---|---|---|
| 3.2.0 | 01-12-2026 | Feeds data connector now supports multiple feeds: add each feed export from the connector page (one poller per feed, all writing to SLP_Feeds_CL). Data source is now required. |
| 3.1.3 | 23-11-2026 | Fixed the data connector error "total retention 30 is smaller than the retention 90" (the table now uses the workspace retention). Fixed "Create playbook" errors for the Full playbooks. SLP_Feeds_CL numeric, boolean and date columns now use proper types. |
| 3.1.2 | 10-11-2026 | Feeds data connector now polls once every 24 hours. Fixed the Marketplace install error about an empty location. Export playbooks no longer use a fixed export: choose the export_category and file_name in the Export action before enabling. |
| 3.1.1 | 04-11-2026 | Added custom connector "deploy it first" link. Fixed errors when creating the Full playbooks from templates. |
| 3.1.0 | 16-09-2026 | Added SilentPush Feeds Data Connector (Codeless/CCP) to ingest Silent Push threat-intel feed exports into SLP_Feeds_CL. |
| 3.0.0 | 20-08-2026 | Initial solution release. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

