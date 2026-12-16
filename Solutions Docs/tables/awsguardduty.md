# AWSGuardDuty

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for AWSGuardDuty table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | AWS |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/awsguardduty) |
| **Azure Monitor Logs Ingestion API** | [View Documentation](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (19 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/awsguardduty)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AccountId | string | The AWS account ID of the owner of the source network interface for which traffic is recorded. If the network interface is created by an AWS service, for example when creating a VPC endpoint or Network Load Balancer, the record may display unknown for this field. |
| ActivityType | string | A formatted string representing the type of activity that triggered the finding. |
| Arn | string | Amazon resource name of the finding. |
| Description | string | Description of the primary purpose of the threat or attack related to the finding. |
| Id | string | A unique Finding ID for this finding type and set of parameters. New occurrences of activity matching this pattern will be aggregated to the same ID. |
| Partition | string | The AWS partition in which the finding was generated. |
| Region | string | The AWS region in which the finding was generated. |
| ResourceDetails | dynamic | Gives details on the AWS resource that was targeted by the trigger activity. The information available varies based on resource type and action typ. |
| SchemaVersion | string | The Guard Duty finding version. |
| ServiceDetails | dynamic | Gives details on the AWS service that was related to the finding, including Action, Actor/Target, Evidence, Anomalous behavior and Additional information. |
| Severity | int | A finding's assigned severity level of either High, Medium, or Low. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| TimeCreated | datetime | The time and date when this finding was first created. If this value differs from Updated at (TimeGenerated), it indicates that the activity has occurred multiple times and is an ongoing issue. |
| TimeGenerated | datetime | The timestamp (UTC) of when the event was generated, The last time this finding was updated with new activity matching the pattern that prompted GuardDuty to generate this finding. |
| Title | string | Summary of the primary purpose of the threat or attack related to the finding. |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [AWSGuardDuty Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/awsguardduty)

## Solutions (3)

This table is used by the following solutions:

- [Amazon Web Services](../solutions/amazon-web-services.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Amazon Web Services S3](../connectors/awss3.md) |  |

---

## Content Items Using This Table (14)

### Analytic Rules (4)

**In solution [Amazon Web Services](../solutions/amazon-web-services.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [AWSGuardDuty - GuardDuty Alert](../content/amazon-web-services-awsguardduty-guardduty-alert-bf0cde21-0c41-48f6-a40c-6b5bd71fa106-e00c6b5a.md) |  |

**In solution [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cross-Cloud Suspicious Compute resource creation in GCP](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-suspicious-compute-resource-creation-i-5c847e47-0a07-4c01-ab99-5817ad6cb11e-be6ace2e.md) |  |
| [Cross-Cloud Unauthorized Credential Access Detection From AWS RDS Login](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-unauthorized-credential-access-detecti-122fbc6a-57ab-4aa7-b9a9-51ac4970cac1-bb7f7aa6.md) |  |
| [Unauthorized user access across AWS and Azure](../content/multi-cloud-attack-coverage-essentials-resource-abuse-unauthorized-user-access-across-aws-and-azure-60f31001-018a-42bf-8045-a92e1f361b7b-6d3ff85e.md) |  |

### Defender Custom Detections (4)

**In solution [Amazon Web Services](../solutions/amazon-web-services.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [AWSGuardDuty - GuardDuty Alert](../content/amazon-web-services-awsguardduty-guardduty-alert-xdr-bf0cde21-0c41-48f6-a40c-6b5bd71fa106-2e5a4dfc.md) |  |

**In solution [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Cross-Cloud Suspicious Compute resource creation in GCP](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-suspicious-compute-resource-creati-xdr-5c847e47-0a07-4c01-ab99-5817ad6cb11e-4b6cd784.md) |  |
| [Cross-Cloud Unauthorized Credential Access Detection From AWS RDS Login](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-unauthorized-credential-access-det-xdr-122fbc6a-57ab-4aa7-b9a9-51ac4970cac1-4005f77f.md) |  |
| [Unauthorized user access across AWS and Azure](../content/multi-cloud-attack-coverage-essentials-resource-abuse-unauthorized-user-access-across-aws-and-azure-xdr-60f31001-018a-42bf-8045-a92e1f361b7b-343efaa3.md) |  |

### Hunting Queries (3)

**In solution [Amazon Web Services](../solutions/amazon-web-services.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [AWS GuardDuty - EKS privilege escalation and credential access](../content/amazon-web-services-aws-guardduty-eks-privilege-escalation-and-credential-access-869d2742-80d8-4b72-89ad-af31ea6b7437-18f92ef6.md) | `ActivityType has "Kubernetes"`<br>`ActivityType has_any "PrivilegeEscalation:IAMUser/InstanceCredentialExfiltration"` |
| [AWS GuardDuty - High severity findings clustered by account and actor](../content/amazon-web-services-aws-guardduty-high-severity-findings-clustered-by-account-and-actor-d9329491-ab19-4903-aa0f-7affb388b011-dd98ec41.md) |  |
| [AWS GuardDuty - Publicly exposed or weakly protected S3 buckets](../content/amazon-web-services-aws-guardduty-publicly-exposed-or-weakly-protected-s3-buckets-81ff8c3c-b7c1-40ff-9389-800fcf2d484e-9c60c133.md) | `ActivityType has_any "Policy:S3"` |

### Workbooks (2)

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AWS S3 Workbook](../content/github-only-aws-s3-workbook-b26ba947.md) |  |

### Defender Workbooks (1)

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |  |

## Parsers Using This Table (2)

### ASIM Parsers (2)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAlertEventAWSGuardDuty](../asim/asimalerteventawsguardduty.md) | AlertEvent | AWS GuardDuty |  |
| [ASimNetworkSessionAWSGuardDuty](../asim/asimnetworksessionawsguardduty.md) | NetworkSession | AWS GuardDuty |  |

## Selection Criteria Summary (2 criteria, 2 total references)

References by type: 0 connectors, 2 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ActivityType has "Kubernetes"`<br>`ActivityType has_any "PrivilegeEscalation:IAMUser/InstanceCredentialExfiltration"` | - | 1 | - | - | **1** |
| `ActivityType has_any "Policy:S3"` | - | 1 | - | - | **1** |
| **Total** | **0** | **2** | **0** | **0** | **2** |

### ActivityType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has Kubernetes` | - | 1 | - | - | **1** |
| `has_any PrivilegeEscalation:IAMUser/InstanceCredentialExfiltration` | - | 1 | - | - | **1** |
| `has_any Policy:S3` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

