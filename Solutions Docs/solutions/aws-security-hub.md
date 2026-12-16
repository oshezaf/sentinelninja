# AWS Security Hub

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Aws.svg" alt="AWS Security Hub Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Cloud Security,Cloud Provider |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2025-03-12 |
| **Last Updated** | 2026-11-05 |
| **Solution Folder** | [AWS Security Hub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/AWS%20Security%20Hub) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-awssecurityhub) · Popularity: ⚪ Very Low (0%) |

AWS Security Hub Solution for Microsoft Sentinel provides data connector to ingest AWS Security Hub findings into Microsoft Sentinel.

**Additional Information**

📖 **Setup Guide:** [Connect Microsoft Sentinel to AWS](https://learn.microsoft.com/azure/sentinel/connect-aws-configure-environment) - Configure your AWS environment for Microsoft Sentinel integration

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [AWS Security Hub Findings (via Codeless Connector Framework)](../connectors/awssecurityhubfindingsccpdefinition.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) | [AWS Security Hub Findings (via Codeless Connector Framework)](../connectors/awssecurityhubfindingsccpdefinition.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |

## Content Items

This solution includes **21 content item(s)** (20 in solution, 1 discovered 🔍):

| Content Type | Total | In Solution | Discovered |
|:-------------|------:|------------:|-----------:|
| Analytic Rules | 8 | 8 | - |
| Custom Detection | 8 | 8 | - |
| Hunting Queries | 3 | 3 | - |
| Workbooks | 1 | 1 | - |
| Defender Workbook | 1 | 0 | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [AWS Security Hub - Detect CloudTrail trails lacking KMS encryption](../content/aws-security-hub-aws-security-hub-detect-cloudtrail-trails-lacking-kms-encryption-9c2f6c3b-7fd8-4c5a-9d9d-3c4f9e6a7b21-f0d5ec79.md) | Medium | Impact, DefenseEvasion | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |
| [AWS Security Hub - Detect EC2 Security groups allowing unrestricted high-risk ports](../content/aws-security-hub-aws-security-hub-detect-ec2-security-groups-allowing-unrestricted-high-risk-ports-d2b6fa0f-6a4c-4c48-8c64-5e2e1ac4e7b9-64a6560b.md) | High | InitialAccess, LateralMovement, Discovery | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |
| [AWS Security Hub - Detect IAM Policies allowing full administrative privileges](../content/aws-security-hub-aws-security-hub-detect-iam-policies-allowing-full-administrative-privileges-de1f71d2-d127-439d-a8a2-e64d3187298a-e5815f1e.md) | High | Persistence, PrivilegeEscalation | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |
| [AWS Security Hub - Detect IAM root user Access Key existence](../content/aws-security-hub-aws-security-hub-detect-iam-root-user-access-key-existence-171cbece-be87-4467-8754-63d82b3d3dfb-5ee6a7fb.md) | High | PrivilegeEscalation, Persistence | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |
| [AWS Security Hub - Detect SQS Queue lacking encryption at rest](../content/aws-security-hub-aws-security-hub-detect-sqs-queue-lacking-encryption-at-rest-7b8c5e2d-6f1c-4a1f-9e2a-3c5f7a8b9c10-2f99fc74.md) | Medium | Impact | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |
| [AWS Security Hub - Detect SQS Queue policy allowing public access](../content/aws-security-hub-aws-security-hub-detect-sqs-queue-policy-allowing-public-access-4f0f3c2a-8d44-43f8-9d9a-5b1e0d5f2c11-e5c6f3b7.md) | High | Exfiltration, Collection | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |
| [AWS Security Hub - Detect SSM documents public sharing enabled](../content/aws-security-hub-aws-security-hub-detect-ssm-documents-public-sharing-enabled-0aa20f8c-b8e4-4a34-a5b8-8b2d9dd7d1c2-2776d00c.md) | High | Execution | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |
| [AWS Security Hub - Detect root user lacking MFA](../content/aws-security-hub-aws-security-hub-detect-root-user-lacking-mfa-6b3b9b1d-0d5d-4d4a-9f0f-8d1e2c7a5f44-e099b5c2.md) | High | PrivilegeEscalation, Persistence, CredentialAccess, DefenseEvasion | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [AWS Security Hub - Detect CloudTrail trails lacking KMS encryption](../content/aws-security-hub-aws-security-hub-detect-cloudtrail-trails-lacking-kms-encryption-xdr-9c2f6c3b-7fd8-4c5a-9d9d-3c4f9e6a7b21-9c6c8dfb.md) | This query detects AWS CloudTrail trails that are not configured to use server-side encryption with ... | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) *(read)* |
| [AWS Security Hub - Detect EC2 Security groups allowing unrestricted high-risk ports](../content/aws-security-hub-aws-security-hub-detect-ec2-security-groups-allowing-unrestricted-high-risk-ports-xdr-d2b6fa0f-6a4c-4c48-8c64-5e2e1ac4e7b9-8a72d0f0.md) | This query detects EC2 Security Groups that allow unrestricted (0.0.0.0/0 or ::/0) ingress to high-r... | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) *(read)* |
| [AWS Security Hub - Detect IAM Policies allowing full administrative privileges](../content/aws-security-hub-aws-security-hub-detect-iam-policies-allowing-full-administrative-privileges-xdr-de1f71d2-d127-439d-a8a2-e64d3187298a-b42d31de.md) | This query detects AWS IAM policies that allow full administrative ("*") privileges in violation of ... | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) *(read)* |
| [AWS Security Hub - Detect IAM root user Access Key existence](../content/aws-security-hub-aws-security-hub-detect-iam-root-user-access-key-existence-xdr-171cbece-be87-4467-8754-63d82b3d3dfb-9b3538f9.md) | This query detects AWS Security Hub control IAM.4 findings indicating that an AWS account root user ... | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) *(read)* |
| [AWS Security Hub - Detect SQS Queue lacking encryption at rest](../content/aws-security-hub-aws-security-hub-detect-sqs-queue-lacking-encryption-at-rest-xdr-7b8c5e2d-6f1c-4a1f-9e2a-3c5f7a8b9c10-793146f6.md) | This query detects Amazon SQS queues without server-side encryption at rest enabled, using AWS Secur... | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) *(read)* |
| [AWS Security Hub - Detect SQS Queue policy allowing public access](../content/aws-security-hub-aws-security-hub-detect-sqs-queue-policy-allowing-public-access-xdr-4f0f3c2a-8d44-43f8-9d9a-5b1e0d5f2c11-55eb36cf.md) | This query detects Amazon SQS queues with access policies that allow public (unauthenticated or cros... | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) *(read)* |
| [AWS Security Hub - Detect SSM documents public sharing enabled](../content/aws-security-hub-aws-security-hub-detect-ssm-documents-public-sharing-enabled-xdr-0aa20f8c-b8e4-4a34-a5b8-8b2d9dd7d1c2-4b8202d4.md) | This query detects AWS accounts where public sharing is enabled, using AWS Security Hub control SSM.... | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) *(read)* |
| [AWS Security Hub - Detect root user lacking MFA](../content/aws-security-hub-aws-security-hub-detect-root-user-lacking-mfa-xdr-6b3b9b1d-0d5d-4d4a-9f0f-8d1e2c7a5f44-8d30b576.md) | This query detects AWS accounts where the root user does not have multi-factor authentication (MFA) ... | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [AWS Security Hub - CloudTrail trails without log file validation](../content/aws-security-hub-aws-security-hub-cloudtrail-trails-without-log-file-validation-e40c3c7d-0b6d-4f2d-90a4-4d9d77c2e3f5-632597f9.md) | DefenseEvasion | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |
| [AWS Security Hub - EC2 instances with public IPv4 address](../content/aws-security-hub-aws-security-hub-ec2-instances-with-public-ipv4-address-2b7f9e4e-6c3a-4c8f-9b1d-1a2f3e4c5d6b-a62da3c4.md) | InitialAccess, Exfiltration | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |
| [AWS Security Hub - IAM users with console password and no MFA](../content/aws-security-hub-aws-security-hub-iam-users-with-console-password-and-no-mfa-d5818873-a2ab-4467-8e97-60fe56ca10cc-19aaeb10.md) | PrivilegeEscalation, CredentialAccess, DefenseEvasion | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [AWSSecurityHubComplianceWorkbook](../content/aws-security-hub-awssecurityhubcomplianceworkbook-1ae5d23d.md) | - | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [AWS Security Hub Compliance Workbook](../content/aws-security-hub-aws-security-hub-compliance-workbook-6a45db48-7a49-58eb-9128-2e089477d21f-ab595a40.md) ⚠️ | - | [`AWSSecurityHubFindings`](../tables/awssecurityhubfindings.md) *(read)* |

> ⚠️ Items marked with ⚠️ are not listed in the Solution JSON file. They were discovered by scanning the solution folder and may be legacy items, under development, or excluded from the official solution package.

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.2.2       | 03-11-2026                     | Added Defender XDR **Custom Detections** for AWS Security Hub **Analytic Rules** and packaged V3.1 solution. |
| 3.0.4       | 11-06-2026                     | Updated content ID and version for the AWS Security Hub solution.  |
| 3.0.3       | 27-05-2026                     | Adding new **Workbook** for AWS Security Hub Compliance |
| 3.0.2       | 27-08-2025                     | AWS Security Hub added **Analytical Rule** and **Hunting Queries** |
| 3.0.1       | 27-06-2025                     | AWS Security Hub **CCF Data Connector** moving to GA |
| 3.0.0       | 14-05-2025                     | New **Data Connector**, Pre Release    |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

