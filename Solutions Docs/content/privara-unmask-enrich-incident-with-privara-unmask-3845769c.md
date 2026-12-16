# Enrich incident with Privara Unmask

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

When an incident is created, looks up every SHA-256 file hash on the incident in your Privara Unmask account (GET /jobs?sha256=, free) and adds a comment with the newest analysis: outcome, malware family, the recovered C2 servers (defanged) with their liveness check and confidence, and a link to the analysis. Says clearly when a sample has not been analysed yet or is still running. Optionally tags the incident when a C2 was found. Never submits samples, so it never causes a charge.

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [Privara Unmask](../solutions/privara-unmask.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Playbooks/PrivaraUnmask-EnrichIncident/azuredeploy.json) |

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
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 7 |
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 1 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 1 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Entities_-_Get_FileHashes | post | `/entities/filehash` | — |
| Add_analysis_comment | post | `/Incidents/Comment` | — |
| Add_incident_tag | put | `/Incidents` | — |
| Add_in_progress_comment | post | `/Incidents/Comment` | — |
| Add_not_analysed_comment | post | `/Incidents/Comment` | — |
| Add_lookup_failed_comment | post | `/Incidents/Comment` | — |
| Add_key_failed_comment | post | `/Incidents/Comment` | — |

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_Unmask_API_key | get | `[concat('/secrets/@{encodeURIComponent(''', parameters('KeyVaultSecretName'), ''')}/value')]` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Look_up_sample | GET | `@{parameters('UnmaskApiBaseUrl')}/jobs` | — |

</details>

## Additional Documentation

> 📄 *Source: [PrivaraUnmask-EnrichIncident/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Playbooks/PrivaraUnmask-EnrichIncident/readme.md)*

Adds the Privara Unmask analysis of every SHA-256 file hash on a Microsoft Sentinel incident as an
incident comment, and optionally tags the incident when a command-and-control (C2) server was found.

![Incident comment added by the playbook](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Playbooks/PrivaraUnmask-EnrichIncident/images/incident-comment-light.png)

![The playbook in the Logic Apps designer](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Playbooks/PrivaraUnmask-EnrichIncident/images/designer-light.png)


## What it does

When an incident is created (or when you run the playbook by hand on an incident), the playbook:

1. Reads the incident's file hash entities and keeps the SHA-256 ones (up to 10 per run).
   An incident without a SHA-256 file hash is left unchanged.
2. Reads your Unmask API key from Azure Key Vault with its managed identity.
3. Looks each hash up in **your** Privara Unmask account with `GET /jobs?sha256=`. The lookup is
   free and never submits anything, so the playbook never causes a charge.
4. Adds one comment per hash:
   - **Analysed**: the outcome (live C2, dead C2, no C2 found), the malware family and its confidence,
     the file and package name, when the analysis finished and on which Android version, a table of
     the recovered C2 servers (defanged) with their liveness check, confidence, where each was found
     and whether abuse.ch already lists it, how many candidates the verifier rejected, and a link to the
     analysis on tajapps.com.
   - **In progress**: says so, with the usual duration, so you can run the playbook again later.
   - **Not analysed yet**: says so, with a link to the dashboard to submit the file.
   - **Lookup failed**: says why (invalid or revoked key, missing read scope, rate limit, other error).
5. When `AddIncidentTag` is true and a C2 was found (live or dead), adds the tag
   `Privara Unmask: C2 found` (configurable) to the incident.

C2 values in the comment are always defanged (`hxxp://203.0.113[.]7/gate.php`).

## Prerequisites

- A Privara Unmask account and an Unmask API key with the **read** scope, created at
  <https://app.tajapps.com/dashboard/unmask/api>. Signup and free trial: <https://tajapps.com/unmask/>.
- An Azure Key Vault that uses the Azure RBAC permission model, with the key stored as a secret
  (default name `PrivaraUnmaskApiKey`). Store the key itself (`pvu_...`), without `Bearer`.
  For example, in Azure Cloud Shell (you are prompted for the value, so it is not saved in your shell history):

  ```shell
  read -rs UNMASK_KEY && az keyvault secret set --vault-name <your-vault> --name PrivaraUnmaskApiKey --value "$UNMASK_KEY" --output none; unset UNMASK_KEY
  ```

## Deploy

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FPrivara%2520Unmask%2FPlaybooks%2FPrivaraUnmask-EnrichIncident%2Fazuredeploy.json)
[![Deploy to Azure Gov](https://aka.ms/deploytoazuregovbutton)](https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FPrivara%2520Unmask%2FPlaybooks%2FPrivaraUnmask-EnrichIncident%2Fazuredeploy.json)

Or install the **Privara Unmask** solution from the Microsoft Sentinel Content hub and create the
playbook from its template.

| Parameter | Description |
|---|---|
| `PlaybookName` | Name of the Logic App. Default `PrivaraUnmask-EnrichIncident`. |
| `KeyVaultName` | Key Vault that holds the Unmask API key. Required. |
| `KeyVaultSecretName` | Secret name. Default `PrivaraUnmaskApiKey`. |
| `UnmaskApiBaseUrl` | Default `https://unmask-api.tajapps.com/api/unmask/v1`. Change only if support tells you to. |
| `AddIncidentTag` | Tag the incident when a C2 was found. Default `true`. |
| `IncidentTag` | Tag text. Default `Privara Unmask: C2 found`. |

## After deployment

1. **Key Vault**: on the Key Vault, open **Access control (IAM)** > **Add role assignment**, choose
   **Key Vault Secrets User**, then **Managed identity** > **Logic app** > this playbook. If the vault uses access policies instead of Azure RBAC, add an access policy for the same managed identity with the secret permission **Get**.
2. **Microsoft Sentinel**: on the resource group of the Microsoft Sentinel workspace, give the same
   managed identity the **Microsoft Sentinel Responder** role (read entities, add comments and tags).
3. **Automation rule**: in Microsoft Sentinel, **Automation** > **Create** > **Automation rule**,
   trigger **When incident is created**, action **Run playbook** > this playbook. If the playbook is not
   listed, select **Manage playbook permissions** and grant Microsoft Sentinel access to the playbook's
   resource group. To try it first, open an incident that has a SHA-256 file hash entity and select
   **Run playbook**.



*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to Privara Unmask](../solutions/privara-unmask.md)

