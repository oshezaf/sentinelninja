# WhoisXML API - DNS lookups that preceded a domain's listing as newly registered

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This query searches for DNS lookups in the last 3 days of domains whose WhoisXML API newly registered domain rows first reached this workspace in the last day, so lookups made before the domain was listed are not missed.

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | [WhoisXML API](../solutions/whoisxml-api.md) |
| **ID** | `eaccce72-968c-43a8-aa51-3f2dc7dd0474` |
| **Tactics** | CommandAndControl, InitialAccess |
| **Techniques** | T1071.004, T1566.002 |
| **Required Connectors** | [WhoisXMLAPIFeeds](../connectors/whoisxmlapifeeds.md), [DNS](../connectors/dns.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API/Hunting%20Queries/WhoisXMLNRDRetroMatchDns.yaml) |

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
| [`WhoisXMLNRD_CL`](../tables/whoisxmlnrd-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Hunting Queries](hunting-queries.md) · [Back to WhoisXML API](../solutions/whoisxml-api.md)

