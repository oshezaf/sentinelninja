# <img src="../images/asim-badge.png" alt="ASIM" style="height:32px;width:auto;vertical-align:middle"> ASIM Parsers Index

The Advanced Security Information Model (ASIM) provides a layer of abstraction between the various data sources and the user. ASIM parsers normalize data from different sources to a common schema, enabling queries that work across multiple data sources.

📚 **Learn more:** [ASIM-based domain solutions for Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/domain-based-essential-solutions)

🔎 **Explore the schemas:** [ASIM field definitions and parser coverage](https://oshezaf.github.io/sentinelninja/asim-browser.html)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

---

**14 schemas** with 258 source parsers and 17 unifying parsers. See [📊 Statistics](../statistics.md) for detailed breakdowns.

\* *Each unifying parser is available as a parameter-less `ASim` parser and a filtering `im`/`vim` parser; both are listed on the parser's page.*

## Schemas

- [AgentEvent](#agentevent) (2 source, 1 unifying)
- [AlertEvent](#alertevent) (16 source, 1 unifying)
- [AssetEntity](#assetentity) (1 source, 1 unifying)
- [AuditEvent](#auditevent) (40 source, 2 unifying)
- [Authentication](#authentication) (50 source, 1 unifying)
- [DhcpEvent](#dhcpevent) (2 source, 1 unifying)
- [Dns](#dns) (18 source, 1 unifying)
- [EmailEvent](#emailevent) (8 source, 1 unifying)
- [FileEvent](#fileevent) (19 source, 1 unifying)
- [NetworkSession](#networksession) (42 source, 1 unifying)
- [ProcessEvent](#processevent) (18 source, 3 unifying)
- [RegistryEvent](#registryevent) (10 source, 1 unifying)
- [UserManagement](#usermanagement) (10 source, 1 unifying)
- [WebSession](#websession) (22 source, 1 unifying)

## AgentEvent

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimAgentEvent](asimagentevent.md) | `_ASim_AgentEvent` | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAgentEvent/CHANGELOG/ASimAgentEvent.md) |

### Supported Products

[Anthropic Claude Compliance](asim-products-index.md#anthropic-claude-compliance), [Native](asim-products-index.md#native)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [AnthropicClaudeCompliance](asimagenteventanthropicclaudecompliance.md) | Anthropic Claude Compliance | [BlueVoyant Anthropic ClaudeCompliance](../solutions/bluevoyant-anthropic-claudecompliance.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAgentEvent/CHANGELOG/ASimAgentEventAnthropicClaudeCompliance.md) |
| [Native](asimagenteventnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAgentEvent/CHANGELOG/ASimAgentEventNative.md) |

## AlertEvent

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimAlertEvent](asimalertevent.md) | `_ASim_AlertEvent` | [0.2.5](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEvent.md) |

### Supported Products

[AWS GuardDuty](asim-products-index.md#aws-guardduty), [Bitdefender](asim-products-index.md#bitdefender), [Cisco Secure Endpoint](asim-products-index.md#cisco-secure-endpoint), [CrowdStrike Falcon](asim-products-index.md#crowdstrike-falcon), [Google Cloud Security Command Center](asim-products-index.md#google-cloud-security-command-center), [Google SecOps](asim-products-index.md#google-secops), [Google Threat Intelligence](asim-products-index.md#google-threat-intelligence), [Microsoft Defender XDR](asim-products-index.md#microsoft-defender-xdr), [Native](asim-products-index.md#native), [Netskope Security Cloud](asim-products-index.md#netskope-security-cloud), [Palo Alto XDR](asim-products-index.md#palo-alto-xdr), [Salesforce Real-Time Event Monitoring](asim-products-index.md#salesforce-real-time-event-monitoring), [SentinelOne](asim-products-index.md#sentinelone), [Wiz Cloud](asim-products-index.md#wiz-cloud), [Wiz Defend](asim-products-index.md#wiz-defend)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [AWSGuardDuty](asimalerteventawsguardduty.md) | AWS GuardDuty |  | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventAWSGuardDuty.md) |
| [BitdefenderGravityZone](asimalerteventbitdefendergravityzone.md) | Bitdefender | [GravityZone](../solutions/gravityzone.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventBitdefenderGravityZone.md) |
| [CiscoSecureEndpoint](asimalerteventciscosecureendpoint.md) | Cisco Secure Endpoint | [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md) | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventCiscoSecureEndpoint.md) |
| [CrowdStrikeFalcon](asimalerteventcrowdstrikefalcon.md) | CrowdStrike Falcon |  | [0.1.4](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventCrowdStrikeFalcon.md) |
| [GoogleCloudSCC](asimalerteventgooglecloudscc.md) | Google Cloud Security Command Center | [Google Cloud Platform Security Command Center](../solutions/google-cloud-platform-security-command-center.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventGoogleCloudSCC.md) |
| [GoogleSecOps](asimalerteventgooglesecops.md) | Google SecOps | [GoogleSecOps](../solutions/googlesecops.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventGoogleSecOps.md) |
| [GoogleThreatIntelligence](asimalerteventgooglethreatintelligence.md) | Google Threat Intelligence | [Google Threat Intelligence](../solutions/google-threat-intelligence.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventGoogleThreatIntelligence.md) |
| [MicrosoftDefenderXDR](asimalerteventmicrosoftdefenderxdr.md) | Microsoft Defender XDR |  | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventMicrosoftDefenderXDR.md) |
| [Native](asimalerteventnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventNative.md) |
| [NetskopeSecurityCloud](asimalerteventnetskopesecuritycloud.md) | Netskope Security Cloud | [Netskopev2](../solutions/netskopev2.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventNetskopeSecurityCloud.md) |
| [PaloAltoXDR](asimalerteventpaloaltoxdr.md) | Palo Alto XDR | [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventPaloAltoXDR.md) |
| [SalesforceRealTimeEventMonitoring](asimalerteventsalesforcerealtimeeventmonitoring.md) | Salesforce Real-Time Event Monitoring | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventSalesforceRealTimeEventMonitoring.md) |
| [SentinelOneSingularity](asimalerteventsentinelonesingularity.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventSentinelOneSingularity.md) |
| [SentinelOneSingularityAlerts](asimalerteventsentinelonesingularityalerts.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventSentinelOneSingularityAlerts.md) |
| [WizCloud](asimalerteventwizcloud.md) | Wiz Cloud | [Wiz](../solutions/wiz.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventWizCloud.md) |
| [WizDefend](asimalerteventwizdefend.md) | Wiz Defend | [Wiz](../solutions/wiz.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEventWizDefend.md) |

## AssetEntity

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimAssetEntity](asimassetentity.md) | `_ASim_AssetEntity` | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAssetEntity/CHANGELOG/ASimAssetEntity.md) |

### Supported Products

[Native](asim-products-index.md#native)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [Native](asimassetentitynative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAssetEntity/CHANGELOG/ASimAssetEntityNative.md) |

## AuditEvent

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimAuditEvent](asimauditevent.md) | `_ASim_AuditEvent` | [0.1.15](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEvent.md) |
| [ASimAuditEventAWSCloudTrail](asimauditeventawscloudtrail.md) | `_ASim_AuditEvent_AWSCloudTrail` | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrail.md) |

### Supported Products

[Alibaba Cloud ActionTrail](asim-products-index.md#alibaba-cloud-actiontrail), [AWS CloudTrail](asim-products-index.md#aws-cloudtrail), [Azure Key Vault](asim-products-index.md#azure-key-vault), [Barracuda WAF](asim-products-index.md#barracuda-waf), [Cisco ISE](asim-products-index.md#cisco-ise), [Cisco Meraki](asim-products-index.md#cisco-meraki), [CrowdStrike Falcon Data Replicator](asim-products-index.md#crowdstrike-falcon-data-replicator), [CrowdStrike Falcon Endpoint Protection](asim-products-index.md#crowdstrike-falcon-endpoint-protection), [Illumio Core](asim-products-index.md#illumio-core), [Infoblox BloxOne](asim-products-index.md#infoblox-bloxone), [Microsoft Azure](asim-products-index.md#microsoft-azure), [Microsoft SharePoint](asim-products-index.md#microsoft-sharepoint), [Microsoft Windows](asim-products-index.md#microsoft-windows), [Native](asim-products-index.md#native), [Oracle Cloud Infrastructure](asim-products-index.md#oracle-cloud-infrastructure), [Salesforce Audit Trail](asim-products-index.md#salesforce-audit-trail), [Salesforce Real-Time Event Monitoring](asim-products-index.md#salesforce-real-time-event-monitoring), [SentinelOne](asim-products-index.md#sentinelone), [SQLSecurityAudit Logs](asim-products-index.md#sqlsecurityaudit-logs), [Vectra](asim-products-index.md#vectra), [VMware Carbon Black Cloud](asim-products-index.md#vmware-carbon-black-cloud)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [AWSCloudTrailEC2AccountAndInfrastructure](asimauditeventawscloudtrailec2accountandinfrastructure.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2AccountAndInfrastructure.md) |
| [AWSCloudTrailEC2CapacityAndReservations](asimauditeventawscloudtrailec2capacityandreservations.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2CapacityAndReservations.md) |
| [AWSCloudTrailEC2EBS](asimauditeventawscloudtrailec2ebs.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2EBS.md) |
| [AWSCloudTrailEC2FleetAndSpot](asimauditeventawscloudtrailec2fleetandspot.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2FleetAndSpot.md) |
| [AWSCloudTrailEC2IPAM](asimauditeventawscloudtrailec2ipam.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2IPAM.md) |
| [AWSCloudTrailEC2IPAMRouting](asimauditeventawscloudtrailec2ipamrouting.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2IPAMRouting.md) |
| [AWSCloudTrailEC2ImagesAndImportExport](asimauditeventawscloudtrailec2imagesandimportexport.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2ImagesAndImportExport.md) |
| [AWSCloudTrailEC2Instances](asimauditeventawscloudtrailec2instances.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2Instances.md) |
| [AWSCloudTrailEC2InterfacesAndAddresses](asimauditeventawscloudtrailec2interfacesandaddresses.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2InterfacesAndAddresses.md) |
| [AWSCloudTrailEC2LaunchAndAccess](asimauditeventawscloudtrailec2launchandaccess.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2LaunchAndAccess.md) |
| [AWSCloudTrailEC2PrivateConnectivity](asimauditeventawscloudtrailec2privateconnectivity.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2PrivateConnectivity.md) |
| [AWSCloudTrailEC2SecurityAndObservability](asimauditeventawscloudtrailec2securityandobservability.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2SecurityAndObservability.md) |
| [AWSCloudTrailEC2TransitGateway](asimauditeventawscloudtrailec2transitgateway.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2TransitGateway.md) |
| [AWSCloudTrailEC2TransitGatewayRouting](asimauditeventawscloudtrailec2transitgatewayrouting.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2TransitGatewayRouting.md) |
| [AWSCloudTrailEC2VPCCoreAndRouting](asimauditeventawscloudtrailec2vpccoreandrouting.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2VPCCoreAndRouting.md) |
| [AWSCloudTrailEC2VerifiedAccess](asimauditeventawscloudtrailec2verifiedaccess.md) | AWS CloudTrail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAWSCloudTrailEC2VerifiedAccess.md) |
| [AlibabaCloudActionTrail](asimauditeventalibabacloudactiontrail.md) | Alibaba Cloud ActionTrail | [Alibaba Cloud ActionTrail](../solutions/alibaba-cloud-actiontrail.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAlibabaCloudActionTrail.md) |
| [AzureActivity](asimauditeventazureactivity.md) | Microsoft Azure | [Azure Activity](../solutions/azure-activity.md) | [0.3.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAzureActivity.md) |
| [AzureKeyVault](asimauditeventazurekeyvault.md) | Azure Key Vault |  | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventAzureKeyVault.md) |
| [BarracudaCEF](asimauditeventbarracudacef.md) | Barracuda WAF | [Barracuda WAF (legacy connector)](../solutions/barracuda-waf.md)<br>[Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.2.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventBarracudaCEF.md) |
| [BarracudaWAF](asimauditeventbarracudawaf.md) | Barracuda WAF |  | [0.2.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventBarracudaWAF.md) |
| [CiscoISE](asimauditeventciscoise.md) | Cisco ISE | [Syslog](../solutions/syslog.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventCiscoISE.md) |
| [CiscoMeraki](asimauditeventciscomeraki.md) | Cisco Meraki | [CustomLogsAma](../solutions/customlogsama.md) | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventCiscoMeraki.md) |
| [CiscoMerakiSyslog](asimauditeventciscomerakisyslog.md) | Cisco Meraki | [Syslog](../solutions/syslog.md) | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventCiscoMerakiSyslog.md) |
| [CrowdStrikeFalconDataReplicator](asimauditeventcrowdstrikefalcondatareplicator.md) | CrowdStrike Falcon Data Replicator | [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventCrowdStrikeFalconDataReplicator.md) |
| [CrowdStrikeFalconHost](asimauditeventcrowdstrikefalconhost.md) | CrowdStrike Falcon Endpoint Protection | [Common Event Format](../solutions/common-event-format.md)<br>[CrowdStrike Falcon Endpoint Protection (legacy connector)](../solutions/crowdstrike-falcon-endpoint-protection.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventCrowdStrikeFalconHost.md) |
| [IllumioSaaSCore](asimauditeventillumiosaascore.md) | Illumio Core | [IllumioSaaS](../solutions/illumiosaas.md) | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventIllumioSaaSCore.md) |
| [InfobloxBloxOne](asimauditeventinfobloxbloxone.md) | Infoblox BloxOne | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventInfobloxBloxOne.md) |
| [MicrosoftEvent](asimauditeventmicrosoftevent.md) | Microsoft Windows |  | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventMicrosoftEvent.md) |
| [MicrosoftExchangeAdmin365](asimauditeventmicrosoftexchangeadmin365.md) | Microsoft SharePoint |  | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventMicrosoftExchangeAdmin365.md) |
| [MicrosoftSecurityEvents](asimauditeventmicrosoftsecurityevents.md) | Microsoft Windows | [Windows Security Events](../solutions/windows-security-events.md) | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventMicrosoftSecurityEvents.md) |
| [MicrosoftWindowsEvents](asimauditeventmicrosoftwindowsevents.md) | Microsoft Windows | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventMicrosoftWindowsEvents.md) |
| [Native](asimauditeventnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventNative.md) |
| [OracleOCI](asimauditeventoracleoci.md) | Oracle Cloud Infrastructure | [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventOracleOCI.md) |
| [SQLSecurityAudit](asimauditeventsqlsecurityaudit.md) | SQLSecurityAudit Logs |  | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventSQLSecurityAudit.md) |
| [SalesforceAuditTrail](asimauditeventsalesforceaudittrail.md) | Salesforce Audit Trail | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventSalesforceAuditTrail.md) |
| [SalesforceRealTimeEventMonitoring](asimauditeventsalesforcerealtimeeventmonitoring.md) | Salesforce Real-Time Event Monitoring | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventSalesforceRealTimeEventMonitoring.md) |
| [SentinelOne](asimauditeventsentinelone.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventSentinelOne.md) |
| [VMwareCarbonBlackCloud](asimauditeventvmwarecarbonblackcloud.md) | VMware Carbon Black Cloud | [VMware Carbon Black Cloud (legacy connector)](../solutions/vmware-carbon-black-cloud.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventVMwareCarbonBlackCloud.md) |
| [VectraXDRAudit](asimauditeventvectraxdraudit.md) | Vectra | [Vectra XDR](../solutions/vectra-xdr.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuditEvent/CHANGELOG/ASimAuditEventVectraXDRAudit.md) |

## Authentication

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimAuthentication](asimauthentication.md) | `_ASim_Authentication` | [0.2.31](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthentication.md) |

### Supported Products

[Alibaba Cloud ActionTrail](asim-products-index.md#alibaba-cloud-actiontrail), [Aruba Networks ClearPass](asim-products-index.md#aruba-networks-clearpass), [Auth0](asim-products-index.md#auth0), [AWS](asim-products-index.md#aws), [Barracuda WAF](asim-products-index.md#barracuda-waf), [Cisco Adaptive Security Appliance (ASA)](asim-products-index.md#cisco-adaptive-security-appliance-asa), [Cisco DNAC](asim-products-index.md#cisco-dnac), [Cisco FTD](asim-products-index.md#cisco-ftd), [Cisco IOS](asim-products-index.md#cisco-ios), [Cisco ISE](asim-products-index.md#cisco-ise), [Cisco ISE Administrator](asim-products-index.md#cisco-ise-administrator), [Cisco Meraki](asim-products-index.md#cisco-meraki), [CrowdStrike Falcon Data Replicator](asim-products-index.md#crowdstrike-falcon-data-replicator), [CrowdStrike Falcon Endpoint Protection](asim-products-index.md#crowdstrike-falcon-endpoint-protection), [CyberArk Audit](asim-products-index.md#cyberark-audit), [Fortigate](asim-products-index.md#fortigate), [Google Workspace](asim-products-index.md#google-workspace), [Illumio](asim-products-index.md#illumio), [M365 Defender for EndPoint](asim-products-index.md#m365-defender-for-endpoint), [Microsoft Defender for IoT](asim-products-index.md#microsoft-defender-for-iot), [Microsoft Entra ID](asim-products-index.md#microsoft-entra-id), [Native](asim-products-index.md#native), [Okta](asim-products-index.md#okta), [OpenSSH](asim-products-index.md#openssh), [Oracle Cloud Infrastructure](asim-products-index.md#oracle-cloud-infrastructure), [Palo Alto Cortex Data Lake](asim-products-index.md#palo-alto-cortex-data-lake), [Palo Alto PAN-OS](asim-products-index.md#palo-alto-pan-os), [Palo Alto PAN-OS GlobalProtect](asim-products-index.md#palo-alto-pan-os-globalprotect), [Palo Alto Prisma Cloud Compute](asim-products-index.md#palo-alto-prisma-cloud-compute), [PostgreSQL](asim-products-index.md#postgresql), [Salesforce Login History](asim-products-index.md#salesforce-login-history), [Salesforce Real-Time Event Monitoring](asim-products-index.md#salesforce-real-time-event-monitoring), [Salesforce Service Cloud](asim-products-index.md#salesforce-service-cloud), [SentinelOne](asim-products-index.md#sentinelone), [su](asim-products-index.md#su), [sudo](asim-products-index.md#sudo), [Vectra](asim-products-index.md#vectra), [VMware Carbon Black Cloud](asim-products-index.md#vmware-carbon-black-cloud), [VMware ESXi](asim-products-index.md#vmware-esxi), [VMware vCenter](asim-products-index.md#vmware-vcenter), [Windows Security Events](asim-products-index.md#windows-security-events), [Wiz Cloud](asim-products-index.md#wiz-cloud), [Zscaler Private Access](asim-products-index.md#zscaler-private-access)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [AADManagedIdentitySignInLogs](asimauthenticationaadmanagedidentitysigninlogs.md) | Microsoft Entra ID | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) | [0.2.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationAADManagedIdentitySignInLogs.md) |
| [AADNonInteractiveUserSignInLogs](asimauthenticationaadnoninteractiveusersigninlogs.md) | Microsoft Entra ID | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) | [0.2.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationAADNonInteractiveUserSignInLogs.md) |
| [AADServicePrincipalSignInLogs](asimauthenticationaadserviceprincipalsigninlogs.md) | Microsoft Entra ID | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) | [0.2.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationAADServicePrincipalSignInLogs.md) |
| [AWSCloudTrail](asimauthenticationawscloudtrail.md) | AWS | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.2.4](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationAWSCloudTrail.md) |
| [AlibabaCloudActionTrail](asimauthenticationalibabacloudactiontrail.md) | Alibaba Cloud ActionTrail | [Alibaba Cloud ActionTrail](../solutions/alibaba-cloud-actiontrail.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationAlibabaCloudActionTrail.md) |
| [ArubaNetworksClearPass](asimauthenticationarubanetworksclearpass.md) | Aruba Networks ClearPass | [Aruba ClearPass (legacy connector)](../solutions/aruba-clearpass.md)<br>[Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationArubaNetworksClearPass.md) |
| [BarracudaWAF](asimauthenticationbarracudawaf.md) | Barracuda WAF | [Barracuda WAF (legacy connector)](../solutions/barracuda-waf.md)<br>[Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationBarracudaWAF.md) |
| [CiscoASA](asimauthenticationciscoasa.md) | Cisco Adaptive Security Appliance (ASA) | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCiscoASA.md) |
| [CiscoDNAC](asimauthenticationciscodnac.md) | Cisco DNAC | [Syslog](../solutions/syslog.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCiscoDNAC.md) |
| [CiscoFTD](asimauthenticationciscoftd.md) | Cisco FTD | [Syslog](../solutions/syslog.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCiscoFTD.md) |
| [CiscoIOS](asimauthenticationciscoios.md) | Cisco IOS | [Syslog](../solutions/syslog.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCiscoIOS.md) |
| [CiscoISE](asimauthenticationciscoise.md) | Cisco ISE | [Syslog](../solutions/syslog.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCiscoISE.md) |
| [CiscoISEAdministrator](asimauthenticationciscoiseadministrator.md) | Cisco ISE Administrator | [Syslog](../solutions/syslog.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCiscoISEAdministrator.md) |
| [CiscoMeraki](asimauthenticationciscomeraki.md) | Cisco Meraki | [CustomLogsAma](../solutions/customlogsama.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCiscoMeraki.md) |
| [CiscoMerakiSyslog](asimauthenticationciscomerakisyslog.md) | Cisco Meraki | [Syslog](../solutions/syslog.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCiscoMerakiSyslog.md) |
| [CrowdStrikeFalconDataReplicator](asimauthenticationcrowdstrikefalcondatareplicator.md) | CrowdStrike Falcon Data Replicator | [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCrowdStrikeFalconDataReplicator.md) |
| [CrowdStrikeFalconHost](asimauthenticationcrowdstrikefalconhost.md) | CrowdStrike Falcon Endpoint Protection | [Common Event Format](../solutions/common-event-format.md)<br>[CrowdStrike Falcon Endpoint Protection (legacy connector)](../solutions/crowdstrike-falcon-endpoint-protection.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCrowdStrikeFalconHost.md) |
| [CyberArkAudit](asimauthenticationcyberarkaudit.md) | CyberArk Audit | [CyberArkAudit](../solutions/cyberarkaudit.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationCyberArkAudit.md) |
| [FortinetFortigate](asimauthenticationfortinetfortigate.md) | Fortigate | [Common Event Format](../solutions/common-event-format.md)<br>[Fortinet FortiGate Next-Generation Firewall connector for Microsoft Sentinel (legacy connector)](../solutions/fortinet-fortigate-next-generation-firewall-connector-for-microsoft-sentinel.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationFortinetFortigate.md) |
| [GoogleWorkspace](asimauthenticationgoogleworkspace.md) | Google Workspace | [GoogleWorkspaceReports (legacy connector)](../solutions/googleworkspacereports.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationGoogleWorkspace.md) |
| [GoogleWorkspaceLogins](asimauthenticationgoogleworkspacelogins.md) | Google Workspace | [GoogleWorkspaceReports (legacy connector)](../solutions/googleworkspacereports.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationGoogleWorkspaceLogins.md) |
| [IllumioSaaSCore](asimauthenticationillumiosaascore.md) | Illumio | [IllumioSaaS](../solutions/illumiosaas.md) | [0.3.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationIllumioSaaSCore.md) |
| [M365Defender](asimauthenticationm365defender.md) | M365 Defender for EndPoint |  | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationM365Defender.md) |
| [MD4IoT](asimauthenticationmd4iot.md) | Microsoft Defender for IoT |  | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationMD4IoT.md) |
| [MicrosoftWindowsEvent](asimauthenticationmicrosoftwindowsevent.md) | Windows Security Events | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md)<br>[Windows Forwarded Events](../solutions/windows-forwarded-events.md)<br>[Windows Security Events](../solutions/windows-security-events.md) | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationMicrosoftWindowsEvent.md) |
| [Native](asimauthenticationnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationNative.md) |
| [OktaAuth0](asimauthenticationoktaauth0.md) | Auth0 | [Auth0](../solutions/auth0.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationOktaAuth0.md) |
| [OktaSSO](asimauthenticationoktasso.md) | Okta | [Okta Single Sign-On (legacy connector)](../solutions/okta-single-sign-on.md) | [0.4.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationOktaSSO.md) |
| [OktaSystemLogs](asimauthenticationoktasystemlogs.md) | Okta |  | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationOktaSystemLogs.md) |
| [OktaV2](asimauthenticationoktav2.md) | Okta | [Okta Single Sign-On](../solutions/okta-single-sign-on.md) | [0.4.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationOktaV2.md) |
| [OracleOCI](asimauthenticationoracleoci.md) | Oracle Cloud Infrastructure | [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationOracleOCI.md) |
| [PaloAltoCortexDataLake](asimauthenticationpaloaltocortexdatalake.md) | Palo Alto Cortex Data Lake | [Common Event Format](../solutions/common-event-format.md)<br>[PaloAltoCDL (legacy connector)](../solutions/paloaltocdl.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationPaloAltoCortexDataLake.md) |
| [PaloAltoGlobalProtect](asimauthenticationpaloaltoglobalprotect.md) | Palo Alto PAN-OS GlobalProtect | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationPaloAltoGlobalProtect.md) |
| [PaloAltoPanOS](asimauthenticationpaloaltopanos.md) | Palo Alto PAN-OS | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationPaloAltoPanOS.md) |
| [PaloAltoPrismaCloud](asimauthenticationpaloaltoprismacloud.md) | Palo Alto Prisma Cloud Compute | [Syslog](../solutions/syslog.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationPaloAltoPrismaCloud.md) |
| [PostgreSQL](asimauthenticationpostgresql.md) | PostgreSQL | [CustomLogsAma](../solutions/customlogsama.md)<br>[PostgreSQL (legacy connector)](../solutions/postgresql.md) | [0.1.4](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationPostgreSQL.md) |
| [SalesforceLoginHistory](asimauthenticationsalesforceloginhistory.md) | Salesforce Login History | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationSalesforceLoginHistory.md) |
| [SalesforceRealTimeEventMonitoring](asimauthenticationsalesforcerealtimeeventmonitoring.md) | Salesforce Real-Time Event Monitoring | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationSalesforceRealTimeEventMonitoring.md) |
| [SalesforceSC](asimauthenticationsalesforcesc.md) | Salesforce Service Cloud | [Salesforce Service Cloud (legacy connector)](../solutions/salesforce-service-cloud.md) | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationSalesforceSC.md) |
| [SentinelOne](asimauthenticationsentinelone.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationSentinelOne.md) |
| [SigninLogs](asimauthenticationsigninlogs.md) | Microsoft Entra ID | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) | [0.4.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationSigninLogs.md) |
| [Sshd](asimauthenticationsshd.md) | OpenSSH | [Syslog](../solutions/syslog.md) | [0.3.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationSshd.md) |
| [Su](asimauthenticationsu.md) | su | [Syslog](../solutions/syslog.md) | [0.3.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationSu.md) |
| [Sudo](asimauthenticationsudo.md) | sudo | [Syslog](../solutions/syslog.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationSudo.md) |
| [VMwareCarbonBlackCloud](asimauthenticationvmwarecarbonblackcloud.md) | VMware Carbon Black Cloud | [VMware Carbon Black Cloud (legacy connector)](../solutions/vmware-carbon-black-cloud.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationVMwareCarbonBlackCloud.md) |
| [VMwareESXi](asimauthenticationvmwareesxi.md) | VMware ESXi | [Cisco SD-WAN](../solutions/cisco-sd-wan.md)<br>[Cisco UCS (legacy connector)](../solutions/cisco-ucs.md)<br>[Citrix ADC (legacy connector)](../solutions/citrix-adc.md)<br>[Digital Guardian Data Loss Prevention (legacy connector)](../solutions/digital-guardian-data-loss-prevention.md)<br>[Forescout (Legacy)](../solutions/forescout-legacy.md)<br>[RSA SecurID (legacy connector)](../solutions/rsa-securid.md)<br>[Watchguard Firebox (legacy connector)](../solutions/watchguard-firebox.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationVMwareESXi.md) |
| [VMwareVCenter](asimauthenticationvmwarevcenter.md) | VMware vCenter | [CustomLogsAma](../solutions/customlogsama.md)<br>[VMware vCenter (legacy connector)](../solutions/vmware-vcenter.md) | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationVMwareVCenter.md) |
| [VectraXDRAudit](asimauthenticationvectraxdraudit.md) | Vectra | [Vectra XDR](../solutions/vectra-xdr.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationVectraXDRAudit.md) |
| [WizCloud](asimauthenticationwizcloud.md) | Wiz Cloud | [Wiz](../solutions/wiz.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationWizCloud.md) |
| [ZscalerZPA](asimauthenticationzscalerzpa.md) | Zscaler Private Access | [CustomLogsAma](../solutions/customlogsama.md)<br>[Zscaler Private Access (ZPA) (legacy connector)](../solutions/zscaler-private-access-zpa.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAuthentication/CHANGELOG/ASimAuthenticationZscalerZPA.md) |

## DhcpEvent

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimDhcpEvent](asimdhcpevent.md) | `_ASim_DhcpEvent` | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDhcpEvent/CHANGELOG/ASimDhcpEvent.md) |

### Supported Products

[Infoblox BloxOne](asim-products-index.md#infoblox-bloxone), [Native](asim-products-index.md#native)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [InfobloxBloxOne](asimdhcpeventinfobloxbloxone.md) | Infoblox BloxOne | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDhcpEvent/CHANGELOG/ASimDhcpEventInfobloxBloxOne.md) |
| [Native](asimdhcpeventnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDhcpEvent/CHANGELOG/ASimDhcpEventNative.md) |

## Dns

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimDns](asimdns.md) | `_ASim_Dns` | [0.5.8](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDns.md) |

### Supported Products

[Azure Firewall](asim-products-index.md#azure-firewall), [Cisco Umbrella](asim-products-index.md#cisco-umbrella), [Corelight Zeek](asim-products-index.md#corelight-zeek), [CrowdStrike Falcon Data Replicator](asim-products-index.md#crowdstrike-falcon-data-replicator), [Fortinet FortiGate](asim-products-index.md#fortinet-fortigate), [GCP Cloud DNS](asim-products-index.md#gcp-cloud-dns), [Gigamon V-Series Application Metadata Intelligence](asim-products-index.md#gigamon-v-series-application-metadata-intelligence), [Halcyon](asim-products-index.md#halcyon), [Infoblox BloxOne](asim-products-index.md#infoblox-bloxone), [Infoblox NIOS](asim-products-index.md#infoblox-nios), [Microsoft Windows Events Sysmon](asim-products-index.md#microsoft-windows-events-sysmon), [MS DNS Events](asim-products-index.md#ms-dns-events), [Native](asim-products-index.md#native), [SentinelOne](asim-products-index.md#sentinelone), [Vectra AI Streams](asim-products-index.md#vectra-ai-streams), [Zscaler ZIA DNS](asim-products-index.md#zscaler-zia-dns)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [AzureFirewall](asimdnsazurefirewall.md) | Azure Firewall | [Azure Firewall](../solutions/azure-firewall.md) | [0.4.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsAzureFirewall.md) |
| [CiscoUmbrella](asimdnsciscoumbrella.md) | Cisco Umbrella | [CiscoUmbrella](../solutions/ciscoumbrella.md) | [0.3.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsCiscoUmbrella.md) |
| [CorelightZeek](asimdnscorelightzeek.md) | Corelight Zeek |  | [0.5.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsCorelightZeek.md) |
| [CrowdStrikeFalconDataReplicator](asimdnscrowdstrikefalcondatareplicator.md) | CrowdStrike Falcon Data Replicator | [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsCrowdStrikeFalconDataReplicator.md) |
| [FortinetFortiGate](asimdnsfortinetfortigate.md) | Fortinet FortiGate | [Common Event Format](../solutions/common-event-format.md)<br>[Fortinet FortiGate Next-Generation Firewall connector for Microsoft Sentinel (legacy connector)](../solutions/fortinet-fortigate-next-generation-firewall-connector-for-microsoft-sentinel.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsFortinetFortiGate.md) |
| [Gcp](asimdnsgcp.md) | GCP Cloud DNS | [GoogleCloudPlatformDNS (legacy connector)](../solutions/googlecloudplatformdns.md) | [0.4.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsGcp.md) |
| [GigamonVSeries](asimdnsgigamonvseries.md) | Gigamon V-Series Application Metadata Intelligence | [Gigamon Connector](../solutions/gigamon-connector.md) | [1.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsGigamonVSeries.md) |
| [Halcyon](asimdnshalcyon.md) | Halcyon | [Halcyon](../solutions/halcyon.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsHalcyon.md) |
| [InfobloxBloxOne](asimdnsinfobloxbloxone.md) | Infoblox BloxOne | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsInfobloxBloxOne.md) |
| [InfobloxNIOS](asimdnsinfobloxnios.md) | Infoblox NIOS | [Syslog](../solutions/syslog.md) | [0.6.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsInfobloxNIOS.md) |
| [MicrosoftNXlog](asimdnsmicrosoftnxlog.md) | MS DNS Events |  | [0.5.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsMicrosoftNXlog.md) |
| [MicrosoftOMS](asimdnsmicrosoftoms.md) | MS DNS Events | [Windows Server DNS](../solutions/windows-server-dns.md) | [0.4.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsMicrosoftOMS.md) |
| [MicrosoftSysmon](asimdnsmicrosoftsysmon.md) | Microsoft Windows Events Sysmon |  | [0.5.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsMicrosoftSysmon.md) |
| [MicrosoftSysmonWindowsEvent](asimdnsmicrosoftsysmonwindowsevent.md) | Microsoft Windows Events Sysmon | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.5.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsMicrosoftSysmonWindowsEvent.md) |
| [Native](asimdnsnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.8.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsNative.md) |
| [SentinelOne](asimdnssentinelone.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsSentinelOne.md) |
| [VectraAI](asimdnsvectraai.md) | Vectra AI Streams | [CustomLogsAma](../solutions/customlogsama.md)<br>[Vectra AI Stream](../solutions/vectra-ai-stream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsVectraAI.md) |
| [ZscalerZIA](asimdnszscalerzia.md) | Zscaler ZIA DNS | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.6.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimDns/CHANGELOG/ASimDnsZscalerZIA.md) |

## EmailEvent

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimEmailEvent](asimemailevent.md) | `_ASim_EmailEvent` | [1.0.7](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimEmailEvent/CHANGELOG/ASimEmailEvent.md) |

### Supported Products

[Microsoft Defender for Office 365](asim-products-index.md#microsoft-defender-for-office-365), [Native](asim-products-index.md#native), [Proofpoint On Demand Email Security](asim-products-index.md#proofpoint-on-demand-email-security), [Proofpoint POD MailLog](asim-products-index.md#proofpoint-pod-maillog), [Proofpoint TAP](asim-products-index.md#proofpoint-tap), [Proofpoint Targeted Attack Protection](asim-products-index.md#proofpoint-targeted-attack-protection)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [MicrosoftDefenderOffice365](asimemaileventmicrosoftdefenderoffice365.md) | Microsoft Defender for Office 365 |  | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimEmailEvent/CHANGELOG/ASimEmailEventMicrosoftDefenderOffice365.md) |
| [Native](asimemaileventnative.md) | Native |  | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimEmailEvent/CHANGELOG/ASimEmailEventNative.md) |
| [ProofpointPODMailLog](asimemaileventproofpointpodmaillog.md) | Proofpoint POD MailLog | [Proofpoint On demand(POD) Email Security (legacy connector)](../solutions/proofpoint-on-demand-pod-email-security.md) | [0.1.4](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimEmailEvent/CHANGELOG/ASimEmailEventProofpointPODMailLog.md) |
| [ProofpointPODMessage](asimemaileventproofpointpodmessage.md) | Proofpoint On Demand Email Security | [Proofpoint On demand(POD) Email Security (legacy connector)](../solutions/proofpoint-on-demand-pod-email-security.md) | [0.1.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimEmailEvent/CHANGELOG/ASimEmailEventProofpointPODMessage.md) |
| [ProofpointTAPBlocked](asimemaileventproofpointtapblocked.md) | Proofpoint TAP |  | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimEmailEvent/CHANGELOG/ASimEmailEventProofpointTAPBlocked.md) |
| [ProofpointTAPClicksBlocked](asimemaileventproofpointtapclicksblocked.md) | Proofpoint Targeted Attack Protection |  | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimEmailEvent/CHANGELOG/ASimEmailEventProofpointTAPClicksBlocked.md) |
| [ProofpointTAPClicksPermitted](asimemaileventproofpointtapclickspermitted.md) | Proofpoint Targeted Attack Protection |  | [0.1.4](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimEmailEvent/CHANGELOG/ASimEmailEventProofpointTAPClicksPermitted.md) |
| [ProofpointTAPDelivered](asimemaileventproofpointtapdelivered.md) | Proofpoint TAP |  | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimEmailEvent/CHANGELOG/ASimEmailEventProofpointTAPDelivered.md) |

## FileEvent

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimFileEvent](asimfileevent.md) | `_ASim_FileEvent` | [0.1.8](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEvent.md) |

### Supported Products

[AWS Cloud Trail](asim-products-index.md#aws-cloud-trail), [CrowdStrike Falcon Data Replicator](asim-products-index.md#crowdstrike-falcon-data-replicator), [Google Workspace](asim-products-index.md#google-workspace), [Microsoft 365 Defender for EndPoint](asim-products-index.md#microsoft-365-defender-for-endpoint), [Microsoft Azure Blob Storage](asim-products-index.md#microsoft-azure-blob-storage), [Microsoft Azure File Storage](asim-products-index.md#microsoft-azure-file-storage), [Microsoft Azure Queue Storage](asim-products-index.md#microsoft-azure-queue-storage), [Microsoft Azure Table Storage](asim-products-index.md#microsoft-azure-table-storage), [Microsoft SharePoint](asim-products-index.md#microsoft-sharepoint), [Microsoft Sysmon for Linux](asim-products-index.md#microsoft-sysmon-for-linux), [Microsoft Windows Events](asim-products-index.md#microsoft-windows-events), [Native](asim-products-index.md#native), [Salesforce Real-Time Event Monitoring](asim-products-index.md#salesforce-real-time-event-monitoring), [SentinelOne](asim-products-index.md#sentinelone), [VMware Carbon Black Cloud](asim-products-index.md#vmware-carbon-black-cloud), [Windows Sysmon](asim-products-index.md#windows-sysmon)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [AWSCloudTrail](asimfileeventawscloudtrail.md) | AWS Cloud Trail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventAWSCloudTrail.md) |
| [AzureBlobStorage](asimfileeventazureblobstorage.md) | Microsoft Azure Blob Storage | [Azure Storage](../solutions/azure-storage.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventAzureBlobStorage.md) |
| [AzureFileStorage](asimfileeventazurefilestorage.md) | Microsoft Azure File Storage | [Azure Storage](../solutions/azure-storage.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventAzureFileStorage.md) |
| [AzureQueueStorage](asimfileeventazurequeuestorage.md) | Microsoft Azure Queue Storage | [Azure Storage](../solutions/azure-storage.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventAzureQueueStorage.md) |
| [AzureTableStorage](asimfileeventazuretablestorage.md) | Microsoft Azure Table Storage | [Azure Storage](../solutions/azure-storage.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventAzureTableStorage.md) |
| [CrowdStrikeFalconDataReplicator](asimfileeventcrowdstrikefalcondatareplicator.md) | CrowdStrike Falcon Data Replicator | [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventCrowdStrikeFalconDataReplicator.md) |
| [GoogleWorkspace](asimfileeventgoogleworkspace.md) | Google Workspace | [GoogleWorkspaceReports (legacy connector)](../solutions/googleworkspacereports.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventGoogleWorkspace.md) |
| [LinuxSysmonFileCreated](asimfileeventlinuxsysmonfilecreated.md) | Microsoft Sysmon for Linux | [Syslog](../solutions/syslog.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventLinuxSysmonFileCreated.md) |
| [LinuxSysmonFileDeleted](asimfileeventlinuxsysmonfiledeleted.md) | Microsoft Sysmon for Linux | [Syslog](../solutions/syslog.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventLinuxSysmonFileDeleted.md) |
| [Microsoft365D](asimfileeventmicrosoft365d.md) | Microsoft 365 Defender for EndPoint |  | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventMicrosoft365D.md) |
| [MicrosoftSecurityEvents](asimfileeventmicrosoftsecurityevents.md) | Microsoft Windows Events | [Windows Security Events](../solutions/windows-security-events.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventMicrosoftSecurityEvents.md) |
| [MicrosoftSharePoint](asimfileeventmicrosoftsharepoint.md) | Microsoft SharePoint |  | [0.3.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventMicrosoftSharePoint.md) |
| [MicrosoftSysmon](asimfileeventmicrosoftsysmon.md) | Windows Sysmon |  | [0.5.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventMicrosoftSysmon.md) |
| [MicrosoftSysmonWindowsEvent](asimfileeventmicrosoftsysmonwindowsevent.md) | Windows Sysmon | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.4.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventMicrosoftSysmonWindowsEvent.md) |
| [MicrosoftWindowsEvents](asimfileeventmicrosoftwindowsevents.md) | Microsoft Windows Events | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventMicrosoftWindowsEvents.md) |
| [Native](asimfileeventnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventNative.md) |
| [SalesforceRealTimeEventMonitoring](asimfileeventsalesforcerealtimeeventmonitoring.md) | Salesforce Real-Time Event Monitoring | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventSalesforceRealTimeEventMonitoring.md) |
| [SentinelOne](asimfileeventsentinelone.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventSentinelOne.md) |
| [VMwareCarbonBlackCloud](asimfileeventvmwarecarbonblackcloud.md) | VMware Carbon Black Cloud | [VMware Carbon Black Cloud (legacy connector)](../solutions/vmware-carbon-black-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimFileEvent/CHANGELOG/ASimFileEventVMwareCarbonBlackCloud.md) |

## NetworkSession

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimNetworkSession](asimnetworksession.md) | `_ASim_NetworkSession` | [0.7.9](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSession.md) |

### Supported Products

[AppGate SDP](asim-products-index.md#appgate-sdp), [AWS GuardDuty](asim-products-index.md#aws-guardduty), [AWS VPC](asim-products-index.md#aws-vpc), [Azure Firewall](asim-products-index.md#azure-firewall), [Azure NSG flows](asim-products-index.md#azure-nsg-flows), [Azure NTANetAnalytics](asim-products-index.md#azure-ntanetanalytics), [Barracuda WAF](asim-products-index.md#barracuda-waf), [CheckPointFirewall](asim-products-index.md#checkpointfirewall), [CheckPointSmartDefense](asim-products-index.md#checkpointsmartdefense), [Cisco Firepower](asim-products-index.md#cisco-firepower), [Cisco FTD](asim-products-index.md#cisco-ftd), [Cisco ISE](asim-products-index.md#cisco-ise), [Cisco Meraki](asim-products-index.md#cisco-meraki), [CiscoASA](asim-products-index.md#ciscoasa), [Corelight Zeek](asim-products-index.md#corelight-zeek), [CrowdStrike Falcon Data Replicator](asim-products-index.md#crowdstrike-falcon-data-replicator), [CrowdStrike Falcon Endpoint Protection](asim-products-index.md#crowdstrike-falcon-endpoint-protection), [ForcePointFirewall](asim-products-index.md#forcepointfirewall), [Fortinet FortiGate](asim-products-index.md#fortinet-fortigate), [Gigamon V-Series Application Metadata Intelligence](asim-products-index.md#gigamon-v-series-application-metadata-intelligence), [Illumio SaaS Core](asim-products-index.md#illumio-saas-core), [M365 Defender for Endpoint](asim-products-index.md#m365-defender-for-endpoint), [Microsoft Defender for IoT](asim-products-index.md#microsoft-defender-for-iot), [Native](asim-products-index.md#native), [Palo Alto Cortex Data Lake](asim-products-index.md#palo-alto-cortex-data-lake), [Palo Alto PanOS](asim-products-index.md#palo-alto-panos), [SentinelOne](asim-products-index.md#sentinelone), [SonicWall](asim-products-index.md#sonicwall), [Sysmon for Linux](asim-products-index.md#sysmon-for-linux), [Vectra AI Streams](asim-products-index.md#vectra-ai-streams), [VMConnection](asim-products-index.md#vmconnection), [VMware Carbon Black Cloud](asim-products-index.md#vmware-carbon-black-cloud), [WatchGuard Fireware OS](asim-products-index.md#watchguard-fireware-os), [Windows Firewall](asim-products-index.md#windows-firewall), [Windows Sysmon](asim-products-index.md#windows-sysmon), [Zscaler Private Access (ZPA)](asim-products-index.md#zscaler-private-access-zpa), [Zscaler ZIA Firewall](asim-products-index.md#zscaler-zia-firewall)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [AWSGuardDuty](asimnetworksessionawsguardduty.md) | AWS GuardDuty |  | [0.1.5](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionAWSGuardDuty.md) |
| [AWSVPC](asimnetworksessionawsvpc.md) | AWS VPC | [AWS VPC Flow Logs](../solutions/aws-vpc-flow-logs.md) | [0.3.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionAWSVPC.md) |
| [AppGateSDP](asimnetworksessionappgatesdp.md) | AppGate SDP | [Syslog](../solutions/syslog.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionAppGateSDP.md) |
| [AzureFirewall](asimnetworksessionazurefirewall.md) | Azure Firewall | [Azure Firewall](../solutions/azure-firewall.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionAzureFirewall.md) |
| [AzureNSG](asimnetworksessionazurensg.md) | Azure NSG flows |  | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionAzureNSG.md) |
| [BarracudaCEF](asimnetworksessionbarracudacef.md) | Barracuda WAF | [Barracuda WAF (legacy connector)](../solutions/barracuda-waf.md)<br>[Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionBarracudaCEF.md) |
| [BarracudaWAF](asimnetworksessionbarracudawaf.md) | Barracuda WAF |  | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionBarracudaWAF.md) |
| [CheckPointFirewall](asimnetworksessioncheckpointfirewall.md) | CheckPointFirewall | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [1.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCheckPointFirewall.md) |
| [CheckPointSmartDefense](asimnetworksessioncheckpointsmartdefense.md) | CheckPointSmartDefense | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCheckPointSmartDefense.md) |
| [CiscoASA](asimnetworksessionciscoasa.md) | CiscoASA | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [1.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCiscoASA.md) |
| [CiscoFTD](asimnetworksessionciscoftd.md) | Cisco FTD | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCiscoFTD.md) |
| [CiscoFirepower](asimnetworksessionciscofirepower.md) | Cisco Firepower | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCiscoFirepower.md) |
| [CiscoISE](asimnetworksessionciscoise.md) | Cisco ISE | [Syslog](../solutions/syslog.md) | [1.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCiscoISE.md) |
| [CiscoMeraki](asimnetworksessionciscomeraki.md) | Cisco Meraki | [CustomLogsAma](../solutions/customlogsama.md) | [1.3.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCiscoMeraki.md) |
| [CiscoMerakiSyslog](asimnetworksessionciscomerakisyslog.md) | Cisco Meraki | [Syslog](../solutions/syslog.md) | [1.3.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCiscoMerakiSyslog.md) |
| [CorelightZeek](asimnetworksessioncorelightzeek.md) | Corelight Zeek |  | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCorelightZeek.md) |
| [CrowdStrikeFalconDataReplicator](asimnetworksessioncrowdstrikefalcondatareplicator.md) | CrowdStrike Falcon Data Replicator | [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCrowdStrikeFalconDataReplicator.md) |
| [CrowdStrikeFalconHost](asimnetworksessioncrowdstrikefalconhost.md) | CrowdStrike Falcon Endpoint Protection | [Common Event Format](../solutions/common-event-format.md)<br>[CrowdStrike Falcon Endpoint Protection (legacy connector)](../solutions/crowdstrike-falcon-endpoint-protection.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionCrowdStrikeFalconHost.md) |
| [ForcePointFirewall](asimnetworksessionforcepointfirewall.md) | ForcePointFirewall | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionForcePointFirewall.md) |
| [FortinetFortiGate](asimnetworksessionfortinetfortigate.md) | Fortinet FortiGate | [Common Event Format](../solutions/common-event-format.md)<br>[Fortinet FortiGate Next-Generation Firewall connector for Microsoft Sentinel (legacy connector)](../solutions/fortinet-fortigate-next-generation-firewall-connector-for-microsoft-sentinel.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.6.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionFortinetFortiGate.md) |
| [GigamonVSeries](asimnetworksessiongigamonvseries.md) | Gigamon V-Series Application Metadata Intelligence | [Gigamon Connector](../solutions/gigamon-connector.md) | [1.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionGigamonVSeries.md) |
| [IllumioSaaSCore](asimnetworksessionillumiosaascore.md) | Illumio SaaS Core | [IllumioSaaS](../solutions/illumiosaas.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionIllumioSaaSCore.md) |
| [LinuxSysmon](asimnetworksessionlinuxsysmon.md) | Sysmon for Linux | [Syslog](../solutions/syslog.md) | [0.3.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionLinuxSysmon.md) |
| [MD4IoTAgent](asimnetworksessionmd4iotagent.md) | Microsoft Defender for IoT |  | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionMD4IoTAgent.md) |
| [MD4IoTSensor](asimnetworksessionmd4iotsensor.md) | Microsoft Defender for IoT |  | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionMD4IoTSensor.md) |
| [Microsoft365Defender](asimnetworksessionmicrosoft365defender.md) | M365 Defender for Endpoint |  | [0.4.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionMicrosoft365Defender.md) |
| [MicrosoftSecurityEventFirewall](asimnetworksessionmicrosoftsecurityeventfirewall.md) | Windows Firewall | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md)<br>[Windows Security Events](../solutions/windows-security-events.md) | [0.5.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionMicrosoftSecurityEventFirewall.md) |
| [MicrosoftSysmon](asimnetworksessionmicrosoftsysmon.md) | Windows Sysmon |  | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionMicrosoftSysmon.md) |
| [MicrosoftSysmonWindowsEvent](asimnetworksessionmicrosoftsysmonwindowsevent.md) | Windows Sysmon | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionMicrosoftSysmonWindowsEvent.md) |
| [MicrosoftWindowsEventFirewall](asimnetworksessionmicrosoftwindowseventfirewall.md) | Windows Firewall | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.5.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionMicrosoftWindowsEventFirewall.md) |
| [NTANetAnalytics](asimnetworksessionntanetanalytics.md) | Azure NTANetAnalytics |  | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionNTANetAnalytics.md) |
| [Native](asimnetworksessionnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.3.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionNative.md) |
| [PaloAltoCEF](asimnetworksessionpaloaltocef.md) | Palo Alto PanOS | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.7.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionPaloAltoCEF.md) |
| [PaloAltoCortexDataLake](asimnetworksessionpaloaltocortexdatalake.md) | Palo Alto Cortex Data Lake | [Common Event Format](../solutions/common-event-format.md)<br>[PaloAltoCDL (legacy connector)](../solutions/paloaltocdl.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionPaloAltoCortexDataLake.md) |
| [SentinelOne](asimnetworksessionsentinelone.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionSentinelOne.md) |
| [SonicWallFirewall](asimnetworksessionsonicwallfirewall.md) | SonicWall | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionSonicWallFirewall.md) |
| [VMConnection](asimnetworksessionvmconnection.md) | VMConnection |  | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionVMConnection.md) |
| [VMwareCarbonBlackCloud](asimnetworksessionvmwarecarbonblackcloud.md) | VMware Carbon Black Cloud | [VMware Carbon Black Cloud (legacy connector)](../solutions/vmware-carbon-black-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionVMwareCarbonBlackCloud.md) |
| [VectraAI](asimnetworksessionvectraai.md) | Vectra AI Streams | [CustomLogsAma](../solutions/customlogsama.md)<br>[Vectra AI Stream](../solutions/vectra-ai-stream.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionVectraAI.md) |
| [WatchGuardFirewareOS](asimnetworksessionwatchguardfirewareos.md) | WatchGuard Fireware OS | [Syslog](../solutions/syslog.md) | [0.1.4](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionWatchGuardFirewareOS.md) |
| [ZscalerZIA](asimnetworksessionzscalerzia.md) | Zscaler ZIA Firewall | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md)<br>[Zscaler Internet Access](../solutions/zscaler-internet-access.md) | [0.4.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionZscalerZIA.md) |
| [ZscalerZPA](asimnetworksessionzscalerzpa.md) | Zscaler Private Access (ZPA) | [CustomLogsAma](../solutions/customlogsama.md)<br>[Zscaler Private Access (ZPA) (legacy connector)](../solutions/zscaler-private-access-zpa.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimNetworkSession/CHANGELOG/ASimNetworkSessionZscalerZPA.md) |

## ProcessEvent

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimProcessEvent](asimprocessevent.md) | `_ASim_ProcessEvent` | [0.1.6](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEvent.md) |
| [ASimProcessEventCreate](asimprocesseventcreate.md) | `_ASim_ProcessEvent_Create` | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventCreate.md) |
| [ASimProcessEventTerminate](asimprocesseventterminate.md) | `_ASim_ProcessEvent_Terminate` | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventTerminate.md) |

### Supported Products

[CrowdStrike Falcon Endpoint Protection](asim-products-index.md#crowdstrike-falcon-endpoint-protection), [Microsoft 365 Defender for endpoint](asim-products-index.md#microsoft-365-defender-for-endpoint), [Microsoft Defender for IoT](asim-products-index.md#microsoft-defender-for-iot), [Microsoft Windows Events Sysmon](asim-products-index.md#microsoft-windows-events-sysmon), [Native](asim-products-index.md#native), [Security Events](asim-products-index.md#security-events), [SentinelOne](asim-products-index.md#sentinelone), [Sysmon](asim-products-index.md#sysmon), [Sysmon for Linux](asim-products-index.md#sysmon-for-linux), [Trend Micro Vision One](asim-products-index.md#trend-micro-vision-one), [VMware Carbon Black Cloud](asim-products-index.md#vmware-carbon-black-cloud)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [ProcessCreateLinuxSysmon](asimprocesscreatelinuxsysmon.md) | Sysmon for Linux | [Syslog](../solutions/syslog.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessCreateLinuxSysmon.md) |
| [ProcessCreateMicrosoftSecurityEvents](asimprocesscreatemicrosoftsecurityevents.md) | Security Events | [Windows Security Events](../solutions/windows-security-events.md) | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessCreateMicrosoftSecurityEvents.md) |
| [ProcessCreateMicrosoftWindowsEvents](asimprocesscreatemicrosoftwindowsevents.md) | Security Events | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.3.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessCreateMicrosoftWindowsEvents.md) |
| [ProcessCreateSentinelOne](asimprocesscreatesentinelone.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessCreateSentinelOne.md) |
| [ProcessCreateTrendMicroVisionOne](asimprocesscreatetrendmicrovisionone.md) | Trend Micro Vision One | [Trend Micro Vision One](../solutions/trend-micro-vision-one.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessCreateTrendMicroVisionOne.md) |
| [ProcessCreateVMwareCarbonBlackCloud](asimprocesscreatevmwarecarbonblackcloud.md) | VMware Carbon Black Cloud | [VMware Carbon Black Cloud (legacy connector)](../solutions/vmware-carbon-black-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessCreateVMwareCarbonBlackCloud.md) |
| [CreateMicrosoftSysmon](asimprocesseventcreatemicrosoftsysmon.md) | Sysmon |  | [0.4.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventCreateMicrosoftSysmon.md) |
| [CreateMicrosoftSysmonWindowsEvent](asimprocesseventcreatemicrosoftsysmonwindowsevent.md) | Sysmon | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.4.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventCreateMicrosoftSysmonWindowsEvent.md) |
| [CrowdStrikeFalconEndpointProtection](asimprocesseventcrowdstrikefalconendpointprotection.md) | CrowdStrike Falcon Endpoint Protection | [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventCrowdStrikeFalconEndpointProtection.md) |
| [MD4IoT](asimprocesseventmd4iot.md) | Microsoft Defender for IoT |  | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventMD4IoT.md) |
| [Microsoft365D](asimprocesseventmicrosoft365d.md) | Microsoft 365 Defender for endpoint |  | [0.3.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventMicrosoft365D.md) |
| [Native](asimprocesseventnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventNative.md) |
| [TerminateMicrosoftSysmon](asimprocesseventterminatemicrosoftsysmon.md) | Microsoft Windows Events Sysmon |  | [0.3.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventTerminateMicrosoftSysmon.md) |
| [TerminateMicrosoftSysmonWindowsEvent](asimprocesseventterminatemicrosoftsysmonwindowsevent.md) | Microsoft Windows Events Sysmon | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.4.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessEventTerminateMicrosoftSysmonWindowsEvent.md) |
| [ProcessTerminateLinuxSysmon](asimprocessterminatelinuxsysmon.md) | Sysmon for Linux | [Syslog](../solutions/syslog.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessTerminateLinuxSysmon.md) |
| [ProcessTerminateMicrosoftSecurityEvents](asimprocessterminatemicrosoftsecurityevents.md) | Security Events | [Windows Security Events](../solutions/windows-security-events.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessTerminateMicrosoftSecurityEvents.md) |
| [ProcessTerminateMicrosoftWindowsEvents](asimprocessterminatemicrosoftwindowsevents.md) | Security Events | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessTerminateMicrosoftWindowsEvents.md) |
| [ProcessTerminateVMwareCarbonBlackCloud](asimprocessterminatevmwarecarbonblackcloud.md) | VMware Carbon Black Cloud | [VMware Carbon Black Cloud (legacy connector)](../solutions/vmware-carbon-black-cloud.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimProcessEvent/CHANGELOG/ASimProcessTerminateVMwareCarbonBlackCloud.md) |

## RegistryEvent

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimRegistry](asimregistry.md) | `_ASim_RegistryEvent` | [0.1.6](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistry.md) |

### Supported Products

[CrowdStrike Falcon Data Replicator](asim-products-index.md#crowdstrike-falcon-data-replicator), [Microsoft 365 Defender for Endpoint](asim-products-index.md#microsoft-365-defender-for-endpoint), [Microsoft Sysmon](asim-products-index.md#microsoft-sysmon), [Native](asim-products-index.md#native), [Security Events](asim-products-index.md#security-events), [SentinelOne](asim-products-index.md#sentinelone), [Trend Micro Vision One](asim-products-index.md#trend-micro-vision-one), [VMware Carbon Black Cloud](asim-products-index.md#vmware-carbon-black-cloud)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [CrowdStrikeFalconDataReplicator](asimregistryeventcrowdstrikefalcondatareplicator.md) | CrowdStrike Falcon Data Replicator | [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventCrowdStrikeFalconDataReplicator.md) |
| [Microsoft365D](asimregistryeventmicrosoft365d.md) | Microsoft 365 Defender for Endpoint | [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md) | [0.1.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventMicrosoft365D.md) |
| [MicrosoftSecurityEvent](asimregistryeventmicrosoftsecurityevent.md) | Security Events | [Windows Security Events](../solutions/windows-security-events.md) | [0.3.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventMicrosoftSecurityEvent.md) |
| [MicrosoftSysmon](asimregistryeventmicrosoftsysmon.md) | Microsoft Sysmon |  | [0.3.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventMicrosoftSysmon.md) |
| [MicrosoftSysmonWindowsEvent](asimregistryeventmicrosoftsysmonwindowsevent.md) | Microsoft Sysmon | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.3.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventMicrosoftSysmonWindowsEvent.md) |
| [MicrosoftWindowsEvent](asimregistryeventmicrosoftwindowsevent.md) | Security Events | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventMicrosoftWindowsEvent.md) |
| [Native](asimregistryeventnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventNative.md) |
| [SentinelOne](asimregistryeventsentinelone.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventSentinelOne.md) |
| [TrendMicroVisionOne](asimregistryeventtrendmicrovisionone.md) | Trend Micro Vision One | [Trend Micro Vision One](../solutions/trend-micro-vision-one.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventTrendMicroVisionOne.md) |
| [VMwareCarbonBlackCloud](asimregistryeventvmwarecarbonblackcloud.md) | VMware Carbon Black Cloud | [VMware Carbon Black Cloud (legacy connector)](../solutions/vmware-carbon-black-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimRegistryEvent/CHANGELOG/ASimRegistryEventVMwareCarbonBlackCloud.md) |

## UserManagement

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimUserManagement](asimusermanagement.md) | `_ASim_UserManagement` | [0.1.7](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagement.md) |

### Supported Products

[Alibaba Cloud ActionTrail](asim-products-index.md#alibaba-cloud-actiontrail), [AWS Cloud Trail](asim-products-index.md#aws-cloud-trail), [Cisco ISE](asim-products-index.md#cisco-ise), [CrowdStrike Falcon Data Replicator](asim-products-index.md#crowdstrike-falcon-data-replicator), [Microsoft](asim-products-index.md#microsoft), [Microsoft Security Event](asim-products-index.md#microsoft-security-event), [Microsoft Windows Event](asim-products-index.md#microsoft-windows-event), [Native](asim-products-index.md#native), [Salesforce Real-Time Event Monitoring](asim-products-index.md#salesforce-real-time-event-monitoring), [SentinelOne](asim-products-index.md#sentinelone)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [AWSCloudTrail](asimusermanagementawscloudtrail.md) | AWS Cloud Trail | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementAWSCloudTrail.md) |
| [AlibabaCloudActionTrail](asimusermanagementalibabacloudactiontrail.md) | Alibaba Cloud ActionTrail | [Alibaba Cloud ActionTrail](../solutions/alibaba-cloud-actiontrail.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementAlibabaCloudActionTrail.md) |
| [CiscoISE](asimusermanagementciscoise.md) | Cisco ISE | [Syslog](../solutions/syslog.md) | [0.1.3](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementCiscoISE.md) |
| [CrowdStrikeFalconDataReplicator](asimusermanagementcrowdstrikefalcondatareplicator.md) | CrowdStrike Falcon Data Replicator | [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementCrowdStrikeFalconDataReplicator.md) |
| [LinuxAuthpriv](asimusermanagementlinuxauthpriv.md) | Microsoft | [Syslog](../solutions/syslog.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementLinuxAuthpriv.md) |
| [MicrosoftSecurityEvent](asimusermanagementmicrosoftsecurityevent.md) | Microsoft Security Event | [Windows Security Events](../solutions/windows-security-events.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementMicrosoftSecurityEvent.md) |
| [MicrosoftWindowsEvent](asimusermanagementmicrosoftwindowsevent.md) | Microsoft Windows Event | [Windows Forwarded Events](../solutions/windows-forwarded-events.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementMicrosoftWindowsEvent.md) |
| [Native](asimusermanagementnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementNative.md) |
| [SalesforceRealTimeEventMonitoring](asimusermanagementsalesforcerealtimeeventmonitoring.md) | Salesforce Real-Time Event Monitoring | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementSalesforceRealTimeEventMonitoring.md) |
| [SentinelOne](asimusermanagementsentinelone.md) | SentinelOne | [SentinelOne (legacy connector)](../solutions/sentinelone.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimUserManagement/CHANGELOG/ASimUserManagementSentinelOne.md) |

## WebSession

### Union Parsers

These are the main entry points that combine all source parsers:

| Parser | Built-in Name | Version |
|:-------|:--------------|:--------|
| [ASimWebSession](asimwebsession.md) | `_ASim_WebSession` | [0.5.10](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSession.md) |

### Supported Products

[Apache HTTP Server](asim-products-index.md#apache-http-server), [AWS WAF](asim-products-index.md#aws-waf), [Azure Firewall](asim-products-index.md#azure-firewall), [Barracuda WAF](asim-products-index.md#barracuda-waf), [Cisco Firepower](asim-products-index.md#cisco-firepower), [Cisco Meraki](asim-products-index.md#cisco-meraki), [Cisco Umbrella](asim-products-index.md#cisco-umbrella), [Citrix NetScaler](asim-products-index.md#citrix-netscaler), [Cloudflare One](asim-products-index.md#cloudflare-one), [F5 BIG-IP Application Security Manager (ASM)](asim-products-index.md#f5-big-ip-application-security-manager-asm), [Fortinet FortiGate](asim-products-index.md#fortinet-fortigate), [Internet Information Services (IIS)](asim-products-index.md#internet-information-services-iis), [Native](asim-products-index.md#native), [Palo Alto Cortex Data Lake](asim-products-index.md#palo-alto-cortex-data-lake), [Palo Alto Networks](asim-products-index.md#palo-alto-networks), [Salesforce Real-Time Event Monitoring](asim-products-index.md#salesforce-real-time-event-monitoring), [Salesforce Service Cloud](asim-products-index.md#salesforce-service-cloud), [SonicWall](asim-products-index.md#sonicwall), [Squid Proxy](asim-products-index.md#squid-proxy), [Vectra AI Streams](asim-products-index.md#vectra-ai-streams), [Zscaler ZIA](asim-products-index.md#zscaler-zia)

### Source Parsers

| Parser | Product | Solution | Version |
|:-------|:--------|:---------|:--------|
| [AWSWAF](asimwebsessionawswaf.md) | AWS WAF | [Amazon Web Services](../solutions/amazon-web-services.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionAWSWAF.md) |
| [ApacheHTTPServer](asimwebsessionapachehttpserver.md) | Apache HTTP Server | [ApacheHTTPServer (legacy connector)](../solutions/apachehttpserver.md)<br>[CustomLogsAma](../solutions/customlogsama.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionApacheHTTPServer.md) |
| [AzureFirewall](asimwebsessionazurefirewall.md) | Azure Firewall |  | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionAzureFirewall.md) |
| [BarracudaCEF](asimwebsessionbarracudacef.md) | Barracuda WAF | [Barracuda WAF (legacy connector)](../solutions/barracuda-waf.md)<br>[Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.2.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionBarracudaCEF.md) |
| [BarracudaWAF](asimwebsessionbarracudawaf.md) | Barracuda WAF |  | [0.2.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionBarracudaWAF.md) |
| [CiscoFirepower](asimwebsessionciscofirepower.md) | Cisco Firepower | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionCiscoFirepower.md) |
| [CiscoMeraki](asimwebsessionciscomeraki.md) | Cisco Meraki | [Cisco SD-WAN](../solutions/cisco-sd-wan.md)<br>[Cisco UCS (legacy connector)](../solutions/cisco-ucs.md)<br>[Citrix ADC (legacy connector)](../solutions/citrix-adc.md)<br>[CustomLogsAma](../solutions/customlogsama.md)<br>[Digital Guardian Data Loss Prevention (legacy connector)](../solutions/digital-guardian-data-loss-prevention.md)<br>[Forescout (Legacy)](../solutions/forescout-legacy.md)<br>[RSA SecurID (legacy connector)](../solutions/rsa-securid.md)<br>[Watchguard Firebox (legacy connector)](../solutions/watchguard-firebox.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionCiscoMeraki.md) |
| [CiscoUmbrella](asimwebsessionciscoumbrella.md) | Cisco Umbrella | [CiscoUmbrella](../solutions/ciscoumbrella.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionCiscoUmbrella.md) |
| [CitrixNetScaler](asimwebsessioncitrixnetscaler.md) | Citrix NetScaler | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionCitrixNetScaler.md) |
| [CloudflareOne](asimwebsessioncloudflareone.md) | Cloudflare One | [Cloudflare](../solutions/cloudflare.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionCloudflareOne.md) |
| [F5ASM](asimwebsessionf5asm.md) | F5 BIG-IP Application Security Manager (ASM) | [Common Event Format](../solutions/common-event-format.md)<br>[F5 Networks (legacy connector)](../solutions/f5-networks.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionF5ASM.md) |
| [FortinetFortiGate](asimwebsessionfortinetfortigate.md) | Fortinet FortiGate | [Common Event Format](../solutions/common-event-format.md)<br>[Fortinet FortiGate Next-Generation Firewall connector for Microsoft Sentinel (legacy connector)](../solutions/fortinet-fortigate-next-generation-firewall-connector-for-microsoft-sentinel.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.5.2](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionFortinetFortiGate.md) |
| [IIS](asimwebsessioniis.md) | Internet Information Services (IIS) | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionIIS.md) |
| [Native](asimwebsessionnative.md) | Native | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionNative.md) |
| [PaloAltoCEF](asimwebsessionpaloaltocef.md) | Palo Alto Networks | [Common Event Format](../solutions/common-event-format.md)<br>[PaloAlto-PAN-OS (legacy connector)](../solutions/paloalto-pan-os.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionPaloAltoCEF.md) |
| [PaloAltoCortexDataLake](asimwebsessionpaloaltocortexdatalake.md) | Palo Alto Cortex Data Lake | [Common Event Format](../solutions/common-event-format.md)<br>[PaloAltoCDL (legacy connector)](../solutions/paloaltocdl.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionPaloAltoCortexDataLake.md) |
| [SalesforceRealTimeEventMonitoring](asimwebsessionsalesforcerealtimeeventmonitoring.md) | Salesforce Real-Time Event Monitoring | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionSalesforceRealTimeEventMonitoring.md) |
| [SalesforceServiceCloud](asimwebsessionsalesforceservicecloud.md) | Salesforce Service Cloud | [Salesforce Service Cloud (legacy connector)](../solutions/salesforce-service-cloud.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionSalesforceServiceCloud.md) |
| [SonicWallFirewall](asimwebsessionsonicwallfirewall.md) | SonicWall | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.1.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionSonicWallFirewall.md) |
| [SquidProxy](asimwebsessionsquidproxy.md) | Squid Proxy | [CustomLogsAma](../solutions/customlogsama.md) | [0.4.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionSquidProxy.md) |
| [VectraAI](asimwebsessionvectraai.md) | Vectra AI Streams | [CustomLogsAma](../solutions/customlogsama.md)<br>[Vectra AI Stream](../solutions/vectra-ai-stream.md) | [0.2.0](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionVectraAI.md) |
| [ZscalerZIA](asimwebsessionzscalerzia.md) | Zscaler ZIA | [Common Event Format](../solutions/common-event-format.md)<br>[VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) | [0.4.1](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimWebSession/CHANGELOG/ASimWebSessionZscalerZIA.md) |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

