# Cyble Vision IOC

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/CybleLogo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `CybleVisionIOC` |
| **Publisher** | Cyble |
| **Used in Solutions** | [Cyble Vision](../solutions/cyble-vision.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [CybleVisionIOC_DataConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyble%20Vision/Data%20Connectors/CybleVisionIOC_CCF/CybleVisionIOC_DataConnectorDefinition.json) |
| **DCR Definition Files** | [CybleVisionIOC_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyble%20Vision/Data%20Connectors/CybleVisionIOC_CCF/CybleVisionIOC_DCR.json) |
| **CCF Configuration** | [CybleVisionIOC_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyble%20Vision/Data%20Connectors/CybleVisionIOC_CCF/CybleVisionIOC_PollingConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging`, `POST` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#cyble-vision-ioc) |

The **Cyble Vision IOC** CCF Data Connector ingests Indicators of Compromise (IPs, domains, URLs, email addresses and file hashes) from the Cyble Vision Threat Intelligence API into the native [ThreatIntelIndicators](https://learn.microsoft.com/azure/azure-monitor/reference/tables/threatintelindicators) table using the Codeless Connector Framework. Indicators are written with `SourceSystem == "CybleVisionIOC"`, so they participate in Microsoft Sentinel threat-intelligence matching (TI Map analytics rules), hunting and enrichment like any other threat-intelligence source.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | `SourceSystem == "CybleVisionIOC"` | ✓ | ✓ | ✗ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Cyble Vision API token**: An API Token from Cyble Vision Platform with access to the Threat Intelligence IOC API is required.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Step 1 - Generating API Token from Cyble Platform**

Navigate to [Cyble Platform](https://cyble.ai/utilities/access-apis) and log in using your Cyble Vision credentials.

Once logged in, go to the left-hand panel and scroll down to **Utilities**. Click on **Access APIs**. On the top-right corner of the page, click the **+ (Add)** icon to generate a new API key. Provide an alias (a friendly name for your key) and click **Generate**. Copy the generated API token and store it securely.

**2. STEP 2 - Configure the Data Connector**

Return to Microsoft Sentinel and open the **Cyble Vision IOC** data connector configuration page. Paste your Cyble API Token into the **API Token** field and set the polling interval.

Indicators are written to the native **ThreatIntelIndicators** table. Query them with:
`ThreatIntelIndicators | where SourceSystem == "CybleVisionIOC"`
- **API Token**: (password field)
- **IOC Types** (multi-select)
  - Domain
  - FileHash-MD5
  - FileHash-SHA1
  - FileHash-SHA256
  - IPv4
  - ... and 3 more options
- **Minimum Risk Score (0-100)**
- **Maximum Risk Score (0-100)**
- **Confidence Rating**
- **Target Regions (optional)** (multi-select)
  - Asia & Pacific (APAC)
  - Australia and New Zealand (ANZ)
  - Europe & UK
  - Middle East & Africa (MEA)
  - North America (NA)
  - ... and 2 more options
- **Target Industries (optional)** (multi-select)
  - Aerospace & Defense
  - Agriculture & Livestock
  - Automotive
  - BFSI
  - Chemicals
  - ... and 22 more options
- **Target Countries (optional)** (multi-select)
  - Afghanistan
  - Aland Islands
  - Albania
  - Algeria
  - American Samoa
  - ... and 242 more options
- **Behaviour Tags (optional)**: All behaviour tags
- **Threat Actors (optional)**: All threat actors
- **Malwares (optional)**: All malwares
- **Query Interval (in minutes)**: Enter Time in Minutes (e.g., 60)
- Click 'Connect' to establish connection

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

