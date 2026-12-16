# QCrypton PQC Scanner Agent — notify on vulnerable appliance finding

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Logic App playbook: on Sentinel incident trigger, post a card to a Microsoft Teams channel summarizing the quantum-vulnerable appliance or internal endpoint finding.

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [QCryptonPQCScannerAgent](../solutions/qcryptonpqcscanneragent.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCScannerAgent/Playbooks/QCryptonPQCScannerAgent-Notify/azuredeploy.json) |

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
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 0 |
| [`teams`](../logic-apps/managed-teams.md) | Managed | 1 | 1 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`teams`](../logic-apps/managed-teams.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Post_message_to_Teams | post | `/v3/beta/teams/@{encodeURIComponent(parameters('TeamsGroupId'))}/channels/@{encodeURIComponent(parameters('TeamsChannelId'))}/messages` | — |

</details>

## Additional Documentation

> 📄 *Source: [QCryptonPQCScannerAgent-Notify/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCScannerAgent/Playbooks/QCryptonPQCScannerAgent-Notify/readme.md)*

# QCryptonPQCScannerAgent-Notify

## Overview

This playbook posts a notification card to a Microsoft Teams channel when a Microsoft Sentinel incident is created by one of the QCrypton PQC Scanner Agent analytic rules. The card includes the incident title, severity, and a direct link to the incident in the Sentinel portal.

## Prerequisites

- A Microsoft Teams team and channel where notifications should be posted.
- The Teams Group ID and Channel ID for the target channel (obtainable from the Teams admin center or the Microsoft Graph API).
- The Logic App managed identity must be granted the **Microsoft Sentinel Responder** role on the resource group containing the Sentinel workspace.

## Post-Deployment Instructions

1. After deployment, open the Logic App in the Azure portal.
2. Authorize the **Teams** API connection in the Logic App designer.
3. The **Azure Sentinel** connection uses managed identity and does not require manual authorization.

## Deploy the Playbook

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FQCryptonPQCScannerAgent%2FPlaybooks%2FQCryptonPQCScannerAgent-Notify%2Fazuredeploy.json)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to QCryptonPQCScannerAgent](../solutions/qcryptonpqcscanneragent.md)

