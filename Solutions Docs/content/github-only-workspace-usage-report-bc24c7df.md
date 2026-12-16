# Workspace Usage Report

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into your workspace's usage. In this workbook, you can view your workspace's data consumption, latency, recommended tasks and Cost and Usage statistics. Also supports Microsoft Sentinel and Microsoft Defender

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.6.7` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/WorkspaceUsage.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | WorkspaceUsage |
| **Title** | Workspace Usage Report |
| **Provider** | Microsoft Sentinel community |
| **Version** | 1.6.7 |
| **Logo** | littleSlice.svg |
| **Preview Images** | WorkspaceUsageBlack.png, WorkspaceUsageWhite.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`DeviceEvents`](../tables/deviceevents.md) | `ActionType == "KerberosServiceTicketRequested"` | ✓ | ✗ | ✓ |
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) |  | ✓ | ✗ | ✓ |
| [`DeviceRegistryEvents`](../tables/deviceregistryevents.md) | `ActionType in "RegistryKeyCreated,RegistryKeyDeleted,RegistryValueDeleted,RegistryValueSet"` | ✓ | ✗ | ✓ |
| [`IdentityAccountInfo`](../tables/identityaccountinfo.md) |  | ✓ | ✗ | ✓ |
| [`IdentityLogonEvents`](../tables/identitylogonevents.md) | `ActionType in "LogonFailed,LogonSuccess,TicketRequested"` | ✓ | ✗ | ✓ |
| [`IdentityQueryEvents`](../tables/identityqueryevents.md) |  | ✓ | ✗ | ✓ |
| [`LAQueryLogs`](../tables/laquerylogs.md) |  | ✓ | ✗ | ✓ |
| [`Operation`](../tables/operation.md) | `OperationCategory in "Data Collection Status,Workspace Configuration"` | ✗ | ✗ | ✗ |
| [`SecurityEvent`](../tables/securityevent.md) | `NewUacValue != "-"` | ✓ | ✓ | ✓ |
| [`SigninLogs`](../tables/signinlogs.md) | `AuthenticationRequirement in "multiFactorAuthentication,singleFactorAuthentication"`<br>`AuthenticationRequirement != "multiFactorAuthentication"`<br>`OperationName in "Add member to role completed (PIM activation),Invite external user,Redeem external user invite,User changed default security info,User deleted security info,User registered all required security info,User registered security info"`<br>`OperationName !in "Microsoft.SecurityInsights/Incidents/investigations/write,Microsoft.SecurityInsights/dataConnectorsCheckRequirements/action"` | ✓ | ✗ | ✓ |
| [`Usage`](../tables/usage.md) | `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"`<br>`DataType !endswith "_RST"`<br>`DataType !endswith "_SRCH"`<br>`IsBillable == "true"` | ✗ | ✗ | ✗ |
| [`WindowsEvent`](../tables/windowsevent.md) | `EventID in "4738,4769"` | ✓ | ✓ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |
| [ESI-Opt34DomainControllersSecurityEventLogs](../connectors/esi-opt34domaincontrollerssecurityeventlogs.md) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md) | [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md) |
| [SecurityEvents](../connectors/securityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |
| [WindowsForwardedEvents](../connectors/windowsforwardedevents.md) | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) |
| [WindowsSecurityEvents](../connectors/windowssecurityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |

**Solutions:** [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md), [Microsoft Entra ID](../solutions/microsoft-entra-id.md), [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md), [Windows Forwarded Events](../solutions/windows-forwarded-events.md), [Windows Security Events](../solutions/windows-security-events.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

