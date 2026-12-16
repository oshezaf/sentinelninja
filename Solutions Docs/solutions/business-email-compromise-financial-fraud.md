# Business Email Compromise - Financial Fraud

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Business Email Compromise - Financial Fraud Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.2.4 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2023-08-04 |
| **Last Updated** | 2026-10-27 |
| **Solution Folder** | [Business Email Compromise - Financial Fraud](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Business%20Email%20Compromise%20-%20Financial%20Fraud) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-bec_financialfraud) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Microsoft Entra ID](microsoft-entra-id.md), [Microsoft 365](microsoft-365.md), [Amazon Web Services](amazon-web-services.md), [Microsoft Defender XDR](microsoft-defender-xdr.md), [Okta Single Sign-On](okta-single-sign-on.md) |

[Business Email Compromise (BEC)](https://www.microsoft.com/en-in/security/business/security-101/what-is-business-email-compromise-bec?rtc=1) attacks often aim to commit financial fraud by locating sensitive payment or invoice details and using these to hijack legitimate transactions. This solution, in combination with other solutions listed below, provide a range of content to help detect and investigate BEC attacks at different stages of the attack cycle, and across multiple data sources including AWS, SAP, Okta, Dynamics 365, Microsoft Entra ID, Microsoft 365 and network logs.

This content covers all stages of the attack chain from an initial phishing attack vector, establishing persistence to an environment, locating and collecting sensitive financial information from data stores, and then perpetrating and hiding their fraud. This range of content complements the coverage [Microsoft Defender XDR provides across Microsoft Defender products](https://learn.microsoft.com/microsoft-365/security/defender/automatic-attack-disruption).

In order to gain the most comprehensive coverage possible customers should deploy the content included in this solution as well as content from the following solutions:

 1. Microsoft Entra ID solution for Microsoft Sentinel

 2. Microsoft 365 solution for Microsoft Sentinel

 3. Amazon Web Services

 4. Microsoft Defender XDR

 5. Okta Single Sign On



## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **5 other solution(s)**:

| Solution |
|:---------|
| [Amazon Web Services](amazon-web-services.md) |
| [Microsoft 365](microsoft-365.md) |
| [Microsoft Defender XDR](microsoft-defender-xdr.md) |
| [Microsoft Entra ID](microsoft-entra-id.md) |
| [Okta Single Sign-On](okta-single-sign-on.md) |

## Data Connectors

**This solution does not include its own data connectors** but uses connectors from dependency solutions:

- [Amazon Web Services](../connectors/aws.md) *(dependency on [Amazon Web Services](amazon-web-services.md))*
- [Amazon Web Services S3](../connectors/awss3.md) *(dependency on [Amazon Web Services](amazon-web-services.md))*
- [Amazon Web Services S3 WAF](../connectors/awss3wafccpdefinition.md) *(dependency on [Amazon Web Services](amazon-web-services.md))*
- [Microsoft Entra ID](../connectors/azureactivedirectory.md) *(dependency on [Microsoft Entra ID](microsoft-entra-id.md))*
- [Microsoft Defender XDR](../connectors/microsoftthreatprotection.md) *(dependency on [Microsoft Defender XDR](microsoft-defender-xdr.md))*
- [Microsoft 365 (formerly, Office 365)](../connectors/office365.md) *(dependency on [Microsoft 365](microsoft-365.md))*
- [[DEPRECATED] Okta Single Sign-On (using Azure Function)](../connectors/oktasso.md) *(dependency on [Okta Single Sign-On](okta-single-sign-on.md))*
- [Okta Single Sign-On (Polling CCP)](../connectors/oktasso-polling.md) *(dependency on [Okta Single Sign-On](okta-single-sign-on.md))*
- [Okta Single Sign-On (via Codeless Connector Framework)](../connectors/oktassov2.md) *(dependency on [Okta Single Sign-On](okta-single-sign-on.md))*

## Tables Used

This solution queries **6 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | Analytics |
| [`AuditLogs`](../tables/auditlogs.md) | Analytics, Custom Detection, Hunting |
| [`AwsBucketAPILogs_CL`](../tables/awsbucketapilogs-cl.md) | Hunting |
| [`EmailEvents`](../tables/emailevents.md) | Hunting |
| [`OfficeActivity`](../tables/officeactivity.md) | Analytics, Custom Detection, Hunting |
| [`SigninLogs`](../tables/signinlogs.md) | Hunting |

### Internal Tables

The following **2 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`BehaviorAnalytics`](../tables/behavioranalytics.md) | Hunting |
| [`IdentityInfo`](../tables/identityinfo.md) | Analytics, Custom Detection, Hunting |

## Content Items

This solution includes **25 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Hunting Queries | 13 |
| Analytic Rules | 7 |
| Custom Detection | 5 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Account Elevated to New Role](../content/business-email-compromise-financial-fraud-account-elevated-to-new-role-c1c66f0b-5531-4a3e-a619-9d2f770ef730-301c0a50.md) | Medium | Persistence | [`AuditLogs`](../tables/auditlogs.md) |
| [Authentication Method Changed for Privileged Account](../content/business-email-compromise-financial-fraud-authentication-method-changed-for-privileged-account-feb0a2fb-ae75-4343-8cbc-ed545f1da289-05036a5e.md) | High | Persistence | [`AuditLogs`](../tables/auditlogs.md)<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md) |
| [Malicious BEC Inbox Rule](../content/business-email-compromise-financial-fraud-malicious-bec-inbox-rule-8ac77493-3cae-4840-8634-15fb23f8fb68-ae4ecd95.md) | Medium | Persistence, DefenseEvasion | [`OfficeActivity`](../tables/officeactivity.md) |
| [Privileged Account Permissions Changed](../content/business-email-compromise-financial-fraud-privileged-account-permissions-changed-0433c8a3-9aa6-4577-beef-2ea23be41137-ddff1dcb.md) | Medium | PrivilegeEscalation | [`AuditLogs`](../tables/auditlogs.md)<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md) |
| [Suspicious access of BEC related documents](../content/business-email-compromise-financial-fraud-suspicious-access-of-bec-related-documents-cd8d946d-10a4-40a9-bac1-6d0a6c847d65-1afb8e2e.md) | Medium | Collection | - |
| [Suspicious access of BEC related documents in AWS S3 buckets](../content/business-email-compromise-financial-fraud-suspicious-access-of-bec-related-documents-in-aws-s3-buckets-f3e2d35f-1202-4215-995c-4654ef07d1d8-5612c5c0.md) | Medium | Collection | [`AWSCloudTrail`](../tables/awscloudtrail.md) |
| [User Added to Admin Role](../content/business-email-compromise-financial-fraud-user-added-to-admin-role-2a09f8cb-deb7-4c40-b08b-9137667f1c0b-3a4fbb41.md) | Low | PrivilegeEscalation | [`AuditLogs`](../tables/auditlogs.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Account Elevated to New Role](../content/business-email-compromise-financial-fraud-account-elevated-to-new-role-xdr-c1c66f0b-5531-4a3e-a619-9d2f770ef730-076585f0.md) | 'Detects an account that is elevated to a new role where that account has not had that role in the l... | [`AuditLogs`](../tables/auditlogs.md) *(read)* |
| [Authentication Method Changed for Privileged Account](../content/business-email-compromise-financial-fraud-authentication-method-changed-for-privileged-account-xdr-feb0a2fb-ae75-4343-8cbc-ed545f1da289-cc093a8c.md) | 'Identifies authentication methods being changed for a privileged account. This could be an indicati... | [`AuditLogs`](../tables/auditlogs.md) *(read)*<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md) *(read)* |
| [Malicious BEC Inbox Rule](../content/business-email-compromise-financial-fraud-malicious-bec-inbox-rule-xdr-8ac77493-3cae-4840-8634-15fb23f8fb68-542f1ae6.md) | 'Often times after the initial compromise in a BEC attack the attackers create inbox rules to delete... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Privileged Account Permissions Changed](../content/business-email-compromise-financial-fraud-privileged-account-permissions-changed-xdr-0433c8a3-9aa6-4577-beef-2ea23be41137-6203dd8f.md) | 'Detects changes to permissions assigned to admin users. Threat actors may try and increase permissi... | [`AuditLogs`](../tables/auditlogs.md) *(read)*<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md) *(read)* |
| [User Added to Admin Role](../content/business-email-compromise-financial-fraud-user-added-to-admin-role-xdr-2a09f8cb-deb7-4c40-b08b-9137667f1c0b-09a73c8c.md) | 'Detects a user being added to a new privileged role. Monitor these additions to ensure the users ar... | [`AuditLogs`](../tables/auditlogs.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Email Forwarding Configuration with SAP download](../content/business-email-compromise-financial-fraud-email-forwarding-configuration-with-sap-download-0576750e-6b61-4545-845f-f5b8f29a0cc4-0b297ea9.md) | InitialAccess, Collection, Exfiltration | [`EmailEvents`](../tables/emailevents.md)<br>[`OfficeActivity`](../tables/officeactivity.md) |
| [High count download from a SAP Privileged account](../content/business-email-compromise-financial-fraud-high-count-download-from-a-sap-privileged-account-2843e796-3d6c-4a78-a815-1db783b346a3-6000edff.md) | InitialAccess, Exfiltration | - |
| [Login attempts using Legacy Auth](../content/business-email-compromise-financial-fraud-login-attempts-using-legacy-auth-b7918a0a-c6fe-4b6d-9111-b0b0c477f1a8-3c2feb3c.md) | InitialAccess, Persistence | [`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md)<br>[`IdentityInfo`](../tables/identityinfo.md) |
| [Microsoft Entra ID signins from new locations](../content/business-email-compromise-financial-fraud-microsoft-entra-id-signins-from-new-locations-41fa6e2d-afe9-4398-9356-cec3a927e44e-6ce1e4de.md) | InitialAccess | [`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md) |
| [Office Mail Rule Creation with suspicious archive mail move activity](../content/business-email-compromise-financial-fraud-office-mail-rule-creation-with-suspicious-archive-mail-move-ac-f50a26d7-ffdb-4471-90b9-3be78c60e4f2-4287ee6e.md) | Collection, Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [Risky Sign-in with new MFA method](../content/business-email-compromise-financial-fraud-risky-sign-in-with-new-mfa-method-bfacf634-c75e-4291-998c-ecbc0323d943-114a4a02.md) | Persistence | [`AuditLogs`](../tables/auditlogs.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md)<br>[`IdentityInfo`](../tables/identityinfo.md) |
| [S3 Bucket outbound Data transfer anomaly](../content/business-email-compromise-financial-fraud-s3-bucket-outbound-data-transfer-anomaly-0ef8dee1-eb94-44c8-b59b-2eb096a4b983-3e43e48f.md) | Exfiltration | [`AwsBucketAPILogs_CL`](../tables/awsbucketapilogs-cl.md) |
| [Successful Signin From Non-Compliant Device](../content/business-email-compromise-financial-fraud-successful-signin-from-non-compliant-device-99885ff5-00cf-49e8-9452-6de6aba2a5c7-20eaa2d1.md) | InitialAccess | [`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md)<br>[`IdentityInfo`](../tables/identityinfo.md) |
| [Suspicious Data Access to S3 Bucket from Unknown IP](../content/business-email-compromise-financial-fraud-suspicious-data-access-to-s3-bucket-from-unknown-ip-669e1338-b1a2-4d73-b720-a1e60d5d1474-b350221c.md) | Collection | - |
| [User Accounts - New Single Factor Auth](../content/business-email-compromise-financial-fraud-user-accounts-new-single-factor-auth-8eace93b-f38c-47b7-a21d-739556d31db6-94f60108.md) | InitialAccess | *Internal use:*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md) |
| [User Accounts - Unusual authentications occurring when countries do not conduct normal business operations.](../content/business-email-compromise-financial-fraud-user-accounts-unusual-authentications-occurring-when-countries-f56b2223-0d4d-4347-9de4-822d195624ee-ea198d62.md) | InitialAccess | [`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md) |
| [User Login IP Address Teleportation](../content/business-email-compromise-financial-fraud-user-login-ip-address-teleportation-09a7c5fc-0649-4f7d-a21b-36a754cef6b6-e3c0bf58.md) | InitialAccess | [`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`BehaviorAnalytics`](../tables/behavioranalytics.md)<br>[`IdentityInfo`](../tables/identityinfo.md) |
| [User detection added to privilege groups based in Watchlist](../content/business-email-compromise-financial-fraud-user-detection-added-to-privilege-groups-based-in-watchlist-8c5bc38a-438d-48fb-ae3f-7f356d3e5ba9-ddbfdf3a.md) | Reconnaissance, PrivilegeEscalation | [`AuditLogs`](../tables/auditlogs.md) |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                           |
|-------------|--------------------------------|------------------------------------------------------------------------------|
| 3.2.4       | 27-11-2026                     | Repackaged solution for PR #15290 (package refresh and metadata alignment). |
| 3.2.3       | 22-10-2026                     | Removed unsupported AWS S3 **Custom Detection** (`SuspiciousAccessOfBECRelatedDocumentsInAWSS3Buckets.yaml`). |
| 3.0.11      | 26-10-2026                     | Fixed time-window and join logic in **Hunting Query** Risky Sign-in with new MFA method |
| 3.0.10       | 10-11-2025                     | Update in **Analytical Rule** alert description                                          |
| 3.0.9       | 05-06-2024                     | **Analytical Rule** description updated                                          |
| 3.0.8       | 04-04-2024                     | Updated **Entity Mappings**                                                     |
| 3.0.7       | 28-02-2024                     | Removed usage of BlastRadius from **Hunting Queries**                        |
| 3.0.6       | 16-02-2024                     | Updated the solution to fix **Analytic Rules** deployment issue                               |
| 3.0.5       | 08-02-2024                     | Tagged for dependent solutions for deployment                                |
| 3.0.4       | 10-01-2024                     | Updated **Analytic Rule** (AuthenticationMethodChangedforPrivilegedAccount.yaml)         |
| 3.0.3       | 23-11-2023                     | Updated description of **Hunting query**                                     | 
| 3.0.2       | 06-11-2023                     | Changes for rebranding from Microsoft 365 Defender to Microsoft Defender XDR |
| 3.0.1       | 03-11-2023                     | Updated **Analytic Rule** datatype and descriptions for **Hunting queries**  |
| 3.0.0       | 07-08-2023                     | Initial Solution Release                                                     |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

