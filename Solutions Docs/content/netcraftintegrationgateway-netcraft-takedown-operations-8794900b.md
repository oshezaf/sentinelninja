# Netcraft Takedown - Operations

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Aggregate view of Integration Gateway Takedown records, notes, and tag changes with attack_type / domain_attack / hostname_attack latest-state rollups and TakedownId/GroupId drill-down.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [NetcraftIntegrationGatewayDefinition](../connectors/netcraftintegrationgatewaydefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/NetcraftIntegrationGateway/Workbooks/NetcraftTakedownOperations.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | NetcraftTakedownOperationsWorkbook |
| **Title** | Netcraft Takedown - Operations |
| **Provider** | Netcraft |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | NetcraftTakedown_CL |
| **Data Connector Dependencies** | NetcraftIntegrationGatewayDefinition |
| **Logo** | netcraft.svg |
| **Preview Images** | NetcraftTakedownOperationsBlack.png, NetcraftTakedownOperationsWhite.png |

## Alternative Source Locations

- [Workbooks/NetcraftTakedownOperations.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/NetcraftTakedownOperations.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Tables Used

This content item queries data from the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`NetcraftTakedown_CL`](../tables/netcrafttakedown-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md)

