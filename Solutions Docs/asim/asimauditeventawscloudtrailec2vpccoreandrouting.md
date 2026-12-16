# <img src="../images/asim-badge.png" alt="ASIM" style="height:32px;width:auto;vertical-align:middle"> Audit Event ASIM parser for AWS CloudTrail EC2 VPCCoreAndRouting activity

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

---

## Parser Information

| Property | Value |
|:---------|:------|
| **Parser Name** | `ASimAuditEventAWSCloudTrailEC2VPCCoreAndRouting` |
| **Built-in Parser** | `_ASim_AuditEvent_AWSCloudTrailEC2VPCCoreAndRouting` |
| **Schema** | AuditEvent |
| **Schema Version** | 1.0.0 |
| **Parser Type** | 🔌 Source (product-specific) |
| **Product** | AWS CloudTrail |
| **Parser Version** | 0.1.1 ([version history](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2VPCCoreAndRouting.md)) |
| **Last Updated** | Dec 01, 2026 |
| **Unifying Parser** | [ASimAuditEventAWSCloudTrail](asimauditeventawscloudtrail.md) |
| **Source File** | [Parsers\ASimAuditEvent\Parsers\ASimAuditEventAWSCloudTrailEC2VPCCoreAndRouting.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Parsers/ASimAuditEvent/Parsers/ASimAuditEventAWSCloudTrailEC2VPCCoreAndRouting.yaml) |

## Description

Normalizes AWSCloudTrail events from ec2.amazonaws.com for VPCs, subnets, DHCP options,
VPC peering and ClassicLink, route tables and route servers, internet gateways, and NAT
gateways. This parser is referenced by ASimAuditEventAWSCloudTrail.

## Source Tables

This parser reads from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AWSCloudTrail`](../tables/awscloudtrail.md) | `EventName in "AcceptVpcPeeringConnection,AssignPrivateNatGatewayAddress,AssociateDhcpOptions,AssociateNatGatewayAddress,AssociateRouteServer,AssociateRouteTable,AssociateSubnetCidrBlock,AssociateVpcCidrBlock,AttachClassicLinkVpc,AttachInternetGateway,CreateDefaultSubnet,CreateDefaultVpc,CreateDhcpOptions,CreateEgressOnlyInternetGateway,CreateInternetGateway,CreateNatGateway,CreateRoute,CreateRouteServer,CreateRouteServerEndpoint,CreateRouteServerPeer,CreateRouteTable,CreateSubnet,CreateSubnetCidrReservation,CreateVpc,CreateVpcPeeringConnection,DeleteDhcpOptions,DeleteEgressOnlyInternetGateway,DeleteInternetGateway,DeleteNatGateway,DeleteRoute,DeleteRouteServer,DeleteRouteServerEndpoint,DeleteRouteServerPeer,DeleteRouteTable,DeleteSubnet,DeleteSubnetCidrReservation,DeleteVpc,DeleteVpcPeeringConnection,DescribeClassicLinkInstances,DescribeDhcpOptions,DescribeEgressOnlyInternetGateways,DescribeInternetGateways,DescribeNatGateways,DescribeRouteServerEndpoints,DescribeRouteServerPeers,DescribeRouteServers,DescribeRouteTables,DescribeSubnets,DescribeVpcAttribute,DescribeVpcClassicLink,DescribeVpcClassicLinkDnsSupport,DescribeVpcPeeringConnections,DescribeVpcs,DetachClassicLinkVpc,DetachInternetGateway,DisableRouteServerPropagation,DisableVgwRoutePropagation,DisableVpcClassicLink,DisableVpcClassicLinkDnsSupport,DisassociateNatGatewayAddress,DisassociateRouteServer,DisassociateRouteTable,DisassociateSubnetCidrBlock,DisassociateVpcCidrBlock,EnableRouteServerPropagation,EnableVgwRoutePropagation,EnableVpcClassicLink,EnableVpcClassicLinkDnsSupport,GetRouteServerAssociations,GetRouteServerPropagations,GetRouteServerRoutingDatabase,GetSubnetCidrReservations,GetVpcResourcesBlockingEncryptionEnforcement,ModifyRouteServer,ModifySubnetAttribute,ModifyVpcAttribute,ModifyVpcPeeringConnectionOptions,ModifyVpcTenancy,RejectVpcPeeringConnection,ReplaceRoute,ReplaceRouteTableAssociation,UnassignPrivateNatGatewayAddress"`<br>`EventSource == "ec2.amazonaws.com"` | ✓ | ✓ | ✓ |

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

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

