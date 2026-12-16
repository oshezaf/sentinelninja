# Lookout-DeviceCompliance-Remediation

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

When a device compliance or security posture degradation incident is created in Microsoft Sentinel by Lookout, this playbook enriches the incident with a detailed comment covering compliance status, device details, MDM integration context, and recommended remediation steps for the analyst.

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [Lookout](../solutions/lookout.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Lookout/Playbooks/Lookout-DeviceCompliance-Remediation/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Logic App Connectors

This playbook uses **1** Logic App connector / built-in action:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 3 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Entities_-_Get_Accounts | post | `/entities/account` | — |
| Entities_-_Get_Hosts | post | `/entities/host` | — |
| Add_compliance_incident_comment | post | `/Incidents/Comment` | — |

</details>

## Additional Documentation

> 📄 *Source: [Lookout-DeviceCompliance-Remediation/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Lookout/Playbooks/Lookout-DeviceCompliance-Remediation/readme.md)*

## Overview

This playbook triggers automatically when Microsoft Sentinel creates an incident from the **Lookout - Device Compliance and Security Status Changes (v2)** analytic rule. It performs three automated actions:

1. **SOC Notification** — Posts a Teams message to the SOC channel with full compliance context: security posture, compliance status, compliance reason, risk score, device platform, MDM integration status, and a link to the Sentinel incident.
2. **Device Owner Remediation Email** — Sends a clear, step-by-step remediation email to the device owner guiding them through restoring compliance: update the OS, ensure Lookout for Work is updated, resolve active threats in the Lookout app, and re-check in. Includes information about corporate resource access impact.
3. **Incident Enrichment** — Adds a structured comment to the incident with full device posture details, MDM integration status, Lookout SDK version, and recommended analyst next steps based on the compliance reason (e.g., no recent check-in may indicate a lost device).

## Analytic Rules Supported

| Rule | Severity |
|---|---|
| Lookout - Device Compliance and Security Status Changes (v2) | Medium |

## Prerequisites

1. A Microsoft Teams team and channel configured for SOC security alerts.
2. A Microsoft 365 / Office 365 account authorized to send email.
3. The playbook managed identity must be granted the **Microsoft Sentinel Responder** role on the Log Analytics workspace.

## Deployment

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FLookout%2FPlaybooks%2FLookout-DeviceCompliance-Remediation%2Fazuredeploy.json)

### Deployment Parameters

| Parameter | Required | Description |
|---|---|---|
| PlaybookName | No | Name of the Logic App (default: `Lookout-DeviceCompliance-Remediation`) |
| TeamsGroupId | Yes | Microsoft Teams Group (Team) ID for SOC notifications |
| TeamsChannelId | Yes | Microsoft Teams Channel ID for SOC notifications |

**Finding your Teams IDs:** In Microsoft Teams, right-click the channel → **Get link to channel**. The URL contains both `groupId` and the channel ID.

## Post-Deployment Configuration

### Step 1 — Authorize API Connections

After deployment, navigate to the resource group in the Azure portal and authorize the API connections:

1. Open the **teams-Lookout-DeviceCompliance-Remediation** connection → **Edit API connection** → **Authorize** → **Save**.
2. Open the **office365-Lookout-DeviceCompliance-Remediation** connection → **Edit API connection** → **Authorize** → **Save**.

### Step 2 — Assign Sentinel Responder Role

1. Navigate to your **Microsoft Sentinel** workspace → **Settings** → **Workspace settings**.
2. Select **Access control (IAM)** → **Add role assignment**.
3. Role: **Microsoft Sentinel Responder**.
4. Assign to: the Logic App's managed identity (`Lookout-DeviceCompliance-Remediation`).

### Step 3 — Create Automation Rule

1. In **Microsoft Sentinel**, go to **Automation** → **+ Create** → **Automation rule**.
2. Configure:
   - **Trigger**: When incident is created
   - **Conditions**: Analytics rule name — Contains — `Lookout - Device Compliance and Security Status`
   - **Actions**: Run playbook → `Lookout-DeviceCompliance-Remediation`
3. Save the automation rule.

## Permissions Summary

| Connection | Auth Method | Permission Required |
|---|---|---|
| Microsoft Sentinel | Managed Identity | Microsoft Sentinel Responder |
| Microsoft Teams | User Account | Channel Post Messages |
| Office 365 | User Account | Send Email |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to Lookout](../solutions/lookout.md)

