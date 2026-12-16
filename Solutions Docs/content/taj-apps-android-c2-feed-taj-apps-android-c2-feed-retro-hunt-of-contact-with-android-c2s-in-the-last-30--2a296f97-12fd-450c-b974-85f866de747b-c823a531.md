# TAJ APPS Android C2 Feed - Retro hunt of contact with Android C2s in the last 30 days

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Searches the last 30 days of network session, DNS and web data, and Microsoft Defender for Endpoint network events, for any contact with the live C2 servers of the TAJ APPS Android C2 Feed, including C2s published after the traffic happened.

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |
| **ID** | `2a296f97-12fd-450c-b974-85f866de747b` |
| **Tactics** | CommandAndControl |
| **Techniques** | T1071 |
| **Required Connectors** | [ThreatIntelligenceUploadIndicatorsAPI](../connectors/threatintelligenceuploadindicatorsapi.md), [ThreatIntelligence](../connectors/threatintelligence.md), [TajAppsAndroidC2FeedCCFDefinition](../connectors/tajappsandroidc2feedccfdefinition.md), [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Hunting%20Queries/TajAppsAndroidC2_RetroHunt30d.yaml) |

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
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | ✓ | ✗ | ✓ |
| [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md) | ? | ✓ | ? |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Hunting Queries](hunting-queries.md) · [Back to TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md)

