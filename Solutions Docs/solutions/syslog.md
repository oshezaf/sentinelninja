# Syslog solution for Sentinel

*Solution: Syslog*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Syslog Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | IT Operations |
| **Version** | 3.2.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-23 |
| **Last Updated** | 2026-10-26 |
| **Solution Folder** | [Syslog](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Syslog) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-syslog) · Popularity: 🔵 Medium (66%) |

The Syslog solution allows you to ingest events from applications or appliances that generate and can forward logs in the Syslog format to a Syslog Forwarder. The Agent for Linux is then able to forward these logs to the Log Analytics/Microsoft Sentinel workspace.

Installing this solution will deploy two data connectors,

1. **Syslog via AMA** - This data connector helps in ingesting syslog messages into your Log Analytics Workspace using the new Azure Monitor Agent. Learn more about ingesting using the new Azure Monitor Agent [here](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-syslog). Microsoft recommends using this Data Connector.

2. **Syslog via Legacy Agent** - This data connector helps in ingesting syslog messages into your Log Analytics Workspace using the legacy Log Analytics agent.

<P>**NOTE**: After the solution is installed, Microsoft recommends configuring and leveraging the Syslog via AMA connector for log ingestion. Legacy connector uses the Log Analytics agent, which is about to be deprecated by **Aug 31, 2024,** and thus should only be installed where AMA is not supported.</p>

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **2 data connector(s)**:

- [Syslog via Legacy Agent](../connectors/syslog.md)
- [Syslog via AMA](../connectors/syslogama.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`Syslog`](../tables/syslog.md) | [Syslog via AMA](../connectors/syslogama.md), [Syslog via Legacy Agent](../connectors/syslog.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |

## Content Items

This solution includes **27 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Hunting Queries | 9 |
| Analytic Rules | 7 |
| Custom Detection | 7 |
| Workbooks | 2 |
| Defender Workbook | 2 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Failed logon attempts in authpriv](../content/syslog-failed-logon-attempts-in-authpriv-e7ec9fa6-e7f7-41ed-a34b-b956837a3ee6-eb207cad.md) | Medium | CredentialAccess | [`Syslog`](../tables/syslog.md) |
| [NRT Squid proxy events related to mining pools](../content/syslog-nrt-squid-proxy-events-related-to-mining-pools-dd03057e-4347-4853-bf1e-2b2d21eb4e59-bc48dba2.md) | Low | CommandAndControl | [`Syslog`](../tables/syslog.md) |
| [SFTP File transfer above threshold](../content/syslog-sftp-file-transfer-above-threshold-bb6a74c8-889d-4c6e-8412-7d5efe33f4ed-7f06d2d2.md) | Medium | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [SFTP File transfer folder count above threshold](../content/syslog-sftp-file-transfer-folder-count-above-threshold-7355434e-09d5-4401-b56d-e03e9379dfb1-648b0cfd.md) | Medium | Exfiltration | [`Syslog`](../tables/syslog.md) |
| [SSH - Potential Brute Force](../content/syslog-ssh-potential-brute-force-e1ce0eab-10d1-4aae-863f-9a383345ba88-08e1a5a9.md) | Low | CredentialAccess | [`Syslog`](../tables/syslog.md) |
| [Squid proxy events for ToR proxies](../content/syslog-squid-proxy-events-for-tor-proxies-90d3f6ec-80fb-48e0-9937-2c70c9df9bad-1bd82f05.md) | Low | CommandAndControl | [`Syslog`](../tables/syslog.md) |
| [Squid proxy events related to mining pools](../content/syslog-squid-proxy-events-related-to-mining-pools-80733eb7-35b2-45b6-b2b8-3c51df258206-05fb1303.md) | Low | CommandAndControl | [`Syslog`](../tables/syslog.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Failed logon attempts in authpriv](../content/syslog-failed-logon-attempts-in-authpriv-xdr-e7ec9fa6-e7f7-41ed-a34b-b956837a3ee6-9cd7bbc4.md) | 'Identifies failed logon attempts from unknown users in Syslog authpriv logs. The unknown user means... | [`Syslog`](../tables/syslog.md) *(read)* |
| [NRT Squid proxy events related to mining pools](../content/syslog-nrt-squid-proxy-events-related-to-mining-pools-xdr-dd03057e-4347-4853-bf1e-2b2d21eb4e59-2e6291c3.md) | 'Checks for Squid proxy events in Syslog associated with common mining pools .This query presumes th... | [`Syslog`](../tables/syslog.md) *(read)* |
| [SFTP File transfer above threshold](../content/syslog-sftp-file-transfer-above-threshold-xdr-bb6a74c8-889d-4c6e-8412-7d5efe33f4ed-df2c2c95.md) | 'Identifies SFTP File Transfers above certain threshold in a 15min time period. It requires SFTP VER... | [`Syslog`](../tables/syslog.md) *(read)* |
| [SFTP File transfer folder count above threshold](../content/syslog-sftp-file-transfer-folder-count-above-threshold-xdr-7355434e-09d5-4401-b56d-e03e9379dfb1-feefef4f.md) | 'Identifies SFTP File Transfers with distinct folder count above certain threshold in a 15min time p... | [`Syslog`](../tables/syslog.md) *(read)* |
| [SSH - Potential Brute Force](../content/syslog-ssh-potential-brute-force-xdr-e1ce0eab-10d1-4aae-863f-9a383345ba88-622d024c.md) | 'Identifies an IP address that had 15 failed attempts to sign in via SSH in a 4 hour block during a ... | [`Syslog`](../tables/syslog.md) *(read)* |
| [Squid proxy events for ToR proxies](../content/syslog-squid-proxy-events-for-tor-proxies-xdr-90d3f6ec-80fb-48e0-9937-2c70c9df9bad-581b8b35.md) | 'Check for Squid proxy events associated with common ToR proxies. This query presumes the default sq... | [`Syslog`](../tables/syslog.md) *(read)* |
| [Squid proxy events related to mining pools](../content/syslog-squid-proxy-events-related-to-mining-pools-xdr-80733eb7-35b2-45b6-b2b8-3c51df258206-715ff51b.md) | 'Checks for Squid proxy events in Syslog associated with common mining pools. This query presumes th... | [`Syslog`](../tables/syslog.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Crypto currency miners EXECVE](../content/syslog-crypto-currency-miners-execve-1ef1c38f-26dd-4e28-b884-5b3665352648-c1378546.md) | Persistence, Execution | [`Syslog`](../tables/syslog.md) |
| [Editing Linux scheduled tasks through Crontab](../content/syslog-editing-linux-scheduled-tasks-through-crontab-6f0f1821-5981-408a-930b-8b2ca60e9e6c-5de4e857.md) | Persistence, Execution | [`Syslog`](../tables/syslog.md) |
| [Linux scheduled task Aggregation](../content/syslog-linux-scheduled-task-aggregation-eb09da09-6f6c-4502-bf74-f7b9f1343539-ae42cc38.md) | Persistence, Execution | [`Syslog`](../tables/syslog.md) |
| [Rare process running on a Linux host](../content/syslog-rare-process-running-on-a-linux-host-d0ae35df-0eaf-491f-b23e-8190e4f3ffe9-bece04a6.md) | Execution, Persistence | [`Syslog`](../tables/syslog.md) |
| [SCX Execute RunAs Providers](../content/syslog-scx-execute-runas-providers-0d298a1d-1a08-4f4b-8b28-687bfe0012e8-bc82896d.md) | InitialAccess, Execution | [`Syslog`](../tables/syslog.md) |
| [Squid commonly abused TLDs](../content/syslog-squid-commonly-abused-tlds-7aaa7675-1580-47d8-a404-039cb7284279-58ed2cc3.md) | CommandAndControl | [`Syslog`](../tables/syslog.md) |
| [Squid data volume timeseries anomalies](../content/syslog-squid-data-volume-timeseries-anomalies-e472c490-4792-4f12-8b6b-6ab3e0404d35-8dc40325.md) | CommandAndControl, Exfiltration | [`Syslog`](../tables/syslog.md) |
| [Squid malformed requests](../content/syslog-squid-malformed-requests-edbeec9f-86b9-475d-8a42-cc7b95ad2baa-73064f82.md) | Discovery | [`Syslog`](../tables/syslog.md) |
| [Suspicious crytocurrency mining related threat activity detected](../content/syslog-suspicious-crytocurrency-mining-related-threat-activity-detected-005d6e3c-7453-46f6-aef3-f59695594545-4f6cf014.md) | DefenseEvasion | [`Syslog`](../tables/syslog.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Linux machines](../content/syslog-linux-machines-dbc62aa1.md) | Gain insights into your workspaces' Linux machines by connecting Microsoft Sentinel and using the logs to gather insights around Linux events and errors. | [`Syslog`](../tables/syslog.md) |
| [SyslogConnectorsOverviewWorkbook](../content/syslog-syslogconnectorsoverviewworkbook-1e6251c7.md) | - | - |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [LinuxMachines](../content/syslog-linuxmachines-86af6d5b-c5cd-520c-a27a-e0a19411bf1d-bf8ccb95.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |
| [SyslogConnectorsOverviewWorkbook](../content/syslog-syslogconnectorsoverviewworkbook-e14e2fbc-6027-525d-9941-45e1e7fc5a14-d86d88b7.md) | - | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 |
|-------------|--------------------------------|--------------------------------------------------------------------|
| 3.2.3       | 25-10-2026                     | Inlined `let DomainList = dynamic([...])` into `where Domain has_any (...)` in **Defender XDR Custom Detection** `NRT_squid_events_for_mining_pools.yaml` so Continuous (`PT0S`) rule enablement succeeds in the Defender XDR NRT streaming engine. |
| 3.2.2       | 19-10-2026                     | Restored `DeployParser` parameter and `Parser` resource deployment condition for the two workspace function **Parsers** alongside the seven disabled **Defender XDR Custom Detections** and two **Defender Workbooks** so Content Hub installation and multi-workspace deployment succeed. |
| 3.2.1       | 14-10-2026                     | Added seven disabled **Defender XDR Custom Detections**, including an hourly (`PT1H`) scheduled approximation of the source NRT mining-pool rule with unspecified engine-managed lookback, and two converted **Defender Workbooks** with mandatory workspace-function dependencies for the Syslog overview. Offline content validation passed; runtime, NRT parity, workbook UI and provider acceptance remain unverified. |
| 3.1.2       | 12-10-2026                     |  Added seven disabled **Defender XDR Custom Detections** converted from Syslog **Analytic Rules**, with source provenance. Offline structural validation passed; runtime validation was not performed.  |
| 3.0.7       | 04-11-2024                     |  Updated the Syslog **Data Connector** template to latest version  |
| 3.0.6       | 01-08-2024                     |  Updated **Analytic rules** for entity mappings and parameter for parser function  |
| 3.0.5       | 16-07-2024                     |  Added 2 new Workspace Function **Parsers** and a new **Workbook**       |
| 3.0.4       | 27-06-2024                     |  Updated Connectivity criteria query for **Data Connector**        |
| 3.0.3       | 10-04-2024                     |  Updated Entity Mappings **Analytic Rule** FailedLogonAttempts_UnknownUser.yaml    |
| 3.0.2       | 21-02-2024                     |  Addition of new Syslog AMA **Data Connector**                     |
| 3.0.1       | 01-02-2024                     |  **Hunting Queries** Description updated                           |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

