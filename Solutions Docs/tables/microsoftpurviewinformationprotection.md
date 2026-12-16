# MicrosoftPurviewInformationProtection

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for MicrosoftPurviewInformationProtection table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Audit, Security |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftpurviewinformationprotection) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (80 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftpurviewinformationprotection)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| ActionSource | string | The source of the label action. |
| ActionSourceDetail | string | More details about the source of the label action. |
| AppAccessContext | dynamic | The application context for the user or service principal that performed the action. |
| Application | string | The application that where the activity happened. |
| ApplicationMode | string | The label application mode, how the label was applied. |
| AutoSensitivityLabelPolicyInfo | dynamic | Auto Sensitivity Label Policy Info |
| ClientIP | string | The IP address of the device that was used when the activity was logged. The IP address is displayed in either an IPv4 or IPv6 address format. |
| Common | dynamic | Azure Information Protection - common event data. |
| ConditionMatch | dynamic | The condition match that triggered the auto labeling. |
| ContentType | string | Content type. |
| CorrelationId | string | Correlation ID. |
| CurrentProtectionType | dynamic | Current protection event information. |
| CurrentProtectionTypeName | string | The type of protection applied. |
| DataState | string | Azure Information Protection - data state. |
| DeviceName | string | The device on which the activity happened. |
| EmailInfo | dynamic | The information required when the internalTarget is an email. |
| ExchangeMetaData | dynamic | Exchange auto labeling metadata. |
| ExecutionRuleId | string | The ID of the rule that was executed. |
| ExecutionRuleName | string | The name of the rule that was executed. |
| ExecutionRuleVersion | string | The version of the rule that was executed. |
| Id | string | Unique identifier of an audit record. |
| IrmContentId | string | The unique ID used for identifying the encrypted document after the operation is complete. |
| IsViewableByExternalUsers | bool | Is viewable by external users. |
| ItemCreationTime | datetime | The date and time the item was created. |
| ItemLastModifiedTime | datetime | The date and time the item was last modified. |
| ItemName | string | The item name. |
| ItemSize | string | The item size. |
| JustificationText | string | The justification to be provided, when configured by the admin in the sensitivity label policy, only when the sensitivity label is downgraded or removed by the user. |
| LabelAction | string | The action applied by the label. |
| LabelAppliedDateTime | datetime | The date and time the label was applied. |
| LabelEventType | string | The label operation. |
| LabelName | string | The label name applied to the item. |
| LabelVersion | string | The label version applied by the auto labeling policy. |
| MachineName | string | The machine name. |
| MgtRuleId | string | Management rule ID. |
| ObjectId | string | For SharePoint and OneDrive for Business activity, the full path name of the file or folder accessed by the user. For Exchange admin audit logging, the name of the object that was modified by the cmdlet. |
| OldSensitivityLabelId | string | The identifier of the sensitivity label previously applied to the document before the operation to change/remove the label was triggered. |
| OldSensitivityLabelOwnerEmail | string | The email address of the owner of the old sensitivity label. |
| Operation | string | The name of the user or admin activity. |
| OrganizationId | string | The GUID for your organization's Office 365 tenant. This value will always be the same for your organization, regardless of the Office 365 service in which it occurs. |
| OverriddenActions | dynamic | Actions that were overridden by the rule actions. |
| OverRideReason | string | The reason the sensitivity label was overridden. |
| OverRideType | string | Override type. |
| Platform | string | The platform on which the activity happened. |
| PolicyId | string | Policy ID. |
| PolicyName | string | Policy name. |
| PolicyVersion | string | Policy version. |
| PreviousProtectionType | dynamic | Previous protection event information. |
| PreviousProtectionTypeName | string | Previous protection type. |
| ProtectionEventData | dynamic | Azure Information Protection - protection event data. |
| ProtectionEventTypeName | string | Protection event type name. |
| Receivers | dynamic | The email addresses of the receivers. |
| RecordType | int | The type of operation indicated by the record. |
| RecordTypeName | string | The record type name. |
| ResultStatus | string | Indicates whether the action (specified in the Operation property) was successful or not. Possible values are Succeeded, PartiallySucceeded, or Failed. For Exchange admin activity, the value is either True or False. |
| RuleActions | dynamic | Actions defined by the rules. |
| RuleMode | string | The current mode of the rule. |
| Scope | string | Was this event created by a hosted O365 service or an on-premises server. |
| ScopedLocationId | string | The address that triggered the policy match. |
| Sender | string | The email address of the sender. |
| SensitiveInfoDetectionIsIncluded | bool | Determines if sensitive info detection is included. |
| SensitiveInfoTypeData | dynamic | Azure Information Protection - sensitive information types. |
| SensitivityLabelEventFailureData | dynamic | Sensitivity Label Event Failure Data |
| SensitivityLabelId | string | The identifier for the sensitivity label recommended, as per the policy that was matched based on the contents of the document. |
| SensitivityLabelOwnerEmail | string | The email address of the owner of the sensitivity label. |
| SensitivityLabelPolicyId | string | The identifier for the sensitivity labeling policy that was matched based on the content of the document. |
| Severity | string | The severity of the auto label policy match. |
| SharePointMetaData | dynamic | SharePoint auto labeling metadata. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TargetLocation | string | The location of the document with respect to the user' device. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The date and time when the user performed the activity. |
| Type | string | The name of the table |
| UserId | string | The UPN (User Principal Name) of the user who performed the action (specified in the Operation property) that resulted in the record being logged. |
| UserKey | string | An alternative ID for the user identified in the UserId property. This property is populated with the passport unique ID (PUID) for events performed by users in SharePoint, OneDrive for Business, and Exchange. |
| UserType | string | The type of user that performed the operation. |
| Workload | string | The Office 365 service where the activity occurred. |
| WorkLoadItemId | string | The workload item id. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [MicrosoftPurviewInformationProtection Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftpurviewinformationprotection)

## Solutions (7)

This table is used by the following solutions:

- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Microsoft Purview Information Protection](../solutions/microsoft-purview-information-protection.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Purview Information Protection](../connectors/microsoftpurviewinformationprotection.md) |  |

---

## Content Items Using This Table (14)

### Workbooks (8)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |  |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `LabelName !in "General"`

| Workbook |
|:-------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `LabelName !in "General"`

| Workbook |
|:-------------|
| [GDPRComplianceAndDataSecurity](../content/gdpr-compliance-&-data-security-gdprcomplianceanddatasecurity-a0958a9a.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |  |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Purview](../content/github-only-microsoft-purview-72b642f0.md) | `Operation == "SensitivityLabelApplied"` |
| [Microsoft Security Feature & Telemetry Utilization](../content/github-only-microsoft-security-feature-&-telemetry-utilization-6e7bf37f.md) |  |

### Defender Workbooks (6)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |  |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `LabelName !in "General"`

| Content Item |
|:-------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `LabelName !in "General"`

| Content Item |
|:-------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |  |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |  |

## Selection Criteria Summary (2 criteria, 5 total references)

References by type: 0 connectors, 5 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `LabelName !in "General"` | - | 4 | - | - | **4** |
| `Operation == "SensitivityLabelApplied"` | - | 1 | - | - | **1** |
| **Total** | **0** | **5** | **0** | **0** | **5** |

### LabelName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= General` | - | 4 | - | - | **4** |

### Operation

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `SensitivityLabelApplied` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

