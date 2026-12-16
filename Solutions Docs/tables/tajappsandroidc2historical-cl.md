# TajAppsAndroidC2Historical_CL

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

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/TajAppsAndroidC2Historical_CL.json)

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

## Content Items Using This Table (4)

### Hunting Queries (3)

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [TAJ APPS Android C2 Feed (historical) - Historical Android C2 hits by malware family](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-historical-historical-android-c2-hits-by-malware-famil-563bbf17-5016-4f1f-88f4-7b3da0f9d598-a3dd2d75.md) |  |
| [TAJ APPS Android C2 Feed (historical) - Retro hunt of devices that contacted a historical Android C2 in the last 90 days](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-historical-retro-hunt-of-devices-that-contacted-a-hist-2e0675ff-b833-4286-9f66-6b36b74fde18-9537c17b.md) |  |
| [TAJ APPS Android C2 Feed (historical) - Revived Android C2s and who contacted them before and after](../content/taj-apps-android-c2-feed-taj-apps-android-c2-feed-historical-revived-android-c2s-and-who-contacted-them--b50fd50c-f00b-4495-b6bb-649ef6a75311-73cf7bbd.md) |  |

### Workbooks (1)

**In solution [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [TajAppsAndroidC2Feed](../content/taj-apps-android-c2-feed-tajappsandroidc2feed-87467840.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [TajAppsAndroidC2Historical](../parsers/tajappsandroidc2historical.md) | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

