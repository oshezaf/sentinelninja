# Check Point Exposure Management Threat Intelligence IoC for Microsoft Sentinel

*Solution: Check Point Cyberint IOC*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/checkpoint.svg" alt="Check Point Cyberint IOC Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Check Point |
| **Support Tier** | Partner |
| **Support Link** | [https://www.checkpoint.com/support-services/contact-support/](https://www.checkpoint.com/support-services/contact-support/) |
| **Categories** | Security - Threat Intelligence |
| **Version** | 3.0.5 |
| **Author** | Check Point - support@checkpoint.com |
| **First Published** | 2025-04-29 |
| **Last Updated** | 2026-09-14 |
| **Solution Folder** | [Check Point Cyberint IOC](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Check%20Point%20Cyberint%20IOC) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/checkpoint.azure-sentinel-checkpoint-cyberint-ioc) · Popularity: 🟡 Low (43%) |

Cyberint, a Check Point company, provides Microsoft Sentinel integration to streamline critical IOC and bring enriched threat intelligence from the Infinity External Risk Management solution into Microsoft Sentinel. This simplifies the process of tracking the status of tickets with automatic sync updates across systems. Using this new integration for Microsoft Sentinel, existing Cyberint and Microsoft Sentinel customers can easily pull logs based on Cyberint's findings into Microsoft Sentinel platform.

## Data Connectors

This solution provides **1 data connector(s)**:

- [Check Point Cyberint IOC Connector](../connectors/checkpointcyberintioc.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`iocsent_CL`](../tables/iocsent-cl.md) | [Check Point Cyberint IOC Connector](../connectors/checkpointcyberintioc.md) | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**       |
| ----------- | ------------------------------ | ------------------------ |
| 3.0.5       | 21-08-2026                     | Fixed ARM template expression escaping in the data connector polling config (stray `]`) that caused the **Connect** deployment to fail with a template language expression parse error.<br>Fixed feed polling request body to send strict JSON (double-quoted): the Argos API now rejects single-quoted bodies with 422 Unprocessable Entity. |
| 3.0.4       | 02-06-2026                     | Updated support contact information and documentation links. |
| 3.0.2       | 03-04-2026                     | Fixed table schema definition causing connector creation failure.<br>Fixed apiEndpoint URL construction (removed duplicate https:// prefix).<br>Added Customer Name configuration field.<br>Improved connector UI with field descriptions, placeholders, and password masking for API Token.<br>Updated connector description and prerequisites text. |
| 3.0.1       | 12-09-2025                     | Replaces the variable reference for graphQueriesTableName with the explicit table name **'iocsent_CL'** |
| 3.0.0       | 17-06-2025                     | Initial Solution release. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

