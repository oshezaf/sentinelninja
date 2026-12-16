# QCrypton PQC Engine

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qcrypton.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `QCryptonPQCEngineCCPDefinition` |
| **Publisher** | QCrypton, Inc. |
| **Used in Solutions** | [QCryptonPQCEngine](../solutions/qcryptonpqcengine.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [QCryptonPQCEngine_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCEngine/Data%20Connectors/QCryptonPQCEngine_CCF/QCryptonPQCEngine_ConnectorDefinition.json) |
| **DCR Definition Files** | [QCryptonPQCEngine_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCEngine/Data%20Connectors/QCryptonPQCEngine_CCF/QCryptonPQCEngine_DCR.json) |
| **CCF Configuration** | [QCryptonPQCEngine_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCEngine/Data%20Connectors/QCryptonPQCEngine_CCF/QCryptonPQCEngine_PollingConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#qcrypton-pqc-engine) |

The QCrypton PQC Engine data connector ingests runtime cryptographic telemetry from PQC Engine instances deployed on F5 BIG-IP into Microsoft Sentinel through the QCrypton API. PQC Engine is an OpenSSL 3.x provider that adds ML-KEM-768/1024 and ML-DSA-65/87 post-quantum algorithms. This connector streams handshake negotiations, KEM operations, policy enforcement events, and vulnerable algorithm detections into the PQCEngine_CL table.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`PQCEngine_CL`](../tables/pqcengine-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **QCrypton API Key**: A QCrypton PQC Engine API key is required. Obtain one from the [QCrypton Portal](https://www.qcrypton.com).

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect QCrypton PQC Engine to Microsoft Sentinel**
This connector polls the QCrypton PQC Engine API to retrieve runtime cryptographic telemetry and ingest it into the **PQCEngine_CL** table in your Log Analytics workspace.
#### 1. API Key
Obtain your QCrypton API key from the [QCrypton Portal](https://www.qcrypton.com). Navigate to **Settings > API Keys** and generate a key with read access to engine telemetry.
#### 2. API Server URL
Enter the base URL of your QCrypton API server. The default is `https://api.qcrypton.com`. If you use a dedicated or regional instance, enter the URL provided by QCrypton.
- **QCrypton API Key**: (password field)
- **QCrypton API Server URL**: https://api.qcrypton.com
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

