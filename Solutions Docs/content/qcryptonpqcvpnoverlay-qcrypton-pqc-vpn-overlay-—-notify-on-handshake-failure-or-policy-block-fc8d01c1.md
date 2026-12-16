# QCrypton PQC VPN Overlay — notify on handshake failure or policy block

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Logic App playbook: on Microsoft Sentinel incident trigger, post a card to a Microsoft Teams channel summarizing the PQC VPN Overlay alert (handshake failure, policy block, or classical fallback).

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [QCryptonPQCVPNOverlay](../solutions/qcryptonpqcvpnoverlay.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCVPNOverlay/Playbooks/QCryptonPQCVPNOverlay-Notify/azuredeploy.json) |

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

> 📄 *Source: [QCryptonPQCVPNOverlay-Notify/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/QCryptonPQCVPNOverlay/Playbooks/QCryptonPQCVPNOverlay-Notify/readme.md)*

# QCryptonPQCVPNOverlay-Notify

## Summary

This playbook posts a notification to a Microsoft Teams channel when a Microsoft Sentinel incident is created from a QCrypton PQC VPN Overlay analytic rule (handshake failure, policy block, or classical fallback).

### Prerequisites

1. A Microsoft Teams team and channel where notifications should be posted.
2. The Teams Group ID and Channel ID for the target channel.

### Deployment instructions

1. Click the **Deploy to Azure** button below to launch the ARM template deployment wizard.
2. Fill in the required parameters:
   - **PlaybookName**: Name of the Logic App (default: `QCryptonPQCVPNOverlay-Notify`)
   - **TeamsGroupId**: The target Teams group (team) ID
   - **TeamsChannelId**: The target Teams channel ID

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FQCryptonPQCVPNOverlay%2Fpqc-vpn-overlay%2Fsentinel-solution%2FPlaybooks%2FQCryptonPQCVPNOverlay-Notify%2Fazuredeploy.json)

### Post-deployment instructions

#### a. Authorize connections

Once deployment is complete, authorize each API connection:

1. Navigate to the Logic App in the Azure Portal.
2. Click **API connections** in the left menu.
3. For each connection (Azure Sentinel, Teams):
   - Click the connection resource
   - Click **Edit API connection**
   - Click **Authorize**
   - Sign in and click **Save**

#### b. Configure automation in Microsoft Sentinel

1. In Microsoft Sentinel, go to **Automation**.
2. Create an automation rule that triggers this playbook when an incident is created from one of the PQC VPN Overlay analytic rules.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to QCryptonPQCVPNOverlay](../solutions/qcryptonpqcvpnoverlay.md)

