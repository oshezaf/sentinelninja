# [Deprecated] - Zinc Actor IOCs domains hashes IPs and useragent - October 2022

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Use Microsoft's up-to-date Threat Intelligence solution from the Content Hub to replace the deprecated query with outdated IoCs. Install it from: https://learn.microsoft.com/azure/sentinel/sentinel-solutions-deploy

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Custom Detection |
| **Solution** | [Zinc Open Source](../solutions/zinc-open-source.md) |
| **ID** | `xdr-95543d6d-f00d-4193-a63f-4edeefb7ec36` |
| **Content Version** | `3.2.2` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/detectionRules` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Severity** | high |
| **Status** | disabled |
| **Kind** | CustomDetection |
| **Tactics** | Persistence |
| **Techniques** | T1546 |
| **Required Connectors** | [AzureFirewall](../connectors/azurefirewall.md), [AzureMonitor(VMInsights)](../connectors/azuremonitor-vminsights.md), [CEF](../connectors/cef.md), [CefAma](../connectors/cefama.md), [CheckPoint](../connectors/checkpoint.md), [CiscoASA](../connectors/ciscoasa.md), [CiscoAsaAma](../connectors/ciscoasaama.md), [DNS](../connectors/dns.md), [F5](../connectors/f5.md), [Fortinet](../connectors/fortinet.md), [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md), [Office365](../connectors/office365.md), [PaloAltoNetworks](../connectors/paloaltonetworks.md), [SecurityEvents](../connectors/securityevents.md), [WindowsFirewall](../connectors/windowsfirewall.md), [WindowsFirewallAma](../connectors/windowsfirewallama.md), [WindowsForwardedEvents](../connectors/windowsforwardedevents.md), [WindowsSecurityEvents](../connectors/windowssecurityevents.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Zinc%20Open%20Source/XDR%20Detections/ZincOctober2022_IP_Domain_Hash_IOC.yaml) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | converted |
| **Source Content** | `Analytic Rules/ZincOctober2022_IP_Domain_Hash_IOC.yaml` (AnalyticsRule) — ID `95543d6d-f00d-4193-a63f-4edeefb7ec36` |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `payload_and_registration` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Tables Used

This content item queries data from the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | ✗ | ✗ | ✗ |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | ✓ | ✓ | ✓ |
| [`DeviceEvents`](../tables/deviceevents.md) | ✓ | ✗ | ✓ |
| [`DeviceFileEvents`](../tables/devicefileevents.md) | ✓ | ✗ | ✓ |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | ✓ | ✗ | ✓ |
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) | ✓ | ✗ | ✓ |
| [`DnsEvents`](../tables/dnsevents.md) | ✓ | ✗ | ✓ |
| [`Event`](../tables/event.md) | ✓ | ✓ | ✗ |
| [`OfficeActivity`](../tables/officeactivity.md) | ✓ | ✗ | ✓ |
| [`VMConnection`](../tables/vmconnection.md) | ✗ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Defender Custom Detections](defender-custom-detections.md) · [Back to Zinc Open Source](../solutions/zinc-open-source.md)

