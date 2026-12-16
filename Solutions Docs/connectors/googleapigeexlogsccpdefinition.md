# Google ApigeeX (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Solutions/Google%20Apigee/logo/Google-Cloud-Branding.png" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `GoogleApigeeXLogsCCPDefinition` |
| **Publisher** | Microsoft |
| **Used in Solutions** | [Google Apigee](../solutions/google-apigee.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [GoogleApigeeXLog_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Apigee/Data%20Connectors/GoogleApigeeXLog_CCP/GoogleApigeeXLog_ConnectorDefinition.json) |
| **DCR Definition Files** | [GoogleApigeeXLog_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Apigee/Data%20Connectors/GoogleApigeeXLog_CCP/GoogleApigeeXLog_DCR.json) |
| **CCF Configuration** | [GoogleApigeeXLog_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Apigee/Data%20Connectors/GoogleApigeeXLog_CCP/GoogleApigeeXLog_PollingConfig.json) |
| **CCF Capabilities** | `GCP` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#google-apigeex-via-codeless-connector-framework) |

The Google ApigeeX data connector provides the capability to ingest Audit logs into Microsoft Sentinel using the Google Apigee API. Refer to [Google Apigee API](https://cloud.google.com/apigee/docs/reference/apis/apigee/rest/?apix=true) documentation for more information.



This data connector is one of the GCP Pub/Sub connectors based on the Codeless Connector Framework (CCF). You can ingest logs from your GCP environment using the GCP [Pub/Sub capability](https://cloud.google.com/pubsub/docs/overview). Details can be found in [Ingest Google Cloud Platform log data into Microsoft Sentinel | Microsoft Learn](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=terraform%2Cterraformgke%2Cauditlogs).

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`GCPApigee`](../tables/gcpapigee.md) | ✓ | ✓ | ✓ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect Google ApigeeX to Microsoft Sentinel**
Please reference [Ingest Google Cloud Platform log data into Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=terraform%2Cauditlogs).

#### 1. Set up your GCP environment

You must have the following GCP resources defined and configured: topic, subscription for the topic, workload identity pool, workload identity provider, and service account with permissions to get and consume from the subscription.

**Use a dedicated log routing sink, Pub/Sub topic, and Pub/Sub subscription for each GCP/Google connector**, for example, Google Kubernetes Engine (via Codeless Connector Framework) and GCP Pub/Sub Audit Logs. Do not connect independent collectors to the same subscription; they compete for messages.

##### 1) Set up Microsoft Sentinel authentication in GCP

Check [Set Up GCP Authentication](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=terraform%2Cterraformgke%2Cauditlogs#set-up-gcp-authentication). Use [GCPInitialAuthenticationSetup.tf](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation/GCPInitialAuthenticationSetup/GCPInitialAuthenticationSetup.tf) or follow the manual steps. If you already set up authentication for another GCP connector in the same project and cloud, you do not need to run the authentication setup again. Reuse the existing `Workload Identity Pool ID` and `Workload Identity Provider ID`, and verify that the service account can get and consume from this connector's subscription.

##### 2) Set up log collection in GCP and ingestion into Microsoft Sentinel.

Use [GCPApigeeLogSetup.tf](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation/GCPApigeeLogSetup/GCPApigeeLogSetup.tf), or reference the [manual steps for the GCP audit logs data connector](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=manual%2Cterraformgke%2Cauditlogs#set-up-gcp-audit-logs) and adapt them to your use case.

Check the filter configured in the sink, preview the matching logs, and customize the filter to collect the logs you need.

For more information, refer to the [Connector tutorial](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Apigee/Data%20Connectors/ApigeeXReadme.md) for this connector's setup guidance.

For details about the provided scripts, see the [GCP Terraform setup documentation](https://github.com/Azure/Azure-Sentinel/tree/master/DataConnectors/GCP/Terraform).

[Troubleshooting](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=manual%2Cterraformgke%2Cauditlogs#troubleshooting)

**Government Cloud:**
Please reference [Ingest Google Cloud Platform log data into Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=terraform%2Cauditlogs).

#### 1. Set up your GCP environment

You must have the following GCP resources defined and configured: topic, subscription for the topic, workload identity pool, workload identity provider, and service account with permissions to get and consume from the subscription.

**Use a dedicated log routing sink, Pub/Sub topic, and Pub/Sub subscription for each GCP/Google connector**, for example, Google Kubernetes Engine (via Codeless Connector Framework) and GCP Pub/Sub Audit Logs. Do not connect independent collectors to the same subscription; they compete for messages.

##### 1) Set up Microsoft Sentinel authentication in GCP

Check [Set Up GCP Authentication](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=terraform%2Cterraformgke%2Cauditlogs#set-up-gcp-authentication). Use [GCPInitialAuthenticationSetupGov.tf](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation_gov/GCPInitialAuthenticationSetupGov/GCPInitialAuthenticationSetupGov.tf) or follow the manual steps. If you already set up authentication for another GCP connector in the same project and cloud, you do not need to run the authentication setup again. Reuse the existing `Workload Identity Pool ID` and `Workload Identity Provider ID`, and verify that the service account can get and consume from this connector's subscription.

##### 2) Set up log collection in GCP and ingestion into Microsoft Sentinel.

Use [GCPApigeeLogSetup.tf](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation_gov/GCPApigeeLogSetup/GCPApigeeLogSetup.tf), or reference the [manual steps for the GCP audit logs data connector](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=manual%2Cterraformgke%2Cauditlogs#set-up-gcp-audit-logs) and adapt them to your use case.

Check the filter configured in the sink, preview the matching logs, and customize the filter to collect the logs you need.

For more information, refer to the [Connector tutorial](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Apigee/Data%20Connectors/ApigeeXReadme.md) for this connector's setup guidance.

##### 3) Azure Government Terraform scripts

Use the Government-specific log setup script [GCPApigeeLogSetup.tf](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation_gov/GCPApigeeLogSetup/GCPApigeeLogSetup.tf) and authentication script [GCPInitialAuthenticationSetupGov.tf](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation_gov/GCPInitialAuthenticationSetupGov/GCPInitialAuthenticationSetupGov.tf). These scripts are designed for Azure Government.

For details about the provided scripts, see the [GCP Terraform setup documentation](https://github.com/Azure/Azure-Sentinel/tree/master/DataConnectors/GCP/Terraform).

[Troubleshooting](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=manual%2Cterraformgke%2Cauditlogs#troubleshooting)
- **Tenant ID: A unique identifier that is used as an input in the Terraform configuration within a GCP environment.**: `TenantId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
#### 2. Enable ApigeeX logs 
 In the Google Cloud Console, enable Apigee API, if not enabled previously, and save the changes.
#### 3. Connect new collectors 
 To enable ApigeeX Logs for Microsoft Sentinel, click on Add new collector button, provide the required information in the pop up and click on Connect.
**GCP Collector Management**

📊 **View GCP Collectors**: A management interface displays your configured Google Cloud Platform data collectors.

➕ **Add New Collector**: Click "Add new collector" to configure a new GCP data connection.

> 💡 **Portal-Only Feature**: This configuration interface is only available in the Microsoft Sentinel portal.

**GCP Connection Configuration**

When you click "Add new collector" in the portal, you'll be prompted to provide:
- **Project ID**: Your Google Cloud Platform project ID
- **Service Account**: GCP service account credentials with appropriate permissions
- **Subscription**: The Pub/Sub subscription to monitor for log data

> 💡 **Portal-Only Feature**: This configuration form is only available in the Microsoft Sentinel portal.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

