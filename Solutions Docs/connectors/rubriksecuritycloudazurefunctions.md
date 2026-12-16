# 🚫 [DEPRECATED] Rubrik Security Cloud data connector

> 🚫 **Deprecated:** This connector has been deprecated and may be removed in future versions.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/rubrikLogo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `RubrikSecurityCloudAzureFunctions` |
| **Publisher** | Rubrik, Inc |
| **Used in Solutions** | [RubrikSecurityCloud](../solutions/rubriksecuritycloud.md) |
| **Collection Method** | [Azure Function](../methods/azure-function.md) |
| **Connector Definition Files** | [RubrikWebhookEvents_FunctionApp.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/RubrikSecurityCloud/Data%20Connectors/RubrikWebhookEvents/RubrikWebhookEvents_FunctionApp.json) |
| **Ingestion API** | [Log Ingestion API](../methods/log-ingestion-api.md) — *Sibling ARM template declares DCR / Log Ingestion API resources* |
| **Custom Log V1 Tables** | Yes 🔶 — ingests into tables with type-suffixed columns |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#rubrik-security-cloud-data-connector-using-azure-functions) |

The Rubrik Security Cloud data connector enables security operations teams to integrate insights from Rubrik's Data Observability services into Microsoft Sentinel. The insights include identification of anomalous filesystem behavior associated with ransomware and mass deletion, assess the blast radius of a ransomware attack, and sensitive data operators to prioritize and more rapidly investigate potential incidents.



<p><span style='color:red; font-weight:bold;'>NOTE</span>: This data connector has been deprecated, consider moving to the <b>Rubrik Security Cloud Security Events (Push)</b> CCF data connector available in this solution, which replaces ingestion via the <a href='https://learn.microsoft.com/en-us/azure/azure-monitor/logs/custom-logs-migrate' style='color:#1890F1;'>deprecated HTTP Data Collector API</a>.</p>

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`Rubrik_Anomaly_Data_CL`](../tables/rubrik-anomaly-data-cl.md) 🔶 | ✓ | ✓ | ✓ |
| [`Rubrik_Events_Data_CL`](../tables/rubrik-events-data-cl.md) 🔶 | ✓ | ✓ | ✓ |
| [`Rubrik_Ransomware_Data_CL`](../tables/rubrik-ransomware-data-cl.md) 🔶 | ✓ | ✓ | ✓ |
| [`Rubrik_ThreatHunt_Data_CL`](../tables/rubrik-threathunt-data-cl.md) 🔶 | ✓ | ✓ | ✓ |
| [`Rubrik_Violation_Data_CL`](../tables/rubrik-violation-data-cl.md) 🔶 | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): read and write permissions on the workspace are required.
- **Keys** (Workspace): read permissions to shared keys for the workspace are required. [See the documentation to learn more about workspace keys](https://docs.microsoft.com/azure/azure-monitor/platform/agent-windows#obtain-workspace-id-and-key).

**Custom Permissions:**
- **Microsoft.Web/sites permissions**: Read and write permissions to Azure Functions to create a Function App is required. [See the documentation to learn more about Azure Functions](https://docs.microsoft.com/azure/azure-functions/).

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

>**NOTE:** This connector uses Azure Functions to connect to the Rubrik webhook which push its logs into Microsoft Sentinel. This might result in additional data ingestion costs. Check the [Azure Functions pricing page](https://azure.microsoft.com/pricing/details/functions/) for details.

>**(Optional Step)** Securely store workspace and API authorization key(s) or token(s) in Azure Key Vault. Azure Key Vault provides a secure mechanism to store and retrieve key values. [Follow these instructions](https://docs.microsoft.com/azure/app-service/app-service-key-vault-references) to use Azure Key Vault with an Azure Function App.

**STEP 1 - Choose ONE from the following two deployment options to deploy the connector and the associated Azure Function**

>**IMPORTANT:** This connector uses the Azure Monitor Log Ingestion API. Authentication uses the Function App's System-Assigned Managed Identity, which the ARM template grants the Monitoring Metrics Publisher role on the Data Collection Rules. No shared workspace key is required. The Data Collection Endpoint and Data Collection Rule immutable IDs are created and wired automatically by the ARM template.

**2. Option 1 - Azure Resource Manager (ARM) Template**

Use this method for automated deployment of the Rubrik connector.

1. Click the **Deploy to Azure** (Commercial) or **Deploy to Azure Gov** button below.

	[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://aka.ms/sentinel-RubrikWebhookEvents-azuredeploy)
	[![Deploy To Azure Gov](https://aka.ms/deploytoazuregovernbutton)](https://aka.ms/sentinel-RubrikWebhookEvents-azuredeploy-gov)
2. Select the preferred **Subscription**, **Resource Group** and **Location**.
3. Enter the below information:
		Function Name
		Workspace Resource ID
		Location
		AnomaliesTableName
		RansomwareAnalysisTableName
		ThreatHuntsTableName
		EventsTableName
		ViolationTableName
		RubrikInstanceUrl
		RubrikClientId
		RubrikClientSecret
		LogLevel

4. Mark the checkbox labeled **I agree to the terms and conditions stated above**.
5. Click **Purchase** to deploy.

**3. Option 2 - Manual Deployment of Azure Functions**

Use the following step-by-step instructions to deploy the Rubrik Microsoft Sentinel data connector manually with Azure Functions (Deployment via Visual Studio Code).

**1. Deploy a Function App**

> **NOTE:** You will need to [prepare VS code](https://docs.microsoft.com/azure/azure-functions/functions-create-first-function-python#prerequisites) for Azure function development.

1. Download the [Azure Function App](https://aka.ms/sentinel-RubrikDataConnector-functionapp) file. Extract archive to your local development computer.
2. Start VS Code. Choose File in the main menu and select Open Folder.
3. Select the top level folder from extracted files.
4. Choose the Azure icon in the Activity bar, then in the **Azure: Functions** area, choose the **Deploy to function app** button.
If you aren't already signed in, choose the Azure icon in the Activity bar, then in the **Azure: Functions** area, choose **Sign in to Azure**
If you're already signed in, go to the next step.
5. Provide the following information at the prompts:

	a. **Select folder:** Choose a folder from your workspace or browse to one that contains your function app.

	b. **Select Subscription:** Choose the subscription to use.

	c. Select **Create new Function App in Azure** (Don't choose the Advanced option)

	d. **Enter a globally unique name for the function app:** Type a name that is valid in a URL path. The name you type is validated to make sure that it's unique in Azure Functions. (e.g. RubrikXXXXX).

	e. **Select a runtime:** Choose Python 3.12.

	f. Select a location for new resources. For better performance and lower costs choose the same [region](https://azure.microsoft.com/regions/) where Microsoft Sentinel is located.

6. Deployment will begin. A notification is displayed after your function app is created and the deployment package is applied.
7. Go to Azure Portal for the Function App configuration.

**2. Configure the Function App**

1. In the Function App, select the Function App Name and select **Configuration**.
2. In the **Application settings** tab, select **+ New application setting**.
3. Add each of the following application settings individually, with their respective values (case-sensitive):
		WorkspaceResourceId
		Location
		AnomaliesTableName
		RansomwareAnalysisTableName
		ThreatHuntsTableName
		EventsTableName
		ViolationTableName
		AZURE_DATA_COLLECTION_ENDPOINT
		DCR_WEBHOOK_RULE_ID
		DCR_EVENTS_RULE_ID
		SCOPE
		RubrikInstanceUrl
		RubrikClientId
		RubrikClientSecret
		LogLevel
 - For Azure Government, set SCOPE to https://monitor.azure.us/.default and use the Gov Data Collection Endpoint.
 - This connector authenticates using the Function App's System-Assigned Managed Identity, which is granted the Monitoring Metrics Publisher role on the Data Collection Rules by the ARM template.
 - RubrikInstanceUrl / RubrikClientId / RubrikClientSecret are the Rubrik Security Cloud service-account credentials used only by the Violation classification hit-count gate.
4. Once all application settings have been entered, click **Save**.

**Post Deployment steps**

**7. 1) Get the Function app endpoint**

1. Go to Azure function Overview page and Click on **"Functions"** tab.
2. Click on the function called **"RubrikHttpStarter"**.
3. Go to **"GetFunctionurl"** and copy the function url.

**8. 2) Add a webhook in RubrikSecurityCloud to send data to Microsoft Sentinel.**

Follow the Rubrik User Guide instructions to [Add a Webhook](https://docs.rubrik.com/en-us/saas/saas/common/adding_webhook.html) to begin receiving event information  
 1. Select the Microsoft Sentinel as the webhook Provider 
 2. Enter the desired Webhook name 
 3. Enter the URL part from copied Function-url as the webhook URL endpoint and replace **{functionname}**  with **"RubrikAnomalyOrchestrator"**, for the Rubrik Microsoft Sentinel Solution 
 4. Select the EventType as Anomaly 
 5. Select the following severity levels: Critical, Warning, Informational 
 6. Choose multiple log types, if desired, when running **"RubrikEventsOrchestrator"** 
 7. Repeat the same steps to add webhooks for Anomaly Detection Analysis, Threat Hunt, Other Events and Violation.
   

 NOTE: while adding webhooks for Anomaly Detection Analysis, Threat Hunt, Other Events and Violation, replace **{functionname}**  with **"RubrikRansomwareOrchestrator"**, **"RubrikThreatHuntOrchestrator"**, **"RubrikEventsOrchestrator"** and **"RubrikViolationOrchestrator"** respectively in copied function-url.

 NOTE: For Violation (classification) events, **"RubrikViolationOrchestrator"** applies a hit-count gate: classification-results events are ingested only when Rubrik Security Cloud reports policy hits > 0. This gate uses the **RubrikInstanceUrl**, **RubrikClientId**, and **RubrikClientSecret** application settings configured in Step 2.

*Now we are done with the rubrik Webhook configuration. Once the webhook events triggered , you should be able to see the Anomaly, Anomaly Detection Analysis, Threat Hunt events, Other Events and Violation events from the Rubrik into respective LogAnalytics workspace table called "Rubrik_Anomaly_Data_CL", "Rubrik_Ransomware_Data_CL", "Rubrik_ThreatHunt_Data_CL", "Rubrik_Events_Data_CL", and "Rubrik_Violation_Data_CL".*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

