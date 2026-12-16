# QCrypton PQC Proxy

*Solution: QCryptonPQCProxy*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qcrypton.svg" alt="QCryptonPQCProxy Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | QCrypton, Inc. |
| **Support Tier** | Partner |
| **Support Link** | [https://www.qcrypton.com/support](https://www.qcrypton.com/support) |
| **Categories** | Security - Cloud Security,Security - Network,Security - Threat Protection |
| **Version** | 3.2.2 |
| **Author** | QCrypton, Inc. - support@qcrypton.com |
| **First Published** | 2026-10-29 |
| **Last Updated** | 2026-11-25 |
| **Solution Folder** | [QCryptonPQCProxy](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCProxy) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/qcryptoninc1788706847984.qcrypton-pqc-proxy-sentinel) · Popularity: ⚪ Very Low (0%) |

QCrypton PQC Proxy is a hybrid post-quantum TLS 1.3 reverse proxy (X25519MLKEM768) that protects traffic against harvest-now-decrypt-later attacks. This Microsoft Sentinel solution ingests handshake telemetry from PQC Proxy instances, enabling detection of PQC downgrade attacks, certificate health monitoring, and post-quantum adoption tracking across your infrastructure. Ships with 1 data connector, 6 analytic rules, workbook, and Teams-notification playbook.

  **Underlying Microsoft Technologies used:** 

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

• [Microsoft Sentinel Codeless Connector Framework](https://aka.ms/Sentinel-CCP_Platform)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [QCrypton PQC Proxy (via Codeless Connector Framework)](../connectors/qcryptonpqcproxyccpdefinition.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`PQCProxy_CL`](../tables/pqcproxy-cl.md) | [QCrypton PQC Proxy (via Codeless Connector Framework)](../connectors/qcryptonpqcproxyccpdefinition.md) | Analytics, Workbooks |

## Content Items

This solution includes **8 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 6 |
| Workbooks | 1 |
| Playbooks | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [High percentage of clients connecting without PQC support](../content/qcryptonpqcproxy-high-percentage-of-clients-connecting-without-pqc-support-47a5a834-60f3-4a3f-ac03-dc9c77dfde9b-82dc1558.md) | Informational | Discovery | [`PQCProxy_CL`](../tables/pqcproxy-cl.md) |
| [PQC Proxy certificate expiring within 30 days](../content/qcryptonpqcproxy-pqc-proxy-certificate-expiring-within-30-days-e751b3fa-9425-498d-8712-8c328bfb6cec-2f82519a.md) | Medium | Impact | [`PQCProxy_CL`](../tables/pqcproxy-cl.md) |
| [PQC Proxy certificate expiring within 7 days - immediate renewal required](../content/qcryptonpqcproxy-pqc-proxy-certificate-expiring-within-7-days-immediate-renewal-required-cda7c17a-6453-48de-9437-43ac9f15ef32-7f5eddb6.md) | High | Impact | [`PQCProxy_CL`](../tables/pqcproxy-cl.md) |
| [PQC downgrade detected - client offered hybrid but classical was negotiated](../content/qcryptonpqcproxy-pqc-downgrade-detected-client-offered-hybrid-but-classical-was-negotiated-b52ab49e-5c30-46e7-ad04-b9293602a6aa-5e9b1118.md) | High | CredentialAccess, Collection | [`PQCProxy_CL`](../tables/pqcproxy-cl.md) |
| [TLS handshake failure spike on PQC Proxy](../content/qcryptonpqcproxy-tls-handshake-failure-spike-on-pqc-proxy-a1b0d0b5-3731-4e41-ad1e-b8fd9db4a764-7d0abb68.md) | Medium | Impact | [`PQCProxy_CL`](../tables/pqcproxy-cl.md) |
| [Upstream backend connection failures on PQC Proxy](../content/qcryptonpqcproxy-upstream-backend-connection-failures-on-pqc-proxy-c0e503d8-766c-4201-bf3b-c9101278707e-6d113f23.md) | Medium | Impact | [`PQCProxy_CL`](../tables/pqcproxy-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QCrypton PQC Proxy Posture](../content/qcryptonpqcproxy-qcrypton-pqc-proxy-posture-2d83aa55.md) | Post-quantum TLS proxy telemetry workbook for Microsoft Sentinel. Monitors PQC handshake adoption, certificate health, TLS errors, upstream connectivity, and... | [`PQCProxy_CL`](../tables/pqcproxy-cl.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QCrypton PQC Proxy — notify on PQC downgrade or certificate alert](../content/qcryptonpqcproxy-qcrypton-pqc-proxy-—-notify-on-pqc-downgrade-or-certificate-alert-b7949603.md) | Logic App playbook: on Microsoft Sentinel incident trigger, post a card to a Microsoft Teams channel... | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|---|---|---|
| 3.2.2 | 16-11-2026 | Initial release with 1 **Data Connector** (CCF), 6 **Analytic Rules**, 1 **Workbook**, and 1 **Playbook**; replaced T1499 with T1498 in TLSHandshakeFailureSpike and UpstreamConnectionFailures analytic rules; added WorkbooksMetadata entry with correct domain |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

