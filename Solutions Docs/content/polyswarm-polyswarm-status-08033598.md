# PolySwarm status

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

See what PolySwarm has delivered to this workspace: indicators from hunt results and the curated feed over time, connector health, sandbox detonations by verdict and alerts from the PolySwarm analytics rules. Reads only workspace tables.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [PolySwarm](../solutions/polyswarm.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [PolySwarmHuntingCCFDefinition](../connectors/polyswarmhuntingccfdefinition.md), [PolySwarmFeedCCFDefinition](../connectors/polyswarmfeedccfdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Workbooks/PolySwarmStatus.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | PolySwarmStatusWorkbook |
| **Title** | PolySwarm status |
| **Provider** | PolySwarm |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | ThreatIntelIndicators, PolySwarmSandbox_CL |
| **Data Connector Dependencies** | PolySwarmHuntingCCFDefinition, PolySwarmFeedCCFDefinition |
| **Logo** | PolySwarm.svg |
| **Preview Images** | PolySwarmStatusWhite1.png, PolySwarmStatusBlack1.png |

## Alternative Source Locations

- [Workbooks/PolySwarmStatus.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/PolySwarmStatus.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`PolySwarmSandbox_CL`](../tables/polyswarmsandbox-cl.md) |  | ? | ✓ | ? |
| [`SecurityAlert`](../tables/securityalert.md) |  | ✓ | ✗ | ✓ |
| [`SentinelHealth`](../tables/sentinelhealth.md) |  | ✓ | ✗ | ✓ |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) |  | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to PolySwarm](../solutions/polyswarm.md)

