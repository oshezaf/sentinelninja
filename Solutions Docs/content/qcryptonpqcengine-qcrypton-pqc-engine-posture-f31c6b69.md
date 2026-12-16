# QCrypton PQC Engine Posture

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Runtime PQC operations dashboard for QCrypton PQC Engine instances on F5 BIG-IP. Visualises client classification, key exchange group distribution, policy enforcement events, vulnerable algorithm detections, and per-instance metrics from PQC Engine telemetry.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [QCryptonPQCEngine](../solutions/qcryptonpqcengine.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [QCryptonPQCEngineCCPDefinition](../connectors/qcryptonpqcengineccpdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCEngine/Workbooks/QCryptonPQCEnginePosture.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | QCryptonPQCEnginePostureWorkbook |
| **Title** | QCrypton PQC Engine Posture |
| **Provider** | QCrypton, Inc. |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | PQCEngine_CL |
| **Data Connector Dependencies** | QCryptonPQCEngineCCPDefinition |
| **Logo** | qcrypton.svg |
| **Preview Images** | QCryptonPQCEnginePostureWhite1.png, QCryptonPQCEnginePostureBlack1.png |

## Alternative Source Locations

- [Workbooks/QCryptonPQCEnginePosture.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/QCryptonPQCEnginePosture.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`PQCEngine_CL`](../tables/pqcengine-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to QCryptonPQCEngine](../solutions/qcryptonpqcengine.md)

