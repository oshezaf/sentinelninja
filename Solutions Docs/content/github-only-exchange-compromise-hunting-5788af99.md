# Exchange Compromise Hunting

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This workbook is intended to help defenders in responding to the Exchange Server vulnerabilities disclosed in March 2021, as well as hunting for potential compromise activity. More details on these vulnearbilities can be found at: https://aka.ms/exchangevulns

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [SecurityEvents](../connectors/securityevents.md), [AzureMonitor(IIS)](../connectors/azuremonitor-iis.md), [WindowsSecurityEvents](../connectors/windowssecurityevents.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/ExchangeCompromiseHunting.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | ExchangeCompromiseHunting |
| **Title** | Exchange Compromise Hunting |
| **Provider** | Microsoft |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | SecurityEvent, W3CIISLog |
| **Data Connector Dependencies** | SecurityEvents, AzureMonitor(IIS), WindowsSecurityEvents |
| **Logo** | MSTIC-Logo.svg |
| **Preview Images** | ExchangeBlack.png, ExchangeWhite.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) |  | ✓ | ✓ | ✓ |
| [`DeviceEvents`](../tables/deviceevents.md) |  | ✓ | ✗ | ✓ |
| [`DeviceFileEvents`](../tables/devicefileevents.md) |  | ✓ | ✗ | ✓ |
| [`DeviceInfo`](../tables/deviceinfo.md) |  | ✓ | ✗ | ✓ |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | `ActionType == "FileCreated"`<br>`InitiatingProcessFileName has_any "umworkerprocess.exe"`<br>`InitiatingProcessSHA256 == "256"` | ✓ | ✗ | ✓ |
| [`Event`](../tables/event.md) | `EventLog == "Application"`<br>`RenderedDescription !contains "System.OutOfMemoryException"`<br>`RenderedDescription contains "MSExchange Unified Messaging"`<br>`RenderedDescription contains "TextFormattingRunProperties"`<br>`RenderedDescription contains "umworkerprocess"`<br>`RenderedDescription startswith "An unhandled exception occurred in a UM worker process"`<br>`RenderedDescription startswith "The Microsoft Exchange Unified Messaging service"`<br>`RenderedDescription startswith "Watson report"`<br>`Source == "Microsoft-Windows-Sysmon"`<br>`Source startswith "MSExchange"` | ✓ | ✓ | ✗ |
| [`SecurityAlert`](../tables/securityalert.md) |  | ✓ | ✗ | ✓ |
| [`SecurityEvent`](../tables/securityevent.md) | `AccessMask in "0x10,0x100,0x2,0x4"`<br>`CommandLine contains "-e"`<br>`CommandLine has "$client = New-Object System.Net.Sockets.TCPClient"`<br>`CommandLine has "https://raw.githubusercontent.com/besimorhino/powercat/master/powercat.ps1"`<br>`EventID in "3,4663,4688,5136"`<br>`ParentProcessName has_any "umworkerprocess.exe"`<br>`Process in "powershell.exe,powershell_ise.exe"`<br>`Process has_any "cmd.exe"`<br>`Process has_any "powershell.exe"`<br>`Process has_any "umworkerprocess.exe"` | ✓ | ✓ | ✓ |
| [`VMConnection`](../tables/vmconnection.md) |  | ✗ | ✗ | ✗ |
| [`W3CIISLog`](../tables/w3ciislog.md) | `cIP !startswith "10."`<br>`cIP !startswith "127."`<br>`cIP !startswith "172."`<br>`cIP !startswith "::"`<br>`cIP !startswith "fe80"`<br>`csUriQuery startswith "t="`<br>`csUriStem == "/ews/exchange.asmx"` | ✓ | ✗ | ✗ |
| [`WindowsFirewall`](../tables/windowsfirewall.md) |  | ✓ | ✗ | ✓ |
| [`WireData`](../tables/wiredata.md) |  | ✓ | ✗ | ✗ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [CefAma](../connectors/cefama.md) | [Common Event Format](../solutions/common-event-format.md) |
| [ESI-Opt2ExchangeServersEventLogs](../connectors/esi-opt2exchangeserverseventlogs.md) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [ESI-Opt34DomainControllersSecurityEventLogs](../connectors/esi-opt34domaincontrollerssecurityeventlogs.md) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [ESI-Opt5ExchangeIISLogs](../connectors/esi-opt5exchangeiislogs.md) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [SecurityEvents](../connectors/securityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |
| [VirtualMetricDirectorProxy](../connectors/virtualmetricdirectorproxy.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelConnector](../connectors/virtualmetricmssentinelconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelDataLakeConnector](../connectors/virtualmetricmssentineldatalakeconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [WindowsFirewall](../connectors/windowsfirewall.md) | [Windows Firewall](../solutions/windows-firewall.md) |
| [WindowsSecurityEvents](../connectors/windowssecurityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |

**Solutions:** [Common Event Format](../solutions/common-event-format.md), [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md), [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md), [Windows Firewall](../solutions/windows-firewall.md), [Windows Security Events](../solutions/windows-security-events.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

