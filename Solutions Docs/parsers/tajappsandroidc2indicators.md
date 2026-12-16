# TajAppsAndroidC2Indicators

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · **Parsers** · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Parsers Index](parsers-index.md)

---

## Parser Information

| Attribute | Value |
|:----------|:------|
| Title | Parser for the TAJ APPS Android C2 Feed (live indicators from threat intelligence and the feed table, normalized) |
| Location | Solution |
| Solution | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |
| Version | 1.1.0 |
| Last Updated | 2026-12-10 |
| Category | Microsoft Sentinel Parser |
| File Type | .yaml |
| Source | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Parsers/TajAppsAndroidC2Indicators.yaml) |

## Source Tables

This parser reads from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md) |  | ? | ✓ | ? |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | `SourceSystem == "TAJ APPS Android C2 Feed"` | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · **Parsers** · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Parsers Index](parsers-index.md)

