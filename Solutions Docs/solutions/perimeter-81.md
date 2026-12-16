# Perimeter 81

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Perimeter81_Logo.svg" alt="Perimeter 81 Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Network |
| **Version** | 3.0.0 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-06 |
| **Last Updated** | 2026-12-16 |
| **Solution Folder** | [Perimeter 81](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Perimeter%2081) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-perimeter81) · Popularity: ⚪ Very Low (0%) |

The [Perimeter 81](https://www.perimeter81.com/) Activity Logs connector sends Check Point SASE activity logs to Microsoft Sentinel using the Codeless Connector Framework (CCF) Push pattern and the Azure Monitor Logs Ingestion API. Events are parsed into the Perimeter81ActivityLogsV2 custom table while preserving the original payload.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Azure Monitor Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)

b. [Microsoft Entra ID](https://learn.microsoft.com/entra/fundamentals/what-is-entra)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)** (plus 1 discovered⚠️):

- [Perimeter 81 Activity Logs](../connectors/perimeter81activitylogs.md) ⚠️ 🔶
- [Perimeter 81 Activity Logs (Push Connector via Codeless Connector Framework)](../connectors/perimeter81pushconnector.md)

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`Perimeter81ActivityLogsV2_CL`](../tables/perimeter81activitylogsv2-cl.md) | [Perimeter 81 Activity Logs (Push Connector via Codeless Connector Framework)](../connectors/perimeter81pushconnector.md) | - |
| [`Perimeter81_CL`](../tables/perimeter81-cl.md) 🔶 | [Perimeter 81 Activity Logs](../connectors/perimeter81activitylogs.md) | - |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **1 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Workbooks | 1 |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Perimeter81OverviewWorkbook](../content/perimeter-81-perimeter81overviewworkbook-167f2993.md) | - | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|-------------|--------------------------------|--------------------|
| 3.0.0       | 15-12-2026                     | Converted the legacy **Data Connector** to a Codeless Connector Framework (CCF) Push connector and added the **Perimeter81ActivityLogs parser** to normalize legacy and new tables, with updated solution-packaged **Workbook v1.0.3** and sample queries; users of the earlier PR parser alias must replace **Perimeter81ActivityLogsV2** with **Perimeter81ActivityLogs** in their queries. Regenerated the V3 package with an explicitly scoped DCE resource ID and a cloud-independent uninstall URL; corrected the Check Point Portal event-forwarding documentation link. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

