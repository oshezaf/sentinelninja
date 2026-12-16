# Import Privara Unmask C2 to Threat Intelligence

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Every hour, reads the C2 servers that Privara Unmask recovered from your finished analyses (GET /indicators) since the last import and uploads them to Microsoft Sentinel threat intelligence as STIX 2.1 indicators with the Upload STIX Objects API, with the same STIX id and pattern as the Privara Unmask STIX report. Optionally also imports each sample's SHA-256 as a file indicator. Indicators carry the malware family, liveness, confidence, a defanged name and a link to the analysis, and appear in

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [Privara Unmask](../solutions/privara-unmask.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Playbooks/PrivaraUnmask-ImportC2ToThreatIntelligence/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Tables Used

This content item queries data from the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | ✓ | ✓ | ✗ |

## Logic App Connectors

This playbook uses **4** Logic App connectors / built-in actions:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`azuremonitorlogs`](../logic-apps/managed-azuremonitorlogs.md) | Managed | 1 | 1 |
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 1 |
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 1 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 1 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuremonitorlogs`](../logic-apps/managed-azuremonitorlogs.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_import_watermark | post | `/queryData` | — |

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Upload_STIX_objects | post | `/ThreatIntelligence/@{encodeURIComponent(uriComponent(parameters('WorkspaceID')))}/UploadStixObjects/` | — |

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_Unmask_API_key | get | `[concat('/secrets/@{encodeURIComponent(''', parameters('KeyVaultSecretName'), ''')}/value')]` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_indicators_page | GET | `@{parameters('UnmaskApiBaseUrl')}/indicators?since=@{outputs('Compose_since')}&until=@{outputs('Compose_until')}&limit=45@{if(empty(variables('Cursor')), '', '&cursor=')}@{if(empty(variables('Cursor')), '', encodeUriComponent(variables('Cursor')))}` | — |

</details>

## Additional Documentation

> 📄 *Source: [PrivaraUnmask-ImportC2ToThreatIntelligence/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Playbooks/PrivaraUnmask-ImportC2ToThreatIntelligence/readme.md)*

Every hour, imports the command-and-control (C2) servers that Privara Unmask recovered from your
Android malware samples into Microsoft Sentinel threat intelligence, as STIX 2.1 indicators.

![Privara Unmask indicators in Threat intelligence](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Playbooks/PrivaraUnmask-ImportC2ToThreatIntelligence/images/threat-intelligence-light.png)

![Successful hourly runs in the Logic App run history](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Playbooks/PrivaraUnmask-ImportC2ToThreatIntelligence/images/run-history-light.png)


## What it does

1. Finds where the last import ended: the newest `Created` time of the indicators with
   `SourceSystem == "Privara Unmask"` already in the `ThreatIntelIndicators` table, minus five minutes.
   On the first run it starts `LookBackHours` (default 24) before now. A failed run therefore never
   skips a result.
2. Reads your Unmask API key from Azure Key Vault with its managed identity.
3. Pages through `GET /indicators?since=&until=` (45 rows a page, oldest first): one row per C2
   server of a finished analysis.
4. Turns each row into a STIX 2.1 indicator and uploads it with the Microsoft Sentinel
   **Threat Intelligence - Upload STIX Objects** action (the current upload API; the older upload
   indicators API is legacy):
   - `id` and `pattern` are exactly those of the Privara Unmask STIX report, so importing the same C2
     twice updates one indicator instead of creating two.
   - `name` is the defanged C2 (`Privara Unmask C2: hxxp://203.0.113[.]7/gate.php`), `description`
     gives the malware family, liveness, where the C2 was found, the sample's SHA-256 and the analysis
     link.
   - `labels` (shown as Tags): `privara-unmask`, `android-c2`, `liveness-live|unreachable|unknown`
     and the malware family.
   - `confidence` is Privara Unmask's confidence (0 to 100); `valid_until` is `ValidityDays` (default
     90) after the analysis, or `UnreachableValidityDays` (default 30) when the C2 was unreachable at
     the check.
   - `kill_chain_phases`: MITRE ATT&CK command-and-control. `created_by_ref`: a "Privara Unmask (TAJ
     APPS)" identity, uploaded with each batch.
5. When `ImportSampleHashes` is true (default), also imports each sample's SHA-256 as a file
   indicator (valid `SampleValidityDays`, default 365), so the built-in threat intelligence rules for
   file hashes can find the sample on your devices long after the 14 days the analytics rules look back.
6. Fails the run, with the reason, when the Unmask API or the upload fails or rejects objects.

Indicators appear on the **Threat intelligence** page and in `ThreatIntelIndicators` with
`SourceSystem == "Privara Unmask"`, where the built-in **Threat Intelligence** solution rules (for
example "TI map IP entity to Network Session Events") match them against your logs.

The playbook only reads from Privara Unmask: it never submits samples and never causes a charge.

## Prerequisites

- A Privara Unmask account and an Unmask API key with the **read** scope, created at
  <https://app.tajapps.com/dashboard/unmask/api>.
- An Azure Key Vault (Azure RBAC permission model) with the key stored as a secret (default name
  `PrivaraUnmaskApiKey`); store the key itself (`pvu_...`), without `Bearer`.
- The **Threat Intelligence** solution installed from the Content hub.

## Deploy

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FPrivara%2520Unmask%2FPlaybooks%2FPrivaraUnmask-ImportC2ToThreatIntelligence%2Fazuredeploy.json)
[![Deploy to Azure Gov](https://aka.ms/deploytoazuregovbutton)](https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FPrivara%2520Unmask%2FPlaybooks%2FPrivaraUnmask-ImportC2ToThreatIntelligence%2Fazuredeploy.json)

| Parameter | Description |
|---|---|
| `PlaybookName` | Default `PrivaraUnmask-ImportC2ToThreatIntelligence`. |
| `KeyVaultName`, `KeyVaultSecretName` | Where the Unmask API key is stored. |
| `UnmaskApiBaseUrl` | Default `https://unmask-api.tajapps.com/api/unmask/v1`. |
| `WorkspaceName`, `WorkspaceResourceGroup` | The Microsoft Sentinel workspace to import into. |
| `LookBackHours` | First run only. Default 24, up to 2160 (90 days). |
| `ValidityDays`, `UnreachableValidityDays` | Indicator lifetime after the analysis. Defaults 90 and 30. |
| `ImportSampleHashes`, `SampleValidityDays` | Also import sample SHA-256 indicators. Defaults `true` and 365. |

## After deployment

1. On the **Key Vault**: give the playbook's managed identity **Key Vault Secrets User**. If the vault uses access policies instead of Azure RBAC, add an access policy for the same managed identity with the secret permission **Get**.

*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to Privara Unmask](../solutions/privara-unmask.md)

