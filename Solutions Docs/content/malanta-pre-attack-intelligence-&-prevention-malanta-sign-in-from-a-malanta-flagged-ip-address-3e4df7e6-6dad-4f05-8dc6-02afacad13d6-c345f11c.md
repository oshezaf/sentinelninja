# Malanta - Sign-in from a Malanta-flagged IP address

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

'Detects Microsoft Entra ID sign-ins (interactive and non-interactive) from an IP address that is an active Malanta indicator. It needs Malanta's IP indicator feed, planned as a separate TAXII collection; with the domain feed alone it doesn't fire. Severity follows freshness and the sign-in result: High for a successful sign-in from an IOPA address Malanta observed in the last 30 days, Low for stale indicators, Medium otherwise. MITRE ATT&CK: Valid Accounts (T1078, Initial Access) for the sign-i

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) |
| **ID** | `3e4df7e6-6dad-4f05-8dc6-02afacad13d6` |
| **Severity** | Medium |
| **Status** | Available |
| **Kind** | Scheduled |
| **Tactics** | InitialAccess, ResourceDevelopment |
| **Techniques** | T1078, T1583, T1584 |
| **Required Connectors** | [ThreatIntelligenceTaxii](../connectors/threatintelligencetaxii.md), [AzureActiveDirectory](../connectors/azureactivedirectory.md), [AzureActiveDirectory](../connectors/azureactivedirectory.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention/Analytic%20Rules/MalantaSignInFromFlaggedIp.yaml) |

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
| [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) |  | ✓ | ✗ | ✓ |
| [`SigninLogs`](../tables/signinlogs.md) |  | ✓ | ✗ | ✓ |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) |  | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Analytic Rules](analytic-rules.md) · [Back to Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)

