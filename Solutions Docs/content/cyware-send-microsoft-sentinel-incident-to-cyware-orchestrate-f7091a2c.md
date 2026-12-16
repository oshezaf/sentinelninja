# Send Microsoft Sentinel Incident To Cyware Orchestrate

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Send Microsoft Sentinel Incident To Cyware Orchestrate

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [Cyware](../solutions/cyware.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyware/Playbooks/Send_Incident_To_Cyware_Orchestrate/azuredeploy.json) |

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
| HTTP | POST | `@{parameters('COWebHookURL')}` | — |

</details>

## Additional Documentation

> 📄 *Source: [Send_Incident_To_Cyware_Orchestrate/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyware/Playbooks/Send_Incident_To_Cyware_Orchestrate/readme.md)*

# Send Incident to Cyware Orchestrate

This Azure Logic App template is designed to integrate Microsoft Sentinel incidents with Cyware Orchestrate, enabling automated incident response actions. When an Microsoft Sentinel alert triggers, this Logic App automatically sends the incident details to Cyware Orchestrate.

## Prerequisites

Before deploying this template, you should have:

1. An Azure account with active subscriptions.
2. Microsoft Sentinel setup in your Azure environment.
3. Access to Cyware Orchestrate and a configured Webhook URL for incident intake.

## Deployment Guide

This guide provides instructions on manually deploying the Logic App using Azure Portal and via Azure CLI.

### Azure Portal

1. **Download Templates:** Download the `azuredeploy.json` and `azuredeploy.parameters.json` files from this repository.
2. **Open Azure Portal:** Log in to your Azure Portal.
3. **Create a Resource:** Go to "Create a resource" > "Template deployment (deploy using custom templates)".
4. **Load the Template:** Upload or paste the content of `azuredeploy.json` file.
5. **Customize Parameters:** Fill in the parameters accordingly. The `azuredeploy.parameters.json` file can help provide the structure required.
6. **Review + create:** After validating the template and parameters, proceed to create the Logic App.

### Azure CLI

To deploy using Azure CLI, ensure you have Azure CLI installed and configured. Then run the following command:

```bash
az deployment group create --resource-group <YourResourceGroupName> --template-file ./azuredeploy.json --parameters @azuredeploy.parameters.json
```

Replace `<YourResourceGroupName>` with the name of your Azure resource group.

## Configuration

After deployment, ensure to configure the following parameters appropriately:

- `LogicAppLocation`: The location of your Logic App instance.
- `COWebHookURL`: The Webhook URL provided by Cyware Orchestrate for incident intake.
- `connections_azuresentinel_connectionId`: The connection string for Microsoft Sentinel. This requires creating a connection resource in your Azure environment.

Refer to the `azuredeploy.parameters.json` as an example. Ensure to replace the placeholders with actual values relevant to your setup.

## Usage

Once deployed and configured, the Logic App listens for Microsoft Sentinel alerts based on the triggers defined in the `azuredeploy.json`. When an alert triggers, it automatically sends the incident details to the specified Cyware Orchestrate Webhook URL for further action.

## Internal Workings

This logic app is designed to trigger on Microsoft Sentinel Incident Creation.

Once the rule is triggered, the logic app begins to restructure the payload  body to enable easy actioning on Cyware Orchestrate.

![Data Reformatting](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyware/Playbooks/Send_Incident_To_Cyware_Orchestrate/images/Microsoft%2520Sentinel%2520-%2520Configure%2520Data%2520Transformations.png%20%22Data%20Reformatting%22)

This reformatted payload is forwarded to the Cyware Orchestrate Webhook URL, that is taken from the variable defined

![Send to Cyware Orchestrate](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyware/Playbooks/Send_Incident_To_Cyware_Orchestrate/images/Microsoft%2520Sentinel%2520-%2520Send%2520Data%2520To%2520Cyware%2520Orcehstrate.png%20%22Send%20to%20Cyware%20Orchestrate%22)

## Customization

You can customize the Logic App workflow by editing the `azuredeploy.json` definition, tailoring actions, and triggers to specific needs.

## Troubleshooting

- Ensure all connections are authenticated and accessible by the Logic App.
- Verify that the Webhook URL from Cyware Orchestrate is correct and accepting requests.

## Contributing

If you have suggestions or improvements, feel free to fork this repository and submit a pull request!

## License

MIT LICENSE

Copyright (c) <2024> <Cyware Labs, inc.>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice (including the next paragraph) shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL CYWARE LABS, INC. OR ITS AFFILIATES BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to Cyware](../solutions/cyware.md)

