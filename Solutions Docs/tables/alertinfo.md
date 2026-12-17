# AlertInfo

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Alerts from Microsoft Defender for Endpoint, Microsoft Defender for Office 365, Microsoft Defender for Cloud Apps, and Microsoft Defender for Identity, including severity information and threat categorization

| Attribute | Value |
|:----------|:------|
| **Category** | Internal |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/alertinfo) |
| **Defender XDR Advanced Hunting Schema** | [View Documentation](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-alertinfo-table) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)

## Schema (13 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/alertinfo)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AlertId | string | Unique identifier for the alert. |
| AttackTechniques | string | MITRE ATT&CK techniques associated with the activity that triggered the alert. |
| Category | string | Type of threat indicator or breach activity identified by the alert. |
| DetectionSource | string | Detection technology or sensor that identified the notable component or activity. |
| ServiceSource | string | Product or service that provided the alert information. |
| Severity | string | Indicates the potential impact (high, medium, or low) of the threat indicator or breach activity identified by the alert. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Date and time (UTC) when the record was generated. |
| Title | string | Title of the alert. |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [AlertInfo Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/alertinfo)
- [AlertInfo Schema Reference (Defender XDR)](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-alertinfo-table)

## Solutions (13)

This table is used by the following solutions:

- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [Azure kubernetes Service](../solutions/azure-kubernetes-service.md)
- [DNS Essentials](../solutions/dns-essentials.md)
- [IoTOTThreatMonitoringwithDefenderforIoT](../solutions/iototthreatmonitoringwithdefenderforiot.md)
- [Microsoft Defender Threat Intelligence](../solutions/microsoft-defender-threat-intelligence.md)
- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)
- [Microsoft Defender for Cloud](../solutions/microsoft-defender-for-cloud.md)
- [Microsoft Defender for Cloud Apps](../solutions/microsoft-defender-for-cloud-apps.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [Web Shells Threat Protection](../solutions/web-shells-threat-protection.md)
- [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md)

---

## Content Items Using This Table (68)

### Analytic Rules (1)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):** `Title in "An active \,Echo command over pipe on localhost,Event log was cleared,File backups were deleted,Known attack framework activity was observed,Suspicious \,Suspicious decoded content,Suspicious process launch by Rundll32.exe,\,behavior was prevented,malware was detected"`

| Analytic Rule |
|:-------------|
| [Potential Ransomware activity related to Cobalt Strike](../content/microsoft-defender-xdr-potential-ransomware-activity-related-to-cobalt-strike-4bd9ce9d-8586-4beb-8fdb-bd018cacbe7d-af20888f.md) |

### ISOC Customer Detections (20)

**In solution [IoTOTThreatMonitoringwithDefenderforIoT](../solutions/iototthreatmonitoringwithdefenderforiot.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Denial of Service (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-denial-of-service-microsoft-defender-for-iot-xdr-e068187a-01f5-4737-bc13-25db4027b7ea-64c5b496.md) | `DetectionSource == "IoTSecurity"`<br>`Title == "Suspicion of Denial Of Service Attack"` |
| [Excessive Login Attempts (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-excessive-login-attempts-microsoft-defender-for-iot-xdr-f5217b4c-3f1f-4d89-b4f3-5d7581da1c1c-bed85b1d.md) | `DetectionSource == "IoTSecurity"`<br>`Title in "Excessive Login Attempts,Excessive Number of Sessions,Excessive SMB login attempts,Password Guessing Attempt Detected"` |
| [Firmware Updates (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-firmware-updates-microsoft-defender-for-iot-xdr-7cad4b66-5e83-4756-8de4-f21315ab1e77-62506a18.md) | `DetectionSource == "IoTSecurity"`<br>`Title has_any "Beckhoff Software Changed"` |
| [High bandwidth in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-high-bandwidth-in-the-network-microsoft-defender-for-iot-xdr-caa4665f-21fa-462d-bb31-92226e746c68-a173b636.md) | `DetectionSource == "IoTSecurity"`<br>`Title in "ARP Spoofing,Abnormal Traffic Bandwidth,Abnormal Traffic Bandwidth Between Devices,ICMP Flooding"` |
| [Illegal Function Codes for ICS traffic (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-illegal-function-codes-for-ics-traffic-microsoft-defender-fo-xdr-70be4a31-9d2b-433b-bdc7-da8928988069-ca4607b6.md) | `DetectionSource == "IoTSecurity"` |
| [Internet Access (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-internet-access-microsoft-defender-for-iot-xdr-9ff3b13b-287a-4ed0-8f6b-7e7b66cbbcbd-d3297536.md) | `DetectionSource == "IoTSecurity"`<br>`Title has "Internet"` |
| [Multiple scans in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-multiple-scans-in-the-network-microsoft-defender-for-iot-xdr-493916d5-a094-4bfa-bdd1-d983a063ea3d-1adb98ff.md) | `DetectionSource == "IoTSecurity"`<br>`Title has "Scan"` |
| [No traffic on Sensor Detected (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-no-traffic-on-sensor-detected-microsoft-defender-for-iot-xdr-208c3f5b-3ba2-49b5-9bca-c44e58cd5fd3-f6da75d9.md) | `DetectionSource == "IoTSecurity"`<br>`Title == "No Traffic Detected on Sensor Interface"` |
| [PLC Stop Command (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-plc-stop-command-microsoft-defender-for-iot-xdr-a7d3f642-15d8-4e83-99ee-83ca3352525d-4caf3da8.md) | `DetectionSource == "IoTSecurity"` |
| [PLC unsecure key state (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-plc-unsecure-key-state-microsoft-defender-for-iot-xdr-f9df500a-e2a4-4104-a517-dc1d85bb654f-a90fde40.md) | `DetectionSource == "IoTSecurity"`<br>`Title has "PLC Operating Mode Changed"` |
| [Suspicious malware found in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-suspicious-malware-found-in-the-network-microsoft-defender-f-xdr-6fb1acd5-356d-40f7-9b97-78d993c6a183-efdfeeaf.md) | `DetectionSource == "IoTSecurity"` |
| [Unauthorized DHCP configuration in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-unauthorized-dhcp-configuration-in-the-network-microsoft-def-xdr-c52ec521-9188-4a9e-a4cd-34a3dfbc3d27-fee9d6a9.md) | `DetectionSource == "IoTSecurity"`<br>`Title == "Device Failed to Receive a Dynamic IP Address"` |
| [Unauthorized PLC changes (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-unauthorized-plc-changes-microsoft-defender-for-iot-xdr-c2fb27c7-5f67-49c4-aaf3-d82934234a69-6df53ad0.md) | `DetectionSource == "IoTSecurity"` |
| [Unauthorized device in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-unauthorized-device-in-the-network-microsoft-defender-for-io-xdr-f4c71e55-6192-47ca-92e2-0856ae502a46-6b4d4b0a.md) | `DetectionSource == "IoTSecurity"`<br>`Title in "Abnormal usage of MAC Addresses,Field Device Discovered Unexpectedly,New Asset Detected,New LLDP Device Configuration"` |
| [Unauthorized remote access to the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-unauthorized-remote-access-to-the-network-microsoft-defender-xdr-1ff4fa3d-150b-4c87-b733-26c289af0d49-f9ce01bd.md) | `DetectionSource == "IoTSecurity"`<br>`Title == "Unauthorized SSH Access"` |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Insider Risk_High User Security Alert Correlations](../content/microsoftpurviewinsiderriskmanagement-insider-risk-high-user-security-alert-correlations-xdr-a4fb4255-f55b-4c24-b396-976ee075d406-ea1a4506.md) |  |
| [Insider Risk_High User Security Incidents Correlation](../content/microsoftpurviewinsiderriskmanagement-insider-risk-high-user-security-incidents-correlation-xdr-28a75d10-9b75-4192-9863-e452c3ad24db-2c337399.md) |  |
| [Insider Risk_Microsoft Purview Insider Risk Management Alert Observed](../content/microsoftpurviewinsiderriskmanagement-insider-risk-microsoft-purview-insider-risk-management-alert-o-xdr-69660e65-0e5c-4700-8b99-5caf59786606-4fb6b188.md) |  |

**In solution [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md):** `ServiceSource has "Azure Active Directory Identity Protection"`<br>`Severity == "High"`

| Content Item |
|:-------------|
| [User impersonation by Identity Protection alerts](../content/multi-cloud-attack-coverage-essentials-resource-abuse-user-impersonation-by-identity-protection-aler-xdr-11c3d541-5fa5-49df-8218-d1c98584473b-f894383e.md) |

**In solution [Web Shells Threat Protection](../solutions/web-shells-threat-protection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Malicious web application requests linked with Microsoft Defender for Endpoint (formerly Microsoft Defender ATP) alerts](../content/web-shells-threat-protection-malicious-web-application-requests-linked-with-microsoft-defender-for-e-xdr-fbfbf530-506b-49a4-81ad-4030885a195c-c6567603.md) |  |

### Hunting Queries (32)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Alerts Related to Log4j Vulnerability](../content/microsoft-defender-xdr-alerts-related-to-log4j-vulnerability-e7791695-c103-4d20-a75a-53e90788616b-ae157950.md) | `Title == "Suspicious script launched"` |
| [Devices with Log4j vulnerability alerts and additional other alert related context](../content/microsoft-defender-xdr-devices-with-log4j-vulnerability-alerts-and-additional-other-alert-related-contex-8fe88892-3a55-4220-9141-939a8e7a15c5-0d5237c7.md) |  |
| [Microsoft Teams chat initiated by a suspicious external user](../content/microsoft-defender-xdr-microsoft-teams-chat-initiated-by-a-suspicious-external-user-b8eb3e2e-0f95-458e-b6d1-fe36a0ee8310-2a289095.md) | `Title == "Microsoft Teams chat initiated by a suspicious external user"` |
| [Potential Ransomware activity related to Cobalt Strike](../content/microsoft-defender-xdr-potential-ransomware-activity-related-to-cobalt-strike-74cc0176-3900-440e-b179-45d6a957145a-62723a0f.md) | `Title in "An active \,Echo command over pipe on localhost,Event log was cleared,File backups were deleted,Known attack framework activity was observed,Suspicious \,Suspicious decoded content,Suspicious process launch by Rundll32.exe,\,behavior was prevented,malware was detected"` |
| [URL click on ZAP email](../content/microsoft-defender-xdr-url-click-on-zap-email-efe27064-6d35-4720-b7f5-e0326695613d-1ef7f440.md) | `Title contains "Email messages containing malicious URL removed after delivery"` |
| [URLClick details based on malicious URL click alert](../content/microsoft-defender-xdr-urlclick-details-based-on-malicious-url-click-alert-03e61096-20d0-46eb-b8e0-a507dd00a19f-7d8998d0.md) | `Title contains "Potentially malicious"` |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Alerts related to Log4j vulnerability](../content/github-only-alerts-related-to-log4j-vulnerability-ef76733a-86ab-4592-b341-64a4b369f4b7-22008ff5.md) | `Title == "Suspicious script launched"` |
| [Antivirus detections (1)](../content/github-only-antivirus-detections-1-05250700-5123-45be-826d-dd14c623fade-0bd2622d.md) | `Title contains "Defender AV detected"` |
| [Baseline Comparison](../content/github-only-baseline-comparison-4d17ae75-87e8-4272-9aec-16448b1430bc-6e7e6931.md) |  |
| [Cobalt Strike Lateral Movement](../content/github-only-cobalt-strike-lateral-movement-1212ae5c-43cc-4c17-bcbb-d23cf9ad3483-6573d950.md) | `Title in "File dropped`<br>`launched from remote location,Suspicious transfer of an executable file"` |
| [Devices with Log4j vulnerability alerts and additional other alert related context](../content/github-only-devices-with-log4j-vulnerability-alerts-and-additional-other-alert-related-context-f0f222ae-a6c9-4992-9fdb-4b1601da244c-7e659d00.md) |  |
| [Distribution from remote location](../content/github-only-distribution-from-remote-location-4e070afe-7a9b-4313-a964-c3168fffc1e2-3a8453c3.md) | `Title == "File dropped`<br>`launched from remote location"` |
| [Events surrounding alert (1)](../content/github-only-events-surrounding-alert-1-55a29d46-2cd5-44af-80aa-20d0ac4c86f8-fa59386c.md) |  |
| [Events surrounding alert (3)](../content/github-only-events-surrounding-alert-3-c4955324-02ff-46fa-a642-64952334482d-11006aac.md) |  |
| [ExploitGuardBlockOfficeChildProcess (1)](../content/github-only-exploitguardblockofficechildprocess-1-fed32a95-bba6-47a6-8519-8d2a2cee97f9-0998c1f7.md) |  |
| [ExploitGuardBlockOfficeChildProcess (3)](../content/github-only-exploitguardblockofficechildprocess-3-521f58f9-92b8-407b-9434-798a9f527b3c-86c63dc2.md) |  |
| [File Backup Deletion Alerts](../content/github-only-file-backup-deletion-alerts-21444f27-9184-45bf-a335-7b7169a56790-6fbb279e.md) | `Title == "File backups were deleted"` |
| [Gootkit File Delivery](../content/github-only-gootkit-file-delivery-11d725f5-93d8-4b34-a64f-bf8450cdb184-deb3f803.md) | `Title == "Suspected delivery of Gootkit malware"` |
| [Gootkit-malware](../content/github-only-gootkit-malware-c8796d76-9a84-4cc8-91b5-d01f882869d4-8f087754.md) | `Title == "Suspected delivery of Gootkit malware"` |
| [ImpersonatedUserFootprint](../content/github-only-impersonateduserfootprint-aeb65be9-7a40-409e-a227-56ebbcf33de4-ee8b7da4.md) | `ActionType == "LogonSuccess"` |
| [Microsoft Teams chat initiated by a suspicious external user](../content/github-only-microsoft-teams-chat-initiated-by-a-suspicious-external-user-8b88ecaf-88b3-4d70-814f-a55b96748ff5-5307d1cf.md) | `Title == "Microsoft Teams chat initiated by a suspicious external user"` |
| [Open email link](../content/github-only-open-email-link-67be3fdd-6942-45f8-8663-d825b61d1ab9-581f8253.md) |  |
| [Potential ransomware activity related to Cobalt Strike](../content/github-only-potential-ransomware-activity-related-to-cobalt-strike-95db9b9c-7a12-4c0b-85c8-1c54f67c5ac7-3e03f975.md) | `Title in "An active \,Echo command over pipe on localhost,Event log was cleared,File backups were deleted,Known attack framework activity was observed,Suspicious \,Suspicious decoded content,Suspicious process launch by Rundll32.exe,\,behavior was prevented,malware was detected"` |
| [Ransomware hits healthcare - Backup deletion](../content/github-only-ransomware-hits-healthcare-backup-deletion-b0188e2d-734d-4d54-8e70-c4157a195bb1-839b41cd.md) | `Title == "File backups were deleted"` |
| [Ransomware hits healthcare - Possible compromised accounts](../content/github-only-ransomware-hits-healthcare-possible-compromised-accounts-f4506828-36f5-4668-8203-de062963be63-3aa55254.md) | `Title in "Event log was cleared,File backups were deleted,Suspicious decoded content,malware was detected"` |
| [Sticky Keys](../content/github-only-sticky-keys-3c82774a-df78-44eb-9ab3-13ef37c63ae4-282aa16f.md) | `Title == "Sticky Keys binary hijack detected"` |
| [SuspiciousUrlClicked](../content/github-only-suspiciousurlclicked-959f8d6a-53b8-488f-a628-999b3410702e-9def1dab.md) | `ActionType == "BrowserLaunchedToOpenUrl"` |
| [URL click on ZAP email](../content/github-only-url-click-on-zap-email-efe27064-6d35-4720-b7f5-e0326695613d-2bbd70d9.md) | `Title contains "Email messages containing malicious URL removed after delivery"` |
| [URLClick details based on malicious URL click alert](../content/github-only-urlclick-details-based-on-malicious-url-click-alert-03e61096-20d0-46eb-b8e0-a507dd00a19f-8acf46eb.md) | `Title contains "Potentially malicious"` |
| [backup-deletion](../content/github-only-backup-deletion-1df2054c-5c63-4a2c-943b-0069af45bd38-2c1d187c.md) | `Title == "File backups were deleted"` |
| [cobalt-strike](../content/github-only-cobalt-strike-0a6e58fa-0689-418e-b05c-758c41664081-42d4a357.md) | `Title in "Event log was cleared,File backups were deleted,Suspicious decoded content,\,malware was detected"` |
| [identify-accounts-logged-on-to-endpoints-affected-by-cobalt-strike](../content/github-only-identify-accounts-logged-on-to-endpoints-affected-by-cobalt-strike-28558a10-d431-443b-886d-543a5b5d1871-a8644f1f.md) | `Title in "Event log was cleared,File backups were deleted,Suspicious decoded content,\,malware was detected"` |

### Workbooks (2)

**GitHub Only:** `ActionType in "Add member to role,Add user,InteractiveLogon,LogonSuccess,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"`

| Workbook |
|:-------------|
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) |

### ISOC Workbooks (13)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Log4j Impact Assessment](../content/apache-log4j-vulnerability-detection-log4j-impact-assessment-6bd361fd-a4c7-5e05-877f-07d078873daf-e9aea898.md) |  |

**In solution [Azure kubernetes Service](../solutions/azure-kubernetes-service.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Azure Kubernetes Service (AKS) Security](../content/azure-kubernetes-service-azure-kubernetes-service-aks-security-4aff05e1-468f-510c-b59c-bf92d239534b-998377bb.md) |  |

**In solution [DNS Essentials](../solutions/dns-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [DNS Essentials Workbook](../content/dns-essentials-dns-essentials-workbook-3723d634-8e30-59ff-af78-28d5c00ced0d-a073f454.md) |  |

**In solution [IoTOTThreatMonitoringwithDefenderforIoT](../solutions/iototthreatmonitoringwithdefenderforiot.md):** `Severity in "High,Low,Medium"`<br>`Title contains "(MDIoT)"`

| Content Item |
|:-------------|
| [Microsoft Defender for IoT](../content/iototthreatmonitoringwithdefenderforiot-microsoft-defender-for-iot-1bf426e1-3fa6-5bf2-bd37-ae32dbaeacc0-032062a4.md) |

**In solution [Microsoft Defender Threat Intelligence](../solutions/microsoft-defender-threat-intelligence.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Threat Intelligence](../content/microsoft-defender-threat-intelligence-threat-intelligence-cdcb223e-111c-5b0a-9cd6-897300a99102-8d235327.md) |  |

**In solution [Microsoft Defender for Cloud](../solutions/microsoft-defender-for-cloud.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Log4j Vulnerability Investigation](../content/microsoft-defender-for-cloud-log4j-vulnerability-investigation-75227e84-ede4-5ec9-8fef-019b27905590-79b0a718.md) |  |

**In solution [Microsoft Defender for Cloud Apps](../solutions/microsoft-defender-for-cloud-apps.md):** `ServiceSource in "Microsoft Cloud App Security,Microsoft Defender for Cloud Apps,Microsoft Sentinel"`

| Content Item |
|:-------------|
| [Microsoft Cloud App Security - discovery logs](../content/microsoft-defender-for-cloud-apps-microsoft-cloud-app-security-discovery-logs-1627240b-1542-5b7b-8dd3-1b77b712b5f5-6c822a01.md) |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [AnomaliesVisulization](../content/soc-handbook-anomaliesvisulization-3fd46ee4-5c63-5663-8854-640a0ccd17ed-1994ad69.md) |  |
| [IntSights IOC Workbook](../content/soc-handbook-intsights-ioc-workbook-d0cabaee-17fa-5286-ac03-1b2c87bcd9af-ccd05c2a.md) |  |
| [MITRE ATT&CK Workbook](../content/soc-handbook-mitre-att&ck-workbook-2c6448ee-ca09-5df8-a77f-daf66b0d7e80-e6488a6c.md) | `AttackTechniques has "DefenseEvasion"`<br>`AttackTechniques has "Execution"`<br>`AttackTechniques has "InitialAccess"`<br>`AttackTechniques has "Persistence"`<br>`AttackTechniques has "PrivilegeEscalation"`<br>`AttackTechniques has "Reconnaissance"`<br>`AttackTechniques has "ResourceDevelopment"` |
| [Security Alerts](../content/soc-handbook-security-alerts-3605f837-318a-54b7-b465-bafd7374a7b0-c28b03f0.md) |  |
| [Security Operations Efficiency](../content/soc-handbook-security-operations-efficiency-527ca25c-ae98-5e60-aae1-71920771966e-7ad520ec.md) |  |

**In solution [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md):** `Title has "VPN"`

| Content Item |
|:-------------|
| [Zscaler Private Access (ZPA)](../content/zscaler-private-access-zpa-zscaler-private-access-zpa-2e550322-63c4-5a6e-8547-980aad2b23e0-e8c00a49.md) |

## Selection Criteria Summary (33 criteria, 47 total references)

References by type: 0 connectors, 47 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `DetectionSource == "IoTSecurity"` | - | 4 | - | - | **4** |
| `Title in "An active \,Echo command over pipe on localhost,Event log was cleared,File backups were deleted,Known attack framework activity was observed,Suspicious \,Suspicious decoded content,Suspicious process launch by Rundll32.exe,\,behavior was prevented,malware was detected"` | - | 3 | - | - | **3** |
| `Title == "File backups were deleted"` | - | 3 | - | - | **3** |
| `Title == "Microsoft Teams chat initiated by a suspicious external user"` | - | 2 | - | - | **2** |
| `Title contains "Email messages containing malicious URL removed after delivery"` | - | 2 | - | - | **2** |
| `Title contains "Potentially malicious"` | - | 2 | - | - | **2** |
| `Title == "Suspicious script launched"` | - | 2 | - | - | **2** |
| `Title in "Event log was cleared,File backups were deleted,Suspicious decoded content,\,malware was detected"` | - | 2 | - | - | **2** |
| `Title == "Suspected delivery of Gootkit malware"` | - | 2 | - | - | **2** |
| `ActionType in "Add member to role,Add user,InteractiveLogon,LogonSuccess,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"` | - | 2 | - | - | **2** |
| `DetectionSource == "IoTSecurity"`<br>`Title == "Suspicion of Denial Of Service Attack"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title in "Excessive Login Attempts,Excessive Number of Sessions,Excessive SMB login attempts,Password Guessing Attempt Detected"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title has_any "Beckhoff Software Changed"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title in "ARP Spoofing,Abnormal Traffic Bandwidth,Abnormal Traffic Bandwidth Between Devices,ICMP Flooding"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title == "No Traffic Detected on Sensor Interface"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title has "PLC Operating Mode Changed"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title has "Internet"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title has "Scan"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title in "Abnormal usage of MAC Addresses,Field Device Discovered Unexpectedly,New Asset Detected,New LLDP Device Configuration"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title == "Device Failed to Receive a Dynamic IP Address"` | - | 1 | - | - | **1** |
| `DetectionSource == "IoTSecurity"`<br>`Title == "Unauthorized SSH Access"` | - | 1 | - | - | **1** |
| `ServiceSource has "Azure Active Directory Identity Protection"`<br>`Severity == "High"` | - | 1 | - | - | **1** |
| `Title in "Event log was cleared,File backups were deleted,Suspicious decoded content,malware was detected"` | - | 1 | - | - | **1** |
| `ActionType == "BrowserLaunchedToOpenUrl"` | - | 1 | - | - | **1** |
| `ActionType == "LogonSuccess"` | - | 1 | - | - | **1** |
| `Title contains "Defender AV detected"` | - | 1 | - | - | **1** |
| `Title == "File dropped`<br>`launched from remote location"` | - | 1 | - | - | **1** |
| `Title == "Sticky Keys binary hijack detected"` | - | 1 | - | - | **1** |
| `Title in "File dropped`<br>`launched from remote location,Suspicious transfer of an executable file"` | - | 1 | - | - | **1** |
| `Severity in "High,Low,Medium"`<br>`Title contains "(MDIoT)"` | - | 1 | - | - | **1** |
| `ServiceSource in "Microsoft Cloud App Security,Microsoft Defender for Cloud Apps,Microsoft Sentinel"` | - | 1 | - | - | **1** |
| `AttackTechniques has "DefenseEvasion"`<br>`AttackTechniques has "Execution"`<br>`AttackTechniques has "InitialAccess"`<br>`AttackTechniques has "Persistence"`<br>`AttackTechniques has "PrivilegeEscalation"`<br>`AttackTechniques has "Reconnaissance"`<br>`AttackTechniques has "ResourceDevelopment"` | - | 1 | - | - | **1** |
| `Title has "VPN"` | - | 1 | - | - | **1** |
| **Total** | **0** | **47** | **0** | **0** | **47** |

### ActionType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `LogonSuccess` | - | 3 | - | - | **3** |
| `Add member to role` | - | 2 | - | - | **2** |
| `Add user` | - | 2 | - | - | **2** |
| `InteractiveLogon` | - | 2 | - | - | **2** |
| `RemoteInteractiveLogon` | - | 2 | - | - | **2** |
| `Reset user password` | - | 2 | - | - | **2** |
| `ResourceAccess` | - | 2 | - | - | **2** |
| `Sign-in` | - | 2 | - | - | **2** |
| `Update user` | - | 2 | - | - | **2** |
| `BrowserLaunchedToOpenUrl` | - | 1 | - | - | **1** |

### AttackTechniques

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has DefenseEvasion` | - | 1 | - | - | **1** |
| `has Execution` | - | 1 | - | - | **1** |
| `has InitialAccess` | - | 1 | - | - | **1** |
| `has Persistence` | - | 1 | - | - | **1** |
| `has PrivilegeEscalation` | - | 1 | - | - | **1** |
| `has Reconnaissance` | - | 1 | - | - | **1** |
| `has ResourceDevelopment` | - | 1 | - | - | **1** |

### DetectionSource

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `IoTSecurity` | - | 15 | - | - | **15** |

### ServiceSource

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has Azure Active Directory Identity Protection` | - | 1 | - | - | **1** |
| `Microsoft Cloud App Security` | - | 1 | - | - | **1** |
| `Microsoft Defender for Cloud Apps` | - | 1 | - | - | **1** |
| `Microsoft Sentinel` | - | 1 | - | - | **1** |

### Severity

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `High` | - | 2 | - | - | **2** |
| `Low` | - | 1 | - | - | **1** |
| `Medium` | - | 1 | - | - | **1** |

### Title

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `File backups were deleted` | - | 9 | - | - | **9** |
| `Event log was cleared` | - | 6 | - | - | **6** |
| `Suspicious decoded content` | - | 6 | - | - | **6** |
| `malware was detected` | - | 6 | - | - | **6** |
| `\` | - | 5 | - | - | **5** |
| `An active \` | - | 3 | - | - | **3** |
| `Echo command over pipe on localhost` | - | 3 | - | - | **3** |
| `Known attack framework activity was observed` | - | 3 | - | - | **3** |
| `Suspicious \` | - | 3 | - | - | **3** |
| `Suspicious process launch by Rundll32.exe` | - | 3 | - | - | **3** |
| `behavior was prevented` | - | 3 | - | - | **3** |
| `Microsoft Teams chat initiated by a suspicious external user` | - | 2 | - | - | **2** |
| `contains Email messages containing malicious URL removed after delivery` | - | 2 | - | - | **2** |
| `contains Potentially malicious` | - | 2 | - | - | **2** |
| `Suspicious script launched` | - | 2 | - | - | **2** |
| `Suspected delivery of Gootkit malware` | - | 2 | - | - | **2** |
| `File dropped` | - | 2 | - | - | **2** |
| `Suspicion of Denial Of Service Attack` | - | 1 | - | - | **1** |
| `Excessive Login Attempts` | - | 1 | - | - | **1** |
| `Excessive Number of Sessions` | - | 1 | - | - | **1** |
| `Excessive SMB login attempts` | - | 1 | - | - | **1** |
| `Password Guessing Attempt Detected` | - | 1 | - | - | **1** |
| `has_any Beckhoff Software Changed` | - | 1 | - | - | **1** |
| `ARP Spoofing` | - | 1 | - | - | **1** |
| `Abnormal Traffic Bandwidth` | - | 1 | - | - | **1** |
| `Abnormal Traffic Bandwidth Between Devices` | - | 1 | - | - | **1** |
| `ICMP Flooding` | - | 1 | - | - | **1** |
| `No Traffic Detected on Sensor Interface` | - | 1 | - | - | **1** |
| `has PLC Operating Mode Changed` | - | 1 | - | - | **1** |
| `has Internet` | - | 1 | - | - | **1** |
| `has Scan` | - | 1 | - | - | **1** |
| `Abnormal usage of MAC Addresses` | - | 1 | - | - | **1** |
| `Field Device Discovered Unexpectedly` | - | 1 | - | - | **1** |
| `New Asset Detected` | - | 1 | - | - | **1** |
| `New LLDP Device Configuration` | - | 1 | - | - | **1** |
| `Device Failed to Receive a Dynamic IP Address` | - | 1 | - | - | **1** |
| `Unauthorized SSH Access` | - | 1 | - | - | **1** |
| `contains Defender AV detected` | - | 1 | - | - | **1** |
| `Sticky Keys binary hijack detected` | - | 1 | - | - | **1** |
| `contains (MDIoT)` | - | 1 | - | - | **1** |
| `has VPN` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

