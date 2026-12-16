# WhoisXMLThreatDomains_CL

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

## Schema (10 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/WhoisXML%20API%5CData%20Connectors%5CWhoisXMLAPI_CCF/WhoisXMLThreatDomains_CL_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| ChangeType | string | added, removed, or active (a periodic re-send or first-connect history). |
| DomainName | string | Listed domain, lower-case. |
| FeedDate | datetime | Date of the WhoisXML API snapshot the row was computed from. |
| FeedVersion | int | Version of that day's file: 1, then 2 and up after a republish. |
| FirstSeen | datetime | Day WhoisXML API first observed the domain. |
| IsPublicSuffix | bool | True when the listed domain is itself a public suffix, such as mysynology.net, under which unrelated parties hold names. |
| LastSeen | datetime | Day WhoisXML API last observed the domain, as of FeedDate. |
| ParentRank | int | Popularity rank of the listing's registered domain, 0 if unranked. |
| ThreatType | string | WhoisXML API threat type: attack, botnet, c2, malware, phishing, spam, suspicious, tor or generic. |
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

## Content Items Using This Table (2)

### Analytic Rules (2)

**In solution [WhoisXML API](../solutions/whoisxml-api.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [WhoisXML API - Connection to threat intelligence domain from endpoint or proxy](../content/whoisxml-api-whoisxml-api-connection-to-threat-intelligence-domain-from-endpoint-or-proxy-4f0bbc9b-ad3b-4649-8535-1b5e4e9dacd7-4aef1785.md) |  |
| [WhoisXML API - Threat intelligence domain resolved by internal host](../content/whoisxml-api-whoisxml-api-threat-intelligence-domain-resolved-by-internal-host-01629fe7-a28a-49c3-9ef6-e06fc7af7e83-c3e18bd6.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

