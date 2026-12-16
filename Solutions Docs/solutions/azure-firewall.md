# Azure Firewall Solution for Sentinel

*Solution: Azure Firewall*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/AzFirewalls.svg" alt="Azure Firewall Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Security - Threat Protection,Security - Automation (SOAR) |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-23 |
| **Last Updated** | 2026-10-28 |
| **Solution Folder** | [Azure Firewall](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Azure%20Firewall) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/sentinel4azurefirewall.sentinel4azurefirewall) · Popularity: 🔵 Medium (79%) |

The [Azure Firewall](https://docs.microsoft.com/azure/firewall/overview) solution for Microsoft Sentinel enables ingestion of DNS Proxy, Application Rule and Network Rule [logs](https://docs.microsoft.com/azure/firewall/logs-and-metrics) from Azure Firewalls.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

 a. [Azure Monitor Resource Diagnostics](https://docs.microsoft.com/azure/azure-monitor/essentials/diagnostic-settings?tabs=portal)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Azure Firewall](../connectors/azurefirewall.md) 🔶

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **10 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AZFWApplicationRule`](../tables/azfwapplicationrule.md) | [Azure Firewall](../connectors/azurefirewall.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`AZFWDnsQuery`](../tables/azfwdnsquery.md) | [Azure Firewall](../connectors/azurefirewall.md) | Defender Workbook, Workbooks |
| [`AZFWFatFlow`](../tables/azfwfatflow.md) | [Azure Firewall](../connectors/azurefirewall.md) | - |
| [`AZFWFlowTrace`](../tables/azfwflowtrace.md) | [Azure Firewall](../connectors/azurefirewall.md) | Analytics, Custom Detection |
| [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) | [Azure Firewall](../connectors/azurefirewall.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`AZFWInternalFqdnResolutionFailure`](../tables/azfwinternalfqdnresolutionfailure.md) | [Azure Firewall](../connectors/azurefirewall.md) | - |
| [`AZFWNatRule`](../tables/azfwnatrule.md) | [Azure Firewall](../connectors/azurefirewall.md) | Defender Workbook, Workbooks |
| [`AZFWNetworkRule`](../tables/azfwnetworkrule.md) | [Azure Firewall](../connectors/azurefirewall.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`AZFWThreatIntel`](../tables/azfwthreatintel.md) | [Azure Firewall](../connectors/azurefirewall.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | [Azure Firewall](../connectors/azurefirewall.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **36 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 11 |
| Custom Detection | 11 |
| Hunting Queries | 5 |
| Playbooks | 5 |
| Workbooks | 2 |
| Defender Workbook | 2 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Abnormal Deny Rate for Source IP](../content/azure-firewall-abnormal-deny-rate-for-source-ip-d36bb1e3-5abc-4037-ad9a-24ba3469819e-bcaa208f.md) | Medium | InitialAccess, Exfiltration, CommandAndControl, Discovery | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWFlowTrace`](../tables/azfwflowtrace.md)<br>[`AZFWIdpsSignature`](../tables/azfwidpssignature.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Abnormal Port to Protocol](../content/azure-firewall-abnormal-port-to-protocol-826f930c-2f25-4508-8e75-a95b809a4e15-f673b591.md) | Medium | Exfiltration, CommandAndControl, DefenseEvasion | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [DDoS attack detected](../content/azure-firewall-ddos-attack-detected-c3ffdbe6-2e62-4984-9e80-933ed90b2f6a-59acf5f9.md) | High | Impact | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) |
| [Elevation of Privilege attempt detected](../content/azure-firewall-elevation-of-privilege-attempt-detected-7a0f78b3-9a55-4ad0-a56d-b6616fdbff6a-b129ebd8.md) | High | InitialAccess, CredentialAccess | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) |
| [High severity malicious activity detected](../content/azure-firewall-high-severity-malicious-activity-detected-504257c1-81e2-4609-8d40-b395e62f11c7-f6b4b12e.md) | High | InitialAccess, Exfiltration, CredentialAccess, CommandAndControl, Execution | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) |
| [Medium severity malicious activity detected](../content/azure-firewall-medium-severity-malicious-activity-detected-dfbe3963-42fb-4ebe-a00c-1cc44e2aa9f0-618233f6.md) | Medium | InitialAccess, Execution, DefenseEvasion, Impact | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) |
| [Multiple Sources Affected by the Same TI Destination](../content/azure-firewall-multiple-sources-affected-by-the-same-ti-destination-4644baf7-3464-45dd-bd9d-e07687e25f81-c5003c22.md) | Medium | Exfiltration, CommandAndControl | [`AZFWThreatIntel`](../tables/azfwthreatintel.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Port Scan](../content/azure-firewall-port-scan-b2c5907b-1040-4692-9802-9946031017e8-a6887f4e.md) | Medium | Discovery, Reconnaissance | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Port Sweep](../content/azure-firewall-port-sweep-720335f4-ee8c-4270-9424-d0859222168c-d77c9cf0.md) | Medium | Discovery, Reconnaissance | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Several deny actions registered](../content/azure-firewall-several-deny-actions-registered-f8dad4e9-3f19-4d70-ab7f-8f19ccd43a3e-e192f460.md) | Medium | Discovery, LateralMovement, CommandAndControl | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWFlowTrace`](../tables/azfwflowtrace.md)<br>[`AZFWIdpsSignature`](../tables/azfwidpssignature.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Web Application attack detected](../content/azure-firewall-web-application-attack-detected-8159a8d2-13a5-49af-847b-e062c45ab92b-0ae6b75d.md) | High | InitialAccess | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Abnormal Deny Rate for Source IP](../content/azure-firewall-abnormal-deny-rate-for-source-ip-xdr-d36bb1e3-5abc-4037-ad9a-24ba3469819e-8be57d1a.md) | 'Identifies abnormal deny rate for specific source IP to destination IP based on the normal average ... | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md) *(read)*<br>[`AZFWFlowTrace`](../tables/azfwflowtrace.md) *(read)*<br>[`AZFWIdpsSignature`](../tables/azfwidpssignature.md) *(read)*<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Abnormal Port to Protocol](../content/azure-firewall-abnormal-port-to-protocol-xdr-826f930c-2f25-4508-8e75-a95b809a4e15-9a056689.md) | 'Identifies communication for well known protocol over a non-standard port based on learning period ... | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md) *(read)*<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [DDoS attack detected](../content/azure-firewall-ddos-attack-detected-xdr-c3ffdbe6-2e62-4984-9e80-933ed90b2f6a-c2f64e86.md) | Identifies DDoS attack in Azure Firewall IDPS logs. | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) *(read)* |
| [Elevation of Privilege attempt detected](../content/azure-firewall-elevation-of-privilege-attempt-detected-xdr-7a0f78b3-9a55-4ad0-a56d-b6616fdbff6a-c0950709.md) | Identifies Elevation of Privilege attempt Azure Firewall IDPS logs. | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) *(read)* |
| [High severity malicious activity detected](../content/azure-firewall-high-severity-malicious-activity-detected-xdr-504257c1-81e2-4609-8d40-b395e62f11c7-fada82f9.md) | Identifies high severity malicious activity in Azure Firewall IDPS logs. | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) *(read)* |
| [Medium severity malicious activity detected](../content/azure-firewall-medium-severity-malicious-activity-detected-xdr-dfbe3963-42fb-4ebe-a00c-1cc44e2aa9f0-55dd30f8.md) | Identifies medium severity malicious activity in Azure Firewall IDPS logs. | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) *(read)* |
| [Multiple Sources Affected by the Same TI Destination](../content/azure-firewall-multiple-sources-affected-by-the-same-ti-destination-xdr-4644baf7-3464-45dd-bd9d-e07687e25f81-15c64fd1.md) | 'Identifies multiple machines trying to reach out to the same destination blocked by TI in Azure Fir... | [`AZFWThreatIntel`](../tables/azfwthreatintel.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Port Scan](../content/azure-firewall-port-scan-xdr-b2c5907b-1040-4692-9802-9946031017e8-6c7e6bc7.md) | 'Identifies a source IP scanning multiple open ports on Azure Firewall. This can indicate malicious ... | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md) *(read)*<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Port Sweep](../content/azure-firewall-port-sweep-xdr-720335f4-ee8c-4270-9424-d0859222168c-877f211b.md) | 'Identifies a source IP scanning same open ports on the Azure Firewall IPs. This can indicate malici... | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md) *(read)*<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Several deny actions registered](../content/azure-firewall-several-deny-actions-registered-xdr-f8dad4e9-3f19-4d70-ab7f-8f19ccd43a3e-ab8fe09b.md) | 'Identifies attack pattern when attacker tries to move, or scan, from resource to resource on the ne... | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md) *(read)*<br>[`AZFWFlowTrace`](../tables/azfwflowtrace.md) *(read)*<br>[`AZFWIdpsSignature`](../tables/azfwidpssignature.md) *(read)*<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md) *(read)*<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Web Application attack detected](../content/azure-firewall-web-application-attack-detected-xdr-8159a8d2-13a5-49af-847b-e062c45ab92b-3833fc7e.md) | Identifies Web application attack in Azure Firewall IDPS logs. | [`AZFWIdpsSignature`](../tables/azfwidpssignature.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [First Time Source IP to Destination](../content/azure-firewall-first-time-source-ip-to-destination-f055e82b-5ef6-4395-bc9e-99f7e451343a-b6cf8086.md) | Exfiltration, CommandAndControl | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [First Time Source IP to Destination Using Port](../content/azure-firewall-first-time-source-ip-to-destination-using-port-932fe71a-7a8c-4f35-bf88-321ab68ff562-850b4356.md) | Exfiltration, CommandAndControl | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Source IP Abnormally Connects to Multiple Destinations](../content/azure-firewall-source-ip-abnormally-connects-to-multiple-destinations-d006f4f8-86bb-4c9d-9826-837762ddad6b-ec41bab6.md) | CommandAndControl, LateralMovement | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Uncommon Port for Organization](../content/azure-firewall-uncommon-port-for-organization-8812a547-13e6-4d0c-b38d-476fb7351c52-f68ddc3e.md) | Exfiltration, CommandAndControl | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [Uncommon Port to IP](../content/azure-firewall-uncommon-port-to-ip-3d93fa57-53e5-4d5e-96d4-ad734a8df3a4-582e485f.md) | Exfiltration, CommandAndControl | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [AzureFirewallWorkbook](../content/azure-firewall-azurefirewallworkbook-b4bb528f.md) | Gain insights into Azure Firewall events. You can learn about your application and network rules, see metrics for firewall activities across URLs, ports, and... | [`AzureDiagnostics`](../tables/azurediagnostics.md) |
| [AzureFirewallWorkbook-StructuredLogs](../content/azure-firewall-azurefirewallworkbook-structuredlogs-e125f99e.md) | - | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md)<br>[`AZFWDnsQuery`](../tables/azfwdnsquery.md)<br>[`AZFWIdpsSignature`](../tables/azfwidpssignature.md)<br>[`AZFWNatRule`](../tables/azfwnatrule.md)<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md)<br>[`AZFWThreatIntel`](../tables/azfwthreatintel.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Azure Firewall](../content/azure-firewall-azure-firewall-edd695e8-570e-5cff-b78f-41250efbe9f7-a4751fdc.md) | - | [`AzureDiagnostics`](../tables/azurediagnostics.md) *(read)* |
| [Azure Firewall Structured Logs](../content/azure-firewall-azure-firewall-structured-logs-c52afa7e-b977-51b7-ae2f-6f1e83df7f41-e557c0f9.md) | - | [`AZFWApplicationRule`](../tables/azfwapplicationrule.md) *(read)*<br>[`AZFWDnsQuery`](../tables/azfwdnsquery.md) *(read)*<br>[`AZFWIdpsSignature`](../tables/azfwidpssignature.md) *(read)*<br>[`AZFWNatRule`](../tables/azfwnatrule.md) *(read)*<br>[`AZFWNetworkRule`](../tables/azfwnetworkrule.md) *(read)*<br>[`AZFWThreatIntel`](../tables/azfwthreatintel.md) *(read)* |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Azure Firewall - Add IP Address to Threat Intel Allow list](../content/azure-firewall-azure-firewall-add-ip-address-to-threat-intel-allow-list-a9c677b4.md) | This playbook allows the SOC to automatically response to Microsoft Sentinel incidents which include... | - |
| [Block IP - Azure Firewall IP groups](../content/azure-firewall-block-ip-azure-firewall-ip-groups-bcd5c52e.md) | This playbook allows blocking/allowing IPs in Azure Firewall. It allows to make changes on IP groups... | - |
| [Block IP - Azure Firewall IP groups - Entity trigger](../content/azure-firewall-block-ip-azure-firewall-ip-groups-entity-trigger-d467f8a0.md) | This playbook interacts with relevant stackholders, such incident response team, to approve blocking... | - |
| [BlockIP-Azure Firewall New Rule](../content/azure-firewall-blockip-azure-firewall-new-rule-92066640.md) | This playbook uses the Azure Firewall connector to add IP Address to the Deny Network Rules collecti... | - |
| [BlockIP-Azure Firewall New Rule - Entity trigger](../content/azure-firewall-blockip-azure-firewall-new-rule-entity-trigger-d87d91b7.md) | This playbook uses the Azure Firewall connector to add IP Address to the Deny Network Rules collecti... | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                       |
|-------------|--------------------------------|------------------------------------------------------------------------------------------|
| 3.2.2       | 25-10-2026                     | Added Defender XDR **Custom Detections** and **XDR Workbooks** for Sentinel to Defender XDR migration. |
| 3.0.7       | 07-10-2026                     | Fixed false positives in Abnormal Port to Protocol and SeveralDenyActionsRegistered rules when using AZFWNetworkRule table             |
| 3.0.6       | 06-05-2026                     | Updated **Analytical Rules** and **Hunting Queries** to Quality improvements.            |
| 3.0.5       | 13-02-2026                     | Updated **Analytic Rule** to cover missing TTPs. Extended detection for FQDN and Destination IP across multiple sources and added new **Analytic Rule** for improved TI destination coverage.                                           |
| 3.0.4       | 12-02-2024                     | Updated **Analytical Rule**	                                          |
| 3.0.3       | 17-01-2024                     | Updated Azure Firewall **Data Connector**  to support resource specific logs.            |
| 3.0.2       | 15-12-2023                     | Updated query  in  **Analytical Rule** (Port Scan)                                       |
| 3.0.1       | 21-11-2023                     | Modified text as there is rebranding from Azure Active Directory to Microsoft Entra ID.                | 
| 3.0.0       | 20-07-2023                     | Updated **Workbook** template to remove unused variables.                                |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

