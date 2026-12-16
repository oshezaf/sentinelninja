# PolySwarm - Sandbox URL Detonation - Incident Triggered

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Detonates every URL entity on a Microsoft Sentinel incident in the PolySwarm sandbox (CAPE or Triage), polls until the task completes or times out, and writes verdict, score, malware family, MITRE ATT&CK techniques and a report link back to the incident as a comment. Defaults to your private PolySwarm community; refuses to submit to the public community unless AllowPublicCommunity is explicitly set. Never creates an incident. Refuses to submit private, loopback, link-local, reserved, single-labe

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [PolySwarm](../solutions/polyswarm.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Playbooks/PolySwarm-Sandbox-Url/incident-trigger/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Logic App Connectors

This playbook uses **3** Logic App connectors / built-in actions:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 15 |
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 1 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 5 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Entities_-_Get_URLs | post | `/entities/url` | — |
| Add_success_comment_to_incident | post | `/Incidents/Comment` | — |
| Add_success_comment_to_incident_retry | post | `/Incidents/Comment` | — |
| Add_known_good_comment_to_incident | post | `/Incidents/Comment` | — |
| Add_known_good_comment_to_incident_retry | post | `/Incidents/Comment` | — |
| Add_failed_comment_to_incident | post | `/Incidents/Comment` | — |
| Add_failed_comment_to_incident_retry | post | `/Incidents/Comment` | — |
| Add_not_found_comment_to_incident | post | `/Incidents/Comment` | — |
| Add_not_found_comment_to_incident_retry | post | `/Incidents/Comment` | — |
| Add_timeout_comment_to_incident | post | `/Incidents/Comment` | — |
| Add_timeout_comment_to_incident_retry | post | `/Incidents/Comment` | — |
| Add_submission_failed_comment | post | `/Incidents/Comment` | — |
| Add_submission_failed_comment_retry | post | `/Incidents/Comment` | — |
| Add_private_host_refused_comment | post | `/Incidents/Comment` | — |
| Add_private_host_refused_comment_retry | post | `/Incidents/Comment` | — |

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_PolySwarm_API_key | get | `/secrets/@{encodeURIComponent(parameters('KeyVaultSecretName'))}/value` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Create_sandbox_task | POST | `@{parameters('PolySwarmApiBaseUrl')}/sandbox/sandboxtask/instance` | — |
| Upload_artifact_bytes | PUT | `@{body('Create_sandbox_task')?['result']?['upload_url']}` | — |
| Finalize_sandbox_task | PUT | `@{parameters('PolySwarmApiBaseUrl')}/sandbox/sandboxtask/instance` | — |
| Get_sandbox_task_status | GET | `@{parameters('PolySwarmApiBaseUrl')}/sandbox/sandboxtask` | — |
| Send_to_PolySwarmSandbox_CL | POST | `@{parameters('DceLogsIngestionEndpoint')}/dataCollectionRules/@{parameters('DcrImmutableId')}/streams/@{parameters('StreamName')}?api-version=2023-01-01` | — |

</details>

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to PolySwarm](../solutions/polyswarm.md)

