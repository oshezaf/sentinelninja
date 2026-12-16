# DeviceProcessEvents

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Process creation and related events

| Attribute | Value |
|:----------|:------|
| **Category** | MDE |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/deviceprocessevents) |
| **Defender XDR Advanced Hunting Schema** | [View Documentation](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceprocessevents-table) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (74 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/deviceprocessevents)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AccountDomain | string | Domain of the account. |
| AccountName | string | User name of the account. |
| AccountObjectId | string | Unique identifier for the account in Azure AD. |
| AccountSid | string | Security Identifier (SID) of the account. |
| AccountUpn | string | User principal name (UPN) of the account. |
| ActionType | string | Type of activity that triggered the event. |
| AdditionalFields | dynamic | Additional information about the entity or event. |
| AppGuardContainerId | string | Identifier for the virtualized container used by Application Guard to isolate browser activity. |
| CreatedProcessSessionId | long | Windows session ID of the created process. |
| DeviceId | string | Unique identifier for the device in the service. |
| DeviceName | string | Fully qualified domain name (FQDN) of the device. |
| FileName | string | Name of the file that the recorded action was applied to. |
| FileSize | long | Size of the file in bytes. |
| FolderPath | string | Folder containing the file that the recorded action was applied to. |
| InitiatingProcessAccountDomain | string | Domain of the account that ran the process responsible for the event. |
| InitiatingProcessAccountName | string | User name of the account that ran the process responsible for the event. |
| InitiatingProcessAccountObjectId | string | Azure AD object ID of the user account that ran the process responsible for the event. |
| InitiatingProcessAccountSid | string | Security Identifier (SID) of the account that ran the process responsible for the event. |
| InitiatingProcessAccountUpn | string | User principal name (UPN) of the account that ran the process responsible for the event. |
| InitiatingProcessCommandLine | string | Command line used to run the process that initiated the event. |
| InitiatingProcessCreationTime | datetime | Date and time when the process that initiated the event was started. |
| InitiatingProcessFileName | string | Name of the process that initiated the event. |
| InitiatingProcessFileSize | long | The size of the file (bytes) that ran the process responsible for the event. |
| InitiatingProcessFolderPath | string | Folder containing the process (image file) that initiated the event. |
| InitiatingProcessId | long | Process ID (PID) of the process that initiated the event. |
| InitiatingProcessIntegrityLevel | string | Integrity level of the process that initiated the event. Windows assigns integrity levels to processes based on certain characteristics, such as if they were launched from an internet download. These integrity levels influence permissions to resources.. |
| InitiatingProcessLogonId | long | Identifier for a logon session of the process that initiated the event. This identifier is unique on the same machine only between restarts.. |
| InitiatingProcessMD5 | string | MD5 hash of the process (image file) that initiated the event. |
| InitiatingProcessParentCreationTime | datetime | Date and time when the parent of the process responsible for the event was started. |
| InitiatingProcessParentFileName | string | Name of the parent process that spawned the process responsible for the event. |
| InitiatingProcessParentId | long | Process ID (PID) of the parent process that spawned the process responsible for the event. |
| InitiatingProcessRemoteSessionDeviceName | string | Device name of the remote device from which the initiating process's RDP session was initiated. |
| InitiatingProcessRemoteSessionIP | string | IP address of the remote device from which the initiating process's RDP session was initiated. |
| InitiatingProcessSessionId | long | Windows session ID of the initiating process. |
| InitiatingProcessSHA1 | string | SHA-1 hash of the process (image file) that initiated the event. |
| InitiatingProcessSHA256 | string | SHA-256 hash of the process (image file) that initiated the event. In some cases this column may not be populated - please use the InitiatingProcessSHA1 column instead. |
| InitiatingProcessSignatureStatus | string | Information about the signature status of the process (image file) that initiated the event. |
| InitiatingProcessSignerType | string | Type of file signer of the process (image file) that initiated the event. |
| InitiatingProcessTokenElevation | string | Token type indicating the presence or absence of User Access Control (UAC) privilege elevation applied to the process that initiated the event. |
| InitiatingProcessUniqueId | string | Unique identifier of the initiating process; this is equal to the Process Start Key in Windows devices. |
| InitiatingProcessVersionInfoCompanyName | string | The company name in version information (image file) responsible for the event. |
| InitiatingProcessVersionInfoFileDescription | string | The description in version information (image file) responsible for the event. |
| InitiatingProcessVersionInfoInternalFileName | string | The internal file name in version information (image file) responsible for the event. |
| InitiatingProcessVersionInfoOriginalFileName | string | The original file name in version information (image file) responsible for the event. |
| InitiatingProcessVersionInfoProductName | string | The product name in version information (image file) responsible for the event. |
| InitiatingProcessVersionInfoProductVersion | string | The product version in version information (image file) responsible for the event. |
| IsInitiatingProcessRemoteSession | bool | Indicates whether the initiating process was run under a remote desktop protocol (RDP) session (true) or locally (false). |
| IsProcessRemoteSession | bool | Indicates whether the created process was run under a remote desktop protocol (RDP) session (true) or locally (false). |
| LogonId | long | Identifier for a logon session. This identifier is unique on the same machine only between restarts. |
| MachineGroup | string | Machine group of the machine. This group is used by role-based access control to determine access to the machine. |
| MD5 | string | MD5 hash of the file that the recorded action was applied to. |
| ProcessCommandLine | string | Command line used to create the new process. |
| ProcessCreationTime | datetime | Date and time the process was created. |
| ProcessId | long | Process ID (PID) of the newly created process. |
| ProcessIntegrityLevel | string | Integrity level of the newly created process. Windows assigns integrity levels to processes based on certain characteristics, such as if they were launched from an internet downloaded. These integrity levels influence permissions to resources.. |
| ProcessRemoteSessionDeviceName | string | Device name of the remote device from which the created process's RDP session was initiated. |
| ProcessRemoteSessionIP | string | IP address of the remote device from which the created process's RDP session was initiated. |
| ProcessTokenElevation | string | Token type indicating the presence or absence of User Access Control (UAC) privilege elevation applied to the newly created process. |
| ProcessUniqueId | string | Unique identifier of the process; this is equal to the Process Start Key in Windows devices. |
| ProcessVersionInfoCompanyName | string | Company name from the version information of the newly created process. |
| ProcessVersionInfoFileDescription | string | Description from the version information of the newly created process. |
| ProcessVersionInfoInternalFileName | string | Internal file name from the version information of the newly created process. |
| ProcessVersionInfoOriginalFileName | string | Original file name from the version information of the newly created process. |
| ProcessVersionInfoProductName | string | Product name from the version information of the newly created process. |
| ProcessVersionInfoProductVersion | string | Product version from the version information of the newly created process. |
| ReportId | long | Event identifier based on a repeating counter. To identify unique events, this column must be used in conjunction with the ComputerName and EventTime columns.. |
| SHA1 | string | SHA-1 hash of the file that the recorded action was applied to. |
| SHA256 | string | SHA-256 of the file that the recorded action was applied to. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Date and time the event was recorded by the MDE agent on the endpoint. |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [DeviceProcessEvents Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/deviceprocessevents)
- [DeviceProcessEvents Schema Reference (Defender XDR)](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceprocessevents-table)

## Solutions (17)

This table is used by the following solutions:

- [Attacker Tools Threat Protection Essentials](../solutions/attacker-tools-threat-protection-essentials.md)
- [Cyware](../solutions/cyware.md)
- [Dev 0270 Detection and Hunting](../solutions/dev-0270-detection-and-hunting.md)
- [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)
- [Endpoint Threat Protection Essentials](../solutions/endpoint-threat-protection-essentials.md)
- [FalconFriday](../solutions/falconfriday.md)
- [HIPAA Compliance](../solutions/hipaa-compliance.md)
- [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md)
- [Legacy IOC based Threat Protection](../solutions/legacy-ioc-based-threat-protection.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)
- [MicrosoftDefenderForEndpoint](../solutions/microsoftdefenderforendpoint.md)
- [PolySwarm](../solutions/polyswarm.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Windows Security Events](../solutions/windows-security-events.md)
- [Zinc Open Source](../solutions/zinc-open-source.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Defender XDR](../connectors/microsoftthreatprotection.md) |  |

---

## Content Items Using This Table (408)

### Analytic Rules (54)

**In solution [Attacker Tools Threat Protection Essentials](../solutions/attacker-tools-threat-protection-essentials.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [PowerShell Encoded Command Execution (Living off the Land)](../content/attacker-tools-threat-protection-essentials-powershell-encoded-command-execution-living-off-the-land-7b2f4d1a-9c3e-4f72-8b1d-3e6a9f2c4b8d-1e416822.md) |  |
| [Probable AdFind Recon Tool Usage](../content/attacker-tools-threat-protection-essentials-probable-adfind-recon-tool-usage-c63ae777-d5e0-4113-8c9a-c2c9d3d09fcd-3713de66.md) |  |

**In solution [Dev 0270 Detection and Hunting](../solutions/dev-0270-detection-and-hunting.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [DEV-0270 New User Creation](../content/dev-0270-detection-and-hunting-dev-0270-new-user-creation-7965f0be-c039-4d18-8ee8-9a6add8aecf3-884bf05d.md) |  |
| [Dev-0270 Malicious Powershell usage](../content/dev-0270-detection-and-hunting-dev-0270-malicious-powershell-usage-422ca2bf-598b-4872-82bb-5f7e8fa731e7-02bc41bc.md) |  |
| [Dev-0270 Registry IOC - September 2022](../content/dev-0270-detection-and-hunting-dev-0270-registry-ioc-september-2022-2566e99f-ad0f-472a-b9ac-d3899c9283e6-d97be37a.md) |  |
| [Dev-0270 WMIC  Discovery](../content/dev-0270-detection-and-hunting-dev-0270-wmic-discovery-6b652b4f-9810-4eec-9027-7aa88ce4db23-8289b5fe.md) |  |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - key-shaped secret written to your logs](../content/dugganusa-threat-intelligence-dugganusa-key-shaped-secret-written-to-your-logs-67dbf549-159a-45b8-bbec-ab719f890544-819a4759.md) |  |

**In solution [Endpoint Threat Protection Essentials](../solutions/endpoint-threat-protection-essentials.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [CertUtil Used for File Download (Living off the Land)](../content/endpoint-threat-protection-essentials-certutil-used-for-file-download-living-off-the-land-4a9d3c2e-7f1b-4e58-9a0c-2d5b8e3f1a7c-5f9dd5d1.md) |  |

**In solution [FalconFriday](../solutions/falconfriday.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Access Token Manipulation - Create Process with Token](../content/falconfriday-access-token-manipulation-create-process-with-token-8df80270-b4fa-4a7a-931e-8d17c0b321ae-d1e3f3fd.md) |  |
| [DCOM Lateral Movement](../content/falconfriday-dcom-lateral-movement-d58035ff-0bac-4c61-a7f4-f58939ff9764-9dd841b7.md) | `ActionType != "ListeningConnectionCreated"`<br>`InitiatingProcessParentFileName == "svchost.exe"` |
| [Detecting UAC bypass - ChangePK and SLUI registry tampering](../content/falconfriday-detecting-uac-bypass-changepk-and-slui-registry-tampering-829a69ba-93e1-491f-8a1f-b19506e9d88a-8d651a60.md) | `InitiatingProcessFileName == "changepk.exe"`<br>`InitiatingProcessParentFileName == "slui.exe"`<br>`ProcessIntegrityLevel == "High"` |
| [Detecting UAC bypass - elevated COM interface](../content/falconfriday-detecting-uac-bypass-elevated-com-interface-2d5efc71-2e91-4ca2-8506-857eecb453ec-e0911a66.md) | `InitiatingProcessCommandLine has_any "E9495B87-D950-4AB5-87A5-FF6D70BF3E90"`<br>`InitiatingProcessFileName == "dllhost.exe"`<br>`ProcessIntegrityLevel == "High"` |
| [Detecting UAC bypass - modify Windows Store settings](../content/falconfriday-detecting-uac-bypass-modify-windows-store-settings-8b8fbf9c-35d4-474b-8151-a40173521293-03123f75.md) | `InitiatingProcessFileName == "wsreset.exe"`<br>`ProcessIntegrityLevel == "High"` |
| [Disable or Modify Windows Defender](../content/falconfriday-disable-or-modify-windows-defender-20d52a04-b5d8-402d-88e2-7929d12cbdcd-3b3084de.md) | `InitiatingProcessVersionInfoProductName != "Android Studio"` |
| [Ingress Tool Transfer - Certutil](../content/falconfriday-ingress-tool-transfer-certutil-f0be11a9-ec48-4df6-801d-479556044d4e-e41d03ca.md) | `ProcessCommandLine has "certutil"` |
| [Match Legitimate Name or Location - 2](../content/falconfriday-match-legitimate-name-or-location-2-dd22dc4f-ab7c-4d0a-84ad-cc393638ba31-6d4321f9.md) |  |
| [Oracle suspicious command execution](../content/falconfriday-oracle-suspicious-command-execution-e6c5ff42-0f42-4cec-994a-dabb92fe36e1-0ab82658.md) | `InitiatingProcessFileName == "oracle.exe"` |
| [Remote Desktop Protocol - SharpRDP](../content/falconfriday-remote-desktop-protocol-sharprdp-cc46e76c-0d04-40b0-9c8b-929aa40513e7-7ea028f9.md) | `ActionType == "LogonSuccess"` |
| [Rename System Utilities](../content/falconfriday-rename-system-utilities-335ddff8-b615-42cd-b593-86e419b45d78-753d3370.md) |  |
| [SMB/Windows Admin Shares](../content/falconfriday-smb-windows-admin-shares-9da25366-2c77-41a5-a159-0da5e2f5fb90-2e2330d9.md) | `ActionType == "InboundConnectionAccepted"`<br>`ProcessCommandLine != "msiexec.exe /V"` |
| [Suspicious parentprocess relationship - Office child processes.](../content/falconfriday-suspicious-parentprocess-relationship-office-child-processes.-5ee34fa1-64ed-48c7-afa2-794b244f6c60-081c16fa.md) |  |
| [Trusted Developer Utilities Proxy Execution](../content/falconfriday-trusted-developer-utilities-proxy-execution-5c2bb446-926f-4160-a233-21e335c2c290-aac01cd9.md) | `FolderPath startswith "C:\\Program Files (x86)\\Microsoft Visual Studio"`<br>`InitiatingProcessFileName in "WDExpress.exe,devenv.exe"`<br>`InitiatingProcessFolderPath startswith "C:\\Program Files (x86)\\Microsoft Visual Studio"`<br>`ProcessCommandLine has_any "/exe"`<br>`ProcessCommandLine has_any "out"` |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Account Creation](../content/microsoft-defender-xdr-account-creation-450f4e56-5bba-4070-b9d9-9204ba9d777d-b3cc4be4.md) | `InitiatingProcessFileName == "net.exe"`<br>`ProcessCommandLine !contains "/add"`<br>`ProcessCommandLine !contains "/domain"` |
| [Bitsadmin Activity](../content/microsoft-defender-xdr-bitsadmin-activity-2a1dc4c2-a8d6-4a0e-8539-9b971c851195-44faa570.md) | `ProcessCommandLine has "/Upload"`<br>`ProcessCommandLine has_any "/Transfer"` |
| [Clearing of forensic evidence from event logs using wevtutil](../content/microsoft-defender-xdr-clearing-of-forensic-evidence-from-event-logs-using-wevtutil-515d0bba-b297-4f83-8280-20ff7f27ecb1-b91bc0f3.md) | `ProcessCommandLine has "CL"`<br>`ProcessCommandLine has "WEVTUTIL"` |
| [Deletion of data on multiple drives using cipher exe](../content/microsoft-defender-xdr-deletion-of-data-on-multiple-drives-using-cipher-exe-03caa992-477f-4b19-8e2a-8cd58f8f9652-a1302600.md) | `ProcessCommandLine has "/w"` |
| [Detect Suspicious Commands Initiated by Webserver Processes](../content/microsoft-defender-xdr-detect-suspicious-commands-initiated-by-webserver-processes-fa2f7d8a-6726-465a-aa72-6f6e3d4c99d7-6071b885.md) | `InitiatingProcessFileName in "beasvc.exe,httpd.exe,w3wp.exe"`<br>`InitiatingProcessFileName startswith "tomcat"`<br>`InitiatingProcessParentFileName in "beasvc.exe,httpd.exe,w3wp.exe"`<br>`InitiatingProcessParentFileName startswith "tomcat"`<br>`ProcessCommandLine contains "%temp%"`<br>`ProcessCommandLine has "certutil"`<br>`ProcessCommandLine has "ipconfig"`<br>`ProcessCommandLine has "ping"`<br>`ProcessCommandLine has "systeminfo"`<br>`ProcessCommandLine has "timeout"`<br>`ProcessCommandLine has "wget"`<br>`ProcessCommandLine has "whoami"` |
| [Disabling Security Services via Registry](../content/microsoft-defender-xdr-disabling-security-services-via-registry-32b29155-3fd3-4a9e-a0ca-a67e2593b60b-e9f38271.md) |  |
| [Doppelpaymer Stop Services](../content/microsoft-defender-xdr-doppelpaymer-stop-services-5bdc1504-880c-4b30-a39c-7c746535928d-6df3ea36.md) | `InitiatingProcessFileName startswith "psexe"`<br>`ProcessCommandLine has "msexchange"`<br>`ProcessCommandLine has "sql"`<br>`ProcessCommandLine has "stop-service"` |
| [DopplePaymer Procdump](../content/microsoft-defender-xdr-dopplepaymer-procdump-1be34fb9-f81b-47ae-84fb-465e6686d76c-cc25e831.md) | `ProcessCommandLine contains "-ma"`<br>`ProcessCommandLine has "-accepteula"`<br>`ProcessCommandLine has "lsass"` |
| [Execution of software vulnerable to webp buffer overflow of CVE-2023-4863](../content/microsoft-defender-xdr-execution-of-software-vulnerable-to-webp-buffer-overflow-of-cve-2023-4863-26e81021-2de6-4442-a74a-a77885e96911-15de3ea9.md) |  |
| [Java Executing cmd to run Powershell](../content/microsoft-defender-xdr-java-executing-cmd-to-run-powershell-2c81c0a0-9823-4a14-b21a-2b4acd3335d2-106ea66a.md) | `InitiatingProcessFileName == "java.exe"` |
| [LSASS Credential Dumping with Procdump](../content/microsoft-defender-xdr-lsass-credential-dumping-with-procdump-c332b840-61e4-462e-a201-0e2d69bad45d-36f7eb44.md) | `ProcessCommandLine contains "-ma"`<br>`ProcessCommandLine has "-accepteula"`<br>`ProcessCommandLine has "lsass"`<br>`ProcessCommandLine has "lsass.exe"` |
| [LaZagne Credential Theft](../content/microsoft-defender-xdr-lazagne-credential-theft-7d0d3050-8dac-4b83-bfae-902f7dc0c21c-2a344765.md) |  |
| [Office Apps Launching Wscipt](../content/microsoft-defender-xdr-office-apps-launching-wscipt-174de33b-107b-4cd8-a85d-b4025a35453f-49a22465.md) | `InitiatingProcessFileName in "excel.exe,outlook.exe,winword.exe"`<br>`ProcessCommandLine has ".jse"` |
| [Potential Build Process Compromise - MDE](../content/microsoft-defender-xdr-potential-build-process-compromise-mde-1bf6e165-5e32-420e-ab4f-0da8558a8be2-c676927e.md) |  |
| [Qakbot Campaign Self Deletion](../content/microsoft-defender-xdr-qakbot-campaign-self-deletion-47c02e21-3949-4e05-a28e-576cd75ff6f6-a7a7167c.md) | `InitiatingProcessCommandLine has "-n 6"`<br>`InitiatingProcessCommandLine has "127.0.0.1"`<br>`InitiatingProcessCommandLine has "calc.exe"`<br>`InitiatingProcessFileName == "cmd.exe"` |
| [Qakbot Discovery Activies](../content/microsoft-defender-xdr-qakbot-discovery-activies-ba9db6b2-3d05-42ae-8aee-3a15bbe29f27-5676e3c6.md) | `InitiatingProcessCommandLine endswith "127.0.0.1"`<br>`InitiatingProcessCommandLine has "-a"`<br>`InitiatingProcessCommandLine has "-nao"`<br>`InitiatingProcessCommandLine has "-t"`<br>`InitiatingProcessCommandLine has "/all"`<br>`InitiatingProcessFileName in "explorer.exe,mobsync.exe"` |
| [Rare Process as a Service](../content/microsoft-defender-xdr-rare-process-as-a-service-91a451e3-178f-41b2-9e5d-da97d75b9971-365d2f3a.md) |  |
| [Regsvr32 Rundll32 with Anomalous Parent Process](../content/microsoft-defender-xdr-regsvr32-rundll32-with-anomalous-parent-process-2624fc55-0998-4897-bb48-1c6422befce4-d1e3cdd5.md) |  |
| [Shadow Copy Deletions](../content/microsoft-defender-xdr-shadow-copy-deletions-28c63a44-2d35-48b7-831b-3ed24af17c7e-dcc95706.md) |  |
| [Stopping multiple processes using taskkill](../content/microsoft-defender-xdr-stopping-multiple-processes-using-taskkill-4dd31bd5-11a3-4b9c-a7c5-4927ab4f2a77-6e396de6.md) |  |

**In solution [PolySwarm](../solutions/polyswarm.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [PolySwarm malicious file observed](../content/polyswarm-polyswarm-malicious-file-observed-8c1ad849-0d24-429f-9b6e-aeb1baa2b470-197a39f1.md) |  |

**In solution [Windows Security Events](../solutions/windows-security-events.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [WMI Spawning Suspicious Child Process (Living off the Land)](../content/windows-security-events-wmi-spawning-suspicious-child-process-living-off-the-land-3c8e5f0b-1d4a-4b69-9c2e-7f0d3a5e8b1f-c2b2f4ac.md) |  |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Zinc Actor IOCs files - October 2022](../content/zinc-open-source-zinc-actor-iocs-files-october-2022-9a7f6651-801b-491c-a548-8b454b356eaa-72407d32.md) |  |
| [[Deprecated] - Zinc Actor IOCs domains hashes IPs and useragent - October 2022](../content/zinc-open-source-[deprecated]-zinc-actor-iocs-domains-hashes-ips-and-useragent-october-2022-95543d6d-f00d-4193-a63f-4edeefb7ec36-8da482ab.md) |  |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Audit policy manipulation using auditpol utility](../content/standalone-content-audit-policy-manipulation-using-auditpol-utility-66276b14-32c5-4226-88e3-080dacc31ce1-c1e75d10.md) | `InitiatingProcessFileName == "auditpol.exe"` |
| [Dev-0228 File Path Hashes November 2021](../content/standalone-content-dev-0228-file-path-hashes-november-2021-3b443f22-9be9-4c35-ac70-a94757748439-59975a39.md) |  |
| [Email access via active sync](../content/standalone-content-email-access-via-active-sync-2f561e20-d97b-4b13-b02d-18b34af6e87c-db926024.md) |  |
| [Identify Mango Sandstorm powershell commands](../content/standalone-content-identify-mango-sandstorm-powershell-commands-ce74dc9a-cb3c-4081-8c2f-7d39f6b7bae1-0c4365d3.md) |  |
| [PHP Worker Process Spawning Shell/Recon Tool](../content/standalone-content-php-worker-process-spawning-shell-recon-tool-56cda6d3-8402-4d6c-a2e7-f72b1efed280-4c33674c.md) | `ProcessCommandLine has_any "/bin/sh"` |
| [SUNBURST suspicious SolarWinds child processes](../content/standalone-content-sunburst-suspicious-solarwinds-child-processes-4a3073ac-7383-48a9-90a8-eb6716183a54-79d6bcd9.md) | `InitiatingProcessFileName == "solarwinds.businesslayerhost.exe"` |
| [Security Service Registry ACL Modification](../content/standalone-content-security-service-registry-acl-modification-473d57e6-f787-435c-a16b-b38b51fa9a4b-e336a7bc.md) |  |
| [Unusual identity creation using exchange powershell](../content/standalone-content-unusual-identity-creation-using-exchange-powershell-0a3f4f4f-46ad-4562-acd6-f17730a5aef4-15284931.md) |  |

### Defender Custom Detections (10)

**In solution [Attacker Tools Threat Protection Essentials](../solutions/attacker-tools-threat-protection-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [PowerShell Encoded Command Execution (Living off the Land)](../content/attacker-tools-threat-protection-essentials-powershell-encoded-command-execution-living-off-the-land-xdr-7b2f4d1a-9c3e-4f72-8b1d-3e6a9f2c4b8d-ae0e5a12.md) |  |
| [Probable AdFind Recon Tool Usage](../content/attacker-tools-threat-protection-essentials-probable-adfind-recon-tool-usage-xdr-c63ae777-d5e0-4113-8c9a-c2c9d3d09fcd-69556c1a.md) |  |

**In solution [Dev 0270 Detection and Hunting](../solutions/dev-0270-detection-and-hunting.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [DEV-0270 New User Creation](../content/dev-0270-detection-and-hunting-dev-0270-new-user-creation-xdr-7965f0be-c039-4d18-8ee8-9a6add8aecf3-658437c0.md) |  |
| [Dev-0270 Malicious Powershell usage](../content/dev-0270-detection-and-hunting-dev-0270-malicious-powershell-usage-xdr-422ca2bf-598b-4872-82bb-5f7e8fa731e7-165e8881.md) |  |
| [Dev-0270 Registry IOC - September 2022](../content/dev-0270-detection-and-hunting-dev-0270-registry-ioc-september-2022-xdr-2566e99f-ad0f-472a-b9ac-d3899c9283e6-30bdaebb.md) |  |
| [Dev-0270 WMIC  Discovery](../content/dev-0270-detection-and-hunting-dev-0270-wmic-discovery-xdr-6b652b4f-9810-4eec-9027-7aa88ce4db23-4fad5c0b.md) |  |

**In solution [Endpoint Threat Protection Essentials](../solutions/endpoint-threat-protection-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [CertUtil Used for File Download (Living off the Land)](../content/endpoint-threat-protection-essentials-certutil-used-for-file-download-living-off-the-land-xdr-4a9d3c2e-7f1b-4e58-9a0c-2d5b8e3f1a7c-58441a40.md) |  |

**In solution [Windows Security Events](../solutions/windows-security-events.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [WMI Spawning Suspicious Child Process (Living off the Land)](../content/windows-security-events-wmi-spawning-suspicious-child-process-living-off-the-land-xdr-3c8e5f0b-1d4a-4b69-9c2e-7f0d3a5e8b1f-e02df510.md) |  |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Zinc Actor IOCs files - October 2022](../content/zinc-open-source-zinc-actor-iocs-files-october-2022-xdr-9a7f6651-801b-491c-a548-8b454b356eaa-27ea97c7.md) |  |
| [[Deprecated] - Zinc Actor IOCs domains hashes IPs and useragent - October 2022](../content/zinc-open-source-[deprecated]-zinc-actor-iocs-domains-hashes-ips-and-useragent-october-2022-xdr-95543d6d-f00d-4193-a63f-4edeefb7ec36-12104365.md) |  |

### Hunting Queries (332)

**In solution [Cyware](../solutions/cyware.md):** `ProcessCommandLine has "powershell.exe"`

| Hunting Query |
|:-------------|
| [Detecting Suspicious PowerShell Command Executions](../content/cyware-detecting-suspicious-powershell-command-executions-47559078-dc4c-4de3-96fe-270d4ca95446-741c48d3.md) |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - file or process matched a file-hash indicator (Defender for Endpoint)](../content/dugganusa-threat-intelligence-dugganusa-file-or-process-matched-a-file-hash-indicator-defender-for-endpo-f9398de3-89c5-4fa6-9193-3bc04814d65a-70449c4f.md) |  |
| [DugganUSA - key-shaped secrets already in your logs (30-day sweep)](../content/dugganusa-threat-intelligence-dugganusa-key-shaped-secrets-already-in-your-logs-30-day-sweep-9eb2060f-fcd7-4e1e-b779-07a69e7a458c-0dd6ba9f.md) |  |

**In solution [Endpoint Threat Protection Essentials](../solutions/endpoint-threat-protection-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Backup Deletion](../content/endpoint-threat-protection-essentials-backup-deletion-56ebae61-89cf-42d9-99f4-3dff8ba33885-e1c87558.md) |  |
| [Potential Microsoft Security Services Tampering](../content/endpoint-threat-protection-essentials-potential-microsoft-security-services-tampering-e10e1d2f-265d-4d90-9037-7f3a6ed8a91e-8c1dc76e.md) | `InitiatingProcessCommandLine has "$true"`<br>`InitiatingProcessCommandLine has "/IM"`<br>`InitiatingProcessCommandLine has "Set-MpPreference"`<br>`InitiatingProcessCommandLine has "Start"`<br>`InitiatingProcessCommandLine has "config"`<br>`InitiatingProcessParentFileName != "cscript.exe"` |
| [Rare Windows Firewall Rule updates using Netsh](../content/endpoint-threat-protection-essentials-rare-windows-firewall-rule-updates-using-netsh-e3e8c913-e5e9-4517-b4f7-dd1ec071888f-d0fef21e.md) | `InitiatingProcessCommandLine has_all "advfirewall"`<br>`InitiatingProcessFileName == "netsh.exe"` |
| [Unicode Obfuscation in Command Line](../content/endpoint-threat-protection-essentials-unicode-obfuscation-in-command-line-a953f304-12e4-48ae-bedc-d58fb1b0c6a6-25c755ef.md) |  |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Cloud Run Command followed by kernel persistence indicators on target servers](../content/hybrid-attack-cloud-&-identity-cloud-run-command-followed-by-kernel-persistence-indicators-on-target-ser-b441f4ca-9de2-4dd4-b0de-7c8f869f20a1-49bbe6d8.md) |  |

**In solution [Legacy IOC based Threat Protection](../solutions/legacy-ioc-based-threat-protection.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Dev-0056 Command Line Activity November 2021](../content/legacy-ioc-based-threat-protection-dev-0056-command-line-activity-november-2021-e2629949-2043-4421-8064-bca23c8491dd-1cdb73c2.md) |  |
| [Dev-0322 Command Line Activity November 2021](../content/legacy-ioc-based-threat-protection-dev-0322-command-line-activity-november-2021-78fa22f9-0c13-4847-bbe6-6a7aa1b47547-84856956.md) | `InitiatingProcessCommandLine matchesregex "save HKLM\\SYSTEM [^ ]*_System.HIV"`<br>`ProcessCommandLine matchesregex "cmd.exe /c"`<br>`ProcessCommandLine matchesregex "save HKLM\\SYSTEM [^ ]*_System.HIV"` |
| [Dev-0322 File Drop Activity November 2021](../content/legacy-ioc-based-threat-protection-dev-0322-file-drop-activity-november-2021-5bf2d4d8-ea03-4673-aaf8-716a61446022-414e8f6c.md) |  |
| [Nylon Typhoon Command Line Activity November 2021](../content/legacy-ioc-based-threat-protection-nylon-typhoon-command-line-activity-november-2021-bb30abbc-9af6-4a37-9536-e9207e023989-bdd1efea.md) |  |
| [SolarWinds Inventory](../content/legacy-ioc-based-threat-protection-solarwinds-inventory-278592b5-612b-48a4-bb38-4c01ff8ee2a5-c7f23741.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Account Creation](../content/microsoft-defender-xdr-account-creation-d0585c34-1b03-473c-938d-11fe73f7e053-4486ca7f.md) | `InitiatingProcessFileName == "net.exe"`<br>`ProcessCommandLine !contains "/add"`<br>`ProcessCommandLine !contains "/domain"` |
| [Anomalous Payload Delivered from ISO files](../content/microsoft-defender-xdr-anomalous-payload-delivered-from-iso-files-14694b88-a6e9-4cd1-9c4a-e382bdd82d8d-9bc45897.md) |  |
| [Bitsadmin Activity](../content/microsoft-defender-xdr-bitsadmin-activity-bba7bbbe-5aa3-4c08-bd23-dd6cd8ccaf20-7a642ef6.md) | `ProcessCommandLine has "/Upload"`<br>`ProcessCommandLine has_any "/Transfer"` |
| [Check for multiple signs of Ransomware Activity](../content/microsoft-defender-xdr-check-for-multiple-signs-of-ransomware-activity-4f669adc-2c00-4bc8-896b-e59f068dcb18-164f406c.md) | `ProcessCommandLine has "cl"`<br>`ProcessCommandLine has "config"`<br>`ProcessCommandLine has "delete"`<br>`ProcessCommandLine has "deletejournal"`<br>`ProcessCommandLine has "disabled"`<br>`ProcessCommandLine has "sc"`<br>`ProcessCommandLine has "shadowcopy delete"`<br>`ProcessCommandLine has "usn"`<br>`ProcessCommandLine has "wbadmin"`<br>`ProcessCommandLine has "wevtutil"`<br>`ProcessCommandLine has "wmic"` |
| [Clear System Logs](../content/microsoft-defender-xdr-clear-system-logs-6284b962-ab0d-46d8-a47f-1eb1ac1be463-c8af8f2d.md) | `ProcessCommandLine has "deletejournal"`<br>`ProcessCommandLine has "usn"` |
| [Clearing of forensic evidence from event logs using wevtutil](../content/microsoft-defender-xdr-clearing-of-forensic-evidence-from-event-logs-using-wevtutil-3dd9ab09-0ea3-4f47-ba10-f84045ab52c3-f7cf440c.md) | `ProcessCommandLine has "CL"`<br>`ProcessCommandLine has "WEVTUTIL"` |
| [Credential Harvesting Using LaZagne](../content/microsoft-defender-xdr-credential-harvesting-using-lazagne-79f9bb6b-6d31-412e-b3bc-6e5ad1303112-a9fbb57d.md) | `ProcessCommandLine has "hklm"`<br>`ProcessCommandLine has "sam"`<br>`ProcessCommandLine has "save"` |
| [DLLHost.exe WMIC domain discovery](../content/microsoft-defender-xdr-dllhost.exe-wmic-domain-discovery-f086d58b-c44b-4fae-903b-f65ad042a4ee-83b2c14e.md) | `InitiatingProcessCommandLine == "dllhost.exe"`<br>`InitiatingProcessFileName == "dllhost.exe"`<br>`ProcessCommandLine has "wmic computersystem get domain"` |
| [Deletion of data on multiple drives using cipher exe](../content/microsoft-defender-xdr-deletion-of-data-on-multiple-drives-using-cipher-exe-cb2fb8f9-89bd-485e-8422-da8cb6c7bc23-f8c40db4.md) | `ProcessCommandLine has "/w"` |
| [Detect MaiSniper](../content/microsoft-defender-xdr-detect-maisniper-e17ddfc6-7478-443b-99ff-286f3d09b8aa-ab6dfb83.md) |  |
| [Detect Malicious use of MSIExec](../content/microsoft-defender-xdr-detect-malicious-use-of-msiexec-7a5597de-7e99-470d-944f-acb163b9cb14-a76d8af7.md) | `ProcessCommandLine has "http"`<br>`ProcessCommandLine has "return"` |
| [Detect Malicious use of Msiexec Mimikatz](../content/microsoft-defender-xdr-detect-malicious-use-of-msiexec-mimikatz-58e6170e-0512-4485-9638-463fdde85b0e-0de34535.md) | `InitiatingProcessFileName == "msiexec.exe"`<br>`ProcessCommandLine contains "privilege::"`<br>`ProcessCommandLine contains "token::"`<br>`ProcessCommandLine has "sekurlsa"` |
| [Detect Suspicious Commands Initiated by Webserver Processes](../content/microsoft-defender-xdr-detect-suspicious-commands-initiated-by-webserver-processes-fa2f7d8a-6726-465a-aa72-6f6e3d4c99d7-f6d9e7c9.md) | `InitiatingProcessFileName in "beasvc.exe,httpd.exe,w3wp.exe"`<br>`InitiatingProcessFileName startswith "tomcat"`<br>`InitiatingProcessParentFileName in "beasvc.exe,httpd.exe,w3wp.exe"`<br>`InitiatingProcessParentFileName startswith "tomcat"`<br>`ProcessCommandLine contains "%temp%"`<br>`ProcessCommandLine has "certutil"`<br>`ProcessCommandLine has "ipconfig"`<br>`ProcessCommandLine has "ping"`<br>`ProcessCommandLine has "systeminfo"`<br>`ProcessCommandLine has "timeout"`<br>`ProcessCommandLine has "wget"`<br>`ProcessCommandLine has "whoami"` |
| [Detect Suspicious Mshta Usage](../content/microsoft-defender-xdr-detect-suspicious-mshta-usage-81f02314-2ff5-45cb-a35d-0deb546a0104-6bc93255.md) | `InitiatingProcessCommandLine contains "<script>"`<br>`InitiatingProcessFileName == "mshta.exe"` |
| [Disabling Services via Registry](../content/microsoft-defender-xdr-disabling-services-via-registry-06ea5081-cdea-40c8-b829-240ece951243-b119d09b.md) |  |
| [Doppelpaymer Stop Services](../content/microsoft-defender-xdr-doppelpaymer-stop-services-abf42310-51c7-4d7f-98d2-e5af09859aab-837c2062.md) | `InitiatingProcessFileName startswith "psexe"`<br>`ProcessCommandLine has "msexchange"`<br>`ProcessCommandLine has "sql"`<br>`ProcessCommandLine has "stop-service"` |
| [DopplePaymer Procdump](../content/microsoft-defender-xdr-dopplepaymer-procdump-89b31213-4350-4730-8d27-26667ce53894-14013cca.md) | `ProcessCommandLine contains "-ma"`<br>`ProcessCommandLine has "-accepteula"`<br>`ProcessCommandLine has "lsass"` |
| [Enumeration of Users & Groups for Lateral Movement](../content/microsoft-defender-xdr-enumeration-of-users-&-groups-for-lateral-movement-29683151-e15d-4c0c-845b-892be89bf080-776e21b6.md) | `ProcessCommandLine !contains "/add"`<br>`ProcessCommandLine !contains "\\"`<br>`ProcessCommandLine contains "/do"`<br>`ProcessCommandLine contains "/domain"`<br>`ProcessCommandLine contains "group"`<br>`ProcessCommandLine contains "user"` |
| [Hunt for RMM tool execution following Teams messages](../content/microsoft-defender-xdr-hunt-for-rmm-tool-execution-following-teams-messages-a2ad014d-0a3a-45eb-ad58-b20532b86015-962a0f7b.md) |  |
| [Imminent Ransomware](../content/microsoft-defender-xdr-imminent-ransomware-846bf25e-3d2d-4122-9b60-adfadd2fc616-8ac809d0.md) |  |
| [Java Executing cmd to run Powershell](../content/microsoft-defender-xdr-java-executing-cmd-to-run-powershell-a18e8bcf-e05d-4e45-bc6e-2c5004729fbd-5f3d8e5c.md) | `InitiatingProcessFileName == "java.exe"` |
| [Judgement Panda Exfil Activity](../content/microsoft-defender-xdr-judgement-panda-exfil-activity-d7b7dcad-d806-4a61-b8fc-0d7c9c45bdec-328fcbc7.md) |  |
| [LSASS Credential Dumping with Procdump](../content/microsoft-defender-xdr-lsass-credential-dumping-with-procdump-0b985ed8-aacd-41ba-9b17-489be9224159-bfd6b1c4.md) | `ProcessCommandLine contains "-ma"`<br>`ProcessCommandLine has "-accepteula"`<br>`ProcessCommandLine has "lsass"`<br>`ProcessCommandLine has "lsass.exe"` |
| [LaZagne Credential Theft](../content/microsoft-defender-xdr-lazagne-credential-theft-829cf5ba-39d5-4986-814e-d46f8437c27b-582ee4d3.md) |  |
| [MITRE - Suspicious Events](../content/microsoft-defender-xdr-mitre-suspicious-events-8722489a-d6f1-4b66-98e9-e3dfda902019-d9aac0e5.md) |  |
| [Malicious Use of MSBuild as LOLBin](../content/microsoft-defender-xdr-malicious-use-of-msbuild-as-lolbin-1850a459-b009-43d0-a575-8284b737eef8-536fff50.md) | `InitiatingProcessFileName == "wmiprvse.exe"`<br>`ProcessCommandLine has "programdata"` |
| [Office Apps Launching Wscipt](../content/microsoft-defender-xdr-office-apps-launching-wscipt-fe912310-32f5-4256-933b-d4b45e7e6e54-b7198749.md) | `InitiatingProcessFileName in "excel.exe,outlook.exe,winword.exe"`<br>`ProcessCommandLine has ".jse"` |
| [Possible Teams phishing activity](../content/microsoft-defender-xdr-possible-teams-phishing-activity-01cf63bd-debd-4d03-847c-d19c31844501-3b0f03e4.md) |  |
| [PowerShell Downloads](../content/microsoft-defender-xdr-powershell-downloads-3842e70d-45be-43b1-8206-4ebc4c305f34-740af97e.md) | `ProcessCommandLine has "DownloadFile"`<br>`ProcessCommandLine has "IEX"`<br>`ProcessCommandLine has "Invoke-Shellcode"`<br>`ProcessCommandLine has "Invoke-WebRequest"`<br>`ProcessCommandLine has "Net.WebClient"`<br>`ProcessCommandLine has "Start-BitsTransfer"`<br>`ProcessCommandLine has "http"`<br>`ProcessCommandLine has "mpcmdrun.exe"` |
| [PowerShell adding exclusion path for Microsoft Defender of ProgramData](../content/microsoft-defender-xdr-powershell-adding-exclusion-path-for-microsoft-defender-of-programdata-88707168-d4a4-4ca7-a516-b2ee0310af1b-015fc198.md) |  |
| [Qakbot Campaign Self Deletion](../content/microsoft-defender-xdr-qakbot-campaign-self-deletion-63ecff0f-3a86-468b-8c9e-a7a88fe33ebb-060f18ee.md) | `InitiatingProcessCommandLine has "-n 6"`<br>`InitiatingProcessCommandLine has "127.0.0.1"`<br>`InitiatingProcessCommandLine has "calc.exe"`<br>`InitiatingProcessFileName == "cmd.exe"` |
| [Qakbot Discovery Activities](../content/microsoft-defender-xdr-qakbot-discovery-activities-e18109aa-f252-48ec-b115-1b7c16e1174f-3eebc714.md) | `InitiatingProcessCommandLine endswith "127.0.0.1"`<br>`InitiatingProcessCommandLine has "-a"`<br>`InitiatingProcessCommandLine has "-nao"`<br>`InitiatingProcessCommandLine has "-t"`<br>`InitiatingProcessCommandLine has "/all"`<br>`InitiatingProcessFileName in "explorer.exe,mobsync.exe"` |
| [Qakbot Reconnaissance Activities](../content/microsoft-defender-xdr-qakbot-reconnaissance-activities-d6991ef1-b225-4780-b6a6-cfe9b5278f5e-9d2f618d.md) | `ProcessCommandLine has_any "whoami /all"` |
| [Rare Process as a Service](../content/microsoft-defender-xdr-rare-process-as-a-service-96976bb1-1993-45b8-a477-8236ee93976b-cf1c1157.md) |  |
| [Regsvr32 Rundll32 with Anomalous Parent Process](../content/microsoft-defender-xdr-regsvr32-rundll32-with-anomalous-parent-process-54ea2379-28e7-48e1-8dfd-aaf8fb1331ba-f2e2f8cf.md) |  |
| [Shadow Copy Deletions](../content/microsoft-defender-xdr-shadow-copy-deletions-aa3a8508-c0ff-404d-8d5c-4e7f548b0d86-2314d5da.md) |  |
| [Spoolsv Spawning Rundll32](../content/microsoft-defender-xdr-spoolsv-spawning-rundll32-3cc2127f-d9ca-46a0-9628-89f702be82b3-a70aa85d.md) | `InitiatingProcessCommandLine endswith "rundll32.exe"`<br>`InitiatingProcessFileName == "rundll32.exe"`<br>`InitiatingProcessParentFileName has "spoolsv.exe"` |
| [Stopping multiple processes using taskkill](../content/microsoft-defender-xdr-stopping-multiple-processes-using-taskkill-4dd31bd5-11a3-4b9c-a7c5-4927ab4f2a77-452d3cd2.md) |  |
| [Suspicious Tomcat Confluence Process Launch](../content/microsoft-defender-xdr-suspicious-tomcat-confluence-process-launch-c5b3e559-7c44-442c-9e73-c753abb02c13-64887431.md) | `InitiatingProcessCommandLine has "confluence"` |
| [Turning off services using sc exe](../content/microsoft-defender-xdr-turning-off-services-using-sc-exe-9674f529-f0e9-4305-862d-479ccc9e28f1-0bc91883.md) | `ProcessCommandLine has "config"`<br>`ProcessCommandLine has "disabled"`<br>`ProcessCommandLine has "sc"` |
| [Webserver Executing Suspicious Applications](../content/microsoft-defender-xdr-webserver-executing-suspicious-applications-761230a3-71ad-4522-bfbc-1dca698ffc42-109b5a61.md) | `InitiatingProcessFileName in "httpd.exe,w3wp.exe"` |

**In solution [MicrosoftDefenderForEndpoint](../solutions/microsoftdefenderforendpoint.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Probable AdFind Recon Tool Usage](../content/microsoftdefenderforendpoint-probable-adfind-recon-tool-usage-c63ae777-d5e0-4113-8c9a-c2c9d3d09fcd-d6063f03.md) |  |
| [SUNBURST suspicious SolarWinds child processes](../content/microsoftdefenderforendpoint-sunburst-suspicious-solarwinds-child-processes-4a3073ac-7383-48a9-90a8-eb6716183a54-27b732fb.md) | `InitiatingProcessFileName == "solarwinds.businesslayerhost.exe"` |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [AI coding CLI launched with permission bypass by a package manager process](../content/standalone-content-ai-coding-cli-launched-with-permission-bypass-by-a-package-manager-process-367a59ec-219b-4614-9eea-f306e682ddff-5dfce821.md) | `ProcessCommandLine has_all "--approval-mode"`<br>`ProcessCommandLine has_any "claude"` |
| [AI coding agent startup hook executing a script or download](../content/standalone-content-ai-coding-agent-startup-hook-executing-a-script-or-download-e247384b-24d8-42fe-b61a-83b3e92f6552-43d1e055.md) |  |
| [ARTEX - agent framework running on a monitored host](../content/standalone-content-artex-agent-framework-running-on-a-monitored-host-b02767a0-95d2-51d9-b99b-c9f8c36fde1a-8a172278.md) |  |
| [ASP.NET ViewState forgery - verification failures and IIS worker command execution (stolen machine keys)](../content/standalone-content-asp.net-viewstate-forgery-verification-failures-and-iis-worker-command-execution-stol-66f39391-9c17-4fa7-afc5-af1a522d756b-1e394427.md) |  |
| [Agent Zero - on a host, with attack tools or a tunnel](../content/standalone-content-agent-zero-on-a-host,-with-attack-tools-or-a-tunnel-c1dc258c-8888-5f8e-bf6b-e770c81b4b60-7203f103.md) |  |
| [Agentic offensive framework - burst of offensive tools launched by one process](../content/standalone-content-agentic-offensive-framework-burst-of-offensive-tools-launched-by-one-process-bf7bf5a2-01a8-44dc-afc6-06dded24db33-2a91b5f6.md) |  |
| [BadUSB HID injection PowerShell via Windows Run dialog](../content/standalone-content-badusb-hid-injection-powershell-via-windows-run-dialog-683b2baa-39c3-457d-b64e-2e57c8fc83ba-4d143c79.md) | `InitiatingProcessFileName == "explorer.exe"`<br>`ProcessCommandLine has_all "-ExecutionPolicy"`<br>`ProcessCommandLine has_all "-WindowStyle"` |
| [Cairn - server, dispatcher and worker containers on a host](../content/standalone-content-cairn-server,-dispatcher-and-worker-containers-on-a-host-c21e77f5-a337-5183-b55d-630a9e90348c-1bc2a34a.md) |  |
| [CyberStrikeAI - implant persistence and file names](../content/standalone-content-cyberstrikeai-implant-persistence-and-file-names-c2199b61-7e0f-5de2-8902-eb8a8c73242c-f81db4c9.md) |  |
| [Hermes Agent - set up for attack on a host](../content/standalone-content-hermes-agent-set-up-for-attack-on-a-host-26e95714-4b60-54cd-a21a-932c83053911-d95b8a19.md) |  |
| [HexStrike - tool server on a host](../content/standalone-content-hexstrike-tool-server-on-a-host-25348092-6772-56bf-9dc3-663ab2800d0f-6a46b95e.md) |  |
| [IIS module installed via registration, config change, a DLL written by w3wp.exe, or an unusual DLL load (T1505.004)](../content/standalone-content-iis-module-installed-via-registration,-config-change,-a-dll-written-by-w3wp.exe,-or-a-3a6a1215-b682-469d-b72a-82c3c135070a-ee801448.md) |  |
| [List all the VScode Extensions which are installed on a user system](../content/standalone-content-list-all-the-vscode-extensions-which-are-installed-on-a-user-system-75830932-794e-4a18-b62f-cc2a010080b5-7d90993c.md) | `ProcessCommandLine contains "VSIxs"`<br>`ProcessCommandLine contains "vsce-sign.exe"` |
| [MCP server process accesses credentials or downloads a payload](../content/standalone-content-mcp-server-process-accesses-credentials-or-downloads-a-payload-0345bcb4-fd7a-490a-8bf6-0e6f9133576d-9d66399f.md) |  |
| [MDE_FindsPowerShellExecutionEvents](../content/standalone-content-mde-findspowershellexecutionevents-a8767489-6dd5-4173-a49e-7f0365dd6e16-361ac29b.md) | `ProcessCommandLine has "DownloadFile"`<br>`ProcessCommandLine has "Invoke-Shellcode"`<br>`ProcessCommandLine has "Invoke-WebRequest"`<br>`ProcessCommandLine has "Net.WebClient"`<br>`ProcessCommandLine has "http:"` |
| [NemesIIS (CVE-2026-142748) exploitation - IIS worker runs marker, discovery, secret-search or download commands](../content/standalone-content-nemesiis-cve-2026-142748-exploitation-iis-worker-runs-marker,-discovery,-secret-searc-0e0df822-ad34-4d8d-b6a1-850462b4b217-c49afbdd.md) |  |
| [PentAGI - server and worker containers on a host](../content/standalone-content-pentagi-server-and-worker-containers-on-a-host-ec414546-9949-5a2a-aaaf-46f5640df6db-af451232.md) |  |
| [Process executes commands or compiles code shortly after contacting an LLM API](../content/standalone-content-process-executes-commands-or-compiles-code-shortly-after-contacting-an-llm-api-28cd621f-e382-4cab-902a-c9ca5544e2b9-14d10fea.md) |  |
| [Strix - AI penetration testing agent on a host](../content/standalone-content-strix-ai-penetration-testing-agent-on-a-host-533042e3-ce3e-5e0f-ac10-88facbc7ac39-7fc6d07e.md) |  |
| [Windows OpenSSH indirect command execution](../content/standalone-content-windows-openssh-indirect-command-execution-7938ebca-773c-449d-97ff-6dfb307544e6-a91fb3dd.md) | `ActionType == "ProcessCreated"`<br>`ProcessCommandLine has_any "cmd"` |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [7-zip-prep-for-exfiltration](../content/github-only-7-zip-prep-for-exfiltration-66d73c14-f888-4748-a0ae-609577fcb51f-5c78f93d.md) | `ProcessCommandLine contains "ProgramData\\pst"` |
| [APT Baby Shark](../content/github-only-apt-baby-shark-26721b80-a9b7-4594-9b0f-ec21e5da1bc2-2d7f9282.md) | `ProcessCommandLine == "cmd.exe /c taskkill /im cmd.exe"`<br>`ProcessCommandLine startswith "powershell.exe mshta.exe http"` |
| [APT29 thinktanks](../content/github-only-apt29-thinktanks-40446d6e-745d-4689-a477-6b6a43a15755-c2f9bfde.md) | `ProcessCommandLine has "-noni -ep bypass $"` |
| [Abuse.ch Recent Threat Feed](../content/github-only-abuse.ch-recent-threat-feed-2bcdf59a-679d-4585-93e7-f14d674de205-f83323a5.md) |  |
| [Abuse.ch Recent Threat Feed (1)](../content/github-only-abuse.ch-recent-threat-feed-1-8bd9e7c0-82b9-43b4-b58e-53d1ee6d9180-d82c3247.md) |  |
| [Accessibility Features](../content/github-only-accessibility-features-a5649d8b-e54b-4e2b-925a-106bf838d69c-dbe14580.md) |  |
| [Add malicious user to Admins and RDP users group via PowerShell](../content/github-only-add-malicious-user-to-admins-and-rdp-users-group-via-powershell-44a201c4-502a-4b75-871e-a2dc7f6d2e98-f49eeb1a.md) | `InitiatingProcessFileName == "powershell.exe"` |
| [AppLocker Policy Design Assistant](../content/github-only-applocker-policy-design-assistant-7ae72c80-c114-43cd-bd99-46dab7c13338-5b32f24a.md) | `FolderPath !startswith "/"` |
| [Backup deletion](../content/github-only-backup-deletion-fc2c12c1-ee93-45c2-9a1f-f8a143ec3eb1-f98a2e92.md) | `ProcessCommandLine has "delete"`<br>`ProcessCommandLine has "shadowcopy"` |
| [BadUSB LOLBIN execution via certutil (HID injection via Run dialog)](../content/github-only-badusb-lolbin-execution-via-certutil-hid-injection-via-run-dialog-d71e736b-f6e7-4acb-86f5-3696041868d7-62f2fc72.md) | `InitiatingProcessFileName == "explorer.exe"`<br>`ProcessCommandLine has "certutil"` |
| [Base64 Detector and Decoder](../content/github-only-base64-detector-and-decoder-89fc1421-8387-4c2b-9bcb-75ead57ccb2c-25716cea.md) |  |
| [Base64encodePEFile](../content/github-only-base64encodepefile-1174ae5b-8ce9-4321-a4e2-99e5f016beed-0c3ad660.md) | `ProcessCommandLine contains "TVqQAAMAAAAEAAA"` |
| [Baseline Comparison](../content/github-only-baseline-comparison-4d17ae75-87e8-4272-9aec-16448b1430bc-6e7e6931.md) |  |
| [Bear Activity GTR 2019](../content/github-only-bear-activity-gtr-2019-376d30db-e3ab-49fb-852a-00d1ade65a54-002c22c8.md) |  |
| [Bitsadmin Activity](../content/github-only-bitsadmin-activity-2458e226-76e6-458c-8bf7-8766cc993b82-80426643.md) | `ProcessCommandLine has "/Upload"`<br>`ProcessCommandLine has_any "/Transfer"` |
| [CVE-2021-36934 usage detection](../content/github-only-cve-2021-36934-usage-detection-ab0afd3c-47fc-4a82-83ad-5c92528bdf08-7a7786df.md) | `AccountName != "system"`<br>`ProcessCommandLine contains "HKLM"` |
| [Check for multiple signs of ransomware activity](../content/github-only-check-for-multiple-signs-of-ransomware-activity-3b0a6901-6149-4856-bc6e-149ca654bc8c-fd676ca9.md) | `ProcessCommandLine has "cl"`<br>`ProcessCommandLine has "config"`<br>`ProcessCommandLine has "delete"`<br>`ProcessCommandLine has "deletejournal"`<br>`ProcessCommandLine has "disabled"`<br>`ProcessCommandLine has "sc"`<br>`ProcessCommandLine has "shadowcopy delete"`<br>`ProcessCommandLine has "usn"`<br>`ProcessCommandLine has "wbadmin"`<br>`ProcessCommandLine has "wevtutil"`<br>`ProcessCommandLine has "wmic"` |
| [Clearing of forensic evidence from event logs using wevtutil](../content/github-only-clearing-of-forensic-evidence-from-event-logs-using-wevtutil-4c086156-63ea-469c-bc85-c57e2ed4ac32-3c9fec5f.md) | `ProcessCommandLine has "CL"`<br>`ProcessCommandLine has "WEVTUTIL"` |
| [ClickFix and FileFix execution correlated with RunMRU](../content/github-only-clickfix-and-filefix-execution-correlated-with-runmru-9a8236a5-f283-4482-ac97-1bd6fab5f4b2-642d4e75.md) | `ActionType == "RegistryValueSet"` |
| [Cloud Hopper](../content/github-only-cloud-hopper-8c54c0f3-fbd4-426b-8f58-363efbdc09fa-9b001260.md) | `ProcessCommandLine has ".vbs /shell"` |
| [Crashing Applications](../content/github-only-crashing-applications-53b250f6-c684-4932-aca9-a06045a962d6-7eb5f0ac.md) |  |
| [Create account](../content/github-only-create-account-ae177dc6-a3ba-474d-87a9-28ff7efb7b21-15687752.md) | `InitiatingProcessFileName == "net.exe"`<br>`ProcessCommandLine !contains "/add"`<br>`ProcessCommandLine !contains "/domain"` |
| [Create new user with known DEV-0270 username and password](../content/github-only-create-new-user-with-known-dev-0270-username-and-password-f2e7c61a-6e29-4ddf-ac2e-97eb7b37d621-2d31c2c7.md) |  |
| [Critical user management operations followed by disabling of System Restore from admin account](../content/github-only-critical-user-management-operations-followed-by-disabling-of-system-restore-from-admin-accou-dcc15282-2bcb-496e-84db-3c90d0dc0a0c-dedc200e.md) | `InitiatingProcessFileName == "rundll32.exe"`<br>`ProcessCommandLine has "Change"`<br>`ProcessCommandLine has "SystemRestore"`<br>`ProcessCommandLine has "disable"` |
| [DLLHost.exe WMIC domain discovery](../content/github-only-dllhost.exe-wmic-domain-discovery-dc612ff9-88ac-4968-97c1-6789cd48c5d8-a0ca5c33.md) | `InitiatingProcessCommandLine == "dllhost.exe"`<br>`InitiatingProcessFileName == "dllhost.exe"`<br>`ProcessCommandLine has "wmic computersystem get domain"` |
| [DLLHost.exe file creation via PowerShell](../content/github-only-dllhost.exe-file-creation-via-powershell-361aa11c-c7ad-4ef0-99fd-2ef52ddd2ba6-28f19422.md) | `InitiatingProcessFileName == "powershell.exe"` |
| [DarkSide](../content/github-only-darkside-046d30fc-02b5-4b5f-a244-9c0da92baa5e-df54a8d8.md) |  |
| [Deletion of data on multiple drives using cipher exe](../content/github-only-deletion-of-data-on-multiple-drives-using-cipher-exe-65d15781-c7bf-447e-8c33-a2a94e727bf4-28532750.md) | `ProcessCommandLine has "/w"` |
| [Detect Encoded Powershell](../content/github-only-detect-encoded-powershell-f58a7f64-acd3-4cf6-ab6d-be76130cf251-22e3fe7a.md) |  |
| [Disable Controlled Folders](../content/github-only-disable-controlled-folders-176cd213-94d7-4984-9b3b-b787ed8a1c55-4366eb19.md) | `InitiatingProcessFileName == "cmd.exe"` |
| [Disabling Services via Registry](../content/github-only-disabling-services-via-registry-3c6038db-c915-42f3-b20e-22ac7ebb1182-fba16639.md) |  |
| [Discovering potentially tampered devices [Nobelium]](../content/github-only-discovering-potentially-tampered-devices-[nobelium]-ba850be4-2f02-40fb-834d-d0a9ac0672d3-378fbd79.md) |  |
| [Discovery for highly-privileged accounts](../content/github-only-discovery-for-highly-privileged-accounts-d3123681-8eed-4a6d-b0c0-05d0075e3e69-4520e089.md) |  |
| [Dopplepaymer In-Memory Malware Implant](../content/github-only-dopplepaymer-in-memory-malware-implant-c7927ab6-63c8-41bc-a5d7-fc15826e2b57-66cd1527.md) | `ProcessCommandLine contains "}} -p"`<br>`ProcessCommandLine startswith "-q -s {{"` |
| [Dragon Fly](../content/github-only-dragon-fly-0132d53e-8457-4ed3-b9be-e3ef5ea7d273-c2198cf3.md) |  |
| [Electron-CVE-2018-1000006](../content/github-only-electron-cve-2018-1000006-2953f075-035c-4803-9ea2-a9b0771ffc3d-1e8e8e25.md) | `InitiatingProcessFileName in "chrome.exe,iexplore.exe,runtimebroker.exe"`<br>`ProcessCommandLine has "--gpu-launcher"` |
| [Elise backdoor](../content/github-only-elise-backdoor-2a044f6d-a670-4977-9c7b-da556aa6c8d0-afbfaf05.md) |  |
| [Email data exfiltration via PowerShell](../content/github-only-email-data-exfiltration-via-powershell-1115e499-45a0-470c-b0ec-e2f204831341-1048dcae.md) |  |
| [EmojiHunt](../content/github-only-emojihunt-3e246f82-6a80-4cd3-8d4c-8afa2b7451d2-de1dd4f4.md) |  |
| [Enumeration of users & groups for lateral movement](../content/github-only-enumeration-of-users-&-groups-for-lateral-movement-dde6f931-559e-4e21-9409-6286de59771e-844cbb61.md) | `ProcessCommandLine !contains "/add"`<br>`ProcessCommandLine !contains "\\"`<br>`ProcessCommandLine contains "/do"`<br>`ProcessCommandLine contains "/domain"`<br>`ProcessCommandLine contains "group"`<br>`ProcessCommandLine contains "user"` |
| [Equation Group C2 Communication](../content/github-only-equation-group-c2-communication-4f0fdeab-1d34-4c1e-9121-8ac800988de8-9c6a60fc.md) | `ProcessCommandLine endswith ",dll_u"`<br>`ProcessCommandLine has "-export dll_u"` |
| [Excel Macro Execution](../content/github-only-excel-macro-execution-fa2c1c3a-18f8-4c83-8501-ea110873f99f-9835a497.md) | `InitiatingProcessFileName == "excel.exe"` |
| [Excel launching anomalous processes](../content/github-only-excel-launching-anomalous-processes-f387a52b-a1c3-43dc-b4cf-e6cbf895a3da-643b9b5f.md) | `InitiatingProcessFileName in "excel.exe,regsvr32.exe"`<br>`InitiatingProcessParentFileName has "excel.exe"` |
| [ExecuteBase64DecodedPayload](../content/github-only-executebase64decodedpayload-0c068643-049c-4c10-8771-ef3865627aa2-70736120.md) | `ProcessCommandLine contains ".b64decode("`<br>`ProcessCommandLine contains ".decode("`<br>`ProcessCommandLine contains ".decode64("`<br>`ProcessCommandLine contains "base64 --decode"` |
| [HostExportingMailboxAndRemovingExport[Solarigate]](../content/github-only-hostexportingmailboxandremovingexport[solarigate]-1a6f998a-b9a4-4030-bd58-6606d66608f9-3cb8218b.md) | `ProcessCommandLine contains "New-MailboxExportRequest"`<br>`ProcessCommandLine contains "Remove-MailboxExportRequest"` |
| [Hunt for RMM tool execution following Teams messages](../content/github-only-hunt-for-rmm-tool-execution-following-teams-messages-a2ad014d-0a3a-45eb-ad58-b20532b86015-2774ed0b.md) |  |
| [Hurricane Panda activity](../content/github-only-hurricane-panda-activity-c8a459ae-cb3e-46c0-82b1-670649dd3e7a-f24f7fba.md) | `ProcessCommandLine endswith "localgroup administrators admin /add"` |
| [Identify unusual identity additions related to EUROPIUM](../content/github-only-identify-unusual-identity-additions-related-to-europium-5daf2787-98b1-4c38-8487-107076a97930-10a904d6.md) | `ProcessCommandLine has "HealthMailbox55x2yq"`<br>`ProcessCommandLine has_any "New-Mailbox"` |
| [Imminent Ransomware](../content/github-only-imminent-ransomware-26534fba-d2bf-449a-af40-c287c2874668-d6835d69.md) |  |
| [Inhibit recovery by disabling tools and functionality](../content/github-only-inhibit-recovery-by-disabling-tools-and-functionality-8490deec-067e-49d5-a617-a8f8b9ebd8bd-4f71e260.md) | `ProcessCommandLine has "REG_DWORD /d \"`<br>`ProcessCommandLine has_all "reg"` |
| [Judgement Panda exfil activity](../content/github-only-judgement-panda-exfil-activity-ae8a5c5d-4cfb-4a59-9adb-eb6c6c219620-ec57df47.md) |  |
| [LaZagne Credential Theft](../content/github-only-lazagne-credential-theft-f699a3e0-598e-4177-a110-c53c1bfeb897-f3af78fe.md) |  |
| [LemonDuck-competition-killer](../content/github-only-lemonduck-competition-killer-9f6b9f77-0183-4d5b-89a3-761d308cbfad-ff475186.md) |  |
| [LemonDuck-component-download-structure](../content/github-only-lemonduck-component-download-structure-036bf8d8-954c-467a-8573-76f0fce614ff-3cbc2e53.md) | `InitiatingProcessFileName == "cmd.exe"` |
| [LemonDuck-component-names](../content/github-only-lemonduck-component-names-bcb5f147-863a-4972-aec9-48f67cc24727-80a0561c.md) | `InitiatingProcessFileName == "cmd.exe"` |
| [LemonDuck-defender-exclusions](../content/github-only-lemonduck-defender-exclusions-a67288b7-a5e2-4cb8-b792-604f7485bfb1-69af1b16.md) | `InitiatingProcessCommandLine has_all "Set-MpPreference"` |
| [Linux-DynoRoot-CVE-2018-1111](../content/github-only-linux-dynoroot-cve-2018-1111-445a1251-b7ad-44db-8b86-51d79b34e726-01ef0666.md) | `InitiatingProcessCommandLine contains "-dhclient"`<br>`InitiatingProcessCommandLine contains "/etc/NetworkManager/dispatcher.d/"` |
| [MITRE - Suspicious Events](../content/github-only-mitre-suspicious-events-132beb12-7146-45a5-9132-c82feee53b71-54da484f.md) |  |
| [MacOceanLotusBackdoor](../content/github-only-macoceanlotusbackdoor-02b7dd9d-397a-4726-9761-1130b663f8cf-632793fa.md) |  |
| [MacOceanLotusDropper](../content/github-only-macoceanlotusdropper-1b7f5ba1-6712-4d74-ab88-182932b6af0d-6c1d88fc.md) | `ProcessCommandLine contains "theme0"` |
| [Make FolderPath Vogon Poetry](../content/github-only-make-folderpath-vogon-poetry-3dbe65c4-c2ba-4139-9d7e-bf551d50d600-0b5969aa.md) |  |
| [Malware_In_recyclebin](../content/github-only-malware-in-recyclebin-5fa993a8-b9cd-419b-b67a-b783bf7dadbb-dbdf6f0b.md) | `ProcessCommandLine contains ":\\recycler"` |
| [Masquerading system executable](../content/github-only-masquerading-system-executable-e1528e63-165f-4810-b2eb-24a181a3011e-fb9138ba.md) |  |
| [Mass account password change](../content/github-only-mass-account-password-change-4d8285d1-deac-4eb6-8cdf-267ed37ef39e-a1ea37c9.md) |  |
| [Modifying the registry to add a ransom message notification](../content/github-only-modifying-the-registry-to-add-a-ransom-message-notification-acd4112f-5271-4680-ab2a-f07952d71888-52476027.md) |  |
| [NTDS theft](../content/github-only-ntds-theft-2a03d94e-991b-44f7-a2b3-e12ce6fd6c57-25792428.md) | `ProcessCommandLine has_any "temp"` |
| [PSExec Attrib commands](../content/github-only-psexec-attrib-commands-28f56c18-a66e-4c51-94f6-3c8902cb58af-f76ba752.md) | `InitiatingProcessCommandLine has ".bat"`<br>`InitiatingProcessParentFileName endswith "PSEXESVC.exe"` |
| [Password Protected Archive Creation](../content/github-only-password-protected-archive-creation-8ec6abaa-de36-4510-86c2-1a1aeeb004ab-6c569e72.md) |  |
| [Possible Ransomware Related Destruction Activity](../content/github-only-possible-ransomware-related-destruction-activity-d1b322ed-87bf-491a-9bfe-2f19d84359ed-3a95a305.md) | `ProcessCommandLine contains "/grant Everyone:F"`<br>`ProcessCommandLine contains "/w"`<br>`ProcessCommandLine has "/all"`<br>`ProcessCommandLine has "/change"`<br>`ProcessCommandLine has "/d"`<br>`ProcessCommandLine has "/disable"`<br>`ProcessCommandLine has "/quiet"`<br>`ProcessCommandLine has "delete shadows"`<br>`ProcessCommandLine has "deletejournal"`<br>`ProcessCommandLine has "shadowcopy delete"`<br>`ProcessCommandLine has "usn"` |
| [Possible Teams phishing activity](../content/github-only-possible-teams-phishing-activity-ca7f7287-d688-4256-ae46-e68ad2f657c8-8b27fa17.md) |  |
| [Possible command injection attempts against Azure Integration Runtimes](../content/github-only-possible-command-injection-attempts-against-azure-integration-runtimes-2d1a3e86-f1a0-49d0-b88a-55789e1d6660-cb9d3e64.md) |  |
| [PotentialMicrosoftDefenderTampering[Solarigate]](../content/github-only-potentialmicrosoftdefendertampering[solarigate]-3f16e2c2-c0ba-4286-be9a-f22d001d2de7-1bfa7717.md) | `InitiatingProcessCommandLine has "$true"`<br>`InitiatingProcessCommandLine has "/IM"`<br>`InitiatingProcessCommandLine has "/d 1"`<br>`InitiatingProcessCommandLine has "Set-MpPreference"`<br>`InitiatingProcessCommandLine has "config"`<br>`InitiatingProcessParentFileName != "cscript.exe"` |
| [PowerShell adding exclusion path for Microsoft Defender of ProgramData](../content/github-only-powershell-adding-exclusion-path-for-microsoft-defender-of-programdata-bd6e909c-dfb1-4f8f-a94a-14d417bbe87b-fd59d62c.md) |  |
| [PowerShell downloads](../content/github-only-powershell-downloads-c34d1d0e-1cf4-45d0-b628-a2cfde329182-85979262.md) | `ProcessCommandLine has "DownloadFile"`<br>`ProcessCommandLine has "IEX"`<br>`ProcessCommandLine has "Invoke-Shellcode"`<br>`ProcessCommandLine has "Invoke-WebRequest"`<br>`ProcessCommandLine has "Net.WebClient"`<br>`ProcessCommandLine has "Start-BitsTransfer"`<br>`ProcessCommandLine has "http"`<br>`ProcessCommandLine has "mpcmdrun.exe"` |
| [Qakbot discovery activies](../content/github-only-qakbot-discovery-activies-4c290208-c36d-4e57-8d6d-f7e790dc0d3f-308cfdf3.md) | `InitiatingProcessCommandLine endswith "127.0.0.1"`<br>`InitiatingProcessCommandLine has "-a"`<br>`InitiatingProcessCommandLine has "-nao"`<br>`InitiatingProcessCommandLine has "-t"`<br>`InitiatingProcessCommandLine has "/all"`<br>`InitiatingProcessFileName in "explorer.exe,mobsync.exe"` |
| [Qakbot reconnaissance activities](../content/github-only-qakbot-reconnaissance-activities-2faad0ef-63f4-40aa-98e8-b713d9a8b3f7-49785d74.md) | `ProcessCommandLine has_any "whoami /all"` |
| [Ransomware hits healthcare - Alternate Data Streams use](../content/github-only-ransomware-hits-healthcare-alternate-data-streams-use-90985951-5998-45d3-831f-8fd3c66ac9f9-afe8f059.md) | `ProcessCommandLine has "-p"`<br>`ProcessCommandLine startswith "-q -s"` |
| [Ransomware hits healthcare - Cipher.exe tool deleting data](../content/github-only-ransomware-hits-healthcare-cipher.exe-tool-deleting-data-afef7d05-0618-4bd7-9fbc-2e94ee764245-e7b55f90.md) | `ProcessCommandLine has "/w"` |
| [Ransomware hits healthcare - Clearing of system logs](../content/github-only-ransomware-hits-healthcare-clearing-of-system-logs-24216c89-0e83-4b53-8eb7-3349e52c3703-e10b9cfd.md) | `ProcessCommandLine has "deletejournal"`<br>`ProcessCommandLine has "usn"` |
| [Ransomware hits healthcare - Robbinhood activity](../content/github-only-ransomware-hits-healthcare-robbinhood-activity-61ca48de-5973-4f9d-8f9c-e24776b6ba45-64c62cf3.md) | `InitiatingProcessFileName == "winlogon.exe"` |
| [Ransomware hits healthcare - Turning off System Restore](../content/github-only-ransomware-hits-healthcare-turning-off-system-restore-c6387bdd-c0ee-4b88-bbc2-3897586ecdda-4825f973.md) | `InitiatingProcessFileName == "rundll32.exe"`<br>`ProcessCommandLine has "Change"`<br>`ProcessCommandLine has "SystemRestore"`<br>`ProcessCommandLine has "disable"` |
| [Rare firewall rule changes using netsh](../content/github-only-rare-firewall-rule-changes-using-netsh-3dc5dc8b-160b-407e-9925-24a91e3599df-309055ae.md) | `InitiatingProcessCommandLine has_all "advfirewall"`<br>`InitiatingProcessFileName == "netsh.exe"` |
| [Rare-process-as-a-service](../content/github-only-rare-process-as-a-service-a60ac80f-dce6-43ec-b102-9ae8c094d5dc-8648e4a1.md) |  |
| [RedMenshen-BPFDoor-backdoor](../content/github-only-redmenshen-bpfdoor-backdoor-bfb8eaed-941c-4866-a2cc-d5d4465bfc2a-737c8d3e.md) | `InitiatingProcessCommandLine has "/dev/shm/kdmtmpflush"` |
| [Remote Management and Monitoring tool - AeroAdmin - Create Process](../content/github-only-remote-management-and-monitoring-tool-aeroadmin-create-process-f71acfc6-769e-484e-9918-4fe1b50e51c2-d6c6083c.md) | `ProcessVersionInfoCompanyName has_any "AeroAdmin"`<br>`ProcessVersionInfoProductName has_any "AeroAdmin"` |
| [Remote Management and Monitoring tool - Ammyy - Create Process](../content/github-only-remote-management-and-monitoring-tool-ammyy-create-process-60b5405c-81b6-46b4-91ef-d668e06e727e-50a36273.md) | `ProcessVersionInfoCompanyName has "Ammyy"`<br>`ProcessVersionInfoProductName has "Ammyy Admin"` |
| [Remote Management and Monitoring tool - AnyDesk - Create Process](../content/github-only-remote-management-and-monitoring-tool-anydesk-create-process-e9c26766-0fe4-49b6-ae27-c41c41aae094-cc6c7687.md) | `ProcessVersionInfoCompanyName has_any "anydesk software"`<br>`ProcessVersionInfoProductName has "anydesk"` |
| [Remote Management and Monitoring tool - AnyViewer - Create Process](../content/github-only-remote-management-and-monitoring-tool-anyviewer-create-process-e8b80bd6-79ce-4562-aac0-d3204089675a-7224b5f3.md) | `ProcessVersionInfoCompanyName has "AOMEI"`<br>`ProcessVersionInfoProductName has "AnyViewer"` |
| [Remote Management and Monitoring tool - Atera - Create Process](../content/github-only-remote-management-and-monitoring-tool-atera-create-process-532c895a-75b9-4c9f-969c-30bb3cfb6ac7-77b5a168.md) | `ProcessVersionInfoCompanyName has "Atera Networks"` |
| [Remote Management and Monitoring tool - AweSun - Create Process](../content/github-only-remote-management-and-monitoring-tool-awesun-create-process-007fcd0d-38c8-44a9-be56-827c4d57b150-0fdac034.md) | `ProcessVersionInfoCompanyName has "AweRay"`<br>`ProcessVersionInfoProductName has "AweSun"` |
| [Remote Management and Monitoring tool - BarracudaRMM - Create Process](../content/github-only-remote-management-and-monitoring-tool-barracudarmm-create-process-1d86c50f-6a57-447a-b340-583e8099c7b3-9a81902c.md) | `ProcessVersionInfoCompanyName has_any "Barracuda MSP"` |
| [Remote Management and Monitoring tool - BeyondTrust - Create Process](../content/github-only-remote-management-and-monitoring-tool-beyondtrust-create-process-ed311c3c-8c3c-440c-b1a4-2b613e0414df-5cee35d6.md) | `ProcessVersionInfoCompanyName has_any "BeyondTrust"` |
| [Remote Management and Monitoring tool - ChromeRDP - Create Process](../content/github-only-remote-management-and-monitoring-tool-chromerdp-create-process-c218f38e-0004-4800-9312-88ebf3e6414a-af3e4fcd.md) | `ProcessVersionInfoCompanyName has "Google"`<br>`ProcessVersionInfoProductName has "Chrome Remote Desktop"` |
| [Remote Management and Monitoring tool - ConnectWise - Create Process](../content/github-only-remote-management-and-monitoring-tool-connectwise-create-process-83f7b313-b955-4988-b524-b2da55c67b43-216e2f60.md) | `ProcessVersionInfoCompanyName has_any "ConnectWise"` |
| [Remote Management and Monitoring tool - DameWare - Create Process](../content/github-only-remote-management-and-monitoring-tool-dameware-create-process-b4b09d6f-bd13-489d-9ccb-2dbc772e7c56-89a39cb2.md) | `ProcessVersionInfoCompanyName has_any "DameWare"`<br>`ProcessVersionInfoFileDescription has "DameWare"`<br>`ProcessVersionInfoProductName has "DameWare"` |
| [Remote Management and Monitoring tool - DesktopNow - Create Process](../content/github-only-remote-management-and-monitoring-tool-desktopnow-create-process-5c854b68-79c8-4bd7-abe4-7c670b02c938-de52ffb6.md) | `ProcessVersionInfoCompanyName has "NCH Software"`<br>`ProcessVersionInfoProductName has "DesktopNow"` |
| [Remote Management and Monitoring tool - DistantDesktop - Create Process](../content/github-only-remote-management-and-monitoring-tool-distantdesktop-create-process-cbc0887e-d1df-4a33-bef6-4794539d8ecb-bbee5a38.md) | `ProcessVersionInfoCompanyName has "Distant Software"`<br>`ProcessVersionInfoProductName has "Distant Desktop"` |
| [Remote Management and Monitoring tool - FleetDeck - Create Process](../content/github-only-remote-management-and-monitoring-tool-fleetdeck-create-process-6783cf8f-00f9-4784-b98d-c53ecd697946-08146460.md) | `ProcessVersionInfoCompanyName has "FleetDeck"`<br>`ProcessVersionInfoProductName has "FleetDeck"` |
| [Remote Management and Monitoring tool - GetScreen - Create Process](../content/github-only-remote-management-and-monitoring-tool-getscreen-create-process-c231063d-dff3-478f-8c5c-95417a111333-3b0faf46.md) | `ProcessVersionInfoCompanyName has "getscreen.me"`<br>`ProcessVersionInfoProductName has "getscreen.me"` |
| [Remote Management and Monitoring tool - ISLOnline - Create Process](../content/github-only-remote-management-and-monitoring-tool-islonline-create-process-dbcc7dcc-fa1e-46fa-84ee-06701c7094b8-df53f0f7.md) | `ProcessVersionInfoCompanyName has_any "Xlab"`<br>`ProcessVersionInfoProductName has_any "ISL Light"` |
| [Remote Management and Monitoring tool - IperiusRemote - Create Process](../content/github-only-remote-management-and-monitoring-tool-iperiusremote-create-process-62e701c0-0c0d-4f8c-b6f6-f7428b9b255a-32391794.md) | `ProcessVersionInfoCompanyName has "Enter Srl"`<br>`ProcessVersionInfoProductName has "Iperius Remote"` |
| [Remote Management and Monitoring tool - Level - Create Process](../content/github-only-remote-management-and-monitoring-tool-level-create-process-42ee6265-ed2d-42b6-9c69-095092dce2e3-a5577920.md) |  |
| [Remote Management and Monitoring tool - LiteManager - Create Process](../content/github-only-remote-management-and-monitoring-tool-litemanager-create-process-02481117-1b9e-4afa-8b88-b3b7e9089c91-10d36c80.md) | `ProcessVersionInfoProductName has_any "LiteManager"` |
| [Remote Management and Monitoring tool - LogMeIn - Create Process](../content/github-only-remote-management-and-monitoring-tool-logmein-create-process-4dae9fe6-6f66-421f-bdbf-979bed59b7c0-fd6d2343.md) | `ProcessVersionInfoCompanyName has "LogMeIn"`<br>`ProcessVersionInfoProductName has_any "LogMeIn"` |
| [Remote Management and Monitoring tool - MSP360_CloudBerry - Create Process](../content/github-only-remote-management-and-monitoring-tool-msp360-cloudberry-create-process-2ed71614-0c21-4a41-962a-386234d5d000-3cbb3db1.md) | `ProcessVersionInfoCompanyName has_any "CloudBerry"`<br>`ProcessVersionInfoProductName has_any "RMM"` |
| [Remote Management and Monitoring tool - MeshCentral - Create Process](../content/github-only-remote-management-and-monitoring-tool-meshcentral-create-process-7306e156-49a7-4ff6-9d8f-d6e6d531e426-f4abe69a.md) | `ProcessVersionInfoProductName has "meshcentral"` |
| [Remote Management and Monitoring tool - NAble - Create Process](../content/github-only-remote-management-and-monitoring-tool-nable-create-process-16adb026-28ae-4b2e-b1b9-bd53f337eb29-42d16aaa.md) | `ProcessVersionInfoCompanyName has_any "N-Able"` |
| [Remote Management and Monitoring tool - Naverisk - Create Process](../content/github-only-remote-management-and-monitoring-tool-naverisk-create-process-3063ab0b-a34c-42f2-bcdd-8c5974cc47fd-d20920f0.md) | `ProcessVersionInfoCompanyName has_any "naverisk"` |
| [Remote Management and Monitoring tool - NetSupport - Create Process](../content/github-only-remote-management-and-monitoring-tool-netsupport-create-process-54ce8c70-403e-4659-88f7-8bd63a10fdca-2b3371f5.md) | `ProcessVersionInfoCompanyName has "netsupport"` |
| [Remote Management and Monitoring tool - NinjaRMM - Create Process](../content/github-only-remote-management-and-monitoring-tool-ninjarmm-create-process-a121db5b-c51a-4258-b520-1212824ad24f-eb0623b8.md) | `ProcessVersionInfoCompanyName has_any "NinjaRMM"`<br>`ProcessVersionInfoProductName has "NinjaRMM"` |
| [Remote Management and Monitoring tool - OptiTune - Create Process](../content/github-only-remote-management-and-monitoring-tool-optitune-create-process-cd635304-7a01-40a1-8d95-d530cd3f51fe-088b12f9.md) | `ProcessVersionInfoCompanyName has "Bravura Software LLC"`<br>`ProcessVersionInfoProductName has "OptiTune"` |
| [Remote Management and Monitoring tool - PDQ - Create Process](../content/github-only-remote-management-and-monitoring-tool-pdq-create-process-262e8802-7dd0-4825-830f-3f0a034cc8b4-c81b4c52.md) | `ProcessVersionInfoProductName has "PDQConnectAgent"` |
| [Remote Management and Monitoring tool - Panorama9 - Create Process](../content/github-only-remote-management-and-monitoring-tool-panorama9-create-process-277a8a9d-8f33-43ea-8977-0de619772d01-98e0a394.md) | `ProcessVersionInfoCompanyName has "panorama9"`<br>`ProcessVersionInfoProductName has "panorama9"` |
| [Remote Management and Monitoring tool - PcVisit - Create Process](../content/github-only-remote-management-and-monitoring-tool-pcvisit-create-process-5472e953-c247-4e89-b849-3b16b839aeb5-81a185d7.md) | `ProcessVersionInfoCompanyName has "pcvisit software ag"`<br>`ProcessVersionInfoProductName has "pcvisit"` |
| [Remote Management and Monitoring tool - Pulseway - Create Process](../content/github-only-remote-management-and-monitoring-tool-pulseway-create-process-f6f5c4c8-d942-447b-aa61-9d6df846b17f-2d35d665.md) | `ProcessVersionInfoCompanyName has "MMSoft Design"`<br>`ProcessVersionInfoProductName has "Pulseway"` |
| [Remote Management and Monitoring tool - RPort - Create Process](../content/github-only-remote-management-and-monitoring-tool-rport-create-process-c9f414d3-beeb-4837-a5a1-cb5da313e37f-c945db67.md) | `ProcessVersionInfoCompanyName has "RealVNC"`<br>`ProcessVersionInfoProductName has "rport"` |
| [Remote Management and Monitoring tool - RealVNC - Create Process](../content/github-only-remote-management-and-monitoring-tool-realvnc-create-process-865f9d1e-a01a-46b9-a909-2f93fbab5331-b48bee2f.md) | `ProcessVersionInfoCompanyName has "realvnc"` |
| [Remote Management and Monitoring tool - RemoteDesktopPlus - Create Process](../content/github-only-remote-management-and-monitoring-tool-remotedesktopplus-create-process-6e98184a-6794-4c94-923b-d0ab052ca92e-aae7cec3.md) | `ProcessVersionInfoCompanyName has "www.donkz.nl"`<br>`ProcessVersionInfoOriginalFileName has "rdp.exe"`<br>`ProcessVersionInfoProductName has "Remote Desktop Plus"` |
| [Remote Management and Monitoring tool - RemotePC - Create Process](../content/github-only-remote-management-and-monitoring-tool-remotepc-create-process-9d0d3529-3e9d-4a37-9d77-edc30123f392-f6e7afa2.md) | `ProcessVersionInfoCompanyName has "idrive"`<br>`ProcessVersionInfoProductName has_any "remotepc"` |
| [Remote Management and Monitoring tool - RemoteUtilities - Create Process](../content/github-only-remote-management-and-monitoring-tool-remoteutilities-create-process-3d1b2b49-432a-4592-bb9c-ef4b260736bc-9037f211.md) | `ProcessVersionInfoCompanyName has "Remote Utilities"`<br>`ProcessVersionInfoProductName has "Remote Utilities"` |
| [Remote Management and Monitoring tool - RustDesk - Create Process](../content/github-only-remote-management-and-monitoring-tool-rustdesk-create-process-a06c66b9-35be-4b73-9b9a-4f8710c52c94-45b704c5.md) | `ProcessVersionInfoProductName has "rustdesk"` |
| [Remote Management and Monitoring tool - ScreenMeet - Create Process](../content/github-only-remote-management-and-monitoring-tool-screenmeet-create-process-ed216e3a-ff25-41da-821f-93be217af439-9b9a1088.md) | `ProcessVersionInfoCompanyName has "Projector Inc"`<br>`ProcessVersionInfoProductName has "ScreenMeet"` |
| [Remote Management and Monitoring tool - ServerEye - Create Process](../content/github-only-remote-management-and-monitoring-tool-servereye-create-process-620a171b-e35d-43cd-8544-b725421e3364-272baf30.md) | `ProcessVersionInfoCompanyName has "Krämer IT Solutions GmbH"`<br>`ProcessVersionInfoProductName has_any "ServerEye"` |
| [Remote Management and Monitoring tool - ShowMyPC - Create Process](../content/github-only-remote-management-and-monitoring-tool-showmypc-create-process-014b6036-6475-48f3-b859-0c47e48fb469-57fc4019.md) | `ProcessVersionInfoCompanyName has "ShowMyPC"`<br>`ProcessVersionInfoProductName has "ShowMyPC"` |
| [Remote Management and Monitoring tool - SimpleHelp - Create Process](../content/github-only-remote-management-and-monitoring-tool-simplehelp-create-process-76d5ccb5-d3e0-4081-bced-74adadc26958-93a4d670.md) | `ProcessVersionInfoCompanyName has "SimpleHelp"`<br>`ProcessVersionInfoProductName has "SimpleHelp"` |
| [Remote Management and Monitoring tool - Splashtop - Create Process](../content/github-only-remote-management-and-monitoring-tool-splashtop-create-process-19a50e60-549c-4708-a504-c25834157705-ce38a8f9.md) | `ProcessVersionInfoCompanyName has "Splashtop"`<br>`ProcessVersionInfoProductName has "Splashtop"` |
| [Remote Management and Monitoring tool - SupRemo - Create Process](../content/github-only-remote-management-and-monitoring-tool-supremo-create-process-81c97abb-353e-4643-8321-9e3b1b67fc58-c18c78bc.md) | `ProcessVersionInfoCompanyName has "NanoSystems"`<br>`ProcessVersionInfoProductName has "SupRemo"` |
| [Remote Management and Monitoring tool - SyncroMSP - Create Process](../content/github-only-remote-management-and-monitoring-tool-syncromsp-create-process-f9919f87-a7ba-4f47-a942-e30c46eb7a7d-32a739f7.md) | `ProcessVersionInfoCompanyName has "Servably, Inc."`<br>`ProcessVersionInfoProductName has "Syncro"` |
| [Remote Management and Monitoring tool - TacticalRMM - Create Process](../content/github-only-remote-management-and-monitoring-tool-tacticalrmm-create-process-e4b2b90d-bd72-45a0-93b0-b9a2a8bd17c8-0cdf8f90.md) | `ProcessVersionInfoCompanyName has_any "AmidaWare"`<br>`ProcessVersionInfoProductName has "Tactical RMM"` |
| [Remote Management and Monitoring tool - TeamViewer - Create Process](../content/github-only-remote-management-and-monitoring-tool-teamviewer-create-process-715e9eaf-cb93-4455-952f-744125677797-d5b870f6.md) | `ProcessVersionInfoCompanyName has "TeamViewer"`<br>`ProcessVersionInfoProductName has "TeamViewer"` |
| [Remote Management and Monitoring tool - TigerVNC - Create Process](../content/github-only-remote-management-and-monitoring-tool-tigervnc-create-process-e44636e5-dcfa-4ba2-802c-db858c61ffd4-1aaf024f.md) | `ProcessVersionInfoCompanyName has "TigerVNC"`<br>`ProcessVersionInfoProductName has "TigerVNC"` |
| [Remote Management and Monitoring tool - TightVNC - Create Process](../content/github-only-remote-management-and-monitoring-tool-tightvnc-create-process-0170143d-c5b9-49c2-ad03-be86564a7855-dd990512.md) | `ProcessVersionInfoCompanyName has "GlavSoft"`<br>`ProcessVersionInfoProductName has "TightVNC"` |
| [Remote Management and Monitoring tool - UltraViewer - Create Process](../content/github-only-remote-management-and-monitoring-tool-ultraviewer-create-process-ff759b20-a8c4-4a7d-85cd-3c335a676f09-33e12e0e.md) | `ProcessVersionInfoCompanyName has "DucFabulous"`<br>`ProcessVersionInfoProductName has "UltraViewer"` |
| [Remote Management and Monitoring tool - XMReality - Create Process](../content/github-only-remote-management-and-monitoring-tool-xmreality-create-process-bbb3a927-18e6-471a-a8cc-5d080dd2b108-9ac169a3.md) | `ProcessVersionInfoCompanyName has "XMReality"`<br>`ProcessVersionInfoProductName has "XMReality"` |
| [Remote Management and Monitoring tool - ZohoAssist - Create Process](../content/github-only-remote-management-and-monitoring-tool-zohoassist-create-process-4a4e44ca-5cfb-40f4-b1d9-03e00aa55f82-74fecf25.md) | `ProcessVersionInfoCompanyName has "Zoho"`<br>`ProcessVersionInfoProductName has "Zoho Assist"` |
| [Remote Management and Monitoring tool - mRemoteNG - Create Process](../content/github-only-remote-management-and-monitoring-tool-mremoteng-create-process-a2d8dde6-007d-4bea-964d-97bb81006849-cdee76b0.md) | `ProcessVersionInfoProductName has "mRemoteNG"` |
| [Remote Management and Monitoring tool - parsec.app - Create Process](../content/github-only-remote-management-and-monitoring-tool-parsec.app-create-process-c9634424-f700-45b6-a8ec-c2e3d3e2a82b-9e9020f7.md) | `ProcessVersionInfoCompanyName has "Parsec"`<br>`ProcessVersionInfoProductName has "Parsec"` |
| [Remote Management and Montioring tool - Action1 - Create Process](../content/github-only-remote-management-and-montioring-tool-action1-create-process-cab70ba2-e9e7-4f38-8b3c-0808fd4756a0-a7810838.md) | `ProcessVersionInfoCompanyName has "Action1"`<br>`ProcessVersionInfoProductName has "Action1"` |
| [Renamed Rclone Exfil](../content/github-only-renamed-rclone-exfil-2b2e8b89-ba54-48f9-a24f-b9ae16a7ef6d-1598b722.md) | `ProcessVersionInfoProductName has "rclone"` |
| [Shadow Copy Deletions](../content/github-only-shadow-copy-deletions-ff9a1c12-e448-55ff-a576-7f53caa32044-96f024d8.md) |  |
| [Spoolsv Spawning Rundll32](../content/github-only-spoolsv-spawning-rundll32-49fb12a4-f0e9-4f18-a468-9722717774c6-0db26f82.md) | `InitiatingProcessCommandLine endswith "rundll32.exe"`<br>`InitiatingProcessFileName == "rundll32.exe"`<br>`InitiatingProcessParentFileName has "spoolsv.exe"` |
| [Stolen Images Execution](../content/github-only-stolen-images-execution-0e959fe8-f086-4497-b538-60fb0b5d8e37-ee68131b.md) |  |
| [Stopping multiple processes using taskkill](../content/github-only-stopping-multiple-processes-using-taskkill-f8e4bee5-bc59-45f9-86e5-3b0a1bd1b572-e7f9e21a.md) |  |
| [Stopping processes using net stop](../content/github-only-stopping-processes-using-net-stop-70c0b10a-3596-4903-baf2-60b5d453bf8c-e1fdb682.md) | `ProcessCommandLine has "stop"` |
| [StrRAT-AV-Discovery](../content/github-only-strrat-av-discovery-7ea16edd-7acc-4817-a06d-0e845b4a7260-f55d594c.md) | `InitiatingProcessCommandLine has "roaming"`<br>`InitiatingProcessFileName in "java.exe,javaw.exe"`<br>`ProcessCommandLine has "path antivirusproduct get displayname"` |
| [StrRAT-Malware-Persistence](../content/github-only-strrat-malware-persistence-fa9ef60d-4025-490b-94bd-5bff2aa3b4a7-70d428bb.md) | `InitiatingProcessFileName in "java.exe,javaw.exe"` |
| [Suspicious Bitlocker Encryption](../content/github-only-suspicious-bitlocker-encryption-476c9326-c53d-495c-8a54-c304a43cb446-bfe8af16.md) | `ProcessCommandLine contains "1"`<br>`ProcessCommandLine has "EnableBDEWithNoTPM"`<br>`ProcessCommandLine has "true"` |
| [Suspicious JScript staging comment](../content/github-only-suspicious-jscript-staging-comment-8495c33d-0048-447f-b1e5-27fa5e7f7417-310a112f.md) | `ProcessCommandLine has "VMBlastSG"` |
| [Suspicious PowerShell curl flags](../content/github-only-suspicious-powershell-curl-flags-9cde2f21-35c9-452b-b149-ebbed3d0c7ae-d42c1e0e.md) |  |
| [Suspicious Tomcat Confluence Process Launch](../content/github-only-suspicious-tomcat-confluence-process-launch-500e4cf1-9c25-4dfa-88f1-a23d95407e35-164720e5.md) | `InitiatingProcessCommandLine has "confluence"` |
| [Suspicious process event creation from VMWare Horizon TomcatService](../content/github-only-suspicious-process-event-creation-from-vmware-horizon-tomcatservice-afa7c7b7-7d1f-4898-9daf-b35500ff8f2f-fb0bc3c7.md) | `InitiatingProcessFileName has "ws_TomcatService.exe"` |
| [SuspiciousEnumerationUsingAdfind[Nobelium]](../content/github-only-suspiciousenumerationusingadfind[nobelium]-9df6cf43-679c-4ffe-8da7-7b1174b17e5b-f139ed05.md) | `ProcessCommandLine matchesregex "(.*)>(.*)"` |
| [Turning off System Restore](../content/github-only-turning-off-system-restore-5de97d18-b12b-4acf-9c3e-c96a67e80312-a09a6a73.md) | `InitiatingProcessFileName == "rundll32.exe"`<br>`ProcessCommandLine has "Change"`<br>`ProcessCommandLine has "SystemRestore"`<br>`ProcessCommandLine has "disable"` |
| [Turning off services using sc exe](../content/github-only-turning-off-services-using-sc-exe-5c446a44-748e-48d3-9b13-fbd7dde5b164-ca85849a.md) | `ProcessCommandLine has "config"`<br>`ProcessCommandLine has "disabled"`<br>`ProcessCommandLine has "sc"` |
| [Use of MSBuild as LOLBin](../content/github-only-use-of-msbuild-as-lolbin-166c732a-a02e-4c7a-a441-cb74fe3c3f2d-b34f4050.md) | `InitiatingProcessFileName == "wmiprvse.exe"`<br>`ProcessCommandLine has "programdata"` |
| [VMWare-LPE-2022-22960](../content/github-only-vmware-lpe-2022-22960-1d468d49-ffea-4daf-ba6b-72525ec17b61-15888824.md) | `InitiatingProcessCommandLine has_any "/opt/vmware/certproxy/bing/certproxyService.sh"` |
| [WastedLocker Downloader](../content/github-only-wastedlocker-downloader-4a8dec0a-2cfc-40a6-af59-e6657c26d0c1-ff4249a8.md) | `InitiatingProcessFileName == "wscript.exe"` |
| [Webserver Executing Suspicious Applications](../content/github-only-webserver-executing-suspicious-applications-1a9dfc1d-6dd2-42e5-81ef-fb90f3d96239-bcc646c8.md) | `InitiatingProcessFileName in "httpd.exe,w3wp.exe"` |
| [Zip-Doc - Word Launching MSHTA](../content/github-only-zip-doc-word-launching-mshta-e9924adb-3f5b-4ef2-8672-89ae381226f9-304a3d04.md) | `InitiatingProcessFileName == "WINWORD.EXE"` |
| [alt-data-streams](../content/github-only-alt-data-streams-7d8692e0-e643-43cb-ac77-6efc5a6b7f4d-95ce681f.md) | `ProcessCommandLine startswith "-q -s"` |
| [anomalous-payload-delivered-from-iso-file](../content/github-only-anomalous-payload-delivered-from-iso-file-3539f855-611c-4787-b8a9-e3437f138805-3eb29c28.md) |  |
| [app-armor-stopped](../content/github-only-app-armor-stopped-a188fa21-dd3a-4cf9-910b-1384711f7dce-d7b5a08f.md) | `InitiatingProcessCommandLine has "/bin/bash /tmp/"`<br>`ProcessCommandLine has "service apparmor stop"` |
| [apt sofacy](../content/github-only-apt-sofacy-36a6028d-f977-455f-be11-669e993a25d6-cc5ef74d.md) |  |
| [apt sofacy zebrocy](../content/github-only-apt-sofacy-zebrocy-92f02b0b-cd8e-4d49-957c-5ad0ee86da65-f6430eae.md) | `ProcessCommandLine endswith "cmd.exe /c SYSTEMINFO & TASKLIST"` |
| [apt ta17 293a ps](../content/github-only-apt-ta17-293a-ps-6ee810f8-aeca-45c7-81d8-5646ed558961-3136bb9c.md) | `ProcessCommandLine == "ps.exe -accepteula"` |
| [apt tropictrooper](../content/github-only-apt-tropictrooper-f035c5e9-af5f-4ba7-8242-03faf3e096cf-872d7766.md) | `ProcessCommandLine contains "abCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCc"` |
| [apt unidentified nov 18](../content/github-only-apt-unidentified-nov-18-04990281-436c-4dff-aff9-bcd4417d0937-b8ce05ab.md) | `ProcessCommandLine endswith "cyzfc.dat, PointFunctionCall"` |
| [check-for-shadowhammer-activity-implant](../content/github-only-check-for-shadowhammer-activity-implant-fb6f89ae-4af3-4c37-8f12-d719e882e8a5-da57d533.md) |  |
| [clear-system-logs](../content/github-only-clear-system-logs-5aa2b168-ab4f-44ab-8668-7845c7defcb1-86c8d25b.md) | `ProcessCommandLine has "deletejournal"`<br>`ProcessCommandLine has "usn"` |
| [cobalt-strike-invoked-w-wmi](../content/github-only-cobalt-strike-invoked-w-wmi-a0063a56-668f-4661-a00e-5ea82cd2ed4a-093d11a2.md) | `InitiatingProcessFileName == "wmiprvse.exe"`<br>`ProcessCommandLine !has "Windows\\CCM\\"`<br>`ProcessCommandLine contains "frombase64"`<br>`ProcessCommandLine matchesregex "[A-Za-z0-9+/]{50,}[=]{0,2}"` |
| [confluence-weblogic-targeted](../content/github-only-confluence-weblogic-targeted-8b8be25f-1bc0-4d57-81a7-76ef97f1d64f-6b0dcc76.md) | `InitiatingProcessCommandLine contains "//confluence"`<br>`InitiatingProcessFileName == "beasvc.exe"`<br>`InitiatingProcessParentFileName == "beasvc.exe"`<br>`ProcessCommandLine !contains "ApplicationNo"`<br>`ProcessCommandLine !contains "Cosmos"`<br>`ProcessCommandLine !contains "CustomerGroup"`<br>`ProcessCommandLine !contains "Unrestricted"`<br>`ProcessCommandLine !startswith "POWERSHELL.EXE  -C \"`<br>`ProcessCommandLine contains "$"`<br>`ProcessCommandLine contains "-e"`<br>`ProcessCommandLine contains "-split"`<br>`ProcessCommandLine contains ">"`<br>`ProcessCommandLine contains "@echo"`<br>`ProcessCommandLine contains "encodedcommand"`<br>`ProcessCommandLine contains "wget"` |
| [cve-2019-0808-set-scheduled-task](../content/github-only-cve-2019-0808-set-scheduled-task-80cb5ddb-baf2-4eb2-9751-8f77c072eb4d-0240f385.md) | `ProcessCommandLine contains "ecosetup"`<br>`ProcessCommandLine contains "highest"`<br>`ProcessCommandLine contains "spsextserv.exe"` |
| [cypherpunk-exclusive-commands](../content/github-only-cypherpunk-exclusive-commands-2affa440-24b5-48b2-a377-d5968a499658-1db07105.md) | `InitiatingProcessParentFileName startswith "psexe"`<br>`ProcessCommandLine has "Dvr /go"` |
| [cypherpunk-remote-exec-w-psexesvc](../content/github-only-cypherpunk-remote-exec-w-psexesvc-6941f6b3-9e08-4f45-ac26-fe4a23d4d613-88e2a42b.md) | `InitiatingProcessCommandLine has ".bat"`<br>`InitiatingProcessParentFileName startswith "psexe"`<br>`ProcessCommandLine has "DisableIOAVProtection"` |
| [deleting-data-w-cipher-tool](../content/github-only-deleting-data-w-cipher-tool-ccf00363-6636-4748-9df5-a22f6cb977bd-1bedad11.md) | `ProcessCommandLine has "/w"` |
| [detect-anomalous-process-trees](../content/github-only-detect-anomalous-process-trees-a3bbacd9-7e8a-4dbc-a168-d08740f9904e-27eb50c7.md) |  |
| [detect-cve-2019-0863-AngryPolarBearBug2-exploit](../content/github-only-detect-cve-2019-0863-angrypolarbearbug2-exploit-8cc1b312-46c6-4f41-bc66-f8a12fac7e67-8d64f829.md) | `ProcessCommandLine contains "/run"`<br>`ProcessCommandLine contains "Windows Error Reporting"` |
| [detect-cve-2019-0973-installerbypass-exploit](../content/github-only-detect-cve-2019-0973-installerbypass-exploit-9c721e08-0a1b-4baf-b3ea-262dc1831faa-fc7fa9dc.md) | `ProcessCommandLine contains "/fa"`<br>`ProcessCommandLine contains ":\\windows\\installer"` |
| [detect-cve-2019-1129-byebear-exploit](../content/github-only-detect-cve-2019-1129-byebear-exploit-e9ff9991-7e5e-4bd4-8dea-e38db7e0027e-cd061490.md) | `ProcessCommandLine contains "del"`<br>`ProcessCommandLine contains "rmdir"` |
| [detect-cyzfc-activity (2)](../content/github-only-detect-cyzfc-activity-2-cbfd03f0-34c7-4e03-af37-50eae2892b38-5e555132.md) | `ProcessCommandLine contains "-noni -ep bypass $zk="` |
| [detect-cyzfc-activity (3)](../content/github-only-detect-cyzfc-activity-3-5c9c8f5c-01cf-4670-9beb-ee90e0a4ec58-659ab825.md) | `ProcessCommandLine contains "https://www.jmj.com/personal/nauerthn_state_gov"` |
| [detect-doublepulsar-execution](../content/github-only-detect-doublepulsar-execution-10a17179-d143-476d-80cd-c5a6cca66d59-94331698.md) | `ProcessCommandLine contains "payload"`<br>`ProcessCommandLine contains "targetip"`<br>`ProcessCommandLine contains "targetport"`<br>`ProcessCommandLine contains "verifybackdoor"` |
| [detect-exploitation-of-cve-2018-8653](../content/github-only-detect-exploitation-of-cve-2018-8653-1f541cc3-2c46-4f2a-9b4b-e082f25ec369-55a4893d.md) | `InitiatingProcessCommandLine contains "WinHttpAutoProxySvc"`<br>`InitiatingProcessFileName == "svchost.exe"` |
| [detect-impacket-atexec](../content/github-only-detect-impacket-atexec-75e3a1b2-bd6d-4e79-8c74-85a3bc0b0617-a33eaf14.md) |  |
| [detect-impacket-dcomexec](../content/github-only-detect-impacket-dcomexec-3069ee4c-68a2-4512-9048-4751bc0fbac2-d07da8d4.md) |  |
| [detect-impacket-psexec-module](../content/github-only-detect-impacket-psexec-module-6e6e6486-1bfc-4de0-bcbe-1ed88dfee2a1-ba6e359d.md) |  |
| [detect-impacket-wmiexec](../content/github-only-detect-impacket-wmiexec-e5c65f1f-2bf8-4b42-af8b-1f6adfeda0cc-f0a94abb.md) |  |
| [detect-impacket-wmiexec](../content/github-only-detect-impacket-wmiexec-e5c65f1f-2bf8-4b42-af8b-1f6adfeda0cc-32647bb7.md) |  |
| [detect-impacket-wmiexec](../content/github-only-detect-impacket-wmiexec-e5c65f1f-2bf8-4b42-af8b-1f6adfeda0cc-afdcfc01.md) |  |
| [detect-mailsniper](../content/github-only-detect-mailsniper-726085be-fa36-4b0f-991a-b5bc8fe53d87-3a39373b.md) |  |
| [detect-malicious-rar-extraction](../content/github-only-detect-malicious-rar-extraction-dac6bcd8-35c9-4937-88e8-3b1c00dcebe2-a606a2c1.md) |  |
| [detect-malicious-use-of-msiexec](../content/github-only-detect-malicious-use-of-msiexec-7a5597de-7e99-470d-944f-acb163b9cb14-83379a5e.md) | `ProcessCommandLine has "http"`<br>`ProcessCommandLine has "return"` |
| [detect-malicious-use-of-msiexec-mimikatz](../content/github-only-detect-malicious-use-of-msiexec-mimikatz-dc75c3e4-ed46-4183-b1c1-c075c2a4a6d5-92db5cc9.md) | `InitiatingProcessFileName == "msiexec.exe"`<br>`ProcessCommandLine contains "privilege::"`<br>`ProcessCommandLine contains "token::"`<br>`ProcessCommandLine has "sekurlsa"` |
| [detect-malicious-use-of-msiexec-powershell](../content/github-only-detect-malicious-use-of-msiexec-powershell-1189dc7d-6d2a-4aa9-ad5f-bebed51474d9-a77a263b.md) | `ProcessCommandLine contains "%temp%"` |
| [detect-nbtscan-activity](../content/github-only-detect-nbtscan-activity-28ebbb87-535b-4ba0-80f4-6fbf80b7c55a-2d50bb55.md) |  |
| [detect-office-applications-spawning-msdt-CVE-2022-30190](../content/github-only-detect-office-applications-spawning-msdt-cve-2022-30190-cd1c9815-1f2c-483e-a875-b81bfcc1489b-e726503c.md) | `InitiatingProcessFileName in "excel.exe,outlook.exe,powerpnt.exe,winword.exe"` |
| [detect-office-products-spawning-wmic](../content/github-only-detect-office-products-spawning-wmic-2c0a068e-b30c-4e6a-928c-f05b60c43066-62e45e0a.md) | `InitiatingProcessFileName in "excel.exe,outlook.exe,winword.exe"` |
| [detect-prifou-pua](../content/github-only-detect-prifou-pua-62bc4944-46dd-4c2f-ba04-72837bbfec3f-6e8f169c.md) | `ProcessCommandLine has "/mds"`<br>`ProcessCommandLine has "/mhp"`<br>`ProcessCommandLine has "/mnl"`<br>`ProcessCommandLine has "/mnt"`<br>`ProcessCommandLine has "bundlename=chromium"`<br>`ProcessCommandLine has "rsf"` |
| [detect-steganography-exfiltration](../content/github-only-detect-steganography-exfiltration-e0003bf6-b5f2-4dd1-a130-8651eb0b9f04-5c9b5fd7.md) |  |
| [detect-suspicious-commands-initiated-by-web-server-processes](../content/github-only-detect-suspicious-commands-initiated-by-web-server-processes-7fdc5f4a-700d-4713-abfc-181f02968726-bf7ed421.md) | `InitiatingProcessFileName in "beasvc.exe,httpd.exe,w3wp.exe"`<br>`InitiatingProcessFileName startswith "tomcat"`<br>`InitiatingProcessParentFileName in "beasvc.exe,httpd.exe,w3wp.exe"`<br>`InitiatingProcessParentFileName startswith "tomcat"`<br>`ProcessCommandLine contains "%temp%"`<br>`ProcessCommandLine has "certutil"`<br>`ProcessCommandLine has "ipconfig"`<br>`ProcessCommandLine has "ping"`<br>`ProcessCommandLine has "systeminfo"`<br>`ProcessCommandLine has "timeout"`<br>`ProcessCommandLine has "wget"`<br>`ProcessCommandLine has "whoami"` |
| [detect-suspicious-mshta-usage](../content/github-only-detect-suspicious-mshta-usage-9462573d-09e3-4878-a118-db5c964228e0-6227264f.md) | `InitiatingProcessCommandLine contains "<script>"`<br>`InitiatingProcessFileName == "mshta.exe"` |
| [detect-uac-elevation](../content/github-only-detect-uac-elevation-e1f15a3e.md) | `ProcessTokenElevation == "TokenElevationTypeFull"` |
| [detect-web-server-exploit-doublepulsar](../content/github-only-detect-web-server-exploit-doublepulsar-da3b2b82-74a0-4b0e-8ef7-ac43515b4c70-6db82011.md) | `InitiatingProcessCommandLine contains "//confluence"`<br>`InitiatingProcessFileName == "beasvc.exe"`<br>`InitiatingProcessParentFileName == "beasvc.exe"`<br>`ProcessCommandLine !contains "ApplicationNo"`<br>`ProcessCommandLine !contains "Cosmos"`<br>`ProcessCommandLine !contains "CustomerGroup"`<br>`ProcessCommandLine !contains "Unrestricted"`<br>`ProcessCommandLine !startswith "POWERSHELL.EXE  -C \"`<br>`ProcessCommandLine contains "$"`<br>`ProcessCommandLine contains "-e"`<br>`ProcessCommandLine contains "-split"`<br>`ProcessCommandLine contains ">"`<br>`ProcessCommandLine contains "@echo"`<br>`ProcessCommandLine contains "encodedcommand"`<br>`ProcessCommandLine contains "wget"` |
| [doppelpaymer](../content/github-only-doppelpaymer-34ade758-9e1e-4e65-9adc-1b8d6f081ebf-c10a27a2.md) |  |
| [doppelpaymer-procdump](../content/github-only-doppelpaymer-procdump-ce3cc53c-14a7-4ee5-95c6-b26cbc01d20b-f51f5671.md) | `ProcessCommandLine contains "-ma"`<br>`ProcessCommandLine has "-accepteula"`<br>`ProcessCommandLine has "lsass"` |
| [doppelpaymer-psexec](../content/github-only-doppelpaymer-psexec-82ab54b5-6387-4d84-b04f-165115272fae-dcbd5254.md) | `InitiatingProcessFileName startswith "psexe"` |
| [doppelpaymer-stop-services](../content/github-only-doppelpaymer-stop-services-a1c2f319-21a9-4f63-a130-cc1875123fe5-19ebe346.md) | `InitiatingProcessFileName startswith "psexe"`<br>`ProcessCommandLine has "msexchange"`<br>`ProcessCommandLine has "sql"`<br>`ProcessCommandLine has "stop-service"` |
| [evasive-powershell-executions](../content/github-only-evasive-powershell-executions-33e69a06-206e-4eda-930d-13d2f61f9185-3dec70e4.md) | `ProcessCommandLine has_all "-command"` |
| [evasive-powershell-strings](../content/github-only-evasive-powershell-strings-d08b4ce0-3c97-4637-9577-0856f6cdd222-75db9af6.md) |  |
| [exchange-powershell-snapin-loaded](../content/github-only-exchange-powershell-snapin-loaded-f87ae1b7-ecd1-418f-bb2a-68b4a7658677-08d3c677.md) | `ProcessCommandLine contains "Add-PSSnapin Microsoft.Exchange.Powershell.Snapin"` |
| [hiding-java-class-file](../content/github-only-hiding-java-class-file-c5196191-609a-407f-a623-f37785eca019-3753e6c0.md) | `ProcessCommandLine contains ".class"`<br>`ProcessCommandLine has "attrib +h +s +r"` |
| [insider-threat-detection-queries (13)](../content/github-only-insider-threat-detection-queries-13-daa0abc7-08e6-45d4-86c3-5fd54aab0837-67df3bc0.md) |  |
| [insider-threat-detection-queries (14)](../content/github-only-insider-threat-detection-queries-14-81881945-a4e5-44bd-b36f-8b5a90cfb073-51658a32.md) |  |
| [insider-threat-detection-queries (2)](../content/github-only-insider-threat-detection-queries-2-1cdf6fe8-6232-48ba-bbd8-b9881c30e0e9-8b3f26dc.md) |  |
| [insider-threat-detection-queries (3)](../content/github-only-insider-threat-detection-queries-3-72e7f2c9-aba5-427e-b2ec-f68c191010ec-a0dafdae.md) |  |
| [insider-threat-detection-queries (8)](../content/github-only-insider-threat-detection-queries-8-2eb45b94-4848-4e02-9679-ceb10b2445f2-d3a1e6ac.md) |  |
| [java-executing-cmd-to-run-powershell](../content/github-only-java-executing-cmd-to-run-powershell-99a5a930-9ca6-440e-95f4-dfe23d217157-f57f275b.md) | `InitiatingProcessFileName == "java.exe"` |
| [jse-launched-by-word](../content/github-only-jse-launched-by-word-da127884-b65b-4ccf-b178-320d9cac3e15-997616d5.md) | `InitiatingProcessFileName in "explorer.exe,winword.exe"`<br>`ProcessCommandLine contains ".jse"` |
| [kinsing-miner-download](../content/github-only-kinsing-miner-download-b7d58293-7cb6-4e39-8788-03447f971f96-5458dc1f.md) |  |
| [launch-questd-w-osascript](../content/github-only-launch-questd-w-osascript-4e186f05-8cff-4afa-a0c8-4f0f0e7aeb82-8ca89ebc.md) | `ProcessCommandLine contains "questd"`<br>`ProcessCommandLine has "osascript -e do shell script \"` |
| [launching-base64-powershell[Nobelium]](../content/github-only-launching-base64-powershell[nobelium]-fd25665b-9376-4c38-b046-76757eff0e40-b99b9275.md) | `InitiatingProcessFileName == "SolarWinds.BusinessLayerHost.exe"` |
| [launching-cmd-echo[Nobelium]](../content/github-only-launching-cmd-echo[nobelium]-c250fb07-a349-4c2c-a38c-2321e32235ca-1a9aeb03.md) | `InitiatingProcessFileName == "SolarWinds.BusinessLayerHost.exe"`<br>`ProcessCommandLine has "echo"` |
| [lazagne](../content/github-only-lazagne-97839232-ff2c-4924-983d-f21d25276e88-7a525651.md) | `ProcessCommandLine has "hklm"`<br>`ProcessCommandLine has "sam"`<br>`ProcessCommandLine has "save"` |
| [locate-shlayer-payload-decryption-activity](../content/github-only-locate-shlayer-payload-decryption-activity-d405146b-47a7-4bcf-b2c5-ccf8a2db9a1d-b72a4b1f.md) | `ProcessCommandLine has "-base64"`<br>`ProcessCommandLine has "-nosalt"`<br>`ProcessCommandLine has "-out"` |
| [locate-shlayer-payload-decrytion-activity](../content/github-only-locate-shlayer-payload-decrytion-activity-7abb6bbb-cb2b-4702-a96d-8d53b7a8e054-9df80a62.md) | `ProcessCommandLine has "-base64"`<br>`ProcessCommandLine has "-nosalt"`<br>`ProcessCommandLine has "-out"` |
| [locate-surfbuyer-downloader-decoding-activity](../content/github-only-locate-surfbuyer-downloader-decoding-activity-1f60df62-6551-48f6-8e65-64f61ff43def-c8ebac7f.md) | `ProcessCommandLine has "/tmp/e_"`<br>`ProcessCommandLine has "base64"` |
| [oceanlotus-apt32-files](../content/github-only-oceanlotus-apt32-files-d868871c-bdd6-45e9-9e9d-e3c4521654a7-df57d4d6.md) |  |
| [office-apps-launching-wscipt](../content/github-only-office-apps-launching-wscipt-1d438d7a-be4b-4bee-a116-fac9a2a621c7-2f0d033b.md) | `InitiatingProcessFileName in "excel.exe,outlook.exe,winword.exe"`<br>`ProcessCommandLine has ".jse"` |
| [oracle-webLogic-executing-powershell](../content/github-only-oracle-weblogic-executing-powershell-2397f77e-e33e-4658-9a81-fe9dbafb810d-8e8bbd09.md) |  |
| [powercat-download](../content/github-only-powercat-download-12793a73-e49d-4b3d-bb87-e4d4a326d610-351e8878.md) | `ProcessCommandLine endswith "powercat.ps1"` |
| [powershell-activity-after-email-from-malicious-sender](../content/github-only-powershell-activity-after-email-from-malicious-sender-0605673c-8363-40b3-bbe2-ac1a2c17d116-17a5b050.md) | `InitiatingProcessParentFileName == "outlook.exe"` |
| [powershell-version-2.0-execution](../content/github-only-powershell-version-2.0-execution-76e64c0d-b640-4724-8096-4c4cda0ec6e0-2a33de7b.md) | `ProcessCommandLine has "-v 2"`<br>`ProcessCommandLine has "-v 2.0"`<br>`ProcessCommandLine has "-version 2"`<br>`ProcessCommandLine has "-version 2.0"` |
| [procdump-lsass-credentials](../content/github-only-procdump-lsass-credentials-0b985ed8-aacd-41ba-9b17-489be9224159-4d59622b.md) | `ProcessCommandLine contains "-ma"`<br>`ProcessCommandLine has "-accepteula"`<br>`ProcessCommandLine has "lsass"`<br>`ProcessCommandLine has "lsass.exe"` |
| [python-based-attacks-on-macos](../content/github-only-python-based-attacks-on-macos-5a227ae6-1f40-499a-a4cc-6f6a0cc4d286-f673d02d.md) | `InitiatingProcessParentFileName in "Microsoft Excel,Microsoft Word"`<br>`ProcessCommandLine matchesregex "[A-Za-z0-9]{50}"` |
| [python-use-by-ransomware-macos](../content/github-only-python-use-by-ransomware-macos-8d52dce6-6143-44e9-8ff5-a62f2df742b2-dd2119b7.md) | `ProcessCommandLine contains "EIKKEIKK"`<br>`ProcessCommandLine contains "python"` |
| [qakbot-campaign-esentutl](../content/github-only-qakbot-campaign-esentutl-a0784604-ef4d-43b9-8e31-d234c649eeda-fb8e32da.md) | `ProcessCommandLine has "WebCache"`<br>`ProcessCommandLine has_any "V01"` |
| [qakbot-campaign-process-injection](../content/github-only-qakbot-campaign-process-injection-c07d24d5-7c97-4ac4-873e-b364695df045-6a03e3ed.md) | `ProcessCommandLine has "WebCache"`<br>`ProcessCommandLine has_any "V01"` |
| [qakbot-campaign-self-deletion](../content/github-only-qakbot-campaign-self-deletion-0ec8d8df-2a7f-4cc0-9bd4-64d8f5103e3b-792fdfb8.md) | `InitiatingProcessCommandLine has "-n 6"`<br>`InitiatingProcessCommandLine has "127.0.0.1"`<br>`InitiatingProcessCommandLine has "calc.exe"`<br>`InitiatingProcessFileName == "cmd.exe"` |
| [qakbot-campaign-suspicious-javascript](../content/github-only-qakbot-campaign-suspicious-javascript-1ef38d9a-7d3e-4313-a961-169bb23ff270-7d20d5f8.md) | `InitiatingProcessCommandLine has "start /MIN"`<br>`InitiatingProcessFileName == "cmd.exe"`<br>`ProcessCommandLine has "E:javascript"` |
| [ransom-note-creation-macos](../content/github-only-ransom-note-creation-macos-fbe63fdf-142f-4b0a-b73e-8f16aaf46be7-72efc9f8.md) | `ProcessCommandLine has "say \\\"` |
| [rare_sch_task_with_activity](../content/github-only-rare-sch-task-with-activity-ce76992a-8cd6-4605-9f45-cde9aae87244-3f342058.md) |  |
| [rce-on-vulnerable-server](../content/github-only-rce-on-vulnerable-server-ec7ec6bb-c15a-4d2b-9682-a92bf5a22c8e-24434d66.md) | `InitiatingProcessCommandLine has "php-cgi.exe"`<br>`ProcessCommandLine has_all "curl -fsSL"` |
| [regsvr32-rundll32-with-anomalous-parent-process](../content/github-only-regsvr32-rundll32-with-anomalous-parent-process-bef2bd1b-885a-40f4-b48f-6f5564cd81f3-e7a12a36.md) |  |
| [reverse-shell-nishang](../content/github-only-reverse-shell-nishang-7490e437-edc2-40b3-87fe-45b736593deb-6e627042.md) | `ProcessCommandLine contains "$client = New-Object System.Net.Sockets.TCPClient"` |
| [reverse-shell-nishang-base64](../content/github-only-reverse-shell-nishang-base64-5d091733-0e7e-4331-b2f1-127cb36e516e-6eda3485.md) | `ProcessCommandLine contains "-e"` |
| [reverse-shell-ransomware-macos](../content/github-only-reverse-shell-ransomware-macos-936d985d-f44c-4ec7-81ae-7aa1995f940d-5fee050e.md) | `ProcessCommandLine has "bash -i >& /dev/tcp/"` |
| [robbinhood-evasion](../content/github-only-robbinhood-evasion-75f492b5-b4ab-446e-8a9f-0607fbee2baa-4a767eb5.md) | `InitiatingProcessFileName == "winlogon.exe"` |
| [shimcache-flushed](../content/github-only-shimcache-flushed-cd90d859-0d8f-458e-9d96-7f2945fe87a6-02c815de.md) | `ProcessCommandLine has_any "apphelp.dll"` |
| [sql-server-abuse](../content/github-only-sql-server-abuse-8ff94182-f58f-4377-914c-dca523b8e180-4afedbdd.md) | `InitiatingProcessFileName in "launchpad.exe,sqlagent.exe,sqlps.exe,sqlservr.exe"` |
| [tomcat-8-executing-powershell](../content/github-only-tomcat-8-executing-powershell-eb5c922d-37f2-4790-9fa2-efd113c0f6d9-860f194b.md) | `InitiatingProcessFileName in "cmd.exe,powershell.exe"`<br>`InitiatingProcessParentFileName startswith "tomcat"`<br>`ProcessCommandLine has_any "cmd.exe"` |
| [turn-off-system-restore](../content/github-only-turn-off-system-restore-f4c234fd-2889-41b6-ad4b-df257adf882b-e2d318d8.md) | `InitiatingProcessFileName == "rundll32.exe"`<br>`ProcessCommandLine has "Change"`<br>`ProcessCommandLine has "SystemRestore"`<br>`ProcessCommandLine has "disable"` |
| [umworkerprocess-unusual-subprocess-activity](../content/github-only-umworkerprocess-unusual-subprocess-activity-13355269-f755-4b81-8a72-e80c3f4a8016-d4a98cc0.md) | `InitiatingProcessFileName == "UMWorkerProcess.exe"` |
| [wadhrama-data-destruction](../content/github-only-wadhrama-data-destruction-08502f9f-7a04-4608-b5ad-5cfa129c073b-29523ed8.md) | `ProcessCommandLine has "delete"`<br>`ProcessCommandLine has "shadowcopy"` |
| [wadhrama-ransomware](../content/github-only-wadhrama-ransomware-733c3a83-5950-496c-90f0-d66f0efa3c35-87eecddd.md) |  |
| [wdigest-caching](../content/github-only-wdigest-caching-05a01ec8-ecab-4f9a-9aae-8d8cc061fe05-30a7e092.md) | `ProcessCommandLine has "1"`<br>`ProcessCommandLine has "UseLogonCredential"`<br>`ProcessCommandLine has "WDigest"`<br>`ProcessCommandLine has "dword"` |
| [wifikeys](../content/github-only-wifikeys-ad5c7f75-95e0-4eb9-93e5-b1793ef405d6-88c8943c.md) | `ProcessCommandLine has "key=clear"`<br>`ProcessCommandLine startswith "netsh"` |

### Workbooks (9)

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):** `ProcessCommandLine has "Set-MpPreference"`

| Workbook |
|:-------------|
| [HIPAACompliance](../content/hipaa-compliance-hipaacompliance-3850f8c8.md) |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Lumen-Threat-Feed-Overview](../content/lumen-defender-threat-feed-lumen-threat-feed-overview-139c887c.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MicrosoftDefenderForEndPoint](../content/microsoft-defender-xdr-microsoftdefenderforendpoint-1735d964.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AI Governance](../content/github-only-ai-governance-08f8560f.md) |  |
| [Microsoft Defender For EndPoint](../content/github-only-microsoft-defender-for-endpoint-03b9463c.md) |  |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |
| [SolarWinds Post Compromise Hunting](../content/github-only-solarwinds-post-compromise-hunting-75a81db2.md) |  |
| [Workspace Usage Report](../content/github-only-workspace-usage-report-bc24c7df.md) |  |

### Defender Workbooks (3)

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):** `ProcessCommandLine has "Set-MpPreference"`

| Content Item |
|:-------------|
| [HIPAA Compliance Workbook (Preview)](../content/hipaa-compliance-hipaa-compliance-workbook-preview-30cac020-0a57-5d5b-abeb-282bc1b66a9d-2108bec2.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Defender For EndPoint](../content/microsoft-defender-xdr-microsoft-defender-for-endpoint-05a7425a-fcda-5e24-823d-f8c9dd7a6215-c59c2033.md) |  |

## Parsers Using This Table (1)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimProcessEventMicrosoft365D](../asim/asimprocesseventmicrosoft365d.md) | ProcessEvent | Microsoft 365 Defender for endpoint |  |

## Selection Criteria Summary (199 criteria, 255 total references)

References by type: 0 connectors, 255 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ProcessCommandLine has "/w"` | - | 5 | - | - | **5** |
| `InitiatingProcessFileName == "rundll32.exe"`<br>`ProcessCommandLine has "Change"`<br>`ProcessCommandLine has "SystemRestore"`<br>`ProcessCommandLine has "disable"` | - | 4 | - | - | **4** |
| `ProcessCommandLine contains "-ma"`<br>`ProcessCommandLine has "-accepteula"`<br>`ProcessCommandLine has "lsass"` | - | 3 | - | - | **3** |
| `ProcessCommandLine contains "-ma"`<br>`ProcessCommandLine has "-accepteula"`<br>`ProcessCommandLine has "lsass"`<br>`ProcessCommandLine has "lsass.exe"` | - | 3 | - | - | **3** |
| `InitiatingProcessFileName startswith "psexe"`<br>`ProcessCommandLine has "msexchange"`<br>`ProcessCommandLine has "sql"`<br>`ProcessCommandLine has "stop-service"` | - | 3 | - | - | **3** |
| `InitiatingProcessCommandLine has "-n 6"`<br>`InitiatingProcessCommandLine has "127.0.0.1"`<br>`InitiatingProcessCommandLine has "calc.exe"`<br>`InitiatingProcessFileName == "cmd.exe"` | - | 3 | - | - | **3** |
| `InitiatingProcessFileName in "beasvc.exe,httpd.exe,w3wp.exe"`<br>`InitiatingProcessFileName startswith "tomcat"`<br>`InitiatingProcessParentFileName in "beasvc.exe,httpd.exe,w3wp.exe"`<br>`InitiatingProcessParentFileName startswith "tomcat"`<br>`ProcessCommandLine contains "%temp%"`<br>`ProcessCommandLine has "certutil"`<br>`ProcessCommandLine has "ipconfig"`<br>`ProcessCommandLine has "ping"`<br>`ProcessCommandLine has "systeminfo"`<br>`ProcessCommandLine has "timeout"`<br>`ProcessCommandLine has "wget"`<br>`ProcessCommandLine has "whoami"` | - | 3 | - | - | **3** |
| `ProcessCommandLine has "/Upload"`<br>`ProcessCommandLine has_any "/Transfer"` | - | 3 | - | - | **3** |
| `InitiatingProcessFileName in "excel.exe,outlook.exe,winword.exe"`<br>`ProcessCommandLine has ".jse"` | - | 3 | - | - | **3** |
| `InitiatingProcessFileName == "net.exe"`<br>`ProcessCommandLine !contains "/add"`<br>`ProcessCommandLine !contains "/domain"` | - | 3 | - | - | **3** |
| `ProcessCommandLine has "CL"`<br>`ProcessCommandLine has "WEVTUTIL"` | - | 3 | - | - | **3** |
| `InitiatingProcessCommandLine endswith "127.0.0.1"`<br>`InitiatingProcessCommandLine has "-a"`<br>`InitiatingProcessCommandLine has "-nao"`<br>`InitiatingProcessCommandLine has "-t"`<br>`InitiatingProcessCommandLine has "/all"`<br>`InitiatingProcessFileName in "explorer.exe,mobsync.exe"` | - | 3 | - | - | **3** |
| `InitiatingProcessFileName == "java.exe"` | - | 3 | - | - | **3** |
| `ProcessCommandLine has "deletejournal"`<br>`ProcessCommandLine has "usn"` | - | 3 | - | - | **3** |
| `InitiatingProcessFileName == "cmd.exe"` | - | 3 | - | - | **3** |
| `InitiatingProcessFileName == "solarwinds.businesslayerhost.exe"` | - | 2 | - | - | **2** |
| `InitiatingProcessCommandLine has_all "advfirewall"`<br>`InitiatingProcessFileName == "netsh.exe"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "hklm"`<br>`ProcessCommandLine has "sam"`<br>`ProcessCommandLine has "save"` | - | 2 | - | - | **2** |
| `ProcessCommandLine !contains "/add"`<br>`ProcessCommandLine !contains "\\"`<br>`ProcessCommandLine contains "/do"`<br>`ProcessCommandLine contains "/domain"`<br>`ProcessCommandLine contains "group"`<br>`ProcessCommandLine contains "user"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "http"`<br>`ProcessCommandLine has "return"` | - | 2 | - | - | **2** |
| `InitiatingProcessFileName == "msiexec.exe"`<br>`ProcessCommandLine contains "privilege::"`<br>`ProcessCommandLine contains "token::"`<br>`ProcessCommandLine has "sekurlsa"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "DownloadFile"`<br>`ProcessCommandLine has "IEX"`<br>`ProcessCommandLine has "Invoke-Shellcode"`<br>`ProcessCommandLine has "Invoke-WebRequest"`<br>`ProcessCommandLine has "Net.WebClient"`<br>`ProcessCommandLine has "Start-BitsTransfer"`<br>`ProcessCommandLine has "http"`<br>`ProcessCommandLine has "mpcmdrun.exe"` | - | 2 | - | - | **2** |
| `InitiatingProcessFileName in "httpd.exe,w3wp.exe"` | - | 2 | - | - | **2** |
| `InitiatingProcessCommandLine contains "<script>"`<br>`InitiatingProcessFileName == "mshta.exe"` | - | 2 | - | - | **2** |
| `InitiatingProcessCommandLine has "confluence"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "cl"`<br>`ProcessCommandLine has "config"`<br>`ProcessCommandLine has "delete"`<br>`ProcessCommandLine has "deletejournal"`<br>`ProcessCommandLine has "disabled"`<br>`ProcessCommandLine has "sc"`<br>`ProcessCommandLine has "shadowcopy delete"`<br>`ProcessCommandLine has "usn"`<br>`ProcessCommandLine has "wbadmin"`<br>`ProcessCommandLine has "wevtutil"`<br>`ProcessCommandLine has "wmic"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "config"`<br>`ProcessCommandLine has "disabled"`<br>`ProcessCommandLine has "sc"` | - | 2 | - | - | **2** |
| `InitiatingProcessCommandLine == "dllhost.exe"`<br>`InitiatingProcessFileName == "dllhost.exe"`<br>`ProcessCommandLine has "wmic computersystem get domain"` | - | 2 | - | - | **2** |
| `InitiatingProcessCommandLine endswith "rundll32.exe"`<br>`InitiatingProcessFileName == "rundll32.exe"`<br>`InitiatingProcessParentFileName has "spoolsv.exe"` | - | 2 | - | - | **2** |
| `InitiatingProcessFileName == "wmiprvse.exe"`<br>`ProcessCommandLine has "programdata"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has_any "whoami /all"` | - | 2 | - | - | **2** |
| `InitiatingProcessCommandLine contains "//confluence"`<br>`InitiatingProcessFileName == "beasvc.exe"`<br>`InitiatingProcessParentFileName == "beasvc.exe"`<br>`ProcessCommandLine !contains "ApplicationNo"`<br>`ProcessCommandLine !contains "Cosmos"`<br>`ProcessCommandLine !contains "CustomerGroup"`<br>`ProcessCommandLine !contains "Unrestricted"`<br>`ProcessCommandLine !startswith "POWERSHELL.EXE  -C \"`<br>`ProcessCommandLine contains "$"`<br>`ProcessCommandLine contains "-e"`<br>`ProcessCommandLine contains "-split"`<br>`ProcessCommandLine contains ">"`<br>`ProcessCommandLine contains "@echo"`<br>`ProcessCommandLine contains "encodedcommand"`<br>`ProcessCommandLine contains "wget"` | - | 2 | - | - | **2** |
| `InitiatingProcessFileName == "winlogon.exe"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "WebCache"`<br>`ProcessCommandLine has_any "V01"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "-base64"`<br>`ProcessCommandLine has "-nosalt"`<br>`ProcessCommandLine has "-out"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "delete"`<br>`ProcessCommandLine has "shadowcopy"` | - | 2 | - | - | **2** |
| `InitiatingProcessFileName == "powershell.exe"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "Set-MpPreference"` | - | 2 | - | - | **2** |
| `ProcessCommandLine has "certutil"` | - | 1 | - | - | **1** |
| `ActionType != "ListeningConnectionCreated"`<br>`InitiatingProcessParentFileName == "svchost.exe"` | - | 1 | - | - | **1** |
| `InitiatingProcessVersionInfoProductName != "Android Studio"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "oracle.exe"` | - | 1 | - | - | **1** |
| `ActionType == "LogonSuccess"` | - | 1 | - | - | **1** |
| `ActionType == "InboundConnectionAccepted"`<br>`ProcessCommandLine != "msiexec.exe /V"` | - | 1 | - | - | **1** |
| `FolderPath startswith "C:\\Program Files (x86)\\Microsoft Visual Studio"`<br>`InitiatingProcessFileName in "WDExpress.exe,devenv.exe"`<br>`InitiatingProcessFolderPath startswith "C:\\Program Files (x86)\\Microsoft Visual Studio"`<br>`ProcessCommandLine has_any "/exe"`<br>`ProcessCommandLine has_any "out"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has_any "E9495B87-D950-4AB5-87A5-FF6D70BF3E90"`<br>`InitiatingProcessFileName == "dllhost.exe"`<br>`ProcessIntegrityLevel == "High"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "wsreset.exe"`<br>`ProcessIntegrityLevel == "High"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "changepk.exe"`<br>`InitiatingProcessParentFileName == "slui.exe"`<br>`ProcessIntegrityLevel == "High"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has_any "/bin/sh"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "auditpol.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "powershell.exe"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has "$true"`<br>`InitiatingProcessCommandLine has "/IM"`<br>`InitiatingProcessCommandLine has "Set-MpPreference"`<br>`InitiatingProcessCommandLine has "Start"`<br>`InitiatingProcessCommandLine has "config"`<br>`InitiatingProcessParentFileName != "cscript.exe"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine matchesregex "save HKLM\\SYSTEM [^ ]*_System.HIV"`<br>`ProcessCommandLine matchesregex "cmd.exe /c"`<br>`ProcessCommandLine matchesregex "save HKLM\\SYSTEM [^ ]*_System.HIV"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has_all "--approval-mode"`<br>`ProcessCommandLine has_any "claude"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "explorer.exe"`<br>`ProcessCommandLine has_all "-ExecutionPolicy"`<br>`ProcessCommandLine has_all "-WindowStyle"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "VSIxs"`<br>`ProcessCommandLine contains "vsce-sign.exe"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "explorer.exe"`<br>`ProcessCommandLine has "certutil"` | - | 1 | - | - | **1** |
| `ProcessCommandLine == "cmd.exe /c taskkill /im cmd.exe"`<br>`ProcessCommandLine startswith "powershell.exe mshta.exe http"` | - | 1 | - | - | **1** |
| `ProcessCommandLine endswith "cmd.exe /c SYSTEMINFO & TASKLIST"` | - | 1 | - | - | **1** |
| `ProcessCommandLine == "ps.exe -accepteula"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "abCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCc"` | - | 1 | - | - | **1** |
| `ProcessCommandLine endswith "cyzfc.dat, PointFunctionCall"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "-noni -ep bypass $"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has ".vbs /shell"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "wmiprvse.exe"`<br>`ProcessCommandLine !has "Windows\\CCM\\"`<br>`ProcessCommandLine contains "frombase64"`<br>`ProcessCommandLine matchesregex "[A-Za-z0-9+/]{50,}[=]{0,2}"` | - | 1 | - | - | **1** |
| `InitiatingProcessParentFileName startswith "psexe"`<br>`ProcessCommandLine has "Dvr /go"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has ".bat"`<br>`InitiatingProcessParentFileName startswith "psexe"`<br>`ProcessCommandLine has "DisableIOAVProtection"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "-noni -ep bypass $zk="` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "https://www.jmj.com/personal/nauerthn_state_gov"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "}} -p"`<br>`ProcessCommandLine startswith "-q -s {{"` | - | 1 | - | - | **1** |
| `ProcessCommandLine endswith ",dll_u"`<br>`ProcessCommandLine has "-export dll_u"` | - | 1 | - | - | **1** |
| `ProcessCommandLine endswith "localgroup administrators admin /add"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "SolarWinds.BusinessLayerHost.exe"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "SolarWinds.BusinessLayerHost.exe"`<br>`ProcessCommandLine has "echo"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "theme0"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "-p"`<br>`ProcessCommandLine startswith "-q -s"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has "/dev/shm/kdmtmpflush"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "wscript.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "New-MailboxExportRequest"`<br>`ProcessCommandLine contains "Remove-MailboxExportRequest"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "EIKKEIKK"`<br>`ProcessCommandLine contains "python"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "bash -i >& /dev/tcp/"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "1"`<br>`ProcessCommandLine has "UseLogonCredential"`<br>`ProcessCommandLine has "WDigest"`<br>`ProcessCommandLine has "dword"` | - | 1 | - | - | **1** |
| `ProcessCommandLine startswith "-q -s"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains ".class"`<br>`ProcessCommandLine has "attrib +h +s +r"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has "$true"`<br>`InitiatingProcessCommandLine has "/IM"`<br>`InitiatingProcessCommandLine has "/d 1"`<br>`InitiatingProcessCommandLine has "Set-MpPreference"`<br>`InitiatingProcessCommandLine has "config"`<br>`InitiatingProcessParentFileName != "cscript.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has_any "apphelp.dll"` | - | 1 | - | - | **1** |
| `ProcessCommandLine endswith "powercat.ps1"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "DownloadFile"`<br>`ProcessCommandLine has "Invoke-Shellcode"`<br>`ProcessCommandLine has "Invoke-WebRequest"`<br>`ProcessCommandLine has "Net.WebClient"`<br>`ProcessCommandLine has "http:"` | - | 1 | - | - | **1** |
| `ProcessCommandLine matchesregex "(.*)>(.*)"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "TVqQAAMAAAAEAAA"` | - | 1 | - | - | **1** |
| `ActionType == "RegistryValueSet"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "payload"`<br>`ProcessCommandLine contains "targetip"`<br>`ProcessCommandLine contains "targetport"`<br>`ProcessCommandLine contains "verifybackdoor"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine contains "WinHttpAutoProxySvc"`<br>`InitiatingProcessFileName == "svchost.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "%temp%"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName in "excel.exe,outlook.exe,powerpnt.exe,winword.exe"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName in "excel.exe,outlook.exe,winword.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains ".b64decode("`<br>`ProcessCommandLine contains ".decode("`<br>`ProcessCommandLine contains ".decode64("`<br>`ProcessCommandLine contains "base64 --decode"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName in "explorer.exe,winword.exe"`<br>`ProcessCommandLine contains ".jse"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "questd"`<br>`ProcessCommandLine has "osascript -e do shell script \"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "/tmp/e_"`<br>`ProcessCommandLine has "base64"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains ":\\recycler"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "/grant Everyone:F"`<br>`ProcessCommandLine contains "/w"`<br>`ProcessCommandLine has "/all"`<br>`ProcessCommandLine has "/change"`<br>`ProcessCommandLine has "/d"`<br>`ProcessCommandLine has "/disable"`<br>`ProcessCommandLine has "/quiet"`<br>`ProcessCommandLine has "delete shadows"`<br>`ProcessCommandLine has "deletejournal"`<br>`ProcessCommandLine has "shadowcopy delete"`<br>`ProcessCommandLine has "usn"` | - | 1 | - | - | **1** |
| `InitiatingProcessParentFileName == "outlook.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "-v 2"`<br>`ProcessCommandLine has "-v 2.0"`<br>`ProcessCommandLine has "-version 2"`<br>`ProcessCommandLine has "-version 2.0"` | - | 1 | - | - | **1** |
| `InitiatingProcessParentFileName in "Microsoft Excel,Microsoft Word"`<br>`ProcessCommandLine matchesregex "[A-Za-z0-9]{50}"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has "start /MIN"`<br>`InitiatingProcessFileName == "cmd.exe"`<br>`ProcessCommandLine has "E:javascript"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "-e"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "$client = New-Object System.Net.Sockets.TCPClient"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName in "launchpad.exe,sqlagent.exe,sqlps.exe,sqlservr.exe"` | - | 1 | - | - | **1** |
| `ActionType == "ProcessCreated"`<br>`ProcessCommandLine has_any "cmd"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "UMWorkerProcess.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "ProgramData\\pst"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "Add-PSSnapin Microsoft.Exchange.Powershell.Snapin"` | - | 1 | - | - | **1** |
| `AccountName != "system"`<br>`ProcessCommandLine contains "HKLM"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName in "chrome.exe,iexplore.exe,runtimebroker.exe"`<br>`ProcessCommandLine has "--gpu-launcher"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine contains "-dhclient"`<br>`InitiatingProcessCommandLine contains "/etc/NetworkManager/dispatcher.d/"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has_any "/opt/vmware/certproxy/bing/certproxyService.sh"` | - | 1 | - | - | **1** |
| `FolderPath !startswith "/"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "key=clear"`<br>`ProcessCommandLine startswith "netsh"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "say \\\"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName startswith "psexe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "/mds"`<br>`ProcessCommandLine has "/mhp"`<br>`ProcessCommandLine has "/mnl"`<br>`ProcessCommandLine has "/mnt"`<br>`ProcessCommandLine has "bundlename=chromium"`<br>`ProcessCommandLine has "rsf"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "ecosetup"`<br>`ProcessCommandLine contains "highest"`<br>`ProcessCommandLine contains "spsextserv.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "/run"`<br>`ProcessCommandLine contains "Windows Error Reporting"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "/fa"`<br>`ProcessCommandLine contains ":\\windows\\installer"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "del"`<br>`ProcessCommandLine contains "rmdir"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "stop"` | - | 1 | - | - | **1** |
| `ProcessCommandLine contains "1"`<br>`ProcessCommandLine has "EnableBDEWithNoTPM"`<br>`ProcessCommandLine has "true"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Action1"`<br>`ProcessVersionInfoProductName has "Action1"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "AeroAdmin"`<br>`ProcessVersionInfoProductName has_any "AeroAdmin"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Ammyy"`<br>`ProcessVersionInfoProductName has "Ammyy Admin"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "anydesk software"`<br>`ProcessVersionInfoProductName has "anydesk"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "AOMEI"`<br>`ProcessVersionInfoProductName has "AnyViewer"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Atera Networks"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "AweRay"`<br>`ProcessVersionInfoProductName has "AweSun"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "Barracuda MSP"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "BeyondTrust"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Google"`<br>`ProcessVersionInfoProductName has "Chrome Remote Desktop"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "ConnectWise"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "DameWare"`<br>`ProcessVersionInfoFileDescription has "DameWare"`<br>`ProcessVersionInfoProductName has "DameWare"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "NCH Software"`<br>`ProcessVersionInfoProductName has "DesktopNow"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Distant Software"`<br>`ProcessVersionInfoProductName has "Distant Desktop"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "FleetDeck"`<br>`ProcessVersionInfoProductName has "FleetDeck"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "getscreen.me"`<br>`ProcessVersionInfoProductName has "getscreen.me"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Enter Srl"`<br>`ProcessVersionInfoProductName has "Iperius Remote"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "Xlab"`<br>`ProcessVersionInfoProductName has_any "ISL Light"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoProductName has_any "LiteManager"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "LogMeIn"`<br>`ProcessVersionInfoProductName has_any "LogMeIn"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoProductName has "meshcentral"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoProductName has "mRemoteNG"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "CloudBerry"`<br>`ProcessVersionInfoProductName has_any "RMM"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "N-Able"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "naverisk"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "netsupport"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "NinjaRMM"`<br>`ProcessVersionInfoProductName has "NinjaRMM"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Bravura Software LLC"`<br>`ProcessVersionInfoProductName has "OptiTune"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "panorama9"`<br>`ProcessVersionInfoProductName has "panorama9"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Parsec"`<br>`ProcessVersionInfoProductName has "Parsec"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "pcvisit software ag"`<br>`ProcessVersionInfoProductName has "pcvisit"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoProductName has "PDQConnectAgent"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "MMSoft Design"`<br>`ProcessVersionInfoProductName has "Pulseway"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "realvnc"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "www.donkz.nl"`<br>`ProcessVersionInfoOriginalFileName has "rdp.exe"`<br>`ProcessVersionInfoProductName has "Remote Desktop Plus"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "idrive"`<br>`ProcessVersionInfoProductName has_any "remotepc"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Remote Utilities"`<br>`ProcessVersionInfoProductName has "Remote Utilities"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "RealVNC"`<br>`ProcessVersionInfoProductName has "rport"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoProductName has "rustdesk"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Projector Inc"`<br>`ProcessVersionInfoProductName has "ScreenMeet"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Krämer IT Solutions GmbH"`<br>`ProcessVersionInfoProductName has_any "ServerEye"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "ShowMyPC"`<br>`ProcessVersionInfoProductName has "ShowMyPC"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "SimpleHelp"`<br>`ProcessVersionInfoProductName has "SimpleHelp"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Splashtop"`<br>`ProcessVersionInfoProductName has "Splashtop"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "NanoSystems"`<br>`ProcessVersionInfoProductName has "SupRemo"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Servably, Inc."`<br>`ProcessVersionInfoProductName has "Syncro"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has_any "AmidaWare"`<br>`ProcessVersionInfoProductName has "Tactical RMM"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "TeamViewer"`<br>`ProcessVersionInfoProductName has "TeamViewer"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "TigerVNC"`<br>`ProcessVersionInfoProductName has "TigerVNC"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "GlavSoft"`<br>`ProcessVersionInfoProductName has "TightVNC"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "DucFabulous"`<br>`ProcessVersionInfoProductName has "UltraViewer"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "XMReality"`<br>`ProcessVersionInfoProductName has "XMReality"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoCompanyName has "Zoho"`<br>`ProcessVersionInfoProductName has "Zoho Assist"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "excel.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has_any "temp"` | - | 1 | - | - | **1** |
| `ProcessVersionInfoProductName has "rclone"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName == "WINWORD.EXE"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "HealthMailbox55x2yq"`<br>`ProcessCommandLine has_any "New-Mailbox"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has_all "-command"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has_all "Set-MpPreference"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "VMBlastSG"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName has "ws_TomcatService.exe"` | - | 1 | - | - | **1** |
| `ProcessCommandLine has "REG_DWORD /d \"`<br>`ProcessCommandLine has_all "reg"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has ".bat"`<br>`InitiatingProcessParentFileName endswith "PSEXESVC.exe"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName in "excel.exe,regsvr32.exe"`<br>`InitiatingProcessParentFileName has "excel.exe"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has "roaming"`<br>`InitiatingProcessFileName in "java.exe,javaw.exe"`<br>`ProcessCommandLine has "path antivirusproduct get displayname"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName in "java.exe,javaw.exe"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has "/bin/bash /tmp/"`<br>`ProcessCommandLine has "service apparmor stop"` | - | 1 | - | - | **1** |
| `InitiatingProcessCommandLine has "php-cgi.exe"`<br>`ProcessCommandLine has_all "curl -fsSL"` | - | 1 | - | - | **1** |
| `InitiatingProcessFileName in "cmd.exe,powershell.exe"`<br>`InitiatingProcessParentFileName startswith "tomcat"`<br>`ProcessCommandLine has_any "cmd.exe"` | - | 1 | - | - | **1** |
| `ProcessTokenElevation == "TokenElevationTypeFull"` | - | 1 | - | - | **1** |
| **Total** | **0** | **255** | **0** | **0** | **255** |

### AccountName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= system` | - | 1 | - | - | **1** |

### ActionType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= ListeningConnectionCreated` | - | 1 | - | - | **1** |
| `LogonSuccess` | - | 1 | - | - | **1** |
| `InboundConnectionAccepted` | - | 1 | - | - | **1** |
| `RegistryValueSet` | - | 1 | - | - | **1** |
| `ProcessCreated` | - | 1 | - | - | **1** |

### FolderPath

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `startswith C:\\Program Files (x86)\\Microsoft Visual Studio` | - | 1 | - | - | **1** |
| `!startswith /` | - | 1 | - | - | **1** |

### InitiatingProcessCommandLine

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has -n 6` | - | 3 | - | - | **3** |
| `has 127.0.0.1` | - | 3 | - | - | **3** |
| `has calc.exe` | - | 3 | - | - | **3** |
| `endswith 127.0.0.1` | - | 3 | - | - | **3** |
| `has -a` | - | 3 | - | - | **3** |
| `has -nao` | - | 3 | - | - | **3** |
| `has -t` | - | 3 | - | - | **3** |
| `has /all` | - | 3 | - | - | **3** |
| `has $true` | - | 2 | - | - | **2** |
| `has /IM` | - | 2 | - | - | **2** |
| `has Set-MpPreference` | - | 2 | - | - | **2** |
| `has config` | - | 2 | - | - | **2** |
| `has_all advfirewall` | - | 2 | - | - | **2** |
| `contains <script>` | - | 2 | - | - | **2** |
| `has confluence` | - | 2 | - | - | **2** |
| `dllhost.exe` | - | 2 | - | - | **2** |
| `endswith rundll32.exe` | - | 2 | - | - | **2** |
| `contains //confluence` | - | 2 | - | - | **2** |
| `has .bat` | - | 2 | - | - | **2** |
| `has_any E9495B87-D950-4AB5-87A5-FF6D70BF3E90` | - | 1 | - | - | **1** |
| `has Start` | - | 1 | - | - | **1** |
| `has /dev/shm/kdmtmpflush` | - | 1 | - | - | **1** |
| `has /d 1` | - | 1 | - | - | **1** |
| `contains WinHttpAutoProxySvc` | - | 1 | - | - | **1** |
| `has start /MIN` | - | 1 | - | - | **1** |
| `contains -dhclient` | - | 1 | - | - | **1** |
| `contains /etc/NetworkManager/dispatcher.d/` | - | 1 | - | - | **1** |
| `has_any /opt/vmware/certproxy/bing/certproxyService.sh` | - | 1 | - | - | **1** |
| `has_all Set-MpPreference` | - | 1 | - | - | **1** |
| `has roaming` | - | 1 | - | - | **1** |
| `has /bin/bash /tmp/` | - | 1 | - | - | **1** |
| `has php-cgi.exe` | - | 1 | - | - | **1** |

### InitiatingProcessFileName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `cmd.exe` | - | 8 | - | - | **8** |
| `excel.exe` | - | 7 | - | - | **7** |
| `winword.exe` | - | 6 | - | - | **6** |
| `explorer.exe` | - | 6 | - | - | **6** |
| `rundll32.exe` | - | 6 | - | - | **6** |
| `beasvc.exe` | - | 5 | - | - | **5** |
| `httpd.exe` | - | 5 | - | - | **5** |
| `w3wp.exe` | - | 5 | - | - | **5** |
| `outlook.exe` | - | 5 | - | - | **5** |
| `java.exe` | - | 5 | - | - | **5** |
| `startswith psexe` | - | 4 | - | - | **4** |
| `dllhost.exe` | - | 3 | - | - | **3** |
| `startswith tomcat` | - | 3 | - | - | **3** |
| `net.exe` | - | 3 | - | - | **3** |
| `mobsync.exe` | - | 3 | - | - | **3** |
| `wmiprvse.exe` | - | 3 | - | - | **3** |
| `powershell.exe` | - | 3 | - | - | **3** |
| `solarwinds.businesslayerhost.exe` | - | 2 | - | - | **2** |
| `netsh.exe` | - | 2 | - | - | **2** |
| `msiexec.exe` | - | 2 | - | - | **2** |
| `mshta.exe` | - | 2 | - | - | **2** |
| `SolarWinds.BusinessLayerHost.exe` | - | 2 | - | - | **2** |
| `winlogon.exe` | - | 2 | - | - | **2** |
| `javaw.exe` | - | 2 | - | - | **2** |
| `oracle.exe` | - | 1 | - | - | **1** |
| `WDExpress.exe` | - | 1 | - | - | **1** |
| `devenv.exe` | - | 1 | - | - | **1** |
| `wsreset.exe` | - | 1 | - | - | **1** |
| `changepk.exe` | - | 1 | - | - | **1** |
| `auditpol.exe` | - | 1 | - | - | **1** |
| `wscript.exe` | - | 1 | - | - | **1** |
| `svchost.exe` | - | 1 | - | - | **1** |
| `powerpnt.exe` | - | 1 | - | - | **1** |
| `launchpad.exe` | - | 1 | - | - | **1** |
| `sqlagent.exe` | - | 1 | - | - | **1** |
| `sqlps.exe` | - | 1 | - | - | **1** |
| `sqlservr.exe` | - | 1 | - | - | **1** |
| `UMWorkerProcess.exe` | - | 1 | - | - | **1** |
| `chrome.exe` | - | 1 | - | - | **1** |
| `iexplore.exe` | - | 1 | - | - | **1** |
| `runtimebroker.exe` | - | 1 | - | - | **1** |
| `WINWORD.EXE` | - | 1 | - | - | **1** |
| `has ws_TomcatService.exe` | - | 1 | - | - | **1** |
| `regsvr32.exe` | - | 1 | - | - | **1** |

### InitiatingProcessFolderPath

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `startswith C:\\Program Files (x86)\\Microsoft Visual Studio` | - | 1 | - | - | **1** |

### InitiatingProcessParentFileName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `beasvc.exe` | - | 5 | - | - | **5** |
| `startswith tomcat` | - | 4 | - | - | **4** |
| `httpd.exe` | - | 3 | - | - | **3** |
| `w3wp.exe` | - | 3 | - | - | **3** |
| `!= cscript.exe` | - | 2 | - | - | **2** |
| `has spoolsv.exe` | - | 2 | - | - | **2** |
| `startswith psexe` | - | 2 | - | - | **2** |
| `svchost.exe` | - | 1 | - | - | **1** |
| `slui.exe` | - | 1 | - | - | **1** |
| `outlook.exe` | - | 1 | - | - | **1** |
| `Microsoft Excel` | - | 1 | - | - | **1** |
| `Microsoft Word` | - | 1 | - | - | **1** |
| `endswith PSEXESVC.exe` | - | 1 | - | - | **1** |
| `has excel.exe` | - | 1 | - | - | **1** |

### InitiatingProcessVersionInfoProductName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= Android Studio` | - | 1 | - | - | **1** |

### ProcessCommandLine

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains -ma` | - | 6 | - | - | **6** |
| `has -accepteula` | - | 6 | - | - | **6** |
| `has lsass` | - | 6 | - | - | **6** |
| `has deletejournal` | - | 6 | - | - | **6** |
| `has usn` | - | 6 | - | - | **6** |
| `has certutil` | - | 5 | - | - | **5** |
| `!contains /add` | - | 5 | - | - | **5** |
| `has /w` | - | 5 | - | - | **5** |
| `contains %temp%` | - | 4 | - | - | **4** |
| `has http` | - | 4 | - | - | **4** |
| `has config` | - | 4 | - | - | **4** |
| `has delete` | - | 4 | - | - | **4** |
| `has disabled` | - | 4 | - | - | **4** |
| `has sc` | - | 4 | - | - | **4** |
| `has Change` | - | 4 | - | - | **4** |
| `has SystemRestore` | - | 4 | - | - | **4** |
| `has disable` | - | 4 | - | - | **4** |
| `has lsass.exe` | - | 3 | - | - | **3** |
| `has msexchange` | - | 3 | - | - | **3** |
| `has sql` | - | 3 | - | - | **3** |
| `has stop-service` | - | 3 | - | - | **3** |
| `has ipconfig` | - | 3 | - | - | **3** |
| `has ping` | - | 3 | - | - | **3** |
| `has systeminfo` | - | 3 | - | - | **3** |
| `has timeout` | - | 3 | - | - | **3** |
| `has wget` | - | 3 | - | - | **3** |
| `has whoami` | - | 3 | - | - | **3** |
| `has /Upload` | - | 3 | - | - | **3** |
| `has_any /Transfer` | - | 3 | - | - | **3** |
| `has .jse` | - | 3 | - | - | **3** |
| `!contains /domain` | - | 3 | - | - | **3** |
| `has CL` | - | 3 | - | - | **3** |
| `has WEVTUTIL` | - | 3 | - | - | **3** |
| `has DownloadFile` | - | 3 | - | - | **3** |
| `has Invoke-Shellcode` | - | 3 | - | - | **3** |
| `has Invoke-WebRequest` | - | 3 | - | - | **3** |
| `has Net.WebClient` | - | 3 | - | - | **3** |
| `has shadowcopy delete` | - | 3 | - | - | **3** |
| `contains -e` | - | 3 | - | - | **3** |
| `has hklm` | - | 2 | - | - | **2** |
| `has sam` | - | 2 | - | - | **2** |
| `has save` | - | 2 | - | - | **2** |
| `!contains \\` | - | 2 | - | - | **2** |
| `contains /do` | - | 2 | - | - | **2** |
| `contains /domain` | - | 2 | - | - | **2** |
| `contains group` | - | 2 | - | - | **2** |
| `contains user` | - | 2 | - | - | **2** |
| `has return` | - | 2 | - | - | **2** |
| `contains privilege::` | - | 2 | - | - | **2** |
| `contains token::` | - | 2 | - | - | **2** |
| `has sekurlsa` | - | 2 | - | - | **2** |
| `has IEX` | - | 2 | - | - | **2** |
| `has Start-BitsTransfer` | - | 2 | - | - | **2** |
| `has mpcmdrun.exe` | - | 2 | - | - | **2** |
| `has cl` | - | 2 | - | - | **2** |
| `has wbadmin` | - | 2 | - | - | **2** |
| `has wevtutil` | - | 2 | - | - | **2** |
| `has wmic` | - | 2 | - | - | **2** |
| `has wmic computersystem get domain` | - | 2 | - | - | **2** |
| `has programdata` | - | 2 | - | - | **2** |
| `has_any whoami /all` | - | 2 | - | - | **2** |
| `!contains ApplicationNo` | - | 2 | - | - | **2** |
| `!contains Cosmos` | - | 2 | - | - | **2** |
| `!contains CustomerGroup` | - | 2 | - | - | **2** |
| `!contains Unrestricted` | - | 2 | - | - | **2** |
| `!startswith POWERSHELL.EXE  -C \` | - | 2 | - | - | **2** |
| `contains $` | - | 2 | - | - | **2** |
| `contains -split` | - | 2 | - | - | **2** |
| `contains >` | - | 2 | - | - | **2** |
| `contains @echo` | - | 2 | - | - | **2** |
| `contains encodedcommand` | - | 2 | - | - | **2** |
| `contains wget` | - | 2 | - | - | **2** |
| `startswith -q -s` | - | 2 | - | - | **2** |
| `has WebCache` | - | 2 | - | - | **2** |
| `has_any V01` | - | 2 | - | - | **2** |
| `has -base64` | - | 2 | - | - | **2** |
| `has -nosalt` | - | 2 | - | - | **2** |
| `has -out` | - | 2 | - | - | **2** |
| `has shadowcopy` | - | 2 | - | - | **2** |
| `has Set-MpPreference` | - | 2 | - | - | **2** |
| `!= msiexec.exe /V` | - | 1 | - | - | **1** |
| `has_any /exe` | - | 1 | - | - | **1** |
| `has_any out` | - | 1 | - | - | **1** |
| `has_any /bin/sh` | - | 1 | - | - | **1** |
| `has powershell.exe` | - | 1 | - | - | **1** |
| `has_all --approval-mode` | - | 1 | - | - | **1** |
| `has_any claude` | - | 1 | - | - | **1** |
| `has_all -ExecutionPolicy` | - | 1 | - | - | **1** |
| `has_all -WindowStyle` | - | 1 | - | - | **1** |
| `contains VSIxs` | - | 1 | - | - | **1** |
| `contains vsce-sign.exe` | - | 1 | - | - | **1** |
| `cmd.exe /c taskkill /im cmd.exe` | - | 1 | - | - | **1** |
| `startswith powershell.exe mshta.exe http` | - | 1 | - | - | **1** |
| `endswith cmd.exe /c SYSTEMINFO & TASKLIST` | - | 1 | - | - | **1** |
| `ps.exe -accepteula` | - | 1 | - | - | **1** |
| `contains abCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCc` | - | 1 | - | - | **1** |
| `endswith cyzfc.dat, PointFunctionCall` | - | 1 | - | - | **1** |
| `has -noni -ep bypass $` | - | 1 | - | - | **1** |
| `has .vbs /shell` | - | 1 | - | - | **1** |
| `!has Windows\\CCM\\` | - | 1 | - | - | **1** |
| `contains frombase64` | - | 1 | - | - | **1** |
| `has Dvr /go` | - | 1 | - | - | **1** |
| `has DisableIOAVProtection` | - | 1 | - | - | **1** |
| `contains -noni -ep bypass $zk=` | - | 1 | - | - | **1** |
| `contains https://www.jmj.com/personal/nauerthn_state_gov` | - | 1 | - | - | **1** |
| `contains }} -p` | - | 1 | - | - | **1** |
| `startswith -q -s {{` | - | 1 | - | - | **1** |
| `endswith ,dll_u` | - | 1 | - | - | **1** |
| `has -export dll_u` | - | 1 | - | - | **1** |
| `endswith localgroup administrators admin /add` | - | 1 | - | - | **1** |
| `has echo` | - | 1 | - | - | **1** |
| `contains theme0` | - | 1 | - | - | **1** |
| `has -p` | - | 1 | - | - | **1** |
| `contains New-MailboxExportRequest` | - | 1 | - | - | **1** |
| `contains Remove-MailboxExportRequest` | - | 1 | - | - | **1** |
| `contains EIKKEIKK` | - | 1 | - | - | **1** |
| `contains python` | - | 1 | - | - | **1** |
| `has bash -i >& /dev/tcp/` | - | 1 | - | - | **1** |
| `has 1` | - | 1 | - | - | **1** |
| `has UseLogonCredential` | - | 1 | - | - | **1** |
| `has WDigest` | - | 1 | - | - | **1** |
| `has dword` | - | 1 | - | - | **1** |
| `contains .class` | - | 1 | - | - | **1** |
| `has attrib +h +s +r` | - | 1 | - | - | **1** |
| `has_any apphelp.dll` | - | 1 | - | - | **1** |
| `endswith powercat.ps1` | - | 1 | - | - | **1** |
| `has http:` | - | 1 | - | - | **1** |
| `contains TVqQAAMAAAAEAAA` | - | 1 | - | - | **1** |
| `contains payload` | - | 1 | - | - | **1** |
| `contains targetip` | - | 1 | - | - | **1** |
| `contains targetport` | - | 1 | - | - | **1** |
| `contains verifybackdoor` | - | 1 | - | - | **1** |
| `contains .b64decode(` | - | 1 | - | - | **1** |
| `contains .decode(` | - | 1 | - | - | **1** |
| `contains .decode64(` | - | 1 | - | - | **1** |
| `contains base64 --decode` | - | 1 | - | - | **1** |
| `contains .jse` | - | 1 | - | - | **1** |
| `contains questd` | - | 1 | - | - | **1** |
| `has osascript -e do shell script \` | - | 1 | - | - | **1** |
| `has /tmp/e_` | - | 1 | - | - | **1** |
| `has base64` | - | 1 | - | - | **1** |
| `contains :\\recycler` | - | 1 | - | - | **1** |
| `contains /grant Everyone:F` | - | 1 | - | - | **1** |
| `contains /w` | - | 1 | - | - | **1** |
| `has /all` | - | 1 | - | - | **1** |
| `has /change` | - | 1 | - | - | **1** |
| `has /d` | - | 1 | - | - | **1** |
| `has /disable` | - | 1 | - | - | **1** |
| `has /quiet` | - | 1 | - | - | **1** |
| `has delete shadows` | - | 1 | - | - | **1** |
| `has -v 2` | - | 1 | - | - | **1** |
| `has -v 2.0` | - | 1 | - | - | **1** |
| `has -version 2` | - | 1 | - | - | **1** |
| `has -version 2.0` | - | 1 | - | - | **1** |
| `has E:javascript` | - | 1 | - | - | **1** |
| `contains $client = New-Object System.Net.Sockets.TCPClient` | - | 1 | - | - | **1** |
| `has_any cmd` | - | 1 | - | - | **1** |
| `contains ProgramData\\pst` | - | 1 | - | - | **1** |
| `contains Add-PSSnapin Microsoft.Exchange.Powershell.Snapin` | - | 1 | - | - | **1** |
| `contains HKLM` | - | 1 | - | - | **1** |
| `has --gpu-launcher` | - | 1 | - | - | **1** |
| `has key=clear` | - | 1 | - | - | **1** |
| `startswith netsh` | - | 1 | - | - | **1** |
| `has say \\\` | - | 1 | - | - | **1** |
| `has /mds` | - | 1 | - | - | **1** |
| `has /mhp` | - | 1 | - | - | **1** |
| `has /mnl` | - | 1 | - | - | **1** |
| `has /mnt` | - | 1 | - | - | **1** |
| `has bundlename=chromium` | - | 1 | - | - | **1** |
| `has rsf` | - | 1 | - | - | **1** |
| `contains ecosetup` | - | 1 | - | - | **1** |
| `contains highest` | - | 1 | - | - | **1** |
| `contains spsextserv.exe` | - | 1 | - | - | **1** |
| `contains /run` | - | 1 | - | - | **1** |
| `contains Windows Error Reporting` | - | 1 | - | - | **1** |
| `contains /fa` | - | 1 | - | - | **1** |
| `contains :\\windows\\installer` | - | 1 | - | - | **1** |
| `contains del` | - | 1 | - | - | **1** |
| `contains rmdir` | - | 1 | - | - | **1** |
| `has stop` | - | 1 | - | - | **1** |
| `contains 1` | - | 1 | - | - | **1** |
| `has EnableBDEWithNoTPM` | - | 1 | - | - | **1** |
| `has true` | - | 1 | - | - | **1** |
| `has_any temp` | - | 1 | - | - | **1** |
| `has HealthMailbox55x2yq` | - | 1 | - | - | **1** |
| `has_any New-Mailbox` | - | 1 | - | - | **1** |
| `has_all -command` | - | 1 | - | - | **1** |
| `has VMBlastSG` | - | 1 | - | - | **1** |
| `has REG_DWORD /d \` | - | 1 | - | - | **1** |
| `has_all reg` | - | 1 | - | - | **1** |
| `has path antivirusproduct get displayname` | - | 1 | - | - | **1** |
| `has service apparmor stop` | - | 1 | - | - | **1** |
| `has_all curl -fsSL` | - | 1 | - | - | **1** |
| `has_any cmd.exe` | - | 1 | - | - | **1** |

### ProcessIntegrityLevel

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `High` | - | 3 | - | - | **3** |

### ProcessTokenElevation

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `TokenElevationTypeFull` | - | 1 | - | - | **1** |

### ProcessVersionInfoCompanyName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has Action1` | - | 1 | - | - | **1** |
| `has_any AeroAdmin` | - | 1 | - | - | **1** |
| `has Ammyy` | - | 1 | - | - | **1** |
| `has_any anydesk software` | - | 1 | - | - | **1** |
| `has AOMEI` | - | 1 | - | - | **1** |
| `has Atera Networks` | - | 1 | - | - | **1** |
| `has AweRay` | - | 1 | - | - | **1** |
| `has_any Barracuda MSP` | - | 1 | - | - | **1** |
| `has_any BeyondTrust` | - | 1 | - | - | **1** |
| `has Google` | - | 1 | - | - | **1** |
| `has_any ConnectWise` | - | 1 | - | - | **1** |
| `has_any DameWare` | - | 1 | - | - | **1** |
| `has NCH Software` | - | 1 | - | - | **1** |
| `has Distant Software` | - | 1 | - | - | **1** |
| `has FleetDeck` | - | 1 | - | - | **1** |
| `has getscreen.me` | - | 1 | - | - | **1** |
| `has Enter Srl` | - | 1 | - | - | **1** |
| `has_any Xlab` | - | 1 | - | - | **1** |
| `has LogMeIn` | - | 1 | - | - | **1** |
| `has_any CloudBerry` | - | 1 | - | - | **1** |
| `has_any N-Able` | - | 1 | - | - | **1** |
| `has_any naverisk` | - | 1 | - | - | **1** |
| `has netsupport` | - | 1 | - | - | **1** |
| `has_any NinjaRMM` | - | 1 | - | - | **1** |
| `has Bravura Software LLC` | - | 1 | - | - | **1** |
| `has panorama9` | - | 1 | - | - | **1** |
| `has Parsec` | - | 1 | - | - | **1** |
| `has pcvisit software ag` | - | 1 | - | - | **1** |
| `has MMSoft Design` | - | 1 | - | - | **1** |
| `has realvnc` | - | 1 | - | - | **1** |
| `has www.donkz.nl` | - | 1 | - | - | **1** |
| `has idrive` | - | 1 | - | - | **1** |
| `has Remote Utilities` | - | 1 | - | - | **1** |
| `has RealVNC` | - | 1 | - | - | **1** |
| `has Projector Inc` | - | 1 | - | - | **1** |
| `has Krämer IT Solutions GmbH` | - | 1 | - | - | **1** |
| `has ShowMyPC` | - | 1 | - | - | **1** |
| `has SimpleHelp` | - | 1 | - | - | **1** |
| `has Splashtop` | - | 1 | - | - | **1** |
| `has NanoSystems` | - | 1 | - | - | **1** |
| `has Servably, Inc.` | - | 1 | - | - | **1** |
| `has_any AmidaWare` | - | 1 | - | - | **1** |
| `has TeamViewer` | - | 1 | - | - | **1** |
| `has TigerVNC` | - | 1 | - | - | **1** |
| `has GlavSoft` | - | 1 | - | - | **1** |
| `has DucFabulous` | - | 1 | - | - | **1** |
| `has XMReality` | - | 1 | - | - | **1** |
| `has Zoho` | - | 1 | - | - | **1** |

### ProcessVersionInfoFileDescription

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has DameWare` | - | 1 | - | - | **1** |

### ProcessVersionInfoOriginalFileName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has rdp.exe` | - | 1 | - | - | **1** |

### ProcessVersionInfoProductName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has Action1` | - | 1 | - | - | **1** |
| `has_any AeroAdmin` | - | 1 | - | - | **1** |
| `has Ammyy Admin` | - | 1 | - | - | **1** |
| `has anydesk` | - | 1 | - | - | **1** |
| `has AnyViewer` | - | 1 | - | - | **1** |
| `has AweSun` | - | 1 | - | - | **1** |
| `has Chrome Remote Desktop` | - | 1 | - | - | **1** |
| `has DameWare` | - | 1 | - | - | **1** |
| `has DesktopNow` | - | 1 | - | - | **1** |
| `has Distant Desktop` | - | 1 | - | - | **1** |
| `has FleetDeck` | - | 1 | - | - | **1** |
| `has getscreen.me` | - | 1 | - | - | **1** |
| `has Iperius Remote` | - | 1 | - | - | **1** |
| `has_any ISL Light` | - | 1 | - | - | **1** |
| `has_any LiteManager` | - | 1 | - | - | **1** |
| `has_any LogMeIn` | - | 1 | - | - | **1** |
| `has meshcentral` | - | 1 | - | - | **1** |
| `has mRemoteNG` | - | 1 | - | - | **1** |
| `has_any RMM` | - | 1 | - | - | **1** |
| `has NinjaRMM` | - | 1 | - | - | **1** |
| `has OptiTune` | - | 1 | - | - | **1** |
| `has panorama9` | - | 1 | - | - | **1** |
| `has Parsec` | - | 1 | - | - | **1** |
| `has pcvisit` | - | 1 | - | - | **1** |
| `has PDQConnectAgent` | - | 1 | - | - | **1** |
| `has Pulseway` | - | 1 | - | - | **1** |
| `has Remote Desktop Plus` | - | 1 | - | - | **1** |
| `has_any remotepc` | - | 1 | - | - | **1** |
| `has Remote Utilities` | - | 1 | - | - | **1** |
| `has rport` | - | 1 | - | - | **1** |
| `has rustdesk` | - | 1 | - | - | **1** |
| `has ScreenMeet` | - | 1 | - | - | **1** |
| `has_any ServerEye` | - | 1 | - | - | **1** |
| `has ShowMyPC` | - | 1 | - | - | **1** |
| `has SimpleHelp` | - | 1 | - | - | **1** |
| `has Splashtop` | - | 1 | - | - | **1** |
| `has SupRemo` | - | 1 | - | - | **1** |
| `has Syncro` | - | 1 | - | - | **1** |
| `has Tactical RMM` | - | 1 | - | - | **1** |
| `has TeamViewer` | - | 1 | - | - | **1** |
| `has TigerVNC` | - | 1 | - | - | **1** |
| `has TightVNC` | - | 1 | - | - | **1** |
| `has UltraViewer` | - | 1 | - | - | **1** |
| `has XMReality` | - | 1 | - | - | **1** |
| `has Zoho Assist` | - | 1 | - | - | **1** |
| `has rclone` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

