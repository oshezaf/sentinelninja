# PaloAltoCortexXDR_Alerts_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Parsers](#parsers-using-this-table)

## Schema (112 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Palo%20Alto%20Cortex%20XDR%5CData%20Connectors%5CCortexXDR_ccp/table_alerts.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| Action | string | Action |
| ActionCountry | string | Action country |
| ActionExternalHostname | string | Action external hostname |
| ActionFileMacroSha256 | string | Action file macro sha256 |
| ActionFileMd5 | string | Action file md5 |
| ActionFileName | string | Action file name |
| ActionFilePath | string | Action file path |
| ActionFileSha256 | string | Action file sha256 |
| ActionLocalIp | string | Action local ip |
| ActionLocalIpV6 | string | Action local ip v6 |
| ActionLocalPort | int | Action local port |
| ActionPretty | string | Action pretty |
| ActionProcessCausalityId | string | Action process causality id |
| ActionProcessImageCommandLine | string | Action process image command line |
| ActionProcessImageName | string | Action process image name |
| ActionProcessImageSha256 | string | Action process image sha256 |
| ActionProcessInstanceId | string | Action process instance id |
| ActionProcessSignatureStatus | string | Action process signature status |
| ActionProcessSignatureVendor | string | Action process signature vendor |
| ActionRegistryData | dynamic | Action registry data |
| ActionRegistryFullKey | string | Action registry full key |
| ActionRegistryKeyName | string | Action registry key name |
| ActionRegistryValueName | string | Action registry value name |
| ActionRemoteIp | string | Action remote ip |
| ActionRemoteIpV6 | string | Action remote ip v6 |
| ActionRemotePort | int | Action remote port |
| ActorCausalityId | string | Actor causality id |
| ActorProcessCausalityId | string | Actor process causality id |
| ActorProcessCommandLine | string | Actor process command line |
| ActorProcessImageMd5 | string | Actor process image md5 |
| ActorProcessImageName | string | Actor process image name |
| ActorProcessImagePath | string | Actor process image path |
| ActorProcessImageSha256 | string | Actor process image sha256 |
| ActorProcessInstanceId | string | Actor process instance id |
| ActorProcessOsPid | int | Actor process os pid |
| ActorProcessSignatureStatus | string | Actor process signature status |
| ActorProcessSignatureVendor | string | Actor process signature vendor |
| ActorThreadThreadId | string | Actor thread thread id |
| AgentDataCollectionStatus | bool | Agent data collection status |
| AgentFQDN | string | Agent fqdn |
| AgentOSType | string | Agent os type |
| AgentVersion | string | Agent version |
| AlertDomain | string | Alert domain |
| AlertId | string | Alert id |
| AttemptCounter | int | Attempt counter |
| BiocIndicator | string | Bioc indicator |
| Category | string | Category |
| CausalityActorCausalityId | string | Causality actor causality id |
| CausalityActorProcessCommandLine | string | Causality actor process command line |
| CausalityActorProcessImageMd5 | string | Causality actor process image md5 |
| CausalityActorProcessImageName | string | Causality actor process image name |
| CausalityActorProcessImagePath | string | Causality actor process image path |
| CausalityActorProcessImageSha256 | string | Causality actor process image sha256 |
| CausalityActorProcessSignatureStatus | string | Causality actor process signature status |
| CloudProvider | string | Cloud provider |
| ClusterName | string | Cluster name |
| ConnectorName | string | Connector name |
| ContainerId | string | Container id |
| ContainerName | string | Container name |
| Description | string | Description |
| DetectionTimestamp | datetime | Detection timestamp |
| DnsQueryName | string | Dns query name |
| DstActionExternalHostname | string | Dst action external hostname |
| DstActionExternalPort | int | Dst action external port |
| EndMatchAttempt | datetime | End match attempt |
| EndpointId | string | Endpoint id |
| EventId | string | Event id |
| EventTimestamp | datetime | Event timestamp |
| EventType | string | Event type |
| ExternalId | string | External id |
| FwEmailRecipient | string | Fw email recipient |
| FwEmailSender | string | Fw email sender |
| FwEmailSubject | string | Fw email subject |
| FwIsPhishing | bool | Fw is phishing |
| FwRule | string | Fw rule |
| FwRuleId | string | Fw rule id |
| FwUrlDomain | string | Fw url domain |
| HostIp | string | Host ip |
| HostName | string | Host name |
| IdentityType | string | Identity type |
| ImageId | string | Image id |
| ImageName | string | Image name |
| LocalInsert | datetime | Local insert |
| MacAddress | string | Mac address |
| MaliciousUrls | dynamic | Malicious urls |
| MatchingServiceRuleId | string | Matching service rule id |
| MatchingStatus | string | Matching status |
| MitreTacticIdAndName | dynamic | Mitre tactic id and name |
| MitreTechniqueIdAndName | dynamic | Mitre technique id and name |
| ModuleId | string | Module id |
| Name | string | Name |
| Namespace | string | Namespace |
| OperationName | string | Operation name |
| OsActorCausalityId | string | Os actor causality id |
| OsActorEffectiveUsername | string | Os actor effective username |
| OsActorProcessCausalityId | string | Os actor process causality id |
| OsActorProcessCommandLine | string | Os actor process command line |
| OsActorProcessImageName | string | Os actor process image name |
| OsActorProcessImagePath | string | Os actor process image path |
| OsActorProcessImageSha256 | string | Os actor process image sha256 |
| OsActorProcessOsPid | int | Os actor process os pid |
| OsActorProcessSignatureStatus | string | Os actor process signature status |
| OsActorProcessSignatureVendor | string | Os actor process signature vendor |
| OsActorThreadThreadId | string | Os actor thread thread id |
| ResourceType | string | Resource type |
| Severity | string | Severity |
| Source | string | Source |
| Starred | bool | Starred |
| TimeGenerated | datetime |  |
| UserAgent | string | User agent |
| UserName | string | User name |
| Whitelisted | bool | Whitelisted |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Palo Alto Cortex XDR (via Codeless Connector Framework)](../connectors/cortexxdrdataconnector.md) |  |

---

## Parsers Using This Table (1)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAlertEventPaloAltoXDR](../asim/asimalerteventpaloaltoxdr.md) | AlertEvent | Palo Alto XDR |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

