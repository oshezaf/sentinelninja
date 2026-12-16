# Malanta - DNS query for an active Malanta domain

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

'Detects DNS queries (ASIM DNS) for a domain, or a subdomain of a domain, that Malanta flags as attack infrastructure. IoPA (Indicator of Pre-Attack, label IOPA) domains are infrastructure Malanta observed while an adversary was preparing it, before any attack is known; IOC domains are known malicious infrastructure. Severity follows freshness: High for an IOPA domain Malanta observed in the last 30 days, Low for indicators not observed for more than 180 days, Medium otherwise. MITRE ATT&CK: eve

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) |
| **ID** | `ff85acda-55d9-4b5f-a186-f43a70ff5cb1` |
| **Severity** | Medium |
| **Status** | Available |
| **Kind** | Scheduled |
| **Tactics** | ResourceDevelopment, CommandAndControl |
| **Techniques** | T1583.001, T1584.001, T1608, T1071 |
| **Required Connectors** | [ThreatIntelligenceTaxii](../connectors/threatintelligencetaxii.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention/Analytic%20Rules/MalantaDnsQueryForActiveDomain.yaml) |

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
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) |  | ✓ | ✓ | ✗ |
| [`ThreatIntelObjects`](../tables/threatintelobjects.md) |  | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Analytic Rules](analytic-rules.md) · [Back to Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)

