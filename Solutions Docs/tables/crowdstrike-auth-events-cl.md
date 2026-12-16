# CrowdStrike_Auth_Events_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Category** | Crowdstrike |
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Parsers](#parsers-using-this-table)

## Schema (62 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection%5CData%20Connectors%5CCrowdStrikeS3FDR_ccp/CrowdStrike_Auth_Events_CL.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AdditionalFields | dynamic |  |
| aid | string |  |
| aip | string |  |
| AuthenticationId | string |  |
| AuthenticationIdMac | string |  |
| AuthenticationPackage | string |  |
| AuthenticationUuid | string |  |
| AuthenticationUuidAsString | string |  |
| BoundingLimitCount | long |  |
| BoundingLimitDuration | string |  |
| cid | string |  |
| ClientComputerName | string |  |
| ConfigBuild | string |  |
| ConfigStateHash | string |  |
| ConfigStateHashA1 | string |  |
| ContextProcessId | string |  |
| ContextThreadId | string |  |
| ContextTimeStamp | real |  |
| CrowdStrikeId | string |  |
| EffectiveTransmissionClass | string |  |
| EnabledPrivilegesBitmask | string |  |
| Entitlements | string |  |
| EtwRawProcessId | string |  |
| EtwRawThreadId | long |  |
| event_platform | string |  |
| event_simpleName | string |  |
| EventOrigin | string |  |
| LinkedAuthenticationId | string |  |
| LocalSession | string |  |
| LoginSessionId | string |  |
| LogoffTime | real |  |
| LogonDomain | string |  |
| LogonId | string |  |
| LogonServer | string |  |
| LogonTime | real |  |
| LogonType | string |  |
| name | string |  |
| OciContainerId | string |  |
| PasswordLastSet | string |  |
| PrivilegesBitmask | string |  |
| RawProcessId | string |  |
| RemoteAccount | string |  |
| RemoteAddressIP4 | string |  |
| RemoteAddressIP6 | string |  |
| ResendToCloud | string |  |
| SessionId | string |  |
| Status | string |  |
| SubStatus | string |  |
| TargetProcessId | string |  |
| TimeGenerated | datetime | The timestamp (UTC) reflecting the time in which the event was generated. |
| timestamp | long |  |
| TreeId | string |  |
| UID | string |  |
| UserCanonical | string |  |
| UserFlags | string |  |
| UserGroupsBitmask | string |  |
| UserIsAdmin | string |  |
| UserLogoffType | string |  |
| UserLogonFlags | string |  |
| UserName | string |  |
| UserPrincipal | string |  |
| UserSid | string |  |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [CrowdStrike Falcon Data Replicator (User Managed AWS-S3) (via Codeless Connector Framework)](../connectors/crowdstrikefalcons3ccpdefinition.md) |  |

---

## Parsers Using This Table (1)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAuthenticationCrowdStrikeFalconDataReplicator](../asim/asimauthenticationcrowdstrikefalcondatareplicator.md) | Authentication | CrowdStrike Falcon Data Replicator |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

