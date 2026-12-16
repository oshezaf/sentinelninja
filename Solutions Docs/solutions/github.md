# Microsoft Sentinel - Continuous Threat Monitoring for GitHub

*Solution: GitHub*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/GitHub.svg" alt="GitHub Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | DevOps |
| **Version** | 3.5.4 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2021-10-18 |
| **Last Updated** | 2026-10-29 |
| **Solution Folder** | [GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/GitHub) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoftcorporation1622712991604.sentinel4github) · Rating: ★★☆☆☆ 2.3/5 (3 ratings) · Popularity: 🟡 Low (22%) |

The [GitHub](https://github.com/) Enterprise Audit Log solution for Microsoft Sentinel enables you to ingest GitHub Audit Logs into Microsoft Sentinel using the GitHub Enterprise Audit Log API, to view the data in Workbooks, query it to create custom alerts, and improve your investigation process. The solution also includes 13 XDR Detection rules for Microsoft Defender XDR.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs
- [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api)
- [Azure Functions](https://azure.microsoft.com/services/functions/#overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **5 data connector(s)**:

- [GitHub Enterprise Audit Log (via Azure Storage)](../connectors/githubauditblobconnector.md)
- [GitHub Enterprise Audit Log (via Codeless Connector Framework)](../connectors/githubauditdefinitionv2.md)
- [[Deprecated] GitHub Enterprise Audit Log](../connectors/githubecauditlogpolling.md)
- [GitHub (using Webhooks)](../connectors/githubwebhook.md)
- [GitHub (using Webhooks) V2](../connectors/githubwebhookv2.md) 🔶

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **6 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`GitHubAdvancedSecurityAlerts_CL`](../tables/githubadvancedsecurityalerts-cl.md) 🔶 | [GitHub (using Webhooks) V2](../connectors/githubwebhookv2.md) | Workbooks |
| [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) | [[Deprecated] GitHub Enterprise Audit Log](../connectors/githubecauditlogpolling.md) | Analytics, Custom Detection, Hunting |
| [`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) | [GitHub Enterprise Audit Log (via Codeless Connector Framework)](../connectors/githubauditdefinitionv2.md), [[Deprecated] GitHub Enterprise Audit Log](../connectors/githubecauditlogpolling.md) | Analytics, Custom Detection, Hunting |
| [`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) | [GitHub Enterprise Audit Log (via Azure Storage)](../connectors/githubauditblobconnector.md), [[Deprecated] GitHub Enterprise Audit Log](../connectors/githubecauditlogpolling.md) | Analytics, Custom Detection, Hunting |
| [`GitHubRepoLogs_CL`](../tables/githubrepologs-cl.md) | - | Analytics |
| [`githubscanaudit_CL`](../tables/githubscanaudit-cl.md) | [GitHub (using Webhooks)](../connectors/githubwebhook.md), [GitHub (using Webhooks) V2](../connectors/githubwebhookv2.md) | Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **42 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 14 |
| Custom Detection | 13 |
| Hunting Queries | 8 |
| Parsers | 5 |
| Workbooks | 2 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [GitHub - A payment method was removed](../content/github-github-a-payment-method-was-removed-6bb50582-caac-4a9b-9afb-3fee766ebbf7-e799ada5.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub - Oauth application - a client secret was removed](../content/github-github-oauth-application-a-client-secret-was-removed-0b85a077-8ba5-4cb5-90f7-1e882afe10c5-3d9031f7.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub - Repository was created](../content/github-github-repository-was-created-0b85a077-8ba5-4cb5-90f7-1e882afe10c2-bac13237.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub - Repository was destroyed](../content/github-github-repository-was-destroyed-0b85a077-8ba5-4cb5-90f7-1e882afe10c3-96c04043.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub - User visibility Was changed](../content/github-github-user-visibility-was-changed-0b85a077-8ba5-4cb5-90f7-1e882afe20c9-d51a61fb.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub - User was added to the organization](../content/github-github-user-was-added-to-the-organization-0b85a077-8ba5-4cb5-90f7-1e882afe10c4-4e723f97.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub - User was blocked](../content/github-github-user-was-blocked-0b85a077-8ba5-4cb5-90f7-1e882afe10c8-97304d92.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub - User was invited to the repository](../content/github-github-user-was-invited-to-the-repository-0b85a077-8ba5-4cb5-90f7-1e882afe40c9-7209ee58.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub - pull request was created](../content/github-github-pull-request-was-created-0b85a077-8ba5-4cb5-90f7-1e882afe10c7-18555696.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub - pull request was merged](../content/github-github-pull-request-was-merged-0b85a077-8ba5-4cb5-90f7-1e882afe10c6-76d24a7f.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub Activites from a New Country](../content/github-github-activites-from-a-new-country-f041e01d-840d-43da-95c8-4188f6cef546-14943f98.md) | Medium | InitialAccess | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub Security Vulnerability in Repository](../content/github-github-security-vulnerability-in-repository-5436f471-b03d-41cb-b333-65891f887c43-30f5673a.md) | Informational | InitialAccess, Execution, PrivilegeEscalation, DefenseEvasion, CredentialAccess, LateralMovement | [`GitHubRepoLogs_CL`](../tables/githubrepologs-cl.md) |
| [GitHub Two Factor Auth Disable](../content/github-github-two-factor-auth-disable-3ff0fffb-d963-40c0-b235-3404f915add7-154f9e3d.md) | Medium | DefenseEvasion | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [NRT GitHub Two Factor Auth Disable](../content/github-nrt-github-two-factor-auth-disable-594c653d-719a-4c23-b028-36e3413e632e-4470b247.md) | Medium | DefenseEvasion | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [GitHub - A payment method was removed](../content/github-github-a-payment-method-was-removed-xdr-6bb50582-caac-4a9b-9afb-3fee766ebbf7-0fda4574.md) | 'Detect activities when a payment method was removed. This query runs every day and its severity is ... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub - Oauth application - a client secret was removed](../content/github-github-oauth-application-a-client-secret-was-removed-xdr-0b85a077-8ba5-4cb5-90f7-1e882afe10c5-001037a3.md) | 'Detect activities when a client secret was removed. This query runs every day and its severity is M... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub - Repository was created](../content/github-github-repository-was-created-xdr-0b85a077-8ba5-4cb5-90f7-1e882afe10c2-7aa13eb3.md) | 'Detect activities when a repository was created. This query runs every day and its severity is Medi... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub - Repository was destroyed](../content/github-github-repository-was-destroyed-xdr-0b85a077-8ba5-4cb5-90f7-1e882afe10c3-a6898a5f.md) | 'Detect activities when a repository was destroyed. This query runs every day and its severity is Me... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub - User visibility Was changed](../content/github-github-user-visibility-was-changed-xdr-0b85a077-8ba5-4cb5-90f7-1e882afe20c9-d33441f2.md) | 'Detect activities when a user visibility Was changed. This query runs every day and its severity is... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub - User was added to the organization](../content/github-github-user-was-added-to-the-organization-xdr-0b85a077-8ba5-4cb5-90f7-1e882afe10c4-b4ec7780.md) | 'Detect activities when a user was added to the organization. This query runs every day and its seve... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub - User was blocked](../content/github-github-user-was-blocked-xdr-0b85a077-8ba5-4cb5-90f7-1e882afe10c8-3134676f.md) | 'Detect activities when a user was blocked on the repository. This query runs every day and its seve... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub - User was invited to the repository](../content/github-github-user-was-invited-to-the-repository-xdr-0b85a077-8ba5-4cb5-90f7-1e882afe40c9-7ff04926.md) | 'Detect activities when a user was invited to the repository. This query runs every day and its seve... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub - pull request was created](../content/github-github-pull-request-was-created-xdr-0b85a077-8ba5-4cb5-90f7-1e882afe10c7-4e79d11a.md) | 'Detect activities when a pull request was created. This query runs every day and its severity is Me... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub - pull request was merged](../content/github-github-pull-request-was-merged-xdr-0b85a077-8ba5-4cb5-90f7-1e882afe10c6-a2dd1a43.md) | 'Detect activities when a pull request was merged. This query runs every day and its severity is Med... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub Activites from a New Country](../content/github-github-activites-from-a-new-country-xdr-f041e01d-840d-43da-95c8-4188f6cef546-6e1cb142.md) | 'Detect activities from a location that was not recently or was never visited by the user or by any ... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHub Two Factor Auth Disable](../content/github-github-two-factor-auth-disable-xdr-3ff0fffb-d963-40c0-b235-3404f915add7-c8ffa62e.md) | 'Two-factor authentication is a process where a user is prompted during the sign-in process for an a... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [NRT GitHub Two Factor Auth Disable](../content/github-nrt-github-two-factor-auth-disable-xdr-594c653d-719a-4c23-b028-36e3413e632e-2c38a839.md) | 'Two-factor authentication is a process where a user is prompted during the sign-in process for an a... | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [GitHub First Time Invite Member and Add Member to Repo](../content/github-github-first-time-invite-member-and-add-member-to-repo-f0d30d3c-e6ad-480a-90e8-1bd7cc84881b-0912ca5c.md) | Persistence | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) |
| [GitHub First Time Repo Delete](../content/github-github-first-time-repo-delete-c3237d88-fdc4-4dee-8b90-118ded2c507c-69cfe798.md) | Impact | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md)<br>[`GitHub_CL`](../tables/github-cl.md) |
| [GitHub Inactive or New Account Access or Usage](../content/github-github-inactive-or-new-account-access-or-usage-b8508e24-47a6-4f8e-9066-3cc937197e7f-be1de63d.md) | Persistence | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md)<br>[`GitHub_CL`](../tables/github-cl.md) |
| [GitHub Mass Deletion of repos or projects](../content/github-github-mass-deletion-of-repos-or-projects-67da5c4e-49f2-476d-96ff-2dbe4b855a48-2f132015.md) | Impact | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md)<br>[`GitHub_CL`](../tables/github-cl.md) |
| [GitHub OAuth App Restrictions Disabled](../content/github-github-oauth-app-restrictions-disabled-667e6a70-adc9-49b7-9cf3-f21927c71959-0ae7ca34.md) | Persistence, DefenseEvasion | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md)<br>[`GitHub_CL`](../tables/github-cl.md) |
| [GitHub Repo switched from private to public](../content/github-github-repo-switched-from-private-to-public-a6e2afd3-559c-4e88-a693-39c1f6789ef1-cb2a47a1.md) | Collection | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md)<br>[`GitHub_CL`](../tables/github-cl.md) |
| [GitHub Update Permissions](../content/github-github-update-permissions-ec986fb7-34ed-4528-a5f3-a496e61d8860-a49819f7.md) | Persistence, DefenseEvasion | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md)<br>[`GitHub_CL`](../tables/github-cl.md) |
| [GitHub User Grants Access and Other User Grants Access](../content/github-github-user-grants-access-and-other-user-grants-access-f18c4dfb-4fa6-4a9d-9bd3-f7569d1d685a-1b34b5bf.md) | Persistence, PrivilegeEscalation | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md)<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md)<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md)<br>[`GitHub_CL`](../tables/github-cl.md) |

### Workbooks

| Name | Tables Used |
|:-----|:------------|
| [GitHub](../content/github-github-87916f66.md) | [`GitHubAdvancedSecurityAlerts_CL`](../tables/githubadvancedsecurityalerts-cl.md)<br>[`githubscanaudit_CL`](../tables/githubscanaudit-cl.md) |
| [GitHubAdvancedSecurity](../content/github-githubadvancedsecurity-62e1aa58.md) | [`GitHubAdvancedSecurityAlerts_CL`](../tables/githubadvancedsecurityalerts-cl.md)<br>[`githubscanaudit_CL`](../tables/githubscanaudit-cl.md) |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [GitHubAuditData](../parsers/githubauditdata.md) | - | [`GitHubAuditLogPolling_CL`](../tables/githubauditlogpolling-cl.md) *(read)*<br>[`GitHubAuditLogsV2_CL`](../tables/githubauditlogsv2-cl.md) *(read)*<br>[`GitHubAuditLogsV3_CL`](../tables/githubauditlogsv3-cl.md) *(read)* |
| [GitHubCodeScanningData](../parsers/githubcodescanningdata.md) | - | - |
| [GitHubDependabotData](../parsers/githubdependabotdata.md) | - | - |
| [GitHubScanAudit](../parsers/githubscanaudit.md) | - | - |
| [GitHubSecretScanningData](../parsers/githubsecretscanningdata.md) | - | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                       |
|-------------|--------------------------------|--------------------------------------------------------------------------|
| 3.5.4       | 28-10-2026                     | Migrated 13 **Analytic Rules** to Microsoft Defender XDR **Custom Detections** and packaged V3.1 solution. |
| 3.5.3       | 15-10-2026                     | Added CCF rate-limit and Azure Storage migration guidance, clarified the Azure Government Blob streaming limitation in both audit connectors, and updated Azure Storage setup guidance. Documented Webhooks V1's Azure Government limitation and migration to V2; added automatic Azure Government authentication selection, deployment guidance, and an updated Function package for GitHub Webhooks V2, with connector metadata version 1.0.2. |
| 3.5.2       | 15-09-2026                     | Added new audit fields in the CCF and Azure Storage connectors while preserving existing output column names and types, providing shared documentation for the schema of V2 and V3 tables. Enabled system-assigned identity on new and existing Event Grid topics while preserving existing principals, tags, and attached user-assigned identities; Added Create/Use existing sender-permission choices. |
| 3.5.1       | 13-08-2026                     | Added source storage subscription and resource group details to the Azure Storage data connector request for authorization validation. |
| 3.5.0       | 30-07-2026                     | Promoted the GitHub Azure Storage Audit Logs data connector to GA, add multi-stream support, and updated its generated configuration with advanced Event Grid filters. |
| 3.4.0       | 25-06-2026                     | Added all api.request fields and created V3 table for AzStorage connector         |
| 3.3.1       | 17-06-2026                     | Added SAS related instruction.          |
| 3.3.0       | 04-06-2026                     | Introducing a new Azure Storage CCF GitHub Audit Log Connector for Public Preview.          |
| 3.2.1       | 04-05-2026                     | Migrated Parsers and Workbooks to `githubscanaudit` CLv1 & CLv2 union alias.          |
| 3.2.0       | 24-04-2026                     | Added **GitHub Webhook V2** data connector (CLv2/Logs Ingestion API) public preview. |
| 3.1.4       | 19-03-2026                     | Fix NRT 2FA rule for new parser format. |
| 3.1.3       | 29-01-2026                     | Promoted GitHub Enterprise Cloud Audit Log CCF connector from Public Preview to GA. |
| 3.1.2       | 24-11-2025                     | Added clarity to Github Enterprise Audit CCF connector definition to use API URL. |
| 3.1.1       | 13-11-2025                     | Fixed URL handling for GitHub Enterprise Audit CCF connector.|
| 3.1.0       | 05-11-2025                     | Updated Github Enterprise Audit CCF connector to use full URL instead of enterprise name. |
| 3.0.9       | 05-09-2025                     | Enhancements to user guidance for connecting GitHub Enterprise audit logs connector                      |
| 3.0.8       | 26-08-2025                     | Removed deprecated tag from webhook connector.                      |
| 3.0.7       | 19-06-2025                     | Introducing a new CCF-based GitHub Enterprise Audit connector to replace the CLV1 connector                      |
| 3.0.6       | 26-04-2024                     | Repackaged for fix on parser in maintemplate to have old parsername and parentid.                    |
| 3.0.5       | 18-04-2024                     | Repackaged to fix parser issue.                                                  |
| 3.0.4       | 04-04-2024                     | Updated Entity Mappings in **Analytic Rules**.                                                 |
| 3.0.3       | 31-01-2024                     | Updated the solution to fix **Analytic Rules** deployment issue.              |
| 3.0.2       | 06-11-2023                     | Updated the **Workbook** name to resolve the issue of multiple keywords.  |
| 3.0.1       | 22-08-2023                     | Modified **GitHubWorkbook** to add new features (a.Filtering by organizations, b.Filtering by repository topics).  |
| 3.0.0       | 17-07-2023                     | **Data Connectors** description updated & Code Enhancements added for **Workbooks**. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

