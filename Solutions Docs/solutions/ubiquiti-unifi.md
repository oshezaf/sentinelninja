# Ubiquiti UniFi

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Solutions/Ubiquiti%20UniFi/Data%20Connectors/Logo/ubiquiti.svg" alt="Ubiquiti UniFi Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Network |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-06-01 |
| **Last Updated** | 2026-10-29 |
| **Solution Folder** | [Ubiquiti UniFi](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Ubiquiti%20UniFi) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-ubiquitiunifi) · Rating: ★☆☆☆☆ 1.0/5 (1 ratings) · Popularity: 🔵 Medium (79%) |
| **Pre-requisites** | [CustomLogsAma](customlogsama.md) |

The [Ubiquiti UniFi](https://www.ui.com/) solution provides the capability to ingest [Ubiquiti UniFi firewall, dns, ssh, AP events](https://help.ui.com/hc/articles/204959834-UniFi-How-to-View-Log-Files) into Microsoft Sentinel.

 This solution is dependent on the Custom logs via AMA connector to collect the logs. The Custom logs solution will be installed as part of this solution installation.

 **NOTE**: Microsoft recommends installation of Custom logs via AMA Connector. Legacy connector uses the Log Analytics agent which were deprecated on **Aug 31, 2024.** Using MMA and AMA on same machine can cause log duplication and extra ingestion cost [more details](https://learn.microsoft.com/en-us/azure/sentinel/ama-migrate).

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [CustomLogsAma](customlogsama.md) |

## Data Connectors

This solution has **1 discovered data connector(s)⚠️** (not in Solution definition):

- [[Deprecated] Ubiquiti UniFi](../connectors/ubiquitiunifi.md) ⚠️

Connectors from dependency solutions:

- [Custom logs via AMA](../connectors/customlogsviaama.md) 🔶 *(dependency on [CustomLogsAma](customlogsama.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **17 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ApacheHTTPServer_CL`](../tables/apachehttpserver-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`JBossEvent_CL`](../tables/jbossevent-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`JuniperIDP_CL`](../tables/juniperidp-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`MarkLogicAudit_CL`](../tables/marklogicaudit-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`MongoDBAudit_CL`](../tables/mongodbaudit-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`NGINX_CL`](../tables/nginx-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`OracleWebLogicServer_CL`](../tables/oracleweblogicserver-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`PostgreSQL_CL`](../tables/postgresql-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`SecurityBridgeLogs_CL`](../tables/securitybridgelogs-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`SquidProxy_CL`](../tables/squidproxy-cl.md) 🔶 | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) | - | Analytics, Custom Detection |
| [`Tomcat_CL`](../tables/tomcat-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency), [[Deprecated] Ubiquiti UniFi](../connectors/ubiquitiunifi.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`VectraStream_CL`](../tables/vectrastream-cl.md) 🔶 | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`ZPA_CL`](../tables/zpa-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`meraki_CL`](../tables/meraki-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |
| [`vcenter_CL`](../tables/vcenter-cl.md) | [Custom logs via AMA](../connectors/customlogsviaama.md) (dependency) | - |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **33 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 10 |
| Custom Detection | 10 |
| Hunting Queries | 10 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Ubiquiti - Connection to known malicious IP or C2](../content/ubiquiti-unifi-ubiquiti-connection-to-known-malicious-ip-or-c2-db60ca0b-b668-439b-b889-b63b57ef20fb-badbf4fb.md) | Medium | Exfiltration, CommandAndControl | [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md)<br>[`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Large ICMP to external server](../content/ubiquiti-unifi-ubiquiti-large-icmp-to-external-server-6df85d74-e32f-4b71-80e5-bfe2af00be1c-7ddb3e88.md) | Medium | Exfiltration, CommandAndControl | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Possible connection to cryptominning pool](../content/ubiquiti-unifi-ubiquiti-possible-connection-to-cryptominning-pool-7feb3c32-2a11-4eb8-a2d7-e3792b31cb80-50d86ef3.md) | Medium | CommandAndControl | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - RDP from external source](../content/ubiquiti-unifi-ubiquiti-rdp-from-external-source-95d5ca9b-72c5-4b80-ad5c-b6401cdc5e08-2fdfabe6.md) | Medium | InitialAccess | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - SSH from external source](../content/ubiquiti-unifi-ubiquiti-ssh-from-external-source-0998a19d-8451-4cdd-8493-fc342816a197-6a7a7a6d.md) | Medium | InitialAccess | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Unknown MAC Joined AP](../content/ubiquiti-unifi-ubiquiti-unknown-mac-joined-ap-9757cee3-1a6c-4d8e-a968-3b7e48ded690-196f3c7f.md) | Medium | InitialAccess | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Unusual DNS connection](../content/ubiquiti-unifi-ubiquiti-unusual-dns-connection-14a23ded-7fb9-48ee-ba39-859517a49b51-9aaba436.md) | Medium | CommandAndControl | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Unusual FTP connection to external server](../content/ubiquiti-unifi-ubiquiti-unusual-ftp-connection-to-external-server-fd200125-9d57-4838-85ca-6430c63e4e5d-50cb0928.md) | Medium | Exfiltration, CommandAndControl | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Unusual traffic](../content/ubiquiti-unifi-ubiquiti-unusual-traffic-31e868c0-91d3-40eb-accc-3fa73aa96f8e-8875bc63.md) | Medium | CommandAndControl | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - connection to non-corporate DNS server](../content/ubiquiti-unifi-ubiquiti-connection-to-non-corporate-dns-server-fe232837-9bdc-4e2b-8c08-cdac2610eed3-fc9a2479.md) | Medium | CommandAndControl, Exfiltration | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Ubiquiti - Connection to known malicious IP or C2](../content/ubiquiti-unifi-ubiquiti-connection-to-known-malicious-ip-or-c2-xdr-db60ca0b-b668-439b-b889-b63b57ef20fb-2d5b5d84.md) | 'Detects allowed connections to IP addresses which are in TI list and are known to be malicious.' | [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) *(read)*<br>[`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |
| [Ubiquiti - Large ICMP to external server](../content/ubiquiti-unifi-ubiquiti-large-icmp-to-external-server-xdr-6df85d74-e32f-4b71-80e5-bfe2af00be1c-01918905.md) | 'Detects large ICMP packets to external host.' | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |
| [Ubiquiti - Possible connection to cryptomining pool](../content/ubiquiti-unifi-ubiquiti-possible-connection-to-cryptomining-pool-xdr-7feb3c32-2a11-4eb8-a2d7-e3792b31cb80-85101619.md) | 'Detects connections which may indicate that device is infected with cryptominer.' | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |
| [Ubiquiti - RDP from external source](../content/ubiquiti-unifi-ubiquiti-rdp-from-external-source-xdr-95d5ca9b-72c5-4b80-ad5c-b6401cdc5e08-9f796634.md) | 'Detects remote to local (R2L) RDP connection.' | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |
| [Ubiquiti - SSH from external source](../content/ubiquiti-unifi-ubiquiti-ssh-from-external-source-xdr-0998a19d-8451-4cdd-8493-fc342816a197-526aa4d2.md) | 'Detects remote to local (R2L) SSH connection to internal host.' | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |
| [Ubiquiti - Unknown MAC Joined AP](../content/ubiquiti-unifi-ubiquiti-unknown-mac-joined-ap-xdr-9757cee3-1a6c-4d8e-a968-3b7e48ded690-826eaee7.md) | 'Detects when device with unseen MAC Address joined AP.' | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |
| [Ubiquiti - Unusual DNS connection](../content/ubiquiti-unifi-ubiquiti-unusual-dns-connection-xdr-14a23ded-7fb9-48ee-ba39-859517a49b51-b051481b.md) | 'Detects unusual remote to local (R2L) DNS connections.' | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |
| [Ubiquiti - Unusual FTP connection to external server](../content/ubiquiti-unifi-ubiquiti-unusual-ftp-connection-to-external-server-xdr-fd200125-9d57-4838-85ca-6430c63e4e5d-f0665a4f.md) | 'Detects local to remote (L2R) FTP connections.' | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |
| [Ubiquiti - Unusual traffic](../content/ubiquiti-unifi-ubiquiti-unusual-traffic-xdr-31e868c0-91d3-40eb-accc-3fa73aa96f8e-541a0c7f.md) | 'Detects unusual traffic masking as HTTP(S).' | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |
| [Ubiquiti - connection to non-corporate DNS server](../content/ubiquiti-unifi-ubiquiti-connection-to-non-corporate-dns-server-xdr-fe232837-9bdc-4e2b-8c08-cdac2610eed3-6920882b.md) | 'Detects connections to non-corporate DNS servers.' | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Ubiquiti - DNS requests timed out](../content/ubiquiti-unifi-ubiquiti-dns-requests-timed-out-1e55cd44-36ee-47c5-98e6-7d6bb5f9cb37-1fe35e7f.md) | CommandAndControl, Exfiltration | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Hidden internal DNS server](../content/ubiquiti-unifi-ubiquiti-hidden-internal-dns-server-2ad0b4eb-cc60-4d81-9fbe-d1d6f5f6da3a-a067e99e.md) | CommandAndControl | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Rare internal ports](../content/ubiquiti-unifi-ubiquiti-rare-internal-ports-cb1b48ad-141e-4349-bc12-59d05dec949f-638d49e1.md) | CommandAndControl | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Top blocked destinations](../content/ubiquiti-unifi-ubiquiti-top-blocked-destinations-c10b0205-0cba-4701-abe0-77d540aa327e-eb70a198.md) | CommandAndControl, Exfiltration | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Top blocked external services](../content/ubiquiti-unifi-ubiquiti-top-blocked-external-services-1711aa1d-fd4f-4142-ba4e-4f959a43783d-1d01fd9c.md) | CommandAndControl, Exfiltration | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Top blocked internal services](../content/ubiquiti-unifi-ubiquiti-top-blocked-internal-services-f81cdd1a-9d8b-4a64-8a11-68d11e9ce9a3-e64de684.md) | InitialAccess, CommandAndControl | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Top blocked sources](../content/ubiquiti-unifi-ubiquiti-top-blocked-sources-d306cfb0-cabf-4fd8-ad93-a8002129974e-d7bd1447.md) | CommandAndControl, Exfiltration | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Top firewall rules](../content/ubiquiti-unifi-ubiquiti-top-firewall-rules-c7bb439e-fb88-4ca2-bbc3-47779ac42a22-66e1fc3c.md) | CommandAndControl, Exfiltration | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Unusual number of subdomains for top level domain (TLD)](../content/ubiquiti-unifi-ubiquiti-unusual-number-of-subdomains-for-top-level-domain-tld-5bf4b982-a9e6-4877-b2c0-bdbe4d0f27db-d04fad1b.md) | CommandAndControl | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |
| [Ubiquiti - Vulnerable devices](../content/ubiquiti-unifi-ubiquiti-vulnerable-devices-e51aa189-40cc-465c-89eb-cb22db2f53ca-d18bf8dc.md) | InitialAccess | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Ubiquiti](../content/ubiquiti-unifi-ubiquiti-d31b17b9.md) | - | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Ubiquiti UniFi](../content/ubiquiti-unifi-ubiquiti-unifi-f7028067-0d56-5b9b-b4ce-a85311a700fb-59611379.md) | - | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [UbiquitiAuditEvent](../parsers/ubiquitiauditevent.md) | - | [`Ubiquiti_CL`](../tables/ubiquiti-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                        |
|-------------|--------------------------------|---------------------------------------------------------------------------|
| 3.2.2       | 21-10-2026                     | Added **Defender XDR Custom Detections** (10, migrated from the Analytic Rules) and **Defender XDR Workbook** (migrated from Ubiquiti workbook); V3.1 packaging. |
| 3.0.4       | 17-12-2025                     | Updated UbiquitiAuditEvent **parser** for new log format.                 |
| 3.0.3       | 04-12-2024                     | Removed Deprecated **Data Connector**                                     |
| 3.0.2       | 09-08-2024                     | Deprecating data connectors                                               |
| 3.0.1       | 16-07-2024                     | Updated the **Analytic rules** for missing TTP					   		   |
| 3.0.0       | 23-01-2024                     | Updated the **Data Connector** by removing preview-tag   				   |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

