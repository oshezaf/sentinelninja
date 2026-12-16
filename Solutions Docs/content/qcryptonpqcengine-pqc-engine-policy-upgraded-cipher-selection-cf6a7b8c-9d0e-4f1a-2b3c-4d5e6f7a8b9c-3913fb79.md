# PQC Engine policy upgraded cipher selection

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

The PQC Engine policy engine upgraded the cipher selection for one or more TLS handshakes. This occurs when the engine is in enforce mode and the initial negotiation would have used a weaker algorithm than the policy allows. The engine intervened to select a stronger (typically PQ-hybrid) algorithm. This is an expected and positive signal when enforcement is enabled.

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [QCryptonPQCEngine](../solutions/qcryptonpqcengine.md) |
| **ID** | `cf6a7b8c-9d0e-4f1a-2b3c-4d5e6f7a8b9c` |
| **Severity** | Informational |
| **Kind** | Scheduled |
| **Tactics** | DefenseEvasion |
| **Techniques** | T1600 |
| **Required Connectors** | [QCryptonPQCEngineCCPDefinition](../connectors/qcryptonpqcengineccpdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCEngine/Analytic%20Rules/PolicyUpgradeActivity.yaml) |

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

↑ [Back to Analytic Rules](analytic-rules.md) · [Back to QCryptonPQCEngine](../solutions/qcryptonpqcengine.md)

