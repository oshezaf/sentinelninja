# Microsoft Defender for Endpoint

*Solution: MicrosoftDefenderForEndpoint*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="MicrosoftDefenderForEndpoint Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.2.1 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-01-31 |
| **Last Updated** | 2026-10-19 |
| **Solution Folder** | [MicrosoftDefenderForEndpoint](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/MicrosoftDefenderForEndpoint) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-microsoftdefenderendpoint) · Rating: ★★☆☆☆ 2.5/5 (6 ratings) · Popularity: 🟢 High (87%) |

The [Microsoft Defender for Endpoint](https://docs.microsoft.com/microsoft-365/security/defender-endpoint/microsoft-defender-endpoint?view=o365-worldwide) solution for Microsoft Sentinel enables you to ingest security alerts from the Defender for Endpoint platform, integrating them into your Microsoft Sentinel Incidents queue. 
 
 
 
 **Underlying Microsoft Technologies used:** 
 
 
 
 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

 a. [Codeless Connector Platform/Native Microsoft Sentinel Polling](https://docs.microsoft.com/azure/sentinel/create-codeless-connector?tabs=deploy-via-arm-template%2Cconnect-via-the-azure-portal)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Microsoft Defender for Endpoint](../connectors/microsoftdefenderadvancedthreatprotection.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) | - | Hunting |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | - | Analytics, Custom Detection |

## Content Items

This solution includes **28 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 22 |
| Hunting Queries | 2 |
| Parsers | 2 |
| Analytic Rules | 1 |
| Custom Detection | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Aqua Blizzard AV hits - Feb 2022](../content/microsoftdefenderforendpoint-aqua-blizzard-av-hits-feb-2022-18dbdc22-b69f-4109-9e39-723d9465f45f-f3ce8313.md) | High | Persistence | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Aqua Blizzard AV hits - Feb 2022](../content/microsoftdefenderforendpoint-aqua-blizzard-av-hits-feb-2022-xdr-18dbdc22-b69f-4109-9e39-723d9465f45f-dcca69b1.md) | 'Identifies a match in the Security Alert table for MDATP hits related to the Aqua Blizzard actor' | *Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Probable AdFind Recon Tool Usage](../content/microsoftdefenderforendpoint-probable-adfind-recon-tool-usage-c63ae777-d5e0-4113-8c9a-c2c9d3d09fcd-d6063f03.md) | Discovery | [`DeviceProcessEvents`](../tables/deviceprocessevents.md) |
| [SUNBURST suspicious SolarWinds child processes](../content/microsoftdefenderforendpoint-sunburst-suspicious-solarwinds-child-processes-4a3073ac-7383-48a9-90a8-eb6716183a54-27b732fb.md) | Execution, Persistence | [`DeviceProcessEvents`](../tables/deviceprocessevents.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Isolate MDE Machine - Alert Triggered](../content/microsoftdefenderforendpoint-isolate-mde-machine-alert-triggered-729b8dc4.md) | This playbook will isolate (full) the machine in Microsoft Defender for Endpoint. It is triggered by... | - |
| [Isolate MDE Machine using entity trigger](../content/microsoftdefenderforendpoint-isolate-mde-machine-using-entity-trigger-ca02aae5.md) | This playbook will isolate Microsoft Defender for Endpoint MDE device using entity trigger. It will ... | - |
| [Isolate endpoint - MDE - Incident Triggered](../content/microsoftdefenderforendpoint-isolate-endpoint-mde-incident-triggered-78f91a30.md) | This playbook will isolate (full) the machine in Microsoft Defender for Endpoint. It is triggered by... | - |
| [Restrict MDE App Execution - Alert Triggered](../content/microsoftdefenderforendpoint-restrict-mde-app-execution-alert-triggered-3736aad9.md) | This playbook will restrict app execution on the machine in Microsoft Defender for Endpoint. | - |
| [Restrict MDE App Execution - Incident Triggered](../content/microsoftdefenderforendpoint-restrict-mde-app-execution-incident-triggered-09245ecb.md) | This playbook will restrict app execution on the machine in Microsoft Defender for Endpoint. | - |
| [Restrict MDE Domain - Alert Triggered](../content/microsoftdefenderforendpoint-restrict-mde-domain-alert-triggered-6e81d2a0.md) | This play book will take DNS entities and generate alert and block threat indicators for each domain... | - |
| [Restrict MDE Domain - Entity Triggered](../content/microsoftdefenderforendpoint-restrict-mde-domain-entity-triggered-98dcee60.md) | This playbook will take the triggering entity and generate an alert and block threat indicator for t... | - |
| [Restrict MDE Domain - Incident Triggered](../content/microsoftdefenderforendpoint-restrict-mde-domain-incident-triggered-8d731b1d.md) | This play book will take DNS entities and generate alert and block threat indicators for each domain... | - |
| [Restrict MDE FileHash - Alert Triggered](../content/microsoftdefenderforendpoint-restrict-mde-filehash-alert-triggered-61f7a2bc.md) | This playbook will take FileHash entities and generate alert and block threat indicators for each fi... | - |
| [Restrict MDE FileHash - Entity Triggered](../content/microsoftdefenderforendpoint-restrict-mde-filehash-entity-triggered-c5f92978.md) | This playbook will take the triggering FileHash entity and generate an alert and block threat indica... | - |
| [Restrict MDE FileHash - Incident Triggered](../content/microsoftdefenderforendpoint-restrict-mde-filehash-incident-triggered-50f0c922.md) | This playbook will take FileHash entities and generate alert and block threat indicators for each fi... | - |
| [Restrict MDE Ip Address - Alert Triggered](../content/microsoftdefenderforendpoint-restrict-mde-ip-address-alert-triggered-4eb527e0.md) | This playbook will take IP entities and generate alert and block threat indicators for each IP in MD... | - |
| [Restrict MDE Ip Address - Entity Triggered](../content/microsoftdefenderforendpoint-restrict-mde-ip-address-entity-triggered-50f15ded.md) | This playbook will and generate alert and block threat indicators for the IP entity in MDE for 90 da... | - |
| [Restrict MDE Ip Address - Incident Triggered](../content/microsoftdefenderforendpoint-restrict-mde-ip-address-incident-triggered-525d992b.md) | This playbook will take IP entities and generate alert and block threat indicators for each IP in MD... | - |
| [Restrict MDE URL - Entity Triggered](../content/microsoftdefenderforendpoint-restrict-mde-url-entity-triggered-9956e84e.md) | This playbook will take the triggering entity and generate an alert and block threat indicator for t... | - |
| [Restrict MDE Url - Alert Triggered](../content/microsoftdefenderforendpoint-restrict-mde-url-alert-triggered-bde80e4c.md) | This playbook will take Url entities and generate alert and block threat indicators for each IP in M... | - |
| [Restrict MDE Url - Incident Triggered](../content/microsoftdefenderforendpoint-restrict-mde-url-incident-triggered-d0a065d0.md) | This playbook will take Url entities and generate alert and block threat indicators for each IP in M... | - |
| [Run MDE Antivirus - Alert Triggered](../content/microsoftdefenderforendpoint-run-mde-antivirus-alert-triggered-635881f3.md) | This playbook will run a antivirus (full) scan on the machine in Microsoft Defender for Endpoint. It... | - |
| [Run MDE Antivirus - Incident Triggered](../content/microsoftdefenderforendpoint-run-mde-antivirus-incident-triggered-51837a88.md) | This playbook will run a antivirus (full) scan on the machine in Microsoft Defender for Endpoint. It... | - |
| [Unisolate MDE Machine - Alert Triggered](../content/microsoftdefenderforendpoint-unisolate-mde-machine-alert-triggered-0577d9d2.md) | This playbook will release a machine from isolation in Microsoft Defender for Endpoint. It is trigge... | - |
| [Unisolate MDE Machine - Incident Triggered](../content/microsoftdefenderforendpoint-unisolate-mde-machine-incident-triggered-e81d99cd.md) | This playbook will release a machine from isolation in Microsoft Defender for Endpoint. It is trigge... | - |
| [Unisolate MDE Machine using entity trigger](../content/microsoftdefenderforendpoint-unisolate-mde-machine-using-entity-trigger-6cc5f8ab.md) | This playbook will unisolate Microsoft Defender for Endpoint (MDE) device using entity trigger. | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [AssignedIPAddress](../parsers/assignedipaddress.md) | - | [`DeviceNetworkInfo`](../tables/devicenetworkinfo.md) *(read)* |
| [Devicefromip](../parsers/devicefromip.md) | - | [`DeviceNetworkInfo`](../tables/devicenetworkinfo.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.2.1 | 15-10-2026 | Added 1 disabled **Defender XDR Custom Detection** (`AquaBlizzardAVHits.yaml`) alongside the existing Sentinel **Analytic Rule** and updated the solution package to 3.2.1. |
| 3.0.7       | 29-07-2026                     | Updated the AquaBlizzardAVHits **analytic rule** by correcting the HostName entity mapping from 'Name' to 'Host' and splitting the long KQL line for readability, removed redundant legacy extend statements from the MDE_Process-IOCs and MDE_Usage hunting queries. Fixed the Deploy to Azure Gov button URLs across playbook READMEs by changing the badge from deploytoazuregovbutton to deploytoazuregovernbutton. |
| 3.0.6       | 24-09-2025                     | Updated MDE **Playbooks** Instructions to use Microsoft Graph SDK  |
| 3.0.5       | 06-08-2025                     | Updated MDE **Playbooks** with newer logic  |
| 3.0.4       | 07-04-2025                     | Updated ConnectivityCriteria Type in **Data Connector**.				   |
| 3.0.3       | 26-07-2024                     | Updated **Analytical Rule** for missing TTP |
| 3.0.2       | 08-07-2024                     | Corrected UI changes in **Playbook's** metadata  |
| 3.0.1       | 24-11-2023                     | Entities has been mapped for **Playbooks**  |
| 3.0.0       | 17-07-2023                     | Initial Solution Release                    |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

