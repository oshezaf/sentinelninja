# ⚠️ Cyolo

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Cyolo_Logo.svg" alt="Cyolo Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Cyolo |
| **Support Tier** | Partner |
| **Support Link** | [https://cyolo.io/contact-us](https://cyolo.io/contact-us) |
| **Categories** | Security - Network |
| **Version** | 3.0.0 |
| **Author** | Cyolo - support@cyolo.io |
| **First Published** | 2026-11-08 |
| **Solution Folder** | [Cyolo](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyolo) |

The [Cyolo](https://www.cyolo.io/) solution for Microsoft Sentinel contains two CCF-based data connectors that ingest Cyolo Zero-Trust Access logs into your Microsoft Sentinel workspace: activity logs (user access events, authentication, and sessions) and audit logs (administrative actions, configuration changes, and compliance events). Each connector can be enabled independently.

## Data Connectors

This solution provides **2 data connector(s)**:

- [Cyolo Activity](../connectors/cyoloactivityccfdefinition.md)
- [Cyolo Audit](../connectors/cyoloauditccfdefinition.md)

## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CyoloActivity_CL`](../tables/cyoloactivity-cl.md) | [Cyolo Activity](../connectors/cyoloactivityccfdefinition.md) | - |
| [`CyoloAudit_CL`](../tables/cyoloaudit-cl.md) | [Cyolo Audit](../connectors/cyoloauditccfdefinition.md) | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                              |
|-------------|--------------------------------|-----------------------------------------------------------------|
| 3.0.0       | 09-11-2026                     | Initial release of the Cyolo CCF solution, with two CCF data connectors: Cyolo Activity (`CyoloActivity_CL`) and Cyolo Audit (`CyoloAudit_CL`). Each includes a connector definition, DCR, polling configuration, and custom table. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

