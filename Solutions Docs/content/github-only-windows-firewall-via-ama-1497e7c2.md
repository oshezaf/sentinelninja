# Windows Firewall via AMA

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into Windows Firewall logs via AMA in combination with security and Azure signin logs.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0` |
| **Required Connectors** | [SecurityEvents](../connectors/securityevents.md), [WindowsFirewall](../connectors/windowsfirewall.md), [WindowsSecurityEvents](../connectors/windowssecurityevents.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/WindowsFirewallViaAMA.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | WindowsFirewallViaAMA |
| **Title** | Windows Firewall via AMA |
| **Provider** | Microsoft Sentinel community |
| **Version** | 1.0 |
| **Data Type Dependencies** | ASimNetworkSessionLogs, SecurityEvent, SigninLogs |
| **Data Connector Dependencies** | SecurityEvents, WindowsFirewall, WindowsSecurityEvents |
| **Logo** | WindowsFirewallViaAMA.svg |
| **Preview Images** | WindowsFirewallviaAMAWhite1.png, WindowsFirewallviaAMABlack1.png, WindowsFirewallviaAMAWhite2.png, WindowsFirewallviaAMABlack2.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`ASimNetworkSessionLogs`](../tables/asimnetworksessionlogs.md) | `DstPortNumber == "3389"`<br>`DvcAction in "Allow,Drop"`<br>`EventProduct == "Windows Firewall"`<br>`SrcIpAddr !in "::1,-"` | ✓ | ✓ | ✓ |
| [`SecurityEvent`](../tables/securityevent.md) | `AccountType == "User"`<br>`EventID in "4624,4625"`<br>`LogonType == "10"` | ✓ | ✓ | ✓ |
| [`SigninLogs`](../tables/signinlogs.md) | `ResultType == "0"`<br>`ResultType != "0"` | ✓ | ✗ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |
| [ESI-Opt34DomainControllersSecurityEventLogs](../connectors/esi-opt34domaincontrollerssecurityeventlogs.md) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [SecurityEvents](../connectors/securityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |
| [SynqlyIntegrationConnector](../connectors/synqlyintegrationconnector.md) | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) |
| [WindowsFirewallAma](../connectors/windowsfirewallama.md) | [Windows Firewall](../solutions/windows-firewall.md) |
| [WindowsSecurityEvents](../connectors/windowssecurityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |

**Solutions:** [Microsoft Entra ID](../solutions/microsoft-entra-id.md), [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md), [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md), [Windows Firewall](../solutions/windows-firewall.md), [Windows Security Events](../solutions/windows-security-events.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

