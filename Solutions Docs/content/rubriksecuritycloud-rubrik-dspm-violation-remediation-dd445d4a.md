# Rubrik DSPM Violation Remediation

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Incident-triggered playbook that remediates Rubrik Security Cloud (RSC) DSPM violations. Branches on eventType: for SecurityViolation it retrieves the violation, exports the violation-files CSV and the remediation-actions log (create -> poll Download Bar -> download bytes -> upload to a blob container -> generate SAS link), lists the violation file hits, quarantines each file via the RubrikQuarantineFiles sub-playbook, notifies the file owner in Teams, and marks the violation REMEDIATED only whe

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [RubrikSecurityCloud](../solutions/rubriksecuritycloud.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/RubrikSecurityCloud/Playbooks/RubrikDSPMViolationRemediation/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Logic App Connectors

This playbook uses **7** Logic App connectors / built-in actions:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`azureblob`](../logic-apps/managed-azureblob.md) | Managed | 1 | 4 |
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 11 |
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 2 |
| [`teams`](../logic-apps/managed-teams.md) | Managed | 1 | 3 |
| [`RubrikCustomConnector`](../logic-apps/custom-rubrikcustomconnector.md) | Custom | 1 | 1 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 14 |
| [`workflow`](../logic-apps/builtin-workflow.md) | Built-in | 0 | 2 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azureblob`](../logic-apps/managed-azureblob.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Upload_Files_CSV_blob | post | `[concat('/v2/datasets/@{encodeURIComponent(encodeURIComponent(''', parameters('StorageAccountName'), '''))}/files')]` | — |
| Create_SAS_for_Files_CSV | post | `[concat('/v2/datasets/@{encodeURIComponent(encodeURIComponent(''', parameters('StorageAccountName'), '''))}/CreateSharedLinkByPath')]` | — |
| Upload_Remediation_Log_blob | post | `[concat('/v2/datasets/@{encodeURIComponent(encodeURIComponent(''', parameters('StorageAccountName'), '''))}/files')]` | — |
| Create_SAS_for_Remediation_Log | post | `[concat('/v2/datasets/@{encodeURIComponent(encodeURIComponent(''', parameters('StorageAccountName'), '''))}/CreateSharedLinkByPath')]` | — |

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Comment_auth_failure | post | `/Incidents/Comment` | — |
| Comment_-_Get_violation_failed | post | `/Incidents/Comment` | — |
| Comment_-_Validation_failed | post | `/Incidents/Comment` | — |
| Comment_-_Set_Status_In_Progress_failed | post | `/Incidents/Comment` | — |
| Comment_-_File_hits_failed_full | post | `/Incidents/Comment` | — |
| Comment_full_summary | post | `/Incidents/Comment` | — |
| Comment_full_summary_no_files | post | `/Incidents/Comment` | — |
| Comment_-_File_hits_failed_reduced | post | `/Incidents/Comment` | — |
| Comment_reduced_summary | post | `/Incidents/Comment` | — |
| Comment_reduced_summary_no_files | post | `/Incidents/Comment` | — |
| Comment_unknown_event_type | post | `/Incidents/Comment` | — |

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_Client_ID | get | `/secrets/@{encodeURIComponent('Rubrik-AS-Int-ClientId')}/value` | — |
| Get_Client_Secret | get | `/secrets/@{encodeURIComponent('Rubrik-AS-Int-ClientSecret')}/value` | — |

#### [`teams`](../logic-apps/managed-teams.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Notify_owner_full | post | `/beta/teams/conversation/message/poster/Flow bot/location/@{encodeURIComponent('channel')}` | — |
| Notify_owner_no_files | post | `/beta/teams/conversation/message/poster/Flow bot/location/@{encodeURIComponent('channel')}` | — |
| Notify_owner_reduced | post | `/beta/teams/conversation/message/poster/Flow bot/location/@{encodeURIComponent('channel')}` | — |

#### [`RubrikCustomConnector`](../logic-apps/custom-rubrikcustomconnector.md) (Custom)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Authentication | post | `/api/client_token` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_DSPM_Violation | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Get_Snappable_Identity | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Set_Status_In_Progress | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Trigger_Files_CSV_export | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Download_Bar_CSV | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Download_Files_CSV_bytes | GET | `@{variables('Base_URL')}/file-downloads/@{encodeURIComponent(variables('Download_External_Id'))}` | — |
| Trigger_Remediation_Log_export | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Download_Bar_Log | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Download_Remediation_Log_bytes | GET | `@{variables('Base_URL')}/file-downloads/@{encodeURIComponent(variables('Download_External_Id'))}` | — |
| List_DSPM_Violation_File_Hits_full | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Set_Status_Remediated | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Set_Status_Remediated_no_files | POST | `@{variables('Base_URL')}/api/graphql` | — |
| Get_Snappable_Identity_reduced | POST | `@{variables('Base_URL')}/api/graphql` | — |
| List_DSPM_Violation_File_Hits_reduced | POST | `@{variables('Base_URL')}/api/graphql` | — |

#### [`workflow`](../logic-apps/builtin-workflow.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Call_RubrikQuarantineFiles_full | — | — | workflowId=`[concat('/subscriptions/', subscription().subscriptionId, '/resourceGroups/', resourceGroup().name, '/providers/Microsoft.Logic/workflows/', parameters('RubrikQuarantineFilesPlaybookName'))]`<br>triggerName=`manual` |
| Call_RubrikQuarantineFiles_reduced | — | — | workflowId=`[concat('/subscriptions/', subscription().subscriptionId, '/resourceGroups/', resourceGroup().name, '/providers/Microsoft.Logic/workflows/', parameters('RubrikQuarantineFilesPlaybookName'))]`<br>triggerName=`manual` |

</details>

## Additional Documentation

> 📄 *Source: [RubrikDSPMViolationRemediation/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/RubrikSecurityCloud/Playbooks/RubrikDSPMViolationRemediation/readme.md)*

## Summary

This is an incident-triggered playbook that remediates Rubrik Security Cloud (RSC) DSPM violations raised as Microsoft Sentinel incidents. It branches on the incident's `eventType`. For a `SecurityViolation` it retrieves the violation, validates it against the incident, marks it `IN_PROGRESS`, exports the violation-files CSV and the remediation-actions log (create -> poll the Download Bar -> download the bytes -> upload to a blob container -> generate a read-only SAS link), lists the violation file hits, quarantines each file by calling the RubrikQuarantineFiles sub-playbook, notifies the owner in Microsoft Teams, and marks the violation `REMEDIATED` only when every quarantine succeeded. For `ClassificationResultsAvailable` (no DSPM license) it runs a reduced flow: resolve the snappable identity -> list file hits -> quarantine -> notify. Both flows write a final comment back to the Sentinel incident.

Template version: **1.6.0** (`hidden-SentinelTemplateVersion`).

### Flow detail

**Initialize (both flows)**

* The newest alert on the incident is selected and its Custom Details parsed into variables: `eventType`, `objectId`, `objectName`, `objectType`, `seriesId` (-> violation id), `eventName`, `snapshotId`.
* The RSC service-account client id and secret are read from Key Vault and exchanged for a bearer token through the Rubrik custom connector. An authentication failure comments on the incident and terminates.
* `eventType` routes the run: `SecurityViolation` -> full flow, `Classification` -> reduced flow, anything else -> an "unknown event type" comment on the incident.

**SecurityViolation (full) flow**

1. **Get the violation** — `policyViolation` with `policyTypes: [POLICY_TYPE_DATAGOV]`. Supplies `status`, `violationSeverity`, `resourceId`, `details.snapshotId`, `policy.name` and from `resourceMetadata.metadata` the `platform` and `physicalHost`.
2. **Validate the identifiers** — `objectName`, `objectId` and `snapshotId` taken from the incident are compared against `resourceMetadata.metadata.name`, `resourceId` and `details.snapshotId` returned by RSC. On a mismatch the playbook comments and terminates; it never remediates against an object the incident did not describe.
3. **Resolve the snappable identity** — see below.
4. **Mark `IN_PROGRESS`** before any remediation work starts. A failure here comments and terminates.
5. **Export the violation-files CSV** — `downloadSnapshotResultsCsv`, then poll the Download Bar, download the bytes, upload to blob, create a read-only SAS link.
6. **Export the remediation-actions log** — `createViolationRemediation` with `REMEDIATION_TYPE_EXPORT_ACTIONS_LOG_TO_CSV`, then the same poll/download/upload/SAS sequence.
7. **List the file hits** — paginated 25 at a time, with `fileType: HITS` and `whitelistEnabled: true`.
8. **Quarantine** — the whole files array goes to RubrikQuarantineFiles in a single call.
9. **Notify and close out** — post the owner card to Teams, comment on the incident with the SAS links and per-file results, and set `REMEDIATED` only if every file was quarantined.

**ClassificationResultsAvailable (reduced) flow**

Used when the customer has no DSPM license. There is no violation object, so there is no `policyViolationId`; the `snapshotId` arrives on the incident as a Custom Detail. The flow resolves the snappable identity, lists the file hits (`filters.violationId` omitted), quarantines, notifies and comments. It does **not** export the CSV or log, and does **not** update any violation status.

### Where `siteUrl` / `driveOwnerUpn` come from

Both flows call the RSC `SnappableIdentity` query **once per violation**, not per file:

```graphql
query SnappableIdentity($fid: UUID!) {
  hierarchyObject(fid: $fid) {
    id name objectType
    ... on O365Site     { title url __typename }
    ... on O365Onedrive { userPrincipalName userName userID __typename }
    __typename
  }
}
```

Only one inline fragment is populated, depending on the object type: `O365Site.url` -> `siteUrl`, or `O365Onedrive.userPrincipalName` -> `driveOwnerUpn`. The resolved values are then stamped onto **every** file record sent to the sub-playbook, which uses them to address each file's exact drive instead of searching the tenant.

A failure of this query is **non-fatal** — the run continues, and the sub-playbook reports the affected O365 files as `Failed` rather than acting on the wrong file.

### Export polling

Each export is matched in the Download Bar on three conditions together: the download `type` (`SNAPSHOT_RESULTS_CSV` for the files export), a `filename` containing the object's name pattern, and a `createdAt` at or after the export start time stamped immediately before the export was triggered. This prevents an older export of the same object being picked up. If several downloads match, the newest is used and the ambiguity is recorded in the run's error messages.


*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to RubrikSecurityCloud](../solutions/rubriksecuritycloud.md)

