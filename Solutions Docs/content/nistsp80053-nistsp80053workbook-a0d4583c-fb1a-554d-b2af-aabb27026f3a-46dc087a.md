# NISTSP80053workbook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Workbook |
| **Solution** | [NISTSP80053](../solutions/nistsp80053.md) |
| **ID** | `a0d4583c-fb1a-554d-b2af-aabb27026f3a` |
| **Instance ID** | `53ce1dbe-4b18-5fdf-9113-bd81443e796d` |
| **Content Version** | `3.2.2` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/workbooks` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/NISTSP80053/XDR%20Workbooks/NISTSP80053.json) |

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
| [`AADUserRiskEvents`](../tables/aaduserriskevents.md) |  | ✓ | ✗ | ✓ |
| [`AWSCloudTrail`](../tables/awscloudtrail.md) |  | ✓ | ✓ | ✓ |
| [`AWSVPCFlow`](../tables/awsvpcflow.md) |  | ✓ | ✓ | ✓ |
| [`AlertEvidence`](../tables/alertevidence.md) |  | ✓ | ✗ | ✓ |
| [`AuditLogs`](../tables/auditlogs.md) | `OperationName contains "Delete"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"` | ✓ | ✗ | ✓ |
| [`AzureActivity`](../tables/azureactivity.md) | `ActivityStatusValue in "Succeeded,Success"`<br>`OperationNameValue contains "cluster"`<br>`OperationNameValue contains "insights"`<br>`OperationNameValue contains "storage"`<br>`OperationNameValue startswith "Microsoft.Logic"` | ✗ | ✗ | ✗ |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | `Category in "NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"` | ✗ | ✗ | ✗ |
| [`BehaviorAnalytics`](../tables/behavioranalytics.md) |  | ✓ | ✗ | ✗ |
| [`CarbonBlack_Alerts_CL`](../tables/carbonblack-alerts-cl.md) |  | ✗ | ✓ | ✗ |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) |  | ✓ | ✓ | ✓ |
| [`ConfigurationChange`](../tables/configurationchange.md) |  | ✓ | ✗ | ✗ |
| [`DeviceFileEvents`](../tables/devicefileevents.md) |  | ✓ | ✗ | ✓ |
| [`DnsEvents`](../tables/dnsevents.md) |  | ✓ | ✗ | ✓ |
| [`Dynamics365Activity`](../tables/dynamics365activity.md) |  | ✓ | ✗ | ✗ |
| [`EmailEvents`](../tables/emailevents.md) |  | ✓ | ✗ | ✓ |
| [`GCP_IAM_CL`](../tables/gcp-iam-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Heartbeat`](../tables/heartbeat.md) |  | ✗ | ✗ | ✗ |
| [`IdentityInfo`](../tables/identityinfo.md) |  | ✓ | ✗ | ✓ |
| [`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) |  | ✓ | ✗ | ✓ |
| [`OfficeActivity`](../tables/officeactivity.md) |  | ✓ | ✗ | ✓ |
| [`QualysHostDetectionV3_CL`](../tables/qualyshostdetectionv3-cl.md) |  | ✓ | ✓ | ✓ |
| [`SecureScores`](../tables/securescores.md) |  | ✓ | ✗ | ✗ |
| [`SecurityAlert`](../tables/securityalert.md) | `ProductName in "Azure Active Directory Identity Protection,Azure Security Center for IoT,Microsoft 365 Insider Risk Management"` | ✓ | ✗ | ✓ |
| [`SecurityBaseline`](../tables/securitybaseline.md) | `AnalyzeResult in "Failed,Passed"`<br>`RuleSetting contains "DisableLockScreenAppNotifications"`<br>`RuleSetting contains "DisablePasswordReveal"`<br>`RuleSetting contains "DisableRemovableDriveScanning"`<br>`RuleSetting contains "EnableInstallerDetection"`<br>`RuleSetting contains "EnableSmartScreen"`<br>`RuleSetting contains "NoDriveTypeAutoRun"` | ✓ | ✗ | ✗ |
| [`SecurityEvent`](../tables/securityevent.md) |  | ✓ | ✓ | ✓ |
| [`SecurityIncident`](../tables/securityincident.md) |  | ✓ | ✗ | ✓ |
| [`SecurityRecommendation`](../tables/securityrecommendation.md) | `RecommendationDisplayName contains "TPM"`<br>`RecommendationState in "Healthy,Unhealthy"` | ✓ | ✗ | ✗ |
| [`SecurityRegulatoryCompliance`](../tables/securityregulatorycompliance.md) | `ComplianceStandard == "NIST-SP-800-53-R4"` | ✓ | ✗ | ✗ |
| [`SigninLogs`](../tables/signinlogs.md) |  | ✓ | ✗ | ✓ |
| [`StorageBlobLogs`](../tables/storagebloblogs.md) |  | ✓ | ✗ | ✓ |
| [`Syslog`](../tables/syslog.md) |  | ✓ | ✓ | ✓ |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) |  | ✓ | ✓ | ✗ |
| [`Usage`](../tables/usage.md) |  | ✗ | ✗ | ✗ |
| [`WindowsFirewall`](../tables/windowsfirewall.md) |  | ✓ | ✗ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Defender Workbooks](defender-workbooks.md) · [Back to NISTSP80053](../solutions/nistsp80053.md)

