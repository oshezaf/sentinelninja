# PolySwarm - Sandbox Defender File Detonation - Incident Triggered (Preview)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Preview: deploys and passes every local check, but has not yet been run against a live Defender for Endpoint tenant. Feedback to customersuccess@polyswarm.io. Starting from a Microsoft Sentinel incident, runs a Defender for Endpoint advanced hunting query to find where a SHA256 was last seen, pulls the file off that device with Defender live response (GetFile), and submits it to the PolySwarm sandbox (private community by default) for detonation. Comments the verdict, score, family, ATT&CK techn

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [PolySwarm](../solutions/polyswarm.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Playbooks/PolySwarm-Sandbox-DefenderFile/incident-trigger/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Logic App Connectors

This playbook uses **4** Logic App connectors / built-in actions:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 35 |
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 1 |
| [`office365`](../logic-apps/managed-office365.md) | Managed | 1 | 0 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 11 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Entities_-_Get_FileHashes | post | `/entities/filehash` | — |
| Add_public_community_refused_comment | post | `/Incidents/Comment` | — |
| Add_public_community_refused_comment_retry | post | `/Incidents/Comment` | — |
| Add_non_sha256_comment | post | `/Incidents/Comment` | — |
| Add_non_sha256_comment_retry | post | `/Incidents/Comment` | — |
| Add_invalid_hash_value_comment | post | `/Incidents/Comment` | — |
| Add_invalid_hash_value_comment_retry | post | `/Incidents/Comment` | — |
| Add_not_found_comment | post | `/Incidents/Comment` | — |
| Add_not_found_comment_retry | post | `/Incidents/Comment` | — |
| Add_hunting_failed_comment | post | `/Incidents/Comment` | — |
| Add_hunting_failed_comment_retry | post | `/Incidents/Comment` | — |
| Add_hash_mismatch_comment | post | `/Incidents/Comment` | — |
| Add_hash_mismatch_comment_retry | post | `/Incidents/Comment` | — |
| Add_denied_path_comment | post | `/Incidents/Comment` | — |
| Add_denied_path_comment_retry | post | `/Incidents/Comment` | — |
| Add_approval_not_granted_comment | post | `/Incidents/Comment` | — |
| Add_approval_not_granted_comment_retry | post | `/Incidents/Comment` | — |
| Add_liveresponse_not_started_comment | post | `/Incidents/Comment` | — |
| Add_liveresponse_not_started_comment_retry | post | `/Incidents/Comment` | — |
| Add_live_response_failed_comment | post | `/Incidents/Comment` | — |
| Add_live_response_failed_comment_retry | post | `/Incidents/Comment` | — |
| Add_live_response_timedout_comment | post | `/Incidents/Comment` | — |
| Add_live_response_timedout_comment_retry | post | `/Incidents/Comment` | — |
| Add_live_response_cancelled_comment | post | `/Incidents/Comment` | — |
| Add_live_response_cancelled_comment_retry | post | `/Incidents/Comment` | — |
| Add_device_offline_comment | post | `/Incidents/Comment` | — |
| Add_device_offline_comment_retry | post | `/Incidents/Comment` | — |
| Add_too_large_comment | post | `/Incidents/Comment` | — |
| Add_too_large_comment_retry | post | `/Incidents/Comment` | — |
| Add_create_failed_comment | post | `/Incidents/Comment` | — |
| Add_create_failed_comment_retry | post | `/Incidents/Comment` | — |
| Add_upload_failed_comment | post | `/Incidents/Comment` | — |
| Add_upload_failed_comment_retry | post | `/Incidents/Comment` | — |
| Add_verdict_comment | post | `/Incidents/Comment` | — |
| Add_verdict_comment_retry | post | `/Incidents/Comment` | — |

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_PolySwarm_API_key | get | `/secrets/@{encodeURIComponent(parameters('KeyVaultSecretName'))}/value` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Run_advanced_hunting_query | POST | `@{parameters('DefenderApiBaseUrl')}/api/advancedqueries/run` | — |
| Run_live_response_GetFile | POST | `@{parameters('DefenderApiBaseUrl')}/api/machines/@{encodeURIComponent(outputs('Compose_device_id'))}/runliveresponse` | — |
| Get_machine_action | GET | `@{parameters('DefenderApiBaseUrl')}/api/machineactions/@{encodeURIComponent(outputs('Compose_machine_action_id'))}` | — |
| Get_live_response_download_link | GET | `@{parameters('DefenderApiBaseUrl')}/api/machineactions/@{encodeURIComponent(outputs('Compose_machine_action_id'))}/GetLiveResponseResultDownloadLink(index=0)` | — |
| Check_file_size | HEAD | `@outputs('Compose_download_link')` | — |
| Download_collected_file | GET | `@outputs('Compose_download_link')` | — |
| Create_sandbox_task | POST | `@{parameters('PolySwarmApiBaseUrl')}/sandbox/sandboxtask/instance` | — |
| Upload_file_to_sandbox | PUT | `@outputs('Compose_upload_url')` | — |
| Finalize_sandbox_task | PUT | `@{parameters('PolySwarmApiBaseUrl')}/sandbox/sandboxtask/instance` | — |
| Get_sandbox_task_status | GET | `@{parameters('PolySwarmApiBaseUrl')}/sandbox/sandboxtask` | — |
| Send_result_to_PolySwarmSandbox_CL | POST | `@{parameters('DceLogsIngestionEndpoint')}/dataCollectionRules/@{parameters('DcrImmutableId')}/streams/@{parameters('StreamName')}?api-version=2023-01-01` | — |

</details>

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to PolySwarm](../solutions/polyswarm.md)

