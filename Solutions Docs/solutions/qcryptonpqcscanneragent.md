# QCrypton PQC Scanner Agent

*Solution: QCryptonPQCScannerAgent*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qcrypton.svg" alt="QCryptonPQCScannerAgent Logo" width="75" height="75">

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
| **First Published** | 2026-10-28 |
| **Last Updated** | 2026-11-23 |
| **Solution Folder** | [QCryptonPQCScannerAgent](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCScannerAgent) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/qcryptoninc1788706847984.qcrypton-pqc-scanner-agent-sentinel) · Popularity: ⚪ Very Low (0%) |

Post-quantum cryptography readiness for internal networks and appliances. The QCrypton PQC Scanner Agent deploys as an Azure Container App inside your VNet and probes TLS posture on network appliances (F5 BIG-IP, Check Point, Palo Alto, Cisco ASA, Fortinet) and internal Azure endpoints unreachable from the public internet. Findings flow into the **PQReadiness_CL** table via the Codeless Connector Framework (RestApiPoller). Ships with 1 data connector, 6 analytic rules, workbook, and Teams-notification playbook.

  **Underlying Microsoft Technologies used:** 

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

• [Microsoft Sentinel Codeless Connector Framework](https://aka.ms/Sentinel-CCP_Platform)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [QCrypton PQC Scanner Agent](../connectors/qcryptonpqcscanneragentccpdefinition.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`PQReadiness_CL`](../tables/pqreadiness-cl.md) | [QCrypton PQC Scanner Agent](../connectors/qcryptonpqcscanneragentccpdefinition.md) | Analytics, Workbooks |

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
| [Appliance certificate expiring within 30 days with classical algorithm](../content/qcryptonpqcscanneragent-appliance-certificate-expiring-within-30-days-with-classical-algorithm-f6a7b8c9-d0e1-4f2a-3b4c-5d6e7f8a9b0c-a1110611.md) | Medium | Persistence | [`PQReadiness_CL`](../tables/pqreadiness-cl.md) |
| [High-risk internal endpoint with critical quantum vulnerability](../content/qcryptonpqcscanneragent-high-risk-internal-endpoint-with-critical-quantum-vulnerability-e5f6a7b8-c9d0-4e1f-2a3b-4c5d6e7f8a9b-48dc05b0.md) | High | Impact | [`PQReadiness_CL`](../tables/pqreadiness-cl.md) |
| [Internal endpoint using TLS protocol below 1.3](../content/qcryptonpqcscanneragent-internal-endpoint-using-tls-protocol-below-1.3-b2c3d4e5-f6a7-4b8c-9d0e-1f2a3b4c5d6e-1173c37a.md) | Medium | InitialAccess | [`PQReadiness_CL`](../tables/pqreadiness-cl.md) |
| [Network appliance serving quantum-vulnerable certificate](../content/qcryptonpqcscanneragent-network-appliance-serving-quantum-vulnerable-certificate-a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d-d11ffd07.md) | High | InitialAccess, Collection | [`PQReadiness_CL`](../tables/pqreadiness-cl.md) |
| [New quantum-vulnerable appliance or internal resource appeared](../content/qcryptonpqcscanneragent-new-quantum-vulnerable-appliance-or-internal-resource-appeared-c3d4e5f6-a7b8-4c9d-0e1f-2a3b4c5d6e7f-13e63990.md) | Informational | Discovery | [`PQReadiness_CL`](../tables/pqreadiness-cl.md) |
| [PQC-ready appliance detected -- quantum-safe posture confirmed](../content/qcryptonpqcscanneragent-pqc-ready-appliance-detected-quantum-safe-posture-confirmed-d4e5f6a7-b8c9-4d0e-1f2a-3b4c5d6e7f8a-05b4ef52.md) | Informational | DefenseEvasion | [`PQReadiness_CL`](../tables/pqreadiness-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QCryptonPQCScannerAgentPosture](../content/qcryptonpqcscanneragent-qcryptonpqcscanneragentposture-695357f6.md) | - | [`PQReadiness_CL`](../tables/pqreadiness-cl.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [QCrypton PQC Scanner Agent — notify on vulnerable appliance finding](../content/qcryptonpqcscanneragent-qcrypton-pqc-scanner-agent-—-notify-on-vulnerable-appliance-finding-f0a85a74.md) | Logic App playbook: on Sentinel incident trigger, post a card to a Microsoft Teams channel summarizi... | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                 |
|-------------|--------------------------------|------------------------------------------------------------------------------------|
| 3.0.0       | 04-11-2026                     | Initial release of the QCrypton PQC Scanner Agent solution. Includes: 1 **Data Connector** (Codeless Connector Framework — RestApiPoller, polling QCrypton API for internal network scan findings); 6 scheduled **Analytic Rules** (network appliance quantum-vulnerable certificate, internal endpoint weak TLS, new quantum-vulnerable appliance detection, PQC-ready appliance confirmation, high-risk internal endpoint, appliance certificate expiring with classical algorithm); 1 **Workbook** (Internal Network PQ Readiness dashboard with vendor breakdown, trend analysis, and certificate expiry tracking); 1 **Playbook** (Teams notification on Sentinel incidents). |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

