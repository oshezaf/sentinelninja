# Cognyte Luminar Threat Intelligence

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/CognyteLuminar.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `CognyteLuminar` |
| **Publisher** | Cognyte Technologies Israel Ltd |
| **Used in Solutions** | [CognyteLuminar](../solutions/cognyteluminar.md) |
| **Collection Method** | [Azure Function (TI Upload API)](../methods/azure-function-ti-upload-api.md) |
| **Connector Definition Files** | [CognyteLuminar_FunctionApp.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CognyteLuminar/Data%20Connectors/CognyteLuminar_FunctionApp.json) |
| **Ingestion API** | [STIX 2.1 Upload Indicators API](../methods/stix-2.1-upload-indicators-api.md) — *Connector code references STIX 2.1 Upload Indicators API endpoint (matched 'api.ti.sentinel.azure.com')* |

The Cognyte Luminar connector pulls STIX 2.1 indicators of compromise and their threat context (threat actors, identities and relationships) from the Luminar IOCs and Cyber Feeds collections and uploads them to Microsoft Sentinel threat intelligence through the STIX objects upload API. Data lands in the ThreatIntelIndicators and ThreatIntelObjects tables.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | ✓ | ✓ | ✗ |
| [`ThreatIntelObjects`](../tables/threatintelobjects.md) | ✓ | ✓ | ✗ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): read and write permissions on the workspace are required.

**Custom Permissions:**
- **Microsoft Entra application**: An app registration (Application ID, Tenant ID, Client Secret) granted the **Microsoft Sentinel Contributor** role on the Log Analytics workspace. This is required by the [threat intelligence upload API](https://learn.microsoft.com/azure/sentinel/connect-threat-intelligence-upload-api).
- **Microsoft.Web/sites permissions**: Read and write permissions to Azure Functions to create a Function App is required. [See the documentation to learn more about Azure Functions](https://docs.microsoft.com/azure/azure-functions/).
- **Luminar API credentials**: **Luminar API Client ID**, **Luminar API Client Secret** and **Luminar API Account ID** are required. Contact luminar@cognyte.com for access.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

>**NOTE:** This connector uses Azure Functions to connect to the Cognyte Luminar TAXII API and upload STIX objects to Microsoft Sentinel threat intelligence (ThreatIntelIndicators and ThreatIntelObjects tables). This might result in additional costs for data ingestion and for Azure Functions and storage. Check the [Azure Functions pricing page](https://azure.microsoft.com/pricing/details/functions/) for details.

>**(Optional Step)** Securely store workspace and API authorization key(s) or token(s) in Azure Key Vault. Azure Key Vault provides a secure mechanism to store and retrieve key values. [Follow these instructions](https://docs.microsoft.com/azure/app-service/app-service-key-vault-references) to use Azure Key Vault with an Azure Function App.

**1. STEP 1 - Register a Microsoft Entra application and grant it access to the workspace**

1. In **Microsoft Entra ID > App registrations**, create a new registration and note the **Application (client) ID** and **Directory (tenant) ID**.
2. Under **Certificates & secrets**, create a client secret and copy its value.
3. Open the Log Analytics workspace used by Microsoft Sentinel, go to **Access control (IAM) > Add role assignment**, choose the **Microsoft Sentinel Contributor** role and assign it to the application.
4. Copy the **Workspace ID** below; it is required by the Function App.
- **Workspace ID**: `WorkspaceId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*

**2. STEP 2 - Option 1 - Azure Resource Manager (ARM) Template for Flex Consumption Plan**

Use this method for automated deployment of the data connector using an ARM Template.

1. Click the **Deploy to Azure** button below. 

	[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://aka.ms/sentinel-CognyteLuminar-azuredeployflex)
2. Select the preferred **Subscription**, **Resource Group** and **Location**. 
3. Enter the **Application ID**, **Tenant ID**, **Client Secret**, **Workspace ID**, **Luminar API Client ID**, **Luminar API Account ID**, **Luminar API Client Secret**, **Luminar Initial Fetch Date** and **TimeInterval**. Leave **Luminar Base URL**, **Luminar Collections**, **Default Indicator Validity Days**, **Default Confidence** and **TLP Level** at their defaults unless Cognyte advised otherwise.
4. Mark the checkbox labeled **I agree to the terms and conditions stated above**.
5. Click **Purchase** to deploy.

**3. STEP 2 - Option 2 - Azure Resource Manager (ARM) Template for Premium Plan**

Use this method for automated deployment of the data connector using an ARM Template.

1. Click the **Deploy to Azure** button below. 

	[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://aka.ms/sentinel-CognyteLuminar-azuredeploypremium)
2. Select the preferred **Subscription**, **Resource Group** and **Location**. 
3. Enter the **Application ID**, **Tenant ID**, **Client Secret**, **Workspace ID**, **Luminar API Client ID**, **Luminar API Account ID**, **Luminar API Client Secret**, **Luminar Initial Fetch Date** and **TimeInterval**. Leave **Luminar Base URL**, **Luminar Collections**, **Default Indicator Validity Days**, **Default Confidence** and **TLP Level** at their defaults unless Cognyte advised otherwise.
4. Mark the checkbox labeled **I agree to the terms and conditions stated above**.
5. Click **Purchase** to deploy.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

