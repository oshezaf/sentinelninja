# Potential beaconing activity (ASIM Network Session schema)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This rule identifies beaconing patterns from Network traffic logs based on recurrent frequency patterns. Such potential outbound beaconing patterns to untrusted public networks should be investigated for any malware callbacks or data exfiltration attempts as discussed in this [Blog](https://medium.com/@HuntOperator/detect-beaconing-with-flare-elastic-stack-and-intrusion-detection-systems-110dc74e0c56). This analytic rule uses [ASIM](https://aka.ms/AboutASIM) and supports any built-in or custom s

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Custom Detection |
| **Solution** | [Network Session Essentials](../solutions/network-session-essentials.md) |
| **ID** | `xdr-fcb9d75c-c3c1-4910-8697-f136bfef2363` |
| **Content Version** | `3.1.0` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/detectionRules` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Severity** | low |
| **Status** | disabled |
| **Kind** | CustomDetection |
| **Tactics** | CommandAndControl |
| **Techniques** | T1071, T1571 |
| **Required Connectors** | [AIVectraStream](../connectors/aivectrastream.md), [AWSS3](../connectors/awss3.md), [AzureFirewall](../connectors/azurefirewall.md), [AzureMonitor(VMInsights)](../connectors/azuremonitor-vminsights.md), [AzureNSG](../connectors/azurensg.md), [CheckPoint](../connectors/checkpoint.md), [CiscoASA](../connectors/ciscoasa.md), [CiscoAsaAma](../connectors/ciscoasaama.md), [CiscoMeraki](../connectors/ciscomeraki.md), [Corelight](../connectors/corelight.md), [Fortinet](../connectors/fortinet.md), [MicrosoftSysmonForLinux](../connectors/microsoftsysmonforlinux.md), [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md), [PaloAltoNetworks](../connectors/paloaltonetworks.md), [SecurityEvents](../connectors/securityevents.md), [WindowsForwardedEvents](../connectors/windowsforwardedevents.md), [WindowsSecurityEvents](../connectors/windowssecurityevents.md), [Zscaler](../connectors/zscaler.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Network%20Session%20Essentials/XDR%20Detections/PossibleBeaconingActivity.yaml) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | converted |
| **Source Content** | `Analytic Rules/PossibleBeaconingActivity.yaml` (AnalyticsRule) — ID `fcb9d75c-c3c1-4910-8697-f136bfef2363` |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `payload_and_registration` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Defender Custom Detections](defender-custom-detections.md) · [Back to Network Session Essentials](../solutions/network-session-essentials.md)

