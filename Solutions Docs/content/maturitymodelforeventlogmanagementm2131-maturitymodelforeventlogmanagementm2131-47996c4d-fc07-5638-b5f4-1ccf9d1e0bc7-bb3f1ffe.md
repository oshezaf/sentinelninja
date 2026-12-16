# MaturityModelForEventLogManagementM2131

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Workbook |
| **Solution** | [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md) |
| **ID** | `47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7` |
| **Instance ID** | `c6dbf1a3-bcaa-5c23-a7ef-3a7f1fc76a30` |
| **Content Version** | `3.2.2` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/workbooks` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/MaturityModelForEventLogManagementM2131/XDR%20Workbooks/MaturityModelForEventLogManagement_M2131.json) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | native |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `payload_and_registration` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AADManagedIdentitySignInLogs`](../tables/aadmanagedidentitysigninlogs.md) |  | ✓ | ✗ | ✓ |
| [`AADServicePrincipalSignInLogs`](../tables/aadserviceprincipalsigninlogs.md) | `OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,Reset user password,Update user"`<br>`OperationName !contains "external"`<br>`OperationName !contains "invite"`<br>`OperationName !contains "licnense"`<br>`OperationName contains "group"`<br>`OperationName contains "member"`<br>`OperationName contains "principal"`<br>`OperationName contains "role"`<br>`OperationName contains "user"` | ✓ | ✗ | ✓ |
| [`ASimDnsActivityLogs`](../tables/asimdnsactivitylogs.md) |  | ✓ | ✓ | ✓ |
| [`ASimNetworkSessionLogs`](../tables/asimnetworksessionlogs.md) | `Type in "microsoft.logic/workflows,microsoft.managedservices/registrationassignments,microsoft.network/routetables,microsoft.security/assessments/subassessments"`<br>`Type == "microsoft.insights/components"`<br>`Type contains "application"`<br>`Type contains "container"`<br>`Type contains "load"`<br>`Type contains "network"`<br>`Type contains "traffic"`<br>`Type contains "virtualNetworks"` | ✓ | ✓ | ✓ |
| [`AWSCloudTrail`](../tables/awscloudtrail.md) |  | ✓ | ✓ | ✓ |
| [`AWSGuardDuty`](../tables/awsguardduty.md) |  | ✓ | ✓ | ✓ |
| [`AWSVPCFlow`](../tables/awsvpcflow.md) |  | ✓ | ✓ | ✓ |
| [`AlertEvidence`](../tables/alertevidence.md) | `ActionType in "Add member to role,Add user,InteractiveLogon,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"` | ✓ | ✗ | ✓ |
| [`AppRequests`](../tables/apprequests.md) |  | ✓ | ✗ | ✗ |
| [`AuditLogs`](../tables/auditlogs.md) |  | ✓ | ✗ | ✓ |
| [`AzureActivity`](../tables/azureactivity.md) | `ActivityStatusValue == "Success"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`OperationNameValue contains "Microsoft.Network/loadBalancers/"`<br>`OperationNameValue contains "Network"`<br>`ResourceProviderValue in "MICROSOFT.CONTAINERSERVICE,MICROSOFT.LOGIC"` | ✗ | ✗ | ✗ |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | `Category in "AzureFirewallApplicationRule,AzureFirewallNetworkRule,EntitlementManagement,FrontdoorWebApplicationFirewallLog,GatewayDiagnosticLog,GroupManagement,IKEDiagnosticLog,NetworkSecurityGroupEvent,RouteDiagnosticLog,TunnelDiagnosticLog,UserManagement,WebApplicationFirewallLogs,kube-audit"`<br>`Category contains "SQL"`<br>`Resource == "SOC-NS-AG-WAFV2"`<br>`ResourceProvider in "MICROSOFT.CONTAINERSERVICE,MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES,SERVERS/DATABASES"`<br>`msg_s !has ". Url"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Url"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Web Category:"` | ✗ | ✗ | ✗ |
| [`BehaviorAnalytics`](../tables/behavioranalytics.md) |  | ✓ | ✗ | ✗ |
| [`CarbonBlack_Alerts_CL`](../tables/carbonblack-alerts-cl.md) |  | ✗ | ✓ | ✗ |
| [`CloudAppEvents`](../tables/cloudappevents.md) |  | ✓ | ✗ | ✓ |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) |  | ✓ | ✓ | ✓ |
| [`ConfigurationChange`](../tables/configurationchange.md) | `ConfigChangeType == "Registry"` | ✓ | ✗ | ✗ |
| [`ConfigurationData`](../tables/configurationdata.md) | `ConfigDataType == "Registry"` | ✓ | ✗ | ✗ |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) |  | ✓ | ✗ | ✓ |
| [`DeviceNetworkInfo`](../tables/devicenetworkinfo.md) |  | ✓ | ✗ | ✓ |
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) |  | ✓ | ✗ | ✓ |
| [`DnsEvents`](../tables/dnsevents.md) |  | ✓ | ✗ | ✓ |
| [`Dynamics365Activity`](../tables/dynamics365activity.md) |  | ✓ | ✗ | ✗ |
| [`EmailEvents`](../tables/emailevents.md) | `DeliveryAction == "Junked"`<br>`DetectionMethods contains "spam"` | ✓ | ✗ | ✓ |
| [`GCP_IAM_CL`](../tables/gcp-iam-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Heartbeat`](../tables/heartbeat.md) |  | ✗ | ✗ | ✗ |
| [`IdentityInfo`](../tables/identityinfo.md) | `AssignedRoles contains "Admin"`<br>`AssignedRoles contains "admin"`<br>`AssignedRoles contains "contributor"`<br>`AssignedRoles contains "owner"` | ✓ | ✗ | ✓ |
| [`InformationProtectionLogs_CL`](../tables/informationprotectionlogs-cl.md) 🔶 |  | ? | ✓ | ? |
| [`InsightsMetrics`](../tables/insightsmetrics.md) | `Namespace in "Memory,Network,Processor"` | ✓ | ✗ | ✗ |
| [`IntuneAuditLogs`](../tables/intuneauditlogs.md) |  | ✓ | ✗ | ✓ |
| [`IntuneDevices`](../tables/intunedevices.md) |  | ✓ | ✗ | ✓ |
| [`IntuneOperationalLogs`](../tables/intuneoperationallogs.md) |  | ✓ | ✗ | ✓ |
| [`KubeEvents_CL`](../tables/kubeevents-cl.md) |  | ? | ✓ | ? |
| [`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) |  | ✓ | ✗ | ✓ |
| [`OfficeActivity`](../tables/officeactivity.md) | `OfficeWorkload == "Exchange"`<br>`RecordType == "ExchangeAdmin"` | ✓ | ✗ | ✓ |
| [`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) |  | ✓ | ✓ | ✓ |
| [`SecurityAlert`](../tables/securityalert.md) |  | ✓ | ✗ | ✓ |
| [`SecurityEvent`](../tables/securityevent.md) |  | ✓ | ✓ | ✓ |
| [`SecurityIncident`](../tables/securityincident.md) |  | ✓ | ✗ | ✓ |
| [`SecurityRecommendation`](../tables/securityrecommendation.md) | `RecommendationDisplayName contains "AWS"`<br>`RecommendationDisplayName contains "Amazon"`<br>`RecommendationDisplayName contains "certificate"`<br>`RecommendationDisplayName contains "container"`<br>`RecommendationDisplayName contains "database"`<br>`RecommendationDisplayName contains "encrypt"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "exploit"`<br>`RecommendationDisplayName contains "key"`<br>`RecommendationDisplayName contains "kube"`<br>`RecommendationDisplayName contains "pod"`<br>`RecommendationDisplayName contains "sql"`<br>`RecommendationDisplayName contains "vault"`<br>`RecommendationDisplayName contains "virus"`<br>`RecommendationDisplayName contains "vuln"`<br>`RecommendationDisplayName has "GCP"`<br>`RecommendationDisplayName has "Google"`<br>`RecommendationState in "Healthy,NotApplicable,Removed,Unhealthy"` | ✓ | ✗ | ✗ |
| [`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md) |  | ✓ | ✗ | ✗ |
| [`SigninLogs`](../tables/signinlogs.md) | `AppDisplayName in "Azure Active Directory PowerShell,Microsoft Azure CLI"`<br>`AppDisplayName contains "ACOM"`<br>`AppDisplayName contains "CLI"`<br>`AppDisplayName contains "PowerShell"`<br>`AppDisplayName contains "command"`<br>`AppDisplayName contains "graph"` | ✓ | ✗ | ✓ |
| [`StorageBlobLogs`](../tables/storagebloblogs.md) |  | ✓ | ✗ | ✓ |
| [`StorageFileLogs`](../tables/storagefilelogs.md) |  | ✓ | ✗ | ✓ |
| [`Syslog`](../tables/syslog.md) | `ProcessName has_any "fdm,hostd,hostd-probe,vmkernel,vmkwarning,vobd,vpxa,vpxd-main"`<br>`SyslogMessage contains "runas"`<br>`SyslogMessage contains "sudo"` | ✓ | ✓ | ✓ |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) |  | ✓ | ✓ | ✗ |
| [`Update`](../tables/update.md) |  | ✓ | ✗ | ✗ |
| [`Usage`](../tables/usage.md) | `DataType !contains "RST"`<br>`DataType !contains "SRCH"` | ✗ | ✗ | ✗ |
| [`VMComputer`](../tables/vmcomputer.md) |  | ✗ | ✗ | ✗ |
| [`VMProcess`](../tables/vmprocess.md) |  | ✗ | ✗ | ✗ |
| [`WindowsFirewall`](../tables/windowsfirewall.md) |  | ✓ | ✗ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Defender Workbooks](defender-workbooks.md) · [Back to MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)

