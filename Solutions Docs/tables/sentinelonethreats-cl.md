# SentinelOneThreats_CL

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
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (47 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SentinelOne%5CData%20Connectors%5CSentinelOneV2_ccf/table_SentinelOneThreats.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AccountId | string | The unique identifier for the account. |
| AccountName | string | The name of the account associated with the event. |
| AgentComputerName | string | The computer name of the agent. |
| AgentDetectionInfo | dynamic | The information of the agent in detection. |
| AgentDomain | string | The domain of the agent. |
| AgentId | string | The unique identifier for the agent. |
| AgentInfected | bool | Indicates whether the agent is infected. |
| AgentIp | string | The IP address of the agent. |
| AgentIsActive | bool | Indicates whether the agent is active. |
| AgentIsDecommissioned | bool | Indicates whether the agent is decommissioned. |
| AgentMachineType | string | The machine type of the agent. |
| AgentNetworkStatus | string | The network status of the agent. |
| AgentOsType | string | The operating system type of the agent. |
| AgentRealtimeInfo | dynamic | The information of the agent in realtime. |
| AgentVersion | string | The version of the agent. |
| AutomaticallyResolved | bool | Indicates whether the issue was automatically resolved. |
| CertId | string | The certificate ID. |
| Classification | string | The classification of the event. |
| ClassificationSource | string | The source of the classification. |
| CloudVerdict | string | The cloud verdict for the file. |
| CollectionId | string | The unique identifier for the collection. |
| CreatedAt | datetime | The timestamp (UTC) when the record was created. |
| Engines | string | Details of the engines used. |
| FileContentHash | string | The hash of the file content. |
| FileDisplayName | string | The display name of the file. |
| FileExtensionType | string | The type of file extension. |
| FilePath | string | The path of the file. |
| FileSha256 | string | The SHA-256 hash of the file. |
| FileVerificationType | string | The type of file verification. |
| Id | string | The unique identifier for the record. |
| Indicators | string | Details of the indicators. |
| InitiatedBy | string | Indicates by whom or what the action was initiated. |
| InitiatedByDescription | string | Description of the initiated by field. |
| InitiatingUserId | string | The unique identifier for the initiating user. |
| IsCertValid | bool | Indicates whether the certificate is valid. |
| MitigationMode | string | The mode of mitigation applied. |
| MitigationReport | string | Report of the actions taken by the Agent. |
| MitigationStatus | string | The status of mitigation. |
| ProcessArguments | string | The unique identifier for the malicious group. |
| SiteId | string | The unique identifier for the site. |
| SiteName | string | The name of the site. |
| ThreatInfo | dynamic | The information about the threat. |
| ThreatName | string | Details about the threat name. |
| TimeGenerated | datetime | The timestamp (in UTC) when the log entry was generated. |
| UpdatedAt | datetime | The timestamp (UTC) when the record was last updated. |
| Username | string | The username associated with the event. |
| WhiteningOptions | string | Details of the whitening options. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [SentinelOne](../solutions/sentinelone.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] SentinelOne (using Azure Function)](../connectors/sentinelone.md) |  |

---

## Content Items Using This Table (34)

### Analytic Rules (11)

**In solution [SentinelOne](../solutions/sentinelone.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Sentinel One - Admin login from new location](../content/sentinelone-sentinel-one-admin-login-from-new-location-382f37b3-b49a-492f-b436-a4717c8c5c3e-e7ec747e.md) |  |
| [Sentinel One - Agent uninstalled from multiple hosts](../content/sentinelone-sentinel-one-agent-uninstalled-from-multiple-hosts-4ad87e4a-d045-4c6b-9652-c9de27fcb442-10a3603c.md) |  |
| [Sentinel One - Alert from custom rule](../content/sentinelone-sentinel-one-alert-from-custom-rule-5f37de91-ff2b-45fb-9eda-49e9f76a3942-7cb8d841.md) |  |
| [Sentinel One - Blacklist hash deleted](../content/sentinelone-sentinel-one-blacklist-hash-deleted-de339761-2298-4b37-8f1b-80ebd4f0b5f6-8fa631c1.md) |  |
| [Sentinel One - Exclusion added](../content/sentinelone-sentinel-one-exclusion-added-4224409f-a7bf-45eb-a931-922d79575a05-c94db4fe.md) |  |
| [Sentinel One - Multiple alerts on host](../content/sentinelone-sentinel-one-multiple-alerts-on-host-47e427e6-61bc-4e24-8d16-a12871b9f939-a9644e81.md) |  |
| [Sentinel One - New admin created](../content/sentinelone-sentinel-one-new-admin-created-e73d293d-966c-47ec-b8e0-95255755f12c-c6c1cb15.md) |  |
| [Sentinel One - Rule deleted](../content/sentinelone-sentinel-one-rule-deleted-e171b587-22bd-46ec-b96c-7c99024847a7-13809a6c.md) |  |
| [Sentinel One - Rule disabled](../content/sentinelone-sentinel-one-rule-disabled-84e210dd-8982-4398-b6f3-264fd72d036c-8dd4a965.md) |  |
| [Sentinel One - Same custom rule triggered on different hosts](../content/sentinelone-sentinel-one-same-custom-rule-triggered-on-different-hosts-5586d378-1bce-4d9b-9ac8-e7271c9d5a9a-6f74484f.md) |  |
| [Sentinel One - User viewed agent's passphrase](../content/sentinelone-sentinel-one-user-viewed-agent's-passphrase-51999097-60f4-42c0-bee8-fa28160e5583-1188d485.md) |  |

### Defender Custom Detections (11)

**In solution [SentinelOne](../solutions/sentinelone.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Sentinel One - Admin login from new location](../content/sentinelone-sentinel-one-admin-login-from-new-location-xdr-382f37b3-b49a-492f-b436-a4717c8c5c3e-8a3981de.md) |  |
| [Sentinel One - Agent uninstalled from multiple hosts](../content/sentinelone-sentinel-one-agent-uninstalled-from-multiple-hosts-xdr-4ad87e4a-d045-4c6b-9652-c9de27fcb442-b5ae492e.md) |  |
| [Sentinel One - Alert from custom rule](../content/sentinelone-sentinel-one-alert-from-custom-rule-xdr-5f37de91-ff2b-45fb-9eda-49e9f76a3942-a5c980d9.md) |  |
| [Sentinel One - Blacklist hash deleted](../content/sentinelone-sentinel-one-blacklist-hash-deleted-xdr-de339761-2298-4b37-8f1b-80ebd4f0b5f6-8eb44d9b.md) |  |
| [Sentinel One - Exclusion added](../content/sentinelone-sentinel-one-exclusion-added-xdr-4224409f-a7bf-45eb-a931-922d79575a05-bc3ba6bf.md) |  |
| [Sentinel One - Multiple alerts on host](../content/sentinelone-sentinel-one-multiple-alerts-on-host-xdr-47e427e6-61bc-4e24-8d16-a12871b9f939-6b332dc7.md) |  |
| [Sentinel One - New admin created](../content/sentinelone-sentinel-one-new-admin-created-xdr-e73d293d-966c-47ec-b8e0-95255755f12c-b2825ad6.md) |  |
| [Sentinel One - Rule deleted](../content/sentinelone-sentinel-one-rule-deleted-xdr-e171b587-22bd-46ec-b96c-7c99024847a7-86e52d71.md) |  |
| [Sentinel One - Rule disabled](../content/sentinelone-sentinel-one-rule-disabled-xdr-84e210dd-8982-4398-b6f3-264fd72d036c-44c31e61.md) |  |
| [Sentinel One - Same custom rule triggered on different hosts](../content/sentinelone-sentinel-one-same-custom-rule-triggered-on-different-hosts-xdr-5586d378-1bce-4d9b-9ac8-e7271c9d5a9a-7db1a946.md) |  |
| [Sentinel One - User viewed agent's passphrase](../content/sentinelone-sentinel-one-user-viewed-agent's-passphrase-xdr-51999097-60f4-42c0-bee8-fa28160e5583-de564065.md) |  |

### Hunting Queries (10)

**In solution [SentinelOne](../solutions/sentinelone.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Sentinel One - Agent not updated](../content/sentinelone-sentinel-one-agent-not-updated-7fc83c11-1d80-4d1e-9d4b-4f48bbf77abe-d8920f73.md) |  |
| [Sentinel One - Agent status](../content/sentinelone-sentinel-one-agent-status-4b2ed4b6-10bf-4b2c-b31e-ae51b575dfd4-ecfcfb9d.md) |  |
| [Sentinel One - Alert triggers (files, processes, strings)](../content/sentinelone-sentinel-one-alert-triggers-files,-processes,-strings-660e92b5-1ef6-471f-b753-44a34af82c41-3e9fb5c4.md) |  |
| [Sentinel One - Deleted rules](../content/sentinelone-sentinel-one-deleted-rules-8d1ca735-e29a-4bea-a2ec-93162790b686-ccd750bf.md) |  |
| [Sentinel One - Hosts not scanned recently](../content/sentinelone-sentinel-one-hosts-not-scanned-recently-e45ff570-e8a6-4f8e-9c08-7ee92ef86060-f02435bd.md) |  |
| [Sentinel One - New rules](../content/sentinelone-sentinel-one-new-rules-9c3a38e4-0975-4f96-82ee-90ce68bec76a-83965701.md) |  |
| [Sentinel One - Scanned hosts](../content/sentinelone-sentinel-one-scanned-hosts-17c77743-8bdb-4d29-a3cb-a7a08676122f-33d8fd36.md) |  |
| [Sentinel One - Sources by alert count](../content/sentinelone-sentinel-one-sources-by-alert-count-acd0a127-461e-48c8-96fa-27d14595abe0-e0f215ff.md) |  |
| [Sentinel One - Uninstalled agents](../content/sentinelone-sentinel-one-uninstalled-agents-f3a7cedd-6fc3-4661-a0ad-c1738e531917-9f651695.md) |  |
| [Sentinel One - Users by alert count](../content/sentinelone-sentinel-one-users-by-alert-count-56500e23-4e64-45a5-a444-98a1acb2f700-01daf4b9.md) |  |

### Workbooks (1)

**In solution [SentinelOne](../solutions/sentinelone.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SentinelOne](../content/sentinelone-sentinelone-8f12ec76.md) |  |

### Defender Workbooks (1)

**In solution [SentinelOne](../solutions/sentinelone.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [SentinelOneWorkbook](../content/sentinelone-sentineloneworkbook-4062f7ba-34e5-5514-975c-69a518e69d6d-5b901b44.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [SentinelOne](../parsers/sentinelone.md) | [SentinelOne](../solutions/sentinelone.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

