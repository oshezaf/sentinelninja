# Workday

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/workday-logo.svg" alt="Workday Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Application |
| **Version** | 3.2.1 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2024-02-15 |
| **Last Updated** | 2026-10-27 |
| **Solution Folder** | [Workday](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Workday) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-workday) · Rating: ★★★★☆ 4.4/5 (2,372 ratings) · Popularity: 🟡 Low (44%) |

The [Workday](https://www.workday.com/) solution for Microsoft Sentinel enables you to ingest User Activity Logs from Workday into Microsoft Sentinel using [Workday's API](https://community.workday.com/sites/default/files/file-hosting/restapi/index.html#privacy/v1/get-/activityLogging). 

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in Preview state or might result in additional ingestion or operational costs:

a. [Codeless Connector Platform (CCP)](https://learn.microsoft.com/en-us/azure/sentinel/create-custom-connector#connect-with-the-codeless-connector-platform).

## Data Connectors

This solution provides **1 data connector(s)**:

- [Workday User Activity (via Codeless Connector Framework)](../connectors/workdayccpdefinition.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ASimAuditEventLogs`](../tables/asimauditeventlogs.md) | [Workday User Activity (via Codeless Connector Framework)](../connectors/workdayccpdefinition.md) | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                           |
|-------------|--------------------------------|--------------------------------------------------------------|
| 3.2.1       | 22-10-2026                     | Updated the Workday Data Connector to distinguish multi-instance logs using the source API endpoint in AdditionalFields.WorkdayDomain; added an environment summary query and upgrade guidance. |
| 3.2.0       | 07-10-2026                     | Added multi-instance support for the Workday **Data Connector**. |
| 3.1.0       | 18-08-2026                     | Added support for a configurable page size for the Workday data connector and aliases and grid management. |
| 3.0.3       | 23-12-2025                     | Updated page size for the Workday **Data connector** and configure the query window + updated **Data Connector** to support dynamic Redirect URI|
| 3.0.2       | 02-04-2025                     | Updated **Data Connector** guidelines.     |
| 3.0.1       | 10-01-2025                     | Transitioned the **CCP Connector** to General Availability (GA).     |
| 3.0.0       | 13-03-2024                     | Initial Solution Release.                                     |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

