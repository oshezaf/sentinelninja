# Zero Trust Strategy Workbook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This workbook assists organizations in embarking on their Zero Trust journey. It enables them to implement, measure, track, and report their progress by leveraging Microsoft and third-party security controls, aligned with the latest DoD Zero Trust Strategy. This workbook is specifically targeted at customers on commercial tenants.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/ZeroTrustStrategyWorkbook.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | ZeroTrustStrategyWorkbook |
| **Title** | Zero Trust Strategy Workbook |
| **Provider** | Microsoft |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | AuditLogs, SigninLogs |
| **Logo** | Azure_Sentinel.svg |
| **Preview Images** | ZeroTrustStrategyWorkbook1Black.png, ZeroTrustStrategyWorkbook1White.png, ZeroTrustStrategyWorkbook2Black.png, ZeroTrustStrategyWorkbook2White.png, ZeroTrustStrategyWorkbook3Black.png, ZeroTrustStrategyWorkbook3White.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) |  | ✓ | ✗ | ✓ |
| [`AADServicePrincipalRiskEvents`](../tables/aadserviceprincipalriskevents.md) |  | ✓ | ✗ | ✓ |
| [`AADUserRiskEvents`](../tables/aaduserriskevents.md) |  | ✓ | ✗ | ✓ |
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | `EventName !contains "Image"`<br>`EventName !contains "KeyPair"`<br>`EventName !contains "LaunchTemplate"`<br>`EventName !contains "Tags"`<br>`EventName !contains "Volume"`<br>`EventName startswith "authorize"`<br>`EventName startswith "create"`<br>`EventName startswith "delete"`<br>`EventName startswith "replace"`<br>`EventName startswith "revoke"` | ✓ | ✓ | ✓ |
| [`AWSVPCFlow`](../tables/awsvpcflow.md) |  | ✓ | ✓ | ✓ |
| [`AlertEvidence`](../tables/alertevidence.md) | `ActionType in "Add member to role,Add user,InteractiveLogon,LogonSuccess,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"` | ✓ | ✗ | ✓ |
| [`AlertInfo`](../tables/alertinfo.md) |  | ✓ | ✗ | ✓ |
| [`AuditLogs`](../tables/auditlogs.md) | `AdditionalDetails != "MFA requirement satisfied by claim in the token"`<br>`AdditionalDetails != "MFA requirement skipped due to remembered device"`<br>`OperationName in "Add app role assignment grant to user,Add application,Add group,Add member to role,Add member to role completed (PIM activation),Add user,Create access package,Reset user password,Update conditional access policy,Update user,User requests access package assignment"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create access package"`<br>`OperationName contains "permanent"`<br>`OperationName has "User requests access package assignment"`<br>`OperationName has "application"` | ✓ | ✗ | ✓ |
| [`AzureActivity`](../tables/azureactivity.md) | `Caller contains "@"` | ✗ | ✗ | ✗ |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | `Category in "Device,NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "Device"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"` | ✗ | ✗ | ✗ |
| [`BehaviorAnalytics`](../tables/behavioranalytics.md) |  | ✓ | ✗ | ✗ |
| [`CloudAppEvents`](../tables/cloudappevents.md) | `ActionType == "Add service principal."` | ✓ | ✗ | ✓ |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) |  | ✓ | ✓ | ✓ |
| [`DeviceEvents`](../tables/deviceevents.md) | `ActionType startswith "Asr"` | ✓ | ✗ | ✓ |
| [`DeviceInfo`](../tables/deviceinfo.md) | `ActionType == "AntivirusScanCompleted"`<br>`OnboardingStatus == "Can be onboarded"` | ✓ | ✗ | ✓ |
| [`DeviceLogonEvents`](../tables/devicelogonevents.md) | `IsLocalAdmin in "false,true"` | ✓ | ✗ | ✓ |
| [`DnsEvents`](../tables/dnsevents.md) |  | ✓ | ✗ | ✓ |
| [`Dynamics365Activity`](../tables/dynamics365activity.md) |  | ✓ | ✗ | ✗ |
| [`GCP_IAM_CL`](../tables/gcp-iam-cl.md) 🔶 |  | ? | ✓ | ? |
| [`IdentityDirectoryEvents`](../tables/identitydirectoryevents.md) |  | ✓ | ✗ | ✓ |
| [`IdentityInfo`](../tables/identityinfo.md) |  | ✓ | ✗ | ✓ |
| [`InformationProtectionLogs_CL`](../tables/informationprotectionlogs-cl.md) 🔶 |  | ? | ✓ | ? |
| [`IntuneDeviceComplianceOrg`](../tables/intunedevicecomplianceorg.md) |  | ✗ | ✗ | ✓ |
| [`IntuneDevices`](../tables/intunedevices.md) |  | ✓ | ✗ | ✓ |
| [`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md) 🔶 |  | ? | ✓ | ? |
| [`OfficeActivity`](../tables/officeactivity.md) |  | ✓ | ✗ | ✓ |
| [`Operation`](../tables/operation.md) |  | ✗ | ✗ | ✗ |
| [`QualysHostDetection_CL`](../tables/qualyshostdetection-cl.md) 🔶 |  | ? | ✓ | ? |
| [`SecurityAlert`](../tables/securityalert.md) | `AlertName contains "unsanctioned"`<br>`ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"` | ✓ | ✗ | ✓ |
| [`SecurityBaseline`](../tables/securitybaseline.md) | `AnalyzeResult in "Failed,Passed"` | ✓ | ✗ | ✗ |
| [`SecurityEvent`](../tables/securityevent.md) |  | ✓ | ✓ | ✓ |
| [`SecurityIncident`](../tables/securityincident.md) |  | ✓ | ✗ | ✓ |
| [`SecurityRecommendation`](../tables/securityrecommendation.md) | `RecommendationName == "File integrity monitoring should be enabled on machines"` | ✓ | ✗ | ✗ |
| [`SigninLogs`](../tables/signinlogs.md) | `AuthenticationRequirement in "multiFactorAuthentication,singleFactorAuthentication"`<br>`ConditionalAccessStatus == "notApplied"`<br>`NetworkLocationDetails == "[]"` | ✓ | ✗ | ✓ |
| [`StorageBlobLogs`](../tables/storagebloblogs.md) |  | ✓ | ✗ | ✓ |
| [`Syslog`](../tables/syslog.md) |  | ✓ | ✓ | ✓ |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) |  | ✓ | ✓ | ✗ |
| [`Usage`](../tables/usage.md) |  | ✗ | ✗ | ✗ |
| [`WindowsFirewall`](../tables/windowsfirewall.md) |  | ✓ | ✗ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AWS](../connectors/aws.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| [AWSS3VPCFlowLogsParquetDefinition](../connectors/awss3vpcflowlogsparquetdefinition.md) | [AWS VPC Flow Logs](../solutions/aws-vpc-flow-logs.md) |
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |
| [AzureActiveDirectoryIdentityProtection](../connectors/azureactivedirectoryidentityprotection.md) | [Microsoft Entra ID Protection](../solutions/microsoft-entra-id-protection.md) |
| [AzureActivity](../connectors/azureactivity.md) | [Azure Activity](../solutions/azure-activity.md) |
| [AzureFirewall](../connectors/azurefirewall.md) | [Azure Firewall](../solutions/azure-firewall.md) |
| [AzureKeyVault](../connectors/azurekeyvault.md) | [Azure Key Vault](../solutions/azure-key-vault.md) |
| [AzureStorageAccount](../connectors/azurestorageaccount.md) | [Azure Storage](../solutions/azure-storage.md) |
| [CefAma](../connectors/cefama.md) | [Common Event Format](../solutions/common-event-format.md) |
| [CiscoSDWAN](../connectors/ciscosdwan.md) | [Cisco SD-WAN](../solutions/cisco-sd-wan.md) |
| [CiscoUCS](../connectors/ciscoucs.md) | [Cisco UCS (legacy connector)](../solutions/cisco-ucs.md) |
| [CitrixADC](../connectors/citrixadc.md) | [Citrix ADC (legacy connector)](../solutions/citrix-adc.md) |
| [DNS](../connectors/dns.md) | [Windows Server DNS](../solutions/windows-server-dns.md) |
| [DigitalGuardianDLP](../connectors/digitalguardiandlp.md) | [Digital Guardian Data Loss Prevention (legacy connector)](../solutions/digital-guardian-data-loss-prevention.md) |
| [Dynamics365](../connectors/dynamics365.md) | [Dynamics 365](../solutions/dynamics-365.md) |
| [ESI-Opt34DomainControllersSecurityEventLogs](../connectors/esi-opt34domaincontrollerssecurityeventlogs.md) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [Forescout](../connectors/forescout.md) | [Forescout (Legacy)](../solutions/forescout-legacy.md) |
| [GCPIAMDataConnector](../connectors/gcpiamdataconnector.md) | [GoogleCloudPlatformIAM (legacy connector)](../solutions/googlecloudplatformiam.md) |
| [IoT](../connectors/iot.md) | [IoTOTThreatMonitoringwithDefenderforIoT](../solutions/iototthreatmonitoringwithdefenderforiot.md) |
| [MimecastTIRegionalConnectorAzureFunctions](../connectors/mimecasttiregionalconnectorazurefunctions.md) | [MimecastTIRegional (legacy connector)](../solutions/mimecasttiregional.md) |
| [OfficeIRM](../connectors/officeirm.md) | [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md) |
| [QualysVulnerabilityManagement](../connectors/qualysvulnerabilitymanagement.md) | [QualysVM (legacy connector)](../solutions/qualysvm.md) |
| [RSASecurIDAM](../connectors/rsasecuridam.md) | [RSA SecurID (legacy connector)](../solutions/rsa-securid.md) |
| [SecurityEvents](../connectors/securityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |
| [VirtualMetricDirectorProxy](../connectors/virtualmetricdirectorproxy.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelConnector](../connectors/virtualmetricmssentinelconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelDataLakeConnector](../connectors/virtualmetricmssentineldatalakeconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [WatchguardFirebox](../connectors/watchguardfirebox.md) | [Watchguard Firebox (legacy connector)](../solutions/watchguard-firebox.md) |
| [WindowsFirewall](../connectors/windowsfirewall.md) | [Windows Firewall](../solutions/windows-firewall.md) |
| [WindowsSecurityEvents](../connectors/windowssecurityevents.md) | [Windows Security Events](../solutions/windows-security-events.md) |

**Solutions:** [AWS VPC Flow Logs](../solutions/aws-vpc-flow-logs.md), [Amazon Web Services](../solutions/amazon-web-services.md), [Azure Activity](../solutions/azure-activity.md), [Azure Firewall](../solutions/azure-firewall.md), [Azure Key Vault](../solutions/azure-key-vault.md), [Azure Storage](../solutions/azure-storage.md), [Cisco SD-WAN](../solutions/cisco-sd-wan.md), [Cisco UCS (legacy connector)](../solutions/cisco-ucs.md), [Citrix ADC (legacy connector)](../solutions/citrix-adc.md), [Common Event Format](../solutions/common-event-format.md), [Digital Guardian Data Loss Prevention (legacy connector)](../solutions/digital-guardian-data-loss-prevention.md), [Dynamics 365](../solutions/dynamics-365.md), [Forescout (Legacy)](../solutions/forescout-legacy.md), [GoogleCloudPlatformIAM (legacy connector)](../solutions/googlecloudplatformiam.md), [IoTOTThreatMonitoringwithDefenderforIoT](../solutions/iototthreatmonitoringwithdefenderforiot.md), [Microsoft Entra ID](../solutions/microsoft-entra-id.md), [Microsoft Entra ID Protection](../solutions/microsoft-entra-id-protection.md), [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md), [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md), [MimecastTIRegional (legacy connector)](../solutions/mimecasttiregional.md), [QualysVM (legacy connector)](../solutions/qualysvm.md), [RSA SecurID (legacy connector)](../solutions/rsa-securid.md), [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md), [Watchguard Firebox (legacy connector)](../solutions/watchguard-firebox.md), [Windows Firewall](../solutions/windows-firewall.md), [Windows Security Events](../solutions/windows-security-events.md), [Windows Server DNS](../solutions/windows-server-dns.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

