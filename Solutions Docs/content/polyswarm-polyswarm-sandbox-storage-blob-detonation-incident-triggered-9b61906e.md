# PolySwarm - Sandbox Storage Blob Detonation - Incident Triggered

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

For every File entity on a Microsoft Sentinel incident, reads the matching blob from a fixed Azure Storage container and detonates it in the PolySwarm sandbox (CAPE or Triage), polling until complete or timeout and commenting verdict, score, malware family, MITRE ATT&CK techniques and a report link back to the incident. Defaults to your private PolySwarm community; refuses to submit to the public community unless AllowPublicCommunity is explicitly set. Never creates an incident. See the template

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [PolySwarm](../solutions/polyswarm.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Playbooks/PolySwarm-Sandbox-StorageBlob/azuredeploy.json) |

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
| [`azureblob`](../logic-apps/managed-azureblob.md) | Managed | 1 | 1 |
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 14 |
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 1 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 5 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azureblob`](../logic-apps/managed-azureblob.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_blob_content | get | `/v2/datasets/@{encodeURIComponent(encodeURIComponent(parameters('StorageAccountName')))}/files/@{encodeURIComponent(encodeURIComponent(concat(parameters('ContainerName'), '/', items('For_each_file')?['FileName'])))}/content` | — |

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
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
| Add_blob_read_failed_comment | post | `/Incidents/Comment` | — |
| Add_blob_read_failed_comment_retry | post | `/Incidents/Comment` | — |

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

## Additional Documentation

> 📄 *Source: [PolySwarm-Sandbox-StorageBlob/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Playbooks/PolySwarm-Sandbox-StorageBlob/readme.md)*

# PolySwarm-Sandbox-StorageBlob

For every File entity on a Microsoft Sentinel incident, reads the matching blob from a
fixed Azure Storage container and detonates it in the PolySwarm sandbox (CAPE or
Triage), polling until complete or timeout and commenting verdict, score, malware
family, MITRE ATT&CK techniques and a report link back to the incident. Never creates
an incident.

File: `Playbooks/PolySwarm-Sandbox-StorageBlob/azuredeploy.json`, incident-triggered
only (no entity-triggered variant).

Defaults to your **private** PolySwarm community; refuses to submit to the public
community unless `AllowPublicCommunity` is explicitly set to `true`.

## Summary

Same three-step submission, poll, verdict-derivation and `PolySwarmSandbox_CL` write
as `PolySwarm-Sandbox-Url` (see that playbook's readme for the shared mechanics). The
artifact source differs: this playbook reads the incident's File entity for a file
name, then fetches the blob's content from a fixed `StorageAccountName`/`ContainerName`
pair (deployment parameters) using the Azure Blob Storage connector's "get blob
content by path" operation, expecting an upstream process (for example a SOAR
evidence-capture step) to have already placed the file there.

This differs from the blob-triggered detonation playbooks published by other vendors,
which it is modeled on: those trigger directly off a blob-added event and, having no
incident, write to a custom Log Analytics table for an analytics rule to pick up.
This playbook is Microsoft Sentinel incident-triggered instead, so it always has an
incident to comment on and detonates the exact blob a File entity on the incident
names.

Verified live in a test workspace on 20 October 2026: the playbook read the File
entity from the incident, fetched the blob from the container and submitted it.

## No result (HTTP 204)

PolySwarm answers HTTP 204 with an empty body when it has nothing for a request (not found). The status poll checks for 204 explicitly, ends the loop with a NOT_FOUND state and never reads the empty body. The incident gets a comment saying PolySwarm returned no result and no verdict is available, and the PolySwarmSandbox_CL row, where one is written, carries the verdict unknown. Task creation returns 200.

All polling loops are bounded twice: a count limit and a timeout (TimeoutMinutes, default 15 minutes).

## Prerequisites

- A Microsoft Sentinel workspace, and permission to deploy Logic Apps and assign RBAC
  roles.
- A PolySwarm API key with the sandbox detonation entitlement, stored as a secret in
  an Azure Key Vault.
- A private PolySwarm community to detonate in.
- An Azure Storage account and container that already holds the files referenced by
  incident File entities.
- A Log Analytics workspace with Microsoft Sentinel in the resource group you deploy to
  (`WorkspaceName`). The template itself creates the `PolySwarmSandbox_CL` table, the
  `polyswarm-dce` Data Collection Endpoint and the `polyswarm-dcr-sandbox-results` Data
  Collection Rule, with fixed names, so deploying several sandbox playbooks is safe and
  no separate infrastructure deployment is needed.

## Parameters

Same shape as `PolySwarm-Sandbox-Url` (see that playbook's readme for the full table),
plus two storage-specific parameters:

| Parameter | Notes |
| --- | --- |
| `StorageAccountName` | The storage account holding the blobs to detonate. No default; required. |
| `ContainerName` | The container within that account. No default; required. |
| `SolutionVersion` | Default `3.0.0`. The solution version sent in the User-Agent header on every PolySwarm call. Leave it as it is. |

All other parameters (`PlaybookName` default
`PolySwarm-Sandbox-StorageBlob-IncidentTriggered`, `Community`,
`AllowPublicCommunity`, `Provider`, `VmSlug`, `NetworkEnabled`, `TimeoutMinutes`,
`KeyVaultName`, `KeyVaultSecretName`, `PolySwarmApiBaseUrl`,
`MaliciousScoreThreshold`, `SuspiciousScoreThreshold`, `WorkspaceName`, `create_role_assignment`) are
identical in name, type and default to `PolySwarm-Sandbox-Url`.

## Post-deployment steps

1. Assign the **Microsoft Sentinel Responder** role on the resource group (or
   workspace) to this playbook's managed identity.
2. Assign the **Key Vault Secrets User** role on the Key Vault (`KeyVaultName`) to
   the same managed identity.
3. Assign the **Storage Blob Data Reader** role on the storage account
   (`StorageAccountName`) to the same managed identity.
4. **Monitoring Metrics Publisher** on the Data Collection Rule (`polyswarm-dcr-sandbox-results`) is
   assigned automatically when `create_role_assignment` is `true` (default);
   otherwise assign it manually.
5. Authorize the Microsoft Sentinel, Azure Key Vault and Azure Blob Storage API
   connections if they show as unauthorized.
6. Attach the playbook to an automation rule so it runs on incidents with a File
   entity, or run it manually.

## What the comment looks like


*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to PolySwarm](../solutions/polyswarm.md)

