# QCrypton PQC Engine

*Solution: QCryptonPQCEngine*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qcrypton.svg" alt="QCryptonPQCEngine Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | QCrypton, Inc. |
| **Support Tier** | Partner |
| **Support Link** | [https://www.qcrypton.com/support](https://www.qcrypton.com/support) |
| **Categories** | Security - Cloud Security,Security - Network,Security - Threat Protection |
| **Version** | 3.0.0 |
| **Author** | QCrypton, Inc. |
| **First Published** | 2026-11-01 |
| **Last Updated** | 2026-11-25 |
| **Solution Folder** | [QCryptonPQCEngine](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCEngine) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/qcryptoninc1788706847984.qcrypton-pqc-engine-sentinel) · Popularity: ⚪ Very Low (0%) |

Runtime cryptographic telemetry from QCrypton PQC Engine, an OpenSSL 3.x provider for F5 BIG-IP that adds ML-KEM-768/1024 and ML-DSA-65/87 post-quantum algorithms. Ingests handshake negotiations, KEM operations, policy enforcement events, vulnerable algorithm detections, and client classification into the **PQCEngine_CL** table via the Codeless Connector Framework (RestApiPoller). Ships with 1 data connector, 6 analytic rules, workbook, and Teams-notification playbook.

  **Underlying Microsoft Technologies used:** 

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

• [Microsoft Sentinel Codeless Connector Framework](https://aka.ms/Sentinel-CCP_Platform)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [QCrypton PQC Engine](../connectors/qcryptonpqcengineccpdefinition.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`PQCEngine_CL`](../tables/pqcengine-cl.md) | [QCrypton PQC Engine](../connectors/qcryptonpqcengineccpdefinition.md) | Analytics, Workbooks |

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
| [High percentage of classical-only clients on PQC Engine](../content/qcryptonpqcengine-high-percentage-of-classical-only-clients-on-pqc-engine-ad4e5f6a-7b8c-4d9e-0f1a-2b3c4d5e6f7a-cf358c40.md) | Informational | Discovery | [`PQCEngine_CL`](../tables/pqcengine-cl.md) |
| [KEM operation failure spike on PQC Engine](../content/qcryptonpqcengine-kem-operation-failure-spike-on-pqc-engine-be5f6a7b-8c9d-4e0f-1a2b-3c4d5e6f7a8b-69722253.md) | Medium | Impact | [`PQCEngine_CL`](../tables/pqcengine-cl.md) |
| [PQC Engine policy blocked a TLS handshake](../content/qcryptonpqcengine-pqc-engine-policy-blocked-a-tls-handshake-7a1b2c3d-4e5f-4a6b-7c8d-9e0f1a2b3c4d-bcbdd3f0.md) | High | InitialAccess | [`PQCEngine_CL`](../tables/pqcengine-cl.md) |
| [PQC Engine policy upgraded cipher selection](../content/qcryptonpqcengine-pqc-engine-policy-upgraded-cipher-selection-cf6a7b8c-9d0e-4f1a-2b3c-4d5e6f7a8b9c-3913fb79.md) | Informational | DefenseEvasion | [`PQCEngine_CL`](../tables/pqcengine-cl.md) |
| [PQC downgrade on engine -- client offered hybrid but classical negotiated](../content/qcryptonpqcengine-pqc-downgrade-on-engine-client-offered-hybrid-but-classical-negotiated-9c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f-16c382be.md) | High | InitialAccess, Collection, CredentialAccess | [`PQCEngine_CL`](../tables/pqcengine-cl.md) |
| [Vulnerable classical algorithm detected in TLS negotiation](../content/qcryptonpqcengine-vulnerable-classical-algorithm-detected-in-tls-negotiation-8b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e-7671d837.md) | High | Collection, CredentialAccess | [`PQCEngine_CL`](../tables/pqcengine-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QCrypton PQC Engine Posture](../content/qcryptonpqcengine-qcrypton-pqc-engine-posture-f31c6b69.md) | Runtime PQC operations dashboard for QCrypton PQC Engine instances on F5 BIG-IP. Visualises client classification, key exchange group distribution, policy en... | [`PQCEngine_CL`](../tables/pqcengine-cl.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QCrypton PQC Engine — notify on policy block or vulnerable algorithm alert](../content/qcryptonpqcengine-qcrypton-pqc-engine-—-notify-on-policy-block-or-vulnerable-algorithm-alert-25f0a69c.md) | Logic App playbook: on Microsoft Sentinel incident trigger, post a card to a Microsoft Teams channel... | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|---|---|---|
| 3.0.0 | 22-11-2026 | Initial release of the QCrypton PQC Engine solution. Includes 1 **Data Connector** (Codeless Connector Framework — RestApiPoller), 6 **Analytic Rules**, 1 **Workbook**, and 1 **Playbook**; added `CredentialAccess` tactic to VulnerableAlgorithmDetected and PQCDowngradeOnEngine analytic rules for MITRE ATT&CK T1040 mapping validation |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

