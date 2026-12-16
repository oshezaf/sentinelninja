# TAJ APPS Android C2 Feed (historical) - Retro hunt of devices that contacted a historical Android C2 in the last 90 days

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Searches the last 90 days of network session, DNS and web data for contact with historical (no longer live) Android C2 servers of the TAJ APPS Android C2 Feed, flagging contact made while the C2 was live.

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |
| **ID** | `2e0675ff-b833-4286-9f66-6b36b74fde18` |
| **Tactics** | CommandAndControl |
| **Techniques** | T1071 |
| **Required Connectors** | [TajAppsAndroidC2FeedCCFDefinition](../connectors/tajappsandroidc2feedccfdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Hunting%20Queries/TajAppsAndroidC2Historical_RetroHunt90d.yaml) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Tables Used

This content item queries data from the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`TajAppsAndroidC2Historical_CL`](../tables/tajappsandroidc2historical-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Hunting Queries](hunting-queries.md) · [Back to TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md)

