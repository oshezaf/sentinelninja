# Digital Guardian Data Loss Prevention Solution

*Solution: Digital Guardian Data Loss Prevention*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Digital Guardian Data Loss Prevention Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Information Protection |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2021-07-23 |
| **Last Updated** | 2026-11-05 |
| **Solution Folder** | [Digital Guardian Data Loss Prevention](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Digital%20Guardian%20Data%20Loss%20Prevention) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-digitalguardiandlp) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Syslog](syslog.md) |

The [Digital Guardian Data Loss Prevention (DLP)](https://digitalguardian.com/platform-overview) data connector provides the capability to ingest Digital Guardian DLP logs into Microsoft Sentinel.

 This solution is dependent on the Syslog solution containing the Syslog via AMA connector to collect the logs. The Syslog solution will be installed as part of this solution installation. 

 **NOTE**: Microsoft recommends installation of Syslog via AMA Connector.Legacy connector uses the Log Analytics agent which were deprecated on **Aug 31, 2024.** Using MMA and AMA on same machine can cause log duplication and extra ingestion cost [more details](https://learn.microsoft.com/en-us/azure/sentinel/ama-migrate).

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [Syslog](syslog.md) |

## Data Connectors

This solution has **1 discovered data connector(s)⚠️** (not in Solution definition):

- [[Deprecated] Digital Guardian Data Loss Prevention](../connectors/digitalguardiandlp.md) ⚠️

Connectors from dependency solutions:

- [Syslog via Legacy Agent](../connectors/syslog.md) *(dependency on [Syslog](syslog.md))*
- [Syslog via AMA](../connectors/syslogama.md) *(dependency on [Syslog](syslog.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`Syslog`](../tables/syslog.md) | [Syslog via AMA](../connectors/syslogama.md) (dependency), [Syslog via Legacy Agent](../connectors/syslog.md) (dependency), [[Deprecated] Digital Guardian Data Loss Prevention](../connectors/digitalguardiandlp.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |

## Content Items

This solution includes **33 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 10 |
| Custom Detection | 10 |
| Hunting Queries | 10 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Digital Guardian - Bulk exfiltration to external domain](../content/digital-guardian-data-loss-prevention-digital-guardian-bulk-exfiltration-to-external-domain-5f75a873-b524-4ba5-a3b8-2c20db517148-16d27910.md) | Medium | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Exfiltration to external domain](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-external-domain-a19885c8-1e44-47e3-81df-d1d109f5c92d-fb713a44.md) | Medium | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Exfiltration to online fileshare](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-online-fileshare-f7b6ddef-c1e9-46f0-8539-dbba7fb8a5b8-696301bd.md) | High | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Exfiltration to private email](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-private-email-edead9b5-243a-466b-ae78-2dae32ab1117-71788af9.md) | High | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Exfiltration using DNS protocol](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-using-dns-protocol-39e25deb-49bb-4cdb-89c1-c466d596e2bd-9c7b7098.md) | High | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Incident with not blocked action](../content/digital-guardian-data-loss-prevention-digital-guardian-incident-with-not-blocked-action-07bca129-e7d6-4421-b489-32abade0b6a7-499ad258.md) | High | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Multiple incidents from user](../content/digital-guardian-data-loss-prevention-digital-guardian-multiple-incidents-from-user-e8901dac-2549-4948-b793-5197a5ed697a-e1d240c6.md) | High | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Possible SMTP protocol abuse](../content/digital-guardian-data-loss-prevention-digital-guardian-possible-smtp-protocol-abuse-a374a933-f6c4-4200-8682-70402a9054dd-001679b1.md) | High | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Sensitive data transfer over insecure channel](../content/digital-guardian-data-loss-prevention-digital-guardian-sensitive-data-transfer-over-insecure-channel-b52cda18-c1af-40e5-91f3-1fcbf9fa267e-0175d970.md) | Medium | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Unexpected protocol](../content/digital-guardian-data-loss-prevention-digital-guardian-unexpected-protocol-a14f2f95-bbd2-4036-ad59-e3aff132b296-acbf8917.md) | High | Exfiltration | [`Syslog`](../tables/syslog.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Digital Guardian - Bulk exfiltration to external domain](../content/digital-guardian-data-loss-prevention-digital-guardian-bulk-exfiltration-to-external-domain-xdr-5f75a873-b524-4ba5-a3b8-2c20db517148-0ea467c6.md) | 'Detects bulk exfiltration to external domain.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [Digital Guardian - Exfiltration to external domain](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-external-domain-xdr-a19885c8-1e44-47e3-81df-d1d109f5c92d-e8f7fa89.md) | 'Detects exfiltration to external domain.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [Digital Guardian - Exfiltration to online fileshare](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-online-fileshare-xdr-f7b6ddef-c1e9-46f0-8539-dbba7fb8a5b8-fb39a0e4.md) | 'Detects exfiltration to online fileshare.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [Digital Guardian - Exfiltration to private email](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-private-email-xdr-edead9b5-243a-466b-ae78-2dae32ab1117-fc49b300.md) | 'Detects exfiltration to private email.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [Digital Guardian - Exfiltration using DNS protocol](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-using-dns-protocol-xdr-39e25deb-49bb-4cdb-89c1-c466d596e2bd-fef624b5.md) | 'Detects exfiltration using DNS protocol.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [Digital Guardian - Incident with not blocked action](../content/digital-guardian-data-loss-prevention-digital-guardian-incident-with-not-blocked-action-xdr-07bca129-e7d6-4421-b489-32abade0b6a7-07970f3e.md) | 'Detects when incident has not block action.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [Digital Guardian - Multiple incidents from user](../content/digital-guardian-data-loss-prevention-digital-guardian-multiple-incidents-from-user-xdr-e8901dac-2549-4948-b793-5197a5ed697a-01bfe433.md) | 'Detects multiple incidents from user.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [Digital Guardian - Possible SMTP protocol abuse](../content/digital-guardian-data-loss-prevention-digital-guardian-possible-smtp-protocol-abuse-xdr-a374a933-f6c4-4200-8682-70402a9054dd-1a0c0b39.md) | 'Detects possible SMTP protocol abuse.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [Digital Guardian - Sensitive data transfer over insecure channel](../content/digital-guardian-data-loss-prevention-digital-guardian-sensitive-data-transfer-over-insecure-channel-xdr-b52cda18-c1af-40e5-91f3-1fcbf9fa267e-c918e8e5.md) | 'Detects sensitive data transfer over insecure channel.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [Digital Guardian - Unexpected protocol](../content/digital-guardian-data-loss-prevention-digital-guardian-unexpected-protocol-xdr-a14f2f95-bbd2-4036-ad59-e3aff132b296-0f43ac58.md) | 'Detects RDP protocol usage for data transfer which is not common.' | [`Syslog`](../tables/syslog.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Digital Guardian - Files sent by users](../content/digital-guardian-data-loss-prevention-digital-guardian-files-sent-by-users-66dd7ab7-bbc0-48b7-a3b9-4e71e610df48-fff8bb41.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Incident domains](../content/digital-guardian-data-loss-prevention-digital-guardian-incident-domains-444c91d4-e4b8-4adc-9b05-61fe908441b8-770c2898.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Insecure file transfer sources](../content/digital-guardian-data-loss-prevention-digital-guardian-insecure-file-transfer-sources-196930a4-bd79-4800-b2bb-582a8f1c8dd4-173dbc52.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Inspected files](../content/digital-guardian-data-loss-prevention-digital-guardian-inspected-files-e459b709-55f7-48b6-8afc-0ae1062d3584-7b579b48.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - New incidents](../content/digital-guardian-data-loss-prevention-digital-guardian-new-incidents-ae482a2c-b4e7-46fc-aeb7-744f7aad27ea-17962b79.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Rare Urls](../content/digital-guardian-data-loss-prevention-digital-guardian-rare-urls-b9a69da9-1ca0-4e09-a24f-5d88d57e0402-94010434.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Rare destination ports](../content/digital-guardian-data-loss-prevention-digital-guardian-rare-destination-ports-82cba92e-fe2f-4bba-9b46-647040b24090-ebe03fc4.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Rare network protocols](../content/digital-guardian-data-loss-prevention-digital-guardian-rare-network-protocols-8ab2f0db-baa1-495c-a8dd-718b81d0b8c7-37c677d6.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Urls used](../content/digital-guardian-data-loss-prevention-digital-guardian-urls-used-310433ca-67aa-406d-bbdf-c167a474b0a0-6a1b384a.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Digital Guardian - Users' incidents](../content/digital-guardian-data-loss-prevention-digital-guardian-users'-incidents-83d5652c-025c-4cee-9f33-3bc114648859-8c54f914.md) | Exfiltration | [`Syslog`](../tables/syslog.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [DigitalGuardian](../content/digital-guardian-data-loss-prevention-digitalguardian-b2733981.md) | - | [`Syslog`](../tables/syslog.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [DigitalGuardianDLP](../content/digital-guardian-data-loss-prevention-digitalguardiandlp-b40bc47b-5abb-5374-9b55-e548fff5a3d2-aef4a3ff.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [DigitalGuardianDLPEvent](../parsers/digitalguardiandlpevent.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                        |
|-------------|--------------------------------|-------------------------------------------------------------------------------------------|
| 3.2.2       | 01-11-2026                     | Added Microsoft Defender XDR **Custom Detections** and **Workbook** migration support.    |
| 3.0.2       | 26-12-2024                     | Removed Deprecated **Data connector**                                                     |
| 3.0.1       | 25-07-2024                     | Deprecating data connectors                                                               |
| 3.0.0       | 09-10-2023                     | Fixed KQL validation failure in **Hunting Query** (Digital Guardian - Users incidents)    |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

