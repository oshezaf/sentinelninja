# BigID Integration for Azure Sentinel

*Solution: BigID*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/bigid.svg" alt="BigID Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | BigID |
| **Support Tier** | Partner |
| **Support Link** | [https://support.bigid.com](https://support.bigid.com) |
| **Categories** | Compliance,Security - Information Protection,Storage |
| **Version** | 3.1.0 |
| **Author** | BigID - mhebrard@bigid.com |
| **First Published** | 2025-10-07 |
| **Last Updated** | 2026-12-11 |
| **Solution Folder** | [BigID](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/BigID) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/big-id.azure-sentinel-solution-bigid) · Popularity: ⚪ Very Low (0%) |

The [BigID](https://bigid.com/data-security-posture-management/) solution for Microsoft Sentinel enables you to ingest BigID DSPM cases, classifier inventory, data source context, and affected catalog objects into Microsoft Sentinel, with a normalizing KQL parser (BigIDDSPMCases), an interactive DSPM Posture & Case Triage Workbook, and an on-demand 1,000-object evidence Playbook.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Codeless Connector Framework (CCF) and Azure Monitor Logs Ingestion API](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

b. [Azure Logic Apps](https://learn.microsoft.com/azure/logic-apps/logic-apps-overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [BigID DSPM connector](../connectors/bigiddspmcasesconnectordefinition.md)

## Tables Used

This solution uses **5 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`BigIDDSPMCaseClassifiers_CL`](../tables/bigiddspmcaseclassifiers-cl.md) | [BigID DSPM connector](../connectors/bigiddspmcasesconnectordefinition.md) | Workbooks |
| [`BigIDDSPMCases_CL`](../tables/bigiddspmcases-cl.md) | [BigID DSPM connector](../connectors/bigiddspmcasesconnectordefinition.md) | Workbooks |
| [`BigIDDSPMEvidence_CL`](../tables/bigiddspmevidence-cl.md) | [BigID DSPM connector](../connectors/bigiddspmcasesconnectordefinition.md) | Workbooks |
| [`Operation`](../tables/operation.md) | - | Workbooks |
| [`Usage`](../tables/usage.md) | - | Workbooks |

## Content Items

This solution includes **3 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Workbooks | 1 |
| Playbooks | 1 |
| Parsers | 1 |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [BigIDDSPMOverview](../content/bigid-bigiddspmoverview-bc448c44.md) | - | [`BigIDDSPMCaseClassifiers_CL`](../tables/bigiddspmcaseclassifiers-cl.md)<br>[`BigIDDSPMCases_CL`](../tables/bigiddspmcases-cl.md)<br>[`BigIDDSPMEvidence_CL`](../tables/bigiddspmevidence-cl.md)<br>[`Operation`](../tables/operation.md)<br>[`Usage`](../tables/usage.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [BigID DSPM - Fetch Full Case Catalog Objects (Workbook On-Demand)](../content/bigid-bigid-dspm-fetch-full-case-catalog-objects-workbook-on-demand-2bd64dd7.md) | On-demand Microsoft Sentinel Playbook invoked from the BigID DSPM Workbook via ARM Action. Queries B... | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [BigIDDSPMCases](../parsers/bigiddspmcases.md) | - | [`BigIDDSPMCaseClassifiers_CL`](../tables/bigiddspmcaseclassifiers-cl.md) *(read)*<br>[`BigIDDSPMCases_CL`](../tables/bigiddspmcases-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|------------|-------------------------------|-------------------------------------------------------------------------------------------|
| 3.1.0      | 23-11-2026    | Updated BigID DSPM CCF **Data Connector** to ingest DSPM cases (`BigIDDSPMCases_CL`), classifier inventory (`BigIDDSPMCaseClassifiers_CL`), and on-demand full catalog evidence (`BigIDDSPMEvidence_CL`), added `BigIDDSPMCases` KQL **Parser**, interactive `BigIDDSPMOverview` **Workbook**, and on-demand 1,000-object catalog evidence **Playbook** (`BigID-GetCaseAssetEvidence`). |
| 3.0.1      | 28-06-2026    | Catalog query adjusted to fix an issue where CCF doesn't poll any catalog object in specific environments |
| 3.0.0      | 13-01-2026    | First version of a BigID DSPM CCF Connector. <br/> BigID DSPM CCF Connector now using JWT user token authentication <br/> BigID DSPM Asset expansion and mapping |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

