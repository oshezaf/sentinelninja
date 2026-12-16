# SecurityAlert

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for SecurityAlert table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Internal |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityalert) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Additional Information](#additional-information)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)
- [Resource Types](#resource-types)

## Schema (35 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityalert)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AlertLink | string |  |
| AlertName | string |  |
| AlertSeverity | string |  |
| AlertType | string |  |
| CompromisedEntity | string |  |
| ConfidenceLevel | string |  |
| ConfidenceScore | real |  |
| Description | string |  |
| DisplayName | string |  |
| EndTime | datetime |  |
| Entities | string |  |
| ExtendedLinks | string |  |
| ExtendedProperties | string |  |
| IsIncident | bool |  |
| ProcessingEndTime | datetime |  |
| ProductComponentName | string |  |
| ProductName | string |  |
| ProviderName | string |  |
| RemediationSteps | string |  |
| ResourceId | string |  |
| SourceComputerId | string |  |
| StartTime | datetime |  |
| Status | string |  |
| SubTechniques | string |  |
| SystemAlertId | string |  |
| Tactics | string |  |
| Techniques | string |  |
| TimeGenerated | datetime |  |
| Type | string | The name of the table |
| VendorName | string |  |
| VendorOriginalId | string |  |
| WorkspaceResourceGroup | string |  |
| WorkspaceSubscriptionId | string |  |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [SecurityAlert Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityalert)
- [SecurityAlert Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/security-alert-schema)

## Additional Information

📖 **Related Documentation:** [Security alert schema reference](https://learn.microsoft.com/azure/sentinel/security-alert-schema) - Describes the SecurityAlert table schema and field definitions

## Solutions (57)

This table is used by the following solutions:

- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [Azure Key Vault](../solutions/azure-key-vault.md)
- [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md)
- [Azure kubernetes Service](../solutions/azure-kubernetes-service.md)
- [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md)
- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [Censys](../solutions/censys.md)
- [Cloud Identity Threat Protection Essentials](../solutions/cloud-identity-threat-protection-essentials.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)
- [DNS Essentials](../solutions/dns-essentials.md)
- [DORA Compliance](../solutions/dora-compliance.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [Dragos](../solutions/dragos.md)
- [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)
- [Dynatrace](../solutions/dynatrace.md)
- [Elliot by Vision](../solutions/elliot-by-vision.md)
- [ExtraHop](../solutions/extrahop.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md)
- [HIPAA Compliance](../solutions/hipaa-compliance.md)
- [Infoblox](../solutions/infoblox.md)
- [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md)
- [IoTOTThreatMonitoringwithDefenderforIoT](../solutions/iototthreatmonitoringwithdefenderforiot.md)
- [Legacy IOC based Threat Protection](../solutions/legacy-ioc-based-threat-protection.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Microsoft Active Directory Tier Model](../solutions/microsoft-active-directory-tier-model.md)
- [Microsoft Business Applications](../solutions/microsoft-business-applications.md)
- [Microsoft Defender Threat Intelligence](../solutions/microsoft-defender-threat-intelligence.md)
- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)
- [Microsoft Defender for Cloud](../solutions/microsoft-defender-for-cloud.md)
- [Microsoft Defender for Cloud Apps](../solutions/microsoft-defender-for-cloud-apps.md)
- [Microsoft Entra ID Protection](../solutions/microsoft-entra-id-protection.md)
- [MicrosoftDefenderForEndpoint](../solutions/microsoftdefenderforendpoint.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [Network Session Essentials](../solutions/network-session-essentials.md)
- [PolySwarm](../solutions/polyswarm.md)
- [ReversingLabs](../solutions/reversinglabs.md)
- [SAP BTP](../solutions/sap-btp.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SentinelSOARessentials](../solutions/sentinelsoaressentials.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [ThreatAnalysis&Response](../solutions/threatanalysis&response.md)
- [ThreatConnect](../solutions/threatconnect.md)
- [Vectra XDR](../solutions/vectra-xdr.md)
- [Web Session Essentials](../solutions/web-session-essentials.md)
- [Web Shells Threat Protection](../solutions/web-shells-threat-protection.md)
- [WhoisXML API](../solutions/whoisxml-api.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)
- [Zinc Open Source](../solutions/zinc-open-source.md)
- [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md)

---

## Content Items Using This Table (220)

### Analytic Rules (63)

**In solution [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md):** `ProviderName == "IPC"`

| Analytic Rule |
|:-------------|
| [Azure DevOps Pipeline modified by a new user](../content/azuredevopsauditing-azure-devops-pipeline-modified-by-a-new-user-155e9134-d5ad-4a6f-88f3-99c220040b66-1f2f0f72.md) |

**In solution [Dragos](../solutions/dragos.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Dragos Notifications](../content/dragos-dragos-notifications-9a74fe72-4c21-4ac5-80d9-37434e809721-264e8545.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):** `AlertName startswith "Vision"`

| Analytic Rule |
|:-------------|
| [Vision - DNS resolution of flagged domain (ASIM DNS)](../content/elliot-by-vision-vision-dns-resolution-of-flagged-domain-asim-dns-57b8111f-0f79-4c3f-b43d-df647336b036-dcce7ad2.md) |
| [Vision - network contact with flagged infrastructure (ASIM Network Session)](../content/elliot-by-vision-vision-network-contact-with-flagged-infrastructure-asim-network-session-3e74924a-c54c-4128-8f61-d59acfaf7a79-9478b0af.md) |
| [Vision - sign-in from flagged infrastructure (Entra ID)](../content/elliot-by-vision-vision-sign-in-from-flagged-infrastructure-entra-id-7a0bc7b1-5e64-4594-bde2-aafa4df4d807-cbeeb12c.md) |

**In solution [IoTOTThreatMonitoringwithDefenderforIoT](../solutions/iototthreatmonitoringwithdefenderforiot.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Denial of Service (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-denial-of-service-microsoft-defender-for-iot-e068187a-01f5-4737-bc13-25db4027b7ea-d30730fd.md) | `AlertName == "Suspicion of Denial Of Service Attack"`<br>`ProviderName == "IoTSecurity"` |
| [Excessive Login Attempts (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-excessive-login-attempts-microsoft-defender-for-iot-f5217b4c-3f1f-4d89-b4f3-5d7581da1c1c-69d7913b.md) | `AlertName in "Excessive Login Attempts,Excessive Number of Sessions,Excessive SMB login attempts,Password Guessing Attempt Detected"`<br>`ProviderName == "IoTSecurity"` |
| [Firmware Updates (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-firmware-updates-microsoft-defender-for-iot-7cad4b66-5e83-4756-8de4-f21315ab1e77-3b526082.md) | `AlertName has_any "Beckhoff Software Changed"`<br>`ProviderName == "IoTSecurity"` |
| [High bandwidth in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-high-bandwidth-in-the-network-microsoft-defender-for-iot-caa4665f-21fa-462d-bb31-92226e746c68-b6499206.md) | `AlertName in "ARP Spoofing,Abnormal Traffic Bandwidth,Abnormal Traffic Bandwidth Between Devices,ICMP Flooding"`<br>`ProviderName == "IoTSecurity"` |
| [Illegal Function Codes for ICS traffic (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-illegal-function-codes-for-ics-traffic-microsoft-defender-for-io-70be4a31-9d2b-433b-bdc7-da8928988069-a9b23f60.md) | `ProviderName == "IoTSecurity"` |
| [Internet Access (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-internet-access-microsoft-defender-for-iot-9ff3b13b-287a-4ed0-8f6b-7e7b66cbbcbd-e6f35abc.md) | `AlertName has "Internet"`<br>`ProviderName == "IoTSecurity"` |
| [Multiple scans in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-multiple-scans-in-the-network-microsoft-defender-for-iot-493916d5-a094-4bfa-bdd1-d983a063ea3d-caac186a.md) | `AlertName has "Scan"`<br>`ProviderName == "IoTSecurity"` |
| [No traffic on Sensor Detected (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-no-traffic-on-sensor-detected-microsoft-defender-for-iot-208c3f5b-3ba2-49b5-9bca-c44e58cd5fd3-d7b2b3ed.md) | `AlertName == "No Traffic Detected on Sensor Interface"`<br>`ProviderName == "IoTSecurity"` |
| [PLC Stop Command (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-plc-stop-command-microsoft-defender-for-iot-a7d3f642-15d8-4e83-99ee-83ca3352525d-8e009448.md) | `ProviderName == "IoTSecurity"` |
| [PLC unsecure key state (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-plc-unsecure-key-state-microsoft-defender-for-iot-f9df500a-e2a4-4104-a517-dc1d85bb654f-78ea192f.md) | `AlertName has "PLC Operating Mode Changed"`<br>`ProviderName == "IoTSecurity"` |
| [Suspicious malware found in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-suspicious-malware-found-in-the-network-microsoft-defender-for-i-6fb1acd5-356d-40f7-9b97-78d993c6a183-8e31acda.md) | `ProviderName == "IoTSecurity"` |
| [Unauthorized DHCP configuration in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-unauthorized-dhcp-configuration-in-the-network-microsoft-defende-c52ec521-9188-4a9e-a4cd-34a3dfbc3d27-dbbcfa22.md) | `AlertName == "Device Failed to Receive a Dynamic IP Address"`<br>`ProviderName == "IoTSecurity"` |
| [Unauthorized PLC changes (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-unauthorized-plc-changes-microsoft-defender-for-iot-c2fb27c7-5f67-49c4-aaf3-d82934234a69-06e12e1b.md) | `ProviderName == "IoTSecurity"` |
| [Unauthorized device in the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-unauthorized-device-in-the-network-microsoft-defender-for-iot-f4c71e55-6192-47ca-92e2-0856ae502a46-c1fb4a17.md) | `AlertName in "Abnormal usage of MAC Addresses,Field Device Discovered Unexpectedly,New Asset Detected,New LLDP Device Configuration"`<br>`ProviderName == "IoTSecurity"` |
| [Unauthorized remote access to the network (Microsoft Defender for IoT)](../content/iototthreatmonitoringwithdefenderforiot-unauthorized-remote-access-to-the-network-microsoft-defender-for-1ff4fa3d-150b-4c87-b733-26c289af0d49-1d4743ff.md) | `AlertName == "Unauthorized SSH Access"`<br>`ProviderName == "IoTSecurity"` |

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):** `AlertName !has "not blocked within"`<br>`AlertName startswith "Malanta"`

| Analytic Rule |
|:-------------|
| [Malanta - IoPA contact not blocked within 24 hours](../content/malanta-pre-attack-intelligence-&-prevention-malanta-iopa-contact-not-blocked-within-24-hours-0f74d49b-3623-4aec-958d-21792b341bb9-43a83ae2.md) |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Guest user exfiltration following Power Platform defense impairment](../content/microsoft-business-applications-dataverse-guest-user-exfiltration-following-power-platform-defense-impai-39efbf4b-b347-4cc7-895e-99a868bf29ea-f29caf4d.md) |  |
| [Dataverse - Suspicious use of TDS endpoint](../content/microsoft-business-applications-dataverse-suspicious-use-of-tds-endpoint-d875af10-6bb9-4d6a-a6e4-78439a98bf4b-79440ea8.md) | `Entities has "Type"` |
| [Dataverse - Terminated employee exfiltration over email](../content/microsoft-business-applications-dataverse-terminated-employee-exfiltration-over-email-de039242-47e0-43fa-84d7-b6be24305349-d5733918.md) |  |
| [Power Apps - Multiple users access a malicious link after launching new app](../content/microsoft-business-applications-power-apps-multiple-users-access-a-malicious-link-after-launching-new-ap-4bd7e93a-0646-4e02-8dcb-aa16d16618f4-45705870.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [AV detections related to SpringShell Vulnerability](../content/microsoft-defender-xdr-av-detections-related-to-springshell-vulnerability-3bd33158-3f0b-47e3-a50f-7c20a1b88038-091061ce.md) |  |
| [AV detections related to Tarrask malware](../content/microsoft-defender-xdr-av-detections-related-to-tarrask-malware-1785d372-b9fe-4283-96a6-3a1d83cabfd1-8b612d87.md) |  |
| [AV detections related to Ukraine threats](../content/microsoft-defender-xdr-av-detections-related-to-ukraine-threats-b6685757-3ed1-4b05-a5bd-2cacadc86c2a-396e651e.md) | `ProviderName == "MDATP"` |

**In solution [Microsoft Defender for Cloud](../solutions/microsoft-defender-for-cloud.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Detect CoreBackUp Deletion Activity from related Security Alerts](../content/microsoft-defender-for-cloud-detect-corebackup-deletion-activity-from-related-security-alerts-011c84d8-85f0-4370-b864-24c13455aa94-595b66d7.md) |  |

**In solution [Microsoft Defender for Cloud Apps](../solutions/microsoft-defender-for-cloud-apps.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Linked Malicious Storage Artifacts](../content/microsoft-defender-for-cloud-apps-linked-malicious-storage-artifacts-b9e3b9f8-a406-4151-9891-e5ff1ddd8c1d-6de5b72c.md) |  |

**In solution [Microsoft Entra ID Protection](../solutions/microsoft-entra-id-protection.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Correlate Unfamiliar sign-in properties & atypical travel alerts](../content/microsoft-entra-id-protection-correlate-unfamiliar-sign-in-properties-&-atypical-travel-alerts-a3df4a32-4805-4c6d-8699-f3c888af2f67-965fe5ef.md) |  |

**In solution [MicrosoftDefenderForEndpoint](../solutions/microsoftdefenderforendpoint.md):** `ProviderName == "MDATP"`

| Analytic Rule |
|:-------------|
| [Aqua Blizzard AV hits - Feb 2022](../content/microsoftdefenderforendpoint-aqua-blizzard-av-hits-feb-2022-18dbdc22-b69f-4109-9e39-723d9465f45f-f3ce8313.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Insider Risk_High User Security Alert Correlations](../content/microsoftpurviewinsiderriskmanagement-insider-risk-high-user-security-alert-correlations-a4fb4255-f55b-4c24-b396-976ee075d406-d76ca4d2.md) |  |
| [Insider Risk_Microsoft Purview Insider Risk Management Alert Observed](../content/microsoftpurviewinsiderriskmanagement-insider-risk-microsoft-purview-insider-risk-management-alert-obser-69660e65-0e5c-4700-8b99-5caf59786606-3217bb57.md) | `ProductName == "Microsoft 365 Insider Risk Management"` |

**In solution [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cross-Cloud Suspicious user activity observed in GCP Envourment](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-suspicious-user-activity-observed-in-g-58e306fe-1c49-4b8f-9b0e-15f25e8f0cd7-36b1a06d.md) | `ProductName !in "Azure Sentinel"` |
| [Successful AWS Console Login from IP Address Observed Conducting Password Spray](../content/multi-cloud-attack-coverage-essentials-resource-abuse-successful-aws-console-login-from-ip-address-obser-188db479-d50a-4a9c-a041-644bae347d1f-57aa98e4.md) | `AlertName in "Multiple failed user log on attempts to an app,Password Spray"`<br>`ProductName in "Azure Active Directory Identity Protection,Microsoft Cloud App Security"` |
| [Suspicious AWS console logins by credential access alerts](../content/multi-cloud-attack-coverage-essentials-resource-abuse-suspicious-aws-console-logins-by-credential-access-b51fe620-62ad-4ed2-9d40-5c97c0a8231f-dbe5a529.md) | `AlertSeverity == "High"`<br>`ProductName in "Azure Active Directory,Azure Active Directory Identity Protection,Microsoft 365 Defender,Microsoft Cloud App Security,Microsoft Defender ATP,Microsoft Defender Advanced Threat Protection"`<br>`Tactics in "CredentialAccess,InitialAccess"` |
| [User impersonation by Identity Protection alerts](../content/multi-cloud-attack-coverage-essentials-resource-abuse-user-impersonation-by-identity-protection-alerts-11c3d541-5fa5-49df-8218-d1c98584473b-06b1ea41.md) | `AlertSeverity == "High"`<br>`ProductName has "Azure Active Directory Identity Protection"` |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map URL Entity to SecurityAlert Data](../content/threat-intelligence-ti-map-url-entity-to-securityalert-data-f30a47c1-65fb-42b1-a7f4-00941c12550b-d5b8e27a.md) |  |
| [TI map Domain entity to SecurityAlert](../content/threat-intelligence-ti-map-domain-entity-to-securityalert-87890d78-3e05-43ec-9ab9-ba32f4e01250-cbcbd86c.md) |  |
| [TI map Email entity to SecurityAlert](../content/threat-intelligence-ti-map-email-entity-to-securityalert-a2e36ce0-da4d-4b6e-88c6-4e40161c5bfc-2cc60265.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Domain entity to SecurityAlert](../content/threat-intelligence-new-ti-map-domain-entity-to-securityalert-df88b403-1cb9-49ea-a43d-b6613051cf7f-3e490430.md) |  |
| [TI Map Email entity to SecurityAlert](../content/threat-intelligence-new-ti-map-email-entity-to-securityalert-4b451ade-ed28-48e2-8fe7-60ae83ab2fa5-64339c70.md) |  |
| [TI Map URL Entity to SecurityAlert Data](../content/threat-intelligence-new-ti-map-url-entity-to-securityalert-data-3b6bdb38-93c5-452f-ab3a-97a3d1320d16-46a3b027.md) |  |

**In solution [Web Shells Threat Protection](../solutions/web-shells-threat-protection.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Malicious web application requests linked with Microsoft Defender for Endpoint (formerly Microsoft Defender ATP) alerts](../content/web-shells-threat-protection-malicious-web-application-requests-linked-with-microsoft-defender-for-endpo-fbfbf530-506b-49a4-81ad-4030885a195c-8a9494a2.md) |  |

**In solution [WhoisXML API](../solutions/whoisxml-api.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [WhoisXML API - Lookalike of your brand resolved by internal host](../content/whoisxml-api-whoisxml-api-lookalike-of-your-brand-resolved-by-internal-host-ea7fe4e0-c9a5-47b8-ac0d-08cc22cd43f5-294c6de6.md) |  |
| [WhoisXML API - Newly registered domain resolved by internal host](../content/whoisxml-api-whoisxml-api-newly-registered-domain-resolved-by-internal-host-d8ff49bd-f76d-43de-8256-bdb84683965b-6e152573.md) |  |
| [WhoisXML API - User clicked link to newly registered domain](../content/whoisxml-api-whoisxml-api-user-clicked-link-to-newly-registered-domain-b2f6c507-a28a-40d2-a6de-f5482ce484a3-43d556c1.md) |  |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [AV detections related to Zinc actors](../content/zinc-open-source-av-detections-related-to-zinc-actors-3705158d-e008-49c9-92dd-e538e1549090-62580aab.md) |  |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [AV detections related to Dev-0530 actors](../content/standalone-content-av-detections-related-to-dev-0530-actors-5f171045-88ab-4634-baae-a7b6509f483b-61a76c5a.md) | `ProviderName == "MDATP"` |
| [AV detections related to Europium actors](../content/standalone-content-av-detections-related-to-europium-actors-186970ee-5001-41c1-8c73-3178f75ce96a-1724290f.md) |  |
| [AV detections related to Hive Ransomware](../content/standalone-content-av-detections-related-to-hive-ransomware-4e5914a4-2ccd-429d-a845-fa597f0bd8c5-0f4ac020.md) |  |
| [Detecting Impossible travel with mailbox permission tampering & Privilege Escalation attempt](../content/standalone-content-detecting-impossible-travel-with-mailbox-permission-tampering-&-privilege-escalation--1399664f-9434-497c-9cde-42e4d74ae20e-03f12b2c.md) | `AlertName == "Impossible travel activity"` |
| [Dev-0228 File Path Hashes November 2021](../content/standalone-content-dev-0228-file-path-hashes-november-2021-3b443f22-9be9-4c35-ac70-a94757748439-59975a39.md) |  |
| [Dev-0228 File Path Hashes November 2021 (ASIM Version)](../content/standalone-content-dev-0228-file-path-hashes-november-2021-asim-version-29a29e5d-354e-4f5e-8321-8b39d25047bf-517d1ab6.md) | `ProviderName == "MDATP"` |
| [M365D Alerts Correlation to non-Microsoft Network device network activity involved in successful sign-in Activity](../content/standalone-content-m365d-alerts-correlation-to-non-microsoft-network-device-network-activity-involved-in-779731f7-8ba0-4198-8524-5701b7defddc-15ad9d20.md) |  |
| [Mass Download & copy to USB device by single user](../content/standalone-content-mass-download-&-copy-to-usb-device-by-single-user-6267ce44-1e9d-471b-9f1e-ae76a6b7aa84-8c8cd6f4.md) |  |
| [Microsoft Defender for Endpoint (MDE) signatures for Azure Synapse pipelines and Azure Data Factory](../content/standalone-content-microsoft-defender-for-endpoint-mde-signatures-for-azure-synapse-pipelines-and-azure--a333d8bf-22a3-4c55-a1e9-5f0a135c0253-63a30dd5.md) |  |
| [Phishing link click observed in Network Traffic](../content/standalone-content-phishing-link-click-observed-in-network-traffic-2fed0668-6d43-4c78-87e6-510f96f12145-72384c6d.md) | `ProviderName in "OATP,Office 365 Advanced Threat Protection"` |
| [Prestige ransomware IOCs Oct 2022](../content/standalone-content-prestige-ransomware-iocs-oct-2022-bca9c877-2afc-4246-a26d-087ab1cdcd5f-ab904866.md) |  |
| [Solorigate Defender Detections](../content/standalone-content-solorigate-defender-detections-e70fa6e0-796a-4e85-9420-98b17b0bb749-ecd5908d.md) |  |
| [Workspace deletion activity from an infected device](../content/standalone-content-workspace-deletion-activity-from-an-infected-device-a5b3429d-f1da-42b9-883c-327ecb7b91ff-0617925d.md) | `AlertName == "Sign-in from an infected device"`<br>`ProductName == "Azure Active Directory Identity Protection"` |

**GitHub Only:** `AlertSeverity has_any "Medium"`<br>`ProductName in "Azure Active Directory,Azure Active Directory Identity Protection,Microsoft 365 Defender,Microsoft Cloud App Security,Microsoft Defender ATP,Microsoft Defender Advanced Threat Protection"`

| Analytic Rule |
|:-------------|
| [Suspicious VM Instance Creation Activity Detected](../content/github-only-suspicious-vm-instance-creation-activity-detected-1cc0ba27-c5ca-411a-a779-fbc89e26be83-597f094d.md) |

### Defender Custom Detections (15)

**In solution [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md):** `ProviderName == "IPC"`

| Content Item |
|:-------------|
| [Azure DevOps Pipeline modified by a new user](../content/azuredevopsauditing-azure-devops-pipeline-modified-by-a-new-user-xdr-155e9134-d5ad-4a6f-88f3-99c220040b66-1f0a82ae.md) |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Guest user exfiltration following Power Platform defense impairment](../content/microsoft-business-applications-dataverse-guest-user-exfiltration-following-power-platform-defense-i-xdr-39efbf4b-b347-4cc7-895e-99a868bf29ea-b5e627a7.md) |  |
| [Dataverse - Suspicious use of TDS endpoint](../content/microsoft-business-applications-dataverse-suspicious-use-of-tds-endpoint-xdr-d875af10-6bb9-4d6a-a6e4-78439a98bf4b-c11b6df3.md) | `Entities has "Type"` |
| [Dataverse - Terminated employee exfiltration over email](../content/microsoft-business-applications-dataverse-terminated-employee-exfiltration-over-email-xdr-de039242-47e0-43fa-84d7-b6be24305349-8a90f37b.md) |  |
| [Power Apps - Multiple users access a malicious link after launching new app](../content/microsoft-business-applications-power-apps-multiple-users-access-a-malicious-link-after-launching-ne-xdr-4bd7e93a-0646-4e02-8dcb-aa16d16618f4-1f007a86.md) |  |

**In solution [Microsoft Defender for Cloud](../solutions/microsoft-defender-for-cloud.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Detect CoreBackUp Deletion Activity from related Security Alerts](../content/microsoft-defender-for-cloud-detect-corebackup-deletion-activity-from-related-security-alerts-xdr-011c84d8-85f0-4370-b864-24c13455aa94-a71c10c3.md) |  |

**In solution [Microsoft Entra ID Protection](../solutions/microsoft-entra-id-protection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Correlate Unfamiliar sign-in properties & atypical travel alerts](../content/microsoft-entra-id-protection-correlate-unfamiliar-sign-in-properties-&-atypical-travel-alerts-xdr-a3df4a32-4805-4c6d-8699-f3c888af2f67-da6fe0c1.md) |  |

**In solution [MicrosoftDefenderForEndpoint](../solutions/microsoftdefenderforendpoint.md):** `ProviderName == "MDATP"`

| Content Item |
|:-------------|
| [Aqua Blizzard AV hits - Feb 2022](../content/microsoftdefenderforendpoint-aqua-blizzard-av-hits-feb-2022-xdr-18dbdc22-b69f-4109-9e39-723d9465f45f-dcca69b1.md) |

**In solution [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Cross-Cloud Suspicious user activity observed in GCP Environment](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-suspicious-user-activity-observed--xdr-58e306fe-1c49-4b8f-9b0e-15f25e8f0cd7-2db7ae55.md) | `ProductName !in "Azure Sentinel"` |
| [Successful AWS Console Login from IP Address Observed Conducting Password Spray](../content/multi-cloud-attack-coverage-essentials-resource-abuse-successful-aws-console-login-from-ip-address-o-xdr-188db479-d50a-4a9c-a041-644bae347d1f-99ebcf3c.md) | `AlertName in "Multiple failed user log on attempts to an app,Password Spray"`<br>`ProductName in "Azure Active Directory Identity Protection,Microsoft Cloud App Security"` |
| [Suspicious AWS console logins by credential access alerts](../content/multi-cloud-attack-coverage-essentials-resource-abuse-suspicious-aws-console-logins-by-credential-ac-xdr-b51fe620-62ad-4ed2-9d40-5c97c0a8231f-30595d8f.md) | `AlertSeverity == "High"`<br>`ProductName in "Azure Active Directory,Azure Active Directory Identity Protection,Microsoft 365 Defender,Microsoft Cloud App Security,Microsoft Defender ATP,Microsoft Defender Advanced Threat Protection"`<br>`Tactics in "CredentialAccess,InitialAccess"` |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Domain entity to SecurityAlert](../content/threat-intelligence-new-ti-map-domain-entity-to-securityalert-xdr-df88b403-1cb9-49ea-a43d-b6613051cf7f-947cbe4e.md) |  |
| [TI Map Email entity to SecurityAlert](../content/threat-intelligence-new-ti-map-email-entity-to-securityalert-xdr-4b451ade-ed28-48e2-8fe7-60ae83ab2fa5-4fa28206.md) |  |
| [TI Map URL Entity to SecurityAlert Data](../content/threat-intelligence-new-ti-map-url-entity-to-securityalert-data-xdr-3b6bdb38-93c5-452f-ab3a-97a3d1320d16-34bc687e.md) |  |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [AV detections related to Zinc actors](../content/zinc-open-source-av-detections-related-to-zinc-actors-xdr-3705158d-e008-49c9-92dd-e538e1549090-18a7e63d.md) |  |

### Hunting Queries (31)

**In solution [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md):** `ProviderName == "IPC"`

| Hunting Query |
|:-------------|
| [Azure DevOps - New Package Feed Created](../content/azuredevopsauditing-azure-devops-new-package-feed-created-3d1aa540-b4c7-4789-8c4c-4174b3c2371f-bf70da4e.md) |
| [Azure DevOps - New Release Pipeline Created](../content/azuredevopsauditing-azure-devops-new-release-pipeline-created-2dfa9c23-1590-4589-995a-d1486be66028-f51a2902.md) |

**In solution [Cloud Identity Threat Protection Essentials](../solutions/cloud-identity-threat-protection-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Application Granted EWS Permissions](../content/cloud-identity-threat-protection-essentials-application-granted-ews-permissions-c7941212-4ff9-4d2d-b38d-54d78fa087cc-2ba49c1b.md) |  |

**In solution [Legacy IOC based Threat Protection](../solutions/legacy-ioc-based-threat-protection.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Dev-0056 Command Line Activity November 2021](../content/legacy-ioc-based-threat-protection-dev-0056-command-line-activity-november-2021-e2629949-2043-4421-8064-bca23c8491dd-1cdb73c2.md) |  |
| [Dev-0322 Command Line Activity November 2021](../content/legacy-ioc-based-threat-protection-dev-0322-command-line-activity-november-2021-78fa22f9-0c13-4847-bbe6-6a7aa1b47547-84856956.md) |  |
| [Dev-0322 Command Line Activity November 2021 (ASIM Version)](../content/legacy-ioc-based-threat-protection-dev-0322-command-line-activity-november-2021-asim-version-6bfea14f-2122-46b3-8f8b-3947e0fb6d92-de921320.md) |  |
| [Dev-0322 File Drop Activity November 2021](../content/legacy-ioc-based-threat-protection-dev-0322-file-drop-activity-november-2021-5bf2d4d8-ea03-4673-aaf8-716a61446022-414e8f6c.md) |  |
| [Dev-0322 File Drop Activity November 2021 (ASIM Version)](../content/legacy-ioc-based-threat-protection-dev-0322-file-drop-activity-november-2021-asim-version-9b72769e-6ab1-4736-988b-018d92dc5e62-87c81fe1.md) |  |
| [Nylon Typhoon Command Line Activity November 2021](../content/legacy-ioc-based-threat-protection-nylon-typhoon-command-line-activity-november-2021-bb30abbc-9af6-4a37-9536-e9207e023989-bdd1efea.md) | `ProductName == "Microsoft Defender Advanced Threat Protection"` |
| [Retrospective hunt for Forest Blizzard IP IOCs](../content/legacy-ioc-based-threat-protection-retrospective-hunt-for-forest-blizzard-ip-iocs-b8b7574f-1cd6-4308-822a-ab07256106f8-95c2528a.md) |  |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):** `ProviderName == "IPC"`

| Hunting Query |
|:-------------|
| [Dataverse - Activity after Microsoft Entra alerts](../content/microsoft-business-applications-dataverse-activity-after-microsoft-entra-alerts-428c3d41-e441-4244-994e-b059d6316bc4-b180c05f.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Insider Risk_Entity Anomaly Followed by IRM Alert](../content/microsoftpurviewinsiderriskmanagement-insider-risk-entity-anomaly-followed-by-irm-alert-ea5d043f-80ef-452c-a31a-b584e485b2be-9c9a3b63.md) |  |
| [Insider Risk_ISP Anomaly to Exfil](../content/microsoftpurviewinsiderriskmanagement-insider-risk-isp-anomaly-to-exfil-12b6582f-b715-4f91-98e1-1582ebad348a-a6296594.md) |  |
| [Insider Risk_Possible Sabotage](../content/microsoftpurviewinsiderriskmanagement-insider-risk-possible-sabotage-3201b17a-06e1-4a8d-8157-c69345baa808-cead04e6.md) |  |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Alerts On Host](../content/standalone-content-alerts-on-host-61a6edc0-e71a-4084-8f3c-05a58e1b9012-01045ee3.md) |  |
| [Alerts related to File](../content/standalone-content-alerts-related-to-file-11d808a1-32fe-4618-946a-cfd43523347a-23c48a6a.md) |  |
| [Alerts related to IP](../content/standalone-content-alerts-related-to-ip-0b520385-6a16-4e6f-ba89-c320d857695f-8206f0fa.md) |  |
| [Tracking Privileged Account Rare Activity](../content/standalone-content-tracking-privileged-account-rare-activity-431cccd3-2dff-46ee-b34b-61933e45f556-2c02c0bd.md) |  |
| [Web shell command alert enrichment](../content/standalone-content-web-shell-command-alert-enrichment-d2e6f31b-add1-4f44-b54d-1975a5605c1d-5ffaf047.md) |  |
| [Web shell file alert enrichment](../content/standalone-content-web-shell-file-alert-enrichment-d0a3cb7b-375e-402d-9827-adafe0ce386d-3eb9e2e3.md) | `ProviderName == "MDATP"` |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Alerts With This Process](../content/github-only-alerts-with-this-process-635cba46-c077-4959-a2d9-b7eb6fecb854-b270f153.md) |  |
| [Alerts related to account](../content/github-only-alerts-related-to-account-3a72ba65-00fa-4bbc-b246-be1ff3f73ce1-04f2c907.md) |  |
| [BitLocker Key Retrieval](../content/github-only-bitlocker-key-retrieval-8ea8b2af-f1ce-4464-964c-6763641cc4f6-15a3a6bb.md) |  |
| [Dev-0056 Command Line Activity November 2021 (ASIM Version)](../content/github-only-dev-0056-command-line-activity-november-2021-asim-version-98fdd28d-9c13-431b-aca9-e6cfbb90a5a9-23489333.md) |  |
| [Exchange Servers and Associated Security Alerts](../content/github-only-exchange-servers-and-associated-security-alerts-84026aa0-7020-45d0-9f85-d526e43de2ab-6ad26286.md) |  |
| [Integrate Purview with Cloud App Events](../content/github-only-integrate-purview-with-cloud-app-events-a1adce9c-5945-4a20-984e-d95b6071a791-32b130d4.md) |  |
| [Recon Activity with Interactive Logon Correlation](../content/github-only-recon-activity-with-interactive-logon-correlation-346d36c9-2e79-4d8f-8c14-1eef73d38737-430a32b6.md) | `AlertName has_any "Atypical travel"` |
| [SQL Alert Correlation with CommonSecurityLogs and AuditLogs](../content/github-only-sql-alert-correlation-with-commonsecuritylogs-and-auditlogs-dc5adcc9-70ab-4fba-8690-f57767e8ca02-cdd2aa29.md) | `AlertName has_any "Potential SQL Injection"` |
| [Storage Alert Correlation with CommonSecurityLogs and StorageLogs](../content/github-only-storage-alert-correlation-with-commonsecuritylogs-and-storagelogs-7098cae1-c632-4b40-b715-86d6b07720d7-78ea9953.md) | `DisplayName has_any "Potential malware uploaded to a storage blob container"` |
| [Storage Alerts Correlation with CommonSecurityLogs & AuditLogs](../content/github-only-storage-alerts-correlation-with-commonsecuritylogs-&-auditlogs-860a8df2-8d19-4c60-bf61-de1c02422797-30bd1fb3.md) | `AlertName has_any "Access from  a suspicious IP to a storage file share"` |
| [Unfamiliar Signin Correlation with AzurePortal Signin Attempts and AuditLogs](../content/github-only-unfamiliar-signin-correlation-with-azureportal-signin-attempts-and-auditlogs-6962473c-bcb8-421d-a0db-826078cad280-15192c3c.md) | `AlertName == "Unfamiliar sign-in properties"` |

### Workbooks (76)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Log4jImpactAssessment](../content/apache-log4j-vulnerability-detection-log4jimpactassessment-68e9e1d6.md) |  |

**In solution [Azure Key Vault](../solutions/azure-key-vault.md):** `AlertType startswith "KV_"`

| Workbook |
|:-------------|
| [AzureKeyVaultWorkbook](../content/azure-key-vault-azurekeyvaultworkbook-72b1692d.md) |

**In solution [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md):** `AlertType startswith "SQL."`<br>`AlertType startswith "SQl."`

| Workbook |
|:-------------|
| [Workbook-AzureSQLSecurity](../content/azure-sql-database-solution-for-sentinel-workbook-azuresqlsecurity-2448278c.md) |

**In solution [Azure kubernetes Service](../solutions/azure-kubernetes-service.md):** `AlertType in "K8S_ClusterAdminBinding,K8S_MaliciousContainerExec,K8S_PrivilegedContainer,K8S_SensitiveMount"`<br>`AlertType startswith "K8S_"`

| Workbook |
|:-------------|
| [AksSecurity](../content/azure-kubernetes-service-akssecurity-51e44b54.md) |

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `AlertName contains "auth"`<br>`AlertName contains "cert"`<br>`AlertName contains "cred"`<br>`AlertName contains "password"`<br>`AlertName contains "secret"`

| Workbook |
|:-------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |

**In solution [Censys](../solutions/censys.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Censys](../content/censys-censys-21c23ffd.md) |  |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management,Microsoft Defender Advanced Threat Protection"`

| Workbook |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `ProductName == "Microsoft 365 Insider Risk Management"`

| Workbook |
|:-------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) |

**In solution [DNS Essentials](../solutions/dns-essentials.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DNSSolutionWorkbook](../content/dns-essentials-dnssolutionworkbook-9b8ac8e7.md) |  |

**In solution [DORA Compliance](../solutions/dora-compliance.md):** `AlertName has_any "Backup Failure"`<br>`AlertName has_any "Blocked"`<br>`AlertName has_any "Compliance Violation"`<br>`AlertName has_any "Credential Access"`<br>`AlertName has_any "Data Exfiltration"`<br>`AlertName has_any "Incident Reported"`<br>`AlertName has_any "Malware"`<br>`AlertName has_any "Policy Change"`<br>`AlertName has_any "Service Outage"`<br>`AlertName has_any "Suspicious Login"`<br>`AlertName has_any "TLPT"`<br>`AlertName has_any "Third-Party"`<br>`AlertName has_any "Threat Intelligence"`<br>`AlertName has_any "Unauthorized Access"`<br>`AlertName has_any "Vulnerability Exploitation"`

| Workbook |
|:-------------|
| [DORACompliance](../content/dora-compliance-doracompliance-21bcc12f.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `AlertName contains "PII"`<br>`AlertName contains "confidential"`<br>`AlertName contains "intellectual"`<br>`AlertName contains "leak"`<br>`AlertName contains "sensitive"`<br>`AlertName contains "spill"`<br>`AlertName contains "steal"`<br>`AlertName contains "theft"`<br>`Tactics contains "exfil"`

| Workbook |
|:-------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSAThreatIntelligence](../content/dugganusa-threat-intelligence-dugganusathreatintelligence-9990ae2d.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) |  |

**In solution [ExtraHop](../solutions/extrahop.md):** `ProductName == "ExtraHop"`

| Workbook |
|:-------------|
| [ExtraHopDetectionsOverview](../content/extrahop-extrahopdetectionsoverview-b10f683c.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `AlertName contains "PII"`<br>`AlertName contains "confidential"`<br>`AlertName contains "intellectual"`<br>`AlertName contains "leak"`<br>`AlertName contains "sensitive"`<br>`AlertName contains "spill"`<br>`AlertName contains "steal"`<br>`AlertName contains "theft"`<br>`Tactics contains "exfil"`

| Workbook |
|:-------------|
| [GDPRComplianceAndDataSecurity](../content/gdpr-compliance-&-data-security-gdprcomplianceanddatasecurity-a0958a9a.md) |

**In solution [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [GreyNoiseOverview](../content/greynoisethreatintelligence-greynoiseoverview-879c7a2d.md) |  |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [HIPAACompliance](../content/hipaa-compliance-hipaacompliance-3850f8c8.md) |  |

**In solution [Infoblox](../solutions/infoblox.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Infoblox_Lookup_Workbook](../content/infoblox-infoblox-lookup-workbook-5d6a67bf.md) |  |
| [Infoblox_Workbook](../content/infoblox-infoblox-workbook-0b2c239e.md) |  |

**In solution [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [InfobloxSOCInsightsWorkbook](../content/infoblox-soc-insights-infobloxsocinsightsworkbook-004063d9.md) |  |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Lumen-Threat-Feed-Overview](../content/lumen-defender-threat-feed-lumen-threat-feed-overview-139c887c.md) |  |

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):** `AlertName !has "not blocked within"`<br>`AlertName !startswith "Malanta feed:"`<br>`AlertName startswith "Malanta"`

| Workbook |
|:-------------|
| [MalantaThreatIntelligence](../content/malanta-pre-attack-intelligence-&-prevention-malantathreatintelligence-d42afbf5.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |  |

**In solution [Microsoft Active Directory Tier Model](../solutions/microsoft-active-directory-tier-model.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MicrosoftADTierModel](../content/microsoft-active-directory-tier-model-microsoftadtiermodel-3fad41c8.md) |  |

**In solution [Microsoft Defender Threat Intelligence](../solutions/microsoft-defender-threat-intelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MicrosoftThreatIntelligence](../content/microsoft-defender-threat-intelligence-microsoftthreatintelligence-e224017f.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MicrosoftDefenderForIdentity](../content/microsoft-defender-xdr-microsoftdefenderforidentity-19dcc30d.md) |  |
| [MicrosoftDefenderForOffice365detectionsandinsights](../content/microsoft-defender-xdr-microsoftdefenderforoffice365detectionsandinsights-c34bc8fb.md) |  |

**In solution [Microsoft Defender for Cloud Apps](../solutions/microsoft-defender-for-cloud-apps.md):** `AlertType has "DISCOVERY"`<br>`ProductName == "Microsoft Cloud App Security"`

| Workbook |
|:-------------|
| [MicrosoftCloudAppSecurity](../content/microsoft-defender-for-cloud-apps-microsoftcloudappsecurity-0234df86.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `AlertName contains "PII"`<br>`AlertName contains "anomal"`<br>`AlertName contains "confidential"`<br>`AlertName contains "data"`<br>`AlertName contains "fusion"`<br>`AlertName contains "intellectual"`<br>`AlertName contains "leak"`<br>`AlertName contains "sensitive"`<br>`AlertName contains "spill"`<br>`AlertName contains "steal"`<br>`AlertName contains "theft"`<br>`ProductName == "Microsoft 365 Insider Risk Management"`<br>`Tactics contains "exfil"`

| Workbook |
|:-------------|
| [InsiderRiskManagement](../content/microsoftpurviewinsiderriskmanagement-insiderriskmanagement-37830b82.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"`

| Workbook |
|:-------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |

**In solution [Network Session Essentials](../solutions/network-session-essentials.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [NetworkSessionEssentials](../content/network-session-essentials-networksessionessentials-5de17c97.md) |  |
| [NetworkSessionEssentialsV2](../content/network-session-essentials-networksessionessentialsv2-9408ac84.md) |  |

**In solution [PolySwarm](../solutions/polyswarm.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PolySwarmStatus](../content/polyswarm-polyswarmstatus-3bcb742f.md) |  |

**In solution [ReversingLabs](../solutions/reversinglabs.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ReversingLabs-CapabilitiesOverview](../content/reversinglabs-reversinglabs-capabilitiesoverview-cf6695da.md) |  |

**In solution [SAP BTP](../solutions/sap-btp.md):** `Entities has "SAP BTP"`

| Workbook |
|:-------------|
| [SAPBTPActivity](../content/sap-btp-sapbtpactivity-8f5b3a2b.md) |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AnalyticsEfficiency](../content/soc-handbook-analyticsefficiency-ba1ee629.md) | `ProductName == "Azure Sentinel"` |
| [AnomalyData](../content/soc-handbook-anomalydata-44d72d0f.md) |  |
| [AzureSentinelSecurityAlerts](../content/soc-handbook-azuresentinelsecurityalerts-8f5f1c6c.md) |  |
| [IncidentOverview](../content/soc-handbook-incidentoverview-c120b199.md) | `ProductName == "Azure Sentinel"` |
| [IntsightsIOCWorkbook](../content/soc-handbook-intsightsiocworkbook-5df8c818.md) |  |
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |  |
| [MITREAttack](../content/soc-handbook-mitreattack-3fb92d64.md) |  |
| [SentinelCentral](../content/soc-handbook-sentinelcentral-27b23efc.md) | `DisplayName has "Incident"`<br>`DisplayName has "Investigation"`<br>`DisplayName has "Security operations efficiency"` |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ThreatIntelligence](../content/threat-intelligence-threatintelligence-3dd5d2b4.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ThreatIntelligenceNew](../content/threat-intelligence-new-threatintelligencenew-535206c7.md) |  |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DynamicThreatModeling&Response](../content/threatanalysis&response-dynamicthreatmodeling&response-54123c47.md) | `ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"` |
| [ThreatAnalysis&Response](../content/threatanalysis&response-threatanalysis&response-56e66291.md) |  |

**In solution [ThreatConnect](../solutions/threatconnect.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ThreatConnectOverview](../content/threatconnect-threatconnectoverview-c70716b8.md) |  |

**In solution [Web Session Essentials](../solutions/web-session-essentials.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [WebSessionEssentials](../content/web-session-essentials-websessionessentials-73073115.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `AlertName contains "mal"`<br>`Entities contains "Fail"`<br>`Entities contains "inbound"`<br>`Entities contains "outbound"`<br>`ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"`

| Workbook |
|:-------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |

**In solution [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md):** `AlertName has "VPN"`

| Workbook |
|:-------------|
| [ZscalerZPA](../content/zscaler-private-access-zpa-zscalerzpa-0c8a39a9.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ASC Compliance and Protection](../content/github-only-asc-compliance-and-protection-5bbbcf96.md) |  |
| [Advanced Workbook Concepts](../content/github-only-advanced-workbook-concepts-92a4c50b.md) |  |
| [Analytics Efficiency](../content/github-only-analytics-efficiency-83fc3cb8.md) | `ProductName == "Azure Sentinel"` |
| [Azure Defender for IoT Alerts](../content/github-only-azure-defender-for-iot-alerts-c6b166a9.md) | `AlertSeverity in "High,Low,Medium"`<br>`ProductName == "Azure Security Center for IoT"` |
| [Azure Key Vault Security](../content/github-only-azure-key-vault-security-eec4c183.md) | `AlertType startswith "KV_"` |
| [Azure Kubernetes Service (AKS) Security](../content/github-only-azure-kubernetes-service-aks-security-2d24da9b.md) | `AlertType in "K8S_ClusterAdminBinding,K8S_MaliciousContainerExec,K8S_PrivilegedContainer,K8S_SensitiveMount"`<br>`AlertType startswith "K8S_"` |
| [Data Security - Sensitive Data Impact Assessment](../content/github-only-data-security-sensitive-data-impact-assessment-30fa7d6b.md) |  |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) | `AlertName contains "unsanctioned"`<br>`ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"` |
| [Exchange Compromise Hunting](../content/github-only-exchange-compromise-hunting-5788af99.md) |  |
| [IntSights IOC Workbook](../content/github-only-intsights-ioc-workbook-717ee099.md) |  |
| [Investigation Insights](../content/github-only-investigation-insights-d9dbec57.md) |  |
| [MITRE ATT&CK Workbook](../content/github-only-mitre-att&ck-workbook-48bd004b.md) |  |
| [Microsoft Cloud App Security - discovery logs](../content/github-only-microsoft-cloud-app-security-discovery-logs-9470c760.md) | `AlertType contains "DISCOVERY"`<br>`ProductName == "Microsoft Cloud App Security"` |
| [Microsoft Security Feature & Telemetry Utilization](../content/github-only-microsoft-security-feature-&-telemetry-utilization-6e7bf37f.md) |  |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) | `DisplayName has "Playbooks health"` |
| [Microsoft Sentinel Optimization Workbook](../content/github-only-microsoft-sentinel-optimization-workbook-4f8d9513.md) |  |
| [Phishing Analysis](../content/github-only-phishing-analysis-655c2f62.md) |  |
| [Security Alerts](../content/github-only-security-alerts-e74eb479.md) |  |
| [Sentinel Central](../content/github-only-sentinel-central-1e8e85ae.md) | `DisplayName has "Incident"`<br>`DisplayName has "Investigation"`<br>`DisplayName has "Security operations efficiency"` |
| [Sentinel Workspace Recon Tools](../content/github-only-sentinel-workspace-recon-tools-a6023dc5.md) |  |
| [SolarWinds Post Compromise Hunting](../content/github-only-solarwinds-post-compromise-hunting-75a81db2.md) | `ProviderName in "Azure Security Center,MDATP"` |
| [Threat Intelligence](../content/github-only-threat-intelligence-f4adda0b.md) |  |
| [User And Entity Behavior Analytics](../content/github-only-user-and-entity-behavior-analytics-9461c470.md) |  |
| [Visualizations Demo](../content/github-only-visualizations-demo-898ffe77.md) |  |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) | `AlertName contains "unsanctioned"`<br>`ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"` |

### Defender Workbooks (17)

**In solution [Azure Key Vault](../solutions/azure-key-vault.md):** `AlertType startswith "KV_"`

| Content Item |
|:-------------|
| [Azure Key Vault Security](../content/azure-key-vault-azure-key-vault-security-ee5fd11b-dc37-50a1-a63d-5a9428fc20f0-31d125e6.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management,Microsoft Defender Advanced Threat Protection"`

| Content Item |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `ProductName == "Microsoft 365 Insider Risk Management"`

| Content Item |
|:-------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) |

**In solution [DORA Compliance](../solutions/dora-compliance.md):** `AlertName has_any "Backup Failure"`<br>`AlertName has_any "Blocked"`<br>`AlertName has_any "Compliance Violation"`<br>`AlertName has_any "Credential Access"`<br>`AlertName has_any "Data Exfiltration"`<br>`AlertName has_any "Incident Reported"`<br>`AlertName has_any "Malware"`<br>`AlertName has_any "Policy Change"`<br>`AlertName has_any "Service Outage"`<br>`AlertName has_any "Suspicious Login"`<br>`AlertName has_any "TLPT"`<br>`AlertName has_any "Third-Party"`<br>`AlertName has_any "Threat Intelligence"`<br>`AlertName has_any "Unauthorized Access"`<br>`AlertName has_any "Vulnerability Exploitation"`

| Content Item |
|:-------------|
| [DORA Compliance Workbook (Preview)](../content/dora-compliance-dora-compliance-workbook-preview-ee40cbe9-c36a-5a73-80a2-5dadefae5d03-93d521be.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `AlertName contains "PII"`<br>`AlertName contains "confidential"`<br>`AlertName contains "intellectual"`<br>`AlertName contains "leak"`<br>`AlertName contains "sensitive"`<br>`AlertName contains "spill"`<br>`AlertName contains "steal"`<br>`AlertName contains "theft"`<br>`Tactics contains "exfil"`

| Content Item |
|:-------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `AlertName contains "PII"`<br>`AlertName contains "confidential"`<br>`AlertName contains "intellectual"`<br>`AlertName contains "leak"`<br>`AlertName contains "sensitive"`<br>`AlertName contains "spill"`<br>`AlertName contains "steal"`<br>`AlertName contains "theft"`<br>`Tactics contains "exfil"`

| Content Item |
|:-------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [HIPAA Compliance Workbook (Preview)](../content/hipaa-compliance-hipaa-compliance-workbook-preview-30cac020-0a57-5d5b-abeb-282bc1b66a9d-2108bec2.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Defender For Identity](../content/microsoft-defender-xdr-microsoft-defender-for-identity-200c5dd2-9786-5619-8425-4508a238d76a-5d1e0dd6.md) |  |
| [Microsoft Defender for Office 365 Detections and Insights](../content/microsoft-defender-xdr-microsoft-defender-for-office-365-detections-and-insights-e39952df-ba60-50cf-80f6-76f7a2ebf57c-6e21dedc.md) |  |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `AlertName contains "PII"`<br>`AlertName contains "anomal"`<br>`AlertName contains "confidential"`<br>`AlertName contains "data"`<br>`AlertName contains "fusion"`<br>`AlertName contains "intellectual"`<br>`AlertName contains "leak"`<br>`AlertName contains "sensitive"`<br>`AlertName contains "spill"`<br>`AlertName contains "steal"`<br>`AlertName contains "theft"`<br>`ProductName == "Microsoft 365 Insider Risk Management"`<br>`Tactics contains "exfil"`

| Content Item |
|:-------------|
| [Insider Risk Management](../content/microsoftpurviewinsiderriskmanagement-insider-risk-management-a64cd54c-4dbc-5796-854d-1516c9fe1892-0584c18a.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"`

| Content Item |
|:-------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |

**In solution [SAP BTP](../solutions/sap-btp.md):** `Entities has "SAP BTP"`

| Content Item |
|:-------------|
| [SAP BTP Activity](../content/sap-btp-sap-btp-activity-6e116eaa-1c1a-5502-abcb-c2373057e781-5ad4570a.md) |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Threat Intelligence](../content/threat-intelligence-new-threat-intelligence-95ed1b54-3b77-50d2-931c-ec25a70092ba-effb3eca.md) |  |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dynamic Threat Modeling Response](../content/threatanalysis&response-dynamic-threat-modeling-response-10651302-bb47-53a9-a6d8-ad6134d83582-5ac6388b.md) | `ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"` |
| [Threat Analysis Response](../content/threatanalysis&response-threat-analysis-response-33d649f2-9fa6-5c1a-8766-3d91d8c67b66-e5d6a01f.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `AlertName contains "mal"`<br>`Entities contains "Fail"`<br>`Entities contains "inbound"`<br>`Entities contains "outbound"`<br>`ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"`

| Content Item |
|:-------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |

## Parsers Using This Table (3)

### Other Parsers (3)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [DragosNotificationsToSentinel](../parsers/dragosnotificationstosentinel.md) | [Dragos](../solutions/dragos.md) |  |
| [DragosPullNotificationsToSentinel](../parsers/dragospullnotificationstosentinel.md) | [Dragos](../solutions/dragos.md) |  |
| [MalantaResponseDecision](../parsers/malantaresponsedecision.md) | [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) |  |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.securityinsights/securityinsights`

## Selection Criteria Summary (54 criteria, 92 total references)

References by type: 0 connectors, 92 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ProviderName == "MDATP"` | - | 6 | - | - | **6** |
| `ProviderName == "IPC"` | - | 5 | - | - | **5** |
| `ProviderName == "IoTSecurity"` | - | 4 | - | - | **4** |
| `AlertName contains "PII"`<br>`AlertName contains "confidential"`<br>`AlertName contains "intellectual"`<br>`AlertName contains "leak"`<br>`AlertName contains "sensitive"`<br>`AlertName contains "spill"`<br>`AlertName contains "steal"`<br>`AlertName contains "theft"`<br>`Tactics contains "exfil"` | - | 4 | - | - | **4** |
| `ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"` | - | 4 | - | - | **4** |
| `AlertName startswith "Vision"` | - | 3 | - | - | **3** |
| `ProductName == "Microsoft 365 Insider Risk Management"` | - | 3 | - | - | **3** |
| `AlertType startswith "KV_"` | - | 3 | - | - | **3** |
| `ProductName == "Azure Sentinel"` | - | 3 | - | - | **3** |
| `Entities has "Type"` | - | 2 | - | - | **2** |
| `ProductName !in "Azure Sentinel"` | - | 2 | - | - | **2** |
| `AlertName in "Multiple failed user log on attempts to an app,Password Spray"`<br>`ProductName in "Azure Active Directory Identity Protection,Microsoft Cloud App Security"` | - | 2 | - | - | **2** |
| `AlertSeverity == "High"`<br>`ProductName in "Azure Active Directory,Azure Active Directory Identity Protection,Microsoft 365 Defender,Microsoft Cloud App Security,Microsoft Defender ATP,Microsoft Defender Advanced Threat Protection"`<br>`Tactics in "CredentialAccess,InitialAccess"` | - | 2 | - | - | **2** |
| `AlertType in "K8S_ClusterAdminBinding,K8S_MaliciousContainerExec,K8S_PrivilegedContainer,K8S_SensitiveMount"`<br>`AlertType startswith "K8S_"` | - | 2 | - | - | **2** |
| `ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management,Microsoft Defender Advanced Threat Protection"` | - | 2 | - | - | **2** |
| `AlertName has_any "Backup Failure"`<br>`AlertName has_any "Blocked"`<br>`AlertName has_any "Compliance Violation"`<br>`AlertName has_any "Credential Access"`<br>`AlertName has_any "Data Exfiltration"`<br>`AlertName has_any "Incident Reported"`<br>`AlertName has_any "Malware"`<br>`AlertName has_any "Policy Change"`<br>`AlertName has_any "Service Outage"`<br>`AlertName has_any "Suspicious Login"`<br>`AlertName has_any "TLPT"`<br>`AlertName has_any "Third-Party"`<br>`AlertName has_any "Threat Intelligence"`<br>`AlertName has_any "Unauthorized Access"`<br>`AlertName has_any "Vulnerability Exploitation"` | - | 2 | - | - | **2** |
| `AlertName contains "PII"`<br>`AlertName contains "anomal"`<br>`AlertName contains "confidential"`<br>`AlertName contains "data"`<br>`AlertName contains "fusion"`<br>`AlertName contains "intellectual"`<br>`AlertName contains "leak"`<br>`AlertName contains "sensitive"`<br>`AlertName contains "spill"`<br>`AlertName contains "steal"`<br>`AlertName contains "theft"`<br>`ProductName == "Microsoft 365 Insider Risk Management"`<br>`Tactics contains "exfil"` | - | 2 | - | - | **2** |
| `Entities has "SAP BTP"` | - | 2 | - | - | **2** |
| `DisplayName has "Incident"`<br>`DisplayName has "Investigation"`<br>`DisplayName has "Security operations efficiency"` | - | 2 | - | - | **2** |
| `AlertName contains "mal"`<br>`Entities contains "Fail"`<br>`Entities contains "inbound"`<br>`Entities contains "outbound"`<br>`ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"` | - | 2 | - | - | **2** |
| `AlertName contains "unsanctioned"`<br>`ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"` | - | 2 | - | - | **2** |
| `AlertName == "Suspicion of Denial Of Service Attack"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName in "Excessive Login Attempts,Excessive Number of Sessions,Excessive SMB login attempts,Password Guessing Attempt Detected"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName has_any "Beckhoff Software Changed"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName in "ARP Spoofing,Abnormal Traffic Bandwidth,Abnormal Traffic Bandwidth Between Devices,ICMP Flooding"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName == "No Traffic Detected on Sensor Interface"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName has "PLC Operating Mode Changed"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName has "Internet"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName has "Scan"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName in "Abnormal usage of MAC Addresses,Field Device Discovered Unexpectedly,New Asset Detected,New LLDP Device Configuration"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName == "Device Failed to Receive a Dynamic IP Address"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName == "Unauthorized SSH Access"`<br>`ProviderName == "IoTSecurity"` | - | 1 | - | - | **1** |
| `AlertName !has "not blocked within"`<br>`AlertName startswith "Malanta"` | - | 1 | - | - | **1** |
| `AlertSeverity == "High"`<br>`ProductName has "Azure Active Directory Identity Protection"` | - | 1 | - | - | **1** |
| `AlertName == "Impossible travel activity"` | - | 1 | - | - | **1** |
| `ProviderName in "OATP,Office 365 Advanced Threat Protection"` | - | 1 | - | - | **1** |
| `AlertSeverity has_any "Medium"`<br>`ProductName in "Azure Active Directory,Azure Active Directory Identity Protection,Microsoft 365 Defender,Microsoft Cloud App Security,Microsoft Defender ATP,Microsoft Defender Advanced Threat Protection"` | - | 1 | - | - | **1** |
| `AlertName == "Sign-in from an infected device"`<br>`ProductName == "Azure Active Directory Identity Protection"` | - | 1 | - | - | **1** |
| `ProductName == "Microsoft Defender Advanced Threat Protection"` | - | 1 | - | - | **1** |
| `AlertName has_any "Atypical travel"` | - | 1 | - | - | **1** |
| `AlertName has_any "Potential SQL Injection"` | - | 1 | - | - | **1** |
| `AlertName has_any "Access from  a suspicious IP to a storage file share"` | - | 1 | - | - | **1** |
| `DisplayName has_any "Potential malware uploaded to a storage blob container"` | - | 1 | - | - | **1** |
| `AlertName == "Unfamiliar sign-in properties"` | - | 1 | - | - | **1** |
| `AlertType startswith "SQL."`<br>`AlertType startswith "SQl."` | - | 1 | - | - | **1** |
| `AlertName contains "auth"`<br>`AlertName contains "cert"`<br>`AlertName contains "cred"`<br>`AlertName contains "password"`<br>`AlertName contains "secret"` | - | 1 | - | - | **1** |
| `ProductName == "ExtraHop"` | - | 1 | - | - | **1** |
| `AlertName !has "not blocked within"`<br>`AlertName !startswith "Malanta feed:"`<br>`AlertName startswith "Malanta"` | - | 1 | - | - | **1** |
| `AlertType has "DISCOVERY"`<br>`ProductName == "Microsoft Cloud App Security"` | - | 1 | - | - | **1** |
| `AlertName has "VPN"` | - | 1 | - | - | **1** |
| `AlertSeverity in "High,Low,Medium"`<br>`ProductName == "Azure Security Center for IoT"` | - | 1 | - | - | **1** |
| `AlertType contains "DISCOVERY"`<br>`ProductName == "Microsoft Cloud App Security"` | - | 1 | - | - | **1** |
| `DisplayName has "Playbooks health"` | - | 1 | - | - | **1** |
| `ProviderName in "Azure Security Center,MDATP"` | - | 1 | - | - | **1** |
| **Total** | **0** | **92** | **0** | **0** | **92** |

### AlertName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains PII` | - | 6 | - | - | **6** |
| `contains confidential` | - | 6 | - | - | **6** |
| `contains intellectual` | - | 6 | - | - | **6** |
| `contains leak` | - | 6 | - | - | **6** |
| `contains sensitive` | - | 6 | - | - | **6** |
| `contains spill` | - | 6 | - | - | **6** |
| `contains steal` | - | 6 | - | - | **6** |
| `contains theft` | - | 6 | - | - | **6** |
| `startswith Vision` | - | 3 | - | - | **3** |
| `!has not blocked within` | - | 2 | - | - | **2** |
| `startswith Malanta` | - | 2 | - | - | **2** |
| `Multiple failed user log on attempts to an app` | - | 2 | - | - | **2** |
| `Password Spray` | - | 2 | - | - | **2** |
| `has_any Backup Failure` | - | 2 | - | - | **2** |
| `has_any Blocked` | - | 2 | - | - | **2** |
| `has_any Compliance Violation` | - | 2 | - | - | **2** |
| `has_any Credential Access` | - | 2 | - | - | **2** |
| `has_any Data Exfiltration` | - | 2 | - | - | **2** |
| `has_any Incident Reported` | - | 2 | - | - | **2** |
| `has_any Malware` | - | 2 | - | - | **2** |
| `has_any Policy Change` | - | 2 | - | - | **2** |
| `has_any Service Outage` | - | 2 | - | - | **2** |
| `has_any Suspicious Login` | - | 2 | - | - | **2** |
| `has_any TLPT` | - | 2 | - | - | **2** |
| `has_any Third-Party` | - | 2 | - | - | **2** |
| `has_any Threat Intelligence` | - | 2 | - | - | **2** |
| `has_any Unauthorized Access` | - | 2 | - | - | **2** |
| `has_any Vulnerability Exploitation` | - | 2 | - | - | **2** |
| `contains anomal` | - | 2 | - | - | **2** |
| `contains data` | - | 2 | - | - | **2** |
| `contains fusion` | - | 2 | - | - | **2** |
| `contains mal` | - | 2 | - | - | **2** |
| `contains unsanctioned` | - | 2 | - | - | **2** |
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
| `Impossible travel activity` | - | 1 | - | - | **1** |
| `Sign-in from an infected device` | - | 1 | - | - | **1** |
| `has_any Atypical travel` | - | 1 | - | - | **1** |
| `has_any Potential SQL Injection` | - | 1 | - | - | **1** |
| `has_any Access from  a suspicious IP to a storage file share` | - | 1 | - | - | **1** |
| `Unfamiliar sign-in properties` | - | 1 | - | - | **1** |
| `contains auth` | - | 1 | - | - | **1** |
| `contains cert` | - | 1 | - | - | **1** |
| `contains cred` | - | 1 | - | - | **1** |
| `contains password` | - | 1 | - | - | **1** |
| `contains secret` | - | 1 | - | - | **1** |
| `!startswith Malanta feed:` | - | 1 | - | - | **1** |
| `has VPN` | - | 1 | - | - | **1** |

### AlertSeverity

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `High` | - | 4 | - | - | **4** |
| `has_any Medium` | - | 1 | - | - | **1** |
| `Low` | - | 1 | - | - | **1** |
| `Medium` | - | 1 | - | - | **1** |

### AlertType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `startswith KV_` | - | 3 | - | - | **3** |
| `K8S_ClusterAdminBinding` | - | 2 | - | - | **2** |
| `K8S_MaliciousContainerExec` | - | 2 | - | - | **2** |
| `K8S_PrivilegedContainer` | - | 2 | - | - | **2** |
| `K8S_SensitiveMount` | - | 2 | - | - | **2** |
| `startswith K8S_` | - | 2 | - | - | **2** |
| `startswith SQL.` | - | 1 | - | - | **1** |
| `startswith SQl.` | - | 1 | - | - | **1** |
| `has DISCOVERY` | - | 1 | - | - | **1** |
| `contains DISCOVERY` | - | 1 | - | - | **1** |

### DisplayName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has Incident` | - | 2 | - | - | **2** |
| `has Investigation` | - | 2 | - | - | **2** |
| `has Security operations efficiency` | - | 2 | - | - | **2** |
| `has_any Potential malware uploaded to a storage blob container` | - | 1 | - | - | **1** |
| `has Playbooks health` | - | 1 | - | - | **1** |

### Entities

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has Type` | - | 2 | - | - | **2** |
| `has SAP BTP` | - | 2 | - | - | **2** |
| `contains Fail` | - | 2 | - | - | **2** |
| `contains inbound` | - | 2 | - | - | **2** |
| `contains outbound` | - | 2 | - | - | **2** |

### ProductName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Azure Active Directory Identity Protection` | - | 16 | - | - | **16** |
| `Microsoft 365 Insider Risk Management` | - | 15 | - | - | **15** |
| `Azure Security Center for IoT` | - | 11 | - | - | **11** |
| `Microsoft Cloud App Security` | - | 7 | - | - | **7** |
| `Microsoft Defender Advanced Threat Protection` | - | 6 | - | - | **6** |
| `Azure Active Directory` | - | 3 | - | - | **3** |
| `Microsoft 365 Defender` | - | 3 | - | - | **3** |
| `Microsoft Defender ATP` | - | 3 | - | - | **3** |
| `Azure Sentinel` | - | 3 | - | - | **3** |
| `!= Azure Sentinel` | - | 2 | - | - | **2** |
| `has Azure Active Directory Identity Protection` | - | 1 | - | - | **1** |
| `ExtraHop` | - | 1 | - | - | **1** |

### ProviderName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `IoTSecurity` | - | 15 | - | - | **15** |
| `MDATP` | - | 7 | - | - | **7** |
| `IPC` | - | 5 | - | - | **5** |
| `OATP` | - | 1 | - | - | **1** |
| `Office 365 Advanced Threat Protection` | - | 1 | - | - | **1** |
| `Azure Security Center` | - | 1 | - | - | **1** |

### Tactics

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains exfil` | - | 6 | - | - | **6** |
| `CredentialAccess` | - | 2 | - | - | **2** |
| `InitialAccess` | - | 2 | - | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

