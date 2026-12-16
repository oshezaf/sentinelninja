# QCrypton PQC VPN Overlay

*Solution: QCryptonPQCVPNOverlay*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qcrypton.svg" alt="QCryptonPQCVPNOverlay Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | QCrypton, Inc. |
| **Support Tier** | Partner |
| **Support Link** | [https://www.qcrypton.com/support](https://www.qcrypton.com/support) |
| **Categories** | Security - Cloud Security,Security - Network Security,Security - Threat Protection |
| **Version** | 3.0.0 |
| **Author** | QCrypton, Inc. |
| **First Published** | 2026-11-01 |
| **Last Updated** | 2026-11-24 |
| **Solution Folder** | [QCryptonPQCVPNOverlay](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCVPNOverlay) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/qcryptoninc1788706847984.qcrypton-pqc-vpn-overlay-sentinel) · Popularity: ⚪ Very Low (4%) |

Hybrid post-quantum WireGuard tunnel telemetry for Microsoft Sentinel. The QCrypton PQC VPN Overlay extends WireGuard with ML-KEM-768 key encapsulation and ML-DSA-65 digital signatures, providing quantum-resistant tunnels with backward compatibility. Ingests tunnel lifecycle events, PQC adoption metrics, HNDL risk indicators, classical fallback warnings, and policy enforcement decisions via the Codeless Connector Framework (RestApiPoller). Ships with 1 data connector, 6 analytic rules, workbook, and Teams-notification playbook.

  **Underlying Microsoft Technologies used:** 

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

• [Microsoft Sentinel Codeless Connector Framework](https://aka.ms/Sentinel-CCP_Platform)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [QCrypton PQC VPN Overlay (via Codeless Connector Framework)](../connectors/qcryptonpqcvpnoverlayccpdefinition.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) | [QCrypton PQC VPN Overlay (via Codeless Connector Framework)](../connectors/qcryptonpqcvpnoverlayccpdefinition.md) | Analytics, Workbooks |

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
| [Classical fallback - PQC VPN tunnel established without quantum protection](../content/qcryptonpqcvpnoverlay-classical-fallback-pqc-vpn-tunnel-established-without-quantum-protection-3c4d5e6f-7a8b-4c9d-0e1f-aabbccddeef3-ef94fe24.md) | Medium | Discovery | [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) |
| [Excessive tunnel rekeying on PQC VPN Overlay](../content/qcryptonpqcvpnoverlay-excessive-tunnel-rekeying-on-pqc-vpn-overlay-5e6f7a8b-9c0d-4e1f-2a3b-aabbccddeef5-f73e3c32.md) | Medium | Impact | [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) |
| [High harvest-now-decrypt-later risk rate across VPN tunnels](../content/qcryptonpqcvpnoverlay-high-harvest-now-decrypt-later-risk-rate-across-vpn-tunnels-4d5e6f7a-8b9c-4d0e-1f2a-aabbccddeef4-f2886dfd.md) | Medium | Discovery | [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) |
| [New peer connected without PQC - quantum protection not available](../content/qcryptonpqcvpnoverlay-new-peer-connected-without-pqc-quantum-protection-not-available-6f7a8b9c-0d1e-4f2a-3b4c-aabbccddeef6-e38df08e.md) | Informational | Discovery | [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) |
| [PQC VPN policy blocked a connection](../content/qcryptonpqcvpnoverlay-pqc-vpn-policy-blocked-a-connection-2b3c4d5e-6f7a-4b8c-9d0e-aabbccddeef2-fa039765.md) | High | InitialAccess | [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) |
| [PQC VPN tunnel handshake failure](../content/qcryptonpqcvpnoverlay-pqc-vpn-tunnel-handshake-failure-1a2b3c4d-5e6f-4a7b-8c9d-aabbccddeef1-9d46835c.md) | High | InitialAccess | [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QCryptonPQCVPNOverlayPosture](../content/qcryptonpqcvpnoverlay-qcryptonpqcvpnoverlayposture-a6fd0e56.md) | - | [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QCrypton PQC VPN Overlay — notify on handshake failure or policy block](../content/qcryptonpqcvpnoverlay-qcrypton-pqc-vpn-overlay-—-notify-on-handshake-failure-or-policy-block-fc8d01c1.md) | Logic App playbook: on Microsoft Sentinel incident trigger, post a card to a Microsoft Teams channel... | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                                 |
|-------------|--------------------------------|----------------------------------------------------------------------------------------------------|
| 3.0.0       | 01-11-2026                     | Initial release of the QCrypton PQC VPN Overlay solution. Includes 1 **Data Connector** (Codeless Connector Framework — RestApiPoller), 6 **Analytic Rules**, 1 **Workbook**, and 1 **Playbook**. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

