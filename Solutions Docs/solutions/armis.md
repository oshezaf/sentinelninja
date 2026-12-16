# Armis

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Armis.svg" alt="Armis Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Armis Corporation |
| **Support Tier** | Partner |
| **Support Link** | [https://support.armis.com/](https://support.armis.com/) |
| **Categories** | Security - Network |
| **Version** | 3.3.0 |
| **Author** | Armis - support@armis.com |
| **First Published** | 2022-08-02 |
| **Last Updated** | 2026-12-01 |
| **Solution Folder** | [Armis](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Armis) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/armisinc1668090987837.armis-solution) · Popularity: 🟡 Low (41%) |

The [Armis](https://www.armis.com/) Solution gives the capability to ingest Armis Devices, Alerts and device Activities into Microsoft Sentinel through the Armis REST API.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **3 data connector(s)** (plus 2 discovered⚠️):

- [Armis Activities](../connectors/armisactivities.md) ⚠️
- [Armis Alerts](../connectors/armisalerts.md) ⚠️
- [Armis Alerts Activities](../connectors/armisalertsactivities.md)
- [Armis Audit Logs (via Codeless Connector Framework)](../connectors/armisauditlogccpconnectordefinition.md)
- [Armis Devices](../connectors/armisdevices.md)

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

## Tables Used

This solution uses **4 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ArmisAuditLog_CL`](../tables/armisauditlog-cl.md) | [Armis Audit Logs (via Codeless Connector Framework)](../connectors/armisauditlogccpconnectordefinition.md) | - |
| [`Armis_Activities_CL`](../tables/armis-activities-cl.md) | [Armis Activities](../connectors/armisactivities.md), [Armis Alerts Activities](../connectors/armisalertsactivities.md) | - |
| [`Armis_Alerts_CL`](../tables/armis-alerts-cl.md) | [Armis Alerts](../connectors/armisalerts.md), [Armis Alerts Activities](../connectors/armisalertsactivities.md) | - |
| [`Armis_Devices_CL`](../tables/armis-devices-cl.md) | [Armis Devices](../connectors/armisdevices.md) | - |

## Content Items

This solution includes **5 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Parsers | 4 |
| Playbooks | 1 |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Armis Update Alert Status](../content/armis-armis-update-alert-status-f60ff46e.md) | Armis Update Alert Status playbook would be responsible to update the Alert status from the sentinel... | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ArmisActivities](../parsers/armisactivities.md) | - | [`Armis_Activities_CL`](../tables/armis-activities-cl.md) *(read)* |
| [ArmisAlerts](../parsers/armisalerts.md) | - | [`Armis_Alerts_CL`](../tables/armis-alerts-cl.md) *(read)* |
| [ArmisAuditLogs](../parsers/armisauditlogs.md) | - | [`ArmisAuditLog_CL`](../tables/armisauditlog-cl.md) *(read)* |
| [ArmisDevice](../parsers/armisdevice.md) | - | [`Armis_Devices_CL`](../tables/armis-devices-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.3.0       | 23-10-2026                     | Added Armis Audit Logs data connector (via Codeless Connector Framework) (Preview).|
| 3.2.0       | 05-12-2025                     | Log Ingestion Support.|
| 3.1.1       | 19-05-2025                     | Updated Armis AlertActivity and Armis Device Data connectors to add keyvault for storing Armis Access Token and Severity parameter in AlertActivity.|
| 3.1.0       | 11-09-2024                     | Updated Armis Alerts Data connector to ingest Armis Activities associated with only Armis Alerts.|
| 3.0.3       | 26-08-2024                     | Updated the python runtime version to **3.11**|
| 3.0.2       | 03-05-2024                     | Repackaged for parser issue fix on reinstall|
| 3.0.1       | 15-04-2024                     | Added Deploy to Azure Government button in **Data connectors**|
| 3.0.0       | 03-11-2023                     | Fixed vulnerability related issue by passing the scret key in the body of the request instead of the param in the data connector and playbook        |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

