# QCrypton PQC Proxy (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qcrypton.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `QCryptonPQCProxyCCPDefinition` |
| **Publisher** | QCrypton, Inc. |
| **Used in Solutions** | [QCryptonPQCProxy](../solutions/qcryptonpqcproxy.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [QCryptonPQCProxy_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCProxy/Data%20Connectors/QCryptonPQCProxy_CCF/QCryptonPQCProxy_ConnectorDefinition.json) |
| **DCR Definition Files** | [QCryptonPQCProxy_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCProxy/Data%20Connectors/QCryptonPQCProxy_CCF/QCryptonPQCProxy_DCR.json) |
| **CCF Configuration** | [QCryptonPQCProxy_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCProxy/Data%20Connectors/QCryptonPQCProxy_CCF/QCryptonPQCProxy_PollingConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#qcrypton-pqc-proxy-via-codeless-connector-framework) |

The [QCrypton PQC Proxy](https://www.qcrypton.com/) data connector ingests TLS handshake telemetry from PQC Proxy instances into Microsoft Sentinel through the QCrypton API. PQC Proxy is a hybrid post-quantum TLS 1.3 reverse proxy (X25519MLKEM768) that terminates TLS in front of any HTTP backend. This connector streams handshake negotiation results, PQC downgrade events, certificate health signals, and connection metrics into the **PQCProxy_CL** table.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`PQCProxy_CL`](../tables/pqcproxy-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **QCrypton API Key**: A QCrypton API key is required. Obtain one from the [QCrypton Portal](https://portal.qcrypton.com).

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect QCrypton PQC Proxy to Microsoft Sentinel**
This connector polls the QCrypton API to retrieve TLS handshake telemetry from PQC Proxy instances and ingest them into the **PQCProxy_CL** table in your Log Analytics workspace.
#### 1. Deploy PQC Proxy
Deploy QCrypton PQC Proxy as a sidecar container in front of your HTTP backends. Follow the [deployment guide](https://www.qcrypton.com/docs/pqc-proxy) for Docker, Azure VM, or DigitalOcean.
#### 2. API Key
Obtain your QCrypton API key from the [QCrypton Portal](https://portal.qcrypton.com). Navigate to **Settings > API Keys** and generate a key with read access to proxy telemetry.
#### 3. API Server URL
Enter the base URL of your QCrypton API server. The default is `https://api.qcrypton.com`. If you use a dedicated or regional instance, enter the URL provided by QCrypton.
- **QCrypton API Key**: (password field)
- **QCrypton API Server URL**: https://api.qcrypton.com
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

