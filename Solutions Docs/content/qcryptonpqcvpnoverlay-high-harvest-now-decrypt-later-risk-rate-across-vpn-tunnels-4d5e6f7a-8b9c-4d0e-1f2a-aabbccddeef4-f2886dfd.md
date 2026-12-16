# High harvest-now-decrypt-later risk rate across VPN tunnels

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

More than 30% of active PQC VPN tunnels in the last 24 hours were established without quantum protection (HNDLRisk_d=1). Traffic through these tunnels is vulnerable to harvest-now-decrypt-later attacks. This is an adoption tracking signal -- review which peers lack PQC support and prioritize their upgrade to ML-KEM-768 hybrid key exchange.

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [QCryptonPQCVPNOverlay](../solutions/qcryptonpqcvpnoverlay.md) |
| **ID** | `4d5e6f7a-8b9c-4d0e-1f2a-aabbccddeef4` |
| **Severity** | Medium |
| **Kind** | Scheduled |
| **Tactics** | Discovery |
| **Techniques** | T1040 |
| **Required Connectors** | [QCryptonPQCVPNOverlayCCPDefinition](../connectors/qcryptonpqcvpnoverlayccpdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCVPNOverlay/Analytic%20Rules/HighHNDLRiskRate.yaml) |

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

