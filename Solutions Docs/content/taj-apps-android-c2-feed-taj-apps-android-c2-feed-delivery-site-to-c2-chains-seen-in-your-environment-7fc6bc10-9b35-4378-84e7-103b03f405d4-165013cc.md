# TAJ APPS Android C2 Feed - Delivery site to C2 chains seen in your environment

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Finds sources that contacted an element of a campaign chain of the TAJ APPS Android C2 Feed (delivery site, payload, C2) in the last 14 days, flagging those that reached both the delivery site and its C2.

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |
| **ID** | `7fc6bc10-9b35-4378-84e7-103b03f405d4` |
| **Tactics** | InitialAccess, CommandAndControl |
| **Techniques** | T1660, T1071, T1437 |
| **Required Connectors** | [ThreatIntelligenceUploadIndicatorsAPI](../connectors/threatintelligenceuploadindicatorsapi.md), [ThreatIntelligence](../connectors/threatintelligence.md), [TajAppsAndroidC2FeedCCFDefinition](../connectors/tajappsandroidc2feedccfdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Hunting%20Queries/TajAppsAndroidC2_Chain_DeliveryToC2.yaml) |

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

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md) |  | ? | ✓ | ? |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) |  | ✓ | ✓ | ✗ |
| [`ThreatIntelObjects`](../tables/threatintelobjects.md) |  | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Hunting Queries](hunting-queries.md) · [Back to TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md)

