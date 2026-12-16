# QCrypton PQC VPN Overlay (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qcrypton.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `QCryptonPQCVPNOverlayCCPDefinition` |
| **Publisher** | QCrypton, Inc. |
| **Used in Solutions** | [QCryptonPQCVPNOverlay](../solutions/qcryptonpqcvpnoverlay.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [QCryptonPQCVPNOverlay_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCVPNOverlay/Data%20Connectors/QCryptonPQCVPNOverlay_CCF/QCryptonPQCVPNOverlay_ConnectorDefinition.json) |
| **DCR Definition Files** | [QCryptonPQCVPNOverlay_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCVPNOverlay/Data%20Connectors/QCryptonPQCVPNOverlay_CCF/QCryptonPQCVPNOverlay_DCR.json) |
| **CCF Configuration** | [QCryptonPQCVPNOverlay_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCVPNOverlay/Data%20Connectors/QCryptonPQCVPNOverlay_CCF/QCryptonPQCVPNOverlay_PollingConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#qcrypton-pqc-vpn-overlay-via-codeless-connector-framework) |

The QCrypton PQC VPN Overlay data connector ingests tunnel telemetry from hybrid post-quantum WireGuard instances into Microsoft Sentinel through the QCrypton API. PQC VPN Overlay extends WireGuard with ML-KEM-768 key encapsulation and ML-DSA-65 digital signatures, providing quantum-resistant tunnels with backward compatibility. This connector streams tunnel lifecycle events, policy enforcement decisions, classical fallback warnings, and HNDL risk indicators into the PQCVPNOverlay_CL table.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`PQCVPNOverlay_CL`](../tables/pqcvpnoverlay-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **QCrypton API Key**: A QCrypton PQC VPN Overlay API key is required. Obtain one from the [QCrypton Portal](https://www.qcrypton.com).

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect QCrypton PQC VPN Overlay to Microsoft Sentinel**
This connector polls the QCrypton PQC VPN Overlay API to retrieve hybrid post-quantum WireGuard tunnel telemetry and ingest it into the **PQCVPNOverlay_CL** table in your Log Analytics workspace.
#### 1. API Key
Obtain your QCrypton API key (starts with `qk-`) from the [QCrypton Portal](https://www.qcrypton.com). Navigate to **Settings > API Keys** and generate a key with read access to VPN tunnel telemetry.
#### 2. API Server URL
Enter the base URL of your QCrypton API server. The default is `https://api.qcrypton.com`. If you use a dedicated or regional instance, enter the URL provided by QCrypton.
- **QCrypton API Key**: (password field)
- **QCrypton API Server URL**: https://api.qcrypton.com
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

