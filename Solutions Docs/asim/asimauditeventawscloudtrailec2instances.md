# <img src="../images/asim-badge.png" alt="ASIM" style="height:32px;width:auto;vertical-align:middle"> Audit Event ASIM parser for AWS CloudTrail EC2 instance activity

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

---

## Parser Information

| Property | Value |
|:---------|:------|
| **Parser Name** | `ASimAuditEventAWSCloudTrailEC2Instances` |
| **Built-in Parser** | `_ASim_AuditEvent_AWSCloudTrailEC2Instances` |
| **Schema** | AuditEvent |
| **Schema Version** | 1.0.0 |
| **Parser Type** | 🔌 Source (product-specific) |
| **Product** | AWS CloudTrail |
| **Parser Version** | 0.1.1 ([version history](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2Instances.md)) |
| **Last Updated** | Dec 01, 2026 |
| **Unifying Parser** | [ASimAuditEventAWSCloudTrail](asimauditeventawscloudtrail.md) |
| **Source File** | [Parsers\ASimAuditEvent\Parsers\ASimAuditEventAWSCloudTrailEC2Instances.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Parsers/ASimAuditEvent/Parsers/ASimAuditEventAWSCloudTrailEC2Instances.yaml) |

## Description

Normalizes AWSCloudTrail events from ec2.amazonaws.com for EC2 instance lifecycle,
attributes, monitoring, metadata options, IAM instance-profile associations, SQL high
availability, and scheduled-event notifications and windows. Launch templates, console
access, instance-type discovery, images, storage, fleets, and reservation lifecycle
actions are handled separately. Includes application status checks, instance application
health, and check suppression. This parser is referenced by ASimAuditEventAWSCloudTrail.

## Source Tables

This parser reads from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | `EventName in "AssociateApplicationStatusCheck,AssociateIamInstanceProfile,AssociateInstanceEventWindow,CreateApplicationStatusCheck,CreateInstanceEventWindow,DeleteApplicationStatusCheck,DeleteInstanceEventWindow,DescribeIamInstanceProfileAssociations,DescribeInstanceAttribute,DescribeInstanceCreditSpecifications,DescribeInstanceEventWindows,DescribeInstanceImageMetadata,DescribeInstanceSqlHaHistoryStates,DescribeInstanceSqlHaStates,DescribeInstanceStatus,DescribeInstances,DisableApplicationStatusCheckSuppression,DisableInstanceSqlHaStandbyDetections,DisassociateApplicationStatusCheck,DisassociateIamInstanceProfile,DisassociateInstanceEventWindow,EnableApplicationStatusCheckSuppression,EnableInstanceSqlHaStandbyDetections,GetInstanceUefiData,ModifyApplicationStatusCheck,ModifyDefaultCreditSpecification,ModifyInstanceAttribute,ModifyInstanceCapacityReservationAttributes,ModifyInstanceCpuOptions,ModifyInstanceCreditSpecification,ModifyInstanceEventStartTime,ModifyInstanceEventWindow,ModifyInstanceMaintenanceOptions,ModifyInstanceMetadataOptions,ModifyInstanceNetworkPerformanceOptions,ModifyInstancePlacement,ModifyPrivateDnsNameOptions,ModifyPublicIpDnsNameOptions,MonitorInstances,RebootInstances,RegisterInstanceEventNotificationAttributes,ReplaceIamInstanceProfileAssociation,ReportInstanceStatus,ResetInstanceAttribute,RunInstances,SendDiagnosticInterrupt,StartInstances,StopInstances,TerminateInstances,UnmonitorInstances"`<br>`EventSource == "ec2.amazonaws.com"` | ✓ | ✓ | ✓ |

## Parameters

| Name | Type | Default |
|:-----|:-----|:--------|
| `disabled` | bool | False |
| `pack` | bool | False |
| `cutofftime` | datetime | datetime(null) |

## Associated Connectors

The following connectors provide data for this parser:

| Connector | Solution |
|:----------|:---------|
| [AWS](../connectors/aws.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |

**Solutions:** [Amazon Web Services](../solutions/amazon-web-services.md)

## References

- [ASIM Audit Event Schema](https://aka.ms/ASimAuditEventDoc)
- [ASIM](https://aka.ms/AboutASIM)
- [Amazon EC2 actions by resource](https://docs.aws.amazon.com/ec2/latest/devguide/OperationList-query-ec2.html)
- [Amazon EC2 API actions](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_Operations.html)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

