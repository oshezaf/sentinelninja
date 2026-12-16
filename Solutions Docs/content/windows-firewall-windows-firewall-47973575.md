# Windows Firewall

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into Windows Firewall logs in combination with security and Azure signin logs

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Windows Firewall](../solutions/windows-firewall.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [SecurityEvents](../connectors/securityevents.md), [WindowsFirewall](../connectors/windowsfirewall.md), [WindowsSecurityEvents](../connectors/windowssecurityevents.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Windows%20Firewall/Workbooks/WindowsFirewall.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | WindowsFirewall |
| **Title** | Windows Firewall |
| **Provider** | Microsoft Sentinel community |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | WindowsFirewall, SecurityEvent, SigninLogs |
| **Data Connector Dependencies** | SecurityEvents, WindowsFirewall, WindowsSecurityEvents |
| **Logo** | Microsoft_logo.svg |
| **Preview Images** | WindowsFirewallWhite1.png, WindowsFirewallWhite2.png, WindowsFirewallBlack1.png, WindowsFirewallBlack2.png |

## Alternative Source Locations

- [Workbooks/WindowsFirewall.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/WindowsFirewall.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`Heartbeat`](../tables/heartbeat.md) | `Solutions contains "windowsFirewall"` | ✗ | ✗ | ✗ |
| [`SecurityEvent`](../tables/securityevent.md) | `AccountType == "User"`<br>`EventID in "4624,4625"`<br>`LogonType == "10"` | ✓ | ✓ | ✓ |
| [`SigninLogs`](../tables/signinlogs.md) | `ResultType == "0"`<br>`ResultType != "0"` | ✓ | ✗ | ✓ |
| [`WindowsFirewall`](../tables/windowsfirewall.md) | `DestinationPort == "3389"`<br>`FirewallAction in "ALLOW,DROP"`<br>`SourceIP !in "::1,-"` | ✓ | ✗ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Windows Firewall](../solutions/windows-firewall.md)

