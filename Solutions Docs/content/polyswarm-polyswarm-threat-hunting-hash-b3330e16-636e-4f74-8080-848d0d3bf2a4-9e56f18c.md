# PolySwarm - Threat Hunting Hash

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

PolySwarm file-hash correlation. Joins active PolySwarm hash indicators against observed file hashes on SHA-256, SHA-1 and MD5.

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | [PolySwarm](../solutions/polyswarm.md) |
| **ID** | `b3330e16-636e-4f74-8080-848d0d3bf2a4` |
| **Severity** | Medium |
| **Tactics** | Execution |
| **Techniques** | T1204 |
| **Required Connectors** | [PolySwarmHuntingCCFDefinition](../connectors/polyswarmhuntingccfdefinition.md), [PolySwarmFeedCCFDefinition](../connectors/polyswarmfeedccfdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Hunting%20Queries/PolySwarmThreatHuntHash.yaml) |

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
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | `ObservableKey in "file:hashes.,file:hashes.MD5,file:hashes.SHA-1,file:hashes.SHA-256"`<br>`SourceSystem == "PolySwarm"` | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Hunting Queries](hunting-queries.md) · [Back to PolySwarm](../solutions/polyswarm.md)

