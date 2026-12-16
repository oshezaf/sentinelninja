# WhoisXML API - Lookalikes of your brand in the typosquatting feed

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This query searches for domains in the last 14 days of the WhoisXML API Bulk Registration Risk (typosquatting) feed that contain a keyword from your brand keyword watchlists, whether or not anyone resolved them.

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | [WhoisXML API](../solutions/whoisxml-api.md) |
| **ID** | `e472307f-dee6-4a17-9ffa-f2bb9613aa2b` |
| **Tactics** | ResourceDevelopment |
| **Techniques** | T1583.001 |
| **Required Connectors** | [WhoisXMLAPIFeeds](../connectors/whoisxmlapifeeds.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API/Hunting%20Queries/WhoisXMLBrandLookalikesRegistered.yaml) |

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
| [`WhoisXMLTyposquatting_CL`](../tables/whoisxmltyposquatting-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Hunting Queries](hunting-queries.md) · [Back to WhoisXML API](../solutions/whoisxml-api.md)

