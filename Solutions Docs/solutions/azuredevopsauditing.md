# Azure DevOps Auditing

*Solution: AzureDevOpsAuditing*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/AzureDevOps.svg" alt="AzureDevOpsAuditing Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | DevOps |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-09-20 |
| **Last Updated** | 2026-10-27 |
| **Solution Folder** | [AzureDevOpsAuditing](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/AzureDevOpsAuditing) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-azuredevopsauditing) · Popularity: 🟢 High (84%) |

The [Azure DevOps](https://azure.microsoft.com/products/devops/) Auditing solution for Microsoft Sentinel allows monitoring Azure DevOps [audit events](https://docs.microsoft.com/azure/devops/organizations/audit/azure-devops-auditing?view=azure-devops&tabs=preview-page#review-audit-log) to enable detection of malicious and/or unauthorized access and modification in the repository or pipelines. <p><span style='color:red; font-weight:bold;'>NOTE</span>: Microsoft recommends installation of Azure DevOps Audit Logs (Preview) (via Codeless Connector Platform). This connector is build on the Codeless Connector Platform (CCP), which uses the Log Ingestion API, which replaces ingestion via the <a href='https://learn.microsoft.com/en-us/azure/azure-monitor/logs/custom-logs-migrate' style='color:#1890F1;'>deprecated HTTP Data Collector API</a>. CCP-based data connectors also support <a href='https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview' style='color:#1890F1;'>Data Collection Rules</a> (DCRs) offering transformations and enrichment.</p> 

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Azure DevOps Audit Logs (via Codeless Connector Framework)](../connectors/azuredevopsauditlogs.md)

## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md) | [Azure DevOps Audit Logs (via Codeless Connector Framework)](../connectors/azuredevopsauditlogs.md) | Analytics, Hunting |
| [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) | - | Analytics, Custom Detection, Hunting |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | - | Analytics, Custom Detection, Hunting |

## Content Items

This solution includes **55 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 19 |
| Custom Detection | 18 |
| Hunting Queries | 17 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Azure DevOps Administrator Group Monitoring](../content/azuredevopsauditing-azure-devops-administrator-group-monitoring-89e6adbd-612c-4fbe-bc3d-32f81baf3b6c-bf5cb534.md) | Medium | Persistence | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Agent Pool Created Then Deleted](../content/azuredevopsauditing-azure-devops-agent-pool-created-then-deleted-acfdee3f-b794-404a-aeba-ef6a1fa08ad1-b6abe93c.md) | High | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Audit Detection for known malicious tooling](../content/azuredevopsauditing-azure-devops-audit-detection-for-known-malicious-tooling-bc71cf84-c02c-4c0a-a64c-306d84f9ff89-b10ae7d3.md) | High | Collection | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Audit Stream Disabled](../content/azuredevopsauditing-azure-devops-audit-stream-disabled-4e8238bd-ff4f-4126-a9f6-09b3b6801b3d-61a179b2.md) | High | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Build Variable Modified by New User](../content/azuredevopsauditing-azure-devops-build-variable-modified-by-new-user-3b9a44d7-c651-45ed-816c-eae583a6f2f1-a230c0c7.md) | Medium | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps New Extension Added](../content/azuredevopsauditing-azure-devops-new-extension-added-bf07ca9c-e408-443a-8939-6860a45a929e-97c7539b.md) | Low | Persistence | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps PAT used with Browser](../content/azuredevopsauditing-azure-devops-pat-used-with-browser-5f0d80db-3415-4265-9d52-8466b7372e3a-2a7aa7ea.md) | Medium | CredentialAccess | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Personal Access Token (PAT) misuse](../content/azuredevopsauditing-azure-devops-personal-access-token-pat-misuse-ac891683-53c3-4f86-86b4-c361708e2b2b-7dcfe720.md) | High | Execution, Impact | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Pipeline Created and Deleted on the Same Day](../content/azuredevopsauditing-azure-devops-pipeline-created-and-deleted-on-the-same-day-17f23fbe-bb73-4324-8ecf-a18545a5dc26-8caf27ad.md) | Medium | Execution | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Pipeline modified by a new user](../content/azuredevopsauditing-azure-devops-pipeline-modified-by-a-new-user-155e9134-d5ad-4a6f-88f3-99c220040b66-1f2f0f72.md) | Medium | Execution, DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |
| [Azure DevOps Pull Request Policy Bypassing - Historic allow list](../content/azuredevopsauditing-azure-devops-pull-request-policy-bypassing-historic-allow-list-4d8de9e6-263e-4845-8618-cd23a4f58b70-c47140ac.md) | Medium | Persistence | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Retention Reduced](../content/azuredevopsauditing-azure-devops-retention-reduced-71d374e0-1cf8-4e50-aecd-ab6c519795c2-580b0cfc.md) | Low | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Service Connection Abuse](../content/azuredevopsauditing-azure-devops-service-connection-abuse-d564ff12-8f53-41b8-8649-44f76b37b99f-1af3ceff.md) | Medium | Persistence, Impact | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Service Connection Addition/Abuse - Historic allow list](../content/azuredevopsauditing-azure-devops-service-connection-addition-abuse-historic-allow-list-5efb0cfd-063d-417a-803b-562eae5b0301-1b580e94.md) | Medium | Persistence, Impact | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Variable Secret Not Secured](../content/azuredevopsauditing-azure-devops-variable-secret-not-secured-4ca74dc0-8352-4ac5-893c-73571cc78331-e2ef7633.md) | Medium | CredentialAccess | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [External Upstream Source Added to Azure DevOps Feed](../content/azuredevopsauditing-external-upstream-source-added-to-azure-devops-feed-adc32a33-1cd6-46f5-8801-e3ed8337885f-aa72d512.md) | Medium | InitialAccess | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [NRT Azure DevOps Audit Stream Disabled](../content/azuredevopsauditing-nrt-azure-devops-audit-stream-disabled-74ed028d-e392-40b7-baef-e69627bf89d1-cfc3503c.md) | High | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [New Agent Added to Pool by New User or Added to a New OS Type](../content/azuredevopsauditing-new-agent-added-to-pool-by-new-user-or-added-to-a-new-os-type-4ce177b3-56b1-4f0e-b83e-27eed4cb0b16-f73a36a1.md) | Medium | Execution | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [New PA, PCA, or PCAS added to Azure DevOps](../content/azuredevopsauditing-new-pa,-pca,-or-pcas-added-to-azure-devops-35ce9aff-1708-45b8-a295-5e9a307f5f17-639b0632.md) | Medium | InitialAccess | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Azure DevOps Administrator Group Monitoring](../content/azuredevopsauditing-azure-devops-administrator-group-monitoring-xdr-89e6adbd-612c-4fbe-bc3d-32f81baf3b6c-4cae6074.md) | 'This detection monitors for additions to projects or project collection administration groups in an... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Agent Pool Created Then Deleted](../content/azuredevopsauditing-azure-devops-agent-pool-created-then-deleted-xdr-acfdee3f-b794-404a-aeba-ef6a1fa08ad1-2f3e1995.md) | 'As well as adding build agents to an existing pool to execute malicious activity within a pipeline,... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Audit Detection for known malicious tooling](../content/azuredevopsauditing-azure-devops-audit-detection-for-known-malicious-tooling-xdr-bc71cf84-c02c-4c0a-a64c-306d84f9ff89-0bd94887.md) | 'Azure DevOps has been targeted over the years with a handful of toolkits. This detection will look ... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Audit Stream Disabled](../content/azuredevopsauditing-azure-devops-audit-stream-disabled-xdr-4e8238bd-ff4f-4126-a9f6-09b3b6801b3d-d0d6d67d.md) | 'Azure DevOps allow for audit logs to be streamed to external storage solutions such as SIEM solutio... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Build Variable Modified by New User](../content/azuredevopsauditing-azure-devops-build-variable-modified-by-new-user-xdr-3b9a44d7-c651-45ed-816c-eae583a6f2f1-d800f2e3.md) | 'Variables can be configured and used at any stage of the build process in Azure DevOps to inject va... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps New Extension Added](../content/azuredevopsauditing-azure-devops-new-extension-added-xdr-bf07ca9c-e408-443a-8939-6860a45a929e-27f1d7e0.md) | 'Extensions add additional features to Azure DevOps. An attacker could use a malicious extension to ... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps PAT used with Browser](../content/azuredevopsauditing-azure-devops-pat-used-with-browser-xdr-5f0d80db-3415-4265-9d52-8466b7372e3a-e85ec16c.md) | 'Personal Access Tokens (PATs) are used as an alternate password to authenticate into Azure DevOps. ... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Personal Access Token (PAT) misuse](../content/azuredevopsauditing-azure-devops-personal-access-token-pat-misuse-xdr-ac891683-53c3-4f86-86b4-c361708e2b2b-c618aa26.md) | 'This Alert detects whenever a PAT is used in ways that PATs are not normally used. May require an a... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Pipeline Created and Deleted on the Same Day](../content/azuredevopsauditing-azure-devops-pipeline-created-and-deleted-on-the-same-day-xdr-17f23fbe-bb73-4324-8ecf-a18545a5dc26-c0aef878.md) | 'An attacker with access to Azure DevOps could create a pipeline to inject artifacts used by other p... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Pipeline modified by a new user](../content/azuredevopsauditing-azure-devops-pipeline-modified-by-a-new-user-xdr-155e9134-d5ad-4a6f-88f3-99c220040b66-1f0a82ae.md) | 'There are several potential pipeline steps that could be modified by an attacker to inject maliciou... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)*<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)* |
| [Azure DevOps Pull Request Policy Bypassing - Historic allow list](../content/azuredevopsauditing-azure-devops-pull-request-policy-bypassing-historic-allow-list-xdr-4d8de9e6-263e-4845-8618-cd23a4f58b70-f37987ff.md) | 'This detection builds an allow list of historic PR policy bypasses and compares to recent history, ... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Retention Reduced](../content/azuredevopsauditing-azure-devops-retention-reduced-xdr-71d374e0-1cf8-4e50-aecd-ab6c519795c2-9963e258.md) | 'AzureDevOps retains items such as run records and produced artifacts for a configurable amount of t... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Service Connection Abuse](../content/azuredevopsauditing-azure-devops-service-connection-abuse-xdr-d564ff12-8f53-41b8-8649-44f76b37b99f-55bda165.md) | 'Flags builds/releases that use a large number of service connections if they aren't manually in the... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Service Connection Addition/Abuse - Historic allow list](../content/azuredevopsauditing-azure-devops-service-connection-addition-abuse-historic-allow-list-xdr-5efb0cfd-063d-417a-803b-562eae5b0301-b137121c.md) | 'This detection builds an allow list of historic service connection use by Builds and Releases and c... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [Azure DevOps Variable Secret Not Secured](../content/azuredevopsauditing-azure-devops-variable-secret-not-secured-xdr-4ca74dc0-8352-4ac5-893c-73571cc78331-7b719211.md) | 'Credentials used in the build process may be stored as Azure DevOps variables. To secure these vari... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [External Upstream Source Added to Azure DevOps Feed](../content/azuredevopsauditing-external-upstream-source-added-to-azure-devops-feed-xdr-adc32a33-1cd6-46f5-8801-e3ed8337885f-c1999fe8.md) | 'The detection looks for new external sources added to an Azure DevOps feed. An allow list can be cu... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [New Agent Added to Pool by New User or Added to a New OS Type](../content/azuredevopsauditing-new-agent-added-to-pool-by-new-user-or-added-to-a-new-os-type-xdr-4ce177b3-56b1-4f0e-b83e-27eed4cb0b16-33f247d8.md) | 'As seen in attacks such as SolarWinds attackers can look to subvert a build process by controlling ... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |
| [New PA, PCA, or PCAS added to Azure DevOps](../content/azuredevopsauditing-new-pa,-pca,-or-pcas-added-to-azure-devops-xdr-35ce9aff-1708-45b8-a295-5e9a307f5f17-e270fcf7.md) | 'In order for an attacker to be able to conduct many potential attacks against Azure DevOps they wil... | [`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Azure DevOps - Build Check Deleted](../content/azuredevopsauditing-azure-devops-build-check-deleted-940386c3-4b2c-4147-ac8e-dcddedaaae52-6714bd40.md) | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps - Build Deleted After Pipeline Modification](../content/azuredevopsauditing-azure-devops-build-deleted-after-pipeline-modification-47857f1f-f8e6-470d-b132-03a8a606b3f4-80419f62.md) | Persistence | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps - Internal Upstream Package Feed Added](../content/azuredevopsauditing-azure-devops-internal-upstream-package-feed-added-20be967c-4923-4c4b-8e1d-e1c95d537dc3-18a30562.md) | InitialAccess | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps - New Agent Pool Created](../content/azuredevopsauditing-azure-devops-new-agent-pool-created-76f626e0-4c78-47d4-aeb6-eaa59f4f2ecb-b16189b9.md) | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps - New PAT Operation](../content/azuredevopsauditing-azure-devops-new-pat-operation-5b6ab1d9-018b-46c6-993b-3198626fc54e-a4795fde.md) | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps - New Package Feed Created](../content/azuredevopsauditing-azure-devops-new-package-feed-created-3d1aa540-b4c7-4789-8c4c-4174b3c2371f-bf70da4e.md) | InitialAccess | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |
| [Azure DevOps - New Release Approver](../content/azuredevopsauditing-azure-devops-new-release-approver-0c149cc9-78ba-4be1-9f7b-018288e3a829-bb0cb3d5.md) | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps - New Release Pipeline Created](../content/azuredevopsauditing-azure-devops-new-release-pipeline-created-2dfa9c23-1590-4589-995a-d1486be66028-f51a2902.md) | Persistence, Execution, PrivilegeEscalation | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |
| [Azure DevOps - Variable Created and Deleted](../content/azuredevopsauditing-azure-devops-variable-created-and-deleted-0fa523de-ce23-49d0-87a4-e890028e1e50-55f935d1.md) | DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Display Name Changes](../content/azuredevopsauditing-azure-devops-display-name-changes-cf0c493b-a8af-4b32-8c7e-d4303f3a406f-ff1043b9.md) | Persistence, DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps Pull Request Policy Bypassing](../content/azuredevopsauditing-azure-devops-pull-request-policy-bypassing-df205daf-fcf3-4b95-a7fd-043b70f6c209-498be8a0.md) | Execution | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps- Addtional Org Admin added](../content/azuredevopsauditing-azure-devops-addtional-org-admin-added-7b634263-9971-4887-8ecf-0d83ab9c7370-642a30a8.md) | Persistence, DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps- Guest users access enabled](../content/azuredevopsauditing-azure-devops-guest-users-access-enabled-2380670e-e168-4a99-9529-6c4d127b3ce6-e118ebd0.md) | Persistence, DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps- Microsoft Entra ID Protection Conditional Access Disabled](../content/azuredevopsauditing-azure-devops-microsoft-entra-id-protection-conditional-access-disabled-c78a3845-37d9-448e-a8cd-e9543f00bcc5-9b5be5fe.md) | Persistence, DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps- Project visibility changed to public](../content/azuredevopsauditing-azure-devops-project-visibility-changed-to-public-42e69ff6-719d-4853-95a5-2b211e2bb031-10d86e03.md) | Collection | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps- Public project created](../content/azuredevopsauditing-azure-devops-public-project-created-3cdc5404-15ed-4656-8eb9-60bc8b495934-0f563d21.md) | Persistence, DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |
| [Azure DevOps- Public project enabled by admin](../content/azuredevopsauditing-azure-devops-public-project-enabled-by-admin-800ae9c9-0280-4296-821f-c6e0a473fb41-5f2a32eb.md) | Persistence, DefenseEvasion | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md)<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ADOAuditLogs](../parsers/adoauditlogs.md) | | | [`ADOAuditLogs_CL`](../tables/adoauditlogs-cl.md) *(read)*<br>[`AzureDevOpsAuditing`](../tables/azuredevopsauditing.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                      |
| ----------- | ------------------------------ | --------------------------------------------------------------------------------------- |
| 3.2.2       | 20-10-2026                     | Added 18 **XDR Detections** and updated **Analytical Rules** for Defender XDR migration |
| 3.0.10      | 07-10-2026                     | Updated **Data Connector** to support connecting multiple Azure DevOps organizations, each as its own connection in a single workspace. |
| 3.0.9       | 17-04-2026                     | Updated **Polling Config** to fix parameter mismatch                                    |
| 3.0.8       | 26-01-2026                     | Updated **Data Connector** to support dynamic Redirect URI                              |
| 3.0.7       | 22-01-2026                     | Updated solution description by eliminating legacy streaming text                       |
| 3.0.6       | 19-06-2025                     | Updated **Data Connector** instructions to include a note about User permissions.       |
| 3.0.5       | 05-05-2025                     | Updated **Data Connector** instructions.                                                |
| 3.0.4       | 15-04-2025                     | Added new **CCP Connector** - Azure DevOps Audit Logs.                                  |
| 3.0.3       | 16-07-2024                     | Updated the **Analytic rules** for missing TTP.                                         |
| 3.0.2       | 23-01-2024                     | Updated the solution to fix **Analytic Rules** deployment issue.                        |
| 3.0.1       | 27-11-2023                     | Added new Entity Mappings to **Analytic Rules**.                                        |
| 3.0.0       | 06-11-2023                     | Modified text as there is rebranding from Azure Active Directory to Microsoft Entra ID. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

