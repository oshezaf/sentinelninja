# Usage

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for Usage table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Azure Monitor |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/usage) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)

## Schema (23 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/usage)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AvgLatencyInSeconds | real | Deprecated |
| BatchesCapped | long | Deprecated |
| BatchesOutsideSla | long | Deprecated |
| BatchesWithinSla | long | Deprecated |
| Computer | string | Deprecated |
| DataType | string | Table that usage is being reported about. |
| EndTime | datetime | End time of the one hour aggregation window. |
| IsBillable | bool | Logical flag to indicate whether we bill for this data record. |
| LinkedMeterId | string | Deprecated |
| LinkedResourceUri | string | Deprecated |
| MeterId | string | GUID of the meter used for billing. |
| Plan | string | Plan of this table (Analytics, Basic or Auxiliary). |
| Quantity | real | Size of data in Mbytes. |
| QuantityUnit | string | Value is alwais Mbytes. |
| ResourceUri | string | The URI of the workspace. This will be same for all records in this table in workspace. |
| Solution | string | Solution about which usage is being reported. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| StartTime | datetime | Start time of the 1 hour aggregation window (same as TimeGenerated). |
| TimeGenerated | datetime | Date and time the record was created. |
| TotalBatches | long | Deprecated |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Usage Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/usage)

## Solutions (9)

This table is used by the following solutions:

- [BigID](../solutions/bigid.md)
- [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SOC-Process-Framework](../solutions/soc-process-framework.md)
- [Standalone Content](../solutions/standalone-content.md)
- [ThreatAnalysis&Response](../solutions/threatanalysis&response.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)

---

## Content Items Using This Table (42)

### Analytic Rules (1)

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [M2131_RecommendedDatatableUnhealthy](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatableunhealthy-c61b167a-59ae-42af-bc98-36c78c5acb5c-492ca648.md) |  |

### Defender Custom Detections (1)

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [M2131_RecommendedDatatableUnhealthy](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatableunhealthy-xdr-c61b167a-59ae-42af-bc98-36c78c5acb5c-5c3b258e.md) |  |

### Hunting Queries (4)

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [M2131_RecommendedDatatableNotLogged_EL0](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatablenotlogged-el0-b3e0bfd4-52d2-4684-9514-716035cdbff2-0b7d3adf.md) |  |
| [M2131_RecommendedDatatableNotLogged_EL1](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatablenotlogged-el1-f9e0ae98-6828-4d5a-b596-7c4586bb14f6-b18b3bbb.md) |  |
| [M2131_RecommendedDatatableNotLogged_EL2](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatablenotlogged-el2-76326a24-1223-4066-88a3-3826e3768932-869d983c.md) |  |
| [M2131_RecommendedDatatableNotLogged_EL3](../content/maturitymodelforeventlogmanagementm2131-m2131-recommendeddatatablenotlogged-el3-8b415f2d-44c1-4edb-8ca6-ddf7d2d28b20-0cceb968.md) |  |

### Workbooks (28)

**In solution [BigID](../solutions/bigid.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [BigIDDSPMOverview](../content/bigid-bigiddspmoverview-bc448c44.md) |  |

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):** `DataType in "ThreatIntelIndicators,ThreatIntelObjects"`

| Workbook |
|:-------------|
| [MalantaThreatIntelligence](../content/malanta-pre-attack-intelligence-&-prevention-malantathreatintelligence-d42afbf5.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |  |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |  |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureSentinelCost](../content/soc-handbook-azuresentinelcost-81caaf3b.md) |  |
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |  |
| [MITREAttack](../content/soc-handbook-mitreattack-3fb92d64.md) |  |

**In solution [SOC-Process-Framework](../solutions/soc-process-framework.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SOCProcessFramework](../content/soc-process-framework-socprocessframework-5c770df0.md) |  |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ThreatAnalysis&Response](../content/threatanalysis&response-threatanalysis&response-56e66291.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AWS S3 Workbook](../content/github-only-aws-s3-workbook-b26ba947.md) |  |
| [Archiving, Basic Logs, and Retention](../content/github-only-archiving,-basic-logs,-and-retention-ca5a0038.md) |  |
| [Data Collection Rule Toolkit](../content/github-only-data-collection-rule-toolkit-cf66aa03.md) | `DataType !has "_CL"`<br>`DataType !in "SecurityEvent,WindowsEvent,Syslog,CommonSecurityLog,AzureDiagnostics,Anomalies,BehaviorAnalytics"` |
| [Data collection health monitoring](../content/github-only-data-collection-health-monitoring-e5a2d0d4.md) |  |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) |  |
| [Investigation Insights](../content/github-only-investigation-insights-d9dbec57.md) |  |
| [Log Sources & Analytic Rules Coverage](../content/github-only-log-sources-&-analytic-rules-coverage-67e9d1d2.md) |  |
| [MITRE ATT&CK Workbook](../content/github-only-mitre-att&ck-workbook-48bd004b.md) |  |
| [Microsoft Sentinel Cost](../content/github-only-microsoft-sentinel-cost-c3ced90c.md) | `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"` |
| [Microsoft Sentinel Cost (EUR)](../content/github-only-microsoft-sentinel-cost-eur-7be7d5fc.md) | `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"` |
| [Microsoft Sentinel Cost (GBP)](../content/github-only-microsoft-sentinel-cost-gbp-5d8d420c.md) | `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"` |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |
| [Microsoft Sentinel Optimization Workbook](../content/github-only-microsoft-sentinel-optimization-workbook-4f8d9513.md) | `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"`<br>`IsBillable == "true"` |
| [Sentinel Central](../content/github-only-sentinel-central-1e8e85ae.md) |  |
| [Sentinel Costs](../content/github-only-sentinel-costs-5b499ef2.md) | `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"` |
| [Visualizations Demo](../content/github-only-visualizations-demo-898ffe77.md) |  |
| [Workspace Usage Report](../content/github-only-workspace-usage-report-bc24c7df.md) | `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"`<br>`DataType !endswith "_RST"`<br>`DataType !endswith "_SRCH"`<br>`IsBillable == "true"` |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) |  |

### Defender Workbooks (6)

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `DataType !contains "RST"`<br>`DataType !contains "SRCH"`

| Content Item |
|:-------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |  |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [MITRE ATT&CK Workbook](../content/soc-handbook-mitre-att&ck-workbook-2c6448ee-ca09-5df8-a77f-daf66b0d7e80-e6488a6c.md) |  |
| [Microsoft Sentinel Cost](../content/soc-handbook-microsoft-sentinel-cost-dafd4964-dd34-5c98-880a-5181d81f39b5-faae680a.md) | `DataType == "Heartbeat"` |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Threat Analysis Response](../content/threatanalysis&response-threat-analysis-response-33d649f2-9fa6-5c1a-8766-3d91d8c67b66-e5d6a01f.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |  |

## Selection Criteria Summary (7 criteria, 10 total references)

References by type: 0 connectors, 10 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"` | - | 4 | - | - | **4** |
| `DataType in "ThreatIntelIndicators,ThreatIntelObjects"` | - | 1 | - | - | **1** |
| `DataType !has "_CL"`<br>`DataType !in "SecurityEvent,WindowsEvent,Syslog,CommonSecurityLog,AzureDiagnostics,Anomalies,BehaviorAnalytics"` | - | 1 | - | - | **1** |
| `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"`<br>`IsBillable == "true"` | - | 1 | - | - | **1** |
| `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"`<br>`DataType !endswith "_RST"`<br>`DataType !endswith "_SRCH"`<br>`IsBillable == "true"` | - | 1 | - | - | **1** |
| `DataType !contains "RST"`<br>`DataType !contains "SRCH"` | - | 1 | - | - | **1** |
| `DataType == "Heartbeat"` | - | 1 | - | - | **1** |
| **Total** | **0** | **10** | **0** | **0** | **10** |

### DataType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `AADManagedIdentitySignInLogs` | - | 6 | - | - | **6** |
| `AADNonInteractiveUserSignInLogs` | - | 6 | - | - | **6** |
| `AADProvisioningLogs` | - | 6 | - | - | **6** |
| `AADServicePrincipalSignInLogs` | - | 6 | - | - | **6** |
| `ADFSSignInLogs` | - | 6 | - | - | **6** |
| `AlertEvidence` | - | 6 | - | - | **6** |
| `AuditLogs` | - | 6 | - | - | **6** |
| `CloudAppEvents` | - | 6 | - | - | **6** |
| `DeviceEvents` | - | 6 | - | - | **6** |
| `DeviceFileCertificateInfo` | - | 6 | - | - | **6** |
| `DeviceFileEvents` | - | 6 | - | - | **6** |
| `DeviceImageLoadEvents` | - | 6 | - | - | **6** |
| `DeviceInfo` | - | 6 | - | - | **6** |
| `DeviceLogonEvents` | - | 6 | - | - | **6** |
| `DeviceNetworkEvents` | - | 6 | - | - | **6** |
| `DeviceNetworkInfo` | - | 6 | - | - | **6** |
| `DeviceProcessEvents` | - | 6 | - | - | **6** |
| `DeviceRegistryEvents` | - | 6 | - | - | **6** |
| `EmailAttachmentInfo` | - | 6 | - | - | **6** |
| `EmailEvents` | - | 6 | - | - | **6** |
| `EmailPostDeliveryEvents` | - | 6 | - | - | **6** |
| `EmailUrlInfo` | - | 6 | - | - | **6** |
| `IdentityDirectoryEvents` | - | 6 | - | - | **6** |
| `IdentityLogonEvents` | - | 6 | - | - | **6** |
| `IdentityQueryEvents` | - | 6 | - | - | **6** |
| `InformationProtectionLogs_CL` | - | 6 | - | - | **6** |
| `McasShadowItReporting` | - | 6 | - | - | **6** |
| `SigninLogs` | - | 6 | - | - | **6** |
| `ThreatIntelIndicators` | - | 1 | - | - | **1** |
| `ThreatIntelObjects` | - | 1 | - | - | **1** |
| `!has _CL` | - | 1 | - | - | **1** |
| `!= SecurityEvent` | - | 1 | - | - | **1** |
| `!= WindowsEvent` | - | 1 | - | - | **1** |
| `!= Syslog` | - | 1 | - | - | **1** |
| `!= CommonSecurityLog` | - | 1 | - | - | **1** |
| `!= AzureDiagnostics` | - | 1 | - | - | **1** |
| `!= Anomalies` | - | 1 | - | - | **1** |
| `!= BehaviorAnalytics` | - | 1 | - | - | **1** |
| `!endswith _RST` | - | 1 | - | - | **1** |
| `!endswith _SRCH` | - | 1 | - | - | **1** |
| `!contains RST` | - | 1 | - | - | **1** |
| `!contains SRCH` | - | 1 | - | - | **1** |
| `Heartbeat` | - | 1 | - | - | **1** |

### IsBillable

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `true` | - | 2 | - | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

