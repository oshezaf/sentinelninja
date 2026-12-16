# Trellix

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Trellix Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Application |
| **Version** | 3.1.0 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2026-02-26 |
| **Last Updated** | 2026-12-07 |
| **Solution Folder** | [Trellix](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Trellix) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-trellix) · Popularity: ⚪ Very Low (0%) |

The [Trellix](https://www.trellix.com/products/epo/) solution for Microsoft Sentinel enables you to ingest Trellix ePO events into Microsoft Sentinel.
  
  **Underlying Microsoft Technologies used:** 

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

 • [Microsoft Sentinel Codeless Connector Framework](https://aka.ms/Sentinel-CCP_Platform)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Trellix Endpoint Security (via Codeless Connector Framework)](../connectors/trellixconnector.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`TrellixEvents_CL`](../tables/trellixevents-cl.md) | [Trellix Endpoint Security (via Codeless Connector Framework)](../connectors/trellixconnector.md) | - |

## Content Items

This solution includes **1 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Parsers | 1 |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [TrellixEvents](../parsers/trellixevents.md) | - | [`TrellixEvents_CL`](../tables/trellixevents-cl.md) *(read)* |

## Additional Documentation

> 📄 *Source: [Trellix/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Trellix/README.md)*

# Trellix for Microsoft Sentinel

The Trellix data connector ingests Trellix ePO events into the `TrellixEvents_CL` table.

## Upgrade an existing connection

1. Before upgrading, open the legacy Trellix connector page, select **Disconnect Connector**, and confirm that the legacy connection is disconnected.
2. Upgrade the Trellix solution.
3. Open the updated connector, select **Add Trellix connection**, and reconnect using a unique **Connection Alias**.
4. In Microsoft Sentinel Logs, verify that new events from your instance are arriving in `TrellixEvents_CL`. Filter on `TrellixApiBaseUrl` to distinguish your instance from others.

If you already upgraded, an empty connection grid does not mean the legacy connection stopped. To avoid duplicate ingestion, do not add another connection for the same Trellix instance until you confirm the legacy connection is disconnected.

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                     |
|-------------|--------------------------------|--------------------------------------------------------|
| 3.1.0       | 03-12-2026                     | Added upgrade and reconnection guidance to the Trellix data connector and customer README. |
| 3.0.3       | 11-11-2026                     | Added multi-instance support to the **Data Connector**. |
| 3.0.2       | 08-07-2026                     | Remove unsupported template attributes from table definition     |
| 3.0.1       | 03-04-2026                     | Move **Trellix solution** to GA, remove preview state. |
| 3.0.0       | 26-02-2026                     | Introduce the Trellix solution with a **CCF Data Connector** and parser       |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

