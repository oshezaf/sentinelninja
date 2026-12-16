# Attacker Tools Threat Protection Essentials

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Attacker Tools Threat Protection Essentials Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-11-16 |
| **Last Updated** | 2026-10-29 |
| **Solution Folder** | [Attacker Tools Threat Protection Essentials](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Attacker%20Tools%20Threat%20Protection%20Essentials) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-attackertools) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Windows Security Events](windows-security-events.md), [Windows Server DNS](windows-server-dns.md), [Windows Forwarded Events](windows-forwarded-events.md), [Microsoft Entra ID](microsoft-entra-id.md) |

The **Attacker Tools Threat Protection Essentials** solution contains security content that is relevant for detection of tools commonly used by attackers in various campaigns. These tools can be commercial, open-source, built-in or publicly available and have historically been seen used by adversaries in different phases of the ATTACK kill chain.  
 
 For details on the required solutions, see the [Pre-requisites](#pre-requisites) section below.

**Keywords:** attack tools, penetration testing, Impacket, Powercat, Nishang, Cobalt Strike, ADFind, Credential Dumping, PowerShell Empire

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **4 other solution(s)**:

| Solution |
|:---------|
| [Microsoft Entra ID](microsoft-entra-id.md) |
| [Windows Forwarded Events](windows-forwarded-events.md) |
| [Windows Security Events](windows-security-events.md) |
| [Windows Server DNS](windows-server-dns.md) |

## Data Connectors

**This solution does not include its own data connectors** but uses connectors from dependency solutions:

- [Windows DNS Events via AMA](../connectors/asimdnsactivitylogs.md) *(dependency on [Windows Server DNS](windows-server-dns.md))*
- [Microsoft Entra ID](../connectors/azureactivedirectory.md) *(dependency on [Microsoft Entra ID](microsoft-entra-id.md))*
- [DNS](../connectors/dns.md) *(dependency on [Windows Server DNS](windows-server-dns.md))*
- [Security Events via Legacy Agent](../connectors/securityevents.md) *(dependency on [Windows Security Events](windows-security-events.md))*
- [Windows Forwarded Events](../connectors/windowsforwardedevents.md) *(dependency on [Windows Forwarded Events](windows-forwarded-events.md))*
- [Windows Security Events via AMA](../connectors/windowssecurityevents.md) *(dependency on [Windows Security Events](windows-security-events.md))*

## Tables Used

This solution queries **6 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) | Analytics, Custom Detection |
| [`DnsEvents`](../tables/dnsevents.md) | Hunting |
| [`Event`](../tables/event.md) | Analytics, Custom Detection |
| [`SecurityEvent`](../tables/securityevent.md) | Analytics, Custom Detection, Hunting |
| [`VMConnection`](../tables/vmconnection.md) | Hunting |
| [`WindowsEvent`](../tables/windowsevent.md) | Analytics, Custom Detection, Hunting |

## Content Items

This solution includes **12 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 5 |
| Custom Detection | 5 |
| Hunting Queries | 2 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Credential Dumping Tools - File Artifacts](../content/attacker-tools-threat-protection-essentials-credential-dumping-tools-file-artifacts-32ffb19e-8ed8-40ed-87a0-1adb4746b7c4-38277ddb.md) | High | CredentialAccess | [`Event`](../tables/event.md) |
| [Credential Dumping Tools - Service Installation](../content/attacker-tools-threat-protection-essentials-credential-dumping-tools-service-installation-4ebbb5c2-8802-11ec-a8a3-0242ac120002-507654df.md) | High | CredentialAccess | [`Event`](../tables/event.md) |
| [PowerShell Encoded Command Execution (Living off the Land)](../content/attacker-tools-threat-protection-essentials-powershell-encoded-command-execution-living-off-the-land-7b2f4d1a-9c3e-4f72-8b1d-3e6a9f2c4b8d-1e416822.md) | Medium | Execution, DefenseEvasion | [`DeviceProcessEvents`](../tables/deviceprocessevents.md)<br>[`SecurityEvent`](../tables/securityevent.md) |
| [Powershell Empire Cmdlets Executed in Command Line](../content/attacker-tools-threat-protection-essentials-powershell-empire-cmdlets-executed-in-command-line-ef88eb96-861c-43a0-ab16-f3835a97c928-001fa98c.md) | Medium | Collection, CommandAndControl, CredentialAccess, DefenseEvasion, Discovery, Execution, Exfiltration, LateralMovement, Persistence, PrivilegeEscalation | [`SecurityEvent`](../tables/securityevent.md)<br>[`WindowsEvent`](../tables/windowsevent.md) |
| [Probable AdFind Recon Tool Usage](../content/attacker-tools-threat-protection-essentials-probable-adfind-recon-tool-usage-c63ae777-d5e0-4113-8c9a-c2c9d3d09fcd-3713de66.md) | High | Discovery | [`DeviceProcessEvents`](../tables/deviceprocessevents.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Credential Dumping Tools - File Artifacts](../content/attacker-tools-threat-protection-essentials-credential-dumping-tools-file-artifacts-xdr-32ffb19e-8ed8-40ed-87a0-1adb4746b7c4-83a03b8b.md) | 'This query detects the creation of credential dumping tools files. Several credential dumping tools... | [`Event`](../tables/event.md) *(read)* |
| [Credential Dumping Tools - Service Installation](../content/attacker-tools-threat-protection-essentials-credential-dumping-tools-service-installation-xdr-4ebbb5c2-8802-11ec-a8a3-0242ac120002-b3f3ffc1.md) | 'This query detects the installation of a Windows service that contains artifacts from credential du... | [`Event`](../tables/event.md) *(read)* |
| [PowerShell Encoded Command Execution (Living off the Land)](../content/attacker-tools-threat-protection-essentials-powershell-encoded-command-execution-living-off-the-land-xdr-7b2f4d1a-9c3e-4f72-8b1d-3e6a9f2c4b8d-ae0e5a12.md) | Detects PowerShell or pwsh.exe launched with encoded command flags (-EncodedCommand, -enc, -ec, -enc... | [`DeviceProcessEvents`](../tables/deviceprocessevents.md) *(read)*<br>[`SecurityEvent`](../tables/securityevent.md) *(read)* |
| [Powershell Empire Cmdlets Executed in Command Line](../content/attacker-tools-threat-protection-essentials-powershell-empire-cmdlets-executed-in-command-line-xdr-ef88eb96-861c-43a0-ab16-f3835a97c928-8c4d141c.md) | 'This query identifies use of PowerShell Empire's cmdlets within the command line data of the PowerS... | [`SecurityEvent`](../tables/securityevent.md) *(read)*<br>[`WindowsEvent`](../tables/windowsevent.md) *(read)* |
| [Probable AdFind Recon Tool Usage](../content/attacker-tools-threat-protection-essentials-probable-adfind-recon-tool-usage-xdr-c63ae777-d5e0-4113-8c9a-c2c9d3d09fcd-69556c1a.md) | 'This query identifies the host and account that executed AdFind, by hash and filename, in addition ... | [`DeviceProcessEvents`](../tables/deviceprocessevents.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Cobalt Strike DNS Beaconing](../content/attacker-tools-threat-protection-essentials-cobalt-strike-dns-beaconing-dde206fc-3f0b-4175-bb5d-42d2aae9d4c9-35f15bcd.md) | CommandAndControl | [`DnsEvents`](../tables/dnsevents.md)<br>[`VMConnection`](../tables/vmconnection.md) |
| [Potential Impacket Execution](../content/attacker-tools-threat-protection-essentials-potential-impacket-execution-24ae555c-5e33-4b5d-827a-44206e39f6b4-04d0f42f.md) | CredentialAccess | [`SecurityEvent`](../tables/securityevent.md)<br>[`WindowsEvent`](../tables/windowsevent.md) |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                        |
|-------------|--------------------------------|---------------------------------------------------------------------------|
| 3.2.2       | 26-10-2026                     | Added 5 Defender XDR Custom Detections (`AdFind_Usage`, `CredentialDumpingServiceInstallation`, `CredentialDumpingToolsFileArtifacts`, `PowerShell-Abuse`, and `powershell_empire`). |
| 3.0.5       | 24-09-2026                     | Updated **Analytic Rule** PowerShell Encoded Command Execution to support `-e`, decode Base64 payloads, and evaluate download-cradle indicators against decoded content. |
| 3.0.4       | 20-07-2026                     | Added **Analytic Rule** PowerShell Encoded Command Execution              |
| 3.0.3       | 06-06-2024                     | Added missing AMA **Data Connector** reference in **Analytic rules** and **Hunting Queries**|
| 3.0.2       | 07-02-2024                     | Tagged for dependent solutions for deployment                             |
| 3.0.1       | 23-01-2024                     | Added subTechniques in Template                                           |
| 3.0.0       | 06-11-2023                     | Modified text as there is rebranding from Azure Active Directory to Microsoft Entra ID.  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

