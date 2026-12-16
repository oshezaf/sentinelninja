# Cato Networks for Microsoft Sentinel

*Solution: CatoNetworks*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/catonetworks.svg" alt="CatoNetworks Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Cato Networks |
| **Support Tier** | Partner |
| **Support Link** | [https://support.catonetworks.com/](https://support.catonetworks.com/) |
| **Categories** | Security - Network,Security - Threat Protection |
| **Version** | 3.0.0 |
| **Author** | Cato Networks - support@catonetworks.com |
| **First Published** | 2026-08-18 |
| **Last Updated** | 2026-09-17 |
| **Solution Folder** | [CatoNetworks](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CatoNetworks) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/catonetworks.cato-networks-sentinel-ccf-push) · Popularity: 🟡 Low (47%) |

The Cato Networks solution pushes security and networking events from the Cato Management Application directly into Microsoft Sentinel using the Codeless Connector Framework (CCF) Push pattern. Events are delivered in near real time from the Cato Cloud into a custom Log Analytics table for hunting, analytics, and visualization.

## Data Connectors

This solution provides **1 data connector(s)**:

- [Cato Networks Events (Push)](../connectors/catonetworkseventspush.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CatoNetworksEvents_CL`](../tables/catonetworksevents-cl.md) | [Cato Networks Events (Push)](../connectors/catonetworkseventspush.md) | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.0.0       | 18-08-2026                     | Initial CCF Push connector for Cato events. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

