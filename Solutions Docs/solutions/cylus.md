# ⚠️ Cylus

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Cylus.svg" alt="Cylus Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Cylus |
| **Support Tier** | Partner |
| **Support Link** | [https://support.cylus.com](https://support.cylus.com) |
| **Categories** | Security - Network |
| **Version** | 3.1.0 |
| **Author** | Cylus - support@cylus.com |
| **First Published** | 2023-11-06 |
| **Last Updated** | 2026-11-29 |
| **Solution Folder** | [Cylus](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cylus) |
| **Pre-requisites** | [Common Event Format](common-event-format.md) |

The [CylusOne](https://www.cylus.com/) solution for Microsoft Sentinel enables you to ingest security alerts, audit logs and system health logs from the CylusOne rail cybersecurity platform into Microsoft Sentinel.

The solution has two data connectors. Use one of them:

1. **CylusOne via AMA**: CylusOne sends Common Event Format (CEF) logs to a Linux log forwarder with the Azure Monitor Agent. This connector depends on the Common Event Format solution, which is installed as part of this solution installation.

2. **CylusOne (via Codeless Connector Framework)**: CylusOne pushes events directly to the Azure Monitor Logs Ingestion API. No log forwarder is necessary.

Both connectors write to the **CommonSecurityLog** table.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Azure Monitor Agent (AMA)](https://learn.microsoft.com/azure/azure-monitor/agents/agents-overview)

b. [Common Event Format (CEF) via AMA](https://learn.microsoft.com/azure/sentinel/connect-cef-ama)

c. [Microsoft Sentinel Codeless Connector Framework](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

d. [Azure Monitor Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)

**NOTE:** Microsoft recommends installation of CEF via AMA Connector. The legacy CEF connector that uses the Log Analytics agent was deprecated on **Aug 31, 2024**.

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [Common Event Format](common-event-format.md) |

## Data Connectors

This solution provides **2 data connector(s)**:

- [CylusOne via AMA](../connectors/cylus.md)
- [CylusOne (via Codeless Connector Framework)](../connectors/cylusonepush.md)

Connectors from dependency solutions:

- [Common Event Format (CEF)](../connectors/cef.md) *(dependency on [Common Event Format](common-event-format.md))*
- [Common Event Format (CEF) via AMA](../connectors/cefama.md) *(dependency on [Common Event Format](common-event-format.md))*

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | [Common Event Format (CEF)](../connectors/cef.md) (dependency), [Common Event Format (CEF) via AMA](../connectors/cefama.md) (dependency), [CylusOne (via Codeless Connector Framework)](../connectors/cylusonepush.md), [CylusOne via AMA](../connectors/cylus.md) | - |

## Content Items

This solution includes **1 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Parsers | 1 |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [CylusOneAlerts](../parsers/cylusonealerts.md) | - | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                                                   |
|-------------|--------------------------------|----------------------------------------------------------------------------------------------------------------------|
| 3.1.0       | 29-11-2026                     | Migrated the **CylusOne** CEF data connector to AMA, added the **CylusOne (via Codeless Connector Framework)** data connector, and updated the **CylusOneAlerts** parser (fixed column names, added `AffectedAssets`). |
| 3.0.0       | 06-11-2023                     | Initial Solution Release |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

