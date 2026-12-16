# Atlassian Jira Audit

*Solution: AtlassianJiraAudit*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/atlassian.svg" alt="AtlassianJiraAudit Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | DevOps,Security - Automation (SOAR) |
| **Version** | 3.2.4 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-01-10 |
| **Last Updated** | 2026-10-27 |
| **Solution Folder** | [AtlassianJiraAudit](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/AtlassianJiraAudit) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-atlassianjiraaudit) · Popularity: ⚪ Very Low (0%) |

The [Atlassian Jira](https://www.atlassian.com/software/jira) Audit solution provides the capability to ingest [Jira Audit Records](https://support.atlassian.com/jira-cloud-administration/docs/audit-activities-in-jira-applications/) events into Microsoft Sentinel through the REST API. Refer to [API documentation](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-audit-records/) for more information.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs: 

 a. [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api) 

 b.[Azure Functions](https://azure.microsoft.com/services/functions/#overview) 

 c.[Codeless Connector Platform (CCP)](https://learn.microsoft.com/en-us/azure/sentinel/create-custom-connector#connect-with-the-codeless-connector-platform)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **2 data connector(s)**:

- [[DEPRECATED] Atlassian Jira Audit (using Azure Function)](../connectors/jiraauditapi.md) 🔶
- [Atlassian Jira Audit (via Codeless Connector Framework)](../connectors/jiraauditccpdefinition.md)

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`Jira_Audit_CL`](../tables/jira-audit-cl.md) 🔶 | [[DEPRECATED] Atlassian Jira Audit (using Azure Function)](../connectors/jiraauditapi.md) | Analytics, Custom Detection, Hunting, Workbooks |
| [`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) | [Atlassian Jira Audit (via Codeless Connector Framework)](../connectors/jiraauditccpdefinition.md), [[DEPRECATED] Atlassian Jira Audit (using Azure Function)](../connectors/jiraauditapi.md) | Analytics, Custom Detection, Hunting, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **39 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 10 |
| Custom Detection | 10 |
| Hunting Queries | 10 |
| Playbooks | 7 |
| Workbooks | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Jira - Global permission added](../content/atlassianjiraaudit-jira-global-permission-added-5b0cec45-4a91-4f08-bb1b-392427e8f440-fcb3ce16.md) | Medium | PrivilegeEscalation | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - New site admin user](../content/atlassianjiraaudit-jira-new-site-admin-user-b894593a-2b4c-4573-bc47-78715224a6f5-75417588.md) | High | Persistence, PrivilegeEscalation | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - New user created](../content/atlassianjiraaudit-jira-new-user-created-8c90f30f-c612-407c-91a0-c6a6b41ac199-ac7b54fe.md) | Medium | Persistence | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Permission scheme updated](../content/atlassianjiraaudit-jira-permission-scheme-updated-72592618-fa57-45e1-9f01-ca8706a5e3f5-0d756ffb.md) | Medium | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Project roles changed](../content/atlassianjiraaudit-jira-project-roles-changed-fb6a8001-fe87-4177-a8f3-df2302215c4f-0808c8fa.md) | Medium | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Site admin user password changed](../content/atlassianjiraaudit-jira-site-admin-user-password-changed-6bf42891-b54d-4b4e-8533-babc5b3ea4c5-c47a23e5.md) | High | InitialAccess | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - User removed from group](../content/atlassianjiraaudit-jira-user-removed-from-group-c13ecb19-4317-4d87-9a1c-52660dd44a7d-84ebd820.md) | Medium | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - User removed from project](../content/atlassianjiraaudit-jira-user-removed-from-project-5d3af0aa-833e-48ed-a29a-8cfd2705c953-c166d30e.md) | Medium | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - User's password changed multiple times](../content/atlassianjiraaudit-jira-user's-password-changed-multiple-times-943176e8-b979-45c0-8ad3-58ba6cfd41f0-4f11f866.md) | High | Persistence | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Workflow scheme copied](../content/atlassianjiraaudit-jira-workflow-scheme-copied-398aa0ca-45a2-4f79-bc21-ee583bbb63bc-cf3ceea7.md) | Medium | Collection | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Jira - Global permission added](../content/atlassianjiraaudit-jira-global-permission-added-xdr-5b0cec45-4a91-4f08-bb1b-392427e8f440-a5fa2196.md) | 'Detects when global permission added.' | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |
| [Jira - New site admin user](../content/atlassianjiraaudit-jira-new-site-admin-user-xdr-b894593a-2b4c-4573-bc47-78715224a6f5-5a020608.md) | 'Detects new site admin user.' | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |
| [Jira - New user created](../content/atlassianjiraaudit-jira-new-user-created-xdr-8c90f30f-c612-407c-91a0-c6a6b41ac199-6342a134.md) | 'Detects when new user was created.' | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |
| [Jira - Permission scheme updated](../content/atlassianjiraaudit-jira-permission-scheme-updated-xdr-72592618-fa57-45e1-9f01-ca8706a5e3f5-b4b92440.md) | 'Detects when permission scheme was updated.' | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |
| [Jira - Project roles changed](../content/atlassianjiraaudit-jira-project-roles-changed-xdr-fb6a8001-fe87-4177-a8f3-df2302215c4f-11f8e2ee.md) | 'Detects when project roles were changed.' | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |
| [Jira - Site admin user password changed](../content/atlassianjiraaudit-jira-site-admin-user-password-changed-xdr-6bf42891-b54d-4b4e-8533-babc5b3ea4c5-9e24c7ff.md) | Identifies password changes for users added to the site-admins group during the previous 14 days. | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |
| [Jira - User removed from group](../content/atlassianjiraaudit-jira-user-removed-from-group-xdr-c13ecb19-4317-4d87-9a1c-52660dd44a7d-524ec33d.md) | 'Detects when a user was removed from group.' | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |
| [Jira - User removed from project](../content/atlassianjiraaudit-jira-user-removed-from-project-xdr-5d3af0aa-833e-48ed-a29a-8cfd2705c953-767ab0da.md) | 'Detects when a user was removed from project.' | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |
| [Jira - User's password changed multiple times](../content/atlassianjiraaudit-jira-user's-password-changed-multiple-times-xdr-943176e8-b979-45c0-8ad3-58ba6cfd41f0-9d7113c5.md) | 'Detects when user's password was changed multiple times from different IP addresses.' | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |
| [Jira - Workflow scheme copied](../content/atlassianjiraaudit-jira-workflow-scheme-copied-xdr-398aa0ca-45a2-4f79-bc21-ee583bbb63bc-34e0658a.md) | 'Detects when workflow scheme was copied.' | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Jira - Blocked tasks](../content/atlassianjiraaudit-jira-blocked-tasks-3fdc31f0-a166-4a4d-b861-f3cd262fd4a1-7619835b.md) | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - New users](../content/atlassianjiraaudit-jira-new-users-aadc0945-a399-47ba-b285-c0c09ee06375-a0481184.md) | Persistence | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Project versions](../content/atlassianjiraaudit-jira-project-versions-e78cb74b-576b-4e35-a46c-8d328b2d4040-33cf3a6f.md) | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Project versions released](../content/atlassianjiraaudit-jira-project-versions-released-103ccb8d-f910-4978-aba7-1ad598db822b-5808a71c.md) | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Updated projects](../content/atlassianjiraaudit-jira-updated-projects-eb409b8b-0267-4e95-b3a9-ee1a72c32409-bf0f6dcb.md) | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Updated users](../content/atlassianjiraaudit-jira-updated-users-d208b406-1509-455c-8c7d-7ffe2f893f24-bf922cc8.md) | PrivilegeEscalation, Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Updated workflow schemes](../content/atlassianjiraaudit-jira-updated-workflow-schemes-3e6ff26d-05dc-4921-9a60-444a0e28cd45-4cce8c59.md) | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Updated workflows](../content/atlassianjiraaudit-jira-updated-workflows-d4dd32bb-84a4-4fdc-9118-3039cbabb4f8-9455eb38.md) | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Users' IP addresses](../content/atlassianjiraaudit-jira-users'-ip-addresses-2265bbd2-7e97-4d69-bdfc-eeb646730d8f-5802966a.md) | Persistence | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |
| [Jira - Workflow schemes added to projects](../content/atlassianjiraaudit-jira-workflow-schemes-added-to-projects-2f875fa8-ced3-4059-b453-616dbc6eb276-1856cdef.md) | Impact | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [AtlassianJiraAudit](../content/atlassianjiraaudit-atlassianjiraaudit-cdf2e001.md) | - | [`Jira_Audit_CL`](../tables/jira-audit-cl.md)<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Create And Update Jira Issue](../content/atlassianjiraaudit-create-and-update-jira-issue-81d1c927.md) | This playbook will create or update incident in Jira. When incident is created, playbook will run an... | - |
| [Create Jira Issue alert-trigger](../content/atlassianjiraaudit-create-jira-issue-alert-trigger-208cc448.md) | This playbook will open a Jira Issue when a new incident is opened in Microsoft Sentinel. | - |
| [Create Jira Issue incident-trigger](../content/atlassianjiraaudit-create-jira-issue-incident-trigger-58b60708.md) | This playbook will open a Jira Issue when a new incident is opened in Microsoft Sentinel. | - |
| [Sync Jira from Sentinel - Create incident](../content/atlassianjiraaudit-sync-jira-from-sentinel-create-incident-f5933875.md) | This Playbook will create JIRA incidents for every Microsoft Sentinel which is created. It includes ... | - |
| [Sync Jira to Sentinel - Assigned User](../content/atlassianjiraaudit-sync-jira-to-sentinel-assigned-user-dcc95a9e.md) | This Playbook will sync the assigned user from JIRA to Microsoft Sentinel. | - |
| [Sync Jira to Sentinel - Status](../content/atlassianjiraaudit-sync-jira-to-sentinel-status-d52a723f.md) | This Playbook will sync the status from JIRA to Microsoft Sentinel. | - |
| [Sync Jira to Sentinel - public comments](../content/atlassianjiraaudit-sync-jira-to-sentinel-public-comments-69fdd661.md) | This Playbook will sync the public comments from JIRA to Microsoft Sentinel. | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [JiraAudit](../parsers/jiraaudit.md) | - | [`Jira_Audit_CL`](../tables/jira-audit-cl.md) *(read)*<br>[`Jira_Audit_v2_CL`](../tables/jira-audit-v2-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                        |
|-------------|--------------------------------|---------------------------------------------------------------------------|
| 3.2.4       | 26-10-2026                     | Removed unused "WEBSITE_NODE_DEFAULT_VERSION": "~10" from the Sync-CommentsFunctionApp **Playbook** deployment configuration. |
| 3.2.3 | 22-10-2026 | Fixed duplicate **Custom Detection** names and alert titles by correcting the site admin password-change rule name and description in both the **Analytic Rule** and **Custom Detection**. |
| 3.2.2       | 20-10-2026                     | Added 10 **Defender XDR Custom Detections** migrated from **Analytic Rules**. |
| 3.0.6       | 13-04-2026                     | Deprecate Atlassian Jira Audit (using Azure Function)  |
| 3.0.5       | 18-03-2026                     | Rename to Atlassian Jira Audit (via Codeless Connector Framework) 	       |
| 3.0.4       | 30-08-2024                     | Updated parameters for CCP **Data Connector**							   |
| 3.0.3       | 14-08-2024                     | **Data Connector**[Atlassian Jira Audit (using REST API)] Globally Available  |
| 3.0.2       | 22-05-2024                     | Added new CCP **Data Connector** to the Solution 
| 3.0.1       | 16-04-2024                     | Added Deploy to Azure Goverment button for Government portal in **Dataconnector** |
| 3.0.0       | 06-11-2023                     | Modified text as there is rebranding from Azure Active Directory to Microsoft Entra ID.  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

