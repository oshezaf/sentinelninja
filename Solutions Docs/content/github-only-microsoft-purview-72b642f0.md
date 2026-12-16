# Microsoft Purview

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Sets the time name for analysis

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [MicrosoftAzurePurview](../connectors/microsoftazurepurview.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/MicrosoftPurviewInformationProtection.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | sentinel-MicrosoftPurview |
| **Title** | Microsoft Purview |
| **Provider** | Microsoft |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | AzureDiagnostics |
| **Data Connector Dependencies** | MicrosoftAzurePurview |
| **Logo** | MicrosoftPurview.svg |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) | `Operation == "SensitivityLabelApplied"` | ✓ | ✗ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [MicrosoftPurviewInformationProtection](../connectors/microsoftpurviewinformationprotection.md) | [Microsoft Purview Information Protection](../solutions/microsoft-purview-information-protection.md) |

**Solutions:** [Microsoft Purview Information Protection](../solutions/microsoft-purview-information-protection.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

