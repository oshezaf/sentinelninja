# WhoisXML API - Bulk registration groups resolved from your estate

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This query searches for WhoisXML API Bulk Registration Risk groups of the last 14 days with two or more member domains resolved in your DNS logs, a sign of a campaign rather than a single lookalike.

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | [WhoisXML API](../solutions/whoisxml-api.md) |
| **ID** | `a12e8e34-d2a7-4003-8e01-926e3dd7bb70` |
| **Tactics** | ResourceDevelopment, InitialAccess |
| **Techniques** | T1583.001, T1566.002 |
| **Required Connectors** | [WhoisXMLAPIFeeds](../connectors/whoisxmlapifeeds.md), [DNS](../connectors/dns.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API/Hunting%20Queries/WhoisXMLTyposquatGroupsContacted.yaml) |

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

