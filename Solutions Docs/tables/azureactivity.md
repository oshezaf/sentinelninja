# AzureActivity

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for AzureActivity table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Audit, Azure Resources, Security |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azureactivity) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)
- [Resource Types](#resource-types)

## Schema (37 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azureactivity)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable is `false` ingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| ActivityStatus | string |  |
| ActivityStatusValue | string | Status of the operation in display-friendly format. Common values include Started, In Progress, Succeeded, Failed, Active, Resolved. |
| ActivitySubstatus | string |  |
| ActivitySubstatusValue | string | Substatus of the operation in display-friendly format. E.g. OK (HTTP Status Code: 200). |
| Authorization | string | Blob of RBAC properties of the event. Usually includes the "action", "role" and "scope" properties. Stored as string. The use of Authorization_d should be preferred going forward. |
| Authorization_d | dynamic | Blob of RBAC properties of the event. Usually includes the "action", "role" and "scope" properties. Stored as dynamic column. |
| Caller | string | GUID of the caller. |
| CallerIpAddress | string | IP address of the user who has performed the operation UPN claim or SPN claim based on availability. |
| Category | string |  |
| CategoryValue | string | Category of the activity log e.g. Administrative, Policy, Security. |
| Claims | string | The JWT token used by Active Directory to authenticate the user or application to perform this operation in Resource Manager. The use of claims_d should be preferred going forward. |
| Claims_d | dynamic | The JWT token used by Active Directory to authenticate the user or application to perform this operation in Resource Manager. |
| CorrelationId | string | Usually a GUID in the string format. Events that share a correlationId belong to the same uber action. |
| EventDataId | string | Unique identifier of an event. |
| EventSubmissionTimestamp | datetime | Timestamp when the event became available for querying. |
| Hierarchy | string | Management group hierarchy of the management group or subscription that event belongs to. |
| HTTPRequest | string | Blob describing the Http Request. Usually includes the "clientRequestId", "clientIpAddress" and "method" (HTTP method. For example, PUT). |
| Level | string | Level of the event. One of the following values: Critical, Error, Warning, Informational and Verbose. |
| OperationId | string | GUID of the operation |
| OperationName | string |  |
| OperationNameValue | string | Identifier of the operation e.g. Microsoft.Storage/storageAccounts/listAccountSas/action. |
| Properties | string | Set of &lt;Key Value&gt; pairs (i.e. Dictionary) describing the details of the event. Stored as string. Usage of Properties_d is recommended instead. |
| Properties_d | dynamic | Set of &lt;Key Value&gt; pairs (i.e. Dictionary) describing the details of the event. Stored as dynamic column. |
| Resource | string |  |
| ResourceGroup | string | Resource group name of the impacted resource. |
| ResourceId | string |  |
| ResourceProvider | string |  |
| ResourceProviderValue | string | Id of the resource provider for the impacted resource - e.g. Microsoft.Storage. |
| SourceSystem | string | The type of agent the event was collected by. For example, `OpsManager` for Windows agent, either direct connect or Operations Manager, `Linux` for all Linux agents, or `Azure` for Azure Diagnostics |
| SubscriptionId | string | Subscription ID of the impacted resource. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Timestamp when the event was generated by the Azure service processing the request corresponding the event. |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [AzureActivity Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azureactivity)

## Solutions (21)

This table is used by the following solutions:

- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [Azure Activity](../solutions/azure-activity.md)
- [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md)
- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [Cloud Service Threat Protection Essentials](../solutions/cloud-service-threat-protection-essentials.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)
- [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SOX IT Compliance](../solutions/sox-it-compliance.md)
- [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [ThreatAnalysis&Response](../solutions/threatanalysis&response.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)
- [eDCRule](../solutions/edcrule.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Azure Activity](../connectors/azureactivity.md) |  |

---

## Content Items Using This Table (125)

### Analytic Rules (26)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-6e575295-a7e6-464c-8192-3e1d8fd6a990-c6cdb809.md) |  |

**In solution [Azure Activity](../solutions/azure-activity.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Azure Machine Learning Write Operations](../content/azure-activity-azure-machine-learning-write-operations-68c89998-8052-4c80-a1f6-9d81060b6d57-78e6b271.md) | `OperationNameValue !contains "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE"`<br>`OperationNameValue contains "write"`<br>`ResourceProviderValue == "MICROSOFT.MACHINELEARNINGSERVICES"` |
| [Creation of expensive computes in Azure](../content/azure-activity-creation-of-expensive-computes-in-azure-9736e5f1-7b6e-4bfb-a708-e53ff1d182c3-ceac9b06.md) | `ActivityStatusValue startswith "Accept"`<br>`Properties has "vmSize"` |
| [Mass Cloud resource deletions Time Series Anomaly](../content/azure-activity-mass-cloud-resource-deletions-time-series-anomaly-ed43bdb7-eaab-4ea4-be52-6951fcfa7e3b-bbd8cfc2.md) | `OperationNameValue endswith "delete"` |
| [Microsoft Entra ID Hybrid Health AD FS New Server](../content/azure-activity-microsoft-entra-id-hybrid-health-ad-fs-new-server-88f453ff-7b9e-45bb-8c12-4058ca5e44ee-ede40a47.md) | `CategoryValue == "Administrative"`<br>`OperationNameValue == "Microsoft.ADHybridHealthService/services/servicemembers/action"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` |
| [Microsoft Entra ID Hybrid Health AD FS Service Delete](../content/azure-activity-microsoft-entra-id-hybrid-health-ad-fs-service-delete-86a036b2-3686-42eb-b417-909fc0867771-676dbeac.md) | `CategoryValue == "Administrative"`<br>`OperationNameValue == "Microsoft.ADHybridHealthService/services/delete"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` |
| [Microsoft Entra ID Hybrid Health AD FS Suspicious Application](../content/azure-activity-microsoft-entra-id-hybrid-health-ad-fs-suspicious-application-d9938c3b-16f9-444d-bc22-ea9a9110e0fd-8920c2ac.md) | `CategoryValue == "Administrative"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` |
| [NRT Creation of expensive computes in Azure](../content/azure-activity-nrt-creation-of-expensive-computes-in-azure-56fe0db0-6779-46fa-b3c5-006082a53064-7552960d.md) | `ActivityStatusValue startswith "Accept"`<br>`Properties has "vmSize"` |
| [NRT Microsoft Entra ID Hybrid Health AD FS New Server](../content/azure-activity-nrt-microsoft-entra-id-hybrid-health-ad-fs-new-server-ec491363-5fe7-4eff-b68e-f42dcb76fcf6-5534b382.md) | `CategoryValue == "Administrative"`<br>`OperationNameValue == "Microsoft.ADHybridHealthService/services/servicemembers/action"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` |
| [New CloudShell User](../content/azure-activity-new-cloudshell-user-6d7214d9-4a28-44df-aafb-0910b9e6ae3e-a064ab7a.md) | `ActivityStatusValue == "Success"`<br>`OperationNameValue in "Microsoft.Storage/storageAccounts/listKeys/action,Microsoft.Storage/storageAccounts/write"`<br>`ResourceGroup has "cloud-shell"` |
| [Rare subscription-level operations in Azure](../content/azure-activity-rare-subscription-level-operations-in-azure-23de46ea-c425-4a77-b456-511ae4855d69-121f6490.md) |  |
| [Subscription moved to another tenant](../content/azure-activity-subscription-moved-to-another-tenant-48c026d8-7f36-4a95-9568-6f1420d66e37-856f8155.md) | `CategoryValue == "Security"`<br>`OperationNameValue == "Microsoft.Subscription/updateTenant/action"` |
| [Suspicious Resource deployment](../content/azure-activity-suspicious-resource-deployment-9fb57e58-3ed8-4b89-afcf-c8e786508b1c-a84aefba.md) |  |
| [Suspicious granting of permissions to an account](../content/azure-activity-suspicious-granting-of-permissions-to-an-account-b2c15736-b9eb-4dae-8b02-3016b6a45a32-6643d8bb.md) |  |
| [Suspicious number of resource creation or deployment activities](../content/azure-activity-suspicious-number-of-resource-creation-or-deployment-activities-361dd1e3-1c11-491e-82a3-bb2e44ac36ba-812975d5.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `ActivityStatusValue == "Succeeded"`<br>`OperationNameValue contains "Microsoft.SecurityInsights/dataConnectors/"`

| Analytic Rule |
|:-------------|
| [M2131_DataConnectorAddedChangedRemoved](../content/maturitymodelforeventlogmanagementm2131-m2131-dataconnectoraddedchangedremoved-eeb11b6b-e626-4228-b74d-3e730dca8999-c8fea928.md) |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):** `OperationNameValue endswith "delete"`

| Analytic Rule |
|:-------------|
| [Threat Essentials - Mass Cloud resource deletions Time Series Anomaly](../content/securitythreatessentialsolution-threat-essentials-mass-cloud-resource-deletions-time-series-anomaly-fa2658fe-3714-4c55-bb12-2b7275c628e8-119af452.md) |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map IP Entity to AzureActivity](../content/threat-intelligence-ti-map-ip-entity-to-azureactivity-2441bce9-02e4-407b-8cc7-7d597f38b8b0-eefa9066.md) |  |
| [TI map Email entity to AzureActivity](../content/threat-intelligence-ti-map-email-entity-to-azureactivity-cca3b4d9-ac39-4109-8b93-65bb284003e6-d3038f92.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Email entity to AzureActivity](../content/threat-intelligence-new-ti-map-email-entity-to-azureactivity-a9a4d1ee-0f52-4a1f-8def-a2fb4462104c-eea41d96.md) |  |
| [TI Map IP Entity to AzureActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-azureactivity-7a0c9989-1618-4126-9290-fb77b976d181-f4b651f6.md) |  |

**In solution [eDCRule](../solutions/edcrule.md):** `Authorization has "virtualMachines"`<br>`Caller contains "@"`<br>`OperationNameValue == "MICROSOFT.COMPUTE/VIRTUALMACHINES/RUNCOMMAND/ACTION"`

| Analytic Rule |
|:-------------|
| [[AzureSubscription] Suspicious Azure VM Run Command Execution Detected](../content/edcrule-[azuresubscription]-suspicious-azure-vm-run-command-execution-detected-6fa564ac-dfb7-4753-a49b-5fc919866c28-eec2ea83.md) |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Azure Diagnostic settings removed from a resource](../content/standalone-content-azure-diagnostic-settings-removed-from-a-resource-6e95aef3-a1e0-4063-8e74-cd59aa59f245-652cb0e3.md) | `ActivityStatusValue has_any "Success"`<br>`Caller has "@"`<br>`OperationNameValue == "MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/DELETE"`<br>`OperationNameValue != "MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/DELETE"`<br>`OperationNameValue endswith "/DELETE"` |
| [Azure VM Run Command operation executed during suspicious login window](../content/standalone-content-azure-vm-run-command-operation-executed-during-suspicious-login-window-11bda520-a965-4654-9a45-d09f372f71aa-f213ee84.md) | `Authorization has "virtualMachines"`<br>`OperationNameValue == "MICROSOFT.COMPUTE/VIRTUALMACHINES/RUNCOMMAND/ACTION"` |
| [Azure VM Run Command operations executing a unique PowerShell script](../content/standalone-content-azure-vm-run-command-operations-executing-a-unique-powershell-script-5239248b-abfb-4c6a-8177-b104ade5db56-babdd66c.md) |  |
| [Workspace deletion activity from an infected device](../content/standalone-content-workspace-deletion-activity-from-an-infected-device-a5b3429d-f1da-42b9-883c-327ecb7b91ff-0617925d.md) | `ActivityStatusValue has_any "Succeeded"`<br>`OperationNameValue has_any "/workspaces/computes/delete"` |

### Defender Custom Detections (19)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-xdr-6e575295-a7e6-464c-8192-3e1d8fd6a990-b5d666e2.md) |  |

**In solution [Azure Activity](../solutions/azure-activity.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Azure Machine Learning Write Operations](../content/azure-activity-azure-machine-learning-write-operations-xdr-68c89998-8052-4c80-a1f6-9d81060b6d57-b2e75dea.md) | `OperationNameValue !contains "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE"`<br>`OperationNameValue contains "write"`<br>`ResourceProviderValue == "MICROSOFT.MACHINELEARNINGSERVICES"` |
| [Creation of expensive computes in Azure](../content/azure-activity-creation-of-expensive-computes-in-azure-xdr-9736e5f1-7b6e-4bfb-a708-e53ff1d182c3-6e11a2bb.md) | `ActivityStatusValue startswith "Accept"`<br>`Properties has "vmSize"` |
| [Mass Cloud resource deletions Time Series Anomaly](../content/azure-activity-mass-cloud-resource-deletions-time-series-anomaly-xdr-ed43bdb7-eaab-4ea4-be52-6951fcfa7e3b-6ae2a83a.md) |  |
| [Microsoft Entra ID Hybrid Health AD FS New Server](../content/azure-activity-microsoft-entra-id-hybrid-health-ad-fs-new-server-xdr-88f453ff-7b9e-45bb-8c12-4058ca5e44ee-9833ae07.md) | `CategoryValue == "Administrative"`<br>`OperationNameValue == "Microsoft.ADHybridHealthService/services/servicemembers/action"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` |
| [Microsoft Entra ID Hybrid Health AD FS Service Delete](../content/azure-activity-microsoft-entra-id-hybrid-health-ad-fs-service-delete-xdr-86a036b2-3686-42eb-b417-909fc0867771-32f55bab.md) | `CategoryValue == "Administrative"`<br>`OperationNameValue == "Microsoft.ADHybridHealthService/services/delete"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` |
| [Microsoft Entra ID Hybrid Health AD FS Suspicious Application](../content/azure-activity-microsoft-entra-id-hybrid-health-ad-fs-suspicious-application-xdr-d9938c3b-16f9-444d-bc22-ea9a9110e0fd-8178f91c.md) | `CategoryValue == "Administrative"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` |
| [NRT Creation of expensive computes in Azure](../content/azure-activity-nrt-creation-of-expensive-computes-in-azure-xdr-56fe0db0-6779-46fa-b3c5-006082a53064-e2e2ee1c.md) | `ActivityStatusValue startswith "Accept"`<br>`OperationNameValue in "microsoft.compute/virtualmachines/write,microsoft.resources/deployments/write"`<br>`Properties has "vmSize"` |
| [NRT Microsoft Entra ID Hybrid Health AD FS New Server](../content/azure-activity-nrt-microsoft-entra-id-hybrid-health-ad-fs-new-server-xdr-ec491363-5fe7-4eff-b68e-f42dcb76fcf6-2285d21e.md) | `CategoryValue == "Administrative"`<br>`OperationNameValue == "Microsoft.ADHybridHealthService/services/servicemembers/action"`<br>`ResourceId has "AdFederationService"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"` |
| [New CloudShell User](../content/azure-activity-new-cloudshell-user-xdr-6d7214d9-4a28-44df-aafb-0910b9e6ae3e-22160888.md) | `ActivityStatusValue == "Success"`<br>`OperationNameValue in "Microsoft.Storage/storageAccounts/listKeys/action,Microsoft.Storage/storageAccounts/write"`<br>`ResourceGroup has "cloud-shell"` |
| [Rare subscription-level operations in Azure](../content/azure-activity-rare-subscription-level-operations-in-azure-xdr-23de46ea-c425-4a77-b456-511ae4855d69-a329c9de.md) |  |
| [Subscription moved to another tenant](../content/azure-activity-subscription-moved-to-another-tenant-xdr-48c026d8-7f36-4a95-9568-6f1420d66e37-0460dbed.md) | `CategoryValue == "Security"`<br>`OperationNameValue == "Microsoft.Subscription/updateTenant/action"` |
| [Suspicious Resource deployment](../content/azure-activity-suspicious-resource-deployment-xdr-9fb57e58-3ed8-4b89-afcf-c8e786508b1c-c45c1c44.md) |  |
| [Suspicious granting of permissions to an account](../content/azure-activity-suspicious-granting-of-permissions-to-an-account-xdr-b2c15736-b9eb-4dae-8b02-3016b6a45a32-ff6c141e.md) |  |
| [Suspicious number of resource creation or deployment activities](../content/azure-activity-suspicious-number-of-resource-creation-or-deployment-activities-xdr-361dd1e3-1c11-491e-82a3-bb2e44ac36ba-895fa2c2.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `ActivityStatusValue == "Succeeded"`<br>`OperationNameValue contains "Microsoft.SecurityInsights/dataConnectors/"`

| Content Item |
|:-------------|
| [M2131_DataConnectorAddedChangedRemoved](../content/maturitymodelforeventlogmanagementm2131-m2131-dataconnectoraddedchangedremoved-xdr-eeb11b6b-e626-4228-b74d-3e730dca8999-d8ab5783.md) |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):** `OperationNameValue endswith "delete"`

| Content Item |
|:-------------|
| [Threat Essentials - Mass Cloud resource deletions Time Series Anomaly](../content/securitythreatessentialsolution-threat-essentials-mass-cloud-resource-deletions-time-series-anomaly-xdr-fa2658fe-3714-4c55-bb12-2b7275c628e8-c600f342.md) |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Email entity to AzureActivity](../content/threat-intelligence-new-ti-map-email-entity-to-azureactivity-xdr-a9a4d1ee-0f52-4a1f-8def-a2fb4462104c-9b656765.md) |  |
| [TI Map IP Entity to AzureActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-azureactivity-xdr-7a0c9989-1618-4126-9290-fb77b976d181-16b1e8a9.md) |  |

### Hunting Queries (39)

**In solution [Azure Activity](../solutions/azure-activity.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous Azure Operation Hunting Model](../content/azure-activity-anomalous-azure-operation-hunting-model-43cb0347-bdcc-4e83-af5a-cebbd03971d8-cab991db.md) |  |
| [Azure Machine Learning Write Operations](../content/azure-activity-azure-machine-learning-write-operations-26d116bd-324b-4bb8-b102-d4a282607ad7-c243c1ab.md) | `OperationNameValue !contains "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE"`<br>`OperationNameValue contains "write"`<br>`ResourceProviderValue == "MICROSOFT.MACHINELEARNINGSERVICES"` |
| [Azure Network Security Group NSG Administrative Operations](../content/azure-activity-azure-network-security-group-nsg-administrative-operations-e94d6756-981c-4f02-9a81-d006d80c8b41-633c60f3.md) | `ActivitySubstatusValue in "Accepted,Created,OK"` |
| [Azure VM Run Command executed from Azure IP address](../content/azure-activity-azure-vm-run-command-executed-from-azure-ip-address-efe843ca-3ce7-4896-9f8b-f2c374ae6527-1a85a75b.md) | `Authorization has "virtualMachines"`<br>`OperationNameValue == "Microsoft.Compute/virtualMachines/runCommand/action"` |
| [Azure Virtual Network Subnets Administrative Operations](../content/azure-activity-azure-virtual-network-subnets-administrative-operations-57784ba5-7791-422e-916f-65ef94fe1dbb-9d2f39f9.md) | `ActivitySubstatusValue in "Accepted,Created"`<br>`CategoryValue == "Administrative"` |
| [Azure storage key enumeration](../content/azure-activity-azure-storage-key-enumeration-5d2399f9-ea5c-4e67-9435-1fba745f3a39-dc9ad5ce.md) | `ActivityStatusValue == "Succeeded"`<br>`OperationNameValue == "microsoft.storage/storageaccounts/listkeys/action"` |
| [AzureActivity Administration From VPS Providers](../content/azure-activity-azureactivity-administration-from-vps-providers-1b8779c9-abf2-444f-a21f-437b8f90ac4a-2a957dc6.md) | `CategoryValue == "Administrative"` |
| [Common deployed resources](../content/azure-activity-common-deployed-resources-0278e3b8-9899-45c5-8928-700cd80d2d80-cd2dd606.md) | `ActivityStatusValue == "Succeeded"` |
| [Creation of an anomalous number of resources](../content/azure-activity-creation-of-an-anomalous-number-of-resources-a09e6368-065b-4f1e-a4ce-b1b3a64b493b-70888297.md) | `ActivityStatusValue == "Succeeded"`<br>`OperationNameValue in "microsoft.compute/virtualMachines/write,microsoft.resources/deployments/write"` |
| [Granting permissions to account](../content/azure-activity-granting-permissions-to-account-860cda84-765b-4273-af44-958b7cca85f7-74a48e32.md) | `ActivityStatus == "Succeeded"`<br>`OperationName == "Create role assignment"` |
| [Microsoft Sentinel Analytics Rules Administrative Operations](../content/azure-activity-microsoft-sentinel-analytics-rules-administrative-operations-ef7ef44e-6129-4d8e-94fe-b5530415d8e5-4b1b530d.md) | `ActivitySubstatusValue in "Created,OK"`<br>`CategoryValue == "Administrative"` |
| [Microsoft Sentinel Connectors Administrative Operations](../content/azure-activity-microsoft-sentinel-connectors-administrative-operations-17201aa8-0916-4078-a020-7ea3a9262889-4cf8c28d.md) | `ActivitySubstatusValue in "Created,OK"` |
| [Microsoft Sentinel Workbooks Administrative Operations](../content/azure-activity-microsoft-sentinel-workbooks-administrative-operations-5a1f9655-c893-4091-8dc0-7f11d7676506-d2f3274a.md) | `ActivitySubstatusValue in "Created,OK"` |
| [Port opened for an Azure Resource](../content/azure-activity-port-opened-for-an-azure-resource-9e146876-e303-49af-b847-b029d1a66852-03c8ef50.md) | `ActivityStatusValue == "Accepted"`<br>`OperationNameValue endswith "write"`<br>`OperationNameValue has_any "ipfilterrules"` |
| [Rare Custom Script Extension](../content/azure-activity-rare-custom-script-extension-81fd68a2-9ad6-4a1c-7bd7-18efe5c99081-a79becd9.md) | `OperationName == "Create or Update Virtual Machine Extension"` |

**In solution [Cloud Service Threat Protection Essentials](../solutions/cloud-service-threat-protection-essentials.md):** `ActivityStatusValue has_any "Succeeded"`<br>`Properties contains "publicipaddress"`

| Hunting Query |
|:-------------|
| [Azure Resources Assigned Public IP Addresses](../content/cloud-service-threat-protection-essentials-azure-resources-assigned-public-ip-addresses-8d5996b2-7d4c-4dcf-bb0d-0d7fdf0e2c75-5ca26ce3.md) |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Appliance management session followed by RBAC write](../content/hybrid-attack-cloud-&-identity-appliance-management-session-followed-by-rbac-write-80752d7f-8b48-4a80-8eea-0f9f3024f75f-17196699.md) |  |
| [Cloud Run Command followed by kernel persistence indicators on target servers](../content/hybrid-attack-cloud-&-identity-cloud-run-command-followed-by-kernel-persistence-indicators-on-target-ser-b441f4ca-9de2-4dd4-b0de-7c8f869f20a1-49bbe6d8.md) |  |
| [Cross-subscription and resource-group enumeration sweep by single identity](../content/hybrid-attack-cloud-&-identity-cross-subscription-and-resource-group-enumeration-sweep-by-single-identit-8ccbe013-d93f-4db2-ad52-e4ad2d0ad7fd-e54f2c94.md) |  |
| [IAM and subscription enumeration followed by Key Vault operations](../content/hybrid-attack-cloud-&-identity-iam-and-subscription-enumeration-followed-by-key-vault-operations-87ca398d-e3f8-4b2f-b665-57f6600f59fb-6c209476.md) |  |
| [IAM reconnaissance followed by role assignment write attempt](../content/hybrid-attack-cloud-&-identity-iam-reconnaissance-followed-by-role-assignment-write-attempt-9259db24-159e-411d-a893-a9f2c819bdf4-47e2cd7f.md) |  |
| [Identity and app enumeration followed by novel non-interactive tuple](../content/hybrid-attack-cloud-&-identity-identity-and-app-enumeration-followed-by-novel-non-interactive-tuple-c59f5f45-42fc-4f30-9f22-08908fc4d1ea-4e94a17e.md) |  |
| [Key Vault discovery followed by data-store access enumeration](../content/hybrid-attack-cloud-&-identity-key-vault-discovery-followed-by-data-store-access-enumeration-48f40e49-cf3d-4f54-8f91-9077f6494186-79855d5a.md) |  |
| [Key Vault harvest to SPN sign-in then out-of-scope resource access](../content/hybrid-attack-cloud-&-identity-key-vault-harvest-to-spn-sign-in-then-out-of-scope-resource-access-9e0f2cf7-e3cb-4de2-a3f0-4a01fca52790-5feab5b0.md) |  |
| [Key Vault secret harvest followed by novel SPN sign-in from non-1P IP](../content/hybrid-attack-cloud-&-identity-key-vault-secret-harvest-followed-by-novel-spn-sign-in-from-non-1p-ip-2b0d36b0-ec89-4bc3-8e7b-c2984c6e8f5d-c75e5795.md) |  |
| [Key Vault secret read then Storage key-auth pivot](../content/hybrid-attack-cloud-&-identity-key-vault-secret-read-then-storage-key-auth-pivot-1af2ec86-70ef-4d66-b3db-dfcbcb0167bd-571cd836.md) |  |
| [Key Vault secret read then partial storage exfil](../content/hybrid-attack-cloud-&-identity-key-vault-secret-read-then-partial-storage-exfil-0f9db4ae-4ec1-4baf-b6e1-a6d7af5d36f6-891da7bb.md) |  |
| [Multi-service network exposure followed by key and data access](../content/hybrid-attack-cloud-&-identity-multi-service-network-exposure-followed-by-key-and-data-access-baebef19-9013-4e90-8511-92c036ca2710-f445ed0c.md) |  |
| [Novel SPN sign-in followed by Azure RBAC write](../content/hybrid-attack-cloud-&-identity-novel-spn-sign-in-followed-by-azure-rbac-write-4ad6abf5-d8a4-4f1d-a39f-8d8eb1dfc7e2-837d745f.md) |  |
| [Novel identity then Key Vault secret burst](../content/hybrid-attack-cloud-&-identity-novel-identity-then-key-vault-secret-burst-7d8e22b3-2f90-4f2d-ae4d-bf2e8059cb11-ea7a919e.md) |  |
| [Novel sign-in context followed by IAM reconnaissance burst](../content/hybrid-attack-cloud-&-identity-novel-sign-in-context-followed-by-iam-reconnaissance-burst-a7e1e6bf-7a91-4ec7-91b2-13322089e3d8-737590ad.md) |  |
| [Suspicious sign-in followed by cloud network exposure writes](../content/hybrid-attack-cloud-&-identity-suspicious-sign-in-followed-by-cloud-network-exposure-writes-ae4f0362-8ba1-43db-9899-4d05e0890133-1c5c2934.md) |  |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `OperationName contains "delete"`<br>`OperationName contains "remove"`

| Hunting Query |
|:-------------|
| [Insider Risk_Possible Sabotage](../content/microsoftpurviewinsiderriskmanagement-insider-risk-possible-sabotage-3201b17a-06e1-4a8d-8157-c69345baa808-cead04e6.md) |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous Resource Creation and related Network Activity](../content/standalone-content-anomalous-resource-creation-and-related-network-activity-ac25d05d-362d-4a8d-b4e7-58c0edd2379c-4c2ca03a.md) |  |
| [Azure CloudShell Usage](../content/standalone-content-azure-cloudshell-usage-42831fb3-f61d-41e9-95d9-f08797479a0e-b432effb.md) | `ActivityStatusValue == "Success"`<br>`OperationNameValue == "Microsoft.Storage/storageAccounts/listKeys/action"`<br>`OperationNameValue != "Microsoft.Storage/storageAccounts/listKeys/action"`<br>`ResourceGroup has "cloud-shell-storage"` |
| [Azure rare subscription level operations](../content/standalone-content-azure-rare-subscription-level-operations-ef05eb0d-38ce-454e-a39d-4e42801be8b9-4a419014.md) |  |
| [User Granted Access and created resources](../content/standalone-content-user-granted-access-and-created-resources-b6baa3bb-a231-4e50-8ad1-4e28a958a0d3-539e3d9e.md) |  |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Azure VM Run Command linked with MDE](../content/github-only-azure-vm-run-command-linked-with-mde-55fbc363-6cc9-4201-bd68-d980b612082b-bf841a1b.md) | `Authorization has "virtualMachines"`<br>`OperationNameValue == "Microsoft.Compute/virtualMachines/runCommand/action"` |
| [Storage Account Key Enumeration](../content/github-only-storage-account-key-enumeration-f19f913f-292a-41ed-9ac0-f3ea5e703d36-1724f133.md) | `ActivityStatus == "Succeeded"` |

### Workbooks (30)

**In solution [Azure Activity](../solutions/azure-activity.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureActivity](../content/azure-activity-azureactivity-dc7bc453.md) | `Level in "Error,Informational,Warning"` |
| [AzureServiceHealthWorkbook](../content/azure-activity-azureservicehealthworkbook-d3085bda.md) | `CategoryValue == "ServiceHealth"`<br>`Level in "Error,Information,Warning"` |

**In solution [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md):** `ActivityStatusValue == "Succeeded"`<br>`Caller has "@"`

| Workbook |
|:-------------|
| [Workbook-AzureSQLSecurity](../content/azure-sql-database-solution-for-sentinel-workbook-azuresqlsecurity-2448278c.md) |

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `ActivityStatusValue in "Succeeded,Success"`<br>`OperationName in "Add member to role,Add user,AzureFirewallIDSLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create"`<br>`OperationName contains "delete"`<br>`OperationName contains "lockbox"`<br>`OperationName contains "remove"`<br>`OperationName contains "update"`<br>`OperationNameValue contains "recovery"`<br>`OperationNameValue startswith "Microsoft.KeyVault"`<br>`OperationNameValue startswith "Microsoft.Logic"`

| Workbook |
|:-------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `OperationName contains "PIM"`

| Workbook |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `OperationName in "Add member to role,Add user,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "Add"`<br>`OperationName contains "Audit"`<br>`OperationName contains "Change"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Log"`<br>`OperationName contains "Monitor"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationName contains "Update"`<br>`OperationName contains "Write"`<br>`OperationName contains "reset"`<br>`OperationNameValue contains "Insights"`

| Workbook |
|:-------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):** `ActivityStatusValue == "Success"`<br>`Caller contains "@"`<br>`OperationName in "Add app role assignment to service principal,Add delegated permission grant,Add service principal credentials,Admin deleted security info,Admin registered security info,Admin updated security info,Consent to application,GetBlob,ListBlobs,ListBlobsHierarchySegment,ListContainersSegment,Set domain authentication,Set federation settings on domain,User changed default security info,User deleted security info,User registered security info,User updated security info"`<br>`OperationName has_any "clusterrolebindings,rolebindings"`<br>`OperationName has_any "cronjobs,daemonsets"`<br>`OperationName has_any "cronjobs/create,daemonsets/create"`<br>`OperationNameValue == "Microsoft.Authorization/roleAssignments/delete"`<br>`OperationNameValue contains "WebApplicationFirewall"`<br>`OperationNameValue contains "azureFirewall"`<br>`OperationNameValue contains "firewallPolicies"`<br>`OperationNameValue contains "networkSecurityGroup"`<br>`OperationNameValue contains "roleAssignments"`<br>`OperationNameValue contains "routeTable"`<br>`OperationNameValue contains "routes/"`<br>`OperationNameValue contains "subnets"`<br>`OperationNameValue contains "virtualNetworkGateway"`

| Workbook |
|:-------------|
| [HybridAttack-Cloud&Identity](../content/hybrid-attack-cloud-&-identity-hybridattack-cloud&identity-847f4a4f.md) |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Lumen-Threat-Feed-Overview](../content/lumen-defender-threat-feed-lumen-threat-feed-overview-139c887c.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `ActivityStatusValue == "Success"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,Reset user password,Update user"`<br>`OperationName !contains "external"`<br>`OperationName !contains "invite"`<br>`OperationName !contains "licnense"`<br>`OperationName contains "group"`<br>`OperationName contains "member"`<br>`OperationName contains "principal"`<br>`OperationName contains "role"`<br>`OperationName contains "user"`<br>`OperationNameValue contains "Microsoft.Network/loadBalancers/"`<br>`OperationNameValue contains "Network"`<br>`ResourceProviderValue in "MICROSOFT.CONTAINERSERVICE,MICROSOFT.LOGIC"`

| Workbook |
|:-------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `ActivityStatus in "Accepted,Succeeded"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`OperationName in "Add member to role,Add user,Consent to application,Create Deployment,Create or Update Virtual Machine,Create role assignment,List Storage Account Keys,Reset user password,Update user"`<br>`OperationName in "Set domain authentication,Set federation settings on domain,Sign-in activity"`<br>`OperationName != "Consent to application"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Update"`<br>`OperationName contains "delet"`<br>`OperationName contains "delete"`<br>`OperationName contains "remove"`<br>`OperationName has "Create"`<br>`OperationName has_any "Create,Update"`<br>`OperationName has_any "Ip,Security Rule"`

| Workbook |
|:-------------|
| [InsiderRiskManagement](../content/microsoftpurviewinsiderriskmanagement-insiderriskmanagement-37830b82.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `ActivityStatusValue in "Succeeded,Success"`<br>`OperationName contains "Delete"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationNameValue contains "cluster"`<br>`OperationNameValue contains "insights"`<br>`OperationNameValue contains "storage"`<br>`OperationNameValue startswith "Microsoft.Logic"`

| Workbook |
|:-------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |

**In solution [SOC Handbook](../solutions/soc-handbook.md):** `OperationName == "Consent to application"`<br>`OperationName == "Disable Strong Authentication"`<br>`OperationName contains "password"`

| Workbook |
|:-------------|
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-6426e0a3.md) |  |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DynamicThreatModeling&Response](../content/threatanalysis&response-dynamicthreatmodeling&response-54123c47.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `ActivityStatusValue in "Succeeded,Success"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,AzureFirewallThreatIntelLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationNameValue startswith "Microsoft.Logic"`

| Workbook |
|:-------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureActivity](../content/github-only-azureactivity-31e8481e.md) | `Level in "Error,Informational,Warning"` |
| [AzureLogCoverage](../content/github-only-azurelogcoverage-05245bb5.md) |  |
| [AzureServiceHealthWorkbook](../content/github-only-azureservicehealthworkbook-c0a0870d.md) | `CategoryValue == "ServiceHealth"`<br>`Level in "Error,Information,Warning"` |
| [AzureThreatResearchMatrixWorkbook](../content/github-only-azurethreatresearchmatrixworkbook-50f10e78.md) | `ActivityStatus == "Succeeded"`<br>`ActivityStatusValue in "Accepted,Failed,Start,Succeeded,Success"`<br>`ActivityStatusValue != "Start"`<br>`ActivityStatusValue has_any "Succeeded"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`CategoryValue == "Security"`<br>`OperationNameValue in "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE,Microsoft.Authorization/policies/deny/action,Microsoft.Authorization/policies/deployIfNotExists/action,Microsoft.Management"`<br>`OperationNameValue in "MICROSOFT.COMPUTE/SNAPSHOTS/WRITE,MICROSOFT.COMPUTE/VIRTUALMACHINES/EXTENSIONS/WRITE,MICROSOFT.MANAGEMENT/MANAGEMENTGROUPS/DELETE,MICROSOFT.MANAGEMENT/MANAGEMENTGROUPS/WRITE,MICROSOFT.RESOURCES/DEPLOYMENTS/VALIDATE/ACTION,MICROSOFT.RESOURCES/SUBSCRIPTIONS/RESOURCEGROUPS/MOVERESOURCES/ACTION,MICROSOFT.SERIALCONSOLE/SERIALPORTS/CONNECT/ACTION,Microsoft.Compute/disks/BeginGetAccess/action,Microsoft.ManagedServices/registrationAssignments/Write"`<br>`OperationNameValue contains "dnszones"`<br>`OperationNameValue endswith "write"`<br>`OperationNameValue has_any "ipfilterrules"`<br>`Properties contains "got moved from tenant"`<br>`Properties contains "publicipaddress"`<br>`ResourceProviderValue == "MICROSOFT.STORAGE"`<br>`_ResourceId contains "VMAccessWindowsPasswordReset"` |
| [CopilotforSecurityMonitoring](../content/github-only-copilotforsecuritymonitoring-b67b6028.md) | `ActivityStatusValue == "Success"`<br>`OperationNameValue in "MICROSOFT.SECURITYCOPILOT/CAPACITIES/WRITE,MICROSOFT.SECURITYCOPILOT/REGISTER/ACTION"` |
| [DataCollectionHealthMonitoring](../content/github-only-datacollectionhealthmonitoring-360bf8be.md) |  |
| [Data_Latency_Workbook](../content/github-only-data-latency-workbook-6c04e6e6.md) | `ResourceProvider == "Microsoft.HybridCompute"` |
| [DoDZeroTrustWorkbook](../content/github-only-dodzerotrustworkbook-844294c8.md) | `Caller contains "@"`<br>`OperationName in "Add app role assignment grant to user,Add application,Add group,Add member to role,Add member to role completed (PIM activation),Add user,Create access package,Reset user password,Update conditional access policy,Update user,User requests access package assignment"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create access package"`<br>`OperationName contains "permanent"`<br>`OperationName has "User requests access package assignment"`<br>`OperationName has "application"` |
| [InvestigationInsights](../content/github-only-investigationinsights-8694eaf8.md) | `OperationName == "Consent to application"`<br>`OperationName == "Disable Strong Authentication"`<br>`OperationName contains "password"` |
| [MicrosoftSentinelDeploymentandMigrationTracker](../content/github-only-microsoftsentineldeploymentandmigrationtracker-1aa72202.md) |  |
| [PlaybookHealth](../content/github-only-playbookhealth-6ce06262.md) | `OperationName == "Microsoft.Logic/workflows/workflowRunCompleted"`<br>`OperationName has "Create"`<br>`OperationName has "Delete"`<br>`OperationName has "Disable"`<br>`OperationName has "Enable"`<br>`OperationName has "set"`<br>`OperationName startswith "Microsoft.Logic/workflows/workflowAction"`<br>`OperationName startswith "Microsoft.Logic/workflows/workflowRun"`<br>`OperationName startswith "Microsoft.Logic/workflows/workflowRunCompleted"`<br>`OperationName startswith "Microsoft.Logic/workflows/workflowTrigger"`<br>`ResourceProviderValue in "Microsoft.Logic,Microsoft.Web"` |
| [SensitiveOperationsinAzureActivityLogReview](../content/github-only-sensitiveoperationsinazureactivitylogreview-eb1864d3.md) | `ActivityStatus == "Succeeded"`<br>`ActivityStatusValue in "Accepted,Failed"`<br>`ActivityStatusValue has_any "Succeeded"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`OperationName == "Create or Update Virtual Machine Extension"`<br>`OperationNameValue in "Microsoft.Authorization/policies/deny/action,Microsoft.Authorization/policies/deployIfNotExists/action"`<br>`OperationNameValue in "MICROSOFT.RESOURCES/DEPLOYMENTS/VALIDATE/ACTION,Microsoft.Compute/disks/BeginGetAccess/action,Microsoft.ManagedServices/registrationAssignments/Write"`<br>`OperationNameValue contains "dnszones"`<br>`OperationNameValue endswith "write"`<br>`OperationNameValue has_any "ipfilterrules"`<br>`Properties contains "publicipaddress"`<br>`_ResourceId contains "VMAccessWindowsPasswordReset"` |
| [SentinelWorkspaceReconTools](../content/github-only-sentinelworkspacerecontools-74b07e4a.md) |  |
| [WorkspaceAuditing](../content/github-only-workspaceauditing-b4e840dd.md) | `ActivityStatusValue contains "Failed"`<br>`ActivityStatusValue contains "Succeeded"`<br>`OperationNameValue contains "SecurityInsights"` |
| [ZeroTrustStrategyWorkbook](../content/github-only-zerotruststrategyworkbook-cd80dc2b.md) | `Caller contains "@"`<br>`OperationName in "Add app role assignment grant to user,Add application,Add group,Add member to role,Add member to role completed (PIM activation),Add user,Create access package,Reset user password,Update conditional access policy,Update user,User requests access package assignment"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create access package"`<br>`OperationName contains "permanent"`<br>`OperationName has "User requests access package assignment"`<br>`OperationName has "application"` |

### Defender Workbooks (10)

**In solution [Azure Activity](../solutions/azure-activity.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [AzureActivity](../content/azure-activity-azureactivity-8aefdd4e-a1c4-5766-a1a9-1cbbf154cc87-13a3896a.md) | `Level in "Error,Informational,Warning"` |
| [AzureServiceHealthWorkbook](../content/azure-activity-azureservicehealthworkbook-725220bb-fbff-5e1b-bc3c-498018de3624-168e2531.md) | `CategoryValue == "ServiceHealth"`<br>`Level in "Error,Information,Warning"` |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `OperationName contains "PIM"`

| Content Item |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `OperationName in "Add member to role,Add user,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "Add"`<br>`OperationName contains "Audit"`<br>`OperationName contains "Change"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Log"`<br>`OperationName contains "Monitor"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationName contains "Update"`<br>`OperationName contains "Write"`<br>`OperationName contains "reset"`<br>`OperationNameValue contains "Insights"`

| Content Item |
|:-------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `ActivityStatusValue == "Success"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,Reset user password,Update user"`<br>`OperationName !contains "external"`<br>`OperationName !contains "invite"`<br>`OperationName !contains "licnense"`<br>`OperationName contains "group"`<br>`OperationName contains "member"`<br>`OperationName contains "principal"`<br>`OperationName contains "role"`<br>`OperationName contains "user"`<br>`OperationNameValue contains "Microsoft.Network/loadBalancers/"`<br>`OperationNameValue contains "Network"`<br>`ResourceProviderValue in "MICROSOFT.CONTAINERSERVICE,MICROSOFT.LOGIC"`

| Content Item |
|:-------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `ActivityStatus in "Accepted,Succeeded"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`OperationName in "Add member to role,Add user,Consent to application,Create Deployment,Create or Update Virtual Machine,Create role assignment,List Storage Account Keys,Reset user password,Update user"`<br>`OperationName in "Set domain authentication,Set federation settings on domain,Sign-in activity"`<br>`OperationName != "Consent to application"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Update"`<br>`OperationName contains "delet"`<br>`OperationName contains "delete"`<br>`OperationName contains "remove"`<br>`OperationName has "Create"`<br>`OperationName has_any "Create,Update"`<br>`OperationName has_any "Ip,Security Rule"`

| Content Item |
|:-------------|
| [Insider Risk Management](../content/microsoftpurviewinsiderriskmanagement-insider-risk-management-a64cd54c-4dbc-5796-854d-1516c9fe1892-0584c18a.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `ActivityStatusValue in "Succeeded,Success"`<br>`OperationName contains "Delete"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationNameValue contains "cluster"`<br>`OperationNameValue contains "insights"`<br>`OperationNameValue contains "storage"`<br>`OperationNameValue startswith "Microsoft.Logic"`

| Content Item |
|:-------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `OperationNameValue has_any "write"`

| Content Item |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-92992aac-b0c0-5748-9d46-9439c3d9a2b7-2062b30a.md) |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dynamic Threat Modeling Response](../content/threatanalysis&response-dynamic-threat-modeling-response-10651302-bb47-53a9-a6d8-ad6134d83582-5ac6388b.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `ActivityStatusValue in "Succeeded,Success"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,AzureFirewallThreatIntelLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationNameValue startswith "Microsoft.Logic"`

| Content Item |
|:-------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |

## Parsers Using This Table (1)

### ASIM Parsers (1) — Selection Criteria: `CategoryValue == "Administrative"`

| Parser | Schema | Product |
|:-------|:-------|:--------|
| [ASimAuditEventAzureActivity](../asim/asimauditeventazureactivity.md) | AuditEvent | Microsoft Azure |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.aad/domainservices`
- `microsoft.azureadgraph/tenants`
- `microsoft.containerservice/managedclusters`
- `microsoft.apimanagement/service`
- `microsoft.appconfiguration/configurationstores`
- `microsoft.network/applicationgateways`
- `microsoft.servicenetworking/trafficcontrollers`
- `microsoft.web/sites`
- `microsoft.kubernetes/connectedclusters`
- `microsoft.toolchainorchestrator/diagnostics`
- `microsoft.attestation/attestationproviders`
- `microsoft.cache/redis`
- `microsoft.cdn/profiles`
- `microsoft.hardwaresecuritymodules/cloudhsmclusters`
- `microsoft.communication/communicationservices`
- `microsoft.documentdb/databaseaccounts`
- `microsoft.datacollaboration/workspaces`
- `microsoft.digitaltwins/digitaltwinsinstances`
- `microsoft.network/dnsresolverpolicies`
- `microsoft.eventgrid/namespaces`
- `microsoft.eventgrid/topics`
- `microsoft.eventhub/namespaces`
- `microsoft.network/azurefirewalls`
- `microsoft.dashboard/grafana`
- `microsoft.keyvault/vaults`
- `microsoft.loadtestservice/loadtests`
- `microsoft.managednetworkfabric/networkdevices`
- `microsoft.documentdb/cassandraclusters`
- `microsoft.documentdb/mongoclusters`
- `microsoft.dashboard/dashboard`
- `microsoft.networkcloud/baremetalmachines`
- `microsoft.networkcloud/clustermanagers`
- `microsoft.networkcloud/clusters`
- `microsoft.networkcloud/storageappliances`
- `microsoft.network/loadbalancers`
- `microsoft.purview/accounts`
- `microsoft.quantum/provideraccounts`
- `microsoft.quantum/workspaces`
- `microsoft.recoveryservices/vaults`
- `microsoft.relay/namespaces`
- `microsoft.servicebus/namespaces`
- `microsoft.sql/servers`
- `microsoft.networkfunction/azuretrafficcollectors`
- `microsoft.network/networkmanagers`
- `microsoft.botservice/botservices`
- `microsoft.chaos/experiments`
- `microsoft.cognitiveservices/accounts`
- `microsoft.connectedcache/cachenodes`
- `microsoft.connectedvehicle/platformaccounts`
- `microsoft.network/networkwatchers/connectionmonitors`
- `microsoft.app/managedenvironments`
- `microsoft.d365customerinsights/instances`
- `microsoft.databricks/workspaces`
- `microsoft.dbformysql/flexibleservers`
- `microsoft.dbforpostgresql/flexibleservers`
- `microsoft.devcenter/devcenters`
- `microsoft.devopsinfrastructure/pools`
- `microsoft.discovery/bookshelves`
- `microsoft.discovery/supercomputers`
- `microsoft.discovery/workspaces`
- `microsoft.durabletask/schedulers`
- `microsoft.experimentation/experimentworkspaces`
- `microsoft.hdinsight/clusters`
- `microsoft.compute/virtualmachines`
- `microsoft.logic/integrationaccounts`
- `microsoft.machinelearningservices/workspaces`
- `microsoft.machinelearningservices/registries`
- `microsoft.media/mediaservices`
- `microsoft.azureplaywrightservice/accounts`
- `microsoft.graph/tenants`
- `microsoft.networkanalytics/dataproducts`
- `microsoft.network/networkvirtualappliances`
- `microsoft.onlineexperimentation/workspaces`
- `microsoft.storage/storageaccounts`
- `microsoft.storagecache/amlfilesytems`
- `microsoft.storagemover/storagemovers`
- `microsoft.synapse/workspaces`
- `microsoft.edge/diagnostics`
- `microsoft.desktopvirtualization/hostpools`
- `microsoft.zerotrustsegmentation/segmentationmanagers`
- `default`
- `subscription`
- `resourcegroup`
- `microsoft.signalrservice/webpubsub`
- `microsoft.insights/components`
- `microsoft.desktopvirtualization/applicationgroups`
- `microsoft.desktopvirtualization/workspaces`
- `microsoft.timeseriesinsights/environments`
- `microsoft.workloadmonitor/monitors`
- `microsoft.analysisservices/servers`
- `microsoft.batch/batchaccounts`
- `microsoft.appplatform/spring`
- `microsoft.signalrservice/signalr`
- `microsoft.containerregistry/registries`
- `microsoft.kusto/clusters`
- `microsoft.blockchain/blockchainmembers`
- `microsoft.eventgrid/domains`
- `microsoft.eventgrid/partnernamespaces`
- `microsoft.eventgrid/partnertopics`
- `microsoft.eventgrid/systemtopics`
- `microsoft.conenctedvmwarevsphere/virtualmachines`
- `microsoft.azurestackhci/virtualmachines`
- `microsoft.scvmm/virtualmachines`
- `microsoft.compute/virtualmachinescalesets`
- `microsoft.hybridcontainerservice/provisionedclusters`
- `microsoft.insights/autoscalesettings`
- `microsoft.devices/iothubs`
- `microsoft.servicefabric/clusters`
- `microsoft.logic/workflows`
- `microsoft.automation/automationaccounts`
- `microsoft.datafactory/factories`
- `microsoft.datalakestore/accounts`
- `microsoft.datalakeanalytics/accounts`
- `microsoft.powerbidedicated/capacities`
- `microsoft.datashare/accounts`
- `microsoft.sql/managedinstances`
- `microsoft.sql/servers/databases`
- `microsoft.dbformysql/servers`
- `microsoft.dbforpostgresql/servers`
- `microsoft.dbforpostgresql/serversv2`
- `microsoft.dbformariadb/servers`
- `microsoft.devices/provisioningservices`
- `microsoft.network/expressroutecircuits`
- `microsoft.network/frontdoors`
- `microsoft.network/networkinterfaces`
- `microsoft.network/networksecuritygroups`
- `microsoft.network/publicipaddresses`
- `microsoft.network/trafficmanagerprofiles`
- `microsoft.network/virtualnetworkgateways`
- `microsoft.network/vpngateways`
- `microsoft.network/virtualnetworks`
- `microsoft.search/searchservices`
- `microsoft.streamanalytics/streamingjobs`
- `microsoft.network/bastionhosts`
- `microsoft.healthcareapis/services`

## Selection Criteria Summary (44 criteria, 68 total references)

References by type: 0 connectors, 67 content items, 1 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `CategoryValue == "Administrative"`<br>`OperationNameValue == "Microsoft.ADHybridHealthService/services/servicemembers/action"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` | - | 3 | - | - | **3** |
| `ActivityStatusValue startswith "Accept"`<br>`Properties has "vmSize"` | - | 3 | - | - | **3** |
| `OperationNameValue !contains "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE"`<br>`OperationNameValue contains "write"`<br>`ResourceProviderValue == "MICROSOFT.MACHINELEARNINGSERVICES"` | - | 3 | - | - | **3** |
| `OperationNameValue endswith "delete"` | - | 3 | - | - | **3** |
| `CategoryValue == "Administrative"`<br>`OperationNameValue == "Microsoft.ADHybridHealthService/services/delete"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` | - | 2 | - | - | **2** |
| `CategoryValue == "Administrative"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"`<br>`_ResourceId has "AdFederationService"` | - | 2 | - | - | **2** |
| `ActivityStatusValue == "Success"`<br>`OperationNameValue in "Microsoft.Storage/storageAccounts/listKeys/action,Microsoft.Storage/storageAccounts/write"`<br>`ResourceGroup has "cloud-shell"` | - | 2 | - | - | **2** |
| `CategoryValue == "Security"`<br>`OperationNameValue == "Microsoft.Subscription/updateTenant/action"` | - | 2 | - | - | **2** |
| `ActivityStatusValue == "Succeeded"`<br>`OperationNameValue contains "Microsoft.SecurityInsights/dataConnectors/"` | - | 2 | - | - | **2** |
| `CategoryValue == "Administrative"` | - | 1 | 1 | - | **2** |
| `Authorization has "virtualMachines"`<br>`OperationNameValue == "Microsoft.Compute/virtualMachines/runCommand/action"` | - | 2 | - | - | **2** |
| `ActivitySubstatusValue in "Created,OK"` | - | 2 | - | - | **2** |
| `Level in "Error,Informational,Warning"` | - | 2 | - | - | **2** |
| `CategoryValue == "ServiceHealth"`<br>`Level in "Error,Information,Warning"` | - | 2 | - | - | **2** |
| `OperationName contains "PIM"` | - | 2 | - | - | **2** |
| `OperationName in "Add member to role,Add user,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "Add"`<br>`OperationName contains "Audit"`<br>`OperationName contains "Change"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Log"`<br>`OperationName contains "Monitor"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationName contains "Update"`<br>`OperationName contains "Write"`<br>`OperationName contains "reset"`<br>`OperationNameValue contains "Insights"` | - | 2 | - | - | **2** |
| `ActivityStatusValue == "Success"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,Reset user password,Update user"`<br>`OperationName !contains "external"`<br>`OperationName !contains "invite"`<br>`OperationName !contains "licnense"`<br>`OperationName contains "group"`<br>`OperationName contains "member"`<br>`OperationName contains "principal"`<br>`OperationName contains "role"`<br>`OperationName contains "user"`<br>`OperationNameValue contains "Microsoft.Network/loadBalancers/"`<br>`OperationNameValue contains "Network"`<br>`ResourceProviderValue in "MICROSOFT.CONTAINERSERVICE,MICROSOFT.LOGIC"` | - | 2 | - | - | **2** |
| `ActivityStatus in "Accepted,Succeeded"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`OperationName in "Add member to role,Add user,Consent to application,Create Deployment,Create or Update Virtual Machine,Create role assignment,List Storage Account Keys,Reset user password,Update user"`<br>`OperationName in "Set domain authentication,Set federation settings on domain,Sign-in activity"`<br>`OperationName != "Consent to application"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Update"`<br>`OperationName contains "delet"`<br>`OperationName contains "delete"`<br>`OperationName contains "remove"`<br>`OperationName has "Create"`<br>`OperationName has_any "Create,Update"`<br>`OperationName has_any "Ip,Security Rule"` | - | 2 | - | - | **2** |
| `ActivityStatusValue in "Succeeded,Success"`<br>`OperationName contains "Delete"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationNameValue contains "cluster"`<br>`OperationNameValue contains "insights"`<br>`OperationNameValue contains "storage"`<br>`OperationNameValue startswith "Microsoft.Logic"` | - | 2 | - | - | **2** |
| `ActivityStatusValue in "Succeeded,Success"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,AzureFirewallThreatIntelLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationNameValue startswith "Microsoft.Logic"` | - | 2 | - | - | **2** |
| `Authorization has "virtualMachines"`<br>`Caller contains "@"`<br>`OperationNameValue == "MICROSOFT.COMPUTE/VIRTUALMACHINES/RUNCOMMAND/ACTION"` | - | 1 | - | - | **1** |
| `ActivityStatusValue has_any "Success"`<br>`Caller has "@"`<br>`OperationNameValue == "MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/DELETE"`<br>`OperationNameValue != "MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/DELETE"`<br>`OperationNameValue endswith "/DELETE"` | - | 1 | - | - | **1** |
| `Authorization has "virtualMachines"`<br>`OperationNameValue == "MICROSOFT.COMPUTE/VIRTUALMACHINES/RUNCOMMAND/ACTION"` | - | 1 | - | - | **1** |
| `ActivityStatusValue has_any "Succeeded"`<br>`OperationNameValue has_any "/workspaces/computes/delete"` | - | 1 | - | - | **1** |
| `CategoryValue == "Administrative"`<br>`OperationNameValue == "Microsoft.ADHybridHealthService/services/servicemembers/action"`<br>`ResourceId has "AdFederationService"`<br>`ResourceProviderValue == "Microsoft.ADHybridHealthService"` | - | 1 | - | - | **1** |
| `ActivityStatusValue startswith "Accept"`<br>`OperationNameValue in "microsoft.compute/virtualmachines/write,microsoft.resources/deployments/write"`<br>`Properties has "vmSize"` | - | 1 | - | - | **1** |
| `ActivitySubstatusValue in "Created,OK"`<br>`CategoryValue == "Administrative"` | - | 1 | - | - | **1** |
| `ActivityStatusValue == "Succeeded"`<br>`OperationNameValue == "microsoft.storage/storageaccounts/listkeys/action"` | - | 1 | - | - | **1** |
| `ActivitySubstatusValue in "Accepted,Created,OK"` | - | 1 | - | - | **1** |
| `ActivitySubstatusValue in "Accepted,Created"`<br>`CategoryValue == "Administrative"` | - | 1 | - | - | **1** |
| `ActivityStatusValue == "Succeeded"` | - | 1 | - | - | **1** |
| `ActivityStatusValue == "Succeeded"`<br>`OperationNameValue in "microsoft.compute/virtualMachines/write,microsoft.resources/deployments/write"` | - | 1 | - | - | **1** |
| `ActivityStatus == "Succeeded"`<br>`OperationName == "Create role assignment"` | - | 1 | - | - | **1** |
| `ActivityStatusValue == "Accepted"`<br>`OperationNameValue endswith "write"`<br>`OperationNameValue has_any "ipfilterrules"` | - | 1 | - | - | **1** |
| `OperationName == "Create or Update Virtual Machine Extension"` | - | 1 | - | - | **1** |
| `ActivityStatusValue has_any "Succeeded"`<br>`Properties contains "publicipaddress"` | - | 1 | - | - | **1** |
| `OperationName contains "delete"`<br>`OperationName contains "remove"` | - | 1 | - | - | **1** |
| `ActivityStatusValue == "Success"`<br>`OperationNameValue == "Microsoft.Storage/storageAccounts/listKeys/action"`<br>`OperationNameValue != "Microsoft.Storage/storageAccounts/listKeys/action"`<br>`ResourceGroup has "cloud-shell-storage"` | - | 1 | - | - | **1** |
| `ActivityStatus == "Succeeded"` | - | 1 | - | - | **1** |
| `ActivityStatusValue == "Succeeded"`<br>`Caller has "@"` | - | 1 | - | - | **1** |
| `ActivityStatusValue in "Succeeded,Success"`<br>`OperationName in "Add member to role,Add user,AzureFirewallIDSLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create"`<br>`OperationName contains "delete"`<br>`OperationName contains "lockbox"`<br>`OperationName contains "remove"`<br>`OperationName contains "update"`<br>`OperationNameValue contains "recovery"`<br>`OperationNameValue startswith "Microsoft.KeyVault"`<br>`OperationNameValue startswith "Microsoft.Logic"` | - | 1 | - | - | **1** |
| `ActivityStatusValue == "Success"`<br>`Caller contains "@"`<br>`OperationName in "Add app role assignment to service principal,Add delegated permission grant,Add service principal credentials,Admin deleted security info,Admin registered security info,Admin updated security info,Consent to application,GetBlob,ListBlobs,ListBlobsHierarchySegment,ListContainersSegment,Set domain authentication,Set federation settings on domain,User changed default security info,User deleted security info,User registered security info,User updated security info"`<br>`OperationName has_any "clusterrolebindings,rolebindings"`<br>`OperationName has_any "cronjobs,daemonsets"`<br>`OperationName has_any "cronjobs/create,daemonsets/create"`<br>`OperationNameValue == "Microsoft.Authorization/roleAssignments/delete"`<br>`OperationNameValue contains "WebApplicationFirewall"`<br>`OperationNameValue contains "azureFirewall"`<br>`OperationNameValue contains "firewallPolicies"`<br>`OperationNameValue contains "networkSecurityGroup"`<br>`OperationNameValue contains "roleAssignments"`<br>`OperationNameValue contains "routeTable"`<br>`OperationNameValue contains "routes/"`<br>`OperationNameValue contains "subnets"`<br>`OperationNameValue contains "virtualNetworkGateway"` | - | 1 | - | - | **1** |
| `OperationName == "Consent to application"`<br>`OperationName == "Disable Strong Authentication"`<br>`OperationName contains "password"` | - | 1 | - | - | **1** |
| `OperationNameValue has_any "write"` | - | 1 | - | - | **1** |
| **Total** | **0** | **67** | **1** | **0** | **68** |

### ActivityStatus

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Succeeded` | - | 4 | - | - | **4** |
| `Accepted` | - | 2 | - | - | **2** |

### ActivityStatusValue

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Success` | - | 11 | - | - | **11** |
| `Succeeded` | - | 11 | - | - | **11** |
| `startswith Accept` | - | 4 | - | - | **4** |
| `has_any Succeeded` | - | 2 | - | - | **2** |
| `has_any Success` | - | 1 | - | - | **1** |
| `Accepted` | - | 1 | - | - | **1** |

### ActivitySubstatusValue

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Created` | - | 9 | - | - | **9** |
| `OK` | - | 8 | - | - | **8** |
| `Accepted` | - | 2 | - | - | **2** |

### Authorization

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has virtualMachines` | - | 4 | - | - | **4** |

### Caller

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains @` | - | 2 | - | - | **2** |
| `has @` | - | 2 | - | - | **2** |

### CategoryValue

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Administrative` | - | 11 | 1 | - | **12** |
| `Security` | - | 2 | - | - | **2** |
| `ServiceHealth` | - | 2 | - | - | **2** |

### Level

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Error` | - | 4 | - | - | **4** |
| `Warning` | - | 4 | - | - | **4** |
| `Informational` | - | 2 | - | - | **2** |
| `Information` | - | 2 | - | - | **2** |

### OperationName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Add member to role` | - | 9 | - | - | **9** |
| `Add user` | - | 9 | - | - | **9** |
| `Reset user password` | - | 9 | - | - | **9** |
| `Update user` | - | 9 | - | - | **9** |
| `contains PIM` | - | 9 | - | - | **9** |
| `contains Delete` | - | 6 | - | - | **6** |
| `AzureFirewallIDSLog` | - | 5 | - | - | **5** |
| `NetworkSecurityGroupEvents` | - | 5 | - | - | **5** |
| `contains delete` | - | 4 | - | - | **4** |
| `contains remove` | - | 4 | - | - | **4** |
| `contains Create` | - | 4 | - | - | **4** |
| `contains Remove` | - | 4 | - | - | **4** |
| `contains Update` | - | 4 | - | - | **4** |
| `Consent to application` | - | 4 | - | - | **4** |
| `ApplicationGatewayFirewall` | - | 4 | - | - | **4** |
| `Create role assignment` | - | 3 | - | - | **3** |
| `Set domain authentication` | - | 3 | - | - | **3** |
| `Set federation settings on domain` | - | 3 | - | - | **3** |
| `contains Add` | - | 2 | - | - | **2** |
| `contains Audit` | - | 2 | - | - | **2** |
| `contains Change` | - | 2 | - | - | **2** |
| `contains Log` | - | 2 | - | - | **2** |
| `contains Monitor` | - | 2 | - | - | **2** |
| `contains Write` | - | 2 | - | - | **2** |
| `contains reset` | - | 2 | - | - | **2** |
| `!contains external` | - | 2 | - | - | **2** |
| `!contains invite` | - | 2 | - | - | **2** |
| `!contains licnense` | - | 2 | - | - | **2** |
| `contains group` | - | 2 | - | - | **2** |
| `contains member` | - | 2 | - | - | **2** |
| `contains principal` | - | 2 | - | - | **2** |
| `contains role` | - | 2 | - | - | **2** |
| `contains user` | - | 2 | - | - | **2** |
| `Create Deployment` | - | 2 | - | - | **2** |
| `Create or Update Virtual Machine` | - | 2 | - | - | **2** |
| `List Storage Account Keys` | - | 2 | - | - | **2** |
| `Sign-in activity` | - | 2 | - | - | **2** |
| `!= Consent to application` | - | 2 | - | - | **2** |
| `contains delet` | - | 2 | - | - | **2** |
| `has Create` | - | 2 | - | - | **2** |
| `has_any Create` | - | 2 | - | - | **2** |
| `has_any Update` | - | 2 | - | - | **2** |
| `has_any Ip` | - | 2 | - | - | **2** |
| `has_any Security Rule` | - | 2 | - | - | **2** |
| `AzureFirewallThreatIntelLog` | - | 2 | - | - | **2** |
| `Create or Update Virtual Machine Extension` | - | 1 | - | - | **1** |
| `contains create` | - | 1 | - | - | **1** |
| `contains lockbox` | - | 1 | - | - | **1** |
| `contains update` | - | 1 | - | - | **1** |
| `Add app role assignment to service principal` | - | 1 | - | - | **1** |
| `Add delegated permission grant` | - | 1 | - | - | **1** |
| `Add service principal credentials` | - | 1 | - | - | **1** |
| `Admin deleted security info` | - | 1 | - | - | **1** |
| `Admin registered security info` | - | 1 | - | - | **1** |
| `Admin updated security info` | - | 1 | - | - | **1** |
| `GetBlob` | - | 1 | - | - | **1** |
| `ListBlobs` | - | 1 | - | - | **1** |
| `ListBlobsHierarchySegment` | - | 1 | - | - | **1** |
| `ListContainersSegment` | - | 1 | - | - | **1** |
| `User changed default security info` | - | 1 | - | - | **1** |
| `User deleted security info` | - | 1 | - | - | **1** |
| `User registered security info` | - | 1 | - | - | **1** |
| `User updated security info` | - | 1 | - | - | **1** |
| `has_any clusterrolebindings` | - | 1 | - | - | **1** |
| `has_any rolebindings` | - | 1 | - | - | **1** |
| `has_any cronjobs` | - | 1 | - | - | **1** |
| `has_any daemonsets` | - | 1 | - | - | **1** |
| `has_any cronjobs/create` | - | 1 | - | - | **1** |
| `has_any daemonsets/create` | - | 1 | - | - | **1** |
| `Disable Strong Authentication` | - | 1 | - | - | **1** |
| `contains password` | - | 1 | - | - | **1** |

### OperationNameValue

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `startswith Microsoft.Logic` | - | 5 | - | - | **5** |
| `Microsoft.ADHybridHealthService/services/servicemembers/action` | - | 4 | - | - | **4** |
| `!contains MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE` | - | 3 | - | - | **3** |
| `contains write` | - | 3 | - | - | **3** |
| `Microsoft.Storage/storageAccounts/listKeys/action` | - | 3 | - | - | **3** |
| `endswith delete` | - | 3 | - | - | **3** |
| `Microsoft.ADHybridHealthService/services/delete` | - | 2 | - | - | **2** |
| `Microsoft.Storage/storageAccounts/write` | - | 2 | - | - | **2** |
| `Microsoft.Subscription/updateTenant/action` | - | 2 | - | - | **2** |
| `MICROSOFT.COMPUTE/VIRTUALMACHINES/RUNCOMMAND/ACTION` | - | 2 | - | - | **2** |
| `contains Microsoft.SecurityInsights/dataConnectors/` | - | 2 | - | - | **2** |
| `microsoft.resources/deployments/write` | - | 2 | - | - | **2** |
| `Microsoft.Compute/virtualMachines/runCommand/action` | - | 2 | - | - | **2** |
| `contains Insights` | - | 2 | - | - | **2** |
| `contains Microsoft.Network/loadBalancers/` | - | 2 | - | - | **2** |
| `contains Network` | - | 2 | - | - | **2** |
| `contains cluster` | - | 2 | - | - | **2** |
| `contains insights` | - | 2 | - | - | **2** |
| `contains storage` | - | 2 | - | - | **2** |
| `MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/DELETE` | - | 1 | - | - | **1** |
| `!= MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/DELETE` | - | 1 | - | - | **1** |
| `endswith /DELETE` | - | 1 | - | - | **1** |
| `has_any /workspaces/computes/delete` | - | 1 | - | - | **1** |
| `microsoft.compute/virtualmachines/write` | - | 1 | - | - | **1** |
| `microsoft.storage/storageaccounts/listkeys/action` | - | 1 | - | - | **1** |
| `microsoft.compute/virtualMachines/write` | - | 1 | - | - | **1** |
| `endswith write` | - | 1 | - | - | **1** |
| `has_any ipfilterrules` | - | 1 | - | - | **1** |
| `!= Microsoft.Storage/storageAccounts/listKeys/action` | - | 1 | - | - | **1** |
| `contains recovery` | - | 1 | - | - | **1** |
| `startswith Microsoft.KeyVault` | - | 1 | - | - | **1** |
| `Microsoft.Authorization/roleAssignments/delete` | - | 1 | - | - | **1** |
| `contains WebApplicationFirewall` | - | 1 | - | - | **1** |
| `contains azureFirewall` | - | 1 | - | - | **1** |
| `contains firewallPolicies` | - | 1 | - | - | **1** |
| `contains networkSecurityGroup` | - | 1 | - | - | **1** |
| `contains roleAssignments` | - | 1 | - | - | **1** |
| `contains routeTable` | - | 1 | - | - | **1** |
| `contains routes/` | - | 1 | - | - | **1** |
| `contains subnets` | - | 1 | - | - | **1** |
| `contains virtualNetworkGateway` | - | 1 | - | - | **1** |
| `has_any write` | - | 1 | - | - | **1** |

### Properties

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has vmSize` | - | 4 | - | - | **4** |
| `contains publicipaddress` | - | 1 | - | - | **1** |

### ResourceGroup

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has cloud-shell` | - | 2 | - | - | **2** |
| `has cloud-shell-storage` | - | 1 | - | - | **1** |

### ResourceId

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has AdFederationService` | - | 1 | - | - | **1** |

### ResourceProviderValue

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Microsoft.ADHybridHealthService` | - | 8 | - | - | **8** |
| `MICROSOFT.MACHINELEARNINGSERVICES` | - | 3 | - | - | **3** |
| `MICROSOFT.CONTAINERSERVICE` | - | 2 | - | - | **2** |
| `MICROSOFT.LOGIC` | - | 2 | - | - | **2** |

### _ResourceId

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has AdFederationService` | - | 7 | - | - | **7** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

