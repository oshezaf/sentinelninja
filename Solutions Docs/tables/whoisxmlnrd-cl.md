# WhoisXMLNRD_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (5 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API%5CData%20Connectors%5CWhoisXMLAPI_CCF/WhoisXMLNRD_CL_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| DomainName | string | Newly registered domain, lower-case. |
| FeedDate | datetime | Data day of the WhoisXML API NRD 2.0 file. |
| Reason | string | WhoisXML API NRD 2.0 event reason (added). |
| Tier | string | NRD 2.0 subscription tier the row was read from. |
| TimeGenerated | datetime | Time the row was ingested. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [WhoisXML API](../solutions/whoisxml-api.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [WhoisXML API Domain Feeds (via Codeless Connector Framework)](../connectors/whoisxmlapifeeds.md) |  |

---

## Content Items Using This Table (4)

### Analytic Rules (3)

**In solution [WhoisXML API](../solutions/whoisxml-api.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [WhoisXML API - Newly registered domain linked in delivered email](../content/whoisxml-api-whoisxml-api-newly-registered-domain-linked-in-delivered-email-bd394636-d5f2-4011-9c94-e2eb9c0fb3b2-39e67e64.md) |  |
| [WhoisXML API - Newly registered domain resolved by internal host](../content/whoisxml-api-whoisxml-api-newly-registered-domain-resolved-by-internal-host-d8ff49bd-f76d-43de-8256-bdb84683965b-6e152573.md) |  |
| [WhoisXML API - User clicked link to newly registered domain](../content/whoisxml-api-whoisxml-api-user-clicked-link-to-newly-registered-domain-b2f6c507-a28a-40d2-a6de-f5482ce484a3-43d556c1.md) |  |

### Hunting Queries (1)

**In solution [WhoisXML API](../solutions/whoisxml-api.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [WhoisXML API - DNS lookups that preceded a domain's listing as newly registered](../content/whoisxml-api-whoisxml-api-dns-lookups-that-preceded-a-domain's-listing-as-newly-registered-eaccce72-968c-43a8-aa51-3f2dc7dd0474-8c0c571e.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

