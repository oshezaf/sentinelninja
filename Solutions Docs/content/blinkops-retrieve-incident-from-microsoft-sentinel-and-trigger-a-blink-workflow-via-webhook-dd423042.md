# Retrieve Incident from Microsoft Sentinel and Trigger a Blink Workflow via Webhook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Send a webhook request to a Blink workflow trigger whenever a new Incident is created in Microsoft Sentinel

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [BlinkOps](../solutions/blinkops.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/BlinkOps/Playbooks/Sentinel-Incident-Handler/azuredeploy.json) |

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
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 1 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Trigger_Blink_Workflow | POST | `@parameters('Blink-Webhook-Full-URL')` | — |

</details>

## Additional Documentation

> 📄 *Source: [Sentinel-Incident-Handler/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/BlinkOps/Playbooks/Sentinel-Incident-Handler/readme.md)*

# Blink-Sentinel-Incident-Trigger

## Summary

This playbook automatically triggers when a **Microsoft Sentinel incident is created or updated**, and sends a structured HTTPS POST request to **Blink**. The integration enables seamless coordination between Sentinel Incident and Blink automation workflows, allowing for rapid incident response, ticketing, notification dispatch, or any custom workflow configured in Blink.

<img src="https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/BlinkOps/Playbooks/Sentinel-Incident-Handler/playbook_screenshot.png" width="50%"/>

---

## Prerequisites

Before deploying this playbook, ensure the following prerequisites are completed:

1. Create an **Event-Based Workflow** in [Blink](https://docs.blinkops.com/docs/workflows/building-workflows/triggers/event-based-triggers/webhooks) that is configured to trigger via webhook.
<img src="https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/BlinkOps/Playbooks/Sentinel-Incident-Handler/Create_event_based_workflow.png" width="50%"/>

<img src="https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/BlinkOps/Playbooks/Sentinel-Incident-Handler/sentinel_webhook.png" width="50%"/>

2. Note down the following required value from Blink:
   - **Blink Webhook Full URL** – the full HTTPS endpoint URL to trigger your Blink workflow.

<img src="https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/BlinkOps/Playbooks/Sentinel-Incident-Handler/Configure_Sentinel_Webhook.png" width="50%"/>

---

## Deployment Instructions

To deploy the playbook into your Azure environment:

1. Click the **Deploy to Azure** button below to launch the ARM Template deployment wizard.
2. Provide the following required parameters:
   - `Playbook-Name`: Choose a clear and descriptive name for the Logic App (e.g., `Blink_Sentinel_Incident_Trigger`).
   - `Blink-Webhook-Full-URL`: Paste the full webhook URL from your Blink workflow.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)]()  
[![Deploy to Azure Gov](https://aka.ms/deploytoazuregovbutton)]()

---

## Post-Deployment Instructions

Once the playbook is deployed successfully, follow these steps to connect it with Microsoft Sentinel's automation rules:

### 1. Create Automation Rule for **Incident Created**

- Go to: **Microsoft Sentinel > Configuration > Automation**.
- Click **+ Create > Automation rule**.
- Fill in the following:
  - **Name**: e.g., `Notify Blink when new incident is created`.
  - **Trigger**: Select `When incident is created`.
  - **Conditions**: Leave default unless you want specific filters.
  - **Actions**: Choose `Run playbook`.
  - **Playbook**: Select your deployed playbook (e.g., `Blink_Sentinel_Incident_Trigger`).
- Click **Apply**.

### 2. Create Automation Rule for **Incident Updated**

- Repeat the same steps as above.
- For the **Trigger**, select `When incident is updated`.
- Click **Apply**.

---

## Support

For guidance on integrating Blink with other tools and services, visit the official [Blink Documentation](https://docs.blinkops.com/).

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to BlinkOps](../solutions/blinkops.md)

