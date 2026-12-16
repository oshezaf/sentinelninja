# Syslog

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for Syslog table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Syslog/CEF |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/syslog) |
| **Azure Monitor Logs Ingestion API** | [View Documentation](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)
- [Resource Types](#resource-types)

## Schema (17 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/syslog)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| CollectorHostName | string | Name of the system on which the collector agent is installed. |
| Computer | string | Computer from which the event originated. |
| EventTime | datetime | Date and time that the event was generated. |
| Facility | string | The part of the system that generated the message. |
| HostIP | string | IP address of the system from which the message originated. Depending on network configuration/topology, this may have a blank or placeholder value, especially when the message originates from a remote device. |
| HostName | string | Name of the system from which the message originated. |
| ProcessID | int | ID of the process that generated the message. |
| ProcessName | string | Name of the process that generated the message. |
| SeverityLevel | string | Severity level of the event. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| SyslogMessage | string | Text of the message. |
| TimeGenerated | datetime | Date and time the record was created. |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Syslog Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/syslog)

## Solutions (59)

This table is used by the following solutions:

- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [Barracuda CloudGen Firewall](../solutions/barracuda-cloudgen-firewall.md)
- [Blackberry CylancePROTECT](../solutions/blackberry-cylanceprotect.md)
- [CTERA](../solutions/ctera.md)
- [Cisco ACI](../solutions/cisco-aci.md)
- [Cisco ISE](../solutions/cisco-ise.md)
- [Cisco SD-WAN](../solutions/cisco-sd-wan.md)
- [Cisco Secure Cloud Analytics](../solutions/cisco-secure-cloud-analytics.md)
- [Cisco UCS](../solutions/cisco-ucs.md)
- [CiscoMeraki](../solutions/ciscomeraki.md)
- [CiscoWSA](../solutions/ciscowsa.md)
- [Citrix ADC](../solutions/citrix-adc.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [Digital Guardian Data Loss Prevention](../solutions/digital-guardian-data-loss-prevention.md)
- [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)
- [ESETPROTECT](../solutions/esetprotect.md)
- [Exabeam Advanced Analytics](../solutions/exabeam-advanced-analytics.md)
- [Forescout (Legacy)](../solutions/forescout-legacy.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [GitLab](../solutions/gitlab.md)
- [HIPAA Compliance](../solutions/hipaa-compliance.md)
- [ISC Bind](../solutions/isc-bind.md)
- [IllumioSaaS](../solutions/illumiosaas.md)
- [Infoblox Cloud Data Connector](../solutions/infoblox-cloud-data-connector.md)
- [Infoblox NIOS](../solutions/infoblox-nios.md)
- [Ivanti Unified Endpoint Management](../solutions/ivanti-unified-endpoint-management.md)
- [Juniper SRX](../solutions/juniper-srx.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [McAfee Network Security Platform](../solutions/mcafee-network-security-platform.md)
- [McAfee ePolicy Orchestrator](../solutions/mcafee-epolicy-orchestrator.md)
- [Microsoft Sysmon For Linux](../solutions/microsoft-sysmon-for-linux.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [Nasuni](../solutions/nasuni.md)
- [OpenVPN](../solutions/openvpn.md)
- [OracleDatabaseAudit](../solutions/oracledatabaseaudit.md)
- [PCI DSS Compliance](../solutions/pci-dss-compliance.md)
- [PRODAFT USTA - IoC Threat Intelligence](../solutions/prodaft-usta-ioc-threat-intelligence.md)
- [Pulse Connect Secure](../solutions/pulse-connect-secure.md)
- [Pure Storage](../solutions/pure-storage.md)
- [RSA SecurID](../solutions/rsa-securid.md)
- [SAP LogServ](../solutions/sap-logserv.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SOX IT Compliance](../solutions/sox-it-compliance.md)
- [Sophos XG Firewall](../solutions/sophos-xg-firewall.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Symantec Endpoint Protection](../solutions/symantec-endpoint-protection.md)
- [Symantec VIP](../solutions/symantec-vip.md)
- [SymantecProxySG](../solutions/symantecproxysg.md)
- [Syslog](../solutions/syslog.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [VMWareESXi](../solutions/vmwareesxi.md)
- [VMware SASE](../solutions/vmware-sase.md)
- [Veeam](../solutions/veeam.md)
- [Watchguard Firebox](../solutions/watchguard-firebox.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)

## Connectors (38)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[Deprecated] Barracuda CloudGen Firewall](../connectors/barracudacloudfirewall.md) | `ProcessName == "box_Firewall_Activity"` |
| [[Deprecated] Blackberry CylancePROTECT](../connectors/blackberrycylanceprotect.md) | `SyslogMessage contains "AuditLog"`<br>`SyslogMessage contains "Device,"`<br>`SyslogMessage contains "DeviceControl"`<br>`SyslogMessage contains "ScriptControl"`<br>`SyslogMessage contains "Threat"` |
| [CTERA Syslog](../connectors/ctera.md) | `ProcessName == "gw-audit"`<br>`SyslogMessage contains "gw-audit[-]:"`<br>`SyslogMessage contains "portal portal[-]:"` |
| [[Deprecated] Cisco Application Centric Infrastructure](../connectors/ciscoaci.md) | `SyslogMessage contains "SYSTEM_MSG"`<br>`SyslogMessage contains "%LOG_LOCAL"` |
| [[Deprecated] Cisco Identity Services Engine](../connectors/ciscoise.md) | `ProcessName has_any "CISE,CSCO"` |
| [[Deprecated] Cisco Meraki](../connectors/ciscomeraki.md) |  |
| [Cisco Meraki (using REST API)](../connectors/ciscomerakinativepoller.md) |  |
| [Cisco Software Defined WAN](../connectors/ciscosdwan.md) |  |
| [[Deprecated] Cisco UCS](../connectors/ciscoucs.md) |  |
| [[Deprecated] Cisco Web Security Appliance](../connectors/ciscowsa.md) | `ProcessName == "cisco_wsa"` |
| [[Deprecated] Citrix ADC (former NetScaler)](../connectors/citrixadc.md) |  |
| [[Deprecated] Digital Guardian Data Loss Prevention](../connectors/digitalguardiandlp.md) |  |
| [[Deprecated] ESET PROTECT](../connectors/esetprotect.md) | `ProcessName == "ERAServer"` |
| [[Deprecated] Exabeam Advanced Analytics](../connectors/exabeam.md) | `ProcessName contains "Exabeam"` |
| [Forescout](../connectors/forescout.md) |  |
| [[Deprecated] GitLab](../connectors/gitlab.md) | `Facility == "local7"`<br>`ProcessName in "GitLab-Access-Logs,GitLab-Application-Logs,GitLab-Audit-Logs"`<br>`SyslogMessage contains "HTTP"`<br>`SyslogMessage has_any "DELETE,GET,PATCH,POST,PUT"` |
| [[Deprecated] ISC Bind](../connectors/iscbind.md) | `SyslogMessage !has "response:"`<br>`SyslogMessage has_all "client"` |
| [[Deprecated] Infoblox NIOS](../connectors/infobloxnios.md) | `SyslogMessage !has "response:"`<br>`SyslogMessage has_all "client"` |
| [[Deprecated] Ivanti Unified Endpoint Management](../connectors/ivantiuem.md) | `SyslogMessage has_all "Alert"` |
| [[Deprecated] Juniper SRX](../connectors/junipersrx.md) | `ProcessName == "RT_FLOW"`<br>`ProcessName in "RT_IDS,sshd"`<br>`ProcessName !in "sshd,RT_IDS,RT_FLOW"` |
| [[Deprecated] McAfee Network Security Platform](../connectors/mcafeensp.md) | `ProcessName == "SyslogAlertForwarderNSP"` |
| [[Deprecated] McAfee ePolicy Orchestrator (ePO)](../connectors/mcafeeepo.md) | `ProcessName contains "EPOEvents"`<br>`SyslogMessage contains "<EPOevent>"`<br>`SyslogMessage contains "<UpdateEvents>"` |
| [[Deprecated] Microsoft Sysmon For Linux](../connectors/microsoftsysmonforlinux.md) | `ProcessName == "sysmon"` |
| [[Deprecated] Nasuni Edge Appliance](../connectors/nasuniedgeappliance.md) | `Facility != "cron"` |
| [[Deprecated] OpenVPN Server](../connectors/openvpn.md) | `ProcessName == "openvpn"` |
| [[Deprecated] Oracle Database Audit](../connectors/oracledatabaseaudit.md) | `SyslogMessage contains "Oracle Unified Audit"` |
| [[Deprecated] Pulse Connect Secure](../connectors/pulseconnectsecure.md) | `Facility == "local7"` |
| [[Deprecated] RSA® SecurID (Authentication Manager)](../connectors/rsasecuridam.md) |  |
| [SAP LogServ (RISE), S/4HANA Cloud private edition](../connectors/saplogserv.md) | `CollectorHostName == "SAPLogServ"` |
| [[Deprecated] Sophos XG Firewall](../connectors/sophosxgfirewall.md) | `Facility == "local0"` |
| [[Deprecated] Cisco Secure Cloud Analytics](../connectors/stealthwatch.md) | `SyslogMessage has "Stealthwatch"` |
| [[Deprecated] Symantec Endpoint Protection](../connectors/symantecendpointprotection.md) | `ProcessName == "SymantecServer"` |
| [[Deprecated] Symantec ProxySG](../connectors/symantecproxysg.md) | `Facility == "local0"` |
| [[Deprecated] Symantec VIP](../connectors/symantecvip.md) | `Facility == "local5"` |
| [Syslog via Legacy Agent](../connectors/syslog.md) | `Facility != "cron"` |
| [Syslog via AMA](../connectors/syslogama.md) | `Facility != "cron"` |
| [[Deprecated] VMware ESXi](../connectors/vmwareesxi.md) | `ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"` |
| [[Deprecated] WatchGuard Firebox](../connectors/watchguardfirebox.md) |  |

---

## Content Items Using This Table (496)

### Analytic Rules (247)

**In solution [CTERA](../solutions/ctera.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Antivirus Detected an Infected File](../content/ctera-antivirus-detected-an-infected-file-4f767afa-d666-4ed4-b453-a4f5ad35181b-5bf89171.md) | `SyslogMessage contains "found an infected file"` |
| [CTERA Mass Access Denied Detection Analytic](../content/ctera-ctera-mass-access-denied-detection-analytic-88341fc3-38e1-46db-8bb1-6c052e749991-0ac24cd2.md) | `ProcessName == "gw-audit"` |
| [CTERA Mass Deletions Detection Analytic](../content/ctera-ctera-mass-deletions-detection-analytic-5365f294-0c67-432a-bacf-b1282a3b6c46-6fc626fe.md) | `ProcessName == "gw-audit"` |
| [CTERA Mass Permissions Changes Detection Analytic](../content/ctera-ctera-mass-permissions-changes-detection-analytic-90502ac9-19a2-41f0-ba81-e352de90b61b-15e26af2.md) | `ProcessName == "gw-audit"` |
| [Ransom Protect Detected a Ransomware Attack](../content/ctera-ransom-protect-detected-a-ransomware-attack-7a075edf-1cf2-4038-ba9c-c354db6409de-549c8616.md) | `SyslogMessage contains "Ransomware incident detected"` |
| [Ransom Protect User Blocked](../content/ctera-ransom-protect-user-blocked-d5d4766b-e547-44da-9d85-48ff393db201-202e085b.md) | `SyslogMessage contains "Ransom Protect mechanism blocked"` |

**In solution [Cisco ISE](../solutions/cisco-ise.md):** `ProcessName has_any "CISE,CSCO"`

| Analytic Rule |
|:-------------|
| [CiscoISE -  Command executed with the highest privileges from new IP](../content/cisco-ise-ciscoise-command-executed-with-the-highest-privileges-from-new-ip-1fa0da3e-ec99-484f-aadb-93f59764e158-57351fb6.md) |
| [CiscoISE - Attempt to delete local store logs](../content/cisco-ise-ciscoise-attempt-to-delete-local-store-logs-b6549a28-d61c-476e-b350-4404352ee427-fb593134.md) |
| [CiscoISE - Backup failed](../content/cisco-ise-ciscoise-backup-failed-4eddd44a-25e4-41af-930d-0c17218bec74-dd752ff2.md) |
| [CiscoISE - Certificate has expired](../content/cisco-ise-ciscoise-certificate-has-expired-6107cba5-2974-4c22-8222-2a6f7bbea664-913fdd0f.md) |
| [CiscoISE - Command executed with the highest privileges by new user](../content/cisco-ise-ciscoise-command-executed-with-the-highest-privileges-by-new-user-e71890a2-5f61-4790-b1ed-cf1d92d3e398-d03faf37.md) |
| [CiscoISE - Device PostureStatus changed to non-compliant](../content/cisco-ise-ciscoise-device-posturestatus-changed-to-non-compliant-548a2eda-d3eb-46cc-8d4b-1601551629e4-a16c86d6.md) |
| [CiscoISE - Device changed IP in last 24 hours](../content/cisco-ise-ciscoise-device-changed-ip-in-last-24-hours-0c509e9b-121e-4951-9f9b-43722e052b4f-a93bc32e.md) |
| [CiscoISE - ISE administrator password has been reset](../content/cisco-ise-ciscoise-ise-administrator-password-has-been-reset-e63b4d90-d0a8-4609-b187-babfcc7f86d7-e3ab1e37.md) |
| [CiscoISE - Log collector was suspended](../content/cisco-ise-ciscoise-log-collector-was-suspended-ce171782-1643-4f21-bbb7-fa954b1e6897-5fbb472c.md) |
| [CiscoISE - Log files deleted](../content/cisco-ise-ciscoise-log-files-deleted-21d3be4c-6088-4e76-b6eb-d25479019cb9-d4137662.md) |

**In solution [Cisco SD-WAN](../solutions/cisco-sd-wan.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cisco SDWAN - IPS Event Threshold](../content/cisco-sd-wan-cisco-sdwan-ips-event-threshold-dc3627c3-f9de-4f17-bfd3-ba99b64a0a67-de6de6a0.md) |  |
| [Cisco SDWAN - Intrusion Events](../content/cisco-sd-wan-cisco-sdwan-intrusion-events-232a1c75-63fc-4c81-8b18-b4a739fccba8-806e2f0c.md) |  |
| [Cisco SDWAN - Maleware Events](../content/cisco-sd-wan-cisco-sdwan-maleware-events-cb14defd-3415-4420-a2e4-2dd0f3e07a86-22961fd0.md) |  |
| [Cisco SDWAN - Monitor Critical IPs](../content/cisco-sd-wan-cisco-sdwan-monitor-critical-ips-a62a207e-62be-4a74-acab-4466d5b3854f-5ff0b015.md) |  |

**In solution [CiscoWSA](../solutions/ciscowsa.md):** `ProcessName == "cisco_wsa"`

| Analytic Rule |
|:-------------|
| [Cisco WSA - Access to unwanted site](../content/ciscowsa-cisco-wsa-access-to-unwanted-site-38029e86-030c-46c4-8a91-a2be7c74d74c-3d994899.md) |
| [Cisco WSA - Internet access from public IP](../content/ciscowsa-cisco-wsa-internet-access-from-public-ip-4250b050-e1c6-4926-af04-9484bbd7e94f-70c85e5f.md) |
| [Cisco WSA - Multiple attempts to download unwanted file](../content/ciscowsa-cisco-wsa-multiple-attempts-to-download-unwanted-file-46b6c6fc-2c1a-4270-be10-9d444d83f027-c3b3d95a.md) |
| [Cisco WSA - Multiple errors to URL](../content/ciscowsa-cisco-wsa-multiple-errors-to-url-1db49647-435c-41ad-bf8c-7130ba75429d-e0440300.md) |
| [Cisco WSA - Multiple errors to resource from risky category](../content/ciscowsa-cisco-wsa-multiple-errors-to-resource-from-risky-category-ebf9db0c-ba7b-4249-b9ec-50a05fa7c7c9-c9d41318.md) |
| [Cisco WSA - Multiple infected files](../content/ciscowsa-cisco-wsa-multiple-infected-files-93186e3d-5dc2-4a00-a993-fa1448db8734-31d6d3c5.md) |
| [Cisco WSA - Suspected protocol abuse](../content/ciscowsa-cisco-wsa-suspected-protocol-abuse-6f756792-4888-48a5-97cf-40d9430dc932-4baf9484.md) |
| [Cisco WSA - Unexpected URL](../content/ciscowsa-cisco-wsa-unexpected-url-010644fd-2830-4451-9e0e-606cc192f2e7-b38bbadd.md) |
| [Cisco WSA - Unexpected file type](../content/ciscowsa-cisco-wsa-unexpected-file-type-8e9d1f70-d529-4598-9d3e-5dd5164d1d02-7ddbfd79.md) |
| [Cisco WSA - Unexpected uploads](../content/ciscowsa-cisco-wsa-unexpected-uploads-32c460ad-2d40-43e9-8ead-5cdd1d7a3163-56bd9766.md) |
| [Cisco WSA - Unscannable file or scan error](../content/ciscowsa-cisco-wsa-unscannable-file-or-scan-error-9b61a945-ebcb-4245-b6e4-51f3addb5248-11903546.md) |

**In solution [Digital Guardian Data Loss Prevention](../solutions/digital-guardian-data-loss-prevention.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Digital Guardian - Bulk exfiltration to external domain](../content/digital-guardian-data-loss-prevention-digital-guardian-bulk-exfiltration-to-external-domain-5f75a873-b524-4ba5-a3b8-2c20db517148-16d27910.md) |  |
| [Digital Guardian - Exfiltration to external domain](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-external-domain-a19885c8-1e44-47e3-81df-d1d109f5c92d-fb713a44.md) |  |
| [Digital Guardian - Exfiltration to online fileshare](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-online-fileshare-f7b6ddef-c1e9-46f0-8539-dbba7fb8a5b8-696301bd.md) |  |
| [Digital Guardian - Exfiltration to private email](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-private-email-edead9b5-243a-466b-ae78-2dae32ab1117-71788af9.md) |  |
| [Digital Guardian - Exfiltration using DNS protocol](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-using-dns-protocol-39e25deb-49bb-4cdb-89c1-c466d596e2bd-9c7b7098.md) |  |
| [Digital Guardian - Incident with not blocked action](../content/digital-guardian-data-loss-prevention-digital-guardian-incident-with-not-blocked-action-07bca129-e7d6-4421-b489-32abade0b6a7-499ad258.md) |  |
| [Digital Guardian - Multiple incidents from user](../content/digital-guardian-data-loss-prevention-digital-guardian-multiple-incidents-from-user-e8901dac-2549-4948-b793-5197a5ed697a-e1d240c6.md) |  |
| [Digital Guardian - Possible SMTP protocol abuse](../content/digital-guardian-data-loss-prevention-digital-guardian-possible-smtp-protocol-abuse-a374a933-f6c4-4200-8682-70402a9054dd-001679b1.md) |  |
| [Digital Guardian - Sensitive data transfer over insecure channel](../content/digital-guardian-data-loss-prevention-digital-guardian-sensitive-data-transfer-over-insecure-channel-b52cda18-c1af-40e5-91f3-1fcbf9fa267e-0175d970.md) |  |
| [Digital Guardian - Unexpected protocol](../content/digital-guardian-data-loss-prevention-digital-guardian-unexpected-protocol-a14f2f95-bbd2-4036-ad59-e3aff132b296-acbf8917.md) |  |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - key-shaped secret written to your logs](../content/dugganusa-threat-intelligence-dugganusa-key-shaped-secret-written-to-your-logs-67dbf549-159a-45b8-bbec-ab719f890544-819a4759.md) |  |

**In solution [ESETPROTECT](../solutions/esetprotect.md):** `ProcessName == "ERAServer"`

| Analytic Rule |
|:-------------|
| [Threats detected by ESET](../content/esetprotect-threats-detected-by-eset-64badfab-1dd8-4491-927b-3ca206fa9a17-6283dd27.md) |
| [Website blocked by ESET](../content/esetprotect-website-blocked-by-eset-7b84fc5b-9ffb-4e9b-945b-5d480e330b3f-e49e27d2.md) |

**In solution [GitLab](../solutions/gitlab.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [GitLab - Abnormal number of repositories deleted](../content/gitlab-gitlab-abnormal-number-of-repositories-deleted-3efd09bd-a582-4410-b7ec-5ff21cfad7bd-e932ffd2.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |
| [GitLab - Brute-force Attempts](../content/gitlab-gitlab-brute-force-attempts-2238d13a-cf05-4973-a83f-d12a25dbb153-84a2fd44.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Application-Logs"` |
| [GitLab - External User Added to GitLab](../content/gitlab-gitlab-external-user-added-to-gitlab-c1544d8f-cbbd-4e35-8d32-5b9312279833-0ecac57f.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Application-Logs"` |
| [GitLab - Local Auth - No MFA](../content/gitlab-gitlab-local-auth-no-mfa-e0b45487-5c79-482d-8ac0-695de8c031af-0b436ca9.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |
| [GitLab - Personal Access Tokens creation over time](../content/gitlab-gitlab-personal-access-tokens-creation-over-time-4d6d8b0e-6d9a-4857-a141-f5d89393cddb-e2442425.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |
| [GitLab - Repository visibility to Public](../content/gitlab-gitlab-repository-visibility-to-public-8b291c3d-90ba-4ebf-af2c-0283192d430e-27c058ed.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |
| [GitLab - User Impersonation](../content/gitlab-gitlab-user-impersonation-0f4f16a2-b464-4c10-9a42-993da3e15a40-bad32e25.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |

**In solution [IllumioSaaS](../solutions/illumiosaas.md):** `SyslogMessage has "illumio_pce/agent"`

| Analytic Rule |
|:-------------|
| [Illumio Enforcement Change Analytic Rule](../content/illumiosaas-illumio-enforcement-change-analytic-rule-599fdc92-eb6d-4b54-8d79-2a3f740a846a-d2fd3adb.md) |
| [Illumio Firewall Tampering Analytic Rule](../content/illumiosaas-illumio-firewall-tampering-analytic-rule-e9e4e466-3970-4165-bc8d-7721c6ef34a6-c6814f6c.md) |
| [Illumio VEN Clone Detection Rule](../content/illumiosaas-illumio-ven-clone-detection-rule-b3c4b8f4-c12c-471e-9999-023c05852276-5f6d9aa6.md) |
| [Illumio VEN Deactivated Detection Rule](../content/illumiosaas-illumio-ven-deactivated-detection-rule-c18bd8c2-50f0-4aa2-8122-d449243627d7-09d7c76f.md) |
| [Illumio VEN Offline Detection Rule](../content/illumiosaas-illumio-ven-offline-detection-rule-ec07fcd3-724f-426d-9f53-041801ca5f6c-43578bfc.md) |
| [Illumio VEN Suspend Detection Rule](../content/illumiosaas-illumio-ven-suspend-detection-rule-7379f752-18a2-43ca-8b74-70747dd792f8-c5108207.md) |

**In solution [Infoblox Cloud Data Connector](../solutions/infoblox-cloud-data-connector.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Infoblox - TI - Syslog Match Found - URL](../content/infoblox-cloud-data-connector-infoblox-ti-syslog-match-found-url-28ee3c2b-eb4b-44de-a71e-e462843fea72-5ddcadfd.md) |  |

**In solution [Infoblox NIOS](../solutions/infoblox-nios.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Excessive NXDOMAIN DNS Queries](../content/infoblox-nios-excessive-nxdomain-dns-queries-b8266f81-2715-41a6-9062-42486cbc9c73-d5682e5d.md) | `SyslogMessage !has "response:"`<br>`SyslogMessage has_all "client"` |
| [Potential DHCP Starvation Attack](../content/infoblox-nios-potential-dhcp-starvation-attack-57e56fc9-417a-4f41-a579-5475aea7b8ce-acc426ab.md) |  |

**In solution [McAfee ePolicy Orchestrator](../solutions/mcafee-epolicy-orchestrator.md):** `ProcessName contains "EPOEvents"`<br>`SyslogMessage contains "<EPOevent>"`<br>`SyslogMessage contains "<UpdateEvents>"`

| Analytic Rule |
|:-------------|
| [McAfee ePO - Agent Handler down](../content/mcafee-epolicy-orchestrator-mcafee-epo-agent-handler-down-3c1425d3-93d4-4eaf-8aa0-370dbac94c82-ff3411b0.md) |
| [McAfee ePO - Attempt uninstall McAfee agent](../content/mcafee-epolicy-orchestrator-mcafee-epo-attempt-uninstall-mcafee-agent-2eff5809-bf84-48e0-8288-768689672c37-dbc4435c.md) |
| [McAfee ePO - Deployment failed](../content/mcafee-epolicy-orchestrator-mcafee-epo-deployment-failed-155243f4-d962-4717-8a7b-b15b6d112660-667499dd.md) |
| [McAfee ePO - Error sending alert](../content/mcafee-epolicy-orchestrator-mcafee-epo-error-sending-alert-1e3bcd0f-10b2-4fbd-854f-1c6f33acc36a-ac2b2d79.md) |
| [McAfee ePO - File added to exceptions](../content/mcafee-epolicy-orchestrator-mcafee-epo-file-added-to-exceptions-b9d9fdfe-bc17-45ce-a70d-67a5cfd119f4-bdad79ac.md) |
| [McAfee ePO - Firewall disabled](../content/mcafee-epolicy-orchestrator-mcafee-epo-firewall-disabled-bd3cedc3-efba-455a-85bd-0cf9ac1b0727-52f5823f.md) |
| [McAfee ePO - Logging error occurred](../content/mcafee-epolicy-orchestrator-mcafee-epo-logging-error-occurred-0c9243d6-d2ec-48e1-8593-e713859c8f3c-9205c165.md) |
| [McAfee ePO - Multiple threats on same host](../content/mcafee-epolicy-orchestrator-mcafee-epo-multiple-threats-on-same-host-f53e5168-afdb-4fad-b29a-bb9cb71ec460-48b44b93.md) |
| [McAfee ePO - Scanning engine disabled](../content/mcafee-epolicy-orchestrator-mcafee-epo-scanning-engine-disabled-5223c1b8-75ef-4019-9076-a19b1ef3e5d1-6db57ca1.md) |
| [McAfee ePO - Spam Email detected](../content/mcafee-epolicy-orchestrator-mcafee-epo-spam-email-detected-ffc9052b-3658-4ad4-9003-0151515fde15-ea55c50d.md) |
| [McAfee ePO - Task error](../content/mcafee-epolicy-orchestrator-mcafee-epo-task-error-3e397e31-7964-417e-a3e0-0acfaa2056f4-25f3e295.md) |
| [McAfee ePO - Threat was not blocked](../content/mcafee-epolicy-orchestrator-mcafee-epo-threat-was-not-blocked-6d70a26a-c119-45b7-b4c6-44ac4fd1bcb7-299c7a2f.md) |
| [McAfee ePO - Unable to clean or delete infected file](../content/mcafee-epolicy-orchestrator-mcafee-epo-unable-to-clean-or-delete-infected-file-9860e89f-72c8-425e-bac9-4a170798d3ea-aa3ef2fa.md) |
| [McAfee ePO - Update failed](../content/mcafee-epolicy-orchestrator-mcafee-epo-update-failed-4f0c91c3-1690-48f0-b538-4282dd5417a4-9c8f9364.md) |

**In solution [Nasuni](../solutions/nasuni.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Ransomware Attack Detected](../content/nasuni-ransomware-attack-detected-6c8770fb-c854-403e-a64d-0293ba344d5f-009250d8.md) | `SyslogMessage has "The Filer has detected a new ransomware attack"` |
| [Ransomware Client Blocked](../content/nasuni-ransomware-client-blocked-0c96a5a2-d60d-427d-8399-8df7fe8e6536-b5c61929.md) | `SyslogMessage has "The Filer has enforced the mitigation policy on volume"` |

**In solution [OracleDatabaseAudit](../solutions/oracledatabaseaudit.md):** `SyslogMessage contains "Oracle Unified Audit"`

| Analytic Rule |
|:-------------|
| [OracleDBAudit - Connection to database from external IP](../content/oracledatabaseaudit-oracledbaudit-connection-to-database-from-external-ip-54aa2c17-acfd-4e3a-a1c4-99c88cf34ebe-1f0cb538.md) |
| [OracleDBAudit - Connection to database from unknown IP](../content/oracledatabaseaudit-oracledbaudit-connection-to-database-from-unknown-ip-80b1dd6d-1aea-471e-be7a-a4a0afdeec80-58ee84fd.md) |
| [OracleDBAudit - Multiple tables dropped in short time](../content/oracledatabaseaudit-oracledbaudit-multiple-tables-dropped-in-short-time-b3aa0e5a-75a2-4613-80ec-93a1be3aeb8f-1c483121.md) |
| [OracleDBAudit - New user account](../content/oracledatabaseaudit-oracledbaudit-new-user-account-cca7b348-e904-4a7a-8f26-d22d4d477119-9b9b7968.md) |
| [OracleDBAudit - Query on Sensitive Table](../content/oracledatabaseaudit-oracledbaudit-query-on-sensitive-table-d7fdcad5-ce96-4db6-9a5e-4a86a5166e5e-f6002111.md) |
| [OracleDBAudit - SQL injection patterns](../content/oracledatabaseaudit-oracledbaudit-sql-injection-patterns-ab352f0d-7c55-4ab2-a22e-b1c2d995e193-8f05d17d.md) |
| [OracleDBAudit - Shutdown Server](../content/oracledatabaseaudit-oracledbaudit-shutdown-server-27cc2cdc-ba67-4906-a6ef-ecbc9c284f4e-30f74874.md) |
| [OracleDBAudit - Unusual user activity on multiple tables](../content/oracledatabaseaudit-oracledbaudit-unusual-user-activity-on-multiple-tables-75024e1c-26e7-4e73-821d-95e5decdd8db-dbe1e2fb.md) |
| [OracleDBAudit - User activity after long inactivity time](../content/oracledatabaseaudit-oracledbaudit-user-activity-after-long-inactivity-time-5e93a535-036b-4570-9e58-d8992f30e1ae-1821ecca.md) |
| [OracleDBAudit - User connected to database from new IP](../content/oracledatabaseaudit-oracledbaudit-user-connected-to-database-from-new-ip-39a0995e-f4a9-4869-a0ae-36d6d9049bfd-fe409afd.md) |

**In solution [PRODAFT USTA - IoC Threat Intelligence](../solutions/prodaft-usta-ioc-threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [PRODAFT USTA - TI map URL to Syslog](../content/prodaft-usta-ioc-threat-intelligence-prodaft-usta-ti-map-url-to-syslog-99ae4d06-d352-4926-a1d7-9c28e25b1313-5b2b22cc.md) |  |

**In solution [Pulse Connect Secure](../solutions/pulse-connect-secure.md):** `Facility == "local7"`

| Analytic Rule |
|:-------------|
| [PulseConnectSecure - Large Number of Distinct Failed User Logins](../content/pulse-connect-secure-pulseconnectsecure-large-number-of-distinct-failed-user-logins-1fa1528e-f746-4794-8a41-14827f4cb798-146dc800.md) |
| [PulseConnectSecure - Potential Brute Force Attempts](../content/pulse-connect-secure-pulseconnectsecure-potential-brute-force-attempts-34663177-8abf-4db1-b0a4-5683ab273f44-3cb9ad66.md) |

**In solution [Pure Storage](../solutions/pure-storage.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [External Fabric Module XFM1 is unhealthy](../content/pure-storage-external-fabric-module-xfm1-is-unhealthy-a8130dcc-3617-41c0-a7ac-5f352bcfffaf-9171f737.md) | `SyslogMessage has "purity.alert"` |
| [Pure Controller Failed](../content/pure-storage-pure-controller-failed-c317b007-84e7-4449-93f4-4444f6638fd0-857a505b.md) | `SyslogMessage has "purity.alert"` |
| [Pure Failed Login](../content/pure-storage-pure-failed-login-ed32b115-5001-43a7-a2bb-f53026db4d97-7948e1d0.md) | `SyslogMessage has "invalid username or password"`<br>`SyslogMessage has "purity.alert"` |

**In solution [SAP LogServ](../solutions/sap-logserv.md):** `CollectorHostName == "SAPLogServ"`<br>`SourceSystem == "HANADB"`

| Analytic Rule |
|:-------------|
| [SAP LogServ - HANA DB - Assign Admin Authorizations](../content/sap-logserv-sap-logserv-hana-db-assign-admin-authorizations-4981469b-8618-43a7-b44c-5744594fa494-5de53ca7.md) |
| [SAP LogServ - HANA DB - Audit Trail Policy Changes](../content/sap-logserv-sap-logserv-hana-db-audit-trail-policy-changes-e8394afb-82a7-4718-8d31-cc57ad352fa8-98541953.md) |
| [SAP LogServ - HANA DB - Deactivation of Audit Trail](../content/sap-logserv-sap-logserv-hana-db-deactivation-of-audit-trail-8fb9fb88-693f-4906-8be2-4bb9771418fc-6f2dd94f.md) |
| [SAP LogServ - HANA DB - User Admin actions](../content/sap-logserv-sap-logserv-hana-db-user-admin-actions-a9e4b02a-5a8c-4c59-9836-a204d1028632-72af1011.md) |

**In solution [Sophos XG Firewall](../solutions/sophos-xg-firewall.md):** `Facility == "local0"`

| Analytic Rule |
|:-------------|
| [Excessive Amount of Denied Connections from a Single Source](../content/sophos-xg-firewall-excessive-amount-of-denied-connections-from-a-single-source-3d645a88-2724-41a7-adea-db74c439cf79-2b4e4307.md) |
| [Port Scan Detected](../content/sophos-xg-firewall-port-scan-detected-427e4c9e-8cf4-4094-a684-a2d060dbca38-b0e76aa0.md) |

**In solution [Symantec Endpoint Protection](../solutions/symantec-endpoint-protection.md):** `ProcessName == "SymantecServer"`

| Analytic Rule |
|:-------------|
| [Excessive Blocked Traffic Events Generated by User](../content/symantec-endpoint-protection-excessive-blocked-traffic-events-generated-by-user-fa0ab69c-7124-4f62-acdd-61017cf6ce89-abbc5183.md) |
| [Malware Detected](../content/symantec-endpoint-protection-malware-detected-072ee087-17e1-474d-b162-bbe38bcab9f9-b5192972.md) |

**In solution [Symantec VIP](../solutions/symantec-vip.md):** `Facility == "local5"`

| Analytic Rule |
|:-------------|
| [ClientDeniedAccess](../content/symantec-vip-clientdeniedaccess-a9956d3a-07a9-44a6-a279-081a85020cae-b3aec064.md) |
| [Excessive Failed Authentication from Invalid Inputs](../content/symantec-vip-excessive-failed-authentication-from-invalid-inputs-c775a46b-21b1-46d7-afa6-37e3e577a27b-0e6ce55d.md) |

**In solution [SymantecProxySG](../solutions/symantecproxysg.md):** `Computer == "datasource"`<br>`Facility == "local0"`

| Analytic Rule |
|:-------------|
| [Excessive Denied Proxy Traffic](../content/symantecproxysg-excessive-denied-proxy-traffic-7a58b253-0ef2-4248-b4e5-c350f15a8346-3c74e5a4.md) |
| [User Accessed Suspicious URL Categories](../content/symantecproxysg-user-accessed-suspicious-url-categories-fb0f4a93-d8ad-4b54-9931-85bdb7550f90-b9a254cd.md) |

**In solution [Syslog](../solutions/syslog.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Failed logon attempts in authpriv](../content/syslog-failed-logon-attempts-in-authpriv-e7ec9fa6-e7f7-41ed-a34b-b956837a3ee6-eb207cad.md) | `Facility == "authpriv"`<br>`SyslogMessage has "authentication failure"`<br>`SyslogMessage has "uid=0"`<br>`SyslogMessage has "user unknown"` |
| [NRT Squid proxy events related to mining pools](../content/syslog-nrt-squid-proxy-events-related-to-mining-pools-dd03057e-4347-4853-bf1e-2b2d21eb4e59-bc48dba2.md) | `ProcessName contains "squid"` |
| [SFTP File transfer above threshold](../content/syslog-sftp-file-transfer-above-threshold-bb6a74c8-889d-4c6e-8412-7d5efe33f4ed-7f06d2d2.md) | `ProcessName has "sftp"`<br>`SyslogMessage has "bytes read"`<br>`SyslogMessage has "close"`<br>`SyslogMessage has "session opened for"` |
| [SFTP File transfer folder count above threshold](../content/syslog-sftp-file-transfer-folder-count-above-threshold-7355434e-09d5-4401-b56d-e03e9379dfb1-648b0cfd.md) | `ProcessName has "sftp"`<br>`SyslogMessage has "bytes read"`<br>`SyslogMessage has "close"`<br>`SyslogMessage has "session opened for"` |
| [SSH - Potential Brute Force](../content/syslog-ssh-potential-brute-force-e1ce0eab-10d1-4aae-863f-9a383345ba88-08e1a5a9.md) | `ProcessName == "sshd"`<br>`SyslogMessage contains "Failed password for invalid user"` |
| [Squid proxy events for ToR proxies](../content/syslog-squid-proxy-events-for-tor-proxies-90d3f6ec-80fb-48e0-9937-2c70c9df9bad-1bd82f05.md) | `ProcessName contains "squid"` |
| [Squid proxy events related to mining pools](../content/syslog-squid-proxy-events-related-to-mining-pools-80733eb7-35b2-45b6-b2b8-3c51df258206-05fb1303.md) | `ProcessName contains "squid"` |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map URL Entity to Syslog Data](../content/threat-intelligence-ti-map-url-entity-to-syslog-data-b31037ea-6f68-4fbd-bab2-d0d0f44c2fcf-b70131e6.md) |  |
| [TI map Domain entity to Syslog](../content/threat-intelligence-ti-map-domain-entity-to-syslog-532f62c1-fba6-4baa-bbb6-4a32a4ef32fa-afa2706f.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Domain entity to Syslog](../content/threat-intelligence-new-ti-map-domain-entity-to-syslog-cd19434e-10f2-4e2f-b3c1-ce6f08ac5357-130e8485.md) |  |
| [TI Map URL Entity to Syslog Data](../content/threat-intelligence-new-ti-map-url-entity-to-syslog-data-4de24a28-dcd0-4a0d-bf14-96d8483dc05a-607492d9.md) |  |

**In solution [VMWareESXi](../solutions/vmwareesxi.md):** `ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"`

| Analytic Rule |
|:-------------|
| [VMware ESXi - Dormant VM started](../content/vmwareesxi-vmware-esxi-dormant-vm-started-4cdcd5d8-89df-4076-a917-bc50abb9f2ab-af0d35be.md) |
| [VMware ESXi - Low patch disk space](../content/vmwareesxi-vmware-esxi-low-patch-disk-space-48d992ba-d404-4159-a8c6-46f51d1325c7-d606fa04.md) |
| [VMware ESXi - Low temp directory space](../content/vmwareesxi-vmware-esxi-low-temp-directory-space-2ee727f7-b7c2-4034-b6c9-d245d5a29343-01b9a2e3.md) |
| [VMware ESXi - Multiple Failed Shell Login via SSH](../content/vmwareesxi-vmware-esxi-multiple-failed-shell-login-via-ssh-22d177d5-588c-4f1a-a332-2695f52079bb-73ceb2c6.md) |
| [VMware ESXi - Multiple VMs stopped](../content/vmwareesxi-vmware-esxi-multiple-vms-stopped-5fe1af14-cd40-48ff-b581-3a12a1f90785-2049eb67.md) |
| [VMware ESXi - Multiple new VMs started](../content/vmwareesxi-vmware-esxi-multiple-new-vms-started-bdea247f-7d17-498c-ac0e-c7e764cbdbbe-e942b8fc.md) |
| [VMware ESXi - New VM started](../content/vmwareesxi-vmware-esxi-new-vm-started-0f4a80de-344f-47c0-bc19-cb120c59b6f0-6ed7a94d.md) |
| [VMware ESXi - Root impersonation](../content/vmwareesxi-vmware-esxi-root-impersonation-23a3cf72-9497-408e-8144-87958a60d31a-78e3904d.md) |
| [VMware ESXi - Root login](../content/vmwareesxi-vmware-esxi-root-login-deb448a8-6a9d-4f8c-8a95-679a0a2cd62c-ca0d0073.md) |
| [VMware ESXi - Root password changed](../content/vmwareesxi-vmware-esxi-root-password-changed-17b0ea43-5aeb-4dc4-ac3a-be84acb8d5b7-383072d3.md) |
| [VMware ESXi - SSH Enable on ESXi Host](../content/vmwareesxi-vmware-esxi-ssh-enable-on-esxi-host-4f5b5d79-ff4e-4edd-ae3e-9e1187f0b924-c8072416.md) |
| [VMware ESXi - Shared or stolen root account](../content/vmwareesxi-vmware-esxi-shared-or-stolen-root-account-9c496d6c-42a3-4896-9b6c-00254386928f-dde0a49e.md) |
| [VMware ESXi - Unexpected disk image](../content/vmwareesxi-vmware-esxi-unexpected-disk-image-395c5560-ddc2-45b2-aafe-2e3f64528d3d-a62a6484.md) |
| [VMware ESXi - VM stopped](../content/vmwareesxi-vmware-esxi-vm-stopped-43889f30-7bce-4d8a-93bb-29c9615ca8dd-fefd1315.md) |

**In solution [VMware SASE](../solutions/vmware-sase.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [VMware SD-WAN Edge - IDS/IPS Alert triggered (Syslog)](../content/vmware-sase-vmware-sd-wan-edge-ids-ips-alert-triggered-syslog-a8e2bfd2-5d9c-4acc-aa55-30029e50d574-87cc70c3.md) | `SyslogMessage contains "VCF Alert"` |
| [VMware SD-WAN Edge - Network Anomaly Detection - Potential Fragmentation Attack](../content/vmware-sase-vmware-sd-wan-edge-network-anomaly-detection-potential-fragmentation-attack-ce207901-ed7b-49ae-ada7-033e1fbb1240-9e11c9d7.md) | `SyslogMessage contains "VCF Drop"`<br>`SyslogMessage contains "packet too big"` |
| [VMware SD-WAN Edge - Network Anomaly Detection - RPF Check Failure](../content/vmware-sase-vmware-sd-wan-edge-network-anomaly-detection-rpf-check-failure-840b050f-842b-4264-8973-d4f9b65facb5-9ddc97bd.md) | `SyslogMessage contains "Reverse path forwarding check fail"`<br>`SyslogMessage contains "VCF Drop"` |

**In solution [Veeam](../solutions/veeam.md):** `SyslogMessage has "instanceId"`

| Analytic Rule |
|:-------------|
| [Adding User or Group Failed](../content/veeam-adding-user-or-group-failed-6d1a5478-e613-44f4-a48f-12cc18568522-f478360e.md) |
| [Application Group Deleted](../content/veeam-application-group-deleted-fa8d692d-5b00-4a6c-99b3-30b4710efa59-e00a6bd6.md) |
| [Application Group Settings Updated](../content/veeam-application-group-settings-updated-ff3ceb7d-bed0-4ed2-8dbf-1feb9047810f-3c6e9177.md) |
| [Archive Repository Deleted](../content/veeam-archive-repository-deleted-6a90f177-dcaa-44ec-b6e6-723ee8408cb2-556b7bd6.md) |
| [Archive Repository Settings Updated](../content/veeam-archive-repository-settings-updated-74c3bda5-cdae-4af3-ab54-daddfbe8bc70-1f51970c.md) |
| [Attempt to Delete Backup Failed](../content/veeam-attempt-to-delete-backup-failed-4595192f-671b-4724-aa62-093a9724c2f3-d054a91c.md) |
| [Attempt to Update Security Object Failed](../content/veeam-attempt-to-update-security-object-failed-54c9a609-60db-47b0-82ee-86895c89bd89-b69be8a9.md) |
| [Backup Proxy Deleted](../content/veeam-backup-proxy-deleted-b8527d36-4cba-49c1-9cab-de9cdc3de879-875a2136.md) |
| [Backup Repository Deleted](../content/veeam-backup-repository-deleted-73b4d1d5-c357-4350-bb58-924684a4792a-02bf2f4c.md) |
| [Backup Repository Settings Updated](../content/veeam-backup-repository-settings-updated-f78e0bb9-2878-4e36-b9c9-6141bff8d3dd-d62dcafd.md) |
| [Cloud Gateway Deleted](../content/veeam-cloud-gateway-deleted-72239d5b-ef96-4f15-896f-6cdcd9c53ca7-b39fbbe7.md) |
| [Cloud Gateway Pool Deleted](../content/veeam-cloud-gateway-pool-deleted-73e1d89b-79a6-4ab0-b3bb-5e564fcf10f1-af99fadf.md) |
| [Cloud Gateway Pool Settings Updated](../content/veeam-cloud-gateway-pool-settings-updated-2b3b59eb-ea7c-45f6-9df8-8dbaed632317-b5a4401b.md) |
| [Cloud Gateway Settings Updated](../content/veeam-cloud-gateway-settings-updated-9f0d4171-9a9f-42e4-acbf-9093dd4203de-c41a8fa0.md) |
| [Cloud Replica Permanent Failover Performed by Tenant](../content/veeam-cloud-replica-permanent-failover-performed-by-tenant-1f1634e5-585e-4187-ac5b-6d0e157bd2ea-210ce11c.md) |
| [Configuration Backup Job Failed](../content/veeam-configuration-backup-job-failed-18833d01-703a-438d-8ac6-84faa82e9b52-9600efc4.md) |
| [Configuration Backup Job Settings Updated](../content/veeam-configuration-backup-job-settings-updated-90039769-0c32-442b-bb12-5b61224a77a0-b9b9d248.md) |
| [Connection to Backup Repository Lost](../content/veeam-connection-to-backup-repository-lost-8777f9e1-db58-4078-a381-4e47a3a2ee01-9b8e30ae.md) |
| [Credential Record Deleted](../content/veeam-credential-record-deleted-1edb50b5-fee1-4826-86f9-abaf0e4ce5a5-6820b7f9.md) |
| [Credential Record Updated](../content/veeam-credential-record-updated-860e201a-deea-4129-8646-fcf8bdd976b0-56a92981.md) |
| [Detaching Backups Started](../content/veeam-detaching-backups-started-e0d937ca-4582-4c3b-b95b-82fff33ed610-4f43902a.md) |
| [Encryption Password Added](../content/veeam-encryption-password-added-cfc967be-0428-4ab0-8c15-06c85649078f-53a7514b.md) |
| [Encryption Password Changed](../content/veeam-encryption-password-changed-58fcb721-35ec-4ea2-9f29-c99acde676b8-4baf2059.md) |
| [Encryption Password Deleted](../content/veeam-encryption-password-deleted-a2c6fe48-0d3d-416b-991c-a750ec50d7eb-cc9c7de8.md) |
| [External Repository Deleted](../content/veeam-external-repository-deleted-cc47b9d6-a10e-4c5e-94a1-c73a68273e2d-0fdc5058.md) |
| [External Repository Settings Updated](../content/veeam-external-repository-settings-updated-d035188d-d856-4a74-8226-f3bdf65033c4-793b5498.md) |
| [Failover Plan Deleted](../content/veeam-failover-plan-deleted-5f6f5a46-42d3-4961-94db-68b6229bc84e-71200f93.md) |
| [Failover Plan Failed](../content/veeam-failover-plan-failed-8f339b13-02f0-400f-be18-491ec0ba71f1-3a4dd3a5.md) |
| [Failover Plan Settings Updated](../content/veeam-failover-plan-settings-updated-a053e7ba-e60c-482a-bbd8-89a25c53d905-f052d77a.md) |
| [Failover Plan Started](../content/veeam-failover-plan-started-e06ec6d7-d9f6-4675-89bf-03fa8a0e0be0-7856ed06.md) |
| [Failover Plan Stopped](../content/veeam-failover-plan-stopped-de4cc05b-2e4e-4104-9559-101b4c41c35e-6d0f15f3.md) |
| [File Server Deleted](../content/veeam-file-server-deleted-d7f23105-6756-43ae-973c-48b7441559d5-ce43c672.md) |
| [File Server Settings Updated](../content/veeam-file-server-settings-updated-62008da4-627e-47fe-b78a-62e1e23b3eb9-ffb6279a.md) |
| [File Share Deleted](../content/veeam-file-share-deleted-7ddaf8ef-b726-408b-b1a7-a7a4f92cbf6d-eddf1816.md) |
| [Four-Eyes Authorization Disabled](../content/veeam-four-eyes-authorization-disabled-57a8ff3a-d4aa-456f-9c13-186026bae52e-b3488fbd.md) |
| [Four-Eyes Authorization Request Created](../content/veeam-four-eyes-authorization-request-created-fe6226cd-fee7-4d0d-88d2-160311207b57-099da71d.md) |
| [Four-Eyes Authorization Request Expired](../content/veeam-four-eyes-authorization-request-expired-a641dbe1-9590-46f8-a6d7-b5f24db6e126-97428269.md) |
| [Four-Eyes Authorization Request Rejected](../content/veeam-four-eyes-authorization-request-rejected-dfd1d756-623d-4951-84a5-ce51f726d322-7d804843.md) |
| [General Settings Updated](../content/veeam-general-settings-updated-14003a45-da0b-47dc-8e20-9711ba7b5112-3bceec94.md) |
| [Global Network Traffic Rules Deleted](../content/veeam-global-network-traffic-rules-deleted-0995ccd8-16d4-4764-83b2-511235ca4e4b-cd5fb1dd.md) |
| [Global VM Exclusions Added](../content/veeam-global-vm-exclusions-added-c9faf1ee-57dd-4f54-8cd1-fcf35a1aa424-a796c694.md) |
| [Global VM Exclusions Changed](../content/veeam-global-vm-exclusions-changed-2034c441-2850-4167-80ed-b4438155836d-8cfc4250.md) |
| [Global VM Exclusions Deleted](../content/veeam-global-vm-exclusions-deleted-141d7e3c-a72b-49f7-9e64-57f60c2fa927-c11061ff.md) |
| [Host Deleted](../content/veeam-host-deleted-5601e894-2d3c-42fd-bc71-f0350b1b0bc6-64bec7a7.md) |
| [Host Settings Updated](../content/veeam-host-settings-updated-ac1a85f1-0e3f-4ae8-9f59-a240fc04b03f-906860a3.md) |
| [Hypervisor Host Deleted](../content/veeam-hypervisor-host-deleted-4e41c85f-d495-4a23-a218-41b938140dce-e8282830.md) |
| [Hypervisor Host Settings Updated](../content/veeam-hypervisor-host-settings-updated-580da4d1-8e39-4420-855d-3d4f653fe127-469cf764.md) |
| [Invalid Code for Multi-Factor Authentication Entered](../content/veeam-invalid-code-for-multi-factor-authentication-entered-5220a0b0-ab15-43cf-a77e-2273d35cfe8e-1dc5cb8d.md) |
| [Job Deleted](../content/veeam-job-deleted-b4ea5da0-77a8-400e-ae2b-3ca8fdb779ef-4d0e2dcf.md) |
| [Job No Longer Used as Second Destination](../content/veeam-job-no-longer-used-as-second-destination-61c576ae-f81a-4151-8524-b08c86f206a8-a2039d6c.md) |
| [KMS Key Rotation Job Finished](../content/veeam-kms-key-rotation-job-finished-f11f245e-f77e-4dc5-95f1-ce602c2a36ba-15ef4e22.md) |
| [KMS Server Deleted](../content/veeam-kms-server-deleted-9b5ab4b6-7cca-4779-9784-761b48a58e78-64f5ddb1.md) |
| [KMS Server Settings Updated](../content/veeam-kms-server-settings-updated-594dafa1-e2d5-4f83-b32e-c629cb629b6f-72774293.md) |
| [License Expired](../content/veeam-license-expired-94724029-6ec3-4bf7-a0e9-c4e4cba0479f-6aee2823.md) |
| [License Expiring](../content/veeam-license-expiring-79adb08a-8218-492d-acf0-f8aa596f3444-e298567b.md) |
| [License Grace Period Started](../content/veeam-license-grace-period-started-e4828d99-bb06-40b3-8f9d-0f68fb61e9ee-8b23941c.md) |
| [License Limit Exceeded](../content/veeam-license-limit-exceeded-31ffa231-72da-49f0-88cd-de08eaf3bc52-b7b7a8e5.md) |
| [License Removed](../content/veeam-license-removed-8e4986ac-7388-4782-b389-0b0288123dbc-121b9733.md) |
| [License Support Expired](../content/veeam-license-support-expired-7a6f7e95-b574-44ab-b215-f5c32a2378d1-e23d9076.md) |
| [License Support Expiring](../content/veeam-license-support-expiring-3caa6e6d-a3e2-4776-be97-15d20e2675ed-84174b96.md) |
| [Malware Activity Detected](../content/veeam-malware-activity-detected-9a7c80ef-8dc2-4b07-834d-b9ca18d603f7-acf84aa0.md) |
| [Malware Detection Exclusions List Updated](../content/veeam-malware-detection-exclusions-list-updated-401e91cb-b53f-41a5-b066-1c028b3b51db-77c32be6.md) |
| [Malware Detection Session Finished](../content/veeam-malware-detection-session-finished-88b9223c-29ff-48a9-a745-c553aa0dbae2-f6332cd2.md) |
| [Malware Detection Settings Updated](../content/veeam-malware-detection-settings-updated-effd8410-3119-41c8-a228-9c0c8ce10d67-78f0ae0b.md) |
| [Multi-Factor Authentication Disabled](../content/veeam-multi-factor-authentication-disabled-6881f4f5-f58e-43d7-a05e-b5d05a4c09f9-2fe15a9f.md) |
| [Multi-Factor Authentication Token Revoked](../content/veeam-multi-factor-authentication-token-revoked-4d8f5244-cb56-4e95-ba65-0a7bec114a13-e6e8c283.md) |
| [Multi-Factor Authentication User Locked](../content/veeam-multi-factor-authentication-user-locked-ebdd9cf8-c41c-460e-95d8-e5bc3cd9763e-0f1eb613.md) |
| [Multi-Factor Authentication for User Disabled](../content/veeam-multi-factor-authentication-for-user-disabled-3fefd6c5-bbe9-49a9-95b2-d4b8a5591d9c-fd96aced.md) |
| [NDMP Server Deleted](../content/veeam-ndmp-server-deleted-e92ba6bb-53ea-4347-b1a6-2e015298bbdc-8a804f44.md) |
| [Object Marked as Clean](../content/veeam-object-marked-as-clean-56d70592-077e-4e7b-9d8a-b5d8b0a6a52b-863766f4.md) |
| [Object Storage Deleted](../content/veeam-object-storage-deleted-6e4d1832-2cf9-410d-a5e2-c12b33c7d9f7-e37c0dcd.md) |
| [Object Storage Settings Updated](../content/veeam-object-storage-settings-updated-1f6897bf-a05a-47b2-a5f9-4ba6fd34f715-2495202c.md) |
| [Objects Added to Malware Detection Exclusions](../content/veeam-objects-added-to-malware-detection-exclusions-a8ebf22b-a050-434c-8095-2267f206257a-fa725b38.md) |
| [Objects Deleted from Malware Detection Exclusions](../content/veeam-objects-deleted-from-malware-detection-exclusions-f4cad1aa-a1e2-46dc-bf09-6cf8dc67f0ca-74c313f4.md) |
| [Objects for Job Deleted](../content/veeam-objects-for-job-deleted-5367e8fc-a150-468f-84f2-90ac1dabef15-bd166779.md) |
| [Objects for Protection Group Changed](../content/veeam-objects-for-protection-group-changed-af97a601-8fac-4628-bdad-5fc0511236b2-2ecd6a78.md) |
| [Objects for Protection Group Deleted](../content/veeam-objects-for-protection-group-deleted-88a61215-b3e6-4c78-8acd-9078d9bcfdc3-48a7356b.md) |
| [Preferred Networks Deleted](../content/veeam-preferred-networks-deleted-e06b913f-7698-4b2c-96e6-d47a9f4f5de8-3b2c2137.md) |
| [Protection Group Deleted](../content/veeam-protection-group-deleted-5fda37e0-d67c-4e8d-b277-90e5eac2172c-601902cf.md) |
| [Protection Group Settings Updated](../content/veeam-protection-group-settings-updated-e9b9efa5-4e19-4716-840b-51ef2feeaad1-719cfef0.md) |
| [Recovery Token Deleted](../content/veeam-recovery-token-deleted-9f37ded4-f27a-4ef6-b5e6-de6430070808-4cb5b9b4.md) |
| [Restore Point Marked as Clean](../content/veeam-restore-point-marked-as-clean-c4c6cb50-9fc3-4ca9-a2df-22d527240309-2e0f7baf.md) |
| [Restore Point Marked as Infected](../content/veeam-restore-point-marked-as-infected-bad9d4b8-41cb-41ba-82c8-e20e771b3440-b2e91d35.md) |
| [SSH Credentials Changed](../content/veeam-ssh-credentials-changed-40b8e739-1077-42d8-9501-b68736c2c4d2-7a80fa5a.md) |
| [Scale-Out Backup Repository Deleted](../content/veeam-scale-out-backup-repository-deleted-4dc85727-573c-4722-8173-026e2a1d20db-db3c6213.md) |
| [Scale-Out Backup Repository Settings Updated](../content/veeam-scale-out-backup-repository-settings-updated-12006091-95a7-4f21-b474-f74b0480a138-3b450059.md) |
| [Service Provider Deleted](../content/veeam-service-provider-deleted-cbe9fcb2-8767-4965-887e-350710145386-0f9a0391.md) |
| [Service Provider Updated](../content/veeam-service-provider-updated-35fb4771-9b8f-47f7-bd5b-3085d584f7ce-ada19297.md) |
| [Storage Deleted](../content/veeam-storage-deleted-7cf8c19b-6cd2-4d0c-814b-45d34e68568b-1589fb76.md) |
| [Storage Settings Updated](../content/veeam-storage-settings-updated-be47e508-e35b-4c63-979b-a75b72102344-eda2a675.md) |
| [Subtenant Deleted](../content/veeam-subtenant-deleted-1c23715c-3a28-4b98-b135-fece6e7dcb8b-220743c9.md) |
| [Subtenant Updated](../content/veeam-subtenant-updated-e1d0d9ce-b7c9-4e28-883d-04429f80d6d7-75b596f8.md) |
| [SureBackup Job Failed](../content/veeam-surebackup-job-failed-b7409bbb-6f0c-43c4-bb63-b20add5eb717-80cf55f4.md) |
| [Tape Erase Job Started](../content/veeam-tape-erase-job-started-06ba509c-606e-4967-baee-21815ae61f8e-409f1252.md) |
| [Tape Library Deleted](../content/veeam-tape-library-deleted-ecf98b4a-3986-4739-879d-dd446e839153-859b6cf4.md) |
| [Tape Media Pool Deleted](../content/veeam-tape-media-pool-deleted-ceb625a3-a8d7-4a42-9ea1-40f01c337ecd-e4f01ed7.md) |
| [Tape Media Vault Deleted](../content/veeam-tape-media-vault-deleted-19ed623e-1b1c-45e0-ac74-c1e629fbf117-183c8886.md) |
| [Tape Medium Deleted](../content/veeam-tape-medium-deleted-d92b2d65-1037-41e2-8d04-c18b8403d895-bcb4c853.md) |
| [Tape Server Deleted](../content/veeam-tape-server-deleted-fda79d00-9e6a-46f8-b7a2-2bdccd5f598e-dd1c29f0.md) |
| [Tenant Password Changed](../content/veeam-tenant-password-changed-afec0070-2b46-4366-a272-e2d9cc8a50f2-b358d996.md) |
| [Tenant Quota Changed](../content/veeam-tenant-quota-changed-da25b390-b97a-4ea4-abe3-5bbd7f90642c-086a7eb8.md) |
| [Tenant Quota Deleted](../content/veeam-tenant-quota-deleted-16183d97-c348-4f72-a943-27e80c9dfbd5-bdfeb6ec.md) |
| [Tenant Replica Started](../content/veeam-tenant-replica-started-c4d891cd-4b22-419c-8f40-7603eb1cc3a3-3fe4373a.md) |
| [Tenant Replica Stopped](../content/veeam-tenant-replica-stopped-ef029652-d004-44e9-a70a-48dd71818aaa-b0a49469.md) |
| [Tenant State Changed](../content/veeam-tenant-state-changed-71711b77-486c-41d0-9de0-dcc411fa7b05-828436c4.md) |
| [User or Group Added](../content/veeam-user-or-group-added-25111c10-44b5-4275-996d-d62f15a7d072-2b624885.md) |
| [User or Group Deleted](../content/veeam-user-or-group-deleted-d297961f-f8a3-4f84-865d-ec3a07641699-ea4feb04.md) |
| [Virtual Lab Deleted](../content/veeam-virtual-lab-deleted-384e92a7-103c-4a47-945d-381ae9653f91-65be69c1.md) |
| [Virtual Lab Settings Updated](../content/veeam-virtual-lab-settings-updated-a21eccd5-0148-4f88-a5d7-a8f86e9e4d8e-be075442.md) |
| [WAN Accelerator Deleted](../content/veeam-wan-accelerator-deleted-5b19f19b-d92c-486f-be98-ba2c5945e240-ad4cbb3c.md) |
| [WAN Accelerator Settings Updated](../content/veeam-wan-accelerator-settings-updated-2e4fe360-ce67-433b-930e-42f83058dfd0-752109e1.md) |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Failed AzureAD logons but success logon to host](../content/standalone-content-failed-azuread-logons-but-success-logon-to-host-8ee967a2-a645-4832-85f4-72b635bcb3a6-d05c051f.md) | `Facility contains "auth"`<br>`ProcessName != "sudo"`<br>`SyslogMessage has "Accepted"` |
| [Failed host logons but success logon to AzureAD](../content/standalone-content-failed-host-logons-but-success-logon-to-azuread-1ce5e766-26ab-4616-b7c8-3b33ae321e80-db4ff93a.md) | `Facility contains "auth"`<br>`ProcessName != "sudo"`<br>`SyslogMessage has "from"`<br>`SyslogMessage has_any "Accepted,Disconnected,Disconnecting,[preauth],disconnect"` |
| [Multiple Password Reset by user](../content/standalone-content-multiple-password-reset-by-user-0b9ae89d-8cad-461c-808f-0494f70ad5c4-910658bf.md) | `Facility in "auth,authpriv"`<br>`SyslogMessage matchesregex ".*password changed for.*"` |
| [PulseConnectSecure - CVE-2021-22893 Possible Pulse Connect Secure RCE Vulnerability Attack](../content/standalone-content-pulseconnectsecure-cve-2021-22893-possible-pulse-connect-secure-rce-vulnerability-att-d0c82b7f-40b2-4180-a4d6-7aa0541b7599-46e4de61.md) |  |

### Defender Custom Detections (83)

**In solution [Cisco ISE](../solutions/cisco-ise.md):** `ProcessName has_any "CISE,CSCO"`

| Content Item |
|:-------------|
| [CiscoISE -  Command executed with the highest privileges from new IP](../content/cisco-ise-ciscoise-command-executed-with-the-highest-privileges-from-new-ip-xdr-1fa0da3e-ec99-484f-aadb-93f59764e158-a8ebd562.md) |
| [CiscoISE - Attempt to delete local store logs](../content/cisco-ise-ciscoise-attempt-to-delete-local-store-logs-xdr-b6549a28-d61c-476e-b350-4404352ee427-274287be.md) |
| [CiscoISE - Backup failed](../content/cisco-ise-ciscoise-backup-failed-xdr-4eddd44a-25e4-41af-930d-0c17218bec74-9c0af833.md) |
| [CiscoISE - Certificate has expired](../content/cisco-ise-ciscoise-certificate-has-expired-xdr-6107cba5-2974-4c22-8222-2a6f7bbea664-943209e0.md) |
| [CiscoISE - Command executed with the highest privileges by new user](../content/cisco-ise-ciscoise-command-executed-with-the-highest-privileges-by-new-user-xdr-e71890a2-5f61-4790-b1ed-cf1d92d3e398-2eca2f0b.md) |
| [CiscoISE - Device PostureStatus changed to non-compliant](../content/cisco-ise-ciscoise-device-posturestatus-changed-to-non-compliant-xdr-548a2eda-d3eb-46cc-8d4b-1601551629e4-392a4430.md) |
| [CiscoISE - Device changed IP in last 24 hours](../content/cisco-ise-ciscoise-device-changed-ip-in-last-24-hours-xdr-0c509e9b-121e-4951-9f9b-43722e052b4f-41b8886d.md) |
| [CiscoISE - ISE administrator password has been reset](../content/cisco-ise-ciscoise-ise-administrator-password-has-been-reset-xdr-e63b4d90-d0a8-4609-b187-babfcc7f86d7-5c54c9a0.md) |
| [CiscoISE - Log collector was suspended](../content/cisco-ise-ciscoise-log-collector-was-suspended-xdr-ce171782-1643-4f21-bbb7-fa954b1e6897-41cf9bde.md) |
| [CiscoISE - Log files deleted](../content/cisco-ise-ciscoise-log-files-deleted-xdr-21d3be4c-6088-4e76-b6eb-d25479019cb9-30c3ed3f.md) |

**In solution [CiscoWSA](../solutions/ciscowsa.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Cisco WSA - Access to unwanted site](../content/ciscowsa-cisco-wsa-access-to-unwanted-site-xdr-38029e86-030c-46c4-8a91-a2be7c74d74c-efbdea7b.md) |  |
| [Cisco WSA - Internet access from public IP](../content/ciscowsa-cisco-wsa-internet-access-from-public-ip-xdr-4250b050-e1c6-4926-af04-9484bbd7e94f-fd17392c.md) |  |
| [Cisco WSA - Multiple attempts to download unwanted file](../content/ciscowsa-cisco-wsa-multiple-attempts-to-download-unwanted-file-xdr-46b6c6fc-2c1a-4270-be10-9d444d83f027-44b4b787.md) |  |
| [Cisco WSA - Multiple errors to URL](../content/ciscowsa-cisco-wsa-multiple-errors-to-url-xdr-1db49647-435c-41ad-bf8c-7130ba75429d-f972cb5d.md) |  |
| [Cisco WSA - Multiple errors to resource from risky category](../content/ciscowsa-cisco-wsa-multiple-errors-to-resource-from-risky-category-xdr-ebf9db0c-ba7b-4249-b9ec-50a05fa7c7c9-447cef1f.md) |  |
| [Cisco WSA - Multiple infected files](../content/ciscowsa-cisco-wsa-multiple-infected-files-xdr-93186e3d-5dc2-4a00-a993-fa1448db8734-b58c1949.md) |  |
| [Cisco WSA - Suspected protocol abuse](../content/ciscowsa-cisco-wsa-suspected-protocol-abuse-xdr-6f756792-4888-48a5-97cf-40d9430dc932-90947aed.md) |  |
| [Cisco WSA - Unexpected URL](../content/ciscowsa-cisco-wsa-unexpected-url-xdr-010644fd-2830-4451-9e0e-606cc192f2e7-9c4f8a2a.md) |  |
| [Cisco WSA - Unexpected file type](../content/ciscowsa-cisco-wsa-unexpected-file-type-xdr-8e9d1f70-d529-4598-9d3e-5dd5164d1d02-225d4c2d.md) |  |
| [Cisco WSA - Unexpected uploads](../content/ciscowsa-cisco-wsa-unexpected-uploads-xdr-32c460ad-2d40-43e9-8ead-5cdd1d7a3163-4dcdd435.md) |  |
| [Cisco WSA - Unscannable file or scan error](../content/ciscowsa-cisco-wsa-unscannable-file-or-scan-error-xdr-9b61a945-ebcb-4245-b6e4-51f3addb5248-79d2abb7.md) |  |

**In solution [Digital Guardian Data Loss Prevention](../solutions/digital-guardian-data-loss-prevention.md):** `SyslogMessage contains "managed_device_id"`<br>`SyslogMessage contains "number_of_incidents"`

| Content Item |
|:-------------|
| [Digital Guardian - Bulk exfiltration to external domain](../content/digital-guardian-data-loss-prevention-digital-guardian-bulk-exfiltration-to-external-domain-xdr-5f75a873-b524-4ba5-a3b8-2c20db517148-0ea467c6.md) |
| [Digital Guardian - Exfiltration to external domain](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-external-domain-xdr-a19885c8-1e44-47e3-81df-d1d109f5c92d-e8f7fa89.md) |
| [Digital Guardian - Exfiltration to online fileshare](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-online-fileshare-xdr-f7b6ddef-c1e9-46f0-8539-dbba7fb8a5b8-fb39a0e4.md) |
| [Digital Guardian - Exfiltration to private email](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-to-private-email-xdr-edead9b5-243a-466b-ae78-2dae32ab1117-fc49b300.md) |
| [Digital Guardian - Exfiltration using DNS protocol](../content/digital-guardian-data-loss-prevention-digital-guardian-exfiltration-using-dns-protocol-xdr-39e25deb-49bb-4cdb-89c1-c466d596e2bd-fef624b5.md) |
| [Digital Guardian - Incident with not blocked action](../content/digital-guardian-data-loss-prevention-digital-guardian-incident-with-not-blocked-action-xdr-07bca129-e7d6-4421-b489-32abade0b6a7-07970f3e.md) |
| [Digital Guardian - Multiple incidents from user](../content/digital-guardian-data-loss-prevention-digital-guardian-multiple-incidents-from-user-xdr-e8901dac-2549-4948-b793-5197a5ed697a-01bfe433.md) |
| [Digital Guardian - Possible SMTP protocol abuse](../content/digital-guardian-data-loss-prevention-digital-guardian-possible-smtp-protocol-abuse-xdr-a374a933-f6c4-4200-8682-70402a9054dd-1a0c0b39.md) |
| [Digital Guardian - Sensitive data transfer over insecure channel](../content/digital-guardian-data-loss-prevention-digital-guardian-sensitive-data-transfer-over-insecure-channel-xdr-b52cda18-c1af-40e5-91f3-1fcbf9fa267e-c918e8e5.md) |
| [Digital Guardian - Unexpected protocol](../content/digital-guardian-data-loss-prevention-digital-guardian-unexpected-protocol-xdr-a14f2f95-bbd2-4036-ad59-e3aff132b296-0f43ac58.md) |

**In solution [GitLab](../solutions/gitlab.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [GitLab - Abnormal number of repositories deleted](../content/gitlab-gitlab-abnormal-number-of-repositories-deleted-xdr-3efd09bd-a582-4410-b7ec-5ff21cfad7bd-bc2cdf6a.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |
| [GitLab - Brute-force Attempts](../content/gitlab-gitlab-brute-force-attempts-xdr-2238d13a-cf05-4973-a83f-d12a25dbb153-c26b2c9b.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Application-Logs"` |
| [GitLab - External User Added to GitLab](../content/gitlab-gitlab-external-user-added-to-gitlab-xdr-c1544d8f-cbbd-4e35-8d32-5b9312279833-1711c9c9.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Application-Logs"` |
| [GitLab - Local Auth - No MFA](../content/gitlab-gitlab-local-auth-no-mfa-xdr-e0b45487-5c79-482d-8ac0-695de8c031af-47117acb.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |
| [GitLab - Personal Access Tokens creation over time](../content/gitlab-gitlab-personal-access-tokens-creation-over-time-xdr-4d6d8b0e-6d9a-4857-a141-f5d89393cddb-5de3191d.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |
| [GitLab - Repository visibility to Public](../content/gitlab-gitlab-repository-visibility-to-public-xdr-8b291c3d-90ba-4ebf-af2c-0283192d430e-8048e756.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |
| [GitLab - User Impersonation](../content/gitlab-gitlab-user-impersonation-xdr-0f4f16a2-b464-4c10-9a42-993da3e15a40-f1a788b3.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |

**In solution [Infoblox NIOS](../solutions/infoblox-nios.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Excessive NXDOMAIN DNS Queries](../content/infoblox-nios-excessive-nxdomain-dns-queries-xdr-b8266f81-2715-41a6-9062-42486cbc9c73-19a1b193.md) | `SyslogMessage !has "response:"`<br>`SyslogMessage has_all "client"` |
| [Potential DHCP Starvation Attack](../content/infoblox-nios-potential-dhcp-starvation-attack-xdr-57e56fc9-417a-4f41-a579-5475aea7b8ce-1b6fef02.md) |  |

**In solution [OracleDatabaseAudit](../solutions/oracledatabaseaudit.md):** `SyslogMessage contains "Oracle Unified Audit"`

| Content Item |
|:-------------|
| [OracleDBAudit - Connection to database from external IP](../content/oracledatabaseaudit-oracledbaudit-connection-to-database-from-external-ip-xdr-54aa2c17-acfd-4e3a-a1c4-99c88cf34ebe-8db5d7e2.md) |
| [OracleDBAudit - Connection to database from unknown IP](../content/oracledatabaseaudit-oracledbaudit-connection-to-database-from-unknown-ip-xdr-80b1dd6d-1aea-471e-be7a-a4a0afdeec80-3c5c1190.md) |
| [OracleDBAudit - Multiple tables dropped in short time](../content/oracledatabaseaudit-oracledbaudit-multiple-tables-dropped-in-short-time-xdr-b3aa0e5a-75a2-4613-80ec-93a1be3aeb8f-31037747.md) |
| [OracleDBAudit - New user account](../content/oracledatabaseaudit-oracledbaudit-new-user-account-xdr-cca7b348-e904-4a7a-8f26-d22d4d477119-4aec7ed5.md) |
| [OracleDBAudit - Query on Sensitive Table](../content/oracledatabaseaudit-oracledbaudit-query-on-sensitive-table-xdr-d7fdcad5-ce96-4db6-9a5e-4a86a5166e5e-d3e8a81e.md) |
| [OracleDBAudit - SQL injection patterns](../content/oracledatabaseaudit-oracledbaudit-sql-injection-patterns-xdr-ab352f0d-7c55-4ab2-a22e-b1c2d995e193-6486309a.md) |
| [OracleDBAudit - Shutdown Server](../content/oracledatabaseaudit-oracledbaudit-shutdown-server-xdr-27cc2cdc-ba67-4906-a6ef-ecbc9c284f4e-33dba72c.md) |
| [OracleDBAudit - Unusual user activity on multiple tables](../content/oracledatabaseaudit-oracledbaudit-unusual-user-activity-on-multiple-tables-xdr-75024e1c-26e7-4e73-821d-95e5decdd8db-3c9900ac.md) |
| [OracleDBAudit - User activity after long inactivity time](../content/oracledatabaseaudit-oracledbaudit-user-activity-after-long-inactivity-time-xdr-5e93a535-036b-4570-9e58-d8992f30e1ae-2e7c9f42.md) |
| [OracleDBAudit - User connected to database from new IP](../content/oracledatabaseaudit-oracledbaudit-user-connected-to-database-from-new-ip-xdr-39a0995e-f4a9-4869-a0ae-36d6d9049bfd-3cb7cffb.md) |

**In solution [Pulse Connect Secure](../solutions/pulse-connect-secure.md):** `Facility == "local7"`

| Content Item |
|:-------------|
| [PulseConnectSecure - Large Number of Distinct Failed User Logins](../content/pulse-connect-secure-pulseconnectsecure-large-number-of-distinct-failed-user-logins-xdr-1fa1528e-f746-4794-8a41-14827f4cb798-a4cf4125.md) |
| [PulseConnectSecure - Potential Brute Force Attempts](../content/pulse-connect-secure-pulseconnectsecure-potential-brute-force-attempts-xdr-34663177-8abf-4db1-b0a4-5683ab273f44-89bb16d4.md) |

**In solution [Sophos XG Firewall](../solutions/sophos-xg-firewall.md):** `Facility == "local0"`

| Content Item |
|:-------------|
| [Excessive Amount of Denied Connections from a Single Source](../content/sophos-xg-firewall-excessive-amount-of-denied-connections-from-a-single-source-xdr-3d645a88-2724-41a7-adea-db74c439cf79-10809469.md) |
| [Port Scan Detected](../content/sophos-xg-firewall-port-scan-detected-xdr-427e4c9e-8cf4-4094-a684-a2d060dbca38-4f9ea5b3.md) |

**In solution [Symantec Endpoint Protection](../solutions/symantec-endpoint-protection.md):** `ProcessName == "SymantecServer"`

| Content Item |
|:-------------|
| [Excessive Blocked Traffic Events Generated by User](../content/symantec-endpoint-protection-excessive-blocked-traffic-events-generated-by-user-xdr-fa0ab69c-7124-4f62-acdd-61017cf6ce89-af4c075b.md) |
| [Malware Detected](../content/symantec-endpoint-protection-malware-detected-xdr-072ee087-17e1-474d-b162-bbe38bcab9f9-1bc99819.md) |

**In solution [Symantec VIP](../solutions/symantec-vip.md):** `Facility == "local5"`

| Content Item |
|:-------------|
| [ClientDeniedAccess](../content/symantec-vip-clientdeniedaccess-xdr-a9956d3a-07a9-44a6-a279-081a85020cae-8757d89e.md) |
| [Excessive Failed Authentication from Invalid Inputs](../content/symantec-vip-excessive-failed-authentication-from-invalid-inputs-xdr-c775a46b-21b1-46d7-afa6-37e3e577a27b-f3b8d4e5.md) |

**In solution [SymantecProxySG](../solutions/symantecproxysg.md):** `Computer == "datasource"`<br>`Facility == "local0"`

| Content Item |
|:-------------|
| [Excessive Denied Proxy Traffic](../content/symantecproxysg-excessive-denied-proxy-traffic-xdr-7a58b253-0ef2-4248-b4e5-c350f15a8346-093e0960.md) |
| [User Accessed Suspicious URL Categories](../content/symantecproxysg-user-accessed-suspicious-url-categories-xdr-fb0f4a93-d8ad-4b54-9931-85bdb7550f90-4396e314.md) |

**In solution [Syslog](../solutions/syslog.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Failed logon attempts in authpriv](../content/syslog-failed-logon-attempts-in-authpriv-xdr-e7ec9fa6-e7f7-41ed-a34b-b956837a3ee6-9cd7bbc4.md) | `Facility == "authpriv"`<br>`SyslogMessage has "authentication failure"`<br>`SyslogMessage has "uid=0"`<br>`SyslogMessage has "user unknown"` |
| [NRT Squid proxy events related to mining pools](../content/syslog-nrt-squid-proxy-events-related-to-mining-pools-xdr-dd03057e-4347-4853-bf1e-2b2d21eb4e59-2e6291c3.md) | `ProcessName contains "squid"` |
| [SFTP File transfer above threshold](../content/syslog-sftp-file-transfer-above-threshold-xdr-bb6a74c8-889d-4c6e-8412-7d5efe33f4ed-df2c2c95.md) | `ProcessName has "sftp"`<br>`SyslogMessage has "bytes read"`<br>`SyslogMessage has "close"`<br>`SyslogMessage has "session opened for"` |
| [SFTP File transfer folder count above threshold](../content/syslog-sftp-file-transfer-folder-count-above-threshold-xdr-7355434e-09d5-4401-b56d-e03e9379dfb1-feefef4f.md) | `ProcessName has "sftp"`<br>`SyslogMessage has "bytes read"`<br>`SyslogMessage has "close"`<br>`SyslogMessage has "session opened for"` |
| [SSH - Potential Brute Force](../content/syslog-ssh-potential-brute-force-xdr-e1ce0eab-10d1-4aae-863f-9a383345ba88-622d024c.md) | `ProcessName == "sshd"`<br>`SyslogMessage contains "Failed password for invalid user"` |
| [Squid proxy events for ToR proxies](../content/syslog-squid-proxy-events-for-tor-proxies-xdr-90d3f6ec-80fb-48e0-9937-2c70c9df9bad-581b8b35.md) | `ProcessName contains "squid"` |
| [Squid proxy events related to mining pools](../content/syslog-squid-proxy-events-related-to-mining-pools-xdr-80733eb7-35b2-45b6-b2b8-3c51df258206-715ff51b.md) | `ProcessName contains "squid"` |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Domain entity to Syslog](../content/threat-intelligence-new-ti-map-domain-entity-to-syslog-xdr-cd19434e-10f2-4e2f-b3c1-ce6f08ac5357-7801c9d5.md) |  |
| [TI Map URL Entity to Syslog Data](../content/threat-intelligence-new-ti-map-url-entity-to-syslog-data-xdr-4de24a28-dcd0-4a0d-bf14-96d8483dc05a-3aeaa660.md) |  |

**In solution [VMWareESXi](../solutions/vmwareesxi.md):** `ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"`

| Content Item |
|:-------------|
| [VMware ESXi - Dormant VM started](../content/vmwareesxi-vmware-esxi-dormant-vm-started-xdr-4cdcd5d8-89df-4076-a917-bc50abb9f2ab-4d6c9f36.md) |
| [VMware ESXi - Low patch disk space](../content/vmwareesxi-vmware-esxi-low-patch-disk-space-xdr-48d992ba-d404-4159-a8c6-46f51d1325c7-464661b4.md) |
| [VMware ESXi - Low temp directory space](../content/vmwareesxi-vmware-esxi-low-temp-directory-space-xdr-2ee727f7-b7c2-4034-b6c9-d245d5a29343-a4815b96.md) |
| [VMware ESXi - Multiple Failed Shell Login via SSH](../content/vmwareesxi-vmware-esxi-multiple-failed-shell-login-via-ssh-xdr-22d177d5-588c-4f1a-a332-2695f52079bb-f8b53044.md) |
| [VMware ESXi - Multiple VMs stopped](../content/vmwareesxi-vmware-esxi-multiple-vms-stopped-xdr-5fe1af14-cd40-48ff-b581-3a12a1f90785-1a15bb38.md) |
| [VMware ESXi - Multiple new VMs started](../content/vmwareesxi-vmware-esxi-multiple-new-vms-started-xdr-bdea247f-7d17-498c-ac0e-c7e764cbdbbe-9883930d.md) |
| [VMware ESXi - New VM started](../content/vmwareesxi-vmware-esxi-new-vm-started-xdr-0f4a80de-344f-47c0-bc19-cb120c59b6f0-17e4ef21.md) |
| [VMware ESXi - Root impersonation](../content/vmwareesxi-vmware-esxi-root-impersonation-xdr-23a3cf72-9497-408e-8144-87958a60d31a-31853188.md) |
| [VMware ESXi - Root login](../content/vmwareesxi-vmware-esxi-root-login-xdr-deb448a8-6a9d-4f8c-8a95-679a0a2cd62c-7c86fec3.md) |
| [VMware ESXi - Root password changed](../content/vmwareesxi-vmware-esxi-root-password-changed-xdr-17b0ea43-5aeb-4dc4-ac3a-be84acb8d5b7-9d93de44.md) |
| [VMware ESXi - SSH Enable on ESXi Host](../content/vmwareesxi-vmware-esxi-ssh-enable-on-esxi-host-xdr-4f5b5d79-ff4e-4edd-ae3e-9e1187f0b924-6dc3527f.md) |
| [VMware ESXi - Shared or stolen root account](../content/vmwareesxi-vmware-esxi-shared-or-stolen-root-account-xdr-9c496d6c-42a3-4896-9b6c-00254386928f-231a0c47.md) |
| [VMware ESXi - Unexpected disk image](../content/vmwareesxi-vmware-esxi-unexpected-disk-image-xdr-395c5560-ddc2-45b2-aafe-2e3f64528d3d-799b4b07.md) |
| [VMware ESXi - VM stopped](../content/vmwareesxi-vmware-esxi-vm-stopped-xdr-43889f30-7bce-4d8a-93bb-29c9615ca8dd-172d8e63.md) |

### Hunting Queries (88)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Linux security related process termination activity detected](../content/apache-log4j-vulnerability-detection-linux-security-related-process-termination-activity-detected-020b05d3-6447-402c-87b6-f8faff7c7e19-e5bfe56c.md) | `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"` |
| [Possible Container Miner related artifacts detected](../content/apache-log4j-vulnerability-detection-possible-container-miner-related-artifacts-detected-6fee32b3-3271-4a3f-9b01-dbd9432a1707-c7bdf860.md) | `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"` |
| [Possible Linux attack toolkit detected via Syslog data](../content/apache-log4j-vulnerability-detection-possible-linux-attack-toolkit-detected-via-syslog-data-09e45ec6-ac42-4b5a-be69-54623c4aa062-48341e65.md) | `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"` |
| [Possible exploitation of Apache log4j component detected](../content/apache-log4j-vulnerability-detection-possible-exploitation-of-apache-log4j-component-detected-38cc38c3-bd6c-470e-ae1a-3136a9ded97f-aa82fa46.md) | `SyslogMessage has "AUOMS_EXECVE"`<br>`SyslogMessage has "jndi"`<br>`SyslogMessage has_any "corba,dns,iiop,ldap,nds,nis,rmi"` |
| [Suspicious Base64 download activity detected](../content/apache-log4j-vulnerability-detection-suspicious-base64-download-activity-detected-78882f9a-f3ef-4010-973c-3f6336f5bef7-90a64218.md) | `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"` |
| [Suspicious Shell script detected](../content/apache-log4j-vulnerability-detection-suspicious-shell-script-detected-3e43fe23-c6c0-45ca-b680-263e8afada95-d9c4f52e.md) | `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"` |
| [Suspicious manipulation of firewall detected via Syslog data](../content/apache-log4j-vulnerability-detection-suspicious-manipulation-of-firewall-detected-via-syslog-data-e178baf5-3cf3-4960-8ca4-8da6d90d8206-be0d2edd.md) | `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"` |

**In solution [CTERA](../solutions/ctera.md):** `ProcessName == "gw-audit"`

| Hunting Query |
|:-------------|
| [CTERA Batch Access Denied Detection](../content/ctera-ctera-batch-access-denied-detection-26f7d89a-b7b7-47cb-ad11-281f66c17c3d-8e6c5c0a.md) |
| [CTERA Batch File Deletions Detection](../content/ctera-ctera-batch-file-deletions-detection-23206903-0c36-4d68-ba4b-169c67355b53-1167ebd9.md) |
| [CTERA Permission Change Detection](../content/ctera-ctera-permission-change-detection-694ce74e-968b-4ca0-ae24-53bcfd87bf0a-8a5d3bf9.md) |

**In solution [Cisco ISE](../solutions/cisco-ise.md):** `ProcessName has_any "CISE,CSCO"`

| Hunting Query |
|:-------------|
| [CiscoISE - Attempts to suspend the log collector](../content/cisco-ise-ciscoise-attempts-to-suspend-the-log-collector-abea259e-7d56-48d8-ae47-d159929eeed8-7b5a647e.md) |
| [CiscoISE - Authentication attempts to suspended user account](../content/cisco-ise-ciscoise-authentication-attempts-to-suspended-user-account-72f60667-2a6d-421d-b98d-3d7c3b37a0e5-48bda20d.md) |
| [CiscoISE - Dynamic authorization failed](../content/cisco-ise-ciscoise-dynamic-authorization-failed-98d1384d-5aef-430c-875c-3b4434afb003-25854703.md) |
| [CiscoISE - Expired certificate in the client certificates chain](../content/cisco-ise-ciscoise-expired-certificate-in-the-client-certificates-chain-c6ebac93-18af-43e3-b757-d6cb147a74b9-92fbd867.md) |
| [CiscoISE - Failed authentication events](../content/cisco-ise-ciscoise-failed-authentication-events-9cb9ef9e-4f4d-4437-8abe-249589e72931-e378436d.md) |
| [CiscoISE - Failed login attempts via SSH CLI (users)](../content/cisco-ise-ciscoise-failed-login-attempts-via-ssh-cli-users-64b63d2d-a867-4451-bf74-f2310398498e-eaeb0a3d.md) |
| [CiscoISE - Guest authentication failed](../content/cisco-ise-ciscoise-guest-authentication-failed-3935b084-2fa1-461a-b920-1e20c1acff7b-43fc9aa4.md) |
| [CiscoISE - Guest authentication succeeded](../content/cisco-ise-ciscoise-guest-authentication-succeeded-377a4eb8-ced4-4e2b-a2f5-731db8f78275-d48bc131.md) |
| [CiscoISE - Rare or new useragent](../content/cisco-ise-ciscoise-rare-or-new-useragent-32abe28a-c1c8-4eb4-adfb-858abdbacbfe-fd92f37c.md) |
| [CiscoISE - Sources with high number of 'Failed Authentication' events](../content/cisco-ise-ciscoise-sources-with-high-number-of-'failed-authentication'-events-4fb45425-b758-41d8-80bc-843b5b0f119e-4f32de58.md) |

**In solution [CiscoWSA](../solutions/ciscowsa.md):** `ProcessName == "cisco_wsa"`

| Hunting Query |
|:-------------|
| [Cisco WSA - Blocked files](../content/ciscowsa-cisco-wsa-blocked-files-ebbd2b87-44c6-481a-8e4f-eaf5aa76e017-c8c3deae.md) |
| [Cisco WSA - Potentially risky resources](../content/ciscowsa-cisco-wsa-potentially-risky-resources-8c35faed-a8cf-4d8d-8c67-f14f2ff6e7e9-51d7d5f5.md) |
| [Cisco WSA - Rare URL with error](../content/ciscowsa-cisco-wsa-rare-url-with-error-88edb5d8-3ad9-4004-aefa-43c289483935-b66ea2f1.md) |
| [Cisco WSA - Rare aplications](../content/ciscowsa-cisco-wsa-rare-aplications-686ec2d3-fdbb-4fa2-b834-ff1d0f2486fb-ba5bc5d5.md) |
| [Cisco WSA - Top URLs](../content/ciscowsa-cisco-wsa-top-urls-aaf6ba04-7a00-401e-a650-06e213f3bfbc-0cb5da27.md) |
| [Cisco WSA - Top aplications](../content/ciscowsa-cisco-wsa-top-aplications-6d4d7689-5e1d-4687-b1fc-eb0b7340c9a3-4c669894.md) |
| [Cisco WSA - URL shorteners](../content/ciscowsa-cisco-wsa-url-shorteners-04582ef2-42be-4371-9ecf-635337c92ddb-7234b2bf.md) |
| [Cisco WSA - Uncategorized URLs](../content/ciscowsa-cisco-wsa-uncategorized-urls-deddf5e8-8fee-4ec5-9121-415eb954c34d-f9f36aaa.md) |
| [Cisco WSA - Uploaded files](../content/ciscowsa-cisco-wsa-uploaded-files-9d08418d-e21e-4fd6-b9bc-d80ce786d2da-f56bd319.md) |
| [Cisco WSA - User errors](../content/ciscowsa-cisco-wsa-user-errors-77ec347d-db28-4556-8a5a-dbc2ec7c9461-9488ff9c.md) |

**In solution [Digital Guardian Data Loss Prevention](../solutions/digital-guardian-data-loss-prevention.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Digital Guardian - Files sent by users](../content/digital-guardian-data-loss-prevention-digital-guardian-files-sent-by-users-66dd7ab7-bbc0-48b7-a3b9-4e71e610df48-fff8bb41.md) |  |
| [Digital Guardian - Incident domains](../content/digital-guardian-data-loss-prevention-digital-guardian-incident-domains-444c91d4-e4b8-4adc-9b05-61fe908441b8-770c2898.md) |  |
| [Digital Guardian - Insecure file transfer sources](../content/digital-guardian-data-loss-prevention-digital-guardian-insecure-file-transfer-sources-196930a4-bd79-4800-b2bb-582a8f1c8dd4-173dbc52.md) |  |
| [Digital Guardian - Inspected files](../content/digital-guardian-data-loss-prevention-digital-guardian-inspected-files-e459b709-55f7-48b6-8afc-0ae1062d3584-7b579b48.md) |  |
| [Digital Guardian - New incidents](../content/digital-guardian-data-loss-prevention-digital-guardian-new-incidents-ae482a2c-b4e7-46fc-aeb7-744f7aad27ea-17962b79.md) |  |
| [Digital Guardian - Rare Urls](../content/digital-guardian-data-loss-prevention-digital-guardian-rare-urls-b9a69da9-1ca0-4e09-a24f-5d88d57e0402-94010434.md) |  |
| [Digital Guardian - Rare destination ports](../content/digital-guardian-data-loss-prevention-digital-guardian-rare-destination-ports-82cba92e-fe2f-4bba-9b46-647040b24090-ebe03fc4.md) |  |
| [Digital Guardian - Rare network protocols](../content/digital-guardian-data-loss-prevention-digital-guardian-rare-network-protocols-8ab2f0db-baa1-495c-a8dd-718b81d0b8c7-37c677d6.md) |  |
| [Digital Guardian - Urls used](../content/digital-guardian-data-loss-prevention-digital-guardian-urls-used-310433ca-67aa-406d-bbdf-c167a474b0a0-6a1b384a.md) |  |
| [Digital Guardian - Users' incidents](../content/digital-guardian-data-loss-prevention-digital-guardian-users'-incidents-83d5652c-025c-4cee-9f33-3bc114648859-8c54f914.md) |  |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - key-shaped secrets already in your logs (30-day sweep)](../content/dugganusa-threat-intelligence-dugganusa-key-shaped-secrets-already-in-your-logs-30-day-sweep-9eb2060f-fcd7-4e1e-b779-07a69e7a458c-0dd6ba9f.md) |  |

**In solution [McAfee ePolicy Orchestrator](../solutions/mcafee-epolicy-orchestrator.md):** `ProcessName contains "EPOEvents"`<br>`SyslogMessage contains "<EPOevent>"`<br>`SyslogMessage contains "<UpdateEvents>"`

| Hunting Query |
|:-------------|
| [McAfee ePO - Agent Errors](../content/mcafee-epolicy-orchestrator-mcafee-epo-agent-errors-dff3c841-6e3e-432e-ad68-3ddd7326bc01-af48929b.md) |
| [McAfee ePO - Applications blocked or contained](../content/mcafee-epolicy-orchestrator-mcafee-epo-applications-blocked-or-contained-e838519b-1f03-417f-863b-6c1a141677ee-1c08ae78.md) |
| [McAfee ePO - Email Treats](../content/mcafee-epolicy-orchestrator-mcafee-epo-email-treats-851b63f1-cc5d-44d5-b505-9444a5e87076-d091dc76.md) |
| [McAfee ePO - Infected Systems](../content/mcafee-epolicy-orchestrator-mcafee-epo-infected-systems-2e7a56fb-ffff-491c-bdee-e772f83c47e2-d206daf3.md) |
| [McAfee ePO - Infected files by source](../content/mcafee-epolicy-orchestrator-mcafee-epo-infected-files-by-source-e83b72a0-60dd-4d65-b1c2-582766f2f181-692fcc32.md) |
| [McAfee ePO - Long term infected systems](../content/mcafee-epolicy-orchestrator-mcafee-epo-long-term-infected-systems-a65e4129-d936-4165-bc08-699f9151aa26-808b025f.md) |
| [McAfee ePO - Objects not scanned](../content/mcafee-epolicy-orchestrator-mcafee-epo-objects-not-scanned-5be4adb7-52ee-4416-b39d-0c03cf0fb661-b8471301.md) |
| [McAfee ePO - Scan Errors](../content/mcafee-epolicy-orchestrator-mcafee-epo-scan-errors-901e6982-39ed-4759-9451-de1a3826182f-f01964b9.md) |
| [McAfee ePO - Sources with multiple threats](../content/mcafee-epolicy-orchestrator-mcafee-epo-sources-with-multiple-threats-1ef23489-a840-4b43-b33d-a921da24c85c-b0e3a338.md) |
| [McAfee ePO - Threats detected and not blocked, cleaned or deleted](../content/mcafee-epolicy-orchestrator-mcafee-epo-threats-detected-and-not-blocked,-cleaned-or-deleted-80c5904d-6a36-4b7c-82d4-180023a1f8b4-c8a11efd.md) |

**In solution [Nasuni](../solutions/nasuni.md):** `SyslogMessage matchesregex "(nasuni.)([0-9A-Za-z]{8}-[0-9A-Za-z]{4}-[0-9A-Za-z]{4}-[0-9A-Za-z]{4}-[0-9A-Za-z]{1})"`

| Hunting Query |
|:-------------|
| [Nasuni File Delete Activity](../content/nasuni-nasuni-file-delete-activity-64a3477e-d06f-4491-86a5-6f99702e267f-9caf20b1.md) |

**In solution [OracleDatabaseAudit](../solutions/oracledatabaseaudit.md):** `SyslogMessage contains "Oracle Unified Audit"`

| Hunting Query |
|:-------------|
| [OracleDBAudit - Action by Ip](../content/oracledatabaseaudit-oracledbaudit-action-by-ip-b43e074f-b630-4a16-80e5-138f4b6b64fb-d7d05129.md) |
| [OracleDBAudit - Action by user](../content/oracledatabaseaudit-oracledbaudit-action-by-user-e0b49a22-1c63-4572-b913-b3f31b8e9edf-ba650a07.md) |
| [OracleDBAudit - Active Users](../content/oracledatabaseaudit-oracledbaudit-active-users-859c26cc-a779-4259-b981-6c6bc8f6402b-701e81f8.md) |
| [OracleDBAudit - Audit large queries](../content/oracledatabaseaudit-oracledbaudit-audit-large-queries-ba5e1a88-2054-4bda-a6e0-20008148ae6e-b8eed56b.md) |
| [OracleDBAudit - Dropped Tables](../content/oracledatabaseaudit-oracledbaudit-dropped-tables-e74b944a-c438-4949-b4d0-cdfe3a9354c9-0dd5f3b4.md) |
| [OracleDBAudit - Inactive Users](../content/oracledatabaseaudit-oracledbaudit-inactive-users-2c7bbbe1-17cb-44ec-be63-fbb37b609403-632ec36a.md) |
| [OracleDBAudit - Top tables queries](../content/oracledatabaseaudit-oracledbaudit-top-tables-queries-b8fcb5b8-254c-4d49-865e-403b8453f487-bdf84abe.md) |
| [OracleDBAudit - Users Privileges Review](../content/oracledatabaseaudit-oracledbaudit-users-privileges-review-46bbb4e9-fdeb-45dc-b4df-e4cee0f90ef0-ccae9e98.md) |
| [OracleDBAudit - Users connected to databases during non-operational hours.](../content/oracledatabaseaudit-oracledbaudit-users-connected-to-databases-during-non-operational-hours.-48fa6c2c-6e30-49e1-bc94-744212f99bfe-9ab227bc.md) |
| [OracleDBAudit - Users with new privileges](../content/oracledatabaseaudit-oracledbaudit-users-with-new-privileges-6be9634e-6661-4bff-98f1-4a743d7231a5-119d0684.md) |

**In solution [Syslog](../solutions/syslog.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Crypto currency miners EXECVE](../content/syslog-crypto-currency-miners-execve-1ef1c38f-26dd-4e28-b884-5b3665352648-c1378546.md) |  |
| [Editing Linux scheduled tasks through Crontab](../content/syslog-editing-linux-scheduled-tasks-through-crontab-6f0f1821-5981-408a-930b-8b2ca60e9e6c-5de4e857.md) | `Facility == "cron"`<br>`ProcessName == "crontab"`<br>`SeverityLevel == "info"` |
| [Linux scheduled task Aggregation](../content/syslog-linux-scheduled-task-aggregation-eb09da09-6f6c-4502-bf74-f7b9f1343539-ae42cc38.md) | `Facility == "cron"`<br>`ProcessName in "CRON,CROND"`<br>`SyslogMessage contains "CMD"` |
| [Rare process running on a Linux host](../content/syslog-rare-process-running-on-a-linux-host-d0ae35df-0eaf-491f-b23e-8190e4f3ffe9-bece04a6.md) |  |
| [SCX Execute RunAs Providers](../content/syslog-scx-execute-runas-providers-0d298a1d-1a08-4f4b-8b28-687bfe0012e8-bc82896d.md) | `SyslogMessage has "AUOMS_EXECVE"` |
| [Squid commonly abused TLDs](../content/syslog-squid-commonly-abused-tlds-7aaa7675-1580-47d8-a404-039cb7284279-58ed2cc3.md) | `ProcessName contains "squid"` |
| [Squid data volume timeseries anomalies](../content/syslog-squid-data-volume-timeseries-anomalies-e472c490-4792-4f12-8b6b-6ab3e0404d35-8dc40325.md) | `ProcessName contains "squid"` |
| [Squid malformed requests](../content/syslog-squid-malformed-requests-edbeec9f-86b9-475d-8a42-cc7b95ad2baa-73064f82.md) | `ProcessName contains "squid"` |
| [Suspicious crytocurrency mining related threat activity detected](../content/syslog-suspicious-crytocurrency-mining-related-threat-activity-detected-005d6e3c-7453-46f6-aef3-f59695594545-4f6cf014.md) | `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"` |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [TI Map File Entity to Syslog Event](../content/threat-intelligence-ti-map-file-entity-to-syslog-event-18f7de84-de55-4983-aca3-a18bc846b4e0-26e4aa14.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [TI Map File Entity to Syslog Event](../content/threat-intelligence-new-ti-map-file-entity-to-syslog-event-f624417d-9e4e-462e-93e7-53ab7686a479-b72d3476.md) |  |

**In solution [VMWareESXi](../solutions/vmwareesxi.md):** `ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"`

| Hunting Query |
|:-------------|
| [VMware ESXi - Download errors](../content/vmwareesxi-vmware-esxi-download-errors-6702f91d-c764-497b-8d67-1cce8a33b895-040e68b2.md) |
| [VMware ESXi - List of dormant users.](../content/vmwareesxi-vmware-esxi-list-of-dormant-users.-a0f32708-e6fb-427f-94d2-b09cf64acdf8-1dadc601.md) |
| [VMware ESXi - List of powered off VMs](../content/vmwareesxi-vmware-esxi-list-of-powered-off-vms-b8d23b5d-3fb0-4265-9f4f-8878bc87471d-e2ff8382.md) |
| [VMware ESXi - List of powered on VMs](../content/vmwareesxi-vmware-esxi-list-of-powered-on-vms-9148aa96-1480-4150-9ed7-bacaae322260-8d5bc41f.md) |
| [VMware ESXi - List of unused VMs](../content/vmwareesxi-vmware-esxi-list-of-unused-vms-d69f0373-f424-4f17-a34a-8379974fec6e-3f08bd25.md) |
| [VMware ESXi - List of virtual disks (images)](../content/vmwareesxi-vmware-esxi-list-of-virtual-disks-images-9a90ccdd-2091-447f-bea2-e8a5125c8dde-c04cd3c3.md) |
| [VMware ESXi - NFC download activities](../content/vmwareesxi-vmware-esxi-nfc-download-activities-b5424011-314b-4ddc-95db-12d2b6f1ce96-eec0ef56.md) |
| [VMware ESXi - Root logins](../content/vmwareesxi-vmware-esxi-root-logins-e04a7f8e-1a47-4390-943d-a6cabbf4ec6e-a35f9c9c.md) |
| [VMware ESXi - Root logins failures](../content/vmwareesxi-vmware-esxi-root-logins-failures-fc6c0440-1bb6-4661-89e9-4cb2c8f1e5e2-48dd363d.md) |
| [VMware ESXi - VM high resource load](../content/vmwareesxi-vmware-esxi-vm-high-resource-load-3467bb11-7cbf-49f7-9e71-c3d0da327af5-9c6a697a.md) |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Disabled accounts using Squid proxy](../content/standalone-content-disabled-accounts-using-squid-proxy-959fe0f0-7ac0-467c-944f-5b8c6fdc9e72-ec4ae627.md) | `ProcessName contains "squid"` |
| [First SSH password logon for an account on a host](../content/standalone-content-first-ssh-password-logon-for-an-account-on-a-host-17c67860-20da-4eea-adc4-78d9e69d9f9e-9a1211c7.md) | `ProcessName startswith "sshd"`<br>`SyslogMessage startswith "Accepted keyboard-interactive"`<br>`SyslogMessage startswith "Accepted password for"` |
| [Root command after SSH logon to a password-disabled account](../content/standalone-content-root-command-after-ssh-logon-to-a-password-disabled-account-2e08acac-326e-4068-98b7-467f277cf543-7789a766.md) | `ProcessName == "sudo"`<br>`ProcessName startswith "sshd"`<br>`SyslogMessage has "COMMAND="`<br>`SyslogMessage has "ran command"`<br>`SyslogMessage startswith "Accepted keyboard-interactive"`<br>`SyslogMessage startswith "Accepted password for"` |
| [SSH password logon for a password-disabled account](../content/standalone-content-ssh-password-logon-for-a-password-disabled-account-928b860d-f424-4bde-a95f-18f12ef2ad9b-e9e9b9a8.md) | `ProcessName startswith "sshd"`<br>`SyslogMessage startswith "Accepted keyboard-interactive"`<br>`SyslogMessage startswith "Accepted password for"` |
| [Tracking Password Changes](../content/standalone-content-tracking-password-changes-bac44fe4-c0bc-4e90-aa48-2e346fda803f-28bae834.md) |  |

### Workbooks (54)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):** `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"`<br>`SyslogMessage has "jndi"`<br>`SyslogMessage has_any "corba,dns,iiop,ldap,nds,nis,rmi"`

| Workbook |
|:-------------|
| [Log4jPostCompromiseHunting](../content/apache-log4j-vulnerability-detection-log4jpostcompromisehunting-8811d292.md) |

**In solution [Barracuda CloudGen Firewall](../solutions/barracuda-cloudgen-firewall.md):** `ProcessName == "box_Firewall_Activity"`

| Workbook |
|:-------------|
| [Barracuda](../content/barracuda-cloudgen-firewall-barracuda-9d8c6fb5.md) |

**In solution [CTERA](../solutions/ctera.md):** `ProcessName == "gw-audit"`<br>`SyslogMessage contains "ctera_audit"`<br>`SyslogMessage contains "op=delete"`

| Workbook |
|:-------------|
| [CTERA_Workbook](../content/ctera-ctera-workbook-5bba0e18.md) |

**In solution [Cisco ISE](../solutions/cisco-ise.md):** `ProcessName has_any "CISE,CSCO"`

| Workbook |
|:-------------|
| [CiscoISE](../content/cisco-ise-ciscoise-0e0e86f8.md) |

**In solution [Cisco SD-WAN](../solutions/cisco-sd-wan.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CiscoSDWAN](../content/cisco-sd-wan-ciscosdwan-1291f60c.md) |  |

**In solution [CiscoMeraki](../solutions/ciscomeraki.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CiscoMerakiWorkbook](../content/ciscomeraki-ciscomerakiworkbook-efe4feca.md) |  |

**In solution [CiscoWSA](../solutions/ciscowsa.md):** `ProcessName == "cisco_wsa"`

| Workbook |
|:-------------|
| [CiscoWSA](../content/ciscowsa-ciscowsa-ad840075.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |  |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) |  |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) |  |

**In solution [Digital Guardian Data Loss Prevention](../solutions/digital-guardian-data-loss-prevention.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DigitalGuardian](../content/digital-guardian-data-loss-prevention-digitalguardian-b2733981.md) |  |

**In solution [ESETPROTECT](../solutions/esetprotect.md):** `ProcessName == "ERAServer"`

| Workbook |
|:-------------|
| [ESETPROTECT](../content/esetprotect-esetprotect-083ee366.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [GDPRComplianceAndDataSecurity](../content/gdpr-compliance-&-data-security-gdprcomplianceanddatasecurity-a0958a9a.md) |  |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [HIPAACompliance](../content/hipaa-compliance-hipaacompliance-3850f8c8.md) |  |

**In solution [IllumioSaaS](../solutions/illumiosaas.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [IllumioAuditableEvents](../content/illumiosaas-illumioauditableevents-7d7e85b3.md) | `SyslogMessage has "illumio_pce/agent"` |
| [IllumioFlowData](../content/illumiosaas-illumioflowdata-b836f8b9.md) | `SyslogMessage has "illumio_pce/agent"` |
| [IllumioOnPremHealth](../content/illumiosaas-illumioonpremhealth-4cde69e6.md) | `SyslogMessage has "disk=Policy"`<br>`SyslogMessage has "disk=Traffic"`<br>`SyslogMessage has "illumio_pce/system_health"`<br>`SyslogMessage has "src=collector"`<br>`SyslogMessage has "src=disk_latency"`<br>`SyslogMessage has "src=flow_analytics"` |

**In solution [Infoblox NIOS](../solutions/infoblox-nios.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Infoblox-Workbook-V2](../content/infoblox-nios-infoblox-workbook-v2-a1f70727.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `SyslogMessage contains "runas"`<br>`SyslogMessage contains "sudo"`<br>`ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"`

| Workbook |
|:-------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |

**In solution [McAfee ePolicy Orchestrator](../solutions/mcafee-epolicy-orchestrator.md):** `ProcessName contains "EPOEvents"`<br>`SyslogMessage contains "<EPOevent>"`<br>`SyslogMessage contains "<UpdateEvents>"`

| Workbook |
|:-------------|
| [McAfeeePOOverview](../content/mcafee-epolicy-orchestrator-mcafeeepooverview-aa678fa3.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `Facility in "auth,authpriv"`

| Workbook |
|:-------------|
| [InsiderRiskManagement](../content/microsoftpurviewinsiderriskmanagement-insiderriskmanagement-37830b82.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |  |

**In solution [OracleDatabaseAudit](../solutions/oracledatabaseaudit.md):** `SyslogMessage contains "Oracle Unified Audit"`

| Workbook |
|:-------------|
| [OracleDatabaseAudit](../content/oracledatabaseaudit-oracledatabaseaudit-7eda506f.md) |

**In solution [PCI DSS Compliance](../solutions/pci-dss-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PCIDSSCompliance](../content/pci-dss-compliance-pcidsscompliance-b201eb3d.md) |  |

**In solution [Pulse Connect Secure](../solutions/pulse-connect-secure.md):** `Facility == "local7"`

| Workbook |
|:-------------|
| [PulseConnectSecure](../content/pulse-connect-secure-pulseconnectsecure-56477077.md) |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |  |
| [SecurityStatus](../content/soc-handbook-securitystatus-93651545.md) |  |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `SyslogMessage has_any "ALTER TABLE,CREATE TABLE,DROP TABLE,database modified,schema change"`<br>`SyslogMessage has_any "auditd stopped,logging stopped,rsyslog stopped,syslog stopped"`<br>`SyslogMessage has_any "change,config,edit,modified,updated"`<br>`SyslogMessage has_any "change,config,modified,registry,updated"`<br>`SyslogMessage has_any "checksum mismatch,file deleted,file modified,file tamper"`

| Workbook |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-6426e0a3.md) |

**In solution [Sophos XG Firewall](../solutions/sophos-xg-firewall.md):** `Facility == "local0"`

| Workbook |
|:-------------|
| [SophosXGFirewall](../content/sophos-xg-firewall-sophosxgfirewall-c77fae3a.md) |

**In solution [Symantec Endpoint Protection](../solutions/symantec-endpoint-protection.md):** `ProcessName == "SymantecServer"`

| Workbook |
|:-------------|
| [SymantecEndpointProtection](../content/symantec-endpoint-protection-symantecendpointprotection-1ac479ae.md) |

**In solution [Symantec VIP](../solutions/symantec-vip.md):** `Facility == "local5"`

| Workbook |
|:-------------|
| [SymantecVIP](../content/symantec-vip-symantecvip-eae32760.md) |

**In solution [SymantecProxySG](../solutions/symantecproxysg.md):** `Computer == "datasource"`<br>`Facility == "local0"`

| Workbook |
|:-------------|
| [SymantecProxySG](../content/symantecproxysg-symantecproxysg-dd9ed98f.md) |

**In solution [Syslog](../solutions/syslog.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [LinuxMachines](../content/syslog-linuxmachines-b765d65a.md) |  |

**In solution [VMWareESXi](../solutions/vmwareesxi.md):** `ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"`

| Workbook |
|:-------------|
| [VMWareESXi](../content/vmwareesxi-vmwareesxi-a632a286.md) |

**In solution [VMware SASE](../solutions/vmware-sase.md):** `SyslogMessage contains "ACTION=VCF"`<br>`SyslogMessage contains "VCF Alert"`

| Workbook |
|:-------------|
| [VMwareSASESOCDashboard](../content/vmware-sase-vmwaresasesocdashboard-36b12705.md) |

**In solution [Veeam](../solutions/veeam.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [VeeamDataPlatformMonitoring](../content/veeam-veeamdataplatformmonitoring-a61e8871.md) | `SyslogMessage has "instanceId"` |
| [VeeamSecurityActivities](../content/veeam-veeamsecurityactivities-f559a349.md) | `SyslogMessage has "instanceId"`<br>`SyslogMessage has "predefined_alarm_id"`<br>`SyslogMessage has "instanceId"` |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Data Collection Rule Toolkit](../content/github-only-data-collection-rule-toolkit-cf66aa03.md) |  |
| [Data Latency Workbook](../content/github-only-data-latency-workbook-16415617.md) |  |
| [Data collection health monitoring](../content/github-only-data-collection-health-monitoring-e5a2d0d4.md) |  |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) |  |
| [Firewall Log Optimization](../content/github-only-firewall-log-optimization-a253ac22.md) |  |
| [InfobloxNIOS](../content/github-only-infobloxnios-714844bb.md) |  |
| [Investigation Insights](../content/github-only-investigation-insights-d9dbec57.md) |  |
| [Microsoft Security Feature & Telemetry Utilization](../content/github-only-microsoft-security-feature-&-telemetry-utilization-6e7bf37f.md) |  |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |
| [Sentinel Workspace Recon Tools](../content/github-only-sentinel-workspace-recon-tools-a6023dc5.md) |  |
| [Sophos XG Firewall](../content/github-only-sophos-xg-firewall-0c139f27.md) |  |
| [Syslog Bifurcation](../content/github-only-syslog-bifurcation-09b9547a.md) |  |
| [Syslog Overview](../content/github-only-syslog-overview-0c096fc3.md) |  |
| [VeeamSecurityActivites](../content/github-only-veeamsecurityactivites-4f8fb3e5.md) | `SyslogMessage has "instanceId"`<br>`SyslogMessage has "predefined_alarm_id"` |
| [WatchGuardFirebox Workbook](../content/github-only-watchguardfirebox-workbook-47cc0cb7.md) |  |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) |  |

### Defender Workbooks (24)

**In solution [Cisco ISE](../solutions/cisco-ise.md):** `ProcessName has_any "CISE,CSCO"`

| Content Item |
|:-------------|
| [Cisco ISE](../content/cisco-ise-cisco-ise-061ba044-e3c1-5bf8-a023-57e13ccc8402-3f736d60.md) |

**In solution [CiscoMeraki](../solutions/ciscomeraki.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [CiscoMerakiWorkbook](../content/ciscomeraki-ciscomerakiworkbook-5004579a-7beb-5ea0-8879-be54e89c62f6-796dcc4c.md) |  |

**In solution [CiscoWSA](../solutions/ciscowsa.md):** `ProcessName == "cisco_wsa"`

| Content Item |
|:-------------|
| [CiscoWSA](../content/ciscowsa-ciscowsa-3f0df5f7-4465-5265-b473-3cf4b89322c4-73064a18.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |  |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) |  |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |  |

**In solution [Digital Guardian Data Loss Prevention](../solutions/digital-guardian-data-loss-prevention.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [DigitalGuardianDLP](../content/digital-guardian-data-loss-prevention-digitalguardiandlp-b40bc47b-5abb-5374-9b55-e548fff5a3d2-aef4a3ff.md) |  |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |  |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [HIPAA Compliance Workbook (Preview)](../content/hipaa-compliance-hipaa-compliance-workbook-preview-30cac020-0a57-5d5b-abeb-282bc1b66a9d-2108bec2.md) |  |

**In solution [Infoblox NIOS](../solutions/infoblox-nios.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Infoblox NIOS](../content/infoblox-nios-infoblox-nios-967bfc74-0327-5a79-9397-a47b47c34dc8-85b33eba.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `ProcessName has_any "fdm,hostd,hostd-probe,vmkernel,vmkwarning,vobd,vpxa,vpxd-main"`<br>`SyslogMessage contains "runas"`<br>`SyslogMessage contains "sudo"`

| Content Item |
|:-------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `Facility in "auth,authpriv"`

| Content Item |
|:-------------|
| [Insider Risk Management](../content/microsoftpurviewinsiderriskmanagement-insider-risk-management-a64cd54c-4dbc-5796-854d-1516c9fe1892-0584c18a.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |  |

**In solution [OracleDatabaseAudit](../solutions/oracledatabaseaudit.md):** `SyslogMessage contains "Oracle Unified Audit"`

| Content Item |
|:-------------|
| [Oracle Database Audit](../content/oracledatabaseaudit-oracle-database-audit-647d0d73-51e5-570c-acfd-2edde328d070-6396473d.md) |

**In solution [PCI DSS Compliance](../solutions/pci-dss-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [PCI DSS Compliance](../content/pci-dss-compliance-pci-dss-compliance-741b5044-a5e9-5460-b64c-697e2d9be3b0-bdc175fa.md) |  |

**In solution [Pulse Connect Secure](../solutions/pulse-connect-secure.md):** `Facility == "local7"`

| Content Item |
|:-------------|
| [Pulse Connect Secure](../content/pulse-connect-secure-pulse-connect-secure-03203837-d842-5113-9698-eba2fe945f2b-c7360e26.md) |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `SyslogMessage has_any "ALTER TABLE,CREATE TABLE,DROP TABLE,database modified,schema change"`<br>`SyslogMessage has_any "auditd stopped,logging stopped,rsyslog stopped,syslog stopped"`<br>`SyslogMessage has_any "change,config,edit,modified,updated"`<br>`SyslogMessage has_any "change,config,modified,registry,updated"`<br>`SyslogMessage has_any "checksum mismatch,file deleted,file modified,file tamper"`

| Content Item |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-92992aac-b0c0-5748-9d46-9439c3d9a2b7-2062b30a.md) |

**In solution [Sophos XG Firewall](../solutions/sophos-xg-firewall.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Sophos XG Firewall](../content/sophos-xg-firewall-sophos-xg-firewall-8bf8ddf8-307c-5612-aa62-201e9b606459-80cf2853.md) |  |

**In solution [Symantec Endpoint Protection](../solutions/symantec-endpoint-protection.md):** `ProcessName == "SymantecServer"`

| Content Item |
|:-------------|
| [Symantec Endpoint Protection](../content/symantec-endpoint-protection-symantec-endpoint-protection-aa61639a-799d-5e94-b128-9db3d841b924-08be8470.md) |

**In solution [Symantec VIP](../solutions/symantec-vip.md):** `Facility == "local5"`

| Content Item |
|:-------------|
| [Symantec VIP](../content/symantec-vip-symantec-vip-1b0ee3d8-9a12-5112-97a0-ccb3a755f8ae-74502853.md) |

**In solution [SymantecProxySG](../solutions/symantecproxysg.md):** `Computer == "datasource"`<br>`Facility == "local0"`

| Content Item |
|:-------------|
| [Symantec ProxySG](../content/symantecproxysg-symantec-proxysg-0e0046b1-1422-53be-9088-f166cea640c0-7fe10488.md) |

**In solution [Syslog](../solutions/syslog.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [LinuxMachines](../content/syslog-linuxmachines-86af6d5b-c5cd-520c-a27a-e0a19411bf1d-bf8ccb95.md) |  |

**In solution [VMWareESXi](../solutions/vmwareesxi.md):** `ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"`

| Content Item |
|:-------------|
| [VMware ESXi](../content/vmwareesxi-vmware-esxi-98b5cf63-b549-5223-822e-9981b56934a0-8f455c47.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |  |

## Parsers Using This Table (99)

### ASIM Parsers (24)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAuditEventCiscoISE](../asim/asimauditeventciscoise.md) | AuditEvent | Cisco ISE | `ProcessName has_any "CISE,CSCO"` |
| [ASimAuditEventCiscoMerakiSyslog](../asim/asimauditeventciscomerakisyslog.md) | AuditEvent | Cisco Meraki |  |
| [ASimAuthenticationCiscoDNAC](../asim/asimauthenticationciscodnac.md) | Authentication | Cisco DNAC | `ProcessName == "DNAC"`<br>`SyslogMessage has "LOGIN_USER_EVENT"`<br>`SyslogMessage has "LOGOFF_USER_EVENT"` |
| [ASimAuthenticationCiscoFTD](../asim/asimauthenticationciscoftd.md) | Authentication | Cisco FTD | `SyslogMessage has "Accepted password"`<br>`SyslogMessage has "Failed password"`<br>`SyslogMessage startswith "%FTD-5-199017"` |
| [ASimAuthenticationCiscoIOS](../asim/asimauthenticationciscoios.md) | Authentication | Cisco IOS | `SyslogMessage has "%SEC_LOGIN-4-LOGIN_FAILED"`<br>`SyslogMessage has "%SEC_LOGIN-5-LOGIN_SUCCESS"`<br>`SyslogMessage has "%SYS-6-LOGOUT"` |
| [ASimAuthenticationCiscoISE](../asim/asimauthenticationciscoise.md) | Authentication | Cisco ISE | `ProcessName has_any "CISE,CSCO"` |
| [ASimAuthenticationCiscoISEAdministrator](../asim/asimauthenticationciscoiseadministrator.md) | Authentication | Cisco ISE Administrator | `ProcessName has "CISE_Administrative_and_Operational_Audit"`<br>`SyslogMessage has "Administrator-Login"` |
| [ASimAuthenticationCiscoMerakiSyslog](../asim/asimauthenticationciscomerakisyslog.md) | Authentication | Cisco Meraki |  |
| [ASimAuthenticationPaloAltoPrismaCloud](../asim/asimauthenticationpaloaltoprismacloud.md) | Authentication | Palo Alto Prisma Cloud Compute | `ProcessName == "Twistlock-Console"` |
| [ASimAuthenticationSshd](../asim/asimauthenticationsshd.md) | Authentication | OpenSSH | `ProcessName == "sshd"`<br>`SyslogMessage has "Failed"`<br>`SyslogMessage has "but this does not map back to the address"`<br>`SyslogMessage has "key RSA"`<br>`SyslogMessage has "publickey"`<br>`SyslogMessage startswith "Accepted"`<br>`SyslogMessage startswith "Failed"`<br>`SyslogMessage startswith "Invalid user"`<br>`SyslogMessage startswith "Nasty PTR record"`<br>`SyslogMessage startswith "Timeout"`<br>`SyslogMessage startswith "message repeated"`<br>`SyslogMessage startswith "reverse mapping checking getaddrinfo for"` |
| [ASimAuthenticationSu](../asim/asimauthenticationsu.md) | Authentication | su | `ProcessName == "su"`<br>`SyslogMessage has_all "pam_unix(su"`<br>`SyslogMessage startswith "FAILED SU"`<br>`SyslogMessage startswith "Successful su for"` |
| [ASimAuthenticationSudo](../asim/asimauthenticationsudo.md) | Authentication | sudo | `ProcessName == "sudo"`<br>`SyslogMessage has "COMMAND="`<br>`SyslogMessage has "TTY="`<br>`SyslogMessage has "USER="`<br>`SyslogMessage has "incorrect password attempts"`<br>`SyslogMessage has "session closed for user"`<br>`SyslogMessage has "user NOT in sudoers"` |
| [ASimDnsInfobloxNIOS](../asim/asimdnsinfobloxnios.md) | Dns | Infoblox NIOS | `ProcessName == "named"`<br>`SyslogMessage !has "response:"`<br>`SyslogMessage has_all "client"` |
| [ASimFileEventLinuxSysmonFileCreated](../asim/asimfileeventlinuxsysmonfilecreated.md) | FileEvent | Microsoft Sysmon for Linux | `SyslogMessage has_all "<Provider Name="` |
| [ASimFileEventLinuxSysmonFileDeleted](../asim/asimfileeventlinuxsysmonfiledeleted.md) | FileEvent | Microsoft Sysmon for Linux | `SyslogMessage has "<Provider Name="`<br>`SyslogMessage has_any "<EventID>23</EventID>,<EventID>26</EventID>"` |
| [ASimNetworkSessionAppGateSDP](../asim/asimnetworksessionappgatesdp.md) | NetworkSession | AppGate SDP | `ProcessName in "cz-sessiond,cz-vpnd"`<br>`SyslogMessage has_all "[AUDIT]"`<br>`SyslogMessage has_any ":"` |
| [ASimNetworkSessionCiscoISE](../asim/asimnetworksessionciscoise.md) | NetworkSession | Cisco ISE | `ProcessName has_any "CISE,CSCO"` |
| [ASimNetworkSessionCiscoMerakiSyslog](../asim/asimnetworksessionciscomerakisyslog.md) | NetworkSession | Cisco Meraki | `Computer == "CiscoMeraki"` |
| [ASimNetworkSessionLinuxSysmon](../asim/asimnetworksessionlinuxsysmon.md) | NetworkSession | Sysmon for Linux | `SyslogMessage has_all "<Provider Name="` |
| [ASimNetworkSessionWatchGuardFirewareOS](../asim/asimnetworksessionwatchguardfirewareos.md) | NetworkSession | WatchGuard Fireware OS | `SyslogMessage !has "3000-0151"`<br>`SyslogMessage !has "icmp"`<br>`SyslogMessage !has "igmp"`<br>`SyslogMessage !has "msg="`<br>`SyslogMessage has "3000-0151"`<br>`SyslogMessage has "icmp"`<br>`SyslogMessage has "igmp"`<br>`SyslogMessage has_any "msg_id="` |
| [ASimProcessCreateLinuxSysmon](../asim/asimprocesscreatelinuxsysmon.md) | ProcessEvent | Sysmon for Linux | `SyslogMessage has_all "<Provider Name="` |
| [ASimProcessTerminateLinuxSysmon](../asim/asimprocessterminatelinuxsysmon.md) | ProcessEvent | Sysmon for Linux | `SyslogMessage has_all "<Provider Name="` |
| [ASimUserManagementCiscoISE](../asim/asimusermanagementciscoise.md) | UserManagement | Cisco ISE | `ProcessName has_any "CISE,CSCO"` |
| [ASimUserManagementLinuxAuthpriv](../asim/asimusermanagementlinuxauthpriv.md) | UserManagement | Microsoft | `Computer == "LinuxAuthpriv"`<br>`Facility == "authpriv"`<br>`ProcessName in "gpasswd,groupadd,groupdel,groupmod,useradd,userdel,usermod"` |

### Other Parsers (75)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [CGFWFirewallActivity](../parsers/cgfwfirewallactivity.md) | [Barracuda CloudGen Firewall](../solutions/barracuda-cloudgen-firewall.md) | `ProcessName == "box_Firewall_Activity"` |
| [CGFWFirewallActivity](../parsers/cgfwfirewallactivity.md) | [Barracuda CloudGen Firewall](../solutions/barracuda-cloudgen-firewall.md) ⚠️ | `ProcessName == "box_Firewall_Activity"` |
| [CiscoACIEvent](../parsers/ciscoacievent.md) | [Cisco ACI](../solutions/cisco-aci.md) | `SyslogMessage contains "SYSTEM_MSG"`<br>`SyslogMessage contains "%LOG_LOCAL"` |
| [CiscoISEEvent](../parsers/ciscoiseevent.md) | [Cisco ISE](../solutions/cisco-ise.md) | `ProcessName has_any "CISE,CSCO"` |
| [CiscoMeraki](../parsers/ciscomeraki.md) | [CiscoMeraki](../solutions/ciscomeraki.md) |  |
| [CiscoSyslogFW6LogSummary](../parsers/ciscosyslogfw6logsummary.md) | [Cisco SD-WAN](../solutions/cisco-sd-wan.md) ⚠️ | `SyslogMessage has "%FW-6-LOG_SUMMARY:"` |
| [CiscoSyslogUTD](../parsers/ciscosyslogutd.md) | [Cisco SD-WAN](../solutions/cisco-sd-wan.md) ⚠️ |  |
| [CiscoUCS](../parsers/ciscoucs.md) | [Cisco UCS](../solutions/cisco-ucs.md) |  |
| [CiscoWSAEvent](../parsers/ciscowsaevent.md) | [CiscoWSA](../solutions/ciscowsa.md) | `ProcessName == "cisco_wsa"` |
| [CitrixADCEvent](../parsers/citrixadcevent.md) | [Citrix ADC](../solutions/citrix-adc.md) |  |
| [CylancePROTECT](../parsers/cylanceprotect.md) | [Blackberry CylancePROTECT](../solutions/blackberry-cylanceprotect.md) | `SyslogMessage contains "AuditLog"`<br>`SyslogMessage contains "Device,"`<br>`SyslogMessage contains "DeviceControl"`<br>`SyslogMessage contains "ScriptControl"`<br>`SyslogMessage contains "Threat"` |
| [CylancePROTECT](../parsers/cylanceprotect.md) | [Blackberry CylancePROTECT](../solutions/blackberry-cylanceprotect.md) ⚠️ | `SyslogMessage contains "AuditLog"`<br>`SyslogMessage contains "Device,"`<br>`SyslogMessage contains "DeviceControl"`<br>`SyslogMessage contains "ScriptControl"`<br>`SyslogMessage contains "Threat"` |
| [CylancePROTECT-old](../parsers/cylanceprotect-old.md) | [Blackberry CylancePROTECT](../solutions/blackberry-cylanceprotect.md) ⚠️ |  |
| [CylancePROTECT-old](../parsers/cylanceprotect-old.md) | [Blackberry CylancePROTECT](../solutions/blackberry-cylanceprotect.md) ⚠️ |  |
| [DigitalGuardianDLPEvent](../parsers/digitalguardiandlpevent.md) | [Digital Guardian Data Loss Prevention](../solutions/digital-guardian-data-loss-prevention.md) |  |
| [ESETPROTECT](../parsers/esetprotect.md) | [ESETPROTECT](../solutions/esetprotect.md) | `ProcessName == "ERAServer"` |
| [ESETPROTECT](../parsers/esetprotect.md) | [ESETPROTECT](../solutions/esetprotect.md) ⚠️ | `ProcessName == "ERAServer"` |
| [ExabeamEvent](../parsers/exabeamevent.md) | [Exabeam Advanced Analytics](../solutions/exabeam-advanced-analytics.md) | `ProcessName contains "Exabeam"` |
| [ExabeamEvent](../parsers/exabeamevent.md) | [Exabeam Advanced Analytics](../solutions/exabeam-advanced-analytics.md) ⚠️ | `ProcessName contains "Exabeam"` |
| [ForescoutEvent](../parsers/forescoutevent.md) | [Forescout (Legacy)](../solutions/forescout-legacy.md) |  |
| [GitLabAccess](../parsers/gitlabaccess.md) | [GitLab](../solutions/gitlab.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Access-Logs"`<br>`SyslogMessage contains "HTTP"`<br>`SyslogMessage has_any "DELETE,GET,PATCH,POST,PUT"` |
| [GitLabApp](../parsers/gitlabapp.md) | [GitLab](../solutions/gitlab.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Application-Logs"` |
| [GitLabAudit](../parsers/gitlabaudit.md) | [GitLab](../solutions/gitlab.md) | `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` |
| [ISCBind](../parsers/iscbind.md) | [ISC Bind](../solutions/isc-bind.md) | `SyslogMessage !has "response:"`<br>`SyslogMessage has_all "client"` |
| [IllumioSyslogAuditEvents](../parsers/illumiosyslogauditevents.md) | [IllumioSaaS](../solutions/illumiosaas.md) | `SyslogMessage has "illumio_pce/agent"` |
| [IllumioSyslogNetworkTrafficEvents](../parsers/illumiosyslognetworktrafficevents.md) | [IllumioSaaS](../solutions/illumiosaas.md) | `SyslogMessage has "illumio_pce/collector"` |
| [InfobloxNIOS](../parsers/infobloxnios.md) | *(Legacy)* | `Facility == "local6"`<br>`ProcessName in "dhcpd,named"`<br>`ProcessName !in "dhcp,named"` |
| [Infoblox_allotherdhcpdTypes](../parsers/infoblox-allotherdhcpdtypes.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has_any "AccessRight,Added,AdminGroup,AdminMember,Created Role,DHCPACK,DHCPDISCOVER,DHCPEXPIRE,DHCPINFORM,DHCPOFFER,DHCPRELEASE,Login_Allowed,Login_Denied,Option,Removed,balanced,balancing,bind,delegatedzone,failover,forwardzone,r-l-e"` |
| [Infoblox_allotherdnsTypes](../parsers/infoblox-allotherdnstypes.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has_any "client,gss_accept_sec_context"` |
| [Infoblox_allotherlogTypes](../parsers/infoblox-allotherlogtypes.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) |  |
| [Infoblox_dhcpack](../parsers/infoblox-dhcpack.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage startswith "DHCPACK"` |
| [Infoblox_dhcpadded](../parsers/infoblox-dhcpadded.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "Added"` |
| [Infoblox_dhcpbindupdate](../parsers/infoblox-dhcpbindupdate.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "bind"` |
| [Infoblox_dhcpdiscover](../parsers/infoblox-dhcpdiscover.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage startswith "DHCPDISCOVER"` |
| [Infoblox_dhcpexpire](../parsers/infoblox-dhcpexpire.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "DHCPEXPIRE"` |
| [Infoblox_dhcpinform](../parsers/infoblox-dhcpinform.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "DHCPINFORM"` |
| [Infoblox_dhcpoffer](../parsers/infoblox-dhcpoffer.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "DHCPOFFER"` |
| [Infoblox_dhcpoption](../parsers/infoblox-dhcpoption.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "Option"` |
| [Infoblox_dhcpother](../parsers/infoblox-dhcpother.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has_any "AccessRight,AdminGroup,AdminMember,Created Role,Login_Allowed,Login_Denied,balanced,balancing,delegatedzone,failover,forwardzone"` |
| [Infoblox_dhcprelease](../parsers/infoblox-dhcprelease.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "DHCPRELEASE"` |
| [Infoblox_dhcpremoved](../parsers/infoblox-dhcpremoved.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "Removed"` |
| [Infoblox_dhcprequest](../parsers/infoblox-dhcprequest.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "DHCPREQUEST"` |
| [Infoblox_dhcpsession](../parsers/infoblox-dhcpsession.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "r-l-e"` |
| [Infoblox_dnsclient](../parsers/infoblox-dnsclient.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage !has "response:"`<br>`SyslogMessage has_all "client"` |
| [Infoblox_dnsgss](../parsers/infoblox-dnsgss.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "gss_accept_sec_context"` |
| [Infoblox_dnszone](../parsers/infoblox-dnszone.md) | [Infoblox NIOS](../solutions/infoblox-nios.md) | `SyslogMessage has "zone"` |
| [IvantiUEMEvent](../parsers/ivantiuemevent.md) | [Ivanti Unified Endpoint Management](../solutions/ivanti-unified-endpoint-management.md) | `SyslogMessage has_all "Alert"` |
| [JuniperSRX](../parsers/junipersrx.md) | [Juniper SRX](../solutions/juniper-srx.md) | `ProcessName == "RT_FLOW"`<br>`ProcessName in "RT_IDS,sshd"`<br>`ProcessName !in "sshd,RT_IDS,RT_FLOW"` |
| [JuniperSRX](../parsers/junipersrx.md) | [Juniper SRX](../solutions/juniper-srx.md) ⚠️ |  |
| [McAfeeEPOEvent](../parsers/mcafeeepoevent.md) | [McAfee ePolicy Orchestrator](../solutions/mcafee-epolicy-orchestrator.md) | `ProcessName contains "EPOEvents"`<br>`SyslogMessage contains "<EPOevent>"`<br>`SyslogMessage contains "<UpdateEvents>"` |
| [McAfeeNSPEvent](../parsers/mcafeenspevent.md) | [McAfee Network Security Platform](../solutions/mcafee-network-security-platform.md) | `ProcessName == "SyslogAlertForwarderNSP"` |
| [OpenVpnEvent](../parsers/openvpnevent.md) | [OpenVPN](../solutions/openvpn.md) | `ProcessName == "openvpn"` |
| [OracleDatabaseAuditEvent](../parsers/oracledatabaseauditevent.md) | [OracleDatabaseAudit](../solutions/oracledatabaseaudit.md) | `SyslogMessage contains "Oracle Unified Audit"` |
| [OracleDatabaseAuditEvent](../parsers/oracledatabaseauditevent.md) | [OracleDatabaseAudit](../solutions/oracledatabaseaudit.md) ⚠️ | `SyslogMessage contains "Oracle Unified Audit"` |
| [PulseConnectSecure](../parsers/pulseconnectsecure.md) | [Pulse Connect Secure](../solutions/pulse-connect-secure.md) | `Facility == "local7"` |
| [PureStorageFlashArrayParserV1](../parsers/purestorageflasharrayparserv1.md) | [Pure Storage](../solutions/pure-storage.md) | `SyslogMessage has "purity.alert"` |
| [PureStorageFlashBladeParserV1](../parsers/purestorageflashbladeparserv1.md) | [Pure Storage](../solutions/pure-storage.md) | `SyslogMessage has "purity.alert"` |
| [RSASecurIDAMEvent](../parsers/rsasecuridamevent.md) | [RSA SecurID](../solutions/rsa-securid.md) |  |
| [SophosXGFirewall](../parsers/sophosxgfirewall.md) | [Sophos XG Firewall](../solutions/sophos-xg-firewall.md) | `Facility == "local0"` |
| [StealthwatchEvent](../parsers/stealthwatchevent.md) | [Cisco Secure Cloud Analytics](../solutions/cisco-secure-cloud-analytics.md) | `SyslogMessage has "Stealthwatch"` |
| [SymantecEndpointProtection](../parsers/symantecendpointprotection.md) | [Symantec Endpoint Protection](../solutions/symantec-endpoint-protection.md) | `ProcessName == "SymantecServer"` |
| [SymantecProxySG](../parsers/symantecproxysg.md) | *(Legacy)* | `Computer == "datasource"`<br>`Facility == "local0"` |
| [SymantecProxySG](../parsers/symantecproxysg.md) | [SymantecProxySG](../solutions/symantecproxysg.md) | `Facility == "local0"` |
| [SymantecVIP](../parsers/symantecvip.md) | [Symantec VIP](../solutions/symantec-vip.md) | `Facility == "local5"` |
| [SyslogEventTypeData](../parsers/syslogeventtypedata.md) | *(Legacy)* |  |
| [SyslogExecve](../parsers/syslogexecve.md) | *(Legacy)* |  |
| [SyslogSyscall](../parsers/syslogsyscall.md) | *(Legacy)* |  |
| [SyslogUserErr](../parsers/syslogusererr.md) | *(Legacy)* |  |
| [VMwareESXi](../parsers/vmwareesxi.md) | [VMWareESXi](../solutions/vmwareesxi.md) | `ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"` |
| [Veeam_GetFinishedConfigurationBackupSessions](../parsers/veeam-getfinishedconfigurationbackupsessions.md) | [Veeam](../solutions/veeam.md) | `SyslogMessage has "instanceId"` |
| [Veeam_GetJobFinished](../parsers/veeam-getjobfinished.md) | [Veeam](../solutions/veeam.md) | `SyslogMessage has "instanceId"` |
| [Veeam_GetSecurityEvents](../parsers/veeam-getsecurityevents.md) | [Veeam](../solutions/veeam.md) | `SyslogMessage has "instanceId"` |
| [Veeam_GetVeeamONEAlarms](../parsers/veeam-getveeamonealarms.md) | [Veeam](../solutions/veeam.md) | `SyslogMessage has "predefined_alarm_id"` |
| [WatchGuardFirebox](../parsers/watchguardfirebox.md) | [Watchguard Firebox](../solutions/watchguard-firebox.md) ⚠️ |  |
| [WatchGuardFirebox](../parsers/watchguardfirebox.md) | [Watchguard Firebox](../solutions/watchguard-firebox.md) |  |

> ⚠️ Parsers marked with ⚠️ are not listed in their Solution JSON file.

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.operationalinsights/workspaces`
- `microsoft.containerservice/managedclusters`
- `microsoft.kubernetes/connectedclusters`
- `microsoft.compute/virtualmachines`
- `microsoft.conenctedvmwarevsphere/virtualmachines`
- `microsoft.azurestackhci/virtualmachines`
- `microsoft.scvmm/virtualmachines`
- `microsoft.compute/virtualmachinescalesets`
- `microsoft.hybridcontainerservice/provisionedclusters`

## Selection Criteria Summary (105 criteria, 509 total references)

References by type: 29 connectors, 400 content items, 22 ASIM parsers, 58 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `SyslogMessage has "instanceId"` | - | 112 | - | 3 | **115** |
| `ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"` | 1 | 40 | - | 1 | **42** |
| `ProcessName has_any "CISE,CSCO"` | 1 | 32 | 4 | 1 | **38** |
| `SyslogMessage contains "Oracle Unified Audit"` | 1 | 32 | - | 2 | **35** |
| `ProcessName contains "EPOEvents"`<br>`SyslogMessage contains "<EPOevent>"`<br>`SyslogMessage contains "<UpdateEvents>"` | 1 | 25 | - | 1 | **27** |
| `ProcessName == "cisco_wsa"` | 1 | 23 | - | 1 | **25** |
| `Facility == "local7"`<br>`ProcessName == "GitLab-Audit-Logs"` | - | 10 | - | 1 | **11** |
| `ProcessName contains "squid"` | - | 10 | - | - | **10** |
| `SyslogMessage contains "managed_device_id"`<br>`SyslogMessage contains "number_of_incidents"` | - | 10 | - | - | **10** |
| `Facility == "local0"` | 2 | 5 | - | 2 | **9** |
| `SyslogMessage has "illumio_pce/agent"` | - | 8 | - | 1 | **9** |
| `Facility == "local5"` | 1 | 6 | - | 1 | **8** |
| `ProcessName == "SymantecServer"` | 1 | 6 | - | 1 | **8** |
| `Facility == "local7"` | 1 | 6 | - | 1 | **8** |
| `Computer == "datasource"`<br>`Facility == "local0"` | - | 6 | - | 1 | **7** |
| `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"` | - | 7 | - | - | **7** |
| `SyslogMessage !has "response:"`<br>`SyslogMessage has_all "client"` | 2 | 2 | - | 2 | **6** |
| `ProcessName == "ERAServer"` | 1 | 3 | - | 2 | **6** |
| `ProcessName == "gw-audit"` | - | 6 | - | - | **6** |
| `Facility == "local7"`<br>`ProcessName == "GitLab-Application-Logs"` | - | 4 | - | 1 | **5** |
| `ProcessName == "box_Firewall_Activity"` | 1 | 1 | - | 2 | **4** |
| `SyslogMessage has "purity.alert"` | - | 2 | - | 2 | **4** |
| `CollectorHostName == "SAPLogServ"`<br>`SourceSystem == "HANADB"` | - | 4 | - | - | **4** |
| `ProcessName has "sftp"`<br>`SyslogMessage has "bytes read"`<br>`SyslogMessage has "close"`<br>`SyslogMessage has "session opened for"` | - | 4 | - | - | **4** |
| `SyslogMessage has_all "<Provider Name="` | - | - | 4 | - | **4** |
| `ProcessName contains "Exabeam"` | 1 | - | - | 2 | **3** |
| `Facility != "cron"` | 3 | - | - | - | **3** |
| `SyslogMessage contains "AuditLog"`<br>`SyslogMessage contains "Device,"`<br>`SyslogMessage contains "DeviceControl"`<br>`SyslogMessage contains "ScriptControl"`<br>`SyslogMessage contains "Threat"` | 1 | - | - | 2 | **3** |
| `SyslogMessage contains "SYSTEM_MSG"`<br>`SyslogMessage contains "%LOG_LOCAL"` | 1 | - | - | 1 | **2** |
| `SyslogMessage has "Stealthwatch"` | 1 | - | - | 1 | **2** |
| `ProcessName == "RT_FLOW"`<br>`ProcessName in "RT_IDS,sshd"`<br>`ProcessName !in "sshd,RT_IDS,RT_FLOW"` | 1 | - | - | 1 | **2** |
| `ProcessName == "SyslogAlertForwarderNSP"` | 1 | - | - | 1 | **2** |
| `SyslogMessage has_all "Alert"` | 1 | - | - | 1 | **2** |
| `ProcessName == "openvpn"` | 1 | - | - | 1 | **2** |
| `Facility == "authpriv"`<br>`SyslogMessage has "authentication failure"`<br>`SyslogMessage has "uid=0"`<br>`SyslogMessage has "user unknown"` | - | 2 | - | - | **2** |
| `ProcessName == "sshd"`<br>`SyslogMessage contains "Failed password for invalid user"` | - | 2 | - | - | **2** |
| `ProcessName startswith "sshd"`<br>`SyslogMessage startswith "Accepted keyboard-interactive"`<br>`SyslogMessage startswith "Accepted password for"` | - | 2 | - | - | **2** |
| `Facility in "auth,authpriv"` | - | 2 | - | - | **2** |
| `SyslogMessage has_any "ALTER TABLE,CREATE TABLE,DROP TABLE,database modified,schema change"`<br>`SyslogMessage has_any "auditd stopped,logging stopped,rsyslog stopped,syslog stopped"`<br>`SyslogMessage has_any "change,config,edit,modified,updated"`<br>`SyslogMessage has_any "change,config,modified,registry,updated"`<br>`SyslogMessage has_any "checksum mismatch,file deleted,file modified,file tamper"` | - | 2 | - | - | **2** |
| `Facility == "local7"`<br>`ProcessName in "GitLab-Access-Logs,GitLab-Application-Logs,GitLab-Audit-Logs"`<br>`SyslogMessage contains "HTTP"`<br>`SyslogMessage has_any "DELETE,GET,PATCH,POST,PUT"` | 1 | - | - | - | **1** |
| `CollectorHostName == "SAPLogServ"` | 1 | - | - | - | **1** |
| `ProcessName == "sysmon"` | 1 | - | - | - | **1** |
| `ProcessName == "gw-audit"`<br>`SyslogMessage contains "gw-audit[-]:"`<br>`SyslogMessage contains "portal portal[-]:"` | 1 | - | - | - | **1** |
| `SyslogMessage contains "found an infected file"` | - | 1 | - | - | **1** |
| `SyslogMessage contains "Ransomware incident detected"` | - | 1 | - | - | **1** |
| `SyslogMessage contains "Ransom Protect mechanism blocked"` | - | 1 | - | - | **1** |
| `SyslogMessage has "The Filer has detected a new ransomware attack"` | - | 1 | - | - | **1** |
| `SyslogMessage has "The Filer has enforced the mitigation policy on volume"` | - | 1 | - | - | **1** |
| `SyslogMessage has "invalid username or password"`<br>`SyslogMessage has "purity.alert"` | - | 1 | - | - | **1** |
| `SyslogMessage contains "VCF Alert"` | - | 1 | - | - | **1** |
| `SyslogMessage contains "VCF Drop"`<br>`SyslogMessage contains "packet too big"` | - | 1 | - | - | **1** |
| `SyslogMessage contains "Reverse path forwarding check fail"`<br>`SyslogMessage contains "VCF Drop"` | - | 1 | - | - | **1** |
| `Facility contains "auth"`<br>`ProcessName != "sudo"`<br>`SyslogMessage has "Accepted"` | - | 1 | - | - | **1** |
| `Facility contains "auth"`<br>`ProcessName != "sudo"`<br>`SyslogMessage has "from"`<br>`SyslogMessage has_any "Accepted,Disconnected,Disconnecting,[preauth],disconnect"` | - | 1 | - | - | **1** |
| `Facility in "auth,authpriv"`<br>`SyslogMessage matchesregex ".*password changed for.*"` | - | 1 | - | - | **1** |
| `SyslogMessage has "AUOMS_EXECVE"`<br>`SyslogMessage has "jndi"`<br>`SyslogMessage has_any "corba,dns,iiop,ldap,nds,nis,rmi"` | - | 1 | - | - | **1** |
| `SyslogMessage matchesregex "(nasuni.)([0-9A-Za-z]{8}-[0-9A-Za-z]{4}-[0-9A-Za-z]{4}-[0-9A-Za-z]{4}-[0-9A-Za-z]{1})"` | - | 1 | - | - | **1** |
| `Facility == "cron"`<br>`ProcessName in "CRON,CROND"`<br>`SyslogMessage contains "CMD"` | - | 1 | - | - | **1** |
| `Facility == "cron"`<br>`ProcessName == "crontab"`<br>`SeverityLevel == "info"` | - | 1 | - | - | **1** |
| `SyslogMessage has "AUOMS_EXECVE"` | - | 1 | - | - | **1** |
| `ProcessName == "sudo"`<br>`ProcessName startswith "sshd"`<br>`SyslogMessage has "COMMAND="`<br>`SyslogMessage has "ran command"`<br>`SyslogMessage startswith "Accepted keyboard-interactive"`<br>`SyslogMessage startswith "Accepted password for"` | - | 1 | - | - | **1** |
| `Facility == "user"`<br>`SyslogMessage has "AUOMS_EXECVE"`<br>`SyslogMessage has "jndi"`<br>`SyslogMessage has_any "corba,dns,iiop,ldap,nds,nis,rmi"` | - | 1 | - | - | **1** |
| `ProcessName == "gw-audit"`<br>`SyslogMessage contains "ctera_audit"`<br>`SyslogMessage contains "op=delete"` | - | 1 | - | - | **1** |
| `SyslogMessage has "disk=Policy"`<br>`SyslogMessage has "disk=Traffic"`<br>`SyslogMessage has "illumio_pce/system_health"`<br>`SyslogMessage has "src=collector"`<br>`SyslogMessage has "src=disk_latency"`<br>`SyslogMessage has "src=flow_analytics"` | - | 1 | - | - | **1** |
| `SyslogMessage contains "runas"`<br>`SyslogMessage contains "sudo"`<br>`ProcessName has_any "hostd-probe,vmkwarning,vpxd-main"` | - | 1 | - | - | **1** |
| `SyslogMessage has "instanceId"`<br>`SyslogMessage has "predefined_alarm_id"`<br>`SyslogMessage has "instanceId"` | - | 1 | - | - | **1** |
| `SyslogMessage contains "ACTION=VCF"`<br>`SyslogMessage contains "VCF Alert"` | - | 1 | - | - | **1** |
| `SyslogMessage has "instanceId"`<br>`SyslogMessage has "predefined_alarm_id"` | - | 1 | - | - | **1** |
| `ProcessName has_any "fdm,hostd,hostd-probe,vmkernel,vmkwarning,vobd,vpxa,vpxd-main"`<br>`SyslogMessage contains "runas"`<br>`SyslogMessage contains "sudo"` | - | 1 | - | - | **1** |
| `ProcessName == "DNAC"`<br>`SyslogMessage has "LOGIN_USER_EVENT"`<br>`SyslogMessage has "LOGOFF_USER_EVENT"` | - | - | 1 | - | **1** |
| `SyslogMessage has "Accepted password"`<br>`SyslogMessage has "Failed password"`<br>`SyslogMessage startswith "%FTD-5-199017"` | - | - | 1 | - | **1** |
| `SyslogMessage has "%SEC_LOGIN-4-LOGIN_FAILED"`<br>`SyslogMessage has "%SEC_LOGIN-5-LOGIN_SUCCESS"`<br>`SyslogMessage has "%SYS-6-LOGOUT"` | - | - | 1 | - | **1** |
| `ProcessName has "CISE_Administrative_and_Operational_Audit"`<br>`SyslogMessage has "Administrator-Login"` | - | - | 1 | - | **1** |
| `ProcessName == "Twistlock-Console"` | - | - | 1 | - | **1** |
| `ProcessName == "sshd"`<br>`SyslogMessage has "Failed"`<br>`SyslogMessage has "but this does not map back to the address"`<br>`SyslogMessage has "key RSA"`<br>`SyslogMessage has "publickey"`<br>`SyslogMessage startswith "Accepted"`<br>`SyslogMessage startswith "Failed"`<br>`SyslogMessage startswith "Invalid user"`<br>`SyslogMessage startswith "Nasty PTR record"`<br>`SyslogMessage startswith "Timeout"`<br>`SyslogMessage startswith "message repeated"`<br>`SyslogMessage startswith "reverse mapping checking getaddrinfo for"` | - | - | 1 | - | **1** |
| `ProcessName == "su"`<br>`SyslogMessage has_all "pam_unix(su"`<br>`SyslogMessage startswith "FAILED SU"`<br>`SyslogMessage startswith "Successful su for"` | - | - | 1 | - | **1** |
| `ProcessName == "sudo"`<br>`SyslogMessage has "COMMAND="`<br>`SyslogMessage has "TTY="`<br>`SyslogMessage has "USER="`<br>`SyslogMessage has "incorrect password attempts"`<br>`SyslogMessage has "session closed for user"`<br>`SyslogMessage has "user NOT in sudoers"` | - | - | 1 | - | **1** |
| `ProcessName == "named"`<br>`SyslogMessage !has "response:"`<br>`SyslogMessage has_all "client"` | - | - | 1 | - | **1** |
| `SyslogMessage has "<Provider Name="`<br>`SyslogMessage has_any "<EventID>23</EventID>,<EventID>26</EventID>"` | - | - | 1 | - | **1** |
| `ProcessName in "cz-sessiond,cz-vpnd"`<br>`SyslogMessage has_all "[AUDIT]"`<br>`SyslogMessage has_any ":"` | - | - | 1 | - | **1** |
| `Computer == "CiscoMeraki"` | - | - | 1 | - | **1** |
| `SyslogMessage !has "3000-0151"`<br>`SyslogMessage !has "icmp"`<br>`SyslogMessage !has "igmp"`<br>`SyslogMessage !has "msg="`<br>`SyslogMessage has "3000-0151"`<br>`SyslogMessage has "icmp"`<br>`SyslogMessage has "igmp"`<br>`SyslogMessage has_any "msg_id="` | - | - | 1 | - | **1** |
| `Computer == "LinuxAuthpriv"`<br>`Facility == "authpriv"`<br>`ProcessName in "gpasswd,groupadd,groupdel,groupmod,useradd,userdel,usermod"` | - | - | 1 | - | **1** |
| `Facility == "local6"`<br>`ProcessName in "dhcpd,named"`<br>`ProcessName !in "dhcp,named"` | - | - | - | 1 | **1** |
| `SyslogMessage has "%FW-6-LOG_SUMMARY:"` | - | - | - | 1 | **1** |
| `Facility == "local7"`<br>`ProcessName == "GitLab-Access-Logs"`<br>`SyslogMessage contains "HTTP"`<br>`SyslogMessage has_any "DELETE,GET,PATCH,POST,PUT"` | - | - | - | 1 | **1** |
| `SyslogMessage has "illumio_pce/collector"` | - | - | - | 1 | **1** |
| `SyslogMessage has_any "AccessRight,Added,AdminGroup,AdminMember,Created Role,DHCPACK,DHCPDISCOVER,DHCPEXPIRE,DHCPINFORM,DHCPOFFER,DHCPRELEASE,Login_Allowed,Login_Denied,Option,Removed,balanced,balancing,bind,delegatedzone,failover,forwardzone,r-l-e"` | - | - | - | 1 | **1** |
| `SyslogMessage has_any "client,gss_accept_sec_context"` | - | - | - | 1 | **1** |
| `SyslogMessage startswith "DHCPACK"` | - | - | - | 1 | **1** |
| `SyslogMessage has "Added"` | - | - | - | 1 | **1** |
| `SyslogMessage has "bind"` | - | - | - | 1 | **1** |
| `SyslogMessage startswith "DHCPDISCOVER"` | - | - | - | 1 | **1** |
| `SyslogMessage has "DHCPEXPIRE"` | - | - | - | 1 | **1** |
| `SyslogMessage has "DHCPINFORM"` | - | - | - | 1 | **1** |
| `SyslogMessage has "DHCPOFFER"` | - | - | - | 1 | **1** |
| `SyslogMessage has "Option"` | - | - | - | 1 | **1** |
| `SyslogMessage has_any "AccessRight,AdminGroup,AdminMember,Created Role,Login_Allowed,Login_Denied,balanced,balancing,delegatedzone,failover,forwardzone"` | - | - | - | 1 | **1** |
| `SyslogMessage has "DHCPRELEASE"` | - | - | - | 1 | **1** |
| `SyslogMessage has "Removed"` | - | - | - | 1 | **1** |
| `SyslogMessage has "DHCPREQUEST"` | - | - | - | 1 | **1** |
| `SyslogMessage has "r-l-e"` | - | - | - | 1 | **1** |
| `SyslogMessage has "gss_accept_sec_context"` | - | - | - | 1 | **1** |
| `SyslogMessage has "zone"` | - | - | - | 1 | **1** |
| `SyslogMessage has "predefined_alarm_id"` | - | - | - | 1 | **1** |
| **Total** | **29** | **400** | **22** | **58** | **509** |

### Facility / ProcessName

| Facility | ProcessName | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:---------|:---------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
|  | `has_any hostd-probe` | 1 | 42 | - | 1 | **44** |
|  | `has_any vmkwarning` | 1 | 42 | - | 1 | **44** |
|  | `has_any vpxd-main` | 1 | 42 | - | 1 | **44** |
|  | `has_any CISE` | 1 | 32 | 4 | 1 | **38** |
|  | `has_any CSCO` | 1 | 32 | 4 | 1 | **38** |
|  | `contains EPOEvents` | 1 | 25 | - | 1 | **27** |
|  | `cisco_wsa` | 1 | 23 | - | 1 | **25** |
| `local0` |  | 2 | 11 | - | 3 | **16** |
| `local7` | `GitLab-Audit-Logs` | 1 | 10 | - | 1 | **12** |
|  | `contains squid` | - | 10 | - | - | **10** |
| `local5` |  | 1 | 6 | - | 1 | **8** |
|  | `SymantecServer` | 1 | 6 | - | 1 | **8** |
| `local7` |  | 1 | 6 | - | 1 | **8** |
|  | `gw-audit` | 1 | 7 | - | - | **8** |
| `user` |  | - | 8 | - | - | **8** |
| `local7` | `GitLab-Application-Logs` | 1 | 4 | - | 1 | **6** |
|  | `ERAServer` | 1 | 3 | - | 2 | **6** |
|  | `sshd` | 1 | 2 | 1 | 1 | **5** |
| `authpriv` |  | - | 5 | - | - | **5** |
|  | `box_Firewall_Activity` | 1 | 1 | - | 2 | **4** |
|  | `has sftp` | - | 4 | - | - | **4** |
|  | `contains Exabeam` | 1 | - | - | 2 | **3** |
| `!= cron` |  | 3 | - | - | - | **3** |
| `auth` |  | - | 3 | - | - | **3** |
|  | `startswith sshd` | - | 3 | - | - | **3** |
| `local7` | `GitLab-Access-Logs` | 1 | - | - | 1 | **2** |
|  | `RT_FLOW` | 1 | - | - | 1 | **2** |
|  | `RT_IDS` | 1 | - | - | 1 | **2** |
|  | `!= sshd` | 1 | - | - | 1 | **2** |
|  | `!= RT_IDS` | 1 | - | - | 1 | **2** |
|  | `!= RT_FLOW` | 1 | - | - | 1 | **2** |
|  | `SyslogAlertForwarderNSP` | 1 | - | - | 1 | **2** |
|  | `openvpn` | 1 | - | - | 1 | **2** |
| `contains auth` | `!= sudo` | - | 2 | - | - | **2** |
|  | `sudo` | - | 1 | 1 | - | **2** |
|  | `sysmon` | 1 | - | - | - | **1** |
| `cron` | `CRON` | - | 1 | - | - | **1** |
| `cron` | `CROND` | - | 1 | - | - | **1** |
| `cron` | `crontab` | - | 1 | - | - | **1** |
|  | `has_any fdm` | - | 1 | - | - | **1** |
|  | `has_any hostd` | - | 1 | - | - | **1** |
|  | `has_any vmkernel` | - | 1 | - | - | **1** |
|  | `has_any vobd` | - | 1 | - | - | **1** |
|  | `has_any vpxa` | - | 1 | - | - | **1** |
|  | `DNAC` | - | - | 1 | - | **1** |
|  | `has CISE_Administrative_and_Operational_Audit` | - | - | 1 | - | **1** |
|  | `Twistlock-Console` | - | - | 1 | - | **1** |
|  | `su` | - | - | 1 | - | **1** |
|  | `named` | - | - | 1 | - | **1** |
|  | `cz-sessiond` | - | - | 1 | - | **1** |
|  | `cz-vpnd` | - | - | 1 | - | **1** |
| `authpriv` | `gpasswd` | - | - | 1 | - | **1** |
| `authpriv` | `groupadd` | - | - | 1 | - | **1** |
| `authpriv` | `groupdel` | - | - | 1 | - | **1** |
| `authpriv` | `groupmod` | - | - | 1 | - | **1** |
| `authpriv` | `useradd` | - | - | 1 | - | **1** |
| `authpriv` | `userdel` | - | - | 1 | - | **1** |
| `authpriv` | `usermod` | - | - | 1 | - | **1** |
| `local6` | `dhcpd` | - | - | - | 1 | **1** |
| `local6` | `named` | - | - | - | 1 | **1** |
| `local6` | `!= dhcp` | - | - | - | 1 | **1** |
| `local6` | `!= named` | - | - | - | 1 | **1** |

### CollectorHostName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `SAPLogServ` | 1 | 4 | - | - | **5** |

### Computer

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `datasource` | - | 6 | - | 1 | **7** |
| `CiscoMeraki` | - | - | 1 | - | **1** |
| `LinuxAuthpriv` | - | - | 1 | - | **1** |

### SeverityLevel

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `info` | - | 1 | - | - | **1** |

### SourceSystem

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `HANADB` | - | 4 | - | - | **4** |

### SyslogMessage

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has instanceId` | - | 115 | - | 3 | **118** |
| `contains Oracle Unified Audit` | 1 | 32 | - | 2 | **35** |
| `contains <EPOevent>` | 1 | 25 | - | 1 | **27** |
| `contains <UpdateEvents>` | 1 | 25 | - | 1 | **27** |
| `contains managed_device_id` | - | 10 | - | - | **10** |
| `contains number_of_incidents` | - | 10 | - | - | **10** |
| `has AUOMS_EXECVE` | - | 10 | - | - | **10** |
| `has illumio_pce/agent` | - | 8 | - | 1 | **9** |
| `!has response:` | 2 | 2 | 1 | 2 | **7** |
| `has_all client` | 2 | 2 | 1 | 2 | **7** |
| `has purity.alert` | - | 3 | - | 2 | **5** |
| `has bytes read` | - | 4 | - | - | **4** |
| `has close` | - | 4 | - | - | **4** |
| `has session opened for` | - | 4 | - | - | **4** |
| `has_any change` | - | 4 | - | - | **4** |
| `has_any config` | - | 4 | - | - | **4** |
| `has_any modified` | - | 4 | - | - | **4** |
| `has_any updated` | - | 4 | - | - | **4** |
| `has_all <Provider Name=` | - | - | 4 | - | **4** |
| `contains AuditLog` | 1 | - | - | 2 | **3** |
| `contains Device,` | 1 | - | - | 2 | **3** |
| `contains DeviceControl` | 1 | - | - | 2 | **3** |
| `contains ScriptControl` | 1 | - | - | 2 | **3** |
| `contains Threat` | 1 | - | - | 2 | **3** |
| `startswith Accepted keyboard-interactive` | - | 3 | - | - | **3** |
| `startswith Accepted password for` | - | 3 | - | - | **3** |
| `has predefined_alarm_id` | - | 2 | - | 1 | **3** |
| `contains SYSTEM_MSG` | 1 | - | - | 1 | **2** |
| `contains %LOG_LOCAL` | 1 | - | - | 1 | **2** |
| `contains HTTP` | 1 | - | - | 1 | **2** |
| `has_any DELETE` | 1 | - | - | 1 | **2** |
| `has_any GET` | 1 | - | - | 1 | **2** |
| `has_any PATCH` | 1 | - | - | 1 | **2** |
| `has_any POST` | 1 | - | - | 1 | **2** |
| `has_any PUT` | 1 | - | - | 1 | **2** |
| `has Stealthwatch` | 1 | - | - | 1 | **2** |
| `has_all Alert` | 1 | - | - | 1 | **2** |
| `has authentication failure` | - | 2 | - | - | **2** |
| `has uid=0` | - | 2 | - | - | **2** |
| `has user unknown` | - | 2 | - | - | **2** |
| `contains Failed password for invalid user` | - | 2 | - | - | **2** |
| `contains VCF Alert` | - | 2 | - | - | **2** |
| `contains VCF Drop` | - | 2 | - | - | **2** |
| `has jndi` | - | 2 | - | - | **2** |
| `has_any corba` | - | 2 | - | - | **2** |
| `has_any dns` | - | 2 | - | - | **2** |
| `has_any iiop` | - | 2 | - | - | **2** |
| `has_any ldap` | - | 2 | - | - | **2** |
| `has_any nds` | - | 2 | - | - | **2** |
| `has_any nis` | - | 2 | - | - | **2** |
| `has_any rmi` | - | 2 | - | - | **2** |
| `has COMMAND=` | - | 1 | 1 | - | **2** |
| `contains runas` | - | 2 | - | - | **2** |
| `contains sudo` | - | 2 | - | - | **2** |
| `has_any ALTER TABLE` | - | 2 | - | - | **2** |
| `has_any CREATE TABLE` | - | 2 | - | - | **2** |
| `has_any DROP TABLE` | - | 2 | - | - | **2** |
| `has_any database modified` | - | 2 | - | - | **2** |
| `has_any schema change` | - | 2 | - | - | **2** |
| `has_any auditd stopped` | - | 2 | - | - | **2** |
| `has_any logging stopped` | - | 2 | - | - | **2** |
| `has_any rsyslog stopped` | - | 2 | - | - | **2** |
| `has_any syslog stopped` | - | 2 | - | - | **2** |
| `has_any edit` | - | 2 | - | - | **2** |
| `has_any registry` | - | 2 | - | - | **2** |
| `has_any checksum mismatch` | - | 2 | - | - | **2** |
| `has_any file deleted` | - | 2 | - | - | **2** |
| `has_any file modified` | - | 2 | - | - | **2** |
| `has_any file tamper` | - | 2 | - | - | **2** |
| `has_any AccessRight` | - | - | - | 2 | **2** |
| `has_any AdminGroup` | - | - | - | 2 | **2** |
| `has_any AdminMember` | - | - | - | 2 | **2** |
| `has_any Created Role` | - | - | - | 2 | **2** |
| `has_any Login_Allowed` | - | - | - | 2 | **2** |
| `has_any Login_Denied` | - | - | - | 2 | **2** |
| `has_any balanced` | - | - | - | 2 | **2** |
| `has_any balancing` | - | - | - | 2 | **2** |
| `has_any delegatedzone` | - | - | - | 2 | **2** |
| `has_any failover` | - | - | - | 2 | **2** |
| `has_any forwardzone` | - | - | - | 2 | **2** |
| `contains gw-audit[-]:` | 1 | - | - | - | **1** |
| `contains portal portal[-]:` | 1 | - | - | - | **1** |
| `contains found an infected file` | - | 1 | - | - | **1** |
| `contains Ransomware incident detected` | - | 1 | - | - | **1** |
| `contains Ransom Protect mechanism blocked` | - | 1 | - | - | **1** |
| `has The Filer has detected a new ransomware attack` | - | 1 | - | - | **1** |
| `has The Filer has enforced the mitigation policy on volume` | - | 1 | - | - | **1** |
| `has invalid username or password` | - | 1 | - | - | **1** |
| `contains packet too big` | - | 1 | - | - | **1** |
| `contains Reverse path forwarding check fail` | - | 1 | - | - | **1** |
| `has Accepted` | - | 1 | - | - | **1** |
| `has from` | - | 1 | - | - | **1** |
| `has_any Accepted` | - | 1 | - | - | **1** |
| `has_any Disconnected` | - | 1 | - | - | **1** |
| `has_any Disconnecting` | - | 1 | - | - | **1** |
| `has_any [preauth]` | - | 1 | - | - | **1** |
| `has_any disconnect` | - | 1 | - | - | **1** |
| `contains CMD` | - | 1 | - | - | **1** |
| `has ran command` | - | 1 | - | - | **1** |
| `contains ctera_audit` | - | 1 | - | - | **1** |
| `contains op=delete` | - | 1 | - | - | **1** |
| `has disk=Policy` | - | 1 | - | - | **1** |
| `has disk=Traffic` | - | 1 | - | - | **1** |
| `has illumio_pce/system_health` | - | 1 | - | - | **1** |
| `has src=collector` | - | 1 | - | - | **1** |
| `has src=disk_latency` | - | 1 | - | - | **1** |
| `has src=flow_analytics` | - | 1 | - | - | **1** |
| `contains ACTION=VCF` | - | 1 | - | - | **1** |
| `has LOGIN_USER_EVENT` | - | - | 1 | - | **1** |
| `has LOGOFF_USER_EVENT` | - | - | 1 | - | **1** |
| `has Accepted password` | - | - | 1 | - | **1** |
| `has Failed password` | - | - | 1 | - | **1** |
| `startswith %FTD-5-199017` | - | - | 1 | - | **1** |
| `has %SEC_LOGIN-4-LOGIN_FAILED` | - | - | 1 | - | **1** |
| `has %SEC_LOGIN-5-LOGIN_SUCCESS` | - | - | 1 | - | **1** |
| `has %SYS-6-LOGOUT` | - | - | 1 | - | **1** |
| `has Administrator-Login` | - | - | 1 | - | **1** |
| `has Failed` | - | - | 1 | - | **1** |
| `has but this does not map back to the address` | - | - | 1 | - | **1** |
| `has key RSA` | - | - | 1 | - | **1** |
| `has publickey` | - | - | 1 | - | **1** |
| `startswith Accepted` | - | - | 1 | - | **1** |
| `startswith Failed` | - | - | 1 | - | **1** |
| `startswith Invalid user` | - | - | 1 | - | **1** |
| `startswith Nasty PTR record` | - | - | 1 | - | **1** |
| `startswith Timeout` | - | - | 1 | - | **1** |
| `startswith message repeated` | - | - | 1 | - | **1** |
| `startswith reverse mapping checking getaddrinfo for` | - | - | 1 | - | **1** |
| `has_all pam_unix(su` | - | - | 1 | - | **1** |
| `startswith FAILED SU` | - | - | 1 | - | **1** |
| `startswith Successful su for` | - | - | 1 | - | **1** |
| `has TTY=` | - | - | 1 | - | **1** |
| `has USER=` | - | - | 1 | - | **1** |
| `has incorrect password attempts` | - | - | 1 | - | **1** |
| `has session closed for user` | - | - | 1 | - | **1** |
| `has user NOT in sudoers` | - | - | 1 | - | **1** |
| `has <Provider Name=` | - | - | 1 | - | **1** |
| `has_any <EventID>23</EventID>` | - | - | 1 | - | **1** |
| `has_any <EventID>26</EventID>` | - | - | 1 | - | **1** |
| `has_all [AUDIT]` | - | - | 1 | - | **1** |
| `has_any :` | - | - | 1 | - | **1** |
| `!has 3000-0151` | - | - | 1 | - | **1** |
| `!has icmp` | - | - | 1 | - | **1** |
| `!has igmp` | - | - | 1 | - | **1** |
| `!has msg=` | - | - | 1 | - | **1** |
| `has 3000-0151` | - | - | 1 | - | **1** |
| `has icmp` | - | - | 1 | - | **1** |
| `has igmp` | - | - | 1 | - | **1** |
| `has_any msg_id=` | - | - | 1 | - | **1** |
| `has %FW-6-LOG_SUMMARY:` | - | - | - | 1 | **1** |
| `has illumio_pce/collector` | - | - | - | 1 | **1** |
| `has_any Added` | - | - | - | 1 | **1** |
| `has_any DHCPACK` | - | - | - | 1 | **1** |
| `has_any DHCPDISCOVER` | - | - | - | 1 | **1** |
| `has_any DHCPEXPIRE` | - | - | - | 1 | **1** |
| `has_any DHCPINFORM` | - | - | - | 1 | **1** |
| `has_any DHCPOFFER` | - | - | - | 1 | **1** |
| `has_any DHCPRELEASE` | - | - | - | 1 | **1** |
| `has_any Option` | - | - | - | 1 | **1** |
| `has_any Removed` | - | - | - | 1 | **1** |
| `has_any bind` | - | - | - | 1 | **1** |
| `has_any r-l-e` | - | - | - | 1 | **1** |
| `has_any client` | - | - | - | 1 | **1** |
| `has_any gss_accept_sec_context` | - | - | - | 1 | **1** |
| `startswith DHCPACK` | - | - | - | 1 | **1** |
| `has Added` | - | - | - | 1 | **1** |
| `has bind` | - | - | - | 1 | **1** |
| `startswith DHCPDISCOVER` | - | - | - | 1 | **1** |
| `has DHCPEXPIRE` | - | - | - | 1 | **1** |
| `has DHCPINFORM` | - | - | - | 1 | **1** |
| `has DHCPOFFER` | - | - | - | 1 | **1** |
| `has Option` | - | - | - | 1 | **1** |
| `has DHCPRELEASE` | - | - | - | 1 | **1** |
| `has Removed` | - | - | - | 1 | **1** |
| `has DHCPREQUEST` | - | - | - | 1 | **1** |
| `has r-l-e` | - | - | - | 1 | **1** |
| `has gss_accept_sec_context` | - | - | - | 1 | **1** |
| `has zone` | - | - | - | 1 | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

