# Privara Unmask - Web request to a recovered Android C2 host (ASIM Web Session)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

'Detects web requests (proxy, web gateway or firewall URL logs) to a host name that Privara Unmask recovered as the command-and-control (C2) server of an Android malware sample analysed by your organization in the last 14 days. The requested host must match exactly; the custom detail ExactUrlMatch says whether the full C2 URL was requested. C2 servers that the liveness check found unreachable are only matched for 7 days after the analysis. A C2 that was live at the check raises a High severity a

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [Privara Unmask](../solutions/privara-unmask.md) |
| **ID** | `ce8bf310-7738-4ff2-89dd-a056335c54b8` |
| **Severity** | Medium |
| **Status** | Available |
| **Kind** | Scheduled |
| **Tactics** | CommandAndControl |
| **Techniques** | T1071 |
| **Required Connectors** | [PrivaraUnmaskCCFDefinition](../connectors/privaraunmaskccfdefinition.md), [Zscaler](../connectors/zscaler.md), [SquidProxy](../connectors/squidproxy.md), [PaloAltoNetworks](../connectors/paloaltonetworks.md), [Fortinet](../connectors/fortinet.md), [AzureFirewall](../connectors/azurefirewall.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Analytic%20Rules/PrivaraUnmask_C2WebSession.yaml) |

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
| [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) |  | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Analytic Rules](analytic-rules.md) · [Back to Privara Unmask](../solutions/privara-unmask.md)

