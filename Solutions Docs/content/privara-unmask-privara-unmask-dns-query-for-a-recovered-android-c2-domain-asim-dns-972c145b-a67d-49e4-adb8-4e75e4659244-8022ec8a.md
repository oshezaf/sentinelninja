# Privara Unmask - DNS query for a recovered Android C2 domain (ASIM DNS)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

'Detects DNS queries for a domain that Privara Unmask recovered as the command-and-control (C2) server of an Android malware sample analysed by your organization in the last 14 days. Only exact domain matches alert (a C2 on a shared platform such as a dynamic DNS name does not match its parent domain). C2 servers that the liveness check found unreachable are only matched for 7 days after the analysis. A C2 that was live at the check raises a High severity alert; any other matching C2 raises a Me

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [Privara Unmask](../solutions/privara-unmask.md) |
| **ID** | `972c145b-a67d-49e4-adb8-4e75e4659244` |
| **Severity** | Medium |
| **Status** | Available |
| **Kind** | Scheduled |
| **Tactics** | CommandAndControl |
| **Techniques** | T1071 |
| **Required Connectors** | [PrivaraUnmaskCCFDefinition](../connectors/privaraunmaskccfdefinition.md), [DNS](../connectors/dns.md), [ASimDnsActivityLogs](../connectors/asimdnsactivitylogs.md), [AzureFirewall](../connectors/azurefirewall.md), [Zscaler](../connectors/zscaler.md), [InfobloxNIOS](../connectors/infobloxnios.md), [CiscoUmbrellaDataConnector](../connectors/ciscoumbrelladataconnector.md), [Corelight](../connectors/corelight.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Analytic%20Rules/PrivaraUnmask_C2DomainDns.yaml) |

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

