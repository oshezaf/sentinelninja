# Insecure Protocols

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into insecure protocol traffic by collecting and analyzing security events from Microsoft products.
You can view analytics and quickly identify use of weak authentication as well as sources of legacy protocol traffic, like NTLM and SMBv1.
You will also have the ability to monitor use of weak ciphers, allowing you to find weak spots in your organization's security.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `2.1.0` |
| **Required Connectors** | [SecurityEvents](../connectors/securityevents.md), [AzureActiveDirectory](../connectors/azureactivedirectory.md), [WindowsSecurityEvents](../connectors/windowssecurityevents.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/InsecureProtocols.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | InsecureProtocolsWorkbook |
| **Title** | Insecure Protocols |
| **Provider** | Microsoft |
| **Version** | 2.1.0 |
| **Data Type Dependencies** | SecurityEvent, Event, SigninLogs |
| **Data Connector Dependencies** | SecurityEvents, AzureActiveDirectory, WindowsSecurityEvents |
| **Logo** | Microsoft_logo.svg |
| **Preview Images** | InsecureProtocolsWhite1.png, InsecureProtocolsBlack1.png, InsecureProtocolsWhite2.png, InsecureProtocolsBlack2.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`Event`](../tables/event.md) | `EventLog == "Microsoft-Windows-SMBServer/Audit"`<br>`EventLog == "System"`<br>`Source == "NETLOGON"` | ✓ | ✓ | ✗ |
| [`SecurityEvent`](../tables/securityevent.md) | `Account !contains "ANONYMOUS LOGON"`<br>`AuthenticationPackageName == "NTLM"`<br>`EventID in "2889,3000,4624,4768,4769,4776,5827,5828,5829,5830,5831"`<br>`LmPackageName == "NTLM V1"`<br>`PackageName contains "WDigest"` | ✓ | ✓ | ✓ |
| [`SigninLogs`](../tables/signinlogs.md) | `ClientAppUsed !in "Browser,Mobile Apps`<br>`Desktop clients"`<br>`ResultType == "0"` | ✓ | ✗ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |
| [ESI-Opt34DomainControllersSecurityEventLogs](../connectors/esi-opt34domaincontrollerssecurityeventlogs.md) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [SecurityEvents](../connectors/securityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |
| [WindowsSecurityEvents](../connectors/windowssecurityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |

**Solutions:** [Microsoft Entra ID](../solutions/microsoft-entra-id.md), [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md), [Windows Security Events](../solutions/windows-security-events.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

