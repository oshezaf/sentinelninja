# Classical fallback - PQC VPN tunnel established without quantum protection

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

A WireGuard tunnel was established using classical X25519 key exchange because the remote peer does not support ML-KEM-768 hybrid key exchange. The PQC policy was set to "prefer" or "allow", so the connection was permitted but is NOT protected against harvest-now-decrypt-later attacks. All traffic through this tunnel can be recorded and decrypted by a future quantum computer. Upgrade the remote peer to support PQC VPN Overlay.

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [QCryptonPQCVPNOverlay](../solutions/qcryptonpqcvpnoverlay.md) |
| **ID** | `3c4d5e6f-7a8b-4c9d-0e1f-aabbccddeef3` |
| **Severity** | Medium |
| **Kind** | Scheduled |
| **Tactics** | Discovery |
| **Techniques** | T1040 |
| **Required Connectors** | [QCryptonPQCVPNOverlayCCPDefinition](../connectors/qcryptonpqcvpnoverlayccpdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCVPNOverlay/Analytic%20Rules/ClassicalFallbackDetected.yaml) |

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
| [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Analytic Rules](analytic-rules.md) · [Back to QCryptonPQCVPNOverlay](../solutions/qcryptonpqcvpnoverlay.md)

