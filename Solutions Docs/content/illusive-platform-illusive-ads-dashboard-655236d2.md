# Illusive ADS Dashboard

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into unauthorized lateral movement in your organization's network.
Illusive ADS is designed to paralyzes attackers and eradicates in-network threats by creating a hostile environment for the attackers across all the layers of the attack surface.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Illusive Platform](../solutions/illusive-platform.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [illusiveAttackManagementSystem](../connectors/illusiveattackmanagementsystem.md), [illusiveAttackManagementSystemAma](../connectors/illusiveattackmanagementsystemama.md), [CefAma](../connectors/cefama.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Illusive%20Platform/Workbooks/IllusiveADS.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | IllusiveADSWorkbook |
| **Title** | Illusive ADS Dashboard |
| **Provider** | Illusive |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | CommonSecurityLog |
| **Data Connector Dependencies** | illusiveAttackManagementSystem, illusiveAttackManagementSystemAma, CefAma |
| **Logo** | illusive_logo_workbook.svg |
| **Preview Images** | IllusiveADSWhite.png, IllusiveADSBlack.png |

## Alternative Source Locations

- [Workbooks/IllusiveADS.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/IllusiveADS.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `DeviceEventClassID in "illusive:access,illusive:login,illusive:suspicious"`<br>`Message !contains "hasForensics"`<br>`SourceHostName != "Failed to obtain"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Illusive Platform](../solutions/illusive-platform.md)

