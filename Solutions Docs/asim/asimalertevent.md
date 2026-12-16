# <img src="../images/asim-badge.png" alt="ASIM" style="height:32px;width:auto;vertical-align:middle"> Alert Event ASIM parser

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

---

## Parser Information

| Property | Value |
|:---------|:------|
| **Parser Name** | `ASimAlertEvent` (parameter-less) · `imAlertEvent` (filtering) |
| **Built-in Parser** | `_ASim_AlertEvent` (parameter-less) · `_Im_AlertEvent` (filtering) |
| **Schema** | AlertEvent |
| **Schema Version** | 1.0.0 |
| **Parser Type** | 📦 Union (schema-level) |
| **Parser Version** | 0.2.5 ([version history](https://github.com/Azure/Azure-Sentinel/tree/master/Parsers/ASimAlertEvent/CHANGELOG/ASimAlertEvent.md)) |
| **Last Updated** | Dec 03, 2026 |
| **Source File** | [Parsers\ASimAlertEvent\Parsers\ASimAlertEvent.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Parsers/ASimAlertEvent/Parsers/ASimAlertEvent.yaml) |

## Description

This ASIM parser supports normalizing Alert logs from all supported sources to the ASIM Alert normalized schema.

## Products

This union parser includes parsers for the following products:

| Product | Source Parser | Solutions |
|:--------|:--------------|:----------|
| AWS GuardDuty | [_ASim_AlertEvent_AWSGuardDuty](asimalerteventawsguardduty.md) |  |
| Bitdefender | [_ASim_AlertEvent_BitdefenderGravityZone](asimalerteventbitdefendergravityzone.md) | [GravityZone](../solutions/gravityzone.md) |
| Cisco Secure Endpoint | [_ASim_AlertEvent_CiscoSecureEndpoint](asimalerteventciscosecureendpoint.md) | [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md) |
| CrowdStrike Falcon | [_ASim_AlertEvent_CrowdStrikeFalcon](asimalerteventcrowdstrikefalcon.md) |  |
| Google Cloud Security Command Center | [_ASim_AlertEvent_GoogleCloudSCC](asimalerteventgooglecloudscc.md) | [Google Cloud Platform Security Command Center](../solutions/google-cloud-platform-security-command-center.md) |
| Google SecOps | [_ASim_AlertEvent_GoogleSecOps](asimalerteventgooglesecops.md) | [GoogleSecOps](../solutions/googlesecops.md) |
| Google Threat Intelligence | [_ASim_AlertEvent_GoogleThreatIntelligence](asimalerteventgooglethreatintelligence.md) | [Google Threat Intelligence](../solutions/google-threat-intelligence.md) |
| Microsoft Defender XDR | [_ASim_AlertEvent_MicrosoftDefenderXDR](asimalerteventmicrosoftdefenderxdr.md) |  |
| Native | [_ASim_AlertEvent_Native](asimalerteventnative.md) | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) |
| Netskope Security Cloud | [_ASim_AlertEvent_NetskopeSecurityCloud](asimalerteventnetskopesecuritycloud.md) | [Netskopev2](../solutions/netskopev2.md) |
| Palo Alto XDR | [_ASim_AlertEvent_PaloAltoXDR](asimalerteventpaloaltoxdr.md) | [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md) |
| Salesforce Real-Time Event Monitoring | [_ASim_AlertEvent_SalesforceRealTimeEventMonitoring](asimalerteventsalesforcerealtimeeventmonitoring.md) | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) |
| SentinelOne | [_ASim_AlertEvent_SentinelOneSingularity](asimalerteventsentinelonesingularity.md) | [SentinelOne (legacy connector)](../solutions/sentinelone.md) |
| SentinelOne | [_ASim_AlertEvent_SentinelOneSingularityAlerts](asimalerteventsentinelonesingularityalerts.md) | [SentinelOne (legacy connector)](../solutions/sentinelone.md) |
| Wiz Cloud | [_ASim_AlertEvent_WizCloud](asimalerteventwizcloud.md) | [Wiz](../solutions/wiz.md) |
| Wiz Defend | [_ASim_AlertEvent_WizDefend](asimalerteventwizdefend.md) | [Wiz](../solutions/wiz.md) |

## Parameters

| Name | Type | Default |
|:-----|:-----|:--------|
| `pack` | bool | False |

## References

- [ASIM Alert Schema](https://aka.ms/ASimAlertEventDoc)
- [ASIM](https://aka.ms/AboutASIM)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · **ASIM Parsers** · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to ASIM Index](asim-index.md)

