# CybersecurityMaturityModelCertification(CMMC)2.0

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Type** | ISOC Workbook |
| **Solution** | [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md) |
| **ID** | `cd18b57e-635e-523a-ab1c-694a6263cc2c` |
| **Instance ID** | `d4867612-f185-532c-9590-13d20d983b5c` |
| **Content Version** | `3.2.2` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/workbooks` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CybersecurityMaturityModelCertification%28CMMC%292.0/XDR%20Workbooks/CybersecurityMaturityModelCertification_CMMCV2.json) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | converted |
| **Source Content** | `Workbooks/CybersecurityMaturityModelCertification_CMMCV2.json` — ID `sentinel-CybersecurityMaturityModelCertification(CMMC)2.0` |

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
| [`AuditLogs`](../tables/auditlogs.md) |  | ✓ | ✗ | ✓ |
| [`AzureActivity`](../tables/azureactivity.md) | `OperationNameValue contains "Insights"` | ✗ | ✗ | ✗ |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | `Category == "AzureFirewallApplicationRule"` | ✗ | ✗ | ✗ |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) |  | ✓ | ✓ | ✓ |
| [`DeviceEvents`](../tables/deviceevents.md) | `ActionType in "Add member to role,Add user,FileCreated,InteractiveLogon,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user,UsbDriveMounted"` | ✓ | ✗ | ✓ |
| [`DeviceFileEvents`](../tables/devicefileevents.md) |  | ✓ | ✗ | ✓ |
| [`DeviceRegistryEvents`](../tables/deviceregistryevents.md) |  | ✓ | ✗ | ✓ |
| [`DeviceTvmSecureConfigurationAssessment`](../tables/devicetvmsecureconfigurationassessment.md) |  | ✓ | ✗ | ✓ |
| [`Event`](../tables/event.md) | `RenderedDescription contains "Hello"` | ✓ | ✓ | ✗ |
| [`IdentityInfo`](../tables/identityinfo.md) | `State == "Failed"` | ✓ | ✗ | ✓ |
| [`OfficeActivity`](../tables/officeactivity.md) | `RecordType == "MicrosoftTeams"` | ✓ | ✗ | ✓ |
| [`SecurityAlert`](../tables/securityalert.md) | `ProductName == "Microsoft 365 Insider Risk Management"` | ✓ | ✗ | ✓ |
| [`SecurityEvent`](../tables/securityevent.md) |  | ✓ | ✓ | ✓ |
| [`SecurityIncident`](../tables/securityincident.md) | `Classification in "BenignPositive,FalsePositive,TruePositive,Undetermined"`<br>`Severity == "High"`<br>`Title contains "PII"`<br>`Title contains "USB"`<br>`Title contains "access"`<br>`Title contains "account"`<br>`Title contains "backdoor"`<br>`Title contains "beacon"`<br>`Title contains "brute"`<br>`Title contains "c2"`<br>`Title contains "confidential"`<br>`Title contains "cred"`<br>`Title contains "data"`<br>`Title contains "deny"`<br>`Title contains "drive"`<br>`Title contains "execution"`<br>`Title contains "exfil"`<br>`Title contains "exploit"`<br>`Title contains "file"`<br>`Title contains "intellectual"`<br>`Title contains "leak"`<br>`Title contains "logon"`<br>`Title contains "loss"`<br>`Title contains "media"`<br>`Title contains "removable"`<br>`Title contains "restricted"`<br>`Title contains "sensitive"`<br>`Title contains "shared"`<br>`Title contains "sign"`<br>`Title contains "software"`<br>`Title contains "spill"`<br>`Title contains "storage"`<br>`Title contains "test"`<br>`Title contains "tool"`<br>`Title contains "trojan"`<br>`Title contains "usb"`<br>`Title contains "virus"`<br>`Title contains "ware"` | ✓ | ✗ | ✓ |
| [`SigninLogs`](../tables/signinlogs.md) | `AuthenticationRequirement == "multiFactorAuthentication"`<br>`OperationName in "Add member to role,Add user,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "Add"`<br>`OperationName contains "Audit"`<br>`OperationName contains "Change"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Log"`<br>`OperationName contains "Monitor"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationName contains "Update"`<br>`OperationName contains "Write"`<br>`OperationName contains "reset"`<br>`UserPrincipalName !contains "["` | ✓ | ✗ | ✓ |
| [`Syslog`](../tables/syslog.md) |  | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ISOC Workbooks](defender-workbooks.md) · [Back to CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)

