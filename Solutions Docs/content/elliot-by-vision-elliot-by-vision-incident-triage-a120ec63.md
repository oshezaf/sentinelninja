# Elliot by Vision - Incident Triage

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Runs on incident creation (or manually from an incident). Sends the incident to Elliot, Vision's AI analyst, for a triage verdict (True Positive / False Positive / Needs Review with confidence and explanation) and, in parallel, pulls the Vision intelligence profile of every public IP and domain entity. Posts one comment on the incident: Elliot's verdict, the infrastructure assessment, recommended next step, coverage, infrastructure role and risk evidence per entity, and a link to the incident in

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [Elliot by Vision](../solutions/elliot-by-vision.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Elliot%20by%20Vision/Playbooks/Elliot-Triage/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Logic App Connectors

This playbook uses **2** Logic App connectors / built-in actions:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 3 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 25 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Entities_-_Get_IPs | post | `/entities/ip` | — |
| Entities_-_Get_DNS | post | `/entities/dnsresolution` | — |
| Update_incident_-_Severity | put | `/Incidents` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| HTTP_Get_Current_Incident | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Get_Incident_Entities | POST | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}/entities?api-version=2024-03-01` | — |
| HTTP_Get_Watchlist_Items_More | GET | `@variables('WatchlistNext')` | — |
| HTTP_Get_Watchlist_Items | GET | `@{parameters('ArmBaseUrl')}@{substring(triggerBody()?['object']?['id'], 0, indexOf(triggerBody()?['object']?['id'], '/incidents/'))}/watchlists/VisionInfrastructureContext/watchlistItems?api-version=2024-03-01` | — |
| HTTP_Get_IP_Profile | GET | `@{parameters('VisionBaseUrl')}/ip/@{encodeUriComponent(toLower(trim(items('For_each_IP')?['Address'])))}` | — |
| HTTP_Get_Domain_Profile | GET | `@{parameters('VisionBaseUrl')}/domain/@{encodeUriComponent(items('For_each_Domain')?['DomainName'])}` | — |
| HTTP_Get_Comments_For_Triage | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}/comments?api-version=2024-03-01` | — |
| HTTP_Elliot_Triage | POST | `@{parameters('VisionBaseUrl')}/elliot/triage?platform=ms_sentinel` | — |
| HTTP_Publish_Assessment | POST | `@parameters('EvidenceIngestUrl')` | — |
| HTTP_Get_Existing_Comments | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}/comments?api-version=2024-03-01` | — |
| HTTP_Get_Incident_Pre_Comment | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Put_Comment | PUT | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}/comments/@{guid()}?api-version=2024-03-01` | — |
| HTTP_Get_Incident | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Put_Incident_Labels | PUT | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Get_Incident_Retry | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Put_Incident_Labels_Retry | PUT | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Get_Incident_Failed | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Put_Incident_Labels_Failed | PUT | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Get_Incident_Retry_Failed | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Put_Incident_Labels_Retry_Failed | PUT | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Get_Incident_Skipped | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Put_Incident_Labels_Skipped | PUT | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Get_Incident_Retry_Skipped | GET | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Put_Incident_Labels_Retry_Skipped | PUT | `@{parameters('ArmBaseUrl')}@{triggerBody()?['object']?['id']}?api-version=2024-03-01` | — |
| HTTP_Publish_Run | POST | `@parameters('EvidenceIngestUrl')` | — |

</details>

## Additional Documentation

> 📄 *Source: [Elliot-Triage/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Elliot%20by%20Vision/Playbooks/Elliot-Triage/readme.md)*

# Elliot-Triage

Sends every new Microsoft Sentinel incident to Elliot, Vision's AI analyst, for a triage verdict, labels the incident with the verdict and the infrastructure class behind it, and writes a dated assessment comment with an entity table and a link to the incident in Elliot.

## Quick Deployment

Set `SentinelWorkspaceName` to your workspace (in this playbook's resource group) and the template also grants the playbook's managed identity Microsoft Sentinel Responder on the workspace and creates the two automation rules that run the playbook: when an incident is created and when alerts are added to it.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FElliot%20by%20Vision%2FPlaybooks%2FElliot-Triage%2Fazuredeploy.json)
[![Deploy to Azure Gov](https://aka.ms/deploytoazuregovbutton)](https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FElliot%20by%20Vision%2FPlaybooks%2FElliot-Triage%2Fazuredeploy.json)

## Prerequisites

1. A Vision API key (https://www.vision.security). The key is stored as a secure workflow parameter; every call that carries it has secure inputs and outputs, so it never appears in run history.
2. A Microsoft Sentinel workspace and permission to assign roles on it (Owner or User Access Administrator) for the post-deployment steps.

## Post-deployment

1. Make sure Microsoft Sentinel may run playbooks in this resource group: Microsoft Sentinel > Settings > Playbook permissions (the Azure Security Insights service principal receives Microsoft Sentinel Automation Contributor).
2. Without `SentinelWorkspaceName` (or with `GrantSentinelResponder` false): grant the playbook's system-assigned managed identity the **Microsoft Sentinel Responder** role on the workspace, under the workspace's Access control (IAM), not the Logic App's; and create the automation rules yourself: **When incident is created**, action **Run playbook**, this playbook, plus a second rule on **When incident is updated** (alerts added).
3. Open a new incident: the labels (for example `Vision: C2 (Sliver)`, `Vision: True positive (high)`) and the Elliot comment appear within about a minute. In the Defender portal the comment is under Activities; in the Azure portal under Activity log.

## What the playbook writes

- Labels: one verdict label `Vision: <True positive | False positive | Needs review> (<low | moderate | high>)` and up to two infrastructure class labels with the real name: `Vision: C2 (Sliver)`, `Vision: Exploit attempts (<CVE or product>)`, `Vision: Noisy scanner (<scanner>)`, `Vision: Scanner`, `Vision: Tor exit`, `Vision: Anonymizer (<vendor>)`, `Vision: Residential proxy (<provider>)`, `Vision: Datacenter proxy (<vendor>)`, `Vision: Halo (<owner>)`, `Vision: High-risk (<owner>)`, `Vision: High-risk domain`, `Vision: Approved exception`. When nothing can be assessed: `Vision: Nothing to assess`; when Elliot cannot be reached: `Vision: Elliot unavailable`.
- Identity data is reduced before the triage request (masking has limits, see the install guide): identity entities (Account, Mailbox, MailMessage, SubmissionMail) are sent without names, UPNs, e-mail addresses or directory ids and carry a stable reference instead; the owner is reduced to "assigned", comment authors to "analyst" / "automation"; every identity value the incident knows is masked wherever it appears in the request, as written, in lower case and in upper case (a value with quotes, backslashes or line breaks included). The masking works inside the text values of the request only: each value that contains an identity is decoded, the identity replaced and the value encoded again, so field names, numbers, booleans and the structure of the request are never changed. Limits: up to 150 identities per incident, values of 4 or more characters; plain numbers are left alone.
- One comment per run (incident created, alerts added, manual Run playbook), each a dated assessment that stays on the incident: the verdict and confidence, Elliot's explanation, a table with one row per public IP or domain entity (entity, class, risk, owner, role and observation dates), the local outcome and the next step, and **Open in Elliot** (the incident in Elliot, by its Microsoft Sentinel incident id). Re-assessments see the earlier assessments, so the comments form a timeline. The playbook never closes an incident and never changes severity unless `ChangeSeverity` is set to true.
- Eight incidents are assessed at a time per workspace; a larger burst queues (up to 100 waiting) and is worked through at that rate.

## Parameters

| Parameter | Default | Notes |
|---|---|---|
| `PlaybookName` | `Elliot-Triage` | the comment author reads "playbook - Elliot-Triage" |
| `VisionApiKey` | - | securestring |

*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to Elliot by Vision](../solutions/elliot-by-vision.md)

