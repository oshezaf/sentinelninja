# Jira_Audit_v2_CL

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

## Schema (19 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/AtlassianJiraAudit%5CData%20Connectors%5CJiraAuditAPISentinelConnector_ccpv2/JiraAudit_tables.json)

| Column Name | Type |
|:------------|:-----|
| AssociatedItems | dynamic |
| ChangedValues | dynamic |
| EventCategoryType | string |
| EventCreationTime | datetime |
| EventId | int |
| EventMessage | string |
| EventProduct | string |
| EventSource | string |
| EventVendor | string |
| objectItem | dynamic |
| ObjectItemId | string |
| ObjectItemName | string |
| ObjectItemParentId | string |
| ObjectItemParentName | string |
| ObjectItemTypeName | string |
| SrcIpAddr | string |
| TimeGenerated | datetime |
| UserName | string |
| UserSid | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [AtlassianJiraAudit](../solutions/atlassianjiraaudit.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Atlassian Jira Audit (using Azure Function)](../connectors/jiraauditapi.md) |  |
| [Atlassian Jira Audit (via Codeless Connector Framework)](../connectors/jiraauditccpdefinition.md) |  |

---

## Content Items Using This Table (31)

### Analytic Rules (10)

**In solution [AtlassianJiraAudit](../solutions/atlassianjiraaudit.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Jira - Global permission added](../content/atlassianjiraaudit-jira-global-permission-added-5b0cec45-4a91-4f08-bb1b-392427e8f440-fcb3ce16.md) |  |
| [Jira - New site admin user](../content/atlassianjiraaudit-jira-new-site-admin-user-b894593a-2b4c-4573-bc47-78715224a6f5-75417588.md) |  |
| [Jira - New user created](../content/atlassianjiraaudit-jira-new-user-created-8c90f30f-c612-407c-91a0-c6a6b41ac199-ac7b54fe.md) |  |
| [Jira - Permission scheme updated](../content/atlassianjiraaudit-jira-permission-scheme-updated-72592618-fa57-45e1-9f01-ca8706a5e3f5-0d756ffb.md) |  |
| [Jira - Project roles changed](../content/atlassianjiraaudit-jira-project-roles-changed-fb6a8001-fe87-4177-a8f3-df2302215c4f-0808c8fa.md) |  |
| [Jira - Site admin user password changed](../content/atlassianjiraaudit-jira-site-admin-user-password-changed-6bf42891-b54d-4b4e-8533-babc5b3ea4c5-c47a23e5.md) |  |
| [Jira - User removed from group](../content/atlassianjiraaudit-jira-user-removed-from-group-c13ecb19-4317-4d87-9a1c-52660dd44a7d-84ebd820.md) |  |
| [Jira - User removed from project](../content/atlassianjiraaudit-jira-user-removed-from-project-5d3af0aa-833e-48ed-a29a-8cfd2705c953-c166d30e.md) |  |
| [Jira - User's password changed multiple times](../content/atlassianjiraaudit-jira-user's-password-changed-multiple-times-943176e8-b979-45c0-8ad3-58ba6cfd41f0-4f11f866.md) |  |
| [Jira - Workflow scheme copied](../content/atlassianjiraaudit-jira-workflow-scheme-copied-398aa0ca-45a2-4f79-bc21-ee583bbb63bc-cf3ceea7.md) |  |

### Defender Custom Detections (10)

**In solution [AtlassianJiraAudit](../solutions/atlassianjiraaudit.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Jira - Global permission added](../content/atlassianjiraaudit-jira-global-permission-added-xdr-5b0cec45-4a91-4f08-bb1b-392427e8f440-a5fa2196.md) |  |
| [Jira - New site admin user](../content/atlassianjiraaudit-jira-new-site-admin-user-xdr-b894593a-2b4c-4573-bc47-78715224a6f5-5a020608.md) |  |
| [Jira - New user created](../content/atlassianjiraaudit-jira-new-user-created-xdr-8c90f30f-c612-407c-91a0-c6a6b41ac199-6342a134.md) |  |
| [Jira - Permission scheme updated](../content/atlassianjiraaudit-jira-permission-scheme-updated-xdr-72592618-fa57-45e1-9f01-ca8706a5e3f5-b4b92440.md) |  |
| [Jira - Project roles changed](../content/atlassianjiraaudit-jira-project-roles-changed-xdr-fb6a8001-fe87-4177-a8f3-df2302215c4f-11f8e2ee.md) |  |
| [Jira - Site admin user password changed](../content/atlassianjiraaudit-jira-site-admin-user-password-changed-xdr-6bf42891-b54d-4b4e-8533-babc5b3ea4c5-9e24c7ff.md) |  |
| [Jira - User removed from group](../content/atlassianjiraaudit-jira-user-removed-from-group-xdr-c13ecb19-4317-4d87-9a1c-52660dd44a7d-524ec33d.md) |  |
| [Jira - User removed from project](../content/atlassianjiraaudit-jira-user-removed-from-project-xdr-5d3af0aa-833e-48ed-a29a-8cfd2705c953-767ab0da.md) |  |
| [Jira - User's password changed multiple times](../content/atlassianjiraaudit-jira-user's-password-changed-multiple-times-xdr-943176e8-b979-45c0-8ad3-58ba6cfd41f0-9d7113c5.md) |  |
| [Jira - Workflow scheme copied](../content/atlassianjiraaudit-jira-workflow-scheme-copied-xdr-398aa0ca-45a2-4f79-bc21-ee583bbb63bc-34e0658a.md) |  |

### Hunting Queries (10)

**In solution [AtlassianJiraAudit](../solutions/atlassianjiraaudit.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Jira - Blocked tasks](../content/atlassianjiraaudit-jira-blocked-tasks-3fdc31f0-a166-4a4d-b861-f3cd262fd4a1-7619835b.md) |  |
| [Jira - New users](../content/atlassianjiraaudit-jira-new-users-aadc0945-a399-47ba-b285-c0c09ee06375-a0481184.md) |  |
| [Jira - Project versions](../content/atlassianjiraaudit-jira-project-versions-e78cb74b-576b-4e35-a46c-8d328b2d4040-33cf3a6f.md) |  |
| [Jira - Project versions released](../content/atlassianjiraaudit-jira-project-versions-released-103ccb8d-f910-4978-aba7-1ad598db822b-5808a71c.md) |  |
| [Jira - Updated projects](../content/atlassianjiraaudit-jira-updated-projects-eb409b8b-0267-4e95-b3a9-ee1a72c32409-bf0f6dcb.md) |  |
| [Jira - Updated users](../content/atlassianjiraaudit-jira-updated-users-d208b406-1509-455c-8c7d-7ffe2f893f24-bf922cc8.md) |  |
| [Jira - Updated workflow schemes](../content/atlassianjiraaudit-jira-updated-workflow-schemes-3e6ff26d-05dc-4921-9a60-444a0e28cd45-4cce8c59.md) |  |
| [Jira - Updated workflows](../content/atlassianjiraaudit-jira-updated-workflows-d4dd32bb-84a4-4fdc-9118-3039cbabb4f8-9455eb38.md) |  |
| [Jira - Users' IP addresses](../content/atlassianjiraaudit-jira-users'-ip-addresses-2265bbd2-7e97-4d69-bdfc-eeb646730d8f-5802966a.md) |  |
| [Jira - Workflow schemes added to projects](../content/atlassianjiraaudit-jira-workflow-schemes-added-to-projects-2f875fa8-ced3-4059-b453-616dbc6eb276-1856cdef.md) |  |

### Workbooks (1)

**In solution [AtlassianJiraAudit](../solutions/atlassianjiraaudit.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AtlassianJiraAudit](../content/atlassianjiraaudit-atlassianjiraaudit-cdf2e001.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [JiraAudit](../parsers/jiraaudit.md) | [AtlassianJiraAudit](../solutions/atlassianjiraaudit.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

