# AzureDevOpsAuditing

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for AzureDevOpsAuditing table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | - |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azuredevopsauditing) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (28 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azuredevopsauditing)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| ActivityId | string | Unique identifier for the action that occurred. |
| ActorClientId | string | When the action was performed by a managed identity or other service principal, this value represents the client ID of that principal. Otherwise, this value is 00000000-0000-0000-0000-000000000000. When this field is populated, ActorCUID and ActorUserId will both be 00000000-0000-0000-0000-000000000000. |
| ActorCUID | string | When the action was performed by a user, this value represents a consistently unique identifier for that actor. Otherwise, this value is 00000000-0000-0000-0000-000000000000. When this field, along with ActorUserId, is populated, ActorClientId will be 00000000-0000-0000-0000-000000000000. |
| ActorDisplayName | string | Display name of the user who initiated the auditing event to be logged. |
| ActorUPN | string | The actor's user principal name. |
| ActorUserId | string | When the action was performed by a user or Azure DevOps service, this value represents that actor's user identifier. Otherwise, this value is 00000000-0000-0000-0000-000000000000. When this field, along with ActorUserId, is populated, ActorClientId will be 00000000-0000-0000-0000-000000000000. |
| Area | string | Part of the Azure DevOps product where the auditing event occurred. |
| AuthenticationMechanism | string | Type of authentication used by the actor. |
| Category | string | Type of action that occurred when the auditing event was logged. |
| CategoryDisplayName | string | Type of action that occurred when the auditing event was logged. |
| CorrelationId | string | CorrelationId allows two or more auditing events to be grouped together. This happens when a single action causes a cascade of auditing entries. An example being project creation. |
| Data | dynamic | Additional data that's unique to the type of auditing event. |
| Details | string | Description of what happened. |
| Id | string | The identifier for the audit event, unique across services. |
| IpAddress | string | IP address where the event originated. |
| OperationName | string | The unique identifier for the type of auditing event that occurred. For example, Git.CreateRepo identifies the an auditing event for Git repository creation. |
| ProjectId | string | Unique identifier of the project that an auditing event occurred in. If not provided then the event isn't scoped to a particular project. |
| ProjectName | string | Friendly name of the project that an auditing event occurred in. If not provided then the event isn't scoped to a particular project. |
| ScopeDisplayName | string | User friendly name for the scope level that an auditing event occurred at. |
| ScopeId | string | The organization identifier. |
| ScopeType | string | The level (scope) that the event occurred. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The time the auditing event occurred in UTC. |
| Type | string | The name of the table |
| UserAgent | string | The user agent from the request. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [AzureDevOpsAuditing Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azuredevopsauditing)

## Solutions (2)

This table is used by the following solutions:

- [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md)
- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)

---

## Content Items Using This Table (55)

### Analytic Rules (19)

**In solution [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Azure DevOps Administrator Group Monitoring](../content/azuredevopsauditing-azure-devops-administrator-group-monitoring-89e6adbd-612c-4fbe-bc3d-32f81baf3b6c-bf5cb534.md) |  |
| [Azure DevOps Agent Pool Created Then Deleted](../content/azuredevopsauditing-azure-devops-agent-pool-created-then-deleted-acfdee3f-b794-404a-aeba-ef6a1fa08ad1-b6abe93c.md) |  |
| [Azure DevOps Audit Detection for known malicious tooling](../content/azuredevopsauditing-azure-devops-audit-detection-for-known-malicious-tooling-bc71cf84-c02c-4c0a-a64c-306d84f9ff89-b10ae7d3.md) |  |
| [Azure DevOps Audit Stream Disabled](../content/azuredevopsauditing-azure-devops-audit-stream-disabled-4e8238bd-ff4f-4126-a9f6-09b3b6801b3d-61a179b2.md) |  |
| [Azure DevOps Build Variable Modified by New User](../content/azuredevopsauditing-azure-devops-build-variable-modified-by-new-user-3b9a44d7-c651-45ed-816c-eae583a6f2f1-a230c0c7.md) |  |
| [Azure DevOps New Extension Added](../content/azuredevopsauditing-azure-devops-new-extension-added-bf07ca9c-e408-443a-8939-6860a45a929e-97c7539b.md) |  |
| [Azure DevOps PAT used with Browser](../content/azuredevopsauditing-azure-devops-pat-used-with-browser-5f0d80db-3415-4265-9d52-8466b7372e3a-2a7aa7ea.md) |  |
| [Azure DevOps Personal Access Token (PAT) misuse](../content/azuredevopsauditing-azure-devops-personal-access-token-pat-misuse-ac891683-53c3-4f86-86b4-c361708e2b2b-7dcfe720.md) |  |
| [Azure DevOps Pipeline Created and Deleted on the Same Day](../content/azuredevopsauditing-azure-devops-pipeline-created-and-deleted-on-the-same-day-17f23fbe-bb73-4324-8ecf-a18545a5dc26-8caf27ad.md) |  |
| [Azure DevOps Pipeline modified by a new user](../content/azuredevopsauditing-azure-devops-pipeline-modified-by-a-new-user-155e9134-d5ad-4a6f-88f3-99c220040b66-1f2f0f72.md) |  |
| [Azure DevOps Pull Request Policy Bypassing - Historic allow list](../content/azuredevopsauditing-azure-devops-pull-request-policy-bypassing-historic-allow-list-4d8de9e6-263e-4845-8618-cd23a4f58b70-c47140ac.md) |  |
| [Azure DevOps Retention Reduced](../content/azuredevopsauditing-azure-devops-retention-reduced-71d374e0-1cf8-4e50-aecd-ab6c519795c2-580b0cfc.md) |  |
| [Azure DevOps Service Connection Abuse](../content/azuredevopsauditing-azure-devops-service-connection-abuse-d564ff12-8f53-41b8-8649-44f76b37b99f-1af3ceff.md) |  |
| [Azure DevOps Service Connection Addition/Abuse - Historic allow list](../content/azuredevopsauditing-azure-devops-service-connection-addition-abuse-historic-allow-list-5efb0cfd-063d-417a-803b-562eae5b0301-1b580e94.md) |  |
| [Azure DevOps Variable Secret Not Secured](../content/azuredevopsauditing-azure-devops-variable-secret-not-secured-4ca74dc0-8352-4ac5-893c-73571cc78331-e2ef7633.md) |  |
| [External Upstream Source Added to Azure DevOps Feed](../content/azuredevopsauditing-external-upstream-source-added-to-azure-devops-feed-adc32a33-1cd6-46f5-8801-e3ed8337885f-aa72d512.md) |  |
| [NRT Azure DevOps Audit Stream Disabled](../content/azuredevopsauditing-nrt-azure-devops-audit-stream-disabled-74ed028d-e392-40b7-baef-e69627bf89d1-cfc3503c.md) |  |
| [New Agent Added to Pool by New User or Added to a New OS Type](../content/azuredevopsauditing-new-agent-added-to-pool-by-new-user-or-added-to-a-new-os-type-4ce177b3-56b1-4f0e-b83e-27eed4cb0b16-f73a36a1.md) |  |
| [New PA, PCA, or PCAS added to Azure DevOps](../content/azuredevopsauditing-new-pa,-pca,-or-pcas-added-to-azure-devops-35ce9aff-1708-45b8-a295-5e9a307f5f17-639b0632.md) |  |

### Defender Custom Detections (18)

**In solution [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Azure DevOps Administrator Group Monitoring](../content/azuredevopsauditing-azure-devops-administrator-group-monitoring-xdr-89e6adbd-612c-4fbe-bc3d-32f81baf3b6c-4cae6074.md) | `Area == "Group"`<br>`Details endswith "\\Project Administrators"`<br>`Details has "Administrators"`<br>`Details has "was added as a member of group"` |
| [Azure DevOps Agent Pool Created Then Deleted](../content/azuredevopsauditing-azure-devops-agent-pool-created-then-deleted-xdr-acfdee3f-b794-404a-aeba-ef6a1fa08ad1-2f3e1995.md) |  |
| [Azure DevOps Audit Detection for known malicious tooling](../content/azuredevopsauditing-azure-devops-audit-detection-for-known-malicious-tooling-xdr-bc71cf84-c02c-4c0a-a64c-306d84f9ff89-0bd94887.md) | `UserAgent has_any "ADOKit"` |
| [Azure DevOps Audit Stream Disabled](../content/azuredevopsauditing-azure-devops-audit-stream-disabled-xdr-4e8238bd-ff4f-4126-a9f6-09b3b6801b3d-d0d6d67d.md) |  |
| [Azure DevOps Build Variable Modified by New User](../content/azuredevopsauditing-azure-devops-build-variable-modified-by-new-user-xdr-3b9a44d7-c651-45ed-816c-eae583a6f2f1-d800f2e3.md) |  |
| [Azure DevOps New Extension Added](../content/azuredevopsauditing-azure-devops-new-extension-added-xdr-bf07ca9c-e408-443a-8939-6860a45a929e-27f1d7e0.md) |  |
| [Azure DevOps PAT used with Browser](../content/azuredevopsauditing-azure-devops-pat-used-with-browser-xdr-5f0d80db-3415-4265-9d52-8466b7372e3a-e85ec16c.md) | `AuthenticationMechanism startswith "PAT"`<br>`UserAgent has_any "Gecko"` |
| [Azure DevOps Personal Access Token (PAT) misuse](../content/azuredevopsauditing-azure-devops-personal-access-token-pat-misuse-xdr-ac891683-53c3-4f86-86b4-c361708e2b2b-c618aa26.md) | `AuthenticationMechanism startswith "PAT"` |
| [Azure DevOps Pipeline Created and Deleted on the Same Day](../content/azuredevopsauditing-azure-devops-pipeline-created-and-deleted-on-the-same-day-xdr-17f23fbe-bb73-4324-8ecf-a18545a5dc26-c0aef878.md) |  |
| [Azure DevOps Pipeline modified by a new user](../content/azuredevopsauditing-azure-devops-pipeline-modified-by-a-new-user-xdr-155e9134-d5ad-4a6f-88f3-99c220040b66-1f0a82ae.md) |  |
| [Azure DevOps Pull Request Policy Bypassing - Historic allow list](../content/azuredevopsauditing-azure-devops-pull-request-policy-bypassing-historic-allow-list-xdr-4d8de9e6-263e-4845-8618-cd23a4f58b70-f37987ff.md) |  |
| [Azure DevOps Retention Reduced](../content/azuredevopsauditing-azure-devops-retention-reduced-xdr-71d374e0-1cf8-4e50-aecd-ab6c519795c2-9963e258.md) |  |
| [Azure DevOps Service Connection Abuse](../content/azuredevopsauditing-azure-devops-service-connection-abuse-xdr-d564ff12-8f53-41b8-8649-44f76b37b99f-55bda165.md) |  |
| [Azure DevOps Service Connection Addition/Abuse - Historic allow list](../content/azuredevopsauditing-azure-devops-service-connection-addition-abuse-historic-allow-list-xdr-5efb0cfd-063d-417a-803b-562eae5b0301-b137121c.md) |  |
| [Azure DevOps Variable Secret Not Secured](../content/azuredevopsauditing-azure-devops-variable-secret-not-secured-xdr-4ca74dc0-8352-4ac5-893c-73571cc78331-7b719211.md) |  |
| [External Upstream Source Added to Azure DevOps Feed](../content/azuredevopsauditing-external-upstream-source-added-to-azure-devops-feed-xdr-adc32a33-1cd6-46f5-8801-e3ed8337885f-c1999fe8.md) | `Details has "UpstreamSources, added"` |
| [New Agent Added to Pool by New User or Added to a New OS Type](../content/azuredevopsauditing-new-agent-added-to-pool-by-new-user-or-added-to-a-new-os-type-xdr-4ce177b3-56b1-4f0e-b83e-27eed4cb0b16-33f247d8.md) |  |
| [New PA, PCA, or PCAS added to Azure DevOps](../content/azuredevopsauditing-new-pa,-pca,-or-pcas-added-to-azure-devops-xdr-35ce9aff-1708-45b8-a295-5e9a307f5f17-e270fcf7.md) | `Details has_any "Project Administrators"` |

### Hunting Queries (17)

**In solution [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Azure DevOps - Build Check Deleted](../content/azuredevopsauditing-azure-devops-build-check-deleted-940386c3-4b2c-4147-ac8e-dcddedaaae52-6714bd40.md) |  |
| [Azure DevOps - Build Deleted After Pipeline Modification](../content/azuredevopsauditing-azure-devops-build-deleted-after-pipeline-modification-47857f1f-f8e6-470d-b132-03a8a606b3f4-80419f62.md) |  |
| [Azure DevOps - Internal Upstream Package Feed Added](../content/azuredevopsauditing-azure-devops-internal-upstream-package-feed-added-20be967c-4923-4c4b-8e1d-e1c95d537dc3-18a30562.md) |  |
| [Azure DevOps - New Agent Pool Created](../content/azuredevopsauditing-azure-devops-new-agent-pool-created-76f626e0-4c78-47d4-aeb6-eaa59f4f2ecb-b16189b9.md) |  |
| [Azure DevOps - New PAT Operation](../content/azuredevopsauditing-azure-devops-new-pat-operation-5b6ab1d9-018b-46c6-993b-3198626fc54e-a4795fde.md) |  |
| [Azure DevOps - New Package Feed Created](../content/azuredevopsauditing-azure-devops-new-package-feed-created-3d1aa540-b4c7-4789-8c4c-4174b3c2371f-bf70da4e.md) |  |
| [Azure DevOps - New Release Approver](../content/azuredevopsauditing-azure-devops-new-release-approver-0c149cc9-78ba-4be1-9f7b-018288e3a829-bb0cb3d5.md) |  |
| [Azure DevOps - New Release Pipeline Created](../content/azuredevopsauditing-azure-devops-new-release-pipeline-created-2dfa9c23-1590-4589-995a-d1486be66028-f51a2902.md) |  |
| [Azure DevOps - Variable Created and Deleted](../content/azuredevopsauditing-azure-devops-variable-created-and-deleted-0fa523de-ce23-49d0-87a4-e890028e1e50-55f935d1.md) |  |
| [Azure DevOps Display Name Changes](../content/azuredevopsauditing-azure-devops-display-name-changes-cf0c493b-a8af-4b32-8c7e-d4303f3a406f-ff1043b9.md) |  |
| [Azure DevOps Pull Request Policy Bypassing](../content/azuredevopsauditing-azure-devops-pull-request-policy-bypassing-df205daf-fcf3-4b95-a7fd-043b70f6c209-498be8a0.md) |  |
| [Azure DevOps- Addtional Org Admin added](../content/azuredevopsauditing-azure-devops-addtional-org-admin-added-7b634263-9971-4887-8ecf-0d83ab9c7370-642a30a8.md) |  |
| [Azure DevOps- Guest users access enabled](../content/azuredevopsauditing-azure-devops-guest-users-access-enabled-2380670e-e168-4a99-9529-6c4d127b3ce6-e118ebd0.md) |  |
| [Azure DevOps- Microsoft Entra ID Protection Conditional Access Disabled](../content/azuredevopsauditing-azure-devops-microsoft-entra-id-protection-conditional-access-disabled-c78a3845-37d9-448e-a8cd-e9543f00bcc5-9b5be5fe.md) |  |
| [Azure DevOps- Project visibility changed to public](../content/azuredevopsauditing-azure-devops-project-visibility-changed-to-public-42e69ff6-719d-4853-95a5-2b211e2bb031-10d86e03.md) |  |
| [Azure DevOps- Public project created](../content/azuredevopsauditing-azure-devops-public-project-created-3cdc5404-15ed-4656-8eb9-60bc8b495934-0f563d21.md) |  |
| [Azure DevOps- Public project enabled by admin](../content/azuredevopsauditing-azure-devops-public-project-enabled-by-admin-800ae9c9-0280-4296-821f-c6e0a473fb41-5f2a32eb.md) |  |

### Workbooks (1)

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [ADOAuditLogs](../parsers/adoauditlogs.md) | [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md) |  |

## Selection Criteria Summary (6 criteria, 6 total references)

References by type: 0 connectors, 6 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `UserAgent has_any "ADOKit"` | - | 1 | - | - | **1** |
| `AuthenticationMechanism startswith "PAT"`<br>`UserAgent has_any "Gecko"` | - | 1 | - | - | **1** |
| `Area == "Group"`<br>`Details endswith "\\Project Administrators"`<br>`Details has "Administrators"`<br>`Details has "was added as a member of group"` | - | 1 | - | - | **1** |
| `AuthenticationMechanism startswith "PAT"` | - | 1 | - | - | **1** |
| `Details has "UpstreamSources, added"` | - | 1 | - | - | **1** |
| `Details has_any "Project Administrators"` | - | 1 | - | - | **1** |
| **Total** | **0** | **6** | **0** | **0** | **6** |

### Area

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Group` | - | 1 | - | - | **1** |

### AuthenticationMechanism

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `startswith PAT` | - | 2 | - | - | **2** |

### Details

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `endswith \\Project Administrators` | - | 1 | - | - | **1** |
| `has Administrators` | - | 1 | - | - | **1** |
| `has was added as a member of group` | - | 1 | - | - | **1** |
| `has UpstreamSources, added` | - | 1 | - | - | **1** |
| `has_any Project Administrators` | - | 1 | - | - | **1** |

### UserAgent

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has_any ADOKit` | - | 1 | - | - | **1** |
| `has_any Gecko` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

