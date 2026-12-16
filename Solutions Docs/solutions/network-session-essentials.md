# Network Session Essentials (Preview)

*Solution: Network Session Essentials*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Network Session Essentials Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Network |
| **Version** | 3.2.4 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-11-11 |
| **Last Updated** | 2026-11-11 |
| **Solution Folder** | [Network Session Essentials](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Network%20Session%20Essentials) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-networksession) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Amazon Web Services](amazon-web-services.md), [Azure Firewall](azure-firewall.md), [Azure Network Security Groups](azure-network-security-groups.md), [Check Point](check-point.md), [CiscoASA](ciscoasa.md), [CiscoMeraki](ciscomeraki.md), [Corelight](corelight.md), [Fortinet FortiGate Next-Generation Firewall connector for Microsoft Sentinel](fortinet-fortigate-next-generation-firewall-connector-for-microsoft-sentinel.md), [IoTOTThreatMonitoringwithDefenderforIoT](iototthreatmonitoringwithdefenderforiot.md), [Microsoft Defender for Cloud](microsoft-defender-for-cloud.md), [Microsoft Sysmon For Linux](microsoft-sysmon-for-linux.md), [Windows Firewall](windows-firewall.md), [PaloAlto-PAN-OS](paloalto-pan-os.md), [Vectra AI Stream](vectra-ai-stream.md), [Watchguard Firebox](watchguard-firebox.md), zscaler1579058425289.zscaler_internet_access_mss, [IllumioSaaS](illumiosaas.md) |

[Network Session Essentials](https://learn.microsoft.com/azure/sentinel/domain-based-essential-solutions) is a [domain solution](https://learn.microsoft.com/azure/sentinel/sentinel-solutions-catalog#domain-solutions) and does not include any data connectors. The content in this solution requires one of the product solutions below , as well as any other connector or data source normalized to the [ASIM](https://aka.ms/AboutASIM).

For details on the required solutions, see the [Pre-requisites](#pre-requisites) section below.

**Recommendation :-**

It is highly recommended to use the **Summarize Data for Network Session Essentials using log ingestion API** logic app playbook provided with this solution as it will significantly improve the performance of the Workbook, Analytic rules & Hunting queries. **NOTE: This solution includes the playbook SummarizeData_NSE, which uses the legacy HTTP data collector API to ingest data. Since that API is about to be deprecated, we recommend using the SummarizeData_NSE_Logingestionapi playbook instead.**

This solution also includes 6 Microsoft Defender XDR custom detections.

**Additional Information**

- 📖 **Related Documentation:** [ASIM-based domain solutions overview](https://learn.microsoft.com/azure/sentinel/domain-based-essential-solutions) - Uses ASIM Network Session schema for cross-product threat detection
- 📖 **Related Documentation:** [ASIM Network Session schema reference](https://learn.microsoft.com/azure/sentinel/normalization-schema-network) - Field definitions for normalized network logs

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **16 other solution(s)**:

| Solution |
|:---------|
| [Amazon Web Services](amazon-web-services.md) |
| [Azure Firewall](azure-firewall.md) |
| [Azure Network Security Groups](azure-network-security-groups.md) |
| [Check Point](check-point.md) |
| [CiscoASA](ciscoasa.md) |
| [CiscoMeraki](ciscomeraki.md) |
| [Corelight](corelight.md) |
| [Fortinet FortiGate Next-Generation Firewall connector for Microsoft Sentinel](fortinet-fortigate-next-generation-firewall-connector-for-microsoft-sentinel.md) |
| [IllumioSaaS](illumiosaas.md) |
| [IoTOTThreatMonitoringwithDefenderforIoT](iototthreatmonitoringwithdefenderforiot.md) |
| [Microsoft Defender for Cloud](microsoft-defender-for-cloud.md) |
| [Microsoft Sysmon For Linux](microsoft-sysmon-for-linux.md) |
| [PaloAlto-PAN-OS](paloalto-pan-os.md) |
| [Vectra AI Stream](vectra-ai-stream.md) |
| [Watchguard Firebox](watchguard-firebox.md) |
| [Windows Firewall](windows-firewall.md) |

## Data Connectors

**This solution does not include its own data connectors** but uses connectors from dependency solutions:

- [AI Vectra Stream via Legacy Agent](../connectors/aivectrastream.md) *(dependency on [Vectra AI Stream](vectra-ai-stream.md))*
- [Amazon Web Services](../connectors/aws.md) *(dependency on [Amazon Web Services](amazon-web-services.md))*
- [Amazon Web Services S3](../connectors/awss3.md) *(dependency on [Amazon Web Services](amazon-web-services.md))*
- [Amazon Web Services S3 WAF](../connectors/awss3wafccpdefinition.md) *(dependency on [Amazon Web Services](amazon-web-services.md))*
- [Azure Firewall](../connectors/azurefirewall.md) *(dependency on [Azure Firewall](azure-firewall.md))*
- [Network Security Groups](../connectors/azurensg.md) *(dependency on [Azure Network Security Groups](azure-network-security-groups.md))*
- [Subscription-based Microsoft Defender for Cloud (Legacy)](../connectors/azuresecuritycenter.md) *(dependency on [Microsoft Defender for Cloud](microsoft-defender-for-cloud.md))*
- [Cisco ASA via Legacy Agent](../connectors/ciscoasa.md) *(dependency on [CiscoASA](ciscoasa.md))*
- [Cisco ASA/FTD via AMA](../connectors/ciscoasaama.md) *(dependency on [CiscoASA](ciscoasa.md))*
- [[Deprecated] Cisco Meraki](../connectors/ciscomeraki.md) *(dependency on [CiscoMeraki](ciscomeraki.md))*
- [Cisco Meraki (using REST API)](../connectors/ciscomerakinativepoller.md) *(dependency on [CiscoMeraki](ciscomeraki.md))*
- [Corelight Connector Exporter](../connectors/corelightconnectorexporter.md) *(dependency on [Corelight](corelight.md))*
- [[Deprecated] Fortinet via Legacy Agent](../connectors/fortinet.md) *(dependency on [Fortinet FortiGate Next-Generation Firewall connector for Microsoft Sentinel](fortinet-fortigate-next-generation-firewall-connector-for-microsoft-sentinel.md))*
- [[Deprecated] Fortinet via AMA](../connectors/fortinetama.md) *(dependency on [Fortinet FortiGate Next-Generation Firewall connector for Microsoft Sentinel](fortinet-fortigate-next-generation-firewall-connector-for-microsoft-sentinel.md))*
- [Illumio SaaS](../connectors/illumiosaasdataconnector.md) *(dependency on [IllumioSaaS](illumiosaas.md))*
- [Illumio Saas](../connectors/illumiosaasccfdefinition.md) *(dependency on [IllumioSaaS](illumiosaas.md))*
- [Microsoft Defender for IoT](../connectors/iot.md) *(dependency on [IoTOTThreatMonitoringwithDefenderforIoT](iototthreatmonitoringwithdefenderforiot.md))*
- [Tenant-based Microsoft Defender for Cloud](../connectors/microsoftdefenderforcloudtenantbased.md) *(dependency on [Microsoft Defender for Cloud](microsoft-defender-for-cloud.md))*
- [[Deprecated] Microsoft Sysmon For Linux](../connectors/microsoftsysmonforlinux.md) *(dependency on [Microsoft Sysmon For Linux](microsoft-sysmon-for-linux.md))*
- [[Deprecated] Palo Alto Networks (Firewall) via Legacy Agent](../connectors/paloaltonetworks.md) *(dependency on [PaloAlto-PAN-OS](paloalto-pan-os.md))*
- [[Deprecated] Palo Alto Networks (Firewall) via AMA](../connectors/paloaltonetworksama.md) *(dependency on [PaloAlto-PAN-OS](paloalto-pan-os.md))*
- [[Recommended] Vectra AI Stream via AMA](../connectors/vectrastreamama.md) *(dependency on [Vectra AI Stream](vectra-ai-stream.md))*
- [[Deprecated] WatchGuard Firebox](../connectors/watchguardfirebox.md) *(dependency on [Watchguard Firebox](watchguard-firebox.md))*
- [Windows Firewall](../connectors/windowsfirewall.md) *(dependency on [Windows Firewall](windows-firewall.md))*
- [Windows Firewall Events via AMA](../connectors/windowsfirewallama.md) *(dependency on [Windows Firewall](windows-firewall.md))*

## Tables Used

This solution queries **19 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md) | Analytics, Hunting, Playbooks, Workbooks |
| [`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md) | Analytics, Hunting, Playbooks, Workbooks |
| [`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md) | Analytics, Hunting, Playbooks, Workbooks |
| [`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md) | Analytics, Hunting, Playbooks, Workbooks |
| [`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md) | Analytics, Hunting, Playbooks, Workbooks |
| [`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md) | Analytics, Hunting, Playbooks, Workbooks |
| [`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md) | Analytics, Hunting, Playbooks, Workbooks |
| [`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md) | Analytics, Hunting, Playbooks, Workbooks |
| [`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md) | Analytics, Hunting, Playbooks, Workbooks |
| [`NetworkSummary_Country_CL`](../tables/networksummary-country-cl.md) | Workbooks |
| [`NetworkSummary_IP_CL`](../tables/networksummary-ip-cl.md) | Workbooks |
| [`NetworkSummary_Protocol_CL`](../tables/networksummary-protocol-cl.md) | Analytics, Hunting, Workbooks |
| [`NetworkSummary_Result_CL`](../tables/networksummary-result-cl.md) | Workbooks |
| [`NetworkSummary_Rule_CL`](../tables/networksummary-rule-cl.md) | Workbooks |
| [`NetworkSummary_SourceInfo_CL`](../tables/networksummary-sourceinfo-cl.md) | Workbooks |
| [`NetworkSummary_Source_Port_CL`](../tables/networksummary-source-port-cl.md) | Workbooks |
| [`NetworkSummary_Threat_CL`](../tables/networksummary-threat-cl.md) | Workbooks |
| [`NetworkSummary_Threat_IOC_CL`](../tables/networksummary-threat-ioc-cl.md) | Workbooks |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) | Workbooks |

### Internal Tables

The following **11 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`Anomalies`](../tables/anomalies.md) | Analytics, Hunting |
| [`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md) | Analytics, Hunting, Playbooks (writes), Workbooks |
| [`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md) | Analytics, Hunting, Playbooks (writes), Workbooks |
| [`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md) | Analytics, Hunting, Playbooks (writes), Workbooks |
| [`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md) | Analytics, Hunting, Playbooks (writes), Workbooks |
| [`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md) | Analytics, Hunting, Playbooks (writes), Workbooks |
| [`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md) | Analytics, Hunting, Playbooks (writes), Workbooks |
| [`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md) | Analytics, Hunting, Playbooks (writes), Workbooks |
| [`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md) | Analytics, Hunting, Playbooks (writes), Workbooks |
| [`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md) | Analytics, Hunting, Playbooks (writes), Workbooks |
| [`SecurityAlert`](../tables/securityalert.md) | Workbooks |

## Content Items

This solution includes **46 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Summary Rule | 18 |
| Analytic Rules | 9 |
| Hunting Queries | 7 |
| Custom Detection | 6 |
| Workbooks | 2 |
| Playbooks | 2 |
| Parsers | 1 |
| Watchlists | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Anomaly found in Network Session Traffic (ASIM Network Session schema)](../content/network-session-essentials-anomaly-found-in-network-session-traffic-asim-network-session-schema-cd6def0d-3ef0-4d55-a7e3-faa96c46ba12-0317d139.md) | Medium | CommandAndControl, Discovery, Exfiltration, LateralMovement | [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md)<br>[`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md)<br>[`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md)<br>[`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md)<br>[`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md)<br>[`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md)<br>[`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md)<br>[`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md)<br>[`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md)<br>[`NetworkSummary_Protocol_CL`](../tables/networksummary-protocol-cl.md)<br>*Internal use:*<br>[`Anomalies`](../tables/anomalies.md)<br>[`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md)<br>[`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md)<br>[`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md)<br>[`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md)<br>[`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md)<br>[`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md)<br>[`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md)<br>[`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md)<br>[`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md) |
| [Anomaly in SMB Traffic(ASIM Network Session schema)](../content/network-session-essentials-anomaly-in-smb-traffic-asim-network-session-schema-8717e498-7b5d-4e23-9e7c-fa4913dbfd79-5689a38d.md) | Medium | LateralMovement | - |
| [Detect port misuse by anomaly based detection (ASIM Network Session schema)](../content/network-session-essentials-detect-port-misuse-by-anomaly-based-detection-asim-network-session-schema-cbf07406-fa2a-48b0-82b8-efad58db14ec-0bc6af2a.md) | Medium | CommandAndControl, LateralMovement, Execution, InitialAccess | [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md)<br>[`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md)<br>[`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md)<br>[`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md)<br>[`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md)<br>[`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md)<br>[`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md)<br>[`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md)<br>[`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md)<br>[`NetworkSummary_Protocol_CL`](../tables/networksummary-protocol-cl.md)<br>*Internal use:*<br>[`Anomalies`](../tables/anomalies.md)<br>[`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md)<br>[`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md)<br>[`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md)<br>[`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md)<br>[`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md)<br>[`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md)<br>[`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md)<br>[`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md)<br>[`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md) |
| [Detect port misuse by static threshold (ASIM Network Session schema)](../content/network-session-essentials-detect-port-misuse-by-static-threshold-asim-network-session-schema-156997bd-da0f-4729-b47a-0a3e02dd50c8-8ef7d8bb.md) | Medium | CommandAndControl, Execution, InitialAccess | [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md)<br>[`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md)<br>[`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md)<br>[`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md)<br>[`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md)<br>[`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md)<br>[`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md)<br>[`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md)<br>[`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md)<br>[`NetworkSummary_Protocol_CL`](../tables/networksummary-protocol-cl.md)<br>*Internal use:*<br>[`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md)<br>[`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md)<br>[`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md)<br>[`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md)<br>[`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md)<br>[`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md)<br>[`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md)<br>[`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md)<br>[`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md) |
| [Excessive number of failed connections from a single source (ASIM Network Session schema)](../content/network-session-essentials-excessive-number-of-failed-connections-from-a-single-source-asim-network-sess-4902eddb-34f7-44a8-ac94-8486366e9494-210dc868.md) | Medium | Impact | - |
| [Network Port Sweep from External Network (ASIM Network Session schema)](../content/network-session-essentials-network-port-sweep-from-external-network-asim-network-session-schema-cd8faa84-4464-4b4e-96dc-b22f50c27541-330ca527.md) | High | Reconnaissance, Discovery | - |
| [Port scan detected  (ASIM Network Session schema)](../content/network-session-essentials-port-scan-detected-asim-network-session-schema-1da9853f-3dea-4ea9-b7e5-26730da3d537-7c6a0649.md) | Medium | Discovery | - |
| [Potential beaconing activity (ASIM Network Session schema)](../content/network-session-essentials-potential-beaconing-activity-asim-network-session-schema-fcb9d75c-c3c1-4910-8697-f136bfef2363-a9186e67.md) | Low | CommandAndControl | - |
| [Remote Desktop Network Brute force (ASIM Network Session schema)](../content/network-session-essentials-remote-desktop-network-brute-force-asim-network-session-schema-b7dc801e-1e79-48bb-91e8-2229a8e6d40b-c413aad1.md) | Medium | CredentialAccess | - |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Anomaly in SMB Traffic(ASIM Network Session schema)](../content/network-session-essentials-anomaly-in-smb-traffic-asim-network-session-schema-xdr-8717e498-7b5d-4e23-9e7c-fa4913dbfd79-4c353596.md) | 'This detection detects abnormal SMB traffic, a file-sharing protocol. By calculating the average de... | - |
| [Excessive number of failed connections from a single source (ASIM Network Session schema)](../content/network-session-essentials-excessive-number-of-failed-connections-from-a-single-source-asim-network--xdr-4902eddb-34f7-44a8-ac94-8486366e9494-b6f276b9.md) | 'This rule identifies a single source that generates an excessive amount of failed connections. Modi... | - |
| [Network Port Sweep from External Network (ASIM Network Session schema)](../content/network-session-essentials-network-port-sweep-from-external-network-asim-network-session-schema-xdr-cd8faa84-4464-4b4e-96dc-b22f50c27541-6af9e3d1.md) | 'This detection rule detects scenarios when a particular port is being scanned by multiple external ... | - |
| [Port scan detected  (ASIM Network Session schema)](../content/network-session-essentials-port-scan-detected-asim-network-session-schema-xdr-1da9853f-3dea-4ea9-b7e5-26730da3d537-7ad1f1a9.md) | 'This rule identifies a possible port scan, in which a single source tries to access a large number ... | - |
| [Potential beaconing activity (ASIM Network Session schema)](../content/network-session-essentials-potential-beaconing-activity-asim-network-session-schema-xdr-fcb9d75c-c3c1-4910-8697-f136bfef2363-118d10fe.md) | This rule identifies beaconing patterns from Network traffic logs based on recurrent frequency patte... | - |
| [Remote Desktop Network Brute force (ASIM Network Session schema)](../content/network-session-essentials-remote-desktop-network-brute-force-asim-network-session-schema-xdr-b7dc801e-1e79-48bb-91e8-2229a8e6d40b-d72c0588.md) | 'This detection identifies RDP application network traffic and filters any source/destination pair g... | - |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Detect Outbound LDAP Traffic(ASIM Network Session schema)](../content/network-session-essentials-detect-outbound-ldap-traffic-asim-network-session-schema-5dca6047-24ed-4eb7-b44e-ec7f1bf42621-c96df1ab.md) | InitialAccess, Execution | - |
| [Detect port misuse by anomaly (ASIM Network Session schema)](../content/network-session-essentials-detect-port-misuse-by-anomaly-asim-network-session-schema-906c20c6-b62c-4af7-be91-d7300e3bded2-d8a6fcbc.md) | CommandAndControl, InitialAccess, Execution | [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md)<br>[`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md)<br>[`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md)<br>[`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md)<br>[`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md)<br>[`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md)<br>[`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md)<br>[`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md)<br>[`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md)<br>[`NetworkSummary_Protocol_CL`](../tables/networksummary-protocol-cl.md)<br>*Internal use:*<br>[`Anomalies`](../tables/anomalies.md)<br>[`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md)<br>[`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md)<br>[`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md)<br>[`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md)<br>[`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md)<br>[`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md)<br>[`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md)<br>[`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md)<br>[`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md) |
| [Detect port misuse by static threshold (ASIM Network Session schema)](../content/network-session-essentials-detect-port-misuse-by-static-threshold-asim-network-session-schema-70e2a349-87f0-4266-809c-e92fc71e0830-c23666f7.md) | CommandAndControl, InitialAccess, Execution | [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md)<br>[`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md)<br>[`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md)<br>[`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md)<br>[`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md)<br>[`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md)<br>[`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md)<br>[`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md)<br>[`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md)<br>[`NetworkSummary_Protocol_CL`](../tables/networksummary-protocol-cl.md)<br>*Internal use:*<br>[`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md)<br>[`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md)<br>[`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md)<br>[`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md)<br>[`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md)<br>[`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md)<br>[`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md)<br>[`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md)<br>[`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md) |
| [Detects several users with the same MAC address (ASIM Network Session schema)](../content/network-session-essentials-detects-several-users-with-the-same-mac-address-asim-network-session-schema-cbe10c58-e96b-4827-853e-5c1f22fdcc74-aa0b75c3.md) | InitialAccess | - |
| [Mismatch between Destination App name and Destination Port (ASIM Network Session schema)](../content/network-session-essentials-mismatch-between-destination-app-name-and-destination-port-asim-network-sessi-a61e9fc1-dd9e-4588-a497-2a34a1d811bf-f510f729.md) | Discovery | - |
| [Protocols passing authentication in cleartext (ASIM Network Session schema)](../content/network-session-essentials-protocols-passing-authentication-in-cleartext-asim-network-session-schema-96f9fdd1-bb5b-4d32-8790-666457dc00c0-81fda166.md) | CommandAndControl | - |
| [Remote Desktop Network Traffic(ASIM Network Session schema)](../content/network-session-essentials-remote-desktop-network-traffic-asim-network-session-schema-6fd69768-fdf1-4cfd-805f-b243be3f0c6d-7fef6a2e.md) | LateralMovement | - |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [NetworkSessionEssentials](../content/network-session-essentials-networksessionessentials-5de17c97.md) | - | [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md)<br>[`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md)<br>[`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md)<br>[`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md)<br>[`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md)<br>[`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md)<br>[`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md)<br>[`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md)<br>[`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md)<br>[`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md)<br>*Internal use:*<br>[`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md)<br>[`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md)<br>[`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md)<br>[`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md)<br>[`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md)<br>[`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md)<br>[`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md)<br>[`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md)<br>[`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md)<br>[`SecurityAlert`](../tables/securityalert.md) |
| [NetworkSessionEssentialsV2](../content/network-session-essentials-networksessionessentialsv2-9408ac84.md) | - | [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md)<br>[`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md)<br>[`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md)<br>[`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md)<br>[`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md)<br>[`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md)<br>[`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md)<br>[`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md)<br>[`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md)<br>[`NetworkSummary_Country_CL`](../tables/networksummary-country-cl.md)<br>[`NetworkSummary_IP_CL`](../tables/networksummary-ip-cl.md)<br>[`NetworkSummary_Protocol_CL`](../tables/networksummary-protocol-cl.md)<br>[`NetworkSummary_Result_CL`](../tables/networksummary-result-cl.md)<br>[`NetworkSummary_Rule_CL`](../tables/networksummary-rule-cl.md)<br>[`NetworkSummary_SourceInfo_CL`](../tables/networksummary-sourceinfo-cl.md)<br>[`NetworkSummary_Source_Port_CL`](../tables/networksummary-source-port-cl.md)<br>[`NetworkSummary_Threat_CL`](../tables/networksummary-threat-cl.md)<br>[`NetworkSummary_Threat_IOC_CL`](../tables/networksummary-threat-ioc-cl.md)<br>[`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md)<br>*Internal use:*<br>[`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md)<br>[`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md)<br>[`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md)<br>[`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md)<br>[`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md)<br>[`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md)<br>[`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md)<br>[`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md)<br>[`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md)<br>[`SecurityAlert`](../tables/securityalert.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Summarize Data for Network Session Essentials using log ingestion API](../content/network-session-essentials-summarize-data-for-network-session-essentials-using-log-ingestion-api-a5a818a0.md) | This playbook summarizes data for Network Session Essentials and lands it into custom tables. | [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md) *(read)* |
| [[Deprecated] Summarize Data for Network Session Essentials](../content/network-session-essentials-[deprecated]-summarize-data-for-network-session-essentials-7add1212.md) | This playbook summarizes data for Network Session Essentials and lands it into custom tables. **NOTE... | *Internal use:*<br>[`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md) *(read/write)*<br>[`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md) *(read/write)*<br>[`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md) *(read/write)*<br>[`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md) *(read/write)*<br>[`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md) *(read/write)*<br>[`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md) *(read/write)*<br>[`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md) *(read/write)*<br>[`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md) *(read/write)*<br>[`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md) *(read/write)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [NetworkSessionEssentialsCustomParser](../parsers/networksessionessentialscustomparser.md) | - | [`NetworkCustomAnalyticsV1_CL`](../tables/networkcustomanalyticsv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_countryV1_CL`](../tables/networkcustomanalytics-countryv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_ipV1_CL`](../tables/networkcustomanalytics-ipv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_protocolV1_CL`](../tables/networkcustomanalytics-protocolv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_ruleV1_CL`](../tables/networkcustomanalytics-rulev1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_sourceInfoV1_CL`](../tables/networkcustomanalytics-sourceinfov1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_source_portV1_CL`](../tables/networkcustomanalytics-source-portv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_threatV1_CL`](../tables/networkcustomanalytics-threatv1-cl.md) *(read)*<br>[`NetworkCustomAnalytics_threat_iocV1_CL`](../tables/networkcustomanalytics-threat-iocv1-cl.md) *(read)*<br>*Internal use:*<br>[`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md) *(read)*<br>[`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md) *(read)*<br>[`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md) *(read)*<br>[`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md) *(read)*<br>[`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md) *(read)*<br>[`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md) *(read)*<br>[`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md) *(read)*<br>[`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md) *(read)*<br>[`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md) *(read)* |

### Watchlists

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [NetworkSession_Monitor_Configuration](../content/network-session-essentials-networksession-monitor-configuration-8ce4fe6e.md) | - | - |

### Summary Rule

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [NetworkSummary_Country](../content/network-session-essentials-networksummary-country-1ecde866-dc99-4f46-91b1-0a17f32939b0-fd5f6bda.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Country](../content/network-session-essentials-networksummary-country-1ecde866-dc99-4f46-91b1-0a17f32939b0-fd5f6bda.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_IP](../content/network-session-essentials-networksummary-ip-25ed500d-4f8a-46ec-a6d9-8624d204830f-f72b8f56.md) | 'This summary rule aggregates network session data using the ASIM normalized _Im_NetworkSession func... | - |
| [NetworkSummary_IP](../content/network-session-essentials-networksummary-ip-25ed500d-4f8a-46ec-a6d9-8624d204830f-f72b8f56.md) | 'This summary rule aggregates network session data using the ASIM normalized _Im_NetworkSession func... | - |
| [NetworkSummary_Protocol](../content/network-session-essentials-networksummary-protocol-df824ce9-0fc0-46e0-9919-e4b075f6127e-6fbba407.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Protocol](../content/network-session-essentials-networksummary-protocol-df824ce9-0fc0-46e0-9919-e4b075f6127e-6fbba407.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Result](../content/network-session-essentials-networksummary-result-c5a4f3e9-e577-4db0-94f2-87d497b40bcd-55385045.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Result](../content/network-session-essentials-networksummary-result-c5a4f3e9-e577-4db0-94f2-87d497b40bcd-55385045.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Rule](../content/network-session-essentials-networksummary-rule-a31660b8-b5a1-4b0e-9341-b9b132efa9a7-9deef6d3.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Rule](../content/network-session-essentials-networksummary-rule-a31660b8-b5a1-4b0e-9341-b9b132efa9a7-9deef6d3.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_SourceInfo](../content/network-session-essentials-networksummary-sourceinfo-81337036-2a9c-4677-a426-f2fbd79c346f-fbd59b4d.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_SourceInfo](../content/network-session-essentials-networksummary-sourceinfo-81337036-2a9c-4677-a426-f2fbd79c346f-fbd59b4d.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Source_Port](../content/network-session-essentials-networksummary-source-port-1347d3bc-080a-49bf-a1f0-b430a5fa6475-984ec193.md) | 'This summary rule aggregates network session data using the ASIM normalized _Im_NetworkSession func... | - |
| [NetworkSummary_Source_Port](../content/network-session-essentials-networksummary-source-port-1347d3bc-080a-49bf-a1f0-b430a5fa6475-984ec193.md) | 'This summary rule aggregates network session data using the ASIM normalized _Im_NetworkSession func... | - |
| [NetworkSummary_Threat](../content/network-session-essentials-networksummary-threat-cc8aeea6-07a2-430a-808e-41ad5b91f08d-d6f20fe5.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Threat](../content/network-session-essentials-networksummary-threat-cc8aeea6-07a2-430a-808e-41ad5b91f08d-d6f20fe5.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Threat_IOC](../content/network-session-essentials-networksummary-threat-ioc-30716301-35c5-4f2b-9b55-2df178797b86-d6d7d0a3.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |
| [NetworkSummary_Threat_IOC](../content/network-session-essentials-networksummary-threat-ioc-30716301-35c5-4f2b-9b55-2df178797b86-d6d7d0a3.md) | 'This summary rule aggregates recent network session data using the ASIM normalized _Im_NetworkSessi... | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                    |
|-------------|--------------------------------|-----------------------------------------------------------------------|
| 3.2.4       | 09-11-2026                     | Consolidated conditional `_Im_NetworkSession` union branches in **Analytic Rules** (`AnomalyFoundInNetworkSessionTraffic`, `DetectPortMisuseByAnomalyBasedDetection`) and **Hunting Query** (`DetectPortMisuseByAnomalyHunting`) into a single `_Im_NetworkSession` lookup filtered by `directLookback` to resolve Kusto `CRT0013` semantic pass visitor limit errors. |
| 3.2.3       | 09-11-2026                     | Updated **Parser** `NetworkSessionEssentialsCustomParser` to include a fallback empty schema when optional custom summary tables are not present in the workspace. |
| 3.2.2       | 25-10-2026                     | Added 6 Microsoft Defender XDR custom detections for ASIM Network Session analytics rules and packaged V3.1 solution. |
| 3.0.13      | 16-09-2026                     | Added  NetworkSessionEssentialsCustomParser to parse and normalize the tables used in dependent Security Content. Updated Workbooks and Analytic rules to use parser. |
| 3.0.12      | 02-09-2026                     | Added **Summarize Data for Network Session Essentials using log ingestion API** Playbook |
| 3.0.11      | 24-03-2026                     | Bump solution version and Updated links to remove review.learn.                                 |
| 3.0.10      | 14-02-2026                     | Updated links to remove review.learn.                                 |
| 3.0.9       | 06-02-2026                     | Updated the relevant techniques in the **hunting queries**.	       |
| 3.0.8       | 23-09-2025                     | Removed duplicate and redundant query blocks that previously handled different eps ranges, reducing code complexity and improving maintainability.
| 3.0.7       | 4-07-2025                      | Summary rules added and updated requiredDataConnectors.			       |
| 3.0.6       | 15-04-2025                     | Updated **Analytic Rule** NetworkPortSweepFromExternalNetwork.			       |
| 3.0.5       | 12-12-2024                     | Added IllumioSaaS solution in a domain solution list			       |
| 3.0.4       | 03-06-2024                     | Added missing AMA **Data Connector** reference in **Analytical rule** and **Hunting Query**.             |
| 3.0.3       | 12-03-2024                     | Added 3 new **Hunting Queries** and 2 new **Analytic Rules**.          |
| 3.0.2       | 07-02-2024                     | Updated **Analytic Rule** (DetectPortMisuseByAnomalyBasedDetection). <br/> Updated  Solution description. |
| 3.0.1       | 02-01-2024                     | Tagged for dependent solutions for deployment.                         |
| 3.0.0       | 24-07-2023                     | Updated ApiVersion for **Watchlist**.                                  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

