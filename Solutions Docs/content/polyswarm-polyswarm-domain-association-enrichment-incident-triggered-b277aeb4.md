# PolySwarm - Domain Association Enrichment - Incident Triggered

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Takes every DNS resolution (domain) entity on a Microsoft Sentinel incident and asks PolySwarm which analysed artifacts have been observed in association with it, writing the association count and a sample of hashes back to the incident as a comment.

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [PolySwarm](../solutions/polyswarm.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Playbooks/PolySwarm-Enrich-Domain/incident-trigger/azuredeploy.json) |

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
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 2 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Entities_-_Get_DNS | post | `/entities/dnsresolution` | — |
| Add_enrichment_comment_to_incident | post | `/Incidents/Comment` | — |
| Add_enrichment_comment_to_incident_retry | post | `/Incidents/Comment` | — |
| Add_no_result_comment_to_incident | post | `/Incidents/Comment` | — |
| Add_no_result_comment_to_incident_retry | post | `/Incidents/Comment` | — |
| Add_key_retrieval_failed_comment_to_incident | post | `/Incidents/Comment` | — |
| Add_key_retrieval_failed_comment_to_incident_retry | post | `/Incidents/Comment` | — |

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_PolySwarm_API_Key | get | `[concat('/secrets/@{encodeURIComponent(''', parameters('KeyVaultSecretName'), ''')}/value')]` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Search_PolySwarm_ioc | GET | `@{parameters('PolySwarmApiBaseUrl')}/ioc/search` | — |
| Search_PolySwarm_host_verdict | GET | `@{parameters('PolySwarmApiBaseUrl')}/search/url` | — |

</details>

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to PolySwarm](../solutions/polyswarm.md)

