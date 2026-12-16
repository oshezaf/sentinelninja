# One Identity

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This simple workbook gives an overview of sessions going through your SafeGuard for Privileged Sessions device.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [OneIdentity](../solutions/oneidentity.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [OneIdentity](../connectors/oneidentity.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/OneIdentity/Workbooks/OneIdentity.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | OneIdentityWorkbook |
| **Title** | One Identity |
| **Provider** | One Identity LLC. |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | CommonSecurityLog |
| **Data Connector Dependencies** | OneIdentity |
| **Logo** | oneIdentity_logo.svg |
| **Preview Images** | OneIdentityWhite.png, OneIdentityBlack.png |

## Alternative Source Locations

- [Workbooks/OneIdentity.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/OneIdentity.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `Activity in "ServerConnect,SessionClosed"`<br>`DeviceCustomString1Label == "Session ID"`<br>`DeviceProduct == "SPS"`<br>`DeviceVendor == "OneIdentity"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to OneIdentity](../solutions/oneidentity.md)

