# Palo Alto PAN-OS Solution

*Solution: PaloAlto-PAN-OS*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Solutions/PaloAlto-PAN-OS/logo/Palo-alto-logo.png" alt="PaloAlto-PAN-OS Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Automation (SOAR),Security - Network |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2021-08-09 |
| **Last Updated** | 2026-11-04 |
| **Solution Folder** | [PaloAlto-PAN-OS](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PaloAlto-PAN-OS) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-paloaltopanos) · Popularity: 🟢 High (87%) |
| **Pre-requisites** | [Common Event Format](common-event-format.md) |

The [Palo Alto Networks (Firewall)](https://www.paloaltonetworks.com/network-security/next-generation-firewall) Solution for Microsoft Sentinel allows you to easily connect your Palo Alto Networks Firewall logs with Microsoft Sentinel, to view dashboards, create custom alerts, and improve investigation. This gives you more insight into your organization's network and improves your security operation capabilities. This solution also contains playbooks to help in automated remediation.

This solution is dependent on the Common Event Format solution containing the CEF via AMA connector to collect the logs. The CEF solution will be installed as part of this solution installation.

**NOTE:** Microsoft recommends installation of CEF via AMA Connector. The existing connectors were deprecated on **Aug 31, 2024**.

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [Common Event Format](common-event-format.md) |

## Data Connectors

This solution has **2 discovered data connector(s)⚠️** (not in Solution definition):

- [[Deprecated] Palo Alto Networks (Firewall) via Legacy Agent](../connectors/paloaltonetworks.md) ⚠️
- [[Deprecated] Palo Alto Networks (Firewall) via AMA](../connectors/paloaltonetworksama.md) ⚠️

Connectors from dependency solutions:

- [Common Event Format (CEF)](../connectors/cef.md) *(dependency on [Common Event Format](common-event-format.md))*
- [Common Event Format (CEF) via AMA](../connectors/cefama.md) *(dependency on [Common Event Format](common-event-format.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | [Common Event Format (CEF)](../connectors/cef.md) (dependency), [Common Event Format (CEF) via AMA](../connectors/cefama.md) (dependency), [[Deprecated] Palo Alto Networks (Firewall) via AMA](../connectors/paloaltonetworksama.md), [[Deprecated] Palo Alto Networks (Firewall) via Legacy Agent](../connectors/paloaltonetworks.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |

## Content Items

This solution includes **23 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 7 |
| Analytic Rules | 5 |
| Custom Detection | 5 |
| Hunting Queries | 2 |
| Workbooks | 2 |
| Defender Workbook | 2 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Microsoft COVID-19 file hash indicator matches](../content/paloalto-pan-os-microsoft-covid-19-file-hash-indicator-matches-2be4ef67-a93f-4d8a-981a-88158cb73abd-3ed74bda.md) | Medium | Execution | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Palo Alto - possible internal to external port scanning](../content/paloalto-pan-os-palo-alto-possible-internal-to-external-port-scanning-5b72f527-e3f6-4a00-9908-8e4fee14da9f-56e27714.md) | Low | Discovery | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Palo Alto - possible nmap scan on with top 100 option](../content/paloalto-pan-os-palo-alto-possible-nmap-scan-on-with-top-100-option-4d61bb9a-7f6d-45b1-ac0e-517e2a92f6fd-008533ce.md) | Medium | Reconnaissance | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Palo Alto - potential beaconing detected](../content/paloalto-pan-os-palo-alto-potential-beaconing-detected-f0be259a-34ac-4946-aa15-ca2b115d5feb-7815de87.md) | Low | CommandAndControl | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Palo Alto Threat signatures from Unusual IP addresses](../content/paloalto-pan-os-palo-alto-threat-signatures-from-unusual-ip-addresses-89a86f70-615f-4a79-9621-6f68c50f365f-44162468.md) | Medium | Discovery, Exfiltration, CommandAndControl | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Microsoft COVID-19 file hash indicator matches](../content/paloalto-pan-os-microsoft-covid-19-file-hash-indicator-matches-xdr-2be4ef67-a93f-4d8a-981a-88158cb73abd-d2dabba5.md) | Identifies a match in CommonSecurityLog Event data from any FileHash published in the Microsoft COVI... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Palo Alto - possible internal to external port scanning](../content/paloalto-pan-os-palo-alto-possible-internal-to-external-port-scanning-xdr-5b72f527-e3f6-4a00-9908-8e4fee14da9f-e01b978e.md) | 'Identifies a list of internal Source IPs (10.x.x.x Hosts) that have triggered 10 or more non-gracef... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Palo Alto - possible nmap scan on with top 100 option](../content/paloalto-pan-os-palo-alto-possible-nmap-scan-on-with-top-100-option-xdr-4d61bb9a-7f6d-45b1-ac0e-517e2a92f6fd-d1a3654b.md) | 'Detect possible execution of Nmap top 100 option. This detection will detect scanning of 90% of Top... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Palo Alto - potential beaconing detected](../content/paloalto-pan-os-palo-alto-potential-beaconing-detected-xdr-f0be259a-34ac-4946-aa15-ca2b115d5feb-f816ee0f.md) | Identifies beaconing patterns from Palo Alto Network traffic logs based on recurrent timedelta patte... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Palo Alto Threat signatures from Unusual IP addresses](../content/paloalto-pan-os-palo-alto-threat-signatures-from-unusual-ip-addresses-xdr-89a86f70-615f-4a79-9621-6f68c50f365f-a665a3ea.md) | 'Identifies Palo Alto Threat signatures from unusual IP addresses which are not historically seen. T... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Palo Alto - high-risk ports](../content/paloalto-pan-os-palo-alto-high-risk-ports-0a57accf-3548-4e38-a861-99687c958f59-955c29a8.md) | InitialAccess, Discovery | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [Palo Alto - potential beaconing detected](../content/paloalto-pan-os-palo-alto-potential-beaconing-detected-2f8522fc-7807-4f0a-b53d-458296edab8d-02b916be.md) | CommandAndControl | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Palo Alto Network Threat](../content/paloalto-pan-os-palo-alto-network-threat-3fc56e8d.md) | Gain insights into Palo Alto network activities by analyzing threat events. You can extract meaningful security information by correlating data between threa... | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |
| [PaloAltoOverview](../content/paloalto-pan-os-paloaltooverview-9f519554.md) | - | [`CommonSecurityLog`](../tables/commonsecuritylog.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Palo Alto Network Threat](../content/paloalto-pan-os-palo-alto-network-threat-2347398d-dbfd-5cbb-bcec-3f89ff9246bb-15d0c863.md) | - | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |
| [Palo Alto overview](../content/paloalto-pan-os-palo-alto-overview-c3eaca0b-63ec-598f-9c2d-e999a82095ed-5d259cd9.md) | - | [`CommonSecurityLog`](../tables/commonsecuritylog.md) *(read)* |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Block IP - Palo Alto PAN-OS - Entity trigger](../content/paloalto-pan-os-block-ip-palo-alto-pan-os-entity-trigger-98a5201a.md) | This playbook interacts with relevant stakeholders, such incident response team, to approve blocking... | - |
| [Get System Info - Palo Alto PAN-OS XML API](../content/paloalto-pan-os-get-system-info-palo-alto-pan-os-xml-api-9b6e0855.md) | This playbook allows us to get System Info of a Palo Alto device for a Microsoft Sentinel alert. | - |
| [Get Threat PCAP - Palo Alto PAN-OS XML API](../content/paloalto-pan-os-get-threat-pcap-palo-alto-pan-os-xml-api-eb78018c.md) | This playbook allows us to get a threat PCAP for a given PCAP ID. | - |
| [PaloAlto-PAN-OS-BlockIP](../content/paloalto-pan-os-paloalto-pan-os-blockip-5d80131f.md) | This playbook allows blocking/unblocking IPs in PaloAlto, using **Address Object Groups**. This allo... | - |
| [PaloAlto-PAN-OS-BlockURL](../content/paloalto-pan-os-paloalto-pan-os-blockurl-ae66f4b0.md) | This playbook allows blocking/unblocking URLs in PaloAlto, using **predefined address group**. This ... | - |
| [PaloAlto-PAN-OS-BlockURL-EntityTrigger](../content/paloalto-pan-os-paloalto-pan-os-blockurl-entitytrigger-834bcda9.md) | This playbook allows blocking/unblocking URLs in PaloAlto, using **predefined address group**. This ... | - |
| [PaloAlto-PAN-OS-GetURLCategoryInfo](../content/paloalto-pan-os-paloalto-pan-os-geturlcategoryinfo-7c7cb20a.md) | When a new sentinal incident is created, this playbook gets triggered and performs below actions: | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 |
|-------------|--------------------------------|--------------------------------------------------------------------|
| 3.2.2       | 03-11-2026                     | Added Defender XDR **Custom Detections** and **XDR Workbooks** for PaloAlto-PAN-OS migration, and repackaged the V3.1 solution. |
| 3.0.11      | 13-01-2026                     | Updated non-functional link from PaloAlto-NetworkBeaconing **Analytic rule** |
| 3.0.10      | 13-11-2025                     |   Adding New Detection Rule for Nmap Top 100 Port Scan             |
| 3.0.9       | 06-01-2025                     |   Removing Custom Entity mappings from **Analytic Rule**           |
| 3.0.8       | 15-11-2024                     |   Corrected **Data Connector** count in CreateUiDefinition         |
| 3.0.7 	  | 11-11-2024 					   |   Removed Deprecated **Data Connector**                            |
|             |                                |   Updated **Analytic Rule** for entity mappings                    |
| 3.0.6 	  | 12-07-2024 					   |   Deprecated **Data Connector** 									|
| 3.0.5       | 30-04-2024                     |   Updated the **Data Connector** to fix conectivity criteria query |
| 3.0.4       | 16-04-2024                     |   Fixed existing rule for sites with private IP addresses other than 10/8 |
| 3.0.3       | 11-04-2024                     |   Enhanced the existing **Workbook** as per requirement            |
| 3.0.2       | 12-02-2024                     |   Addition of new PaloAlto-PAN-OS AMA **Data Connector**           |
| 3.0.1       | 22-01-2024                     |   Added subTechniques in Template                                  |
| 3.0.0       | 12-12-2023                     |   Fixed **Playbooks** issue                                        |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

