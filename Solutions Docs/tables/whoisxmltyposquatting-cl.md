# WhoisXMLTyposquatting_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (7 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API%5CData%20Connectors%5CWhoisXMLAPI_CCF/WhoisXMLTyposquatting_CL_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| DomainName | string | Domain, lower-case ASCII. |
| DomainNameUtf | string | Unicode form of an internationalized domain name, else empty. |
| FeedDate | datetime | Day the group's domains started to resolve in DNS. |
| GroupMemberNumber | int | Position of the domain within its group. |
| GroupNumber | int | Group number within the day. |
| GroupSize | int | Number of domains in the group. |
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

## Content Items Using This Table (3)

### Analytic Rules (1)

**In solution [WhoisXML API](../solutions/whoisxml-api.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [WhoisXML API - Lookalike of your brand resolved by internal host](../content/whoisxml-api-whoisxml-api-lookalike-of-your-brand-resolved-by-internal-host-ea7fe4e0-c9a5-47b8-ac0d-08cc22cd43f5-294c6de6.md) |  |

### Hunting Queries (2)

**In solution [WhoisXML API](../solutions/whoisxml-api.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [WhoisXML API - Bulk registration groups resolved from your estate](../content/whoisxml-api-whoisxml-api-bulk-registration-groups-resolved-from-your-estate-a12e8e34-d2a7-4003-8e01-926e3dd7bb70-426d6333.md) |  |
| [WhoisXML API - Lookalikes of your brand in the typosquatting feed](../content/whoisxml-api-whoisxml-api-lookalikes-of-your-brand-in-the-typosquatting-feed-e472307f-dee6-4a17-9ffa-f2bb9613aa2b-d0f22937.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

