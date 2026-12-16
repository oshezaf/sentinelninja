# QCrypton PQC Scanner Agent

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/qcrypton.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `QCryptonPQCScannerAgentCCPDefinition` |
| **Publisher** | QCrypton, Inc. |
| **Used in Solutions** | [QCryptonPQCScannerAgent](../solutions/qcryptonpqcscanneragent.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [QCryptonPQCScannerAgent_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCScannerAgent/Data%20Connectors/QCryptonPQCScannerAgent_ConnectorDefinition.json) |
| **DCR Definition Files** | [QCryptonPQCScannerAgent_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCScannerAgent/Data%20Connectors/QCryptonPQCScannerAgent_DCR.json) |
| **CCF Configuration** | [QCryptonPQCScannerAgent_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCScannerAgent/Data%20Connectors/QCryptonPQCScannerAgent_PollingConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#qcrypton-pqc-scanner-agent) |

The [QCrypton PQC Scanner Agent](https://www.qcrypton.com/) data connector ingests post-quantum cryptography readiness findings from internal network scans into Microsoft Sentinel through the QCrypton API. The Scanner Agent probes TLS posture on VNet-internal Azure endpoints and network appliances including F5 BIG-IP, Check Point, Palo Alto, Cisco ASA, and Fortinet FortiGate. Findings include quantum-vulnerable certificates, weak TLS configurations, classical key exchanges, and PQC readiness status.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`PQReadiness_CL`](../tables/pqreadiness-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **QCrypton API Key**: A QCrypton PQC Scanner Agent API key is required. Obtain one from the [QCrypton Portal](https://www.qcrypton.com).

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect QCrypton PQC Scanner Agent to Microsoft Sentinel**
This connector polls the QCrypton PQC Scanner Agent API to retrieve post-quantum cryptography readiness findings from internal network scans and ingest them into the **PQReadiness_CL** table in your Log Analytics workspace.
#### 1. Deploy the Scanner Agent
Deploy the QCrypton PQC Scanner Agent as an Azure Container App in your VNet. Follow the [deployment guide](https://www.qcrypton.com/docs/scanner-agent) to configure appliance targets (F5 BIG-IP, Check Point, Palo Alto, Cisco, Fortinet) and Azure endpoint discovery.
#### 2. API Key
Obtain your QCrypton API key from the [QCrypton Portal](https://www.qcrypton.com). Navigate to **Settings > API Keys** and generate a key with read access to agent scan findings.
#### 3. API Server URL
Enter the base URL of your QCrypton API server. The default is `https://api.qcrypton.com`. If you use a dedicated or regional instance, enter the URL provided by QCrypton.
- **QCrypton API Key**: (password field)
- **QCrypton API Server URL**: https://api.qcrypton.com
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

