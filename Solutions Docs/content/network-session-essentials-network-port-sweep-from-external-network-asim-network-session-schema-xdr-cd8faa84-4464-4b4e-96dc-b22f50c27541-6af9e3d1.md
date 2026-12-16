# Network Port Sweep from External Network (ASIM Network Session schema)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This detection rule detects scenarios when a particular port is being scanned by multiple external sources. The rule utilize [ASIM](https://aka.ms/AboutASIM) normalization, and is applied to any source which supports the ASIM Network Session schema.

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Custom Detection |
| **Solution** | [Network Session Essentials](../solutions/network-session-essentials.md) |
| **ID** | `xdr-cd8faa84-4464-4b4e-96dc-b22f50c27541` |
| **Content Version** | `3.1.0` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/detectionRules` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Severity** | high |
| **Status** | disabled |
| **Kind** | CustomDetection |
| **Tactics** | Reconnaissance, Discovery |
| **Techniques** | T1590, T1046 |
| **Required Connectors** | [AIVectraStream](../connectors/aivectrastream.md), [AWSS3](../connectors/awss3.md), [AzureFirewall](../connectors/azurefirewall.md), [AzureMonitor(VMInsights)](../connectors/azuremonitor-vminsights.md), [AzureNSG](../connectors/azurensg.md), [CheckPoint](../connectors/checkpoint.md), [CiscoASA](../connectors/ciscoasa.md), [CiscoAsaAma](../connectors/ciscoasaama.md), [CiscoMeraki](../connectors/ciscomeraki.md), [Corelight](../connectors/corelight.md), [Fortinet](../connectors/fortinet.md), [MicrosoftSysmonForLinux](../connectors/microsoftsysmonforlinux.md), [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md), [PaloAltoNetworks](../connectors/paloaltonetworks.md), [SecurityEvents](../connectors/securityevents.md), [WindowsForwardedEvents](../connectors/windowsforwardedevents.md), [WindowsSecurityEvents](../connectors/windowssecurityevents.md), [Zscaler](../connectors/zscaler.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Network%20Session%20Essentials/XDR%20Detections/NetworkPortSweepFromExternalNetwork.yaml) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | converted |
| **Source Content** | `Analytic Rules/NetworkPortSweepFromExternalNetwork.yaml` (AnalyticsRule) — ID `cd8faa84-4464-4b4e-96dc-b22f50c27541` |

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

