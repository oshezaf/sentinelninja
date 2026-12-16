# ObsidianThreat_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)

## Schema (97 columns)

**Source:** [Data Collection Rule definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Obsidian%20Datasharing/Data%20Connectors/ObsidianDatasharing_CCP/ObsidianDatasharing_DCR.json)

| Column Name | Type |
|:------------|:-----|
| AdditionalFields | dynamic |
| AlertDescription | string |
| AlertId | string |
| AlertName | dynamic |
| AlertOriginalStatus | dynamic |
| AlertStatus | dynamic |
| AlertVerdict | dynamic |
| AttackRemediationSteps | dynamic |
| AttackTactics | dynamic |
| AttackTechniques | dynamic |
| DetectionMethod | dynamic |
| Dvc | string |
| DvcAction | dynamic |
| DvcDescription | dynamic |
| DvcDomain | dynamic |
| DvcDomainType | dynamic |
| DvcFqdn | dynamic |
| DvcHostname | dynamic |
| DvcId | dynamic |
| DvcIdType | dynamic |
| DvcInterface | dynamic |
| DvcIpAddr | dynamic |
| DvcMacAddr | dynamic |
| DvcOriginalAction | dynamic |
| DvcOs | dynamic |
| DvcOsVersion | dynamic |
| DvcScope | dynamic |
| DvcScopeId | dynamic |
| DvcZone | dynamic |
| EmailMessageId | dynamic |
| EmailSubject | dynamic |
| EventCount | int |
| EventEndTime | datetime |
| EventMessage | string |
| EventOriginalResultDetails | dynamic |
| EventOriginalSeverity | dynamic |
| EventOriginalSubType | dynamic |
| EventOriginalType | dynamic |
| EventOriginalUid | dynamic |
| EventOwner | dynamic |
| EventProduct | string |
| EventProductVersion | dynamic |
| EventReportUrl | dynamic |
| EventResult | string |
| EventResultDetails | dynamic |
| EventSchema | string |
| EventSchemaVersion | string |
| EventSeverity | string |
| EventStartTime | datetime |
| EventSubType | dynamic |
| EventType | string |
| EventUid | string |
| EventVendor | string |
| FileMD5 | dynamic |
| FileName | dynamic |
| FilePath | dynamic |
| FileSHA1 | dynamic |
| FileSHA256 | dynamic |
| FileSize | dynamic |
| Hostname | dynamic |
| IndicatorAssociation | dynamic |
| IndicatorType | dynamic |
| IpAddr | dynamic |
| OriginalUserType | dynamic |
| ProcessCommandLine | dynamic |
| ProcessFileCompany | dynamic |
| ProcessId | dynamic |
| ProcessName | dynamic |
| RegistryData | dynamic |
| RegistryKey | dynamic |
| RegistryValue | dynamic |
| RegistryValueType | dynamic |
| Rule | string |
| RuleDescription | dynamic |
| RuleName | dynamic |
| RuleNumber | dynamic |
| ThreatCategory | dynamic |
| ThreatConfidence | dynamic |
| ThreatFirstReportedTime | dynamic |
| ThreatId | string |
| ThreatIsActive | dynamic |
| ThreatLastReportedTime | dynamic |
| ThreatName | string |
| ThreatOriginalCategory | dynamic |
| ThreatOriginalConfidence | dynamic |
| ThreatOriginalRiskLevel | dynamic |
| ThreatRiskLevel | dynamic |
| TimeGenerated | datetime |
| Url | dynamic |
| UserId | dynamic |
| UserIdType | string |
| Username | dynamic |
| UsernameType | string |
| UserScope | dynamic |
| UserScopeId | dynamic |
| UserSessionId | dynamic |
| UserType | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Obsidian Datasharing](../solutions/obsidian-datasharing.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Obsidian Datasharing Connector](../connectors/obsidiandatasharing.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

