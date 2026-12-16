# TheHive Solution

*Solution: TheHive*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="TheHive Logo" width="75" height="75">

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
| **First Published** | 2021-10-23 |
| **Last Updated** | 2026-12-07 |
| **Solution Folder** | [TheHive](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TheHive) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-thehive) · Rating: ★★★★★ 5.0/5 (1 ratings) · Popularity: 🟡 Low (19%) |

[TheHive](http://thehive-project.org/) solution provides the capability to ingest common The Hive events into Microsoft Sentinel through Webhooks. The Hive can notify external system of modification events (case creation, alert update, task assignment) in real time. When a change occurs in The Hive, an HTTPS POST request with event information is sent to a callback data connector URL.  Refer to [Webhooks documentation](https://docs.thehive-project.org/thehive/legacy/thehive3/admin/webhooks/) for more information.
 
**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs: 
 
 a. [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api) b. [Azure Functions ](https://azure.microsoft.com/services/functions/#overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **1 data connector(s)** (plus 1 discovered⚠️):

- [TheHive (via Codeless Connector Framework)](../connectors/thehiveconnector.md)
- [TheHive Project - TheHive](../connectors/thehiveprojectthehive.md) ⚠️ 🔶

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`TheHiveData_CL`](../tables/thehivedata-cl.md) | [TheHive (via Codeless Connector Framework)](../connectors/thehiveconnector.md) | - |
| [`TheHive_CL`](../tables/thehive-cl.md) 🔶 | [TheHive Project - TheHive](../connectors/thehiveprojectthehive.md) | - |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **4 content item(s)** (3 in solution, 1 discovered 🔍):

| Content Type | Total | In Solution | Discovered |
|:-------------|------:|------------:|-----------:|
| Playbooks | 3 | 3 | - |
| Parsers | 1 | 0 | 1 |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [The Hive - Create alert](../content/thehive-the-hive-create-alert-8e031e26.md) | Once a new Microsoft Sentinel incident is created, this playbook gets triggered and performs the fol... | - |
| [The Hive - Create case](../content/thehive-the-hive-create-case-b237f99e.md) | Once a new Microsoft Sentinel incident is created, this playbook gets triggered and performs the fol... | - |
| [The Hive - Lock user](../content/thehive-the-hive-lock-user-7287740c.md) | Once a new Microsoft Sentinel incident is created, this playbook gets triggered and performs the fol... | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [TheHive](../parsers/thehive.md) ⚠️ | - | [`TheHive_CL`](../tables/thehive-cl.md) *(read)* |

> ⚠️ Items marked with ⚠️ are not listed in the Solution JSON file. They were discovered by scanning the solution folder and may be legacy items, under development, or excluded from the official solution package.

## Additional Documentation

> 📄 *Source: [TheHive/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TheHive/README.md)*

The TheHive data connector polls the TheHive REST API for cases, tasks, and alerts. For information about sending data to TheHive from Microsoft Sentinel, see the [TheHive playbooks](Playbooks/readme.md).

## Upgrade an existing data connection

1. **Before upgrading**, open the existing TheHive data connector page in Microsoft Sentinel and select **Disconnect** for the legacy connection.
2. Upgrade the TheHive solution. Open the updated data connector page and select **Add Connection**. Enter a unique **Connection Alias**, the **TheHive Base URL**, and your API key. Reusing an alias updates that connection rather than adding an independent one.
3. Use the connector's data queries to verify that new records from TheHive are arriving. Historical records alone don't confirm that the new connection is working.

If you already upgraded and cannot see or manage your legacy connection, an empty grid does not mean the legacy poller has stopped. Do not add a connection for the same endpoint until the legacy connection is confirmed disconnected. Upgrading the solution does not migrate legacy connection metadata.

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 |
|-------------|--------------------------------|--------------------------------------------------------------------|
| 3.1.0       | 03-12-2026                     | Added TheHive data connector upgrade guidance: disconnect the legacy connection before upgrading, reconnect with a unique alias, and verify ingestion. Expanded the TheHiveData_CL column descriptions. |
| 3.0.3       | 06-11-2026                     | Adding multi-instance support                                      |
| 3.0.2       | 06-04-2026                     | codeless **Data Connector** bases on Rest + api polling Moved to GA + small fix to avoid arm-ttk validation issue		|  
| 3.0.1       | 05-03-2026                     | codeless **Data Connector** bases on Rest api polling		|  
| 3.0.0       | 05-09-2023                     | Manual deployment instructions updated for **Data Connector**		|

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

