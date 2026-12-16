# Netcraft Domain Detection - Operations

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Aggregate view of Integration Gateway Domain Detection results with risk, tags, and latest-state rollups.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [NetcraftIntegrationGatewayDefinition](../connectors/netcraftintegrationgatewaydefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/NetcraftIntegrationGateway/Workbooks/NetcraftDomainDetectionOperations.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | NetcraftDomainDetectionOperationsWorkbook |
| **Title** | Netcraft Domain Detection - Operations |
| **Provider** | Netcraft |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | NetcraftDomainDetection_CL |
| **Data Connector Dependencies** | NetcraftIntegrationGatewayDefinition |
| **Logo** | netcraft.svg |
| **Preview Images** | NetcraftDomainDetectionOperationsBlack.png, NetcraftDomainDetectionOperationsWhite.png |

## Alternative Source Locations

- [Workbooks/NetcraftDomainDetectionOperations.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/NetcraftDomainDetectionOperations.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`NetcraftDomainDetection_CL`](../tables/netcraftdomaindetection-cl.md) |  | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md)

