# PolySwarm - Sandbox Outlook Attachment Detonation - Incident Triggered (Preview)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Preview: deploys and passes every local check, but has not yet been run against a live Exchange Online mailbox. Feedback to customersuccess@polyswarm.io. For every MailMessage entity on a Microsoft Sentinel incident, retrieves the message's attachments via the Office 365 Outlook connector and detonates each in the PolySwarm sandbox (CAPE or Triage), polling until complete or timeout and commenting verdict, score, malware family, MITRE ATT&CK techniques and a report link back to the incident. Def

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [PolySwarm](../solutions/polyswarm.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Playbooks/PolySwarm-Sandbox-OutlookAttachment/azuredeploy.json) |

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
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 13 |
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 1 |
| [`office365`](../logic-apps/managed-office365.md) | Managed | 1 | 1 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 5 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Entities_-_Get_Mailmessages | post | `/entities/mail` | — |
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

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_PolySwarm_API_key | get | `/secrets/@{encodeURIComponent(parameters('KeyVaultSecretName'))}/value` | — |

#### [`office365`](../logic-apps/managed-office365.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| List_attachments | get | `/v2/Mail/@{encodeURIComponent(items('For_each_mail')?['NetworkMessageId'])}/attachments` | — |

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

> 📄 *Source: [PolySwarm-Sandbox-OutlookAttachment/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Playbooks/PolySwarm-Sandbox-OutlookAttachment/readme.md)*

# PolySwarm-Sandbox-OutlookAttachment

**Preview.** This playbook deploys and passes every local check, but it has not yet
been run against a live Exchange Online mailbox. If you try it, please tell us how it
went at customersuccess@polyswarm.io.

For every MailMessage entity on a Microsoft Sentinel incident, retrieves the message's
attachments via the Office 365 Outlook connector and detonates each in the PolySwarm
sandbox (CAPE or Triage), polling until complete or timeout and commenting verdict,
score, malware family, MITRE ATT&CK techniques and a report link back to the incident.
Never creates an incident.

File: `Playbooks/PolySwarm-Sandbox-OutlookAttachment/azuredeploy.json`, incident-triggered
only (no entity-triggered variant).

Defaults to your **private** PolySwarm community; refuses to submit to the public
community unless `AllowPublicCommunity` is explicitly set to `true`.

## Summary

Same three-step submission, poll, verdict-derivation and `PolySwarmSandbox_CL` write
as `PolySwarm-Sandbox-Url` (see that playbook's readme for the shared mechanics), with
one difference in how the artifact is obtained: this playbook reads the incident's
Mail entity, calls the Office 365 Outlook connector's "Get email" and "List
attachments" operations by message id, then detonates each attachment.

This differs from the mailbox-triggered attachment-detonation playbooks published by
other vendors, which it is modeled on: those trigger directly off an Office 365
mailbox ("When a new email arrives") and, having no incident, either send an email or
write to a custom Log Analytics table for an analytics rule to pick up. This playbook
is Microsoft Sentinel incident-triggered instead, so it always has an incident to
comment on and detonates the exact attachment the incident's own Mail entity
references, rather than polling a mailbox independently of any incident.

The step that fetches attachments by the incident's Mail entity is built on the
documented Office 365 Outlook connector operations. It has not yet been run against a
live Exchange Online mailbox, which is why this playbook is in preview.

## No result (HTTP 204)

PolySwarm answers HTTP 204 with an empty body when it has nothing for a request (not found). The status poll checks for 204 explicitly, ends the loop with a NOT_FOUND state and never reads the empty body. The incident gets a comment saying PolySwarm returned no result and no verdict is available, and the PolySwarmSandbox_CL row, where one is written, carries the verdict unknown. Task creation returns 200.

All polling loops are bounded twice: a count limit and a timeout (TimeoutMinutes, default 15 minutes).

## Prerequisites

- A Microsoft Sentinel workspace, and permission to deploy Logic Apps and assign RBAC
  roles.
- A PolySwarm API key with the sandbox detonation entitlement, stored as a secret in
  an Azure Key Vault.
- A private PolySwarm community to detonate in.
- An Office 365 mailbox connection with permission to read the mail message
  referenced by the incident's Mail entity.
- A Log Analytics workspace with Microsoft Sentinel in the resource group you deploy to
  (`WorkspaceName`). The template itself creates the `PolySwarmSandbox_CL` table, the
  `polyswarm-dce` Data Collection Endpoint and the `polyswarm-dcr-sandbox-results` Data
  Collection Rule, with fixed names, so deploying several sandbox playbooks is safe and
  no separate infrastructure deployment is needed.

## Parameters

Same shape as `PolySwarm-Sandbox-Url`: `PlaybookName` (default
`PolySwarm-Sandbox-OutlookAttachment-IncidentTriggered`), `Community`,
`AllowPublicCommunity` (default `false`), `Provider` (default `triage`), `VmSlug`
(default `windows11-21h2-x64`), `NetworkEnabled` (default `true`), `TimeoutMinutes`
(default `15`), `KeyVaultName`, `KeyVaultSecretName` (default `PolySwarmApiKey`),
`PolySwarmApiBaseUrl`, `MaliciousScoreThreshold` (default `7`),
`SuspiciousScoreThreshold` (default `4`), `WorkspaceName`, `create_role_assignment` (default `true`). See
`Playbooks/PolySwarm-Sandbox-Url/readme.md` for the full parameter table; this
playbook's parameters are identical in name, type and default.

## Post-deployment steps

1. Assign the **Microsoft Sentinel Responder** role on the resource group (or
   workspace) to this playbook's managed identity.
2. Assign the **Key Vault Secrets User** role on the Key Vault (`KeyVaultName`) to
   the same managed identity.
3. **Monitoring Metrics Publisher** on the Data Collection Rule (`polyswarm-dcr-sandbox-results`) is
   assigned automatically when `create_role_assignment` is `true` (default);
   otherwise assign it manually.
4. Authorize the Microsoft Sentinel, Azure Key Vault and Office 365 API connections
   if they show as unauthorized. The Office 365 connection is a mailbox sign-in, not
   an Azure RBAC role.
5. Attach the playbook to an automation rule so it runs on incidents with a Mail
   entity, or run it manually.

## What the comment looks like


*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to PolySwarm](../solutions/polyswarm.md)

