# Web Session Essentials

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Web Session Essentials Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Networking |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2023-06-29 |
| **Last Updated** | 2026-10-28 |
| **Solution Folder** | [Web Session Essentials](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Web%20Session%20Essentials) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-websession-domain) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [PaloAlto-PAN-OS](paloalto-pan-os.md), [SquidProxy](squidproxy.md), [Vectra AI Stream](vectra-ai-stream.md), zscaler1579058425289.zscaler_internet_access_mss |

Web Session Essentials is a [domain solution](https://learn.microsoft.com/azure/sentinel/sentinel-solutions-catalog#domain-solutions) and does not include any data connectors. The content in this solution requires one of the product solutions below, as well as any other connector or data source normalized to the [ASIM](https://aka.ms/AboutASIM).

For details on the required solutions, see the [Pre-requisites](#pre-requisites) section below.

**Recommendation :-**

It is highly recommended to use the **SummarizeWebSessionData** logic app playbook provided with this solution as it will significantly improve the performance of the Workbook, Analytic rules & Hunting queries.
 **NOTE: This solution includes the playbook SummarizeWebSessionData, which uses the legacy HTTP data collector API to ingest data. Since that API is about to be deprecated, we recommend using the SummarizeWebSessionData_logingestion playbook instead.**

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **3 other solution(s)**:

| Solution |
|:---------|
| [PaloAlto-PAN-OS](paloalto-pan-os.md) |
| [SquidProxy](squidproxy.md) |
| [Vectra AI Stream](vectra-ai-stream.md) |

## Data Connectors

**This solution does not include its own data connectors** but uses connectors from dependency solutions:

- [AI Vectra Stream via Legacy Agent](../connectors/aivectrastream.md) *(dependency on [Vectra AI Stream](vectra-ai-stream.md))*
- [[Deprecated] Palo Alto Networks (Firewall) via Legacy Agent](../connectors/paloaltonetworks.md) *(dependency on [PaloAlto-PAN-OS](paloalto-pan-os.md))*
- [[Deprecated] Palo Alto Networks (Firewall) via AMA](../connectors/paloaltonetworksama.md) *(dependency on [PaloAlto-PAN-OS](paloalto-pan-os.md))*
- [[Deprecated] Squid Proxy](../connectors/squidproxy.md) *(dependency on [SquidProxy](squidproxy.md))*
- [[Recommended] Vectra AI Stream via AMA](../connectors/vectrastreamama.md) *(dependency on [Vectra AI Stream](vectra-ai-stream.md))*

## Tables Used

This solution queries **5 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) | Workbooks |
| [`WebSession_Summarized_DstIPV1_CL`](../tables/websession-summarized-dstipv1-cl.md) | Analytics, Custom Detection, Playbooks, Workbooks |
| [`WebSession_Summarized_SrcIPV1_CL`](../tables/websession-summarized-srcipv1-cl.md) | Analytics, Custom Detection, Playbooks, Workbooks |
| [`WebSession_Summarized_SrcInfoV1_CL`](../tables/websession-summarized-srcinfov1-cl.md) | Analytics, Custom Detection, Playbooks, Workbooks |
| [`WebSession_Summarized_ThreatInfoV1_CL`](../tables/websession-summarized-threatinfov1-cl.md) | Analytics, Custom Detection, Playbooks, Workbooks |

### Internal Tables

The following **7 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`Anomalies`](../tables/anomalies.md) | Analytics, Custom Detection |
| [`SecurityAlert`](../tables/securityalert.md) | Workbooks |
| [`Watchlist`](../tables/watchlist.md) | Analytics, Custom Detection |
| [`WebSession_Summarized_DstIP_CL`](../tables/websession-summarized-dstip-cl.md) | Analytics, Custom Detection, Playbooks (writes), Workbooks |
| [`WebSession_Summarized_SrcIP_CL`](../tables/websession-summarized-srcip-cl.md) | Analytics, Custom Detection, Playbooks (writes), Workbooks |
| [`WebSession_Summarized_SrcInfo_CL`](../tables/websession-summarized-srcinfo-cl.md) | Analytics, Custom Detection, Playbooks (writes), Workbooks |
| [`WebSession_Summarized_ThreatInfo_CL`](../tables/websession-summarized-threatinfo-cl.md) | Analytics, Custom Detection, Playbooks (writes), Workbooks |

## Content Items

This solution includes **43 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 15 |
| Custom Detection | 15 |
| Hunting Queries | 9 |
| Playbooks | 2 |
| Workbooks | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Detect Local File Inclusion(LFI) in web requests (ASIM Web Session)](../content/web-session-essentials-detect-local-file-inclusion-lfi-in-web-requests-asim-web-session-7bb55d05-ef39-4a40-8079-0bc3c05e7881-a7ad6ac3.md) | High | InitialAccess, Execution | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) |
| [Detect URLs containing known malicious keywords or commands (ASIM Web Session)](../content/web-session-essentials-detect-urls-containing-known-malicious-keywords-or-commands-asim-web-session-32c08696-2e37-4730-86f8-97d9c8b184c9-e787b1ad.md) | High | InitialAccess, CommandAndControl | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) |
| [Detect instances of multiple client errors occurring within a brief period of time (ASIM Web Session)](../content/web-session-essentials-detect-instances-of-multiple-client-errors-occurring-within-a-brief-period-of-tim-faa40333-1e8b-40cc-a003-51ae41fa886f-81de3667.md) | Medium | InitialAccess, CommandAndControl | - |
| [Detect instances of multiple server errors occurring within a brief period of time (ASIM Web Session)](../content/web-session-essentials-detect-instances-of-multiple-server-errors-occurring-within-a-brief-period-of-tim-a59ba76c-0205-4966-948e-3d5640140688-c9557003.md) | Medium | InitialAccess, Impact | - |
| [Detect known risky user agents (ASIM Web Session)](../content/web-session-essentials-detect-known-risky-user-agents-asim-web-session-6a4dbcf8-f5e2-4b33-b34f-2db6487613f0-02ac6657.md) | Medium | InitialAccess, CommandAndControl | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) |
| [Detect potential file enumeration activity (ASIM Web Session)](../content/web-session-essentials-detect-potential-file-enumeration-activity-asim-web-session-b3731ce1-1f04-47c4-95c2-9827408c4375-a932da88.md) | Medium | Discovery, CommandAndControl, CredentialAccess | - |
| [Detect potential presence of a malicious file with a double extension (ASIM Web Session)](../content/web-session-essentials-detect-potential-presence-of-a-malicious-file-with-a-double-extension-asim-web-se-6a71687f-00cf-44d3-93fc-8cbacc7b5615-3eb819c9.md) | Medium | DefenseEvasion, Persistence, CommandAndControl | - |
| [Detect presence of private IP addresses in URLs (ASIM Web Session)](../content/web-session-essentials-detect-presence-of-private-ip-addresses-in-urls-asim-web-session-e3a7722a-e099-45a9-9afb-6618e8f05405-224cd172.md) | Medium | Exfiltration, CommandAndControl | - |
| [Detect presence of uncommon user agents in web requests (ASIM Web Session)](../content/web-session-essentials-detect-presence-of-uncommon-user-agents-in-web-requests-asim-web-session-2d50d937-d7f2-4c05-b151-9af7f9ec747e-f39e98ed.md) | Medium | InitialAccess | [`WebSession_Summarized_DstIPV1_CL`](../tables/websession-summarized-dstipv1-cl.md)<br>[`WebSession_Summarized_SrcIPV1_CL`](../tables/websession-summarized-srcipv1-cl.md)<br>[`WebSession_Summarized_SrcInfoV1_CL`](../tables/websession-summarized-srcinfov1-cl.md)<br>[`WebSession_Summarized_ThreatInfoV1_CL`](../tables/websession-summarized-threatinfov1-cl.md)<br>*Internal use:*<br>[`WebSession_Summarized_DstIP_CL`](../tables/websession-summarized-dstip-cl.md)<br>[`WebSession_Summarized_SrcIP_CL`](../tables/websession-summarized-srcip-cl.md)<br>[`WebSession_Summarized_SrcInfo_CL`](../tables/websession-summarized-srcinfo-cl.md)<br>[`WebSession_Summarized_ThreatInfo_CL`](../tables/websession-summarized-threatinfo-cl.md) |
| [Detect requests for an uncommon resources on the web (ASIM Web Session)](../content/web-session-essentials-detect-requests-for-an-uncommon-resources-on-the-web-asim-web-session-c99cf650-c53b-4c4c-9671-7d7500191a10-6c125d61.md) | Low | CommandAndControl | - |
| [Detect threat information in web requests (ASIM Web Session)](../content/web-session-essentials-detect-threat-information-in-web-requests-asim-web-session-7d2ed1c7-da26-45fd-b4ea-b6f2bbeccea7-0bd0a85e.md) | High | InitialAccess | - |
| [Detect unauthorized data transfers using timeseries anomaly (ASIM Web Session)](../content/web-session-essentials-detect-unauthorized-data-transfers-using-timeseries-anomaly-asim-web-session-5965d3e7-8ed0-477c-9b42-e75d9237fab0-8fc606c8.md) | Medium | Exfiltration | [`WebSession_Summarized_DstIPV1_CL`](../tables/websession-summarized-dstipv1-cl.md)<br>[`WebSession_Summarized_SrcIPV1_CL`](../tables/websession-summarized-srcipv1-cl.md)<br>[`WebSession_Summarized_SrcInfoV1_CL`](../tables/websession-summarized-srcinfov1-cl.md)<br>[`WebSession_Summarized_ThreatInfoV1_CL`](../tables/websession-summarized-threatinfov1-cl.md)<br>*Internal use:*<br>[`Anomalies`](../tables/anomalies.md)<br>[`WebSession_Summarized_DstIP_CL`](../tables/websession-summarized-dstip-cl.md)<br>[`WebSession_Summarized_SrcIP_CL`](../tables/websession-summarized-srcip-cl.md)<br>[`WebSession_Summarized_SrcInfo_CL`](../tables/websession-summarized-srcinfo-cl.md)<br>[`WebSession_Summarized_ThreatInfo_CL`](../tables/websession-summarized-threatinfo-cl.md) |
| [Detect web requests to potentially harmful files (ASIM Web Session)](../content/web-session-essentials-detect-web-requests-to-potentially-harmful-files-asim-web-session-c6608467-3678-45fe-b038-b590ce6d00fb-170f0dec.md) | Medium | InitialAccess, Persistence, Execution | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) |
| [Identify instances where a single source is observed using multiple user agents (ASIM Web Session)](../content/web-session-essentials-identify-instances-where-a-single-source-is-observed-using-multiple-user-agents-a-813ccf3b-0321-4622-b0bc-63518fd14454-4eaea7cb.md) | Medium | InitialAccess, CredentialAccess | - |
| [The download of potentially risky files from the Discord Content Delivery Network (CDN) (ASIM Web Session)](../content/web-session-essentials-the-download-of-potentially-risky-files-from-the-discord-content-delivery-network-b7fe8f27-7010-404b-aec5-6e5245cea580-7bb8623e.md) | Medium | CommandAndControl | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Detect Local File Inclusion(LFI) in web requests (ASIM Web Session)](../content/web-session-essentials-detect-local-file-inclusion-lfi-in-web-requests-asim-web-session-xdr-7bb55d05-ef39-4a40-8079-0bc3c05e7881-ebaecfae.md) | 'LFI vulnerabilities allow an attacker to read (and sometimes execute) files on the victim machine. ... | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) *(read)* |
| [Detect URLs containing known malicious keywords or commands (ASIM Web Session)](../content/web-session-essentials-detect-urls-containing-known-malicious-keywords-or-commands-asim-web-session-xdr-32c08696-2e37-4730-86f8-97d9c8b184c9-01fc4a8b.md) | 'The utilization of system commands or functions in the request URL may suggest that an attacker is ... | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) *(read)* |
| [Detect instances of multiple client errors occurring within a brief period of time (ASIM Web Session)](../content/web-session-essentials-detect-instances-of-multiple-client-errors-occurring-within-a-brief-period-of-xdr-faa40333-1e8b-40cc-a003-51ae41fa886f-38df6089.md) | 'This detection mechanism identifies situations where multiple client errors originate from a single... | - |
| [Detect instances of multiple server errors occurring within a brief period of time (ASIM Web Session)](../content/web-session-essentials-detect-instances-of-multiple-server-errors-occurring-within-a-brief-period-of-xdr-a59ba76c-0205-4966-948e-3d5640140688-edbe4145.md) | 'This detection mechanism identifies situations where multiple server errors originate from a single... | - |
| [Detect known risky user agents (ASIM Web Session)](../content/web-session-essentials-detect-known-risky-user-agents-asim-web-session-xdr-6a4dbcf8-f5e2-4b33-b34f-2db6487613f0-26321df0.md) | 'This rule is designed to flag web requests that contain a user agent header that is recognized as m... | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) *(read)* |
| [Detect potential file enumeration activity (ASIM Web Session)](../content/web-session-essentials-detect-potential-file-enumeration-activity-asim-web-session-xdr-b3731ce1-1f04-47c4-95c2-9827408c4375-9127a5d2.md) | 'This detection method identifies potential cases of file enumeration activity. The query is designe... | - |
| [Detect potential presence of a malicious file with a double extension (ASIM Web Session)](../content/web-session-essentials-detect-potential-presence-of-a-malicious-file-with-a-double-extension-asim-we-xdr-6a71687f-00cf-44d3-93fc-8cbacc7b5615-57597964.md) | 'Double extension vulnerability is a significant concern in file uploads, as it can lead to various ... | - |
| [Detect presence of private IP addresses in URLs (ASIM Web Session)](../content/web-session-essentials-detect-presence-of-private-ip-addresses-in-urls-asim-web-session-xdr-e3a7722a-e099-45a9-9afb-6618e8f05405-ba2cc5ad.md) | 'This rule identifies requests made to atypical URLs, as malware can exploit IP addresses for commun... | - |
| [Detect presence of uncommon user agents in web requests (ASIM Web Session)](../content/web-session-essentials-detect-presence-of-uncommon-user-agents-in-web-requests-asim-web-session-xdr-2d50d937-d7f2-4c05-b151-9af7f9ec747e-91070791.md) | 'This rule assists in detecting rare user agents, which may indicate web browsing activity by an unc... | [`WebSession_Summarized_DstIPV1_CL`](../tables/websession-summarized-dstipv1-cl.md) *(read)*<br>[`WebSession_Summarized_SrcIPV1_CL`](../tables/websession-summarized-srcipv1-cl.md) *(read)*<br>[`WebSession_Summarized_SrcInfoV1_CL`](../tables/websession-summarized-srcinfov1-cl.md) *(read)*<br>[`WebSession_Summarized_ThreatInfoV1_CL`](../tables/websession-summarized-threatinfov1-cl.md) *(read)*<br>*Internal use:*<br>[`WebSession_Summarized_DstIP_CL`](../tables/websession-summarized-dstip-cl.md) *(read)*<br>[`WebSession_Summarized_SrcIP_CL`](../tables/websession-summarized-srcip-cl.md) *(read)*<br>[`WebSession_Summarized_SrcInfo_CL`](../tables/websession-summarized-srcinfo-cl.md) *(read)*<br>[`WebSession_Summarized_ThreatInfo_CL`](../tables/websession-summarized-threatinfo-cl.md) *(read)* |
| [Detect requests for an uncommon resources on the web (ASIM Web Session)](../content/web-session-essentials-detect-requests-for-an-uncommon-resources-on-the-web-asim-web-session-xdr-c99cf650-c53b-4c4c-9671-7d7500191a10-97c8316b.md) | 'This detection mechanism examines connections made to a domain where only a single file is requeste... | - |
| [Detect threat information in web requests (ASIM Web Session)](../content/web-session-essentials-detect-threat-information-in-web-requests-asim-web-session-xdr-7d2ed1c7-da26-45fd-b4ea-b6f2bbeccea7-ef722dbd.md) | 'This rule would generate an alert if EvenSeverity is 'High' or 'ThreatRiskLevel' or 'ThreatOriginal... | - |
| [Detect unauthorized data transfers using timeseries anomaly (ASIM Web Session)](../content/web-session-essentials-detect-unauthorized-data-transfers-using-timeseries-anomaly-asim-web-session-xdr-5965d3e7-8ed0-477c-9b42-e75d9237fab0-0e99c7e0.md) | 'This query utilizes built-in KQL anomaly detection algorithms to identify anomalous data transfers ... | [`WebSession_Summarized_DstIPV1_CL`](../tables/websession-summarized-dstipv1-cl.md) *(read)*<br>[`WebSession_Summarized_SrcIPV1_CL`](../tables/websession-summarized-srcipv1-cl.md) *(read)*<br>[`WebSession_Summarized_SrcInfoV1_CL`](../tables/websession-summarized-srcinfov1-cl.md) *(read)*<br>[`WebSession_Summarized_ThreatInfoV1_CL`](../tables/websession-summarized-threatinfov1-cl.md) *(read)*<br>*Internal use:*<br>[`Anomalies`](../tables/anomalies.md) *(read)*<br>[`WebSession_Summarized_DstIP_CL`](../tables/websession-summarized-dstip-cl.md) *(read)*<br>[`WebSession_Summarized_SrcIP_CL`](../tables/websession-summarized-srcip-cl.md) *(read)*<br>[`WebSession_Summarized_SrcInfo_CL`](../tables/websession-summarized-srcinfo-cl.md) *(read)*<br>[`WebSession_Summarized_ThreatInfo_CL`](../tables/websession-summarized-threatinfo-cl.md) *(read)* |
| [Detect web requests to potentially harmful files (ASIM Web Session)](../content/web-session-essentials-detect-web-requests-to-potentially-harmful-files-asim-web-session-xdr-c6608467-3678-45fe-b038-b590ce6d00fb-b0ce0106.md) | 'This rule detects web requests made to URLs containing file types such as .ps1, .bat, .vbs,.scr etc... | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) *(read)* |
| [Identify instances where a single source is observed using multiple user agents (ASIM Web Session)](../content/web-session-essentials-identify-instances-where-a-single-source-is-observed-using-multiple-user-agen-xdr-813ccf3b-0321-4622-b0bc-63518fd14454-84b6394e.md) | 'This detection mechanism identifies requests originating from a single source within a brief time p... | - |
| [The download of potentially risky files from the Discord Content Delivery Network (CDN) (ASIM Web Session)](../content/web-session-essentials-the-download-of-potentially-risky-files-from-the-discord-content-delivery-net-xdr-b7fe8f27-7010-404b-aec5-6e5245cea580-2063e83c.md) | 'This detection mechanism identifies instances where requests are made to Discord CDN addresses for ... | *Internal use:*<br>[`Watchlist`](../tables/watchlist.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Beaconing traffic based on common user agents visiting limited number of domains (ASIM Web Session)](../content/web-session-essentials-beaconing-traffic-based-on-common-user-agents-visiting-limited-number-of-domains--8ece8108-7bf7-4571-8f32-ebfd92a6b1ad-b2fd36bc.md) | CommandAndControl | - |
| [Detect IPAddress in the requested URL (ASIM Web Session)](../content/web-session-essentials-detect-ipaddress-in-the-requested-url-asim-web-session-e8adb0d9-c4fa-4557-97d0-cb9e221a63b2-2eac378f.md) | Exfiltration, CommandAndControl | - |
| [Detect Kali Linux UserAgent (ASIM Web Session)](../content/web-session-essentials-detect-kali-linux-useragent-asim-web-session-05f5cccd-ee93-4293-b7ad-05820aaa54a4-b7bc92d8.md) | Execution | - |
| [Detect threat information in web requests (ASIM Web Session)](../content/web-session-essentials-detect-threat-information-in-web-requests-asim-web-session-6e813653-df72-4b14-954e-5619d1b6d586-0533fc68.md) | InitialAccess | - |
| [Empty User Agent Detected (ASIM Web Session)](../content/web-session-essentials-empty-user-agent-detected-asim-web-session-69e53015-a309-4a8f-a94d-df61a9217e2f-e68ea0a6.md) | InitialAccess | - |
| [Excessive number of forbidden requests detected (ASIM Web Session)](../content/web-session-essentials-excessive-number-of-forbidden-requests-detected-asim-web-session-43c2832e-6c01-4dc1-bd9e-bc3f330c2b31-62e59fca.md) | Persistence, CredentialAccess | - |
| [Potential beaconing detected (ASIM Web Session)](../content/web-session-essentials-potential-beaconing-detected-asim-web-session-6338ca43-ae7c-4a91-9fe4-0f1ad4edf4a5-7f1aedf8.md) | CommandAndControl | - |
| [Potential beaconing detected - Similar sent bytes (ASIM Web Session)](../content/web-session-essentials-potential-beaconing-detected-similar-sent-bytes-asim-web-session-75929222-fee5-4f97-a2cc-cb6f29444385-cd842e58.md) | CommandAndControl | - |
| [Request from bots and crawlers (ASIM Web Session)](../content/web-session-essentials-request-from-bots-and-crawlers-asim-web-session-b653c2e0-ae0f-490b-9b2e-836858d28976-9673d4d5.md) | InitialAccess | - |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [WebSessionEssentials](../content/web-session-essentials-websessionessentials-73073115.md) | - | [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md)<br>[`WebSession_Summarized_DstIPV1_CL`](../tables/websession-summarized-dstipv1-cl.md)<br>[`WebSession_Summarized_SrcIPV1_CL`](../tables/websession-summarized-srcipv1-cl.md)<br>[`WebSession_Summarized_SrcInfoV1_CL`](../tables/websession-summarized-srcinfov1-cl.md)<br>[`WebSession_Summarized_ThreatInfoV1_CL`](../tables/websession-summarized-threatinfov1-cl.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`WebSession_Summarized_DstIP_CL`](../tables/websession-summarized-dstip-cl.md)<br>[`WebSession_Summarized_SrcIP_CL`](../tables/websession-summarized-srcip-cl.md)<br>[`WebSession_Summarized_SrcInfo_CL`](../tables/websession-summarized-srcinfo-cl.md)<br>[`WebSession_Summarized_ThreatInfo_CL`](../tables/websession-summarized-threatinfo-cl.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Summarize Web Session Data using Log Ingestion API](../content/web-session-essentials-summarize-web-session-data-using-log-ingestion-api-21e4f7be.md) | The 'SummarizeWebSessionData' Playbook helps with summarizing the Web Session logs and ingesting the... | [`WebSession_Summarized_DstIPV1_CL`](../tables/websession-summarized-dstipv1-cl.md) *(read)*<br>[`WebSession_Summarized_SrcIPV1_CL`](../tables/websession-summarized-srcipv1-cl.md) *(read)*<br>[`WebSession_Summarized_SrcInfoV1_CL`](../tables/websession-summarized-srcinfov1-cl.md) *(read)*<br>[`WebSession_Summarized_ThreatInfoV1_CL`](../tables/websession-summarized-threatinfov1-cl.md) *(read)* |
| [[Deprecated] Summarize Web Session Data](../content/web-session-essentials-[deprecated]-summarize-web-session-data-eff20266.md) | The 'SummarizeWebSessionData' Playbook helps with summarizing the Web Session logs and ingesting the... | *Internal use:*<br>[`WebSession_Summarized_DstIP_CL`](../tables/websession-summarized-dstip-cl.md) *(read/write)*<br>[`WebSession_Summarized_SrcIP_CL`](../tables/websession-summarized-srcip-cl.md) *(read/write)*<br>[`WebSession_Summarized_SrcInfo_CL`](../tables/websession-summarized-srcinfo-cl.md) *(read/write)*<br>[`WebSession_Summarized_ThreatInfo_CL`](../tables/websession-summarized-threatinfo-cl.md) *(read/write)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [WebSessionEssentialsCustomParser](../parsers/websessionessentialscustomparser.md) | - | [`WebSession_Summarized_DstIPV1_CL`](../tables/websession-summarized-dstipv1-cl.md) *(read)*<br>[`WebSession_Summarized_SrcIPV1_CL`](../tables/websession-summarized-srcipv1-cl.md) *(read)*<br>[`WebSession_Summarized_SrcInfoV1_CL`](../tables/websession-summarized-srcinfov1-cl.md) *(read)*<br>[`WebSession_Summarized_ThreatInfoV1_CL`](../tables/websession-summarized-threatinfov1-cl.md) *(read)*<br>*Internal use:*<br>[`WebSession_Summarized_DstIP_CL`](../tables/websession-summarized-dstip-cl.md) *(read)*<br>[`WebSession_Summarized_SrcIP_CL`](../tables/websession-summarized-srcip-cl.md) *(read)*<br>[`WebSession_Summarized_SrcInfo_CL`](../tables/websession-summarized-srcinfo-cl.md) *(read)*<br>[`WebSession_Summarized_ThreatInfo_CL`](../tables/websession-summarized-threatinfo-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                            |
|-------------|--------------------------------|-----------------------------------------------|
| 3.2.2       | 25-10-2026                     | Added Defender XDR **Custom Detections** and **XDR Workbooks** for Sentinel to Defender XDR migration. |
| 3.0.5       | 11-09-2026                     | Added  WebSessionEssentialsCustomParser to parse and normalize the tables used in dependent Security Content. |
| 3.0.4       | 02-09-2026                     | Added Summarize Web Session Data using Log Ingestion API **Playbook** |
| 3.0.3       | 06-06-2024                     | Updated Entity Mapping **Analytic Rule** CommandInURL.yaml 	                       |
| 3.0.2       | 31-01-2024                     | Updated the solution to fix **Analytic Rules** deployment issue     |
| 3.0.1       | 02-01-2024                     | Tagged for dependent Solutions for deployment |
| 3.0.0       | 11-09-2023                     | Initial Solution Release                      |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

