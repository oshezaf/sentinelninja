# ADOAuditLogs_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (24 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/AzureDevOpsAuditing%5CData%20Connectors%5CAzureDevOpsAuditLogs_CCP/AzureDevOpsAuditLogs_Table.json)

| Column Name | Type |
|:------------|:-----|
| ActionId | string |
| ActivityId | string |
| ActorClientId | string |
| ActorCUID | string |
| ActorDisplayName | string |
| ActorImageUrl | string |
| ActorUPN | string |
| ActorUserId | string |
| Area | string |
| AuthenticationMechanism | string |
| Category | string |
| CategoryDisplayName | string |
| CorrelationId | string |
| Data | dynamic |
| Details | string |
| Id | string |
| IpAddress | string |
| ProjectId | string |
| ProjectName | string |
| ScopeDisplayName | string |
| ScopeId | string |
| ScopeType | string |
| TimeGenerated | datetime |
| UserAgent | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Azure DevOps Audit Logs (via Codeless Connector Framework)](../connectors/azuredevopsauditlogs.md) |  |

---

## Content Items Using This Table (36)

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

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [ADOAuditLogs](../parsers/adoauditlogs.md) | [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

