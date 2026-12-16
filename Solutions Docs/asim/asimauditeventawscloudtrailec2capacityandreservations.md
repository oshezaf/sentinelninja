# <img src="../images/asim-badge.png" alt="ASIM" style="height:32px;width:auto;vertical-align:middle"> Audit Event ASIM parser for AWS CloudTrail EC2 CapacityAndReservations activity

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

---

## Parser Information

| Property | Value |
|:---------|:------|
| **Parser Name** | `ASimAuditEventAWSCloudTrailEC2CapacityAndReservations` |
| **Built-in Parser** | `_ASim_AuditEvent_AWSCloudTrailEC2CapacityAndReservations` |
| **Schema** | AuditEvent |
| **Schema Version** | 1.0.0 |
| **Parser Type** | 🔌 Source (product-specific) |
| **Product** | AWS CloudTrail |
| **Parser Version** | 0.1.1 ([version history](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2CapacityAndReservations.md)) |
| **Last Updated** | Dec 01, 2026 |
| **Unifying Parser** | [ASimAuditEventAWSCloudTrail](asimauditeventawscloudtrail.md) |
| **Source File** | [Parsers\ASimAuditEvent\Parsers\ASimAuditEventAWSCloudTrailEC2CapacityAndReservations.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Parsers/ASimAuditEvent/Parsers/ASimAuditEventAWSCloudTrailEC2CapacityAndReservations.yaml) |

## Description

Normalizes AWSCloudTrail events from ec2.amazonaws.com for Capacity Reservations and
fleets, Capacity Manager, Capacity Blocks, Dedicated Hosts, Reserved Instances, and
Scheduled Instances. Includes cancellation and date-change quotes and monitored Capacity
Manager tag keys. This parser is referenced by ASimAuditEventAWSCloudTrail.

## Source Tables

This parser reads from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | `EventName in "AcceptCapacityReservationBillingOwnership,AcceptReservedInstancesExchangeQuote,AllocateHosts,AssociateCapacityReservationBillingOwner,CancelCapacityReservation,CancelCapacityReservationFleets,CancelReservedInstancesListing,ConfirmProductInstance,CreateCapacityManagerDataExport,CreateCapacityReservation,CreateCapacityReservationBySplitting,CreateCapacityReservationCancellationQuote,CreateCapacityReservationDateChangeQuote,CreateCapacityReservationFleet,CreateInterruptibleCapacityReservationAllocation,CreateReservedInstancesListing,DeleteCapacityManagerDataExport,DeleteQueuedReservedInstances,DescribeCapacityBlockExtensionHistory,DescribeCapacityBlockExtensionOfferings,DescribeCapacityBlockStatus,DescribeCapacityBlocks,DescribeCapacityManagerDataExports,DescribeCapacityReservationBillingRequests,DescribeCapacityReservationFleets,DescribeCapacityReservationTopology,DescribeCapacityReservations,DescribeHostReservationOfferings,DescribeHostReservations,DescribeHosts,DescribeMacHosts,DescribeReservedInstances,DescribeReservedInstancesListings,DescribeReservedInstancesModifications,DescribeReservedInstancesOfferings,DescribeScheduledInstances,DisassociateCapacityReservationBillingOwner,EnableCapacityManager,GetCapacityReservationUsage,GetGroupsForCapacityReservation,GetHostReservationPurchasePreview,GetReservedInstancesExchangeQuote,ModifyCapacityReservation,ModifyCapacityReservationFleet,ModifyHosts,ModifyReservedInstances,MoveCapacityReservationInstances,PurchaseCapacityBlock,PurchaseCapacityBlockExtension,PurchaseHostReservation,PurchaseReservedInstancesOffering,PurchaseScheduledInstances,RejectCapacityReservationBillingOwnership,ReleaseHosts,RunScheduledInstances,UpdateCapacityManagerMonitoredTagKeys,UpdateInterruptibleCapacityReservationAllocation"`<br>`EventSource == "ec2.amazonaws.com"` | ✓ | ✓ | ✓ |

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
- [Amazon EC2 actions by service and resource](https://docs.aws.amazon.com/ec2/latest/devguide/OperationList-query.html)
- [Amazon EC2 API actions](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_Operations.html)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

