# SilentPush-DomainExportEnrichment-Full

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Silent Push domains export with enrichment and TI upload. Flow: Every 24 hours -> Export (needs user input) -> Enrich -> Upload TI

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [SilentPush](../solutions/silentpush.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SilentPush/Playbooks/SilentPush-DomainExportEnrichment-Full/azuredeploy.json) |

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
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 1 |
| [`silentpushcustomconnector`](../logic-apps/managed-silentpushcustomconnector.md) | Managed | 0 | 2 |
| [`SilentPush-API`](../logic-apps/custom-silentpush-api.md) | Custom | 1 | 0 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 1 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Upload_TI_Batch | post | `[concat('/V2/ThreatIntelligence/', reference(resourceId('Microsoft.OperationalInsights/workspaces', parameters('WorkspaceName')), '2025-07-01').customerId, '/UploadIndicators/')]` | — |

#### [`silentpushcustomconnector`](../logic-apps/managed-silentpushcustomconnector.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Export_Domains | get | `/api/v1/export/@{encodeURIComponent('')}/@{encodeURIComponent('')}/` | — |
| Bulk_Enrich_Domains | post | `/api/v1/enrich/domain/bulk/` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Follow_Redirect | GET | `@outputs('Extract_Location')` | — |

</details>

## Additional Documentation

> 📄 *Source: [SilentPush-DomainExportEnrichment-Full/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SilentPush/Playbooks/SilentPush-DomainExportEnrichment-Full/readme.md)*

## Summary

Runs every 24 hours, downloads a Silent Push export of domains that you choose, bulk-enriches the domains in batches of 100 and uploads them to Microsoft Sentinel Threat Intelligence as STIX indicators (Upload Indicators API).

```mermaid
flowchart LR
    A["Every 24 hours"] --> B["Export (needs user input)<br/>download the chosen<br/>Silent Push export"]
    B --> C["Enrich<br/>bulk-enrich in<br/>batches of 100"]
    C --> D["Upload TI<br/>send STIX indicators<br/>to Sentinel"]
```

### Prerequisites

1. A Silent Push API key ([sign up](https://app.silentpush.com)).
2. **Deploy the [Silent Push custom connector](../../Connector/SilentPushCustomConnector) first.** Installing the solution from Content Hub / Marketplace does **not** create it, and the connector does not appear under *Playbook templates*. Deploy it into the **same resource group** where you will create this playbook and keep its name as `SilentPush-API`. Otherwise *Create playbook* fails with "Connector 'SilentPush-API' not found". Deploy it here:

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSilentPush%2FConnector%2FSilentPushCustomConnector%2Fazuredeploy.json) [![Deploy to Azure Gov](https://aka.ms/deploytoazuregovernbutton)](https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSilentPush%2FConnector%2FSilentPushCustomConnector%2Fazuredeploy.json)

### Deployment instructions

1. Click **Deploy to Azure** below. This opens the ARM template deployment wizard.
2. Fill in the parameters:
    * **PlaybookName**: name of the playbook (default `SilentPush-DomainExportEnrichment-Full`).
    * **CustomConnectorName**: name of the Silent Push custom connector deployed as a prerequisite above (default `SilentPush-API`).
    * **WorkspaceName**: name of the Log Analytics workspace where Microsoft Sentinel is enabled (must be in the same resource group).

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSilentPush%2FPlaybooks%2FSilentPush-DomainExportEnrichment-Full%2Fazuredeploy.json) [![Deploy to Azure Gov](https://aka.ms/deploytoazuregovernbutton)](https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FSilentPush%2FPlaybooks%2FSilentPush-DomainExportEnrichment-Full%2Fazuredeploy.json)

### Post-deployment instructions

#### a. Authorize the Silent Push connection

The playbook deploys with an empty API key for the Silent Push connection.

1. Open the deployed Logic App and go to **API connections**.
2. Select the `<PlaybookName>` connection.
3. Go to **General > Edit API connection**.
4. Enter your Silent Push API key and click **Save**.

#### b. Microsoft Sentinel connection

The Microsoft Sentinel connection (`azuresentinel-<PlaybookName>`) uses the playbook's managed identity. The deployment grants it the **Microsoft Sentinel Contributor** role on the workspace, so the deploying user needs Owner or User Access Administrator rights on that workspace.

#### c. Choose the export to process

1. Open the playbook in the **Logic app designer** and select the **Export Domains** action.
2. Fill in **export_category** and **file_name** with the Silent Push export you want to process.
3. Click **Save**.

#### d. Enable the playbook

The playbook is deployed **Disabled**. Enable it once the connections are authorized and the export is set.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to SilentPush](../solutions/silentpush.md)

