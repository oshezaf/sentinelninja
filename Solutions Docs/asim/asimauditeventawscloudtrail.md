# <img src="../images/asim-badge.png" alt="ASIM" style="height:32px;width:auto;vertical-align:middle"> Audit Event ASIM unifying parser for AWS CloudTrail activity

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

---

## Parser Information

| Property | Value |
|:---------|:------|
| **Parser Name** | `ASimAuditEventAWSCloudTrail` (parameter-less) · `imAuditEvent` (filtering) |
| **Built-in Parser** | `_ASim_AuditEvent_AWSCloudTrail` (parameter-less) · `_Im_AuditEvent` (filtering) |
| **Schema** | AuditEvent |
| **Schema Version** | 1.0.0 |
| **Parser Type** | 📦 Union (schema-level) |
| **Parser Version** | 0.2.1 ([version history](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrail.md)) |
| **Last Updated** | Dec 03, 2026 |
| **Source File** | [Parsers\ASimAuditEvent\Parsers\ASimAuditEventAWSCloudTrail.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Parsers/ASimAuditEvent/Parsers/ASimAuditEventAWSCloudTrail.yaml) |

## Description

Unifies the EC2 action-family parsers for AWSCloudTrail audit events using a fuzzy
union.

## Products

This union parser includes parsers for the following products:

| Product | Source Parser | Solutions |
|:--------|:--------------|:----------|
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2AccountAndInfrastructure](asimauditeventawscloudtrailec2accountandinfrastructure.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2CapacityAndReservations](asimauditeventawscloudtrailec2capacityandreservations.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2EBS](asimauditeventawscloudtrailec2ebs.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2FleetAndSpot](asimauditeventawscloudtrailec2fleetandspot.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2IPAM](asimauditeventawscloudtrailec2ipam.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2IPAMRouting](asimauditeventawscloudtrailec2ipamrouting.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2ImagesAndImportExport](asimauditeventawscloudtrailec2imagesandimportexport.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2Instances](asimauditeventawscloudtrailec2instances.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2InterfacesAndAddresses](asimauditeventawscloudtrailec2interfacesandaddresses.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2LaunchAndAccess](asimauditeventawscloudtrailec2launchandaccess.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2PrivateConnectivity](asimauditeventawscloudtrailec2privateconnectivity.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2SecurityAndObservability](asimauditeventawscloudtrailec2securityandobservability.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2TransitGateway](asimauditeventawscloudtrailec2transitgateway.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2TransitGatewayRouting](asimauditeventawscloudtrailec2transitgatewayrouting.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2VPCCoreAndRouting](asimauditeventawscloudtrailec2vpccoreandrouting.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |
| AWS CloudTrail | [_ASim_AuditEvent_AWSCloudTrailEC2VerifiedAccess](asimauditeventawscloudtrailec2verifiedaccess.md) | [Amazon Web Services](../solutions/amazon-web-services.md) |

## Parameters

| Name | Type | Default |
|:-----|:-----|:--------|
| `disabled` | bool | False |
| `pack` | bool | False |

## References

- [ASIM Audit Event Schema](https://aka.ms/ASimAuditEventDoc)
- [ASIM](https://aka.ms/AboutASIM)
- [Amazon EC2 API actions](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_Operations.html)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

