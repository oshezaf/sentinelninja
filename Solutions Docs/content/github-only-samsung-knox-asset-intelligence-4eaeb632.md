# Samsung Knox Asset Intelligence

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This Knox Asset Intelligence for Microsoft Sentinel solution installs a workbook that summarizes the mobile security events reported by Samsung Knox devices over a selected reporting period. You can use this workbook to quickly assess the threat type and severity, or identify patterns and anomalies in order to help prioritize incident responses or further investigations.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [SamsungKnoxAssetIntelligence](../connectors/samsungknoxassetintelligence.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/SamsungKnoxAssetIntelligence.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | SamsungKnoxAssetIntelligence.json |
| **Title** | Samsung Knox Asset Intelligence |
| **Provider** | Samsung |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | Samsung_Knox_Audit_CL, Samsung_Knox_Application_CL, Samsung_Knox_System_CL, Samsung_Knox_Process_CL, Samsung_Knox_User_CL, Samsung_Knox_Network_CL |
| **Data Connector Dependencies** | SamsungKnoxAssetIntelligence |
| **Logo** | Samsung_Knox_Asset_Intelligence.svg |
| **Preview Images** | SamsungKnoxAssetIntelligenceBlack.png, SamsungKnoxAssetIntelligenceWhite.png |

## Tables Used

This content item queries data from the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`Samsung_Knox_Application_CL`](../tables/samsung-knox-application-cl.md) | ? | ✓ | ? |
| [`Samsung_Knox_Audit_CL`](../tables/samsung-knox-audit-cl.md) | ✓ | ✓ | ✓ |
| [`Samsung_Knox_Network_CL`](../tables/samsung-knox-network-cl.md) | ? | ✓ | ? |
| [`Samsung_Knox_Process_CL`](../tables/samsung-knox-process-cl.md) | ? | ✓ | ? |
| [`Samsung_Knox_System_CL`](../tables/samsung-knox-system-cl.md) | ? | ✓ | ? |
| [`Samsung_Knox_User_CL`](../tables/samsung-knox-user-cl.md) | ? | ✓ | ? |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [SamsungDCDefinition](../connectors/samsungdcdefinition.md) | [Samsung Knox Asset Intelligence](../solutions/samsung-knox-asset-intelligence.md) |

**Solutions:** [Samsung Knox Asset Intelligence](../solutions/samsung-knox-asset-intelligence.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

