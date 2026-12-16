# ⚠️ Censys Supplier Risk (using Azure Functions)

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Censys.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `CensysSRRiskEventsFunction` |
| **Publisher** | Censys |
| **Used in Solutions** | [Censys Supplier Risk](../solutions/censys-supplier-risk.md) |
| **Collection Method** | [Azure Function](../methods/azure-function.md) |
| **Connector Definition Files** | [CensysSR_RiskEvents_FunctionApp.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Censys%20Supplier%20Risk/Data%20Connectors/CensysRiskEventsFunctionConnector/CensysSR_RiskEvents_FunctionApp.json) |
| **Ingestion API** | [Log Ingestion API](../methods/log-ingestion-api.md) — *Sibling ARM template declares DCR / Log Ingestion API resources* |

The Censys Supplier Risk data connector brings the Censys risk-events change feed (`/v1/supplychains/default/risk-events`) into Microsoft Sentinel using Azure Functions and the [Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview). The function runs on a schedule and remembers the `inserted_at` and `id` of the last event it ingested, so each run continues where the previous one stopped. Events are written to the table `CensysRiskEvents_CL` through a data collection endpoint and a data collection rule that the deployment template creates. Suppliers and risks can be selected by name; the connector keeps the supplier names and risk names with their ids in storage tables.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`CensysRiskEvents_CL`](../tables/censysriskevents-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): read and write permissions on the workspace are required.

**Custom Permissions:**
- **Microsoft.Web/sites permissions**: Read and write permissions to Azure Functions to create a Function App is required. [See the documentation to learn more about Azure Functions](https://docs.microsoft.com/azure/azure-functions/).
- **REST API Credentials/permissions**: A Censys personal access token and the Censys Organization ID are required. Users on Starter, Search, and Core plans need the API Access role. [Create a token](https://accounts.censys.io/settings/personal-access-tokens).
- **Microsoft Entra application**: An app registration with a client secret is required. Permission to create role assignments on the data collection rule (Owner or User Access Administrator) is required to give the application the Monitoring Metrics Publisher role.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

>**NOTE:** This connector uses Azure Functions to connect to the Censys API to pull risk events into Microsoft Sentinel using the [Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview). The deployment template creates the table CensysRiskEvents_CL, a data collection endpoint and a data collection rule in the workspace. A second function, CensysSRSuppliersAndRisks, keeps the lists of supplier names and risk names, with their ids, in storage tables of the Function App (nothing is sent to Microsoft Sentinel), so supplier names and risk names can be used as an input. This might result in additional data ingestion costs. Check the [Azure Functions pricing page](https://azure.microsoft.com/pricing/details/functions/) for details.

>**(Optional Step)** Securely store the Censys API token and the client secret in Azure Key Vault. Azure Key Vault provides a secure mechanism to store and retrieve key values. [Follow these instructions](https://docs.microsoft.com/azure/app-service/app-service-key-vault-references) to use Azure Key Vault with an Azure Function App.

**STEP 1 - Steps to Create/Get a Censys Personal Access Token and Organization ID**

 Follow these instructions to get the values needed by this connector:
 1. Sign in to Censys and open [Personal access tokens](https://accounts.censys.io/settings/personal-access-tokens).
 2. Create a personal access token. Users on Starter, Search, and Core plans need the **API Access** role.
 3. Copy the token. It is shown only once.
 4. Copy the **Organization ID** (UUID) of the Censys organization you want to collect risk events for.

**STEP 2 - Get the name of the Log Analytics workspace**

 The deployment template creates the table, the data collection endpoint and the data collection rule in the workspace of Microsoft Sentinel, so deploy it in the resource group of that workspace. You need the **name** of the workspace (workspace Overview page).

**STEP 3 - App Registration steps for the Application in Microsoft Entra ID**

 This integration requires an App registration in the Azure portal. Follow the steps in this section to create a new application in Microsoft Entra ID:
 1. Sign in to the [Azure portal](https://portal.azure.com/).
 2. Search for and select **Microsoft Entra ID**.
 3. Under **Manage**, select **App registrations > New registration**.
 4. Enter a display **Name** for your application.
 5. Select **Register** to complete the initial app registration.
 6. When registration finishes, the Azure portal displays the app registration's Overview pane. You see the **Application (client) ID** and **Tenant ID**. The client ID and Tenant ID are required as configuration parameters for the execution of the Censys SR data connector. 

> **Reference link:** [https://learn.microsoft.com/azure/active-directory/develop/quickstart-register-app](https://learn.microsoft.com/azure/active-directory/develop/quickstart-register-app)

**STEP 4 - Add a client secret for application in Microsoft Entra ID**

 Sometimes called an application password, a client secret is a string value required for the execution of the Censys SR data connector. Follow the steps in this section to create a new Client Secret:
 1. In the Azure portal, in **App registrations**, select your application.
 2. Select **Certificates & secrets > Client secrets > New client secret**.
 3. Add a description for your client secret.
 4. Select an expiration for the secret or specify a custom lifetime. Limit is 24 months.
 5. Select **Add**. 
 6. *Record the secret's value for use in your client application code. This secret value is never displayed again after you leave this page.* The secret value is required as configuration parameter for the execution of the Censys SR data connector. 

> **Reference link:** [https://learn.microsoft.com/azure/active-directory/develop/quickstart-register-app#add-a-client-secret](https://learn.microsoft.com/azure/active-directory/develop/quickstart-register-app#add-a-client-secret)

**STEP 5 - Get Object ID of your application in Microsoft Entra ID**

 After creating your app registration, follow the steps in this section to get Object ID:
 1. Go to **Microsoft Entra ID**.
 2. Select **Enterprise applications** from the left menu.
 3. Find your newly created application in the list (you can search by the name you provided).
 4. Click on the application.
 5. On the overview page, copy the **Object ID**. This is the **Azure_Entra_Object_Id** needed for your ARM template role assignment. The template gives this application the **Monitoring Metrics Publisher** role on the data collection rule, so no other role needs to be assigned.

**STEP 6 - Choose ONE from the following two deployment options to deploy the connector and the associated Azure Function**

>**IMPORTANT:** Before deploying the Censys SR data connector, have the Censys API token, the organization ID, the workspace name and the Azure credentials (client ID, client secret, tenant ID, object ID) ready.

**7. Option 1 - Azure Resource Manager (ARM) Template**

Use this method for automated deployment of the Censys SR connector.

1. Click the **Deploy to Azure** button below. 

	[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://aka.ms/sentinel-CensysSRRiskEventsFunction-azuredeploy)
2. Select the preferred **Subscription** and **Resource Group**. Use the resource group of the Log Analytics workspace of Microsoft Sentinel. 
3. Enter the below information :  

	 a. **Censys SR Function Name** - Name prefix of the Azure Function App to be created, up to 10 characters. Default is CensysSR.

	 b. **Censys Api Key** - Enter your Censys personal access token.

	 c. **Censys Organization Id** - Enter the UUID of the Censys organization to collect risk events for, for example 00000000-0000-0000-0000-000000000000.

	 d. **Censys Start Date Time** - Optional. UTC time to start collecting from, in the form 2026-10-01T00:00:00Z. It must not be in the future. Leave empty for full history (all events Censys still retains).

	 e. **Censys Supplier Names** - Optional. Names of the suppliers to collect risk events for, separated by an asterisk (*). For example: OpenAI*Harvey*Acme, Inc. Names are not case-sensitive and can be picked from the Censys Supplier Risk UI. Names that are not found among your suppliers are skipped with a warning. Leave empty to collect all suppliers. A change applies from the next run and continues from the current position, so avoid changing it often. Maximum 500 characters.

	 f. **Censys Risk Names** - Optional. Names of the risks to collect risk events for, separated by an asterisk (*). For example: Log4Shell*Exposed Redis. Names are not case-sensitive and must match the risk name shown in the Censys Supplier Risk UI. Names that are not found among the risks of your supply chain are skipped with a warning. Leave empty to collect all risks. A change applies from the next run and continues from the current position, so avoid changing it often. Maximum 500 characters.

	 g. **Censys Change Types** - Optional. Comma-separated change types: opened, resolved, reopened. Other values stop the run with an error. Leave empty for all.

	 h. **Censys Severity** - Optional. Comma-separated severities: CRITICAL, HIGH, MEDIUM, LOW. Other values stop the run with an error. Leave empty for all.

	 i. **Censys Rapid Response** - Optional. Select true for rapid response findings only, false to exclude them. Leave empty for both.

	 j. **Azure_Client_Id** - Enter the Azure client ID of the app registration you created.

	 k. **Azure_Client_Secret** - Enter the client secret you created for the app registration.

	 l. **Azure_Tenant_Id** - Enter the Azure tenant ID of your Microsoft Entra ID.

	 m. **Azure_Entra_Object_Id** - Enter the object ID of your Microsoft Entra app (Enterprise application).

	 n. **WorkspaceName** - Name of the Log Analytics workspace of Microsoft Sentinel. The deployment creates the table CensysRiskEvents_CL, a data collection endpoint and a data collection rule in it.

	 o. **Location** - Region of the data collection endpoint and rule. It must be the region of the workspace. Default is the region of the resource group.

	 p. **Censys Risk Events Table Name** - Name of the table in the workspace that the risk events are written to. Default is CensysRiskEvents_CL (the suffix _CL is added, or corrected, when it is missing or in another case). Maximum 52 characters. Warning: the parser, the workbook, the analytic rule and the connector status check of this solution read CensysRiskEvents_CL. If you use another name, update these resources to read the new table.

	 q. **Censys Risk Events Collection Schedule** - Please enter a valid Quartz cron-expression, for example 0 */10 * * * *. **Warning:** keep the frequency at least 10 minutes for a better experience. Default is 0 */10 * * * * (every 10 minutes).

	 r. **Censys Supplier and Risk List Refresh Schedule** - Quartz cron-expression for how often the function that refreshes the lists of supplier names and risk names with their ids runs, for example 0 */30 * * * *. It also runs once when the app starts. **Warning:** keep the frequency at least 10 minutes for a better experience. Default is every 30 minutes.

	 s. **AppInsightsWorkspaceResourceID** - Use 'Log Analytic Workspace > Properties' blade having 'Resource ID' property value. This is a fully qualified resource ID which is in format '/subscriptions/{subscription-id}/resourceGroups/{resource-group-name}/providers/Microsoft.OperationalInsights/workspaces/{workspace-name}'.

	 t. **Censys SR Function Log Level** - Select log level or log severity value from DEBUG, INFO, ERROR. By default it is set to INFO.

4. Mark the checkbox labeled **I agree to the terms and conditions stated above**. 
5. Click **Purchase** to deploy.

**8. Option 2 - Manual Deployment of Azure Functions**

Use the following step-by-step instructions to deploy the Censys SR data connector manually with Azure Functions (Deployment via Visual Studio Code).

**1. Deploy a Function App**

> **NOTE:** You will need to [prepare VS code](https://docs.microsoft.com/azure/azure-functions/functions-create-first-function-python#prerequisites) for Azure function development.

1. Download the [Azure Function App](https://aka.ms/sentinel-CensysSR100-functionapp) file. Extract archive to your local development computer.
2. Start VS Code. Choose File in the main menu and select Open Folder.
3. Select the top level folder from extracted files.
4. Choose the Azure icon in the Activity bar, then in the **Azure: Functions** area, choose the **Deploy to function app** button.
If you aren't already signed in, choose the Azure icon in the Activity bar, then in the **Azure: Functions** area, choose **Sign in to Azure**
If you're already signed in, go to the next step.
5. Provide the following information at the prompts:

	a. **Select folder:** Choose a folder from your workspace or browse to one that contains your function app.

	b. **Select Subscription:** Choose the subscription to use.

	c. Select **Create new Function App in Azure** (Don't choose the Advanced option)

	d. **Enter a globally unique name for the function app:** Type a name that is valid in a URL path. The name you type is validated to make sure that it's unique in Azure Functions. (e.g. CensysSRXXXXX).

	e. **Select a runtime:** Choose Python 3.14 (the packages in the zip are built for it).

	f. Select a location for new resources. For better performance and lower costs choose the same [region](https://azure.microsoft.com/regions/) where Microsoft Sentinel is located.

6. Deployment will begin. A notification is displayed after your function app is created and the deployment package is applied.
7. Go to Azure Portal for the Function App configuration.
8. In the Function App, enable the system-assigned managed identity if you want to use it for the function app storage.
9. The manual method needs the table CensysRiskEvents_CL, a data collection endpoint and a data collection rule. Deploy the template of Option 1 once to create them, or create them yourself.
10. Give the Microsoft Entra application the **Monitoring Metrics Publisher** role on the data collection rule: open the rule, select **Access control (IAM) > Add role assignment**, choose the role and select your application.

**2. Configure the Function App**

1. In the Function App, select the Function App Name and select **Configuration**.
2. In the **Application settings** tab, select **+ New application setting**.
3. Add each of the following application settings individually, with their respective values (case-sensitive): 

	 a. **CensysApiToken** - Enter your Censys personal access token.

	 b. **OrganizationId** - Enter the UUID of the Censys organization, for example 00000000-0000-0000-0000-000000000000.

	 c. **InitialStartTime** - Optional. UTC start time in the form 2026-10-01T00:00:00Z. It must not be in the future. Leave empty for all events Censys still retains.

	 d. **SupplierNames** - Optional. Supplier names separated by an asterisk (*), for example OpenAI*Harvey*Acme, Inc. Pick the names from the Censys Supplier Risk UI. Maximum 500 characters.

	 e. **RiskNames** - Optional. Risk names separated by an asterisk (*), for example Log4Shell*Exposed Redis. Pick the names from the Censys Supplier Risk UI. Maximum 500 characters.

	 f. **ChangeTypes** - Optional. Comma-separated: opened, resolved, reopened. Other values stop the run with an error.

	 g. **Severity** - Optional. Comma-separated: CRITICAL, HIGH, MEDIUM, LOW. Other values stop the run with an error.

	 h. **RapidResponse** - Optional. true or false.

	 i. **AZURE_CLIENT_ID** - Azure Client Id of your Microsoft Entra app.

	 j. **AZURE_CLIENT_SECRET** - Client secret of your Microsoft Entra app.

	 k. **AZURE_TENANT_ID** - Azure Tenant Id of your Microsoft Entra ID.

	 l. **AZURE_DATA_COLLECTION_ENDPOINT** - Logs ingestion URL of the data collection endpoint created for this connector (Monitor > Data Collection Endpoints > the endpoint > Logs Ingestion).

	 m. **AZURE_DATA_COLLECTION_RULE_ID** - Immutable ID of the data collection rule created for this connector (Monitor > Data Collection Rules > the rule > JSON View > immutableId).

	 n. **StreamName** - Input stream of that data collection rule, Custom-CensysRiskEvents_CL.

	 o. **SCOPE** - https://monitor.azure.com/.default

	 p. **Schedule** - Quartz cron-expression, for example 0 */10 * * * *. **Warning:** keep the frequency at least 10 minutes for a better experience. Default is 0 */10 * * * *.

	 q. **SuppliersAndRisksSchedule** - Quartz cron-expression of the function that refreshes the supplier names and risk names with their ids. **Warning:** keep the frequency at least 10 minutes for a better experience. Default is 0 */30 * * * *.

	 r. **LogLevel** - DEBUG, INFO or ERROR. Default is INFO.

4. Once all application settings have been entered, click **Save**.

## Additional Documentation

> 📄 *Source: [Censys Supplier Risk\Data Connectors\CensysRiskEventsFunctionConnector\README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Censys Supplier Risk\Data Connectors\CensysRiskEventsFunctionConnector\README.md)*

# Censys Supplier Risk Data Connector
* [Introduction](#Introduction)
* [Description](#Description)
* [Folders](#Folders)
* [Prerequisites](#Prerequisites)
* [Configuration](#Configuration)
* [Installing for the users](#Installing-for-the-users)
* [Installing for testing](#Installing-for-testing)

## Introduction<a name="Introduction"></a>

This folder contains the Azure function time trigger code for Censys Supplier Risk Data Connector. The connector will run periodically and ingest the Censys risk events into the Microsoft Sentinel logs custom table `CensysRiskEvents_CL`.

## Description<a name="Description"></a>

The [Censys](https://censys.com/) Supplier Risk Data Connector brings the risk events of the Censys Supplier Risk change feed (`/v1/supplychains/default/risk-events`) into Microsoft Sentinel. Each event is one state change (opened, resolved or reopened) of a risk on an asset of one of your suppliers.

* The events are sent to the table `CensysRiskEvents_CL` with the [Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), through a data collection endpoint and a data collection rule that the deployment template creates.
* The connector saves the position of the last ingested event after every page, so each run continues where the previous one stopped.
* Suppliers and risks can be selected by name. A second function keeps the supplier names and risk names, with their ids, in storage tables of the Function App (nothing from it is sent to Microsoft Sentinel).
* The solution parsers `CensysRiskEvents` (one row per event) and `CensysRisks` (the current state of each risk) read the table.

## Folders<a name="Folders"></a>

1. `CensysRiskEventsFunctionConnector/` - This contains the package, requirements, ARM JSON file, connector page template JSON, and other dependencies.
2. `CensysSRRiskEvents/` - This contains the Azure function source code to ingest the data of below mentioned endpoint.
    * Risk events (`/v1/supplychains/default/risk-events`)
3. `CensysSRSuppliersAndRisks/` - This contains the Azure function source code that keeps the names and ids of the suppliers and risks in storage tables, to be used by the `SupplierNames` and `RiskNames` inputs. It reads the below mentioned endpoints.
    * Suppliers (`/v1/supplychains/default/suppliers`)
    * Risks (`/v1/supplychains/default/risks`)
4. `SharedCode/` - This contains the constants, logger, exceptions, Censys API client, checkpoint, input validation, supplier and risk lookup and Logs Ingestion code used in each azure function.

## Prerequisites<a name="Prerequisites"></a>
1. A Censys personal access token and the Censys Organization ID are required. Users on Starter, Search, and Core plans need the **API Access** role. See the documentation to [create a token](https://accounts.censys.io/settings/personal-access-tokens).
2. A Microsoft Entra application (app registration) with a client secret is required. The deployment template gives it the **Monitoring Metrics Publisher** role on the data collection rule.
3. Read and write permissions on the Log Analytics workspace of Microsoft Sentinel, and permission to create a Function App and role assignments in its resource group.

The Function App runs on the Flex Consumption plan (Linux, Python 3.14). Azure Government is not supported.

## Configuration<a name="Configuration"></a>

### STEP 1 - Steps to Create/Get a Censys Personal Access Token and Organization ID

Follow these instructions to get the values needed by this connector:

1. Sign in to Censys and open [Personal access tokens](https://accounts.censys.io/settings/personal-access-tokens).
2. Create a personal access token. Users on Starter, Search, and Core plans need the **API Access** role.
3. Copy the token. It is shown only once.
4. Copy the **Organization ID** (UUID) of the Censys organization you want to collect risk events for.

Supplier names and risk names, used by the optional filters, can be picked from the Censys Supplier Risk UI.

### STEP 2 - Get the name of the Log Analytics workspace

The deployment template creates the table, the data collection endpoint and the data collection rule in the workspace of Microsoft Sentinel, so deploy it in the resource group of that workspace. You need the **name** of the workspace (workspace Overview page).

### STEP 3 - App Registration steps for the Application in Microsoft Entra ID

This integration requires an App registration in the Azure portal. Follow the steps in this section to create a new application in Microsoft Entra ID:

1. Sign in to the Azure portal.
2. Search for and select Microsoft Entra ID.
3. Under Manage, select App registrations > New registration.
4. Enter a display Name for your application.
5. Select Register to complete the initial app registration.
6. When registration finishes, the Azure portal displays the app registration's Overview pane. You see the Application (client) ID and Tenant ID. The client ID and Tenant ID are required as configuration parameters for the execution of Censys Supplier Risk Data Connector.
- Reference link: https://learn.microsoft.com/azure/active-directory/develop/quickstart-register-app

### STEP 4 - Add a client secret for application in Microsoft Entra ID

Sometimes called an application password, a client secret is a string value required for the execution of Censys Supplier Risk Data Connector. Follow the steps in this section to create a new Client Secret:

1. In the Azure portal, in App registrations, select your application.
2. Select Certificates & secrets > Client secrets > New client secret.
3. Add a description for your client secret.
4. Select an expiration for the secret or specify a custom lifetime. Limit is 24 months.
5. Select Add.
6. Record the secret's value for use in your client application code. This secret value is never displayed again after you leave this page. The secret value is required as configuration parameter for the execution of Censys Supplier Risk Data Connector.
- Reference link: https://learn.microsoft.com/azure/active-directory/develop/quickstart-register-app#add-a-client-secret

### STEP 5 - Get Object ID of your application in Microsoft Entra ID

After creating your app registration, follow the steps in this section to get the Object ID:

1. Go to Microsoft Entra ID.
2. Select Enterprise applications from the left menu.
3. Find your newly created application in the list (you can search by the name you provided).
4. Click on the application.
5. On the overview page, copy the Object ID. This is the **Azure_Entra_Object_Id** needed for the ARM template role assignment. The template gives this application the **Monitoring Metrics Publisher** role on the data collection rule, so no other role needs to be assigned.

## Installing for the users<a name="Installing-for-the-users"></a>

After the solution is published, we can find the connector in the connector gallery of Microsoft Sentinel among other connectors in Data connectors section of Microsoft Sentinel.

i. Go to Microsoft Sentinel -> Data Connectors

ii. Click on the Censys Supplier Risk (using Azure Functions), connector page will open.

iii. Click on Deploy to Azure

[![Deploy To Azure](https://aka.ms/deploytoazurebutton)](https://aka.ms/sentinel-CensysSRRiskEventsFunction-azuredeploy)

It will lead to a custom deployment page where user need to select **Subscription** and **Resource Group** (use the resource group of the Log Analytics workspace of Microsoft Sentinel).
And need to enter below information to configure Censys Supplier Risk Data Connector.

User Inputs  | Default Value
------------- | -------------
Censys SR Function Name  | CensysSR (name prefix, up to 10 characters)
Censys Api Key  | None
Censys Organization Id  | None
Censys Start Date Time  | Empty (all events Censys still retains)
Censys Supplier Names  | Empty (all suppliers)
Censys Risk Names  | Empty (all risks)
Censys Change Types  | Empty (opened, resolved and reopened)
Censys Severity  | Empty (all severities)
Censys Rapid Response  | Empty (both)
Azure_Client_Id  | None
Azure_Client_Secret  | None
Azure_Tenant_Id  | None
Azure_Entra_Object_Id  | None
WorkspaceName  | None
Location  | Location of the resource group
Censys Risk Events Table Name  | CensysRiskEvents_CL
Censys Risk Events Collection Schedule  | 0 */10 * * * *
Censys Supplier and Risk List Refresh Schedule  | 0 */30 * * * *
AppInsightsWorkspaceResourceID  | None
Censys SR Function Log Level  | INFO

* **Censys Start Date Time:** UTC time to start collecting from, for example `2026-10-01T00:00:00Z`. It must not be in the future.
* **Censys Supplier Names / Censys Risk Names:** names separated by an asterisk (*), for example `OpenAI*Harvey*Acme, Inc.` or `Log4Shell*Exposed Redis`. Pick the names from the Censys Supplier Risk UI. Names are not case-sensitive and the maximum is 500 characters. A name that is not found is skipped with a warning in the log. If none of the names of a setting is found, nothing is collected in that run and the next run tries again.
* **Censys Change Types:** comma-separated `opened`, `resolved`, `reopened`. **Censys Severity:** comma-separated `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`. **Censys Rapid Response:** `true` for rapid response findings only, `false` to exclude them.
* A wrong value in an input stops the run with an error that names the input, and nothing is sent. A change of a filter applies from the next run and continues from the current position, so avoid changing the filters often.
* **Warning:** keep the frequency of both schedules at least 10 minutes for a better experience. The schedules are NCRONTAB expressions with six fields (second, minute, hour, day, month, day of week).

The template creates the table `CensysRiskEvents_CL`, a data collection endpoint, a data collection rule, the Application Insights component, the storage account and the Function App.

The connector should start ingesting the data into the logs at every time interval specified in Censys Risk Events Collection Schedule during configuration. The function that refreshes the supplier and risk lists runs once when the app starts and then at every time interval specified in Censys Supplier and Risk List Refresh Schedule.

## Installing for testing<a name="Installing-for-testing"></a>


i. Log in to Azure portal using the URL - [Azure Portal-Home](https://ms.portal.azure.com/?feature.BringYourOwnConnector=true&feature.experimentationflights=ConnectorsKO#home).

ii. Go to Microsoft Sentinel -> Data Connectors

iii. Click the “import” button at the top and select the json file `CensysSR_RiskEvents_FunctionApp.json` downloaded on your local machine from Github.

iv. This will load the connector page and rest of the process will be same as the Installing for users guideline above.


Each invocation and its logs of the function can be seen in Function App service of Azure, available in the Azure Portal outside the Microsoft Sentinel.

i. Go to Function App and click on the function which you have deployed, identified with the given name at the deployment stage.

ii. Go to Functions -> `CensysSRRiskEvents` or `CensysSRSuppliersAndRisks` -> Monitor

iii. By clicking on invocation time, you can see all the logs for that run. The log lines start with `CensysSR`. Set the Censys SR Function Log Level to `DEBUG` for more detail.

**Note: Furthermore we can check logs in Application Insights of the given function in detail if needed. We can search the logs by operation ID in Transaction search section.**

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

