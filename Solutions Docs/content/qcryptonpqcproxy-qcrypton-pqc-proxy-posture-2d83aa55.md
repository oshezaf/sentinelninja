# QCrypton PQC Proxy Posture

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Post-quantum TLS proxy telemetry workbook for Microsoft Sentinel. Monitors PQC handshake adoption, certificate health, TLS errors, upstream connectivity, and downgrade attempts across QCrypton PQC Proxy instances ingested via PQCProxy_CL.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [QCryptonPQCProxy](../solutions/qcryptonpqcproxy.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [QCryptonPQCProxyCCPDefinition](../connectors/qcryptonpqcproxyccpdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCProxy/Workbooks/QCryptonPQCProxyPosture.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | QCryptonPQCProxyPostureWorkbook |
| **Title** | QCrypton PQC Proxy Posture |
| **Provider** | QCrypton, Inc. |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | PQCProxy_CL |
| **Data Connector Dependencies** | QCryptonPQCProxyCCPDefinition |
| **Logo** | qcrypton.svg |
| **Preview Images** | QCryptonPQCProxyPostureWhite.png, QCryptonPQCProxyPostureBlack.png |

## Alternative Source Locations

- [Workbooks/QCryptonPQCProxyPosture.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/QCryptonPQCProxyPosture.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`PQCProxy_CL`](../tables/pqcproxy-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to QCryptonPQCProxy](../solutions/qcryptonpqcproxy.md)

