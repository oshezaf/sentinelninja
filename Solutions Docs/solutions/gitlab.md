# Gitlab

*Solution: GitLab*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="GitLab Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | DevOps |
| **Version** | 3.2.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-04-27 |
| **Last Updated** | 2026-11-10 |
| **Solution Folder** | [GitLab](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/GitLab) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-gitlab) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Syslog](syslog.md) |

The [GitLab](https://about.gitlab.com/solutions/devops-platform/) solution allows you to easily connect your GitLab (GitLab Enterprise Edition - Standalone) logs into Microsoft Sentinel. This gives you more security insight into your organization's DevOps pipelines.

This solution is dependent on the Syslog solution containing the Syslog via AMA connector to collect the logs. The Syslog  solution will be installed as part of this solution installation. 

 **NOTE**: Microsoft recommends installation of Syslog via AMA Connector. Legacy connector uses the Log Analytics agent which were deprecated on **Aug 31, 2024.** Using MMA and AMA on same machine can cause log duplication and extra ingestion cost [more details](https://learn.microsoft.com/en-us/azure/sentinel/ama-migrate).

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [Syslog](syslog.md) |

## Data Connectors

This solution has **1 discovered data connector(s)⚠️** (not in Solution definition):

- [[Deprecated] GitLab](../connectors/gitlab.md) ⚠️

Connectors from dependency solutions:

- [Syslog via Legacy Agent](../connectors/syslog.md) *(dependency on [Syslog](syslog.md))*
- [Syslog via AMA](../connectors/syslogama.md) *(dependency on [Syslog](syslog.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

## Tables Used

This solution uses **3 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SigninLogs`](../tables/signinlogs.md) | - | Analytics, Custom Detection |
| [`Syslog`](../tables/syslog.md) | [Syslog via AMA](../connectors/syslogama.md) (dependency), [Syslog via Legacy Agent](../connectors/syslog.md) (dependency), [[Deprecated] GitLab](../connectors/gitlab.md) | Analytics, Custom Detection |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) | - | Analytics, Custom Detection |

## Content Items

This solution includes **21 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 9 |
| Custom Detection | 9 |
| Parsers | 3 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [GitLab - Abnormal number of repositories deleted](../content/gitlab-gitlab-abnormal-number-of-repositories-deleted-3efd09bd-a582-4410-b7ec-5ff21cfad7bd-e932ffd2.md) | Medium | Impact | [`Syslog`](../tables/syslog.md) |
| [GitLab - Brute-force Attempts](../content/gitlab-gitlab-brute-force-attempts-2238d13a-cf05-4973-a83f-d12a25dbb153-84a2fd44.md) | Medium | CredentialAccess | [`Syslog`](../tables/syslog.md) |
| [GitLab - External User Added to GitLab](../content/gitlab-gitlab-external-user-added-to-gitlab-c1544d8f-cbbd-4e35-8d32-5b9312279833-0ecac57f.md) | Medium | Persistence | [`Syslog`](../tables/syslog.md) |
| [GitLab - Local Auth - No MFA](../content/gitlab-gitlab-local-auth-no-mfa-e0b45487-5c79-482d-8ac0-695de8c031af-0b436ca9.md) | Medium | CredentialAccess | [`Syslog`](../tables/syslog.md) |
| [GitLab - Personal Access Tokens creation over time](../content/gitlab-gitlab-personal-access-tokens-creation-over-time-4d6d8b0e-6d9a-4857-a141-f5d89393cddb-e2442425.md) | Medium | Collection | [`Syslog`](../tables/syslog.md) |
| [GitLab - Repository visibility to Public](../content/gitlab-gitlab-repository-visibility-to-public-8b291c3d-90ba-4ebf-af2c-0283192d430e-27c058ed.md) | Medium | Persistence, DefenseEvasion, CredentialAccess | [`Syslog`](../tables/syslog.md) |
| [GitLab - SSO - Sign-Ins Burst](../content/gitlab-gitlab-sso-sign-ins-burst-57b1634b-531d-4eab-a456-8b855887428f-5a07493b.md) | Medium | CredentialAccess | [`SigninLogs`](../tables/signinlogs.md) |
| [GitLab - TI - Connection from Malicious IP](../content/gitlab-gitlab-ti-connection-from-malicious-ip-7241740a-5280-4b74-820a-862312d721a8-aca76b78.md) | Medium | InitialAccess | [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) |
| [GitLab - User Impersonation](../content/gitlab-gitlab-user-impersonation-0f4f16a2-b464-4c10-9a42-993da3e15a40-bad32e25.md) | Medium | Persistence | [`Syslog`](../tables/syslog.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [GitLab - Abnormal number of repositories deleted](../content/gitlab-gitlab-abnormal-number-of-repositories-deleted-xdr-3efd09bd-a582-4410-b7ec-5ff21cfad7bd-bc2cdf6a.md) | 'This hunting queries identify an unusual increase of repo deletion activities adversaries may want ... | [`Syslog`](../tables/syslog.md) *(read)* |
| [GitLab - Brute-force Attempts](../content/gitlab-gitlab-brute-force-attempts-xdr-2238d13a-cf05-4973-a83f-d12a25dbb153-c26b2c9b.md) | 'This query relies on GitLab Application Logs to get failed logins to highlight brute-force attempts... | [`Syslog`](../tables/syslog.md) *(read)* |
| [GitLab - External User Added to GitLab](../content/gitlab-gitlab-external-user-added-to-gitlab-xdr-c1544d8f-cbbd-4e35-8d32-5b9312279833-1711c9c9.md) | 'This queries GitLab Application logs to list external user accounts (i.e.: account not in allow-lis... | [`Syslog`](../tables/syslog.md) *(read)* |
| [GitLab - Local Auth - No MFA](../content/gitlab-gitlab-local-auth-no-mfa-xdr-e0b45487-5c79-482d-8ac0-695de8c031af-47117acb.md) | 'This query checks GitLab Audit Logs to see if a user authenticated without MFA. Ot might mean that ... | [`Syslog`](../tables/syslog.md) *(read)* |
| [GitLab - Personal Access Tokens creation over time](../content/gitlab-gitlab-personal-access-tokens-creation-over-time-xdr-4d6d8b0e-6d9a-4857-a141-f5d89393cddb-5de3191d.md) | 'This queries GitLab Audit Logs for access tokens. Attacker can exfiltrate data from you GitLab repo... | [`Syslog`](../tables/syslog.md) *(read)* |
| [GitLab - Repository visibility to Public](../content/gitlab-gitlab-repository-visibility-to-public-xdr-8b291c3d-90ba-4ebf-af2c-0283192d430e-8048e756.md) | 'This query leverages GitLab Audit Logs. A repository in GitLab changed visibility from Private or I... | [`Syslog`](../tables/syslog.md) *(read)* |
| [GitLab - SSO - Sign-Ins Burst](../content/gitlab-gitlab-sso-sign-ins-burst-xdr-57b1634b-531d-4eab-a456-8b855887428f-7c0dbd1f.md) | 'This query relies on Microsoft Entra ID sign-in activity when Microsoft Entra ID is used for SSO wi... | [`SigninLogs`](../tables/signinlogs.md) *(read)* |
| [GitLab - TI - Connection from Malicious IP](../content/gitlab-gitlab-ti-connection-from-malicious-ip-xdr-7241740a-5280-4b74-820a-862312d721a8-f1f40c41.md) | 'This query correlates Threat Intelligence data from Microsoft Sentinel with GitLab NGINX Access Log... | [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) *(read)* |
| [GitLab - User Impersonation](../content/gitlab-gitlab-user-impersonation-xdr-0f4f16a2-b464-4c10-9a42-993da3e15a40-f1a788b3.md) | 'This queries GitLab Audit Logs for user impersonation. A malicious operator or a compromised admin ... | [`Syslog`](../tables/syslog.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [GitLabAccess](../parsers/gitlabaccess.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |
| [GitLabApp](../parsers/gitlabapp.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |
| [GitLabAudit](../parsers/gitlabaudit.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                        |
|-------------|--------------------------------|-------------------------------------------------------------------------------------------|
| 3.2.3       | 08-11-2026                     | Updated Defender XDR **Custom Detections** (`GitLab_ExternalUser.yaml`, `GitLab_LocalAuthNoMFA.yaml`, `GitLab_PAT_Repo.yaml`, `GitLab_RepoVisibilityChange.yaml`) to use `GitLabAudit` parser table identifier |
| 3.2.2       | 28-10-2026                     | Added Defender XDR **Custom Detections** and updated **Analytic Rules** (`GitLab_PAT_Repo.yaml`, `GitLab_Repo_Deletion.yaml`, `GitLab_SignInBurst.yaml`, `GitLab_Impersonation.yaml`) and **Parser** (`GitLabApp.yaml`) |
| 3.0.3       | 13-10-2026                     | Corrected entity-mapped column names and updated the saved-searches API version                     |
| 3.0.2       | 12-12-2024                     | Removed Deprecated **Data connectors**                                                    |
| 3.0.1       | 24-07-2023                     | Deprecated data connectors                                                                |
| 3.0.0       | 11-07-2023                     | Modifying text as there is rebranding from Azure Active Directory to Microsoft Entra ID   |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

