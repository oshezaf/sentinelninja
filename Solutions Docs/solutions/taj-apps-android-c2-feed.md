# TAJ APPS Android C2 Feed

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/TajAppsAndroidC2Feed.svg" alt="TAJ APPS Android C2 Feed Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | TAJ APPS |
| **Support Tier** | Partner |
| **Support Link** | [https://tajapps.com/feed/](https://tajapps.com/feed/) |
| **Categories** | Security - Threat Intelligence,Security - Threat Protection |
| **Version** | 3.3.0 |
| **Author** | TAJ APPS - support@tajapps.com |
| **First Published** | 2026-12-09 |
| **Last Updated** | 2026-12-16 |
| **Solution Folder** | [TAJ APPS Android C2 Feed](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/tajapps.azure-sentinel-solution-tajappsandroidc2feed) · Popularity: ⚪ Very Low (0%) |

The **[Android Malware C2 Threat Intelligence Feed](https://tajapps.com/feed/)** by TAJ APPS delivers command-and-control (C2) servers of Android malware, recovered by detonating each sample in a sandbox on virtual devices that look like real phones, together with the sites that hand out the malware (delivery sites) and the SHA-256 of each APK (payloads), linked into campaigns with the countries and brands they target. Each C2 carries the malware family, a confidence score, first and last seen times, whether the C2 answered at discovery, the SHA-256 of the sample and how many samples share it. A C2 that was on none of the public lists TAJ APPS checks (abuse.ch ThreatFox, URLhaus and Feodo Tracker) when TAJ APPS found it is marked **first found by TAJ APPS**. The C2s TAJ APPS finds first, and the APK hashes, reach subscribers 7 days before TAJ APPS publishes them on abuse.ch ThreatFox and MalwareBazaar; delivery sites are shared at once. Shared infrastructure is filtered out and false positives are revoked within one hour. A historical collection of dead C2s is included free with every plan, for hunting only.

This solution puts the feed to work in Microsoft Sentinel:

- **Data connector** (Codeless Connector Framework): the live and historical collections into `TajAppsAndroidC2_CL` and `TajAppsAndroidC2Historical_CL` with a feed API key. The recommended primary path, the threat intelligence push into `ThreatIntelIndicators`, is set up on [app.tajapps.com](https://app.tajapps.com/dashboard/c2feed) with one admin consent.
- **Analytics rules**: network sessions, DNS queries and web requests (ASIM), Microsoft Defender for Endpoint network events and CommonSecurityLog firewall and proxy events that reach a live feed C2, severity from the feed confidence, plus a fallback rule on the feed table; a user or device that reached a delivery site (including email link clicks), an email that carries a link to one, the APK seen on a device or as an email attachment, and a new delivery site that impersonates your own brand (watchlist `TajAppsBrandWatch`). Historical indicators are never used in rules.
- **Hunting queries**: hits by family, new C2s of the last 24 hours, sources contacting several families, a 30-day retro hunt, top families, non-standard ports, delivery site to C2 chains seen in your environment, contacts by target country and by brand, sister sites of contacted delivery sites, new delivery sites for your countries, and three historical hunting queries (90-day retro hunt, revived C2s, historical hits by family).
- **Workbook**: feed health and delivery status (including how many live C2s were first found by TAJ APPS), matches in your environment, top families, live indicators, delivery sites, campaigns (delivery site, payload, C2), countries and brands, and a historical tab for hunting.
- **Playbook**: enrich an incident with the feed record and campaign chain of its IP, domain, URL and file hash entities; optional Microsoft Defender for Endpoint step for C2s and delivery sites, off by default.
- **Parsers**: `TajAppsAndroidC2`, `TajAppsAndroidC2Delivery`, `TajAppsAndroidC2Historical` and `TajAppsAndroidC2Indicators`.

**Prerequisites:** a subscription to the Android Malware C2 Threat Intelligence Feed in Microsoft Marketplace (free trial available) and a feed API key from [app.tajapps.com/dashboard/c2feed](https://app.tajapps.com/dashboard/c2feed).

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Codeless Connector Framework (CCF)](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

b. [Threat intelligence upload API (Preview)](https://learn.microsoft.com/azure/sentinel/stix-objects-api), used by TAJ APPS for the push

c. [Advanced Security Information Model (ASIM)](https://aka.ms/AboutASIM)

d. [Azure Logic Apps](https://azure.microsoft.com/pricing/details/logic-apps/)

e. [Azure Key Vault](https://azure.microsoft.com/pricing/details/key-vault/)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [TAJ APPS Android C2 Feed](../connectors/tajappsandroidc2feedccfdefinition.md)

## Tables Used

This solution uses **10 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | - | Analytics |
| [`DeviceFileEvents`](../tables/devicefileevents.md) | - | Analytics |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | - | Analytics, Hunting |
| [`EmailAttachmentInfo`](../tables/emailattachmentinfo.md) | - | Analytics |
| [`EmailEvents`](../tables/emailevents.md) | - | Analytics |
| [`EmailUrlInfo`](../tables/emailurlinfo.md) | - | Analytics |
| [`TajAppsAndroidC2Historical_CL`](../tables/tajappsandroidc2historical-cl.md) | [TAJ APPS Android C2 Feed](../connectors/tajappsandroidc2feedccfdefinition.md) | Hunting, Workbooks |
| [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md) | [TAJ APPS Android C2 Feed](../connectors/tajappsandroidc2feedccfdefinition.md) | Analytics, Hunting, Workbooks |
| [`ThreatIntelObjects`](../tables/threatintelobjects.md) | - | Analytics, Hunting, Workbooks |
| [`UrlClickEvents`](../tables/urlclickevents.md) | - | Analytics |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | - | Analytics, Hunting, Workbooks |

## Content Items

This solution includes **30 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Hunting Queries | 14 |
| Analytic Rules | 10 |
| Parsers | 4 |
| Workbooks | 1 |
| Playbooks | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [TAJ APPS Android C2 Feed - Android malware APK seen on a device or in an email attachment](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-android-malware-apk-seen-on-a-device-or-in-an-email-at-a8060d02-c089-4b26-93f0-e998279af9b3-6517e898.md) | Medium | Execution, InitialAccess | [`DeviceFileEvents`](../tables/devicefileevents.md)<br>[`EmailAttachmentInfo`](../tables/emailattachmentinfo.md)<br>[`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>[`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Contact with an Android malware C2 from the feed table (ASIM, fallback)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contact-with-an-android-malware-c2-from-the-feed-table-490933e4-17ed-4854-86b9-4f0920b618b0-31b7ef0b.md) | Medium | CommandAndControl | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - DNS query for an Android malware C2 domain (ASIM DNS)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-dns-query-for-an-android-malware-c2-domain-asim-dns-4a8e21b6-0062-464f-8b69-fd464ba6f503-b782180f.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Device connected to an Android malware C2 (Microsoft Defender for Endpoint)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-device-connected-to-an-android-malware-c2-microsoft-de-211c9f0e-9d81-4817-8476-8864577804c9-c38e875d.md) | Medium | CommandAndControl | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Email with a link to an Android malware delivery site](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-email-with-a-link-to-an-android-malware-delivery-site-37256e88-625b-4633-9d71-d1e6e87adae3-07f9adab.md) | Medium | InitialAccess | [`EmailEvents`](../tables/emailevents.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md)<br>[`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Firewall or proxy traffic to an Android malware C2 (CommonSecurityLog)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-firewall-or-proxy-traffic-to-an-android-malware-c2-com-082a0271-c18a-44da-96ee-73a74308007a-fafa0cdb.md) | Medium | CommandAndControl | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Network connection to an Android malware C2 IP address (ASIM Network Session)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-network-connection-to-an-android-malware-c2-ip-address-879be53c-3527-4d27-bb80-4d2cc73bc2a7-6dbf550b.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - New Android malware delivery site impersonating your brand (watchlist)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-new-android-malware-delivery-site-impersonating-your-b-b19199bf-f8d3-477b-9fd0-37938d54d69e-b4c95393.md) | Medium | ResourceDevelopment, InitialAccess | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - User or device reached an Android malware delivery site](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-user-or-device-reached-an-android-malware-delivery-sit-3923ef28-a329-4d8c-bec0-17229cc21a3d-921c3b02.md) | Medium | InitialAccess, Execution | [`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>[`UrlClickEvents`](../tables/urlclickevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Web request to an Android malware C2 URL or domain (ASIM Web Session)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-web-request-to-an-android-malware-c2-url-or-domain-asi-5385c772-79d7-49b0-be86-2f94d50c55af-18877690.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [TAJ APPS Android C2 Feed (historical) - Historical Android C2 hits by malware family](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-historical-historical-android-c2-hits-by-malware-famil-563bbf17-5016-4f1f-88f4-7b3da0f9d598-a3dd2d75.md) | CommandAndControl | [`TajAppsAndroidC2Historical_CL`](../tables/tajappsandroidc2historical-cl.md) |
| [TAJ APPS Android C2 Feed (historical) - Retro hunt of devices that contacted a historical Android C2 in the last 90 days](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-historical-retro-hunt-of-devices-that-contacted-a-hist-2e0675ff-b833-4286-9f66-6b36b74fde18-9537c17b.md) | CommandAndControl | [`TajAppsAndroidC2Historical_CL`](../tables/tajappsandroidc2historical-cl.md) |
| [TAJ APPS Android C2 Feed (historical) - Revived Android C2s and who contacted them before and after](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-historical-revived-android-c2s-and-who-contacted-them--b50fd50c-f00b-4495-b6bb-649ef6a75311-73cf7bbd.md) | CommandAndControl | [`TajAppsAndroidC2Historical_CL`](../tables/tajappsandroidc2historical-cl.md)<br>[`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md) |
| [TAJ APPS Android C2 Feed - Android C2 hits by malware family](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-android-c2-hits-by-malware-family-06ce7419-32b4-426e-85a5-c9100884ff07-53954ab1.md) | CommandAndControl | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Contact with Android C2s on non-standard ports](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contact-with-android-c2s-on-non-standard-ports-e584d03e-df4b-4733-b96b-c47cd02c269c-2d2a0e40.md) | CommandAndControl | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Contacts with Android malware infrastructure by impersonated brand](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contacts-with-android-malware-infrastructure-by-impers-7a0aec4e-1904-47ac-b969-52962b39eb5c-fb5e2d81.md) | InitialAccess, CommandAndControl | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Contacts with Android malware infrastructure by target country](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contacts-with-android-malware-infrastructure-by-target-ba1b2ede-ef0b-47e7-ab4c-2d091303b3cf-29c7657b.md) | InitialAccess, CommandAndControl | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Delivery site to C2 chains seen in your environment](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-delivery-site-to-c2-chains-seen-in-your-environment-7fc6bc10-9b35-4378-84e7-103b03f405d4-165013cc.md) | InitialAccess, CommandAndControl | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>[`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - New Android C2s of the last 24 hours and any contact with them](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-new-android-c2s-of-the-last-24-hours-and-any-contact-w-241cca81-863d-43dc-bbcc-fe923f0b69a2-5e3a10da.md) | CommandAndControl | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - New Android malware delivery sites of the last 24 hours for your countries](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-new-android-malware-delivery-sites-of-the-last-24-hour-ab084f4f-25d8-4432-83a0-b2bcb101cd82-6d5f4ed9.md) | InitialAccess, ResourceDevelopment | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Retro hunt of contact with Android C2s in the last 30 days](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-retro-hunt-of-contact-with-android-c2s-in-the-last-30--2a296f97-12fd-450c-b974-85f866de747b-c823a531.md) | CommandAndControl | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Sister sites of Android malware delivery sites contacted from your network](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-sister-sites-of-android-malware-delivery-sites-contact-5a4e1b19-5364-42f9-b0fe-1d5b84ebf593-4732bc7a.md) | InitialAccess, ResourceDevelopment | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>[`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Sources contacting C2s of several Android malware families](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-sources-contacting-c2s-of-several-android-malware-fami-9f5d0ea8-e445-4fee-9b15-1f6052386574-0c24a9a7.md) | CommandAndControl | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [TAJ APPS Android C2 Feed - Top Android malware families in the feed](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-top-android-malware-families-in-the-feed-5f952e43-f55d-4473-b2b7-ff2c931394a1-288e32c7.md) | CommandAndControl | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [TajAppsAndroidC2Feed](../content/taj-apps-android-c2-feed-tajappsandroidc2feed-87467840.md) | - | [`TajAppsAndroidC2Historical_CL`](../tables/tajappsandroidc2historical-cl.md)<br>[`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md)<br>[`ThreatIntelObjects`](../tables/threatintelobjects.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Enrich incident with the TAJ APPS Android C2 Feed](../content/taj-apps-android-c2-feed-enrich-incident-with-the-taj-apps-android-c2-feed-9f35ff81.md) | When an incident is created, looks up every IP address, domain, URL and file hash entity of the inci... | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [TajAppsAndroidC2](../parsers/tajappsandroidc2.md) | - | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md) *(read)* |
| [TajAppsAndroidC2Delivery](../parsers/tajappsandroidc2delivery.md) | - | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |
| [TajAppsAndroidC2Historical](../parsers/tajappsandroidc2historical.md) | - | [`TajAppsAndroidC2Historical_CL`](../tables/tajappsandroidc2historical-cl.md) *(read)* |
| [TajAppsAndroidC2Indicators](../parsers/tajappsandroidc2indicators.md) | - | [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md) *(read)*<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                              |
|-------------|--------------------------------|-----------------------------------------------------------------|
| 3.3.0       | 10-12-2026                     | Initial release: data connector (Codeless Connector Framework), 10 analytics rules, 14 hunting queries, a workbook, 4 parsers and an incident enrichment playbook. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

