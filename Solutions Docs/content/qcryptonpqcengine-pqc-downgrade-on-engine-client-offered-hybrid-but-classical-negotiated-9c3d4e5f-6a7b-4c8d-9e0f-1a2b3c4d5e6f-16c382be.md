# PQC downgrade on engine -- client offered hybrid but classical negotiated

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

A TLS handshake completed where the client offered post-quantum hybrid key exchange groups but the F5 BIG-IP negotiated a classical-only group. This may indicate PQC Engine misconfiguration, an intermediate device stripping PQC groups from the ClientHello, or the engine running in monitor mode rather than enforce mode. Investigate the negotiated vs offered groups.

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [QCryptonPQCEngine](../solutions/qcryptonpqcengine.md) |
| **ID** | `9c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f` |
| **Severity** | High |
| **Kind** | Scheduled |
| **Tactics** | InitialAccess, Collection, CredentialAccess |
| **Techniques** | T1557, T1040 |
| **Required Connectors** | [QCryptonPQCEngineCCPDefinition](../connectors/qcryptonpqcengineccpdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCEngine/Analytic%20Rules/PQCDowngradeOnEngine.yaml) |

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

