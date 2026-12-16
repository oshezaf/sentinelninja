# Event

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for Event table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Windows |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/event) |
| **Azure Monitor Logs Ingestion API** | [View Documentation](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)
- [Resource Types](#resource-types)

## Schema (22 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/event)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| AzureDeploymentID | string | Azure deployment ID of the cloud service the log belongs to. Only populated when events are collected using Azure Diagnostics agent and collected from Azure storage. |
| Computer | string | Name of the computer that the event was collected from. |
| EventCategory | int | Category of the event. |
| EventData | string | All event data in raw format. |
| EventID | int | Number of the event. |
| EventLevel | int | Severity of the event in numeric form. |
| EventLevelName | string | Severity of the event in text form. |
| EventLog | string | Name of the event log that the event was collected from. |
| ManagementGroupName | string | Name of the management group for System Center Operations Manager agents. For other agents this value is AOI-<workspace ID> |
| Message | string | Event message for the different Languages. The language is defined by the LCID attribute. |
| ParameterXml | string | Event parameter values in XML format. |
| RenderedDescription | string | Event description with parameter values. |
| Role | string | Role of the cloud service the log belongs to. Only populated when events are collected using Azure Diagnostics agent and collected from Azure storage. |
| Source | string | Source of the event. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TimeGenerated | datetime | Date and time the record was created. |
| Type | string | The name of the table |
| UserName | string | User name of the account that logged the event. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Event Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/event)

## Solutions (21)

This table is used by the following solutions:

- [ALC-WebCTRL](../solutions/alc-webctrl.md)
- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [Attacker Tools Threat Protection Essentials](../solutions/attacker-tools-threat-protection-essentials.md)
- [Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md)
- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)
- [DORA Compliance](../solutions/dora-compliance.md)
- [Elliot by Vision](../solutions/elliot-by-vision.md)
- [Endpoint Threat Protection Essentials](../solutions/endpoint-threat-protection-essentials.md)
- [Intel471](../solutions/intel471.md)
- [Legacy IOC based Threat Protection](../solutions/legacy-ioc-based-threat-protection.md)
- [Malware Protection Essentials](../solutions/malware-protection-essentials.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)
- [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md)
- [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md)
- [PCI DSS Compliance](../solutions/pci-dss-compliance.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Windows Forwarded Events](../solutions/windows-forwarded-events.md)
- [Windows Security Events](../solutions/windows-security-events.md)
- [Zinc Open Source](../solutions/zinc-open-source.md)

## Connectors (4)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Automated Logic WebCTRL ](../connectors/automatedlogicwebctrl.md) | `EventLevel in "1,2,3"`<br>`Source == "ALCWebCTRL"` |
| [[Deprecated] Microsoft Exchange Logs and Events](../connectors/esi-exchangeadminauditlogevents.md) | `EventLog in "Application,MSExchange Management,System"` |
| [Microsoft Exchange Admin Audit Logs by Event Logs](../connectors/esi-opt1exchangeadminauditlogsbyeventlogs.md) | `EventLog == "MSExchange Management"` |
| [Microsoft Exchange Logs and Events](../connectors/esi-opt2exchangeserverseventlogs.md) | `EventLog == "Application"` |

---

## Content Items Using This Table (97)

### Analytic Rules (30)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):** `EventID == "3"`<br>`Source == "Microsoft-Windows-Sysmon"`

| Analytic Rule |
|:-------------|
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-6e575295-a7e6-464c-8192-3e1d8fd6a990-c6cdb809.md) |

**In solution [Attacker Tools Threat Protection Essentials](../solutions/attacker-tools-threat-protection-essentials.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Credential Dumping Tools - File Artifacts](../content/attacker-tools-threat-protection-essentials-credential-dumping-tools-file-artifacts-32ffb19e-8ed8-40ed-87a0-1adb4746b7c4-38277ddb.md) | `EventID == "11"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Credential Dumping Tools - Service Installation](../content/attacker-tools-threat-protection-essentials-credential-dumping-tools-service-installation-4ebbb5c2-8802-11ec-a8a3-0242ac120002-507654df.md) | `EventID == "7045"`<br>`Source == "Service Control Manager"` |

**In solution [Endpoint Threat Protection Essentials](../solutions/endpoint-threat-protection-essentials.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Detecting Macro Invoking ShellBrowserWindow COM Objects](../content/endpoint-threat-protection-essentials-detecting-macro-invoking-shellbrowserwindow-com-objects-e7470b35-0128-4508-bfc9-e01cfb3c2eb7-54d0e1c8.md) | `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Dumping LSASS Process Into a File](../content/endpoint-threat-protection-essentials-dumping-lsass-process-into-a-file-a7b9df32-1367-402d-b385-882daf6e3020-8e3af60d.md) | `EventID == "10"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Lateral Movement via DCOM](../content/endpoint-threat-protection-essentials-lateral-movement-via-dcom-50cbf34a-4cdd-45d7-b3f5-8b53a1d0d14f-eb377b6e.md) | `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Registry Persistence via AppCert DLL Modification](../content/endpoint-threat-protection-essentials-registry-persistence-via-appcert-dll-modification-c61ad0ac-ad68-4ebb-b41a-74296d3e0044-b5180a51.md) | `EventID == "13"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Registry Persistence via AppInit DLLs Modification](../content/endpoint-threat-protection-essentials-registry-persistence-via-appinit-dlls-modification-9367dff0-941d-44e2-8875-cb48570c7add-7d4d4858.md) | `EventID == "13"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [WDigest downgrade attack](../content/endpoint-threat-protection-essentials-wdigest-downgrade-attack-f6502545-ae3a-4232-a8b0-79d87e5c98d7-c50de150.md) | `EventID == "13"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Windows Binaries Lolbins Renamed](../content/endpoint-threat-protection-essentials-windows-binaries-lolbins-renamed-cbf6ad48-fa5c-4bf7-b205-28dbadb91255-7714bcc6.md) | `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |

**In solution [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md):** `EventID in "1,6"`<br>`EventLog == "MSExchange Management"`

| Analytic Rule |
|:-------------|
| [Server Oriented Cmdlet And User Oriented Cmdlet used](../content/microsoft-exchange-security-exchange-on-premises-server-oriented-cmdlet-and-user-oriented-cmdlet-used-7bce901b-9bc8-4948-8dfc-8f68878092d5-0bb5de2e.md) |
| [VIP Mailbox manipulation](../content/microsoft-exchange-security-exchange-on-premises-vip-mailbox-manipulation-5170c3c4-b8c9-485c-910d-a21d965ee181-521c4b8b.md) |

**In solution [Windows Forwarded Events](../solutions/windows-forwarded-events.md):** `EventID == "0"`<br>`EventLog == "Application"`<br>`RenderedDescription has_any "Downloaded"`<br>`Source == "MOVEit DMZ Audit"`

| Analytic Rule |
|:-------------|
| [Progress MOVEIt File transfer above threshold](../content/windows-forwarded-events-progress-moveit-file-transfer-above-threshold-9bd18b63-f1ca-4375-95db-39fda00bfe20-ab42fd6b.md) |
| [Progress MOVEIt File transfer folder count above threshold](../content/windows-forwarded-events-progress-moveit-file-transfer-folder-count-above-threshold-26a993ca-0a96-45a0-8405-05a210fb98f8-c970d686.md) |

**In solution [Windows Security Events](../solutions/windows-security-events.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [AD FS Remote HTTP Network Connection](../content/windows-security-events-ad-fs-remote-http-network-connection-d57c33a9-76b9-40e0-9dfa-ff0404546410-3555cd57.md) | `EventID in "18,3"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [ADFS Database Named Pipe Connection](../content/windows-security-events-adfs-database-named-pipe-connection-dcdf9bfc-c239-4764-a9f9-3612e6dff49c-29ef627a.md) | `EventID == "18"`<br>`Source == "Microsoft-Windows-Sysmon"` |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Zinc Actor IOCs files - October 2022](../content/zinc-open-source-zinc-actor-iocs-files-october-2022-9a7f6651-801b-491c-a548-8b454b356eaa-72407d32.md) |  |
| [[Deprecated] - Zinc Actor IOCs domains hashes IPs and useragent - October 2022](../content/zinc-open-source-[deprecated]-zinc-actor-iocs-domains-hashes-ips-and-useragent-october-2022-95543d6d-f00d-4193-a63f-4edeefb7ec36-8da482ab.md) |  |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [ADFS DKM Master Key Export](../content/standalone-content-adfs-dkm-master-key-export-18e6a87e-9d06-4a4e-8b59-3469cd49552d-b85786be.md) |  |
| [Audit policy manipulation using auditpol utility](../content/standalone-content-audit-policy-manipulation-using-auditpol-utility-66276b14-32c5-4226-88e3-080dacc31ce1-c1e75d10.md) | `Source == "Microsoft-Windows-Sysmon"` |
| [COM Event System Loading New DLL](../content/standalone-content-com-event-system-loading-new-dll-02f6c2e5-219d-4426-a0bf-ad67abc63d53-d3c38f00.md) | `EventID in "1,7"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [DSRM Account Abuse](../content/standalone-content-dsrm-account-abuse-979c42dd-533e-4ede-b18b-31a84ba8b3d6-7eba24fb.md) | `EventID == "13"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Email access via active sync](../content/standalone-content-email-access-via-active-sync-2f561e20-d97b-4b13-b02d-18b34af6e87c-db926024.md) | `Source == "Microsoft-Windows-Sysmon"` |
| [Europium - Hash and IP IOCs - September 2022](../content/standalone-content-europium-hash-and-ip-iocs-september-2022-9d8b5a18-b7db-4c23-84a6-95febaf7e1e4-24b34350.md) |  |
| [Gain Code Execution on ADFS Server via Remote WMI Execution](../content/standalone-content-gain-code-execution-on-adfs-server-via-remote-wmi-execution-0bd65651-1404-438b-8f63-eecddcec87b4-d7675a11.md) | `Source == "Microsoft-Windows-Sysmon"` |
| [Mercury - Domain, Hash and IP IOCs - August 2022](../content/standalone-content-mercury-domain,-hash-and-ip-iocs-august-2022-ae10c588-7ff7-486c-9920-ab8b0bdb6ede-8b4a9fab.md) |  |
| [Modification of Accessibility Features](../content/standalone-content-modification-of-accessibility-features-d714ef62-1a56-4779-804f-91c4158e528d-44b1d2cd.md) | `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Prestige ransomware IOCs Oct 2022](../content/standalone-content-prestige-ransomware-iocs-oct-2022-bca9c877-2afc-4246-a26d-087ab1cdcd5f-ab904866.md) |  |
| [Silk Typhoon Suspicious UM Service Error](../content/standalone-content-silk-typhoon-suspicious-um-service-error-0625fcce-6d52-491e-8c68-1d9b801d25b9-6787e2f2.md) | `EventLevelName == "error"`<br>`EventLog == "Application"`<br>`RenderedDescription !contains "System.OutOfMemoryException"`<br>`RenderedDescription contains "MSExchange Unified Messaging"`<br>`RenderedDescription contains "TextFormattingRunProperties"`<br>`RenderedDescription contains "umworkerprocess"`<br>`RenderedDescription startswith "An unhandled exception occurred in a UM worker process"`<br>`RenderedDescription startswith "The Microsoft Exchange Unified Messaging service"`<br>`RenderedDescription startswith "Watson report"`<br>`Source startswith "MSExchange"` |
| [Solorigate Named Pipe](../content/standalone-content-solorigate-named-pipe-11b4c19d-2a79-4da3-af38-b067e1273dee-7c9da0a1.md) |  |

### Defender Custom Detections (26)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-xdr-6e575295-a7e6-464c-8192-3e1d8fd6a990-b5d666e2.md) |  |

**In solution [Attacker Tools Threat Protection Essentials](../solutions/attacker-tools-threat-protection-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Credential Dumping Tools - File Artifacts](../content/attacker-tools-threat-protection-essentials-credential-dumping-tools-file-artifacts-xdr-32ffb19e-8ed8-40ed-87a0-1adb4746b7c4-83a03b8b.md) | `EventID == "11"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Credential Dumping Tools - Service Installation](../content/attacker-tools-threat-protection-essentials-credential-dumping-tools-service-installation-xdr-4ebbb5c2-8802-11ec-a8a3-0242ac120002-b3f3ffc1.md) | `EventID == "7045"`<br>`Source == "Service Control Manager"` |

**In solution [Endpoint Threat Protection Essentials](../solutions/endpoint-threat-protection-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Detecting Macro Invoking ShellBrowserWindow COM Objects](../content/endpoint-threat-protection-essentials-detecting-macro-invoking-shellbrowserwindow-com-objects-xdr-e7470b35-0128-4508-bfc9-e01cfb3c2eb7-991801f3.md) | `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Dumping LSASS Process Into a File](../content/endpoint-threat-protection-essentials-dumping-lsass-process-into-a-file-xdr-a7b9df32-1367-402d-b385-882daf6e3020-3b81dbea.md) | `EventID == "10"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Lateral Movement via DCOM](../content/endpoint-threat-protection-essentials-lateral-movement-via-dcom-xdr-50cbf34a-4cdd-45d7-b3f5-8b53a1d0d14f-fb30766e.md) | `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Registry Persistence via AppCert DLL Modification](../content/endpoint-threat-protection-essentials-registry-persistence-via-appcert-dll-modification-xdr-c61ad0ac-ad68-4ebb-b41a-74296d3e0044-a44bac68.md) | `EventID == "13"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Registry Persistence via AppInit DLLs Modification](../content/endpoint-threat-protection-essentials-registry-persistence-via-appinit-dlls-modification-xdr-9367dff0-941d-44e2-8875-cb48570c7add-09808bf8.md) | `EventID == "13"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [WDigest downgrade attack](../content/endpoint-threat-protection-essentials-wdigest-downgrade-attack-xdr-f6502545-ae3a-4232-a8b0-79d87e5c98d7-bcb35af1.md) | `EventID == "13"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Windows Binaries Lolbins Renamed](../content/endpoint-threat-protection-essentials-windows-binaries-lolbins-renamed-xdr-cbf6ad48-fa5c-4bf7-b205-28dbadb91255-8e6b8143.md) | `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |

**In solution [Malware Protection Essentials](../solutions/malware-protection-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Detect Malicious Usage of Recovery Tools to Delete Backup Files](../content/malware-protection-essentials-detect-malicious-usage-of-recovery-tools-to-delete-backup-files-xdr-259de2c1-c546-4c6d-a17c-df639722f4d7-9a9616bc.md) | `EventID == "1"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [Detect Print Processors Registry Driver Key Creation/Modification](../content/malware-protection-essentials-detect-print-processors-registry-driver-key-creation-modification-xdr-7edde3d4-9859-4a00-b93c-b19ddda55320-00bb75ea.md) | `EventID in "12,13,14"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [Detect Registry Run Key Creation/Modification](../content/malware-protection-essentials-detect-registry-run-key-creation-modification-xdr-dd041e4e-1ee2-41ec-ba4e-82a71d628260-3543a204.md) | `EventID in "12,13,14"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [Detect Windows Allow Firewall Rule Addition/Modification](../content/malware-protection-essentials-detect-windows-allow-firewall-rule-addition-modification-xdr-056593d4-ca3b-47a7-be9d-d1d0884a1d36-5ea647f4.md) | `EventID in "12,13,14"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [Detect Windows Update Disabled from Registry](../content/malware-protection-essentials-detect-windows-update-disabled-from-registry-xdr-f1443a87-78d5-40c3-b051-f468f0f2def0-aa04a929.md) | `EventID in "12,13,14"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [Process Creation with Suspicious CommandLine Arguments](../content/malware-protection-essentials-process-creation-with-suspicious-commandline-arguments-xdr-fdbcc0eb-44fb-467e-a51d-a91df0780a81-1bdd0931.md) | `EventID == "1"`<br>`Source == "Microsoft-Windows-Sysmon"` |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [M2131_EventLogManagementPostureChanged_EL0](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el0-xdr-1f8fcca5-47ed-409d-a8fa-d49ef821feaf-4e96f536.md) |  |
| [M2131_EventLogManagementPostureChanged_EL1](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el1-xdr-036ce0a8-a1ff-4731-a078-02b3207fa4f3-e5167e65.md) |  |
| [M2131_EventLogManagementPostureChanged_EL2](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el2-xdr-e1bb07c4-066b-4069-9b8e-f5275c592b6d-aa39d9cd.md) |  |
| [M2131_EventLogManagementPostureChanged_EL3](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el3-xdr-672bfd77-4542-4ef1-acf9-e006dcd70c51-c6b69e52.md) |  |

**In solution [Windows Forwarded Events](../solutions/windows-forwarded-events.md):** `EventID == "0"`<br>`EventLog == "Application"`<br>`RenderedDescription has_any "Downloaded"`<br>`Source == "MOVEit DMZ Audit"`

| Content Item |
|:-------------|
| [Progress MOVEIt File transfer above threshold](../content/windows-forwarded-events-progress-moveit-file-transfer-above-threshold-xdr-9bd18b63-f1ca-4375-95db-39fda00bfe20-ef2b446e.md) |
| [Progress MOVEIt File transfer folder count above threshold](../content/windows-forwarded-events-progress-moveit-file-transfer-folder-count-above-threshold-xdr-26a993ca-0a96-45a0-8405-05a210fb98f8-746396ed.md) |

**In solution [Windows Security Events](../solutions/windows-security-events.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [AD FS Remote HTTP Network Connection](../content/windows-security-events-ad-fs-remote-http-network-connection-xdr-d57c33a9-76b9-40e0-9dfa-ff0404546410-7b7cb9c8.md) | `EventID in "18,3"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [ADFS Database Named Pipe Connection](../content/windows-security-events-adfs-database-named-pipe-connection-xdr-dcdf9bfc-c239-4764-a9f9-3612e6dff49c-cefac777.md) | `EventID == "18"`<br>`Source == "Microsoft-Windows-Sysmon"` |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Zinc Actor IOCs files - October 2022](../content/zinc-open-source-zinc-actor-iocs-files-october-2022-xdr-9a7f6651-801b-491c-a548-8b454b356eaa-27ea97c7.md) |  |
| [[Deprecated] - Zinc Actor IOCs domains hashes IPs and useragent - October 2022](../content/zinc-open-source-[deprecated]-zinc-actor-iocs-domains-hashes-ips-and-useragent-october-2022-xdr-95543d6d-f00d-4193-a63f-4edeefb7ec36-12104365.md) |  |

### Hunting Queries (20)

**In solution [Endpoint Threat Protection Essentials](../solutions/endpoint-threat-protection-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Detect Certutil (LOLBins and LOLScripts) Usage](../content/endpoint-threat-protection-essentials-detect-certutil-lolbins-and-lolscripts-usage-0e429446-2798-49e4-924d-c37338f24e23-bc9b437b.md) | `EventID == "1"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [Execution of File with One Character in the Name](../content/endpoint-threat-protection-essentials-execution-of-file-with-one-character-in-the-name-299472c4-8382-4c5b-82d9-718cda193393-14ba3a7f.md) | `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Persisting via IFEO Registry Key](../content/endpoint-threat-protection-essentials-persisting-via-ifeo-registry-key-f82c89fa-c969-4d12-832f-04d55d14522c-6020db66.md) | `Source == "Microsoft-Windows-Sysmon"` |
| [Potential Microsoft Security Services Tampering](../content/endpoint-threat-protection-essentials-potential-microsoft-security-services-tampering-e10e1d2f-265d-4d90-9037-7f3a6ed8a91e-8c1dc76e.md) | `ParameterXml in "<Param>WinDefend</Param>,<Param>sgrmbroker</Param>"`<br>`Source == "Microsoft-Windows-SENSE"` |
| [Rare Windows Firewall Rule updates using Netsh](../content/endpoint-threat-protection-essentials-rare-windows-firewall-rule-updates-using-netsh-e3e8c913-e5e9-4517-b4f7-dd1ec071888f-d0fef21e.md) | `Source == "Microsoft-Windows-Sysmon"` |
| [Rundll32 (LOLBins and LOLScripts)](../content/endpoint-threat-protection-essentials-rundll32-lolbins-and-lolscripts-c2074fce-b5ba-4c0a-9332-d08b8fc43c53-1b1739b4.md) | `EventID == "1"`<br>`Source == "Microsoft-Windows-Sysmon"` |

**In solution [Intel471](../solutions/intel471.md):** `EventID == "7045"`

| Hunting Query |
|:-------------|
| [AnyDesk Service Installation - Potentially Malicious RMM Tool Installation](../content/intel471-anydesk-service-installation-potentially-malicious-rmm-tool-installation-4103b086-f093-4084-9125-15b9a6c872b8-59829fcb.md) |

**In solution [Legacy IOC based Threat Protection](../solutions/legacy-ioc-based-threat-protection.md):** `Source == "Microsoft-Windows-Sysmon"`

| Hunting Query |
|:-------------|
| [Known Nylon Typhoon Registry modifications patterns](../content/legacy-ioc-based-threat-protection-known-nylon-typhoon-registry-modifications-patterns-f090f8f4a-b986-42d2-b536-e0795c723e25-f442d105.md) |
| [SolarWinds Inventory](../content/legacy-ioc-based-threat-protection-solarwinds-inventory-278592b5-612b-48a4-bb38-4c01ff8ee2a5-c7f23741.md) |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Hunt for alerts correlated with Teams messages](../content/microsoft-defender-xdr-hunt-for-alerts-correlated-with-teams-messages-d0232a68-41e1-4fdf-aa17-bf67001fe7b2-10902042.md) |  |

**In solution [Windows Security Events](../solutions/windows-security-events.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [KrbRelayUp Local Privilege Escalation Service Creation](../content/windows-security-events-krbrelayup-local-privilege-escalation-service-creation-ccbc73a1-d303-4613-aed4-478e996f454e-0d6549ff.md) | `EventID == "7045"`<br>`Source == "Service Control Manager"` |
| [Service installation from user writable directory](../content/windows-security-events-service-installation-from-user-writable-directory-5a9ccb48-1316-46e1-89d1-aca0355c305e-81f8a107.md) | `EventID == "7045"`<br>`Source == "Service Control Manager"` |
| [Windows System Shutdown/Reboot(Sysmon)](../content/windows-security-events-windows-system-shutdown-reboot-sysmon-14fab7a3-cb11-41d6-a19a-b55a4a0ef3b1-e2599fa5.md) | `EventID == "1"`<br>`EventLog has "shutdown.exe"`<br>`Source == "Microsoft-Windows-Sysmon"` |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [ASP.NET ViewState forgery - verification failures and IIS worker command execution (stolen machine keys)](../content/standalone-content-asp.net-viewstate-forgery-verification-failures-and-iis-worker-command-execution-stol-66f39391-9c17-4fa7-afc5-af1a522d756b-1e394427.md) |  |
| [Tracking Privileged Account Rare Activity](../content/standalone-content-tracking-privileged-account-rare-activity-431cccd3-2dff-46ee-b34b-61933e45f556-2c02c0bd.md) |  |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [AD FS Database Local SQL Statements](../content/github-only-ad-fs-database-local-sql-statements-81fab62b-ef92-487a-9c35-a91a116309e6-3d6b6fc8.md) | `EventID == "33205"`<br>`EventLog == "Application"`<br>`RenderedDescription has_all "database_name:AdfsConfigurationV4"`<br>`Source == "MSSQL$MICROSOFT##WID"` |
| [Hunt for alerts correlated with Teams messages](../content/github-only-hunt-for-alerts-correlated-with-teams-messages-d0232a68-41e1-4fdf-aa17-bf67001fe7b2-5cff556f.md) |  |
| [Potential Local Exploitation for Privilege Escalation](../content/github-only-potential-local-exploitation-for-privilege-escalation-a78b826e-f2d1-42f9-b21b-20cf3bc2d391-4c7607f3.md) | `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` |
| [Rare firewall rule changes using netsh](../content/github-only-rare-firewall-rule-changes-using-netsh-3dc5dc8b-160b-407e-9925-24a91e3599df-309055ae.md) | `Source == "Microsoft-Windows-Sysmon"` |
| [Windows System Shutdown/Reboot(Sysmon)](../content/github-only-windows-system-shutdown-reboot-sysmon-024b3726-add7-4e06-842d-932034ba21f7-a74b2f46.md) | `EventID == "1"`<br>`Source == "Microsoft-Windows-Sysmon"` |

### Workbooks (17)

**In solution [Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [WebApplicationFirewallWAFTypeEvents](../content/azure-web-application-firewall-waf-webapplicationfirewallwaftypeevents-bc7c447b.md) |  |

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |  |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `RenderedDescription contains "Hello"`

| Workbook |
|:-------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) |

**In solution [DORA Compliance](../solutions/dora-compliance.md):** `EventID in "1001,1069,1205"`<br>`EventLevelName == "Error"`<br>`RenderedDescription has_any "failover"`

| Workbook |
|:-------------|
| [DORACompliance](../content/dora-compliance-doracompliance-21bcc12f.md) |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) |  |
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) |  |

**In solution [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md):** `EventID in "1,6"`<br>`EventLog == "MSExchange Management"`

| Workbook |
|:-------------|
| [Microsoft Exchange Admin Activity](../content/microsoft-exchange-security-exchange-on-premises-microsoft-exchange-admin-activity-dd1fad82.md) |
| [Microsoft Exchange Search AdminAuditLog](../content/microsoft-exchange-security-exchange-on-premises-microsoft-exchange-search-adminauditlog-fcf38c03.md) |

**In solution [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md):** `EventID in "1,6"`<br>`EventLog == "MSExchange Management"`

| Workbook |
|:-------------|
| [Microsoft Exchange Least Privilege with RBAC - Online](../content/microsoft-exchange-security-exchange-online-microsoft-exchange-least-privilege-with-rbac-online-e1522c02.md) |

**In solution [PCI DSS Compliance](../solutions/pci-dss-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PCIDSSCompliance](../content/pci-dss-compliance-pcidsscompliance-b201eb3d.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Exchange Compromise Hunting](../content/github-only-exchange-compromise-hunting-5788af99.md) | `EventLog == "Application"`<br>`RenderedDescription !contains "System.OutOfMemoryException"`<br>`RenderedDescription contains "MSExchange Unified Messaging"`<br>`RenderedDescription contains "TextFormattingRunProperties"`<br>`RenderedDescription contains "umworkerprocess"`<br>`RenderedDescription startswith "An unhandled exception occurred in a UM worker process"`<br>`RenderedDescription startswith "The Microsoft Exchange Unified Messaging service"`<br>`RenderedDescription startswith "Watson report"`<br>`Source == "Microsoft-Windows-Sysmon"`<br>`Source startswith "MSExchange"` |
| [Insecure Protocols](../content/github-only-insecure-protocols-c9781489.md) | `EventLog == "Microsoft-Windows-SMBServer/Audit"`<br>`EventLog == "System"`<br>`Source == "NETLOGON"` |
| [Microsoft Web Application Firewall (WAF) - Azure WAF](../content/github-only-microsoft-web-application-firewall-waf-azure-waf-a5c5f3c6.md) |  |
| [Sentinel Workspace Recon Tools](../content/github-only-sentinel-workspace-recon-tools-a6023dc5.md) |  |
| [SolarWinds Post Compromise Hunting](../content/github-only-solarwinds-post-compromise-hunting-75a81db2.md) | `ParameterXml in "<Param>WinDefend</Param>,<Param>sgrmbroker</Param>"`<br>`Source == "Microsoft-Windows-Sysmon"`<br>`Source == "Microsoft-Windows-SENSE"` |
| [SolarWinds Post Compromise Hunting](../content/github-only-solarwinds-post-compromise-hunting-75a81db2.md) | `ParameterXml in "<Param>WinDefend</Param>,<Param>sgrmbroker</Param>"`<br>`Source == "Microsoft-Windows-Sysmon"`<br>`Source == "Microsoft-Windows-SENSE"` |
| [Sysmon Threat Hunting](../content/github-only-sysmon-threat-hunting-e3d95778.md) | `RenderedDescription contains "File create"`<br>`RenderedDescription contains "Image loaded"`<br>`RenderedDescription contains "Network connect"`<br>`RenderedDescription contains "Process access"`<br>`RenderedDescription contains "Process create"`<br>`Source contains "sysmon"` |

### Defender Workbooks (4)

**In solution [Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Web Application Firewall (WAF) - Azure WAF](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-azure-waf-a374c3f4-babb-5520-8832-366fe8bd6071-3ef66539.md) |  |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `RenderedDescription contains "Hello"`

| Content Item |
|:-------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) |

**In solution [DORA Compliance](../solutions/dora-compliance.md):** `EventID in "1001,1069,1205"`<br>`EventLevelName == "Error"`<br>`RenderedDescription has_any "failover"`

| Content Item |
|:-------------|
| [DORA Compliance Workbook (Preview)](../content/dora-compliance-dora-compliance-workbook-preview-ee40cbe9-c36a-5a73-80a2-5dadefae5d03-93d521be.md) |

**In solution [PCI DSS Compliance](../solutions/pci-dss-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [PCI DSS Compliance](../content/pci-dss-compliance-pci-dss-compliance-741b5044-a5e9-5460-b64c-697e2d9be3b0-bdc175fa.md) |  |

## Parsers Using This Table (14)

### ASIM Parsers (7)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAuditEventMicrosoftEvent](../asim/asimauditeventmicrosoftevent.md) | AuditEvent | Microsoft Windows |  |
| [ASimDnsMicrosoftSysmon](../asim/asimdnsmicrosoftsysmon.md) | Dns | Microsoft Windows Events Sysmon | `EventID == "22"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [ASimFileEventMicrosoftSysmon](../asim/asimfileeventmicrosoftsysmon.md) | FileEvent | Windows Sysmon | `EventID in "11,23,26"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [ASimNetworkSessionMicrosoftSysmon](../asim/asimnetworksessionmicrosoftsysmon.md) | NetworkSession | Windows Sysmon | `EventID == "3"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [ASimProcessEventCreateMicrosoftSysmon](../asim/asimprocesseventcreatemicrosoftsysmon.md) | ProcessEvent | Sysmon | `EventID == "1"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [ASimProcessEventTerminateMicrosoftSysmon](../asim/asimprocesseventterminatemicrosoftsysmon.md) | ProcessEvent | Microsoft Windows Events Sysmon | `EventID == "5"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [ASimRegistryEventMicrosoftSysmon](../asim/asimregistryeventmicrosoftsysmon.md) | RegistryEvent | Microsoft Sysmon | `EventID in "12,13,14"`<br>`Source == "Microsoft-Windows-Sysmon"` |

### Other Parsers (7)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [ExchangeAdminAuditLogs](../parsers/exchangeadminauditlogs.md) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) | `EventID in "1,6"`<br>`EventLog == "MSExchange Management"` |
| [SQLServer_Parser](../parsers/sqlserver-parser.md) | *(Legacy)* | `Source contains "MSSQL"` |
| [Sysmon-AllVersions_Parser](../parsers/sysmon-allversions-parser.md) | *(Legacy)* | `Source == "Microsoft-Windows-Sysmon"` |
| [Sysmon-v10.42-Parser](../parsers/sysmon-v10.42-parser.md) | *(Legacy)* | `EventID in "1,10,11,12,13,14,15,16,17,18,19,2,20,21,22,3,4,5,6,7,8,9"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [Sysmon-v11.0](../parsers/sysmon-v11.0.md) | *(Legacy)* | `EventID in "1,10,11,12,13,14,15,16,17,18,19,2,20,21,22,23,3,4,5,6,7,8,9"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [Sysmon-v12.0](../parsers/sysmon-v12.0.md) | *(Legacy)* | `EventID in "1,10,11,12,13,14,15,16,17,18,19,2,20,21,22,23,24,255,3,4,5,6,7,8,9"`<br>`Source == "Microsoft-Windows-Sysmon"` |
| [Sysmon-v9.10-Parser](../parsers/sysmon-v9.10-parser.md) | *(Legacy)* | `EventID in "1,10,11,12,13,14,15,16,17,18,19,2,20,21,3,4,5,6,7,8,9"`<br>`Source == "Microsoft-Windows-Sysmon"` |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.operationalinsights/workspaces`
- `microsoft.compute/virtualmachines`
- `microsoft.conenctedvmwarevsphere/virtualmachines`
- `microsoft.azurestackhci/virtualmachines`
- `microsoft.scvmm/virtualmachines`
- `microsoft.compute/virtualmachinescalesets`
- `microsoft.azurestackhci/clusters`

## Selection Criteria Summary (37 criteria, 87 total references)

References by type: 4 connectors, 70 content items, 6 ASIM parsers, 7 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `EventID == "1"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` | - | 9 | - | - | **9** |
| `Source == "Microsoft-Windows-Sysmon"` | - | 8 | - | 1 | **9** |
| `EventID == "13"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` | - | 7 | - | - | **7** |
| `EventID in "1,6"`<br>`EventLog == "MSExchange Management"` | - | 5 | - | 1 | **6** |
| `EventID == "1"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | 5 | 1 | - | **6** |
| `EventID in "12,13,14"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | 4 | 1 | - | **5** |
| `EventID == "7045"`<br>`Source == "Service Control Manager"` | - | 4 | - | - | **4** |
| `EventID == "0"`<br>`EventLog == "Application"`<br>`RenderedDescription has_any "Downloaded"`<br>`Source == "MOVEit DMZ Audit"` | - | 4 | - | - | **4** |
| `EventID == "3"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | 1 | 1 | - | **2** |
| `EventID == "11"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` | - | 2 | - | - | **2** |
| `EventID == "10"`<br>`EventLog == "Microsoft-Windows-Sysmon/Operational"` | - | 2 | - | - | **2** |
| `EventID == "18"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | 2 | - | - | **2** |
| `EventID in "18,3"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | 2 | - | - | **2** |
| `RenderedDescription contains "Hello"` | - | 2 | - | - | **2** |
| `EventID in "1001,1069,1205"`<br>`EventLevelName == "Error"`<br>`RenderedDescription has_any "failover"` | - | 2 | - | - | **2** |
| `ParameterXml in "<Param>WinDefend</Param>,<Param>sgrmbroker</Param>"`<br>`Source == "Microsoft-Windows-Sysmon"`<br>`Source == "Microsoft-Windows-SENSE"` | - | 2 | - | - | **2** |
| `EventLevel in "1,2,3"`<br>`Source == "ALCWebCTRL"` | 1 | - | - | - | **1** |
| `EventLog == "Application"` | 1 | - | - | - | **1** |
| `EventLog == "MSExchange Management"` | 1 | - | - | - | **1** |
| `EventLog in "Application,MSExchange Management,System"` | 1 | - | - | - | **1** |
| `EventID in "1,7"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | 1 | - | - | **1** |
| `EventLevelName == "error"`<br>`EventLog == "Application"`<br>`RenderedDescription !contains "System.OutOfMemoryException"`<br>`RenderedDescription contains "MSExchange Unified Messaging"`<br>`RenderedDescription contains "TextFormattingRunProperties"`<br>`RenderedDescription contains "umworkerprocess"`<br>`RenderedDescription startswith "An unhandled exception occurred in a UM worker process"`<br>`RenderedDescription startswith "The Microsoft Exchange Unified Messaging service"`<br>`RenderedDescription startswith "Watson report"`<br>`Source startswith "MSExchange"` | - | 1 | - | - | **1** |
| `ParameterXml in "<Param>WinDefend</Param>,<Param>sgrmbroker</Param>"`<br>`Source == "Microsoft-Windows-SENSE"` | - | 1 | - | - | **1** |
| `EventID == "7045"` | - | 1 | - | - | **1** |
| `EventID == "1"`<br>`EventLog has "shutdown.exe"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | 1 | - | - | **1** |
| `EventID == "33205"`<br>`EventLog == "Application"`<br>`RenderedDescription has_all "database_name:AdfsConfigurationV4"`<br>`Source == "MSSQL$MICROSOFT##WID"` | - | 1 | - | - | **1** |
| `EventLog == "Application"`<br>`RenderedDescription !contains "System.OutOfMemoryException"`<br>`RenderedDescription contains "MSExchange Unified Messaging"`<br>`RenderedDescription contains "TextFormattingRunProperties"`<br>`RenderedDescription contains "umworkerprocess"`<br>`RenderedDescription startswith "An unhandled exception occurred in a UM worker process"`<br>`RenderedDescription startswith "The Microsoft Exchange Unified Messaging service"`<br>`RenderedDescription startswith "Watson report"`<br>`Source == "Microsoft-Windows-Sysmon"`<br>`Source startswith "MSExchange"` | - | 1 | - | - | **1** |
| `EventLog == "Microsoft-Windows-SMBServer/Audit"`<br>`EventLog == "System"`<br>`Source == "NETLOGON"` | - | 1 | - | - | **1** |
| `RenderedDescription contains "File create"`<br>`RenderedDescription contains "Image loaded"`<br>`RenderedDescription contains "Network connect"`<br>`RenderedDescription contains "Process access"`<br>`RenderedDescription contains "Process create"`<br>`Source contains "sysmon"` | - | 1 | - | - | **1** |
| `EventID == "22"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | - | 1 | - | **1** |
| `EventID in "11,23,26"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | - | 1 | - | **1** |
| `EventID == "5"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | - | 1 | - | **1** |
| `Source contains "MSSQL"` | - | - | - | 1 | **1** |
| `EventID in "1,10,11,12,13,14,15,16,17,18,19,2,20,21,22,3,4,5,6,7,8,9"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | - | - | 1 | **1** |
| `EventID in "1,10,11,12,13,14,15,16,17,18,19,2,20,21,22,23,3,4,5,6,7,8,9"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | - | - | 1 | **1** |
| `EventID in "1,10,11,12,13,14,15,16,17,18,19,2,20,21,22,23,24,255,3,4,5,6,7,8,9"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | - | - | 1 | **1** |
| `EventID in "1,10,11,12,13,14,15,16,17,18,19,2,20,21,3,4,5,6,7,8,9"`<br>`Source == "Microsoft-Windows-Sysmon"` | - | - | - | 1 | **1** |
| **Total** | **4** | **70** | **6** | **7** | **87** |

### EventID

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `1` | - | 21 | 1 | 5 | **27** |
| `13` | - | 11 | 1 | 4 | **16** |
| `6` | - | 5 | - | 5 | **10** |
| `12` | - | 4 | 1 | 4 | **9** |
| `14` | - | 4 | 1 | 4 | **9** |
| `3` | - | 3 | 1 | 4 | **8** |
| `18` | - | 4 | - | 4 | **8** |
| `11` | - | 2 | 1 | 4 | **7** |
| `10` | - | 2 | - | 4 | **6** |
| `7045` | - | 5 | - | - | **5** |
| `7` | - | 1 | - | 4 | **5** |
| `5` | - | - | 1 | 4 | **5** |
| `0` | - | 4 | - | - | **4** |
| `22` | - | - | 1 | 3 | **4** |
| `15` | - | - | - | 4 | **4** |
| `16` | - | - | - | 4 | **4** |
| `17` | - | - | - | 4 | **4** |
| `19` | - | - | - | 4 | **4** |
| `2` | - | - | - | 4 | **4** |
| `20` | - | - | - | 4 | **4** |
| `21` | - | - | - | 4 | **4** |
| `4` | - | - | - | 4 | **4** |
| `8` | - | - | - | 4 | **4** |
| `9` | - | - | - | 4 | **4** |
| `23` | - | - | 1 | 2 | **3** |
| `1001` | - | 2 | - | - | **2** |
| `1069` | - | 2 | - | - | **2** |
| `1205` | - | 2 | - | - | **2** |
| `33205` | - | 1 | - | - | **1** |
| `26` | - | - | 1 | - | **1** |
| `24` | - | - | - | 1 | **1** |
| `255` | - | - | - | 1 | **1** |

### EventLevel

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `1` | 1 | - | - | - | **1** |
| `2` | 1 | - | - | - | **1** |
| `3` | 1 | - | - | - | **1** |

### EventLevelName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Error` | - | 2 | - | - | **2** |
| `error` | - | 1 | - | - | **1** |

### EventLog

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Microsoft-Windows-Sysmon/Operational` | - | 20 | - | - | **20** |
| `Application` | 2 | 7 | - | - | **9** |
| `MSExchange Management` | 2 | 5 | - | 1 | **8** |
| `System` | 1 | 1 | - | - | **2** |
| `has shutdown.exe` | - | 1 | - | - | **1** |
| `Microsoft-Windows-SMBServer/Audit` | - | 1 | - | - | **1** |

### ParameterXml

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `<Param>WinDefend</Param>` | - | 3 | - | - | **3** |
| `<Param>sgrmbroker</Param>` | - | 3 | - | - | **3** |

### RenderedDescription

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has_any Downloaded` | - | 4 | - | - | **4** |
| `!contains System.OutOfMemoryException` | - | 2 | - | - | **2** |
| `contains MSExchange Unified Messaging` | - | 2 | - | - | **2** |
| `contains TextFormattingRunProperties` | - | 2 | - | - | **2** |
| `contains umworkerprocess` | - | 2 | - | - | **2** |
| `startswith An unhandled exception occurred in a UM worker process` | - | 2 | - | - | **2** |
| `startswith The Microsoft Exchange Unified Messaging service` | - | 2 | - | - | **2** |
| `startswith Watson report` | - | 2 | - | - | **2** |
| `contains Hello` | - | 2 | - | - | **2** |
| `has_any failover` | - | 2 | - | - | **2** |
| `has_all database_name:AdfsConfigurationV4` | - | 1 | - | - | **1** |
| `contains File create` | - | 1 | - | - | **1** |
| `contains Image loaded` | - | 1 | - | - | **1** |
| `contains Network connect` | - | 1 | - | - | **1** |
| `contains Process access` | - | 1 | - | - | **1** |
| `contains Process create` | - | 1 | - | - | **1** |

### Source

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Microsoft-Windows-Sysmon` | - | 27 | 6 | 5 | **38** |
| `Service Control Manager` | - | 4 | - | - | **4** |
| `MOVEit DMZ Audit` | - | 4 | - | - | **4** |
| `Microsoft-Windows-SENSE` | - | 3 | - | - | **3** |
| `startswith MSExchange` | - | 2 | - | - | **2** |
| `ALCWebCTRL` | 1 | - | - | - | **1** |
| `MSSQL$MICROSOFT##WID` | - | 1 | - | - | **1** |
| `NETLOGON` | - | 1 | - | - | **1** |
| `contains sysmon` | - | 1 | - | - | **1** |
| `contains MSSQL` | - | - | - | 1 | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

