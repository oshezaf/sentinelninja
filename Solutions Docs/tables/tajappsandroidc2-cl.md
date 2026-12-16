# TajAppsAndroidC2_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (35 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/TajAppsAndroidC2_CL.json)

| Column Name | Type |
|:------------|:-----|
| Brands | dynamic |
| Collection | string |
| Confidence | int |
| Defanged | string |
| Family | string |
| FirstSeen | datetime |
| Host | string |
| HostType | string |
| IndicatorClass | string |
| IndicatorId | string |
| Labels | dynamic |
| LastSeen | datetime |
| Links | dynamic |
| LiveAtDiscovery | bool |
| Malpedia | string |
| ModifiedAt | datetime |
| PollType | string |
| Port | int |
| Protocol | string |
| PubliclyKnown | bool |
| PublishedAt | datetime |
| Revived | bool |
| Revoked | bool |
| SamplesCount | int |
| SampleSHA256 | string |
| State | string |
| StixId | string |
| TargetCountries | dynamic |
| ThreatFoxIocId | string |
| TimeGenerated | datetime |
| TLP | string |
| ValidFrom | datetime |
| ValidUntil | datetime |
| Value | string |
| ValueType | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [TAJ APPS Android C2 Feed](../connectors/tajappsandroidc2feedccfdefinition.md) |  |

---

## Content Items Using This Table (18)

### Analytic Rules (5)

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TAJ APPS Android C2 Feed - Android malware APK seen on a device or in an email attachment](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-android-malware-apk-seen-on-a-device-or-in-an-email-at-a8060d02-c089-4b26-93f0-e998279af9b3-6517e898.md) |  |
| [TAJ APPS Android C2 Feed - Contact with an Android malware C2 from the feed table (ASIM, fallback)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contact-with-an-android-malware-c2-from-the-feed-table-490933e4-17ed-4854-86b9-4f0920b618b0-31b7ef0b.md) |  |
| [TAJ APPS Android C2 Feed - Email with a link to an Android malware delivery site](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-email-with-a-link-to-an-android-malware-delivery-site-37256e88-625b-4633-9d71-d1e6e87adae3-07f9adab.md) |  |
| [TAJ APPS Android C2 Feed - New Android malware delivery site impersonating your brand (watchlist)](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-new-android-malware-delivery-site-impersonating-your-b-b19199bf-f8d3-477b-9fd0-37938d54d69e-b4c95393.md) |  |
| [TAJ APPS Android C2 Feed - User or device reached an Android malware delivery site](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-user-or-device-reached-an-android-malware-delivery-sit-3923ef28-a329-4d8c-bec0-17229cc21a3d-921c3b02.md) |  |

### Hunting Queries (12)

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [TAJ APPS Android C2 Feed (historical) - Revived Android C2s and who contacted them before and after](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-historical-revived-android-c2s-and-who-contacted-them--b50fd50c-f00b-4495-b6bb-649ef6a75311-73cf7bbd.md) |  |
| [TAJ APPS Android C2 Feed - Android C2 hits by malware family](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-android-c2-hits-by-malware-family-06ce7419-32b4-426e-85a5-c9100884ff07-53954ab1.md) |  |
| [TAJ APPS Android C2 Feed - Contact with Android C2s on non-standard ports](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contact-with-android-c2s-on-non-standard-ports-e584d03e-df4b-4733-b96b-c47cd02c269c-2d2a0e40.md) |  |
| [TAJ APPS Android C2 Feed - Contacts with Android malware infrastructure by impersonated brand](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contacts-with-android-malware-infrastructure-by-impers-7a0aec4e-1904-47ac-b969-52962b39eb5c-fb5e2d81.md) |  |
| [TAJ APPS Android C2 Feed - Contacts with Android malware infrastructure by target country](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-contacts-with-android-malware-infrastructure-by-target-ba1b2ede-ef0b-47e7-ab4c-2d091303b3cf-29c7657b.md) |  |
| [TAJ APPS Android C2 Feed - Delivery site to C2 chains seen in your environment](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-delivery-site-to-c2-chains-seen-in-your-environment-7fc6bc10-9b35-4378-84e7-103b03f405d4-165013cc.md) |  |
| [TAJ APPS Android C2 Feed - New Android C2s of the last 24 hours and any contact with them](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-new-android-c2s-of-the-last-24-hours-and-any-contact-w-241cca81-863d-43dc-bbcc-fe923f0b69a2-5e3a10da.md) |  |
| [TAJ APPS Android C2 Feed - New Android malware delivery sites of the last 24 hours for your countries](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-new-android-malware-delivery-sites-of-the-last-24-hour-ab084f4f-25d8-4432-83a0-b2bcb101cd82-6d5f4ed9.md) |  |
| [TAJ APPS Android C2 Feed - Retro hunt of contact with Android C2s in the last 30 days](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-retro-hunt-of-contact-with-android-c2s-in-the-last-30--2a296f97-12fd-450c-b974-85f866de747b-c823a531.md) |  |
| [TAJ APPS Android C2 Feed - Sister sites of Android malware delivery sites contacted from your network](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-sister-sites-of-android-malware-delivery-sites-contact-5a4e1b19-5364-42f9-b0fe-1d5b84ebf593-4732bc7a.md) |  |
| [TAJ APPS Android C2 Feed - Sources contacting C2s of several Android malware families](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-sources-contacting-c2s-of-several-android-malware-fami-9f5d0ea8-e445-4fee-9b15-1f6052386574-0c24a9a7.md) |  |
| [TAJ APPS Android C2 Feed - Top Android malware families in the feed](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-top-android-malware-families-in-the-feed-5f952e43-f55d-4473-b2b7-ff2c931394a1-288e32c7.md) |  |

### Workbooks (1)

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [TajAppsAndroidC2Feed](../content/taj-apps-android-c2-feed-tajappsandroidc2feed-87467840.md) |  |

## Parsers Using This Table (3)

### Other Parsers (3)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [TajAppsAndroidC2](../parsers/tajappsandroidc2.md) | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |  |
| [TajAppsAndroidC2Delivery](../parsers/tajappsandroidc2delivery.md) | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |  |
| [TajAppsAndroidC2Indicators](../parsers/tajappsandroidc2indicators.md) | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

