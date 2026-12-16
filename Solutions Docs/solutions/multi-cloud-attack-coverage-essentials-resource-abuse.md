# Multi Cloud Attack Coverage Essentials - Resource Abuse

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Multi Cloud Attack Coverage Essentials - Resource Abuse Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.2.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2023-11-22 |
| **Last Updated** | 2026-10-28 |
| **Solution Folder** | [Multi Cloud Attack Coverage Essentials - Resource Abuse](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Multi%20Cloud%20Attack%20Coverage%20Essentials%20-%20Resource%20Abuse) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-multicloudattackcoverage) · Popularity: ⚪ Very Low (0%) |
| **Pre-requisites** | [Microsoft Defender XDR](microsoft-defender-xdr.md), [Microsoft Entra ID](microsoft-entra-id.md), [Amazon Web Services](amazon-web-services.md), [GoogleCloudPlatformIAM](googlecloudplatformiam.md), [Google Cloud Platform Audit Logs](google-cloud-platform-audit-logs.md) |

The rise of Multi Cloud Resource Abuse attacks poses a significant threat to the security and integrity of cloud infrastructures. These attacks target the vulnerabilities within AWS, GCP, and Azure cloud environments, aiming to exploit misconfigurations, weak access controls, or compromised credentials to gain unauthorized access, manipulate resources, and extract valuable data across diverse cloud platforms. The Multi Cloud Resource Abuse Attack Solution is designed to fortify the detection and prevention measures against such malicious activities. By integrating detection capabilities across AWS, GCP, and Azure cloud infrastructures, this solution offers a set of detection strategies across various cloud platforms, including AWS, GCP, and Azure, aiming to identify abnormal activities, unauthorized access attempts, resource misuse, and data exfiltration. The solution encompasses log monitoring, anomaly detection, and behaviour analysis to detect and respond to potential breaches or abuses. This solution extends its coverage to include a wide array of cloud-based services such as AWS IAM, Azure AD, GCP IAM, storage services, and more, ensuring a comprehensive approach to identifying, mitigating, and responding to potential threats.

 For details on the required solutions, see the [Pre-requisites](#pre-requisites) section below.

**Keywords:** Multi-cloud, Cross-cloud, AWS, GCP, GuardDuty, AWS GuardDuty, GCP Security, Security Console, Cloud abuse, Resource Abuse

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
| [Google Cloud Platform Audit Logs](google-cloud-platform-audit-logs.md) |
| [GoogleCloudPlatformIAM](googlecloudplatformiam.md) |
| [Microsoft Defender XDR](microsoft-defender-xdr.md) |
| [Microsoft Entra ID](microsoft-entra-id.md) |

## Data Connectors

**This solution does not include its own data connectors** but uses connectors from dependency solutions:

- [Amazon Web Services](../connectors/aws.md) *(dependency on [Amazon Web Services](amazon-web-services.md))*
- [Amazon Web Services S3](../connectors/awss3.md) *(dependency on [Amazon Web Services](amazon-web-services.md))*
- [Amazon Web Services S3 WAF](../connectors/awss3wafccpdefinition.md) *(dependency on [Amazon Web Services](amazon-web-services.md))*
- [Microsoft Entra ID](../connectors/azureactivedirectory.md) *(dependency on [Microsoft Entra ID](microsoft-entra-id.md))*
- [GCP Pub/Sub Audit Logs](../connectors/gcpauditlogsdefinition.md) *(dependency on [Google Cloud Platform Audit Logs](google-cloud-platform-audit-logs.md))*
- [Google Cloud Platform IAM (via Codeless Connector Framework)](../connectors/gcpiamccpdefinition.md) *(dependency on [GoogleCloudPlatformIAM](googlecloudplatformiam.md))*
- [[DEPRECATED] Google Cloud Platform IAM](../connectors/gcpiamdataconnector.md) *(dependency on [GoogleCloudPlatformIAM](googlecloudplatformiam.md))*
- [GCP Pub/Sub Audit Logs](../connectors/gcppub-subauditlogs.md) *(dependency on [Google Cloud Platform Audit Logs](google-cloud-platform-audit-logs.md))*
- [Microsoft Defender XDR](../connectors/microsoftthreatprotection.md) *(dependency on [Microsoft Defender XDR](microsoft-defender-xdr.md))*

## Tables Used

This solution queries **4 table(s)** from its content items:

| Table | Used By Content |
|-------|----------------|
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | Analytics, Custom Detection |
| [`AWSGuardDuty`](../tables/awsguardduty.md) | Analytics, Custom Detection |
| [`GCPAuditLogs`](../tables/gcpauditlogs.md) | Analytics, Custom Detection |
| [`SigninLogs`](../tables/signinlogs.md) | Analytics, Custom Detection |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Content |
|-------|----------------|
| [`AlertInfo`](../tables/alertinfo.md) | Custom Detection |
| [`IdentityInfo`](../tables/identityinfo.md) | Analytics, Custom Detection |
| [`SecurityAlert`](../tables/securityalert.md) | Analytics, Custom Detection |

## Content Items

This solution includes **18 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 9 |
| Custom Detection | 9 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Cross-Cloud Password Spray detection](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-password-spray-detection-1f40ed57-f54b-462f-906a-ac3a89cc90d4-5128b308.md) | Medium | CredentialAccess | [`AWSCloudTrail`](../tables/awscloudtrail.md)<br>[`SigninLogs`](../tables/signinlogs.md) |
| [Cross-Cloud Suspicious Compute resource creation in GCP](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-suspicious-compute-resource-creation-i-5c847e47-0a07-4c01-ab99-5817ad6cb11e-be6ace2e.md) | Low | InitialAccess, Execution, Persistence, PrivilegeEscalation, CredentialAccess, Discovery, LateralMovement | [`AWSGuardDuty`](../tables/awsguardduty.md)<br>[`GCPAuditLogs`](../tables/gcpauditlogs.md) |
| [Cross-Cloud Suspicious user activity observed in GCP Envourment](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-suspicious-user-activity-observed-in-g-58e306fe-1c49-4b8f-9b0e-15f25e8f0cd7-36b1a06d.md) | Medium | InitialAccess, Execution, Persistence, PrivilegeEscalation, CredentialAccess, Discovery | [`GCPAuditLogs`](../tables/gcpauditlogs.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |
| [Cross-Cloud Unauthorized Credential Access Detection From AWS RDS Login](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-unauthorized-credential-access-detecti-122fbc6a-57ab-4aa7-b9a9-51ac4970cac1-bb7f7aa6.md) | Medium | CredentialAccess, InitialAccess | [`AWSGuardDuty`](../tables/awsguardduty.md)<br>[`SigninLogs`](../tables/signinlogs.md) |
| [High-Risk Cross-Cloud User Impersonation](../content/multi-cloud-attack-coverage-essentials-resource-abuse-high-risk-cross-cloud-user-impersonation-f4a28082-2808-4783-9736-33c1ae117475-11195fd6.md) | Medium | PrivilegeEscalation | [`AWSCloudTrail`](../tables/awscloudtrail.md)<br>[`SigninLogs`](../tables/signinlogs.md) |
| [Successful AWS Console Login from IP Address Observed Conducting Password Spray](../content/multi-cloud-attack-coverage-essentials-resource-abuse-successful-aws-console-login-from-ip-address-obser-188db479-d50a-4a9c-a041-644bae347d1f-57aa98e4.md) | Medium | InitialAccess, CredentialAccess | [`AWSCloudTrail`](../tables/awscloudtrail.md)<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md)<br>[`SecurityAlert`](../tables/securityalert.md) |
| [Suspicious AWS console logins by credential access alerts](../content/multi-cloud-attack-coverage-essentials-resource-abuse-suspicious-aws-console-logins-by-credential-access-b51fe620-62ad-4ed2-9d40-5c97c0a8231f-dbe5a529.md) | Medium | InitialAccess, CredentialAccess | [`AWSCloudTrail`](../tables/awscloudtrail.md)<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md)<br>[`SecurityAlert`](../tables/securityalert.md) |
| [Unauthorized user access across AWS and Azure](../content/multi-cloud-attack-coverage-essentials-resource-abuse-unauthorized-user-access-across-aws-and-azure-60f31001-018a-42bf-8045-a92e1f361b7b-6d3ff85e.md) | Medium | CredentialAccess, Exfiltration, Discovery | [`AWSGuardDuty`](../tables/awsguardduty.md)<br>[`SigninLogs`](../tables/signinlogs.md) |
| [User impersonation by Identity Protection alerts](../content/multi-cloud-attack-coverage-essentials-resource-abuse-user-impersonation-by-identity-protection-alerts-11c3d541-5fa5-49df-8218-d1c98584473b-06b1ea41.md) | Medium | PrivilegeEscalation | [`AWSCloudTrail`](../tables/awscloudtrail.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Cross-Cloud Password Spray detection](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-password-spray-detection-xdr-1f40ed57-f54b-462f-906a-ac3a89cc90d4-9f8438e2.md) | 'This detection focuses on identifying potential cross-cloud brute force / Password Spray attempts i... | [`AWSCloudTrail`](../tables/awscloudtrail.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)* |
| [Cross-Cloud Suspicious Compute resource creation in GCP](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-suspicious-compute-resource-creati-xdr-5c847e47-0a07-4c01-ab99-5817ad6cb11e-4b6cd784.md) | 'This detection identifies potential suspicious activity across multi-cloud environments by combinin... | [`AWSGuardDuty`](../tables/awsguardduty.md) *(read)*<br>[`GCPAuditLogs`](../tables/gcpauditlogs.md) *(read)* |
| [Cross-Cloud Suspicious user activity observed in GCP Environment](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-suspicious-user-activity-observed--xdr-58e306fe-1c49-4b8f-9b0e-15f25e8f0cd7-2db7ae55.md) | 'This detection query aims to correlate potentially suspicious user activities logged in Google Clou... | [`GCPAuditLogs`](../tables/gcpauditlogs.md) *(read)*<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)* |
| [Cross-Cloud Unauthorized Credential Access Detection From AWS RDS Login](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-unauthorized-credential-access-det-xdr-122fbc6a-57ab-4aa7-b9a9-51ac4970cac1-4005f77f.md) | 'This detection correlates AWS GuardDuty Credential Access alerts related to Amazon Relational Datab... | [`AWSGuardDuty`](../tables/awsguardduty.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)* |
| [High-Risk Cross-Cloud User Impersonation](../content/multi-cloud-attack-coverage-essentials-resource-abuse-high-risk-cross-cloud-user-impersonation-xdr-f4a28082-2808-4783-9736-33c1ae117475-285e0256.md) | 'This detection focuses on identifying high-risk cross-cloud activities and sign-in anomalies that m... | [`AWSCloudTrail`](../tables/awscloudtrail.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)* |
| [Successful AWS Console Login from IP Address Observed Conducting Password Spray](../content/multi-cloud-attack-coverage-essentials-resource-abuse-successful-aws-console-login-from-ip-address-o-xdr-188db479-d50a-4a9c-a041-644bae347d1f-99ebcf3c.md) | 'This query aims to detect instances of successful AWS console login events followed by multiple fai... | [`AWSCloudTrail`](../tables/awscloudtrail.md) *(read)*<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md) *(read)*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)* |
| [Suspicious AWS console logins by credential access alerts](../content/multi-cloud-attack-coverage-essentials-resource-abuse-suspicious-aws-console-logins-by-credential-ac-xdr-b51fe620-62ad-4ed2-9d40-5c97c0a8231f-30595d8f.md) | 'This query aims to detect instances of successful AWS console logins that align with high-severity ... | [`AWSCloudTrail`](../tables/awscloudtrail.md) *(read)*<br>*Internal use:*<br>[`IdentityInfo`](../tables/identityinfo.md) *(read)*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)* |
| [Unauthorized user access across AWS and Azure](../content/multi-cloud-attack-coverage-essentials-resource-abuse-unauthorized-user-access-across-aws-and-azure-xdr-60f31001-018a-42bf-8045-a92e1f361b7b-343efaa3.md) | 'This detection compiles and correlates unauthorized user access alerts originating from AWS GuardDu... | [`AWSGuardDuty`](../tables/awsguardduty.md) *(read)*<br>[`SigninLogs`](../tables/signinlogs.md) *(read)* |
| [User impersonation by Identity Protection alerts](../content/multi-cloud-attack-coverage-essentials-resource-abuse-user-impersonation-by-identity-protection-aler-xdr-11c3d541-5fa5-49df-8218-d1c98584473b-f894383e.md) | 'This detection focuses on identifying user-related events involving IAM roles, groups, user access,... | [`AWSCloudTrail`](../tables/awscloudtrail.md) *(read)*<br>*Internal use:*<br>[`AlertInfo`](../tables/alertinfo.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 |
|-------------|--------------------------------|--------------------------------------------------------------------|
| 3.2.3       | 28-10-2026                     | Added Defender XDR Custom Detections for V3.1 dual-surface package |
| 3.0.3       | 07-06-2024                     | Analytical Rule description updated                                |
| 3.0.2       | 08-04-2024                     | Added Account and FullName in entity mapping                       |
| 3.0.1       | 23-02-2024                     | Tagged for dependent solutions for deployment                      |
| 3.0.0       | 22-11-2023                     | Initial Release                                                    |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

