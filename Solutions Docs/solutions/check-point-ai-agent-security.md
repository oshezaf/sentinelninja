# ⚠️ Check Point AI Agent Security

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/checkpoint.svg" alt="Check Point AI Agent Security Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Check Point |
| **Support Tier** | Partner |
| **Support Link** | [https://www.checkpoint.com/support-services/contact-support/](https://www.checkpoint.com/support-services/contact-support/) |
| **Categories** | Security - Threat Protection,Security - Cloud Security |
| **Version** | 3.2.2 |
| **Author** | Check Point - support@checkpoint.com |
| **First Published** | 2026-11-08 |
| **Solution Folder** | [Check Point AI Agent Security](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Check%20Point%20AI%20Agent%20Security) |

The [Check Point AI Agent Security](https://www.checkpoint.com) solution sends the risks Check Point identifies on AI agents to Microsoft Sentinel, where they contribute to each agent's risk in Microsoft Defender. Risks are written to the Microsoft-managed `PartnerRiskEvents` shared table through the Azure Monitor Logs Ingestion API.

**Underlying Microsoft Technologies used:**

These technologies may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) or incur ingestion or operational costs:

a. [Azure Monitor Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)

b. [Azure Monitor data collection rules](https://learn.microsoft.com/azure/azure-monitor/essentials/data-collection-rule-overview)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Check Point AI Agent Security](../connectors/checkpointaiagentsecurity.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`PartnerRiskEvents`](../tables/partnerriskevents.md) | [Check Point AI Agent Security](../connectors/checkpointaiagentsecurity.md) | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|---|---|---|
| 3.2.2       | 06-12-2026                     | Initial release of the **Check Point AI Agent Security** data connector. Sends the risks Check Point identifies on AI agents to the Microsoft-managed `PartnerRiskEvents` shared table through the Azure Monitor Logs Ingestion API; no custom table is created. The data collection rule renames ResourceId, ResourceType and ResourceName to TargetResourceId, TargetResourceType and TargetResourceName. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

