# ESET Protect Platform

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/eset-logo.svg" alt="ESET Protect Platform Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Automation (SOAR),Security - Threat Protection |
| **Version** | 3.3.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2024-10-29 |
| **Last Updated** | 2026-11-25 |
| **Solution Folder** | [ESET Protect Platform](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ESET%20Protect%20Platform) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-eset-protect-platform) · Popularity: ⚪ Very Low (0%) |

ESET Protect Platform solution for Microsoft Sentinel ingests detections from [ESET Protect Platform](https://www.eset.com/int/business/protect-platform/) using the provided [Integration REST API](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ESET%20Protect%20Platform/Data%20Connectors). 

**Underlying Microsoft Technologies used:**

The ESET Protect Platform solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Codeless Connector Framework (CCF)](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

b. [Logs Ingestion API in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-ingestion-api-overview)

c. [Data Collection Rules (DCR)](https://docs.microsoft.com/azure/azure-monitor/essentials/data-collection-rule-overview)

d. [Azure Functions](https://azure.microsoft.com/services/functions/#overview)



## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **2 data connector(s)**:

- [ESET Connect Data Connector (via Codeless Connector Framework)](../connectors/esetconnectconnector.md)
- [ESET Protect Platform](../connectors/esetprotectplatform.md)

## Tables Used

This solution uses **5 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ESETInspectV2_CL`](../tables/esetinspectv2-cl.md) | [ESET Connect Data Connector (via Codeless Connector Framework)](../connectors/esetconnectconnector.md) | - |
| [`IntegrationTableIncidentsV2_CL`](../tables/integrationtableincidentsv2-cl.md) | [ESET Connect Data Connector (via Codeless Connector Framework)](../connectors/esetconnectconnector.md) | - |
| [`IntegrationTableIncidents_CL`](../tables/integrationtableincidents-cl.md) | [ESET Protect Platform](../connectors/esetprotectplatform.md) | - |
| [`IntegrationTableV2_CL`](../tables/integrationtablev2-cl.md) | [ESET Connect Data Connector (via Codeless Connector Framework)](../connectors/esetconnectconnector.md) | - |
| [`IntegrationTable_CL`](../tables/integrationtable-cl.md) | [ESET Protect Platform](../connectors/esetprotectplatform.md) | - |

## Content Items

This solution includes **1 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Parsers | 1 |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ESETProtectPlatform](../parsers/esetprotectplatform.md) | Normalizes ESET Protect Platform detections from the Azure Functions table (IntegrationTable_CL) and... | [`IntegrationTableV2_CL`](../tables/integrationtablev2-cl.md) *(read)*<br>[`IntegrationTable_CL`](../tables/integrationtable-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                         |
|-------------|--------------------------------|----------------------------------------------------------------------------|
| 3.3.2       | 10-12-2026                     | Promoted the ESET Connect CCF **Data Connector** to General Availability (GA). Clarified the CloudOfficeTenantUuid custom-table description, documented legacy Function App table schemas, and fixed its table names to IntegrationTable_CL and IntegrationTableIncidents_CL; CCF polling configuration is unchanged. |
| 3.3.1       | 20-11-2026                     | Corrected RestApiPoller delta-token property names and placement for incremental detection and incident ingestion. Transferred solution publisher and support ownership to Microsoft; the CCF connector is in public preview. |
| 3.3.0       | 02-07-2026                     | Created a new CCF Connector for all the products of ESET Protect Platform and updated the **Parser** to normalize data from both the legacy Azure Functions connector (IntegrationTable_CL) and the new CCF connector (IntegrationTableV2_CL)  |
| 3.1.1       | 25-04-2025                     | Add the location parameter to ARM template and update the email address.   |
| 3.1.0       | 06-02-2025                     | Updated **Data Connector** FunctionApp code to work with old param and new |
| 3.0.0       | 04-11-2024                     | Initial Solution Release                                                   |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

