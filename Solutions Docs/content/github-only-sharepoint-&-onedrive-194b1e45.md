# SharePoint & OneDrive

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into SharePoint and OneDrive by tracing and analyzing all operations and activities.
You can view trends across user operation, find correlations between users and files, and identify interesting information such as user IP addresses.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `2.0.0` |
| **Required Connectors** | [Office365](../connectors/office365.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/SharePointAndOneDrive.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | SharePointAndOneDriveWorkbook |
| **Title** | SharePoint & OneDrive |
| **Provider** | Microsoft |
| **Version** | 2.0.0 |
| **Data Type Dependencies** | OfficeActivity |
| **Data Connector Dependencies** | Office365 |
| **Logo** | office365_logo.svg |
| **Preview Images** | SharePointAndOneDriveBlack1.png, SharePointAndOneDriveBlack2.png, SharePointAndOneDriveWhite1.png, SharePointAndOneDriveWhite2.png |

## Alternative Source Locations

- [Solutions/Microsoft 365/Workbooks/SharePointAndOneDrive.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Microsoft%20365/Workbooks/SharePointAndOneDrive.json) — **Query-equivalent, nonidentical companion**: 11 extracted workbook queries match exactly; full parsed JSON differs

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`OfficeActivity`](../tables/officeactivity.md) | `OfficeWorkload in "OneDrive,SharePoint"` | ✓ | ✗ | ✓ |
| [`Operation`](../tables/operation.md) |  | ✗ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

