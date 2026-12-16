# SolarWinds Post Compromise Hunting

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This hunting workbook is intended to help identify activity related to the Solorigate compromise and subsequent attacks discovered in December 2020

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.5.1` |
| **Required Connectors** | [AzureActiveDirectory](../connectors/azureactivedirectory.md), [SecurityEvents](../connectors/securityevents.md), [Office365](../connectors/office365.md), [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md), [DNS](../connectors/dns.md), [WindowsSecurityEvents](../connectors/windowssecurityevents.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/SolarWindsPostCompromiseHunting.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | SolarWindsPostCompromiseHuntingWorkbook |
| **Title** | SolarWinds Post Compromise Hunting |
| **Provider** | Microsoft |
| **Version** | 1.5.1 |
| **Data Type Dependencies** | CommonSecurityLog, SigninLogs, AuditLogs, AADServicePrincipalSignInLogs, OfficeActivity, BehaviorAnalytics, SecurityEvent, DeviceProcessEvents, SecurityAlert, DnsEvents |
| **Data Connector Dependencies** | AzureActiveDirectory, SecurityEvents, Office365, MicrosoftThreatProtection, DNS, WindowsSecurityEvents |
| **Logo** | MSTIC-Logo.svg |
| **Preview Images** | SolarWindsPostCompromiseHuntingWhite.png, SolarWindsPostCompromiseHuntingBlack.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AADServicePrincipalSignInLogs`](../tables/aadserviceprincipalsigninlogs.md) | `OperationName == "Add member to group"`<br>`OperationName in "Set domain authentication,Set federation settings on domain"`<br>`OperationName has_any "Add service principal,Certificates`<br>`secrets management"` | ✓ | ✗ | ✓ |
| [`Anomalies`](../tables/anomalies.md) |  | ✓ | ✓ | ✓ |
| [`AuditLogs`](../tables/auditlogs.md) | `ActivityDisplayName in "Add delegated permission grant,Consent to application"` | ✓ | ✗ | ✓ |
| [`BehaviorAnalytics`](../tables/behavioranalytics.md) | `ActivityInsights has "True"`<br>`ActivityType == "LogOn"` | ✓ | ✗ | ✗ |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) |  | ✓ | ✓ | ✓ |
| [`DeviceEvents`](../tables/deviceevents.md) | `ActionType == "RemoteInteractiveLogon"`<br>`ActionType == "LdapSearch"`<br>`ActionType contains "ExploitGuardNonMicrosoftSignedBlocked"` | ✓ | ✗ | ✓ |
| [`DeviceFileEvents`](../tables/devicefileevents.md) |  | ✓ | ✗ | ✓ |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) |  | ✓ | ✗ | ✓ |
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) |  | ✓ | ✗ | ✓ |
| [`DnsEvents`](../tables/dnsevents.md) | `IPAddresses != "127.0.0.1"` | ✓ | ✗ | ✓ |
| [`Event`](../tables/event.md) | `ParameterXml in "<Param>WinDefend</Param>,<Param>sgrmbroker</Param>"`<br>`Source == "Microsoft-Windows-Sysmon"`<br>`Source == "Microsoft-Windows-SENSE"` | ✓ | ✓ | ✗ |
| [`OfficeActivity`](../tables/officeactivity.md) | `OfficeWorkload == "Exchange"`<br>`Operation == "MailItemsAccessed"`<br>`ResultStatus == "Succeeded"` | ✓ | ✗ | ✓ |
| [`Operation`](../tables/operation.md) |  | ✗ | ✗ | ✗ |
| [`SecurityAlert`](../tables/securityalert.md) | `ProviderName in "Azure Security Center,MDATP"` | ✓ | ✗ | ✓ |
| [`SecurityEvent`](../tables/securityevent.md) | `CommandLine !contains "|"`<br>`CommandLine has "$true"`<br>`CommandLine has "-mx9"`<br>`CommandLine has "/IM"`<br>`CommandLine has "Set-MpPreference"`<br>`CommandLine has "Start"`<br>`CommandLine has "config"`<br>`CommandLine has "start"`<br>`CommandLine matchesregex "rundll32\\s+c\\:\\\\windows\\\\[a-zA-Z0-9\\.]*\\\\[a-zA-Z0-9\\\\\\.]*\\.dll\\s+[a-zA-Z_]{3,}"`<br>`ErrorCode == "0"`<br>`EventID in "17,18,4624,4662,4670,4688,5145,87"`<br>`LogonType == "10"`<br>`MandatoryLabel in "S-1-16-12288,S-1-16-16384"`<br>`NewProcessName == "c:\\windows\\syswow64\
etsetupsvc.dll"`<br>`NewProcessName has "SolarWinds"`<br>`ObjectName contains "<GUID of ADFS Policy Store DKM Group object"`<br>`ObjectServer == "DS"`<br>`ObjectType == "Key"`<br>`ObjectType contains "5cb41ed0-0e4c-11d0-a286-00aa003049e2"`<br>`OperationType == "Object Access"`<br>`Process in "dllhost.exe,rundll32.exe"`<br>`Properties contains "8d3bca50-1d7e-11d0-a081-00aa006c33ed"`<br>`RelativeTargetName contains "583da945-62af-10e8-4902-a8f205c72b2e"` | ✓ | ✓ | ✓ |
| [`SigninLogs`](../tables/signinlogs.md) | `TokenIssuerType == "AzureAD"` | ✓ | ✗ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |
| [CefAma](../connectors/cefama.md) | [Common Event Format](../solutions/common-event-format.md) |
| [DNS](../connectors/dns.md) | [Windows Server DNS](../solutions/windows-server-dns.md) |
| [ESI-Opt34DomainControllersSecurityEventLogs](../connectors/esi-opt34domaincontrollerssecurityeventlogs.md) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [MicrosoftDefenderAdvancedThreatProtection](../connectors/microsoftdefenderadvancedthreatprotection.md) | [MicrosoftDefenderForEndpoint](../solutions/microsoftdefenderforendpoint.md) |
| [SecurityEvents](../connectors/securityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |
| [VirtualMetricDirectorProxy](../connectors/virtualmetricdirectorproxy.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelConnector](../connectors/virtualmetricmssentinelconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelDataLakeConnector](../connectors/virtualmetricmssentineldatalakeconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [WindowsSecurityEvents](../connectors/windowssecurityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |

**Solutions:** [Common Event Format](../solutions/common-event-format.md), [Microsoft Entra ID](../solutions/microsoft-entra-id.md), [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md), [MicrosoftDefenderForEndpoint](../solutions/microsoftdefenderforendpoint.md), [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md), [Windows Security Events](../solutions/windows-security-events.md), [Windows Server DNS](../solutions/windows-server-dns.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

