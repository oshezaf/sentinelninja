# PQCProxy_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (16 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCProxy%5CData%20Connectors%5CQCryptonPQCProxy_CCF/PQCProxy_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| CertExpiryDays | real | Days until the served certificate expires. Null for non-cert events. |
| CertPath | string | Path to the TLS certificate served by the proxy. |
| CipherSuite | string | Negotiated TLS 1.3 cipher suite (e.g., TLS_AES_256_GCM_SHA384). |
| ClientIP | string | Remote IP address of the connecting client. |
| ErrorMessage | string | Error details for tls_error and upstream_error events. |
| EventType | string | Type of event: handshake, downgrade, cert_expiry, tls_error, upstream_error. |
| HttpStatus | int | HTTP response status code. 0 for non-HTTP events. |
| Metadata | string | JSON metadata: {version, pqcGroups, protocol, serverProtocol}. |
| NegotiatedGroup | string | TLS key exchange group negotiated (e.g., X25519MLKEM768, X25519, P-256). |
| OfferedGroups | string | Colon-separated list of key exchange groups offered by the client. |
| ProxyHost | string | Hostname or IP where the PQC Proxy is running. |
| ProxyInstanceId | string | Unique identifier for the PQC Proxy instance. |
| QuantumPosture | string | PQC posture of the handshake: pqc-hybrid, classical, or downgraded. |
| RequestLatencyMs | real | Request round-trip time in milliseconds. |
| TimeGenerated | datetime | Timestamp of the event. |
| UpstreamTarget | string | Backend upstream URL the request was proxied to. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [QCryptonPQCProxy](../solutions/qcryptonpqcproxy.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [QCrypton PQC Proxy (via Codeless Connector Framework)](../connectors/qcryptonpqcproxyccpdefinition.md) |  |

---

## Content Items Using This Table (8)

### Analytic Rules (6)

**In solution [QCryptonPQCProxy](../solutions/qcryptonpqcproxy.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [High percentage of clients connecting without PQC support](../content/qcryptonpqcproxy-high-percentage-of-clients-connecting-without-pqc-support-47a5a834-60f3-4a3f-ac03-dc9c77dfde9b-82dc1558.md) |  |
| [PQC Proxy certificate expiring within 30 days](../content/qcryptonpqcproxy-pqc-proxy-certificate-expiring-within-30-days-e751b3fa-9425-498d-8712-8c328bfb6cec-2f82519a.md) |  |
| [PQC Proxy certificate expiring within 7 days - immediate renewal required](../content/qcryptonpqcproxy-pqc-proxy-certificate-expiring-within-7-days-immediate-renewal-required-cda7c17a-6453-48de-9437-43ac9f15ef32-7f5eddb6.md) |  |
| [PQC downgrade detected - client offered hybrid but classical was negotiated](../content/qcryptonpqcproxy-pqc-downgrade-detected-client-offered-hybrid-but-classical-was-negotiated-b52ab49e-5c30-46e7-ad04-b9293602a6aa-5e9b1118.md) |  |
| [TLS handshake failure spike on PQC Proxy](../content/qcryptonpqcproxy-tls-handshake-failure-spike-on-pqc-proxy-a1b0d0b5-3731-4e41-ad1e-b8fd9db4a764-7d0abb68.md) |  |
| [Upstream backend connection failures on PQC Proxy](../content/qcryptonpqcproxy-upstream-backend-connection-failures-on-pqc-proxy-c0e503d8-766c-4201-bf3b-c9101278707e-6d113f23.md) |  |

### Workbooks (2)

**In solution [QCryptonPQCProxy](../solutions/qcryptonpqcproxy.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [QCryptonPQCProxyPosture](../content/qcryptonpqcproxy-qcryptonpqcproxyposture-4c4e32d4.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [QCryptonPQCProxyPosture](../content/github-only-qcryptonpqcproxyposture-47eacd20.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

