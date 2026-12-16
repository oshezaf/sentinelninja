# FileWall® for Microsoft 365 — Microsoft Sentinel Connector

*Solution: Filewall for Microsoft 365*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/filewall-logo.svg" alt="Filewall for Microsoft 365 Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Filewall |
| **Support Tier** | Partner |
| **Support Link** | [https://www.odi-x.com/contact-filewall-support/](https://www.odi-x.com/contact-filewall-support/) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.1.0 |
| **Author** | Filewall - support@filewall.com |
| **First Published** | 2026-01-06 |
| **Last Updated** | 2026-11-13 |
| **Solution Folder** | [Filewall for Microsoft 365](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Filewall%20for%20Microsoft%20365) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/odix.azure-sentinel-solution-filewallm365) · Popularity: ⚪ Very Low (0%) |

Filewall for Microsoft 365 solution installs a Codeless (CCF/CLv2) connector that ingests Filewall activity logs for Exchange, SharePoint, OneDrive and Teams into custom tables. It also installs parsers, a workbook, analytics rules that alert on malicious and suspicious files by verdict, and rules and hunting queries that correlate Filewall file hashes with Microsoft Defender for Endpoint device file events.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Filewall for Microsoft 365](../connectors/filewallm365.md)

## Tables Used

This solution uses **3 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`DeviceFileEvents`](../tables/devicefileevents.md) | - | Analytics, Hunting |
| [`FilewallExchange_CL`](../tables/filewallexchange-cl.md) | [Filewall for Microsoft 365](../connectors/filewallm365.md) | Analytics, Hunting, Workbooks |
| [`FilewallFile_CL`](../tables/filewallfile-cl.md) | [Filewall for Microsoft 365](../connectors/filewallm365.md) | Analytics, Workbooks |

## Content Items

This solution includes **8 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 3 |
| Parsers | 3 |
| Hunting Queries | 1 |
| Workbooks | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Filewall - File Filewall blocked as malicious or suspicious seen on a device](../content/filewall-for-microsoft-365-filewall-file-filewall-blocked-as-malicious-or-suspicious-seen-on-a-device-c75ef60d-c480-42ce-9dcf-5806bbec8e4a-14a84160.md) | High | Execution | [`DeviceFileEvents`](../tables/devicefileevents.md)<br>[`FilewallExchange_CL`](../tables/filewallexchange-cl.md) |
| [Filewall - Malicious or suspicious email attachment blocked](../content/filewall-for-microsoft-365-filewall-malicious-or-suspicious-email-attachment-blocked-9b784b65-2d16-4c9f-9f59-2a5d4c659f42-75602ce2.md) | High | InitialAccess | [`FilewallExchange_CL`](../tables/filewallexchange-cl.md) |
| [Filewall - Malicious or suspicious file blocked in SharePoint, OneDrive or Teams](../content/filewall-for-microsoft-365-filewall-malicious-or-suspicious-file-blocked-in-sharepoint,-onedrive-or-team-86e7f6fd-5c29-4a3a-bced-3eca3fb0c621-34209432.md) | High | LateralMovement | [`FilewallFile_CL`](../tables/filewallfile-cl.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Filewall - Original of a file Filewall sanitized seen on a device](../content/filewall-for-microsoft-365-filewall-original-of-a-file-filewall-sanitized-seen-on-a-device-5eec737b-2efd-4aa4-b2a7-3be10b62ddc2-253b8cfb.md) | Execution | [`DeviceFileEvents`](../tables/devicefileevents.md)<br>[`FilewallExchange_CL`](../tables/filewallexchange-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Filewall for Microsoft 365 - Overview](../content/filewall-for-microsoft-365-filewall-for-microsoft-365-overview-9da1333c.md) | Unified visibility for Exchange, SharePoint, OneDrive and Teams using Filewall log data. | [`FilewallExchange_CL`](../tables/filewallexchange-cl.md)<br>[`FilewallFile_CL`](../tables/filewallfile-cl.md) |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [FilewallM365EmailAttachmentEvent](../parsers/filewallm365emailattachmentevent.md) | - | - |
| [FilewallM365ExchangeEvent](../parsers/filewallm365exchangeevent.md) | - | [`FilewallExchange_CL`](../tables/filewallexchange-cl.md) *(read)* |
| [FilewallM365FileEvent](../parsers/filewallm365fileevent.md) | - | [`FilewallFile_CL`](../tables/filewallfile-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|------------|-------------------------------|--------------------|
| 3.1.0      | 06-11-2026                    | Analytic rules alert by Filewall verdict (malware High, suspicious Medium) with file hash, mailbox, message and account entities. New analytic rule and hunting query correlate blocked files with Defender for Endpoint DeviceFileEvents. New parser FilewallM365EmailAttachmentEvent. New columns direction, source_folder, internet_message_id and report_url. |
| 3.0.0      | 20-01-2026                    | Includes all CCF connector definitions and configurations. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

