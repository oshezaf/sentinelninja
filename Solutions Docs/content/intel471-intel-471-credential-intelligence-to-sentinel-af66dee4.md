# Intel 471 Credential Intelligence to Sentinel

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This playbook ingests compromised credentials from Intel 471's Verity 471 Credential Intelligence API into a custom Microsoft Sentinel table using the Azure Monitor Logs Ingestion API. Choose at deployment whether to pull unique credentials (default) or individual sightings - both land in the same table, tagged with a RecordType column, so the choice can be revisited without rebuilding anything. Rows carry the login, the monitored domain, password strength and complexity metadata, the credential

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [Intel471](../solutions/intel471.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Intel471/Playbooks/Intel471-ImportCredentialIntelToSentinel/azuredeploy.json) |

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
| [`azureblob`](../logic-apps/managed-azureblob.md) | Managed | 1 | 7 |
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 2 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 2 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azureblob`](../logic-apps/managed-azureblob.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| GetCursorFromBlob | get | `/v2/datasets/@{uriComponent(uriComponent(parameters('StorageAccountName')))}/files/@{uriComponent(uriComponent(parameters('StorageAccountContainerName'),'/',parameters('BlobNameCursor')))}/content` | — |
| CreateBlobForCursor | post | `/v2/datasets/@{uriComponent(uriComponent(parameters('StorageAccountName')))}/files` | — |
| GetFromDateFromBlob | get | `/v2/datasets/@{uriComponent(uriComponent(parameters('StorageAccountName')))}/files/@{uriComponent(uriComponent(parameters('StorageAccountContainerName'),'/',parameters('BlobNameFromDate')))}/content` | — |
| CreateBlobForFromDate | post | `/v2/datasets/@{uriComponent(uriComponent(parameters('StorageAccountName')))}/files` | — |
| StoreMigratedFromDate | put | `/v2/datasets/@{uriComponent(uriComponent(parameters('StorageAccountName')))}/files/@{uriComponent(uriComponent(parameters('StorageAccountContainerName'),'/',parameters('BlobNameFromDate')))}` | — |
| ResetCursorBlobForNewFilterSet | put | `/v2/datasets/@{uriComponent(uriComponent(parameters('StorageAccountName')))}/files/@{uriComponent(uriComponent(parameters('StorageAccountContainerName'),'/',parameters('BlobNameCursor')))}` | — |
| StoreCursor | put | `/v2/datasets/@{uriComponent(uriComponent(parameters('StorageAccountName')))}/files/@{uriComponent(uriComponent(parameters('StorageAccountContainerName'),'/',parameters('BlobNameCursor')))}` | — |

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| GetUsername | get | `/secrets/@{encodeURIComponent(parameters('UsernameSecretName'))}/value` | — |
| GetApiKey | get | `/secrets/@{encodeURIComponent(parameters('ApiKeySecretName'))}/value` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| HTTP | GET | `@parameters('ApiURI')` | — |
| PostToDcr | POST | `@{concat(parameters('DataCollectionEndpoint'), '/dataCollectionRules/', parameters('DcrImmutableId'), '/streams/', parameters('StreamName'), '?api-version=2023-01-01')}` | — |

</details>

## Additional Documentation

> 📄 *Source: [Intel471-ImportCredentialIntelToSentinel/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Intel471/Playbooks/Intel471-ImportCredentialIntelToSentinel/readme.md)*

# Intel 471 Credential Intelligence import to Sentinel

## Table of contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Getting your Intel 471 API credentials](#getting-your-intel-471-api-credentials)
4. [Choosing the source: credentials or occurrences](#choosing-the-source-credentials-or-occurrences)
    - [Which one for which job](#which-one-for-which-job)
    - [Do not run both](#do-not-run-both)
    - [Switching source later](#switching-source-later)
5. [What the template creates](#what-the-template-creates)
6. [Storage account requirements](#storage-account-requirements)
7. [Deployment instructions](#deployment-instructions)
8. [Post-deployment instructions](#post-deployment-instructions)
9. [Adding Verity API filters](#adding-verity-api-filters)
10. [How paging and the cursor work](#how-paging-and-the-cursor-work)
11. [Querying credential data in Sentinel](#querying-credential-data-in-sentinel)
    - [Grain-agnostic queries](#grain-agnostic-queries)
12. [Filtering by GIR](#filtering-by-gir)
13. [Table schema and data mapping](#table-schema-and-data-mapping)
14. [Volume and cost](#volume-and-cost)
15. [Troubleshooting](#troubleshooting)

## Overview

This playbook fetches compromised credentials from the Intel 471
[Verity 471 Credential Intelligence API](https://developer.intel471.com) and writes them into a custom Log
Analytics table, `Intel471Credentials_CL`, using the
[Azure Monitor Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview).

**Two sources are available**, selected with the `CredentialSource` dropdown at deployment:
**Credentials** (the default - one row per unique credential) or **Occurrences** (one row per sighting).
Both write to the same table, tagged with a `RecordType` column, so you can start with one and switch later
without rebuilding anything. See
[Choosing the source](#choosing-the-source-credentials-or-occurrences).

A row carries the login, the monitored domain that matched it, password strength and complexity metadata, the
credential sets it was found in, and - where the credential came from an information stealer rather than a
combination list - the malware family and the infected host that captured it.

**Plaintext passwords are not stored unless you opt in.** The `StorePlaintextPasswords` deployment parameter
is **off by default**; turn it on and the plaintext lands in the `PasswordPlain` column. Log Analytics has no
column-level access control, so anyone who can read the table can then read the passwords - decide with that in
mind. Password strength, length, entropy, score, weakness and per-character-class counts are always ingested,
which covers password-policy reporting and filtering without the plaintext.

Two things the setting does *not* do:

- **It cannot make the API return a plaintext password.** Intel 471 returns `password_plain` only when your
  account is entitled to plaintext for the credential's affiliation group (`my_employees`, `my_customers`,
  `third_parties`, `vip_emails`) - an account setting on the Intel 471 side, separate from having the group
  configured - and only when Intel 471 holds the plaintext for that credential. An empty `PasswordPlain` with
  the setting on is therefore normal, and a mix of filled and empty rows is expected.
- **It does not affect the run history.** Every step that handles credential records is marked secure, so the
  logic app's run history shows neither the API responses nor the mapped rows, whichever way the setting is.
  The trade-off is that a run cannot be debugged by reading its payloads - see
  [Troubleshooting](#troubleshooting).

This is a different shape of data from the companion
[Intel 471 Malware Intelligence playbook](../Intel471-ImportMalwareIntelligenceToSentinel/README.md).
Malware indicators are IOCs to match traffic against, so they go into Sentinel's built-in threat intelligence
tables. A compromised credential is an *observation about your own users*, not something to match network
traffic against, so it belongs in a log table you query and join against sign-in data.

[azuredeploy.json](azuredeploy.json) is an Azure Resource Manager template (ARM template) that builds
everything needed:

- **[Logic App](https://docs.microsoft.com/azure/sentinel/create-custom-connector#connect-with-logic-apps)**
  that pages through the Verity credential-occurrence stream on a schedule and posts the results.
- **Custom table** `Intel471Credentials_CL` in the Log Analytics workspace you nominate.
- **Data collection endpoint** (`dce-<PlaybookName>`) and **data collection rule** (`dcr-<PlaybookName>`) -
  the typed doorway into that table. Both are created next to the workspace: in its resource group and its
  region.
- Two connection objects, both authenticating with the logic app's system-assigned managed identity, so no
  credentials or keys are stored in them:
  - Logic app to Blob storage
  - Logic app to Key Vault


*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to Intel471](../solutions/intel471.md)

