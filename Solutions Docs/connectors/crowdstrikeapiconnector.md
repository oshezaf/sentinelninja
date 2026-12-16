# CrowdStrike API Data Connector (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection/Data%20Connectors/Logo/crowdstrike.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `CrowdStrikeAPIConnector` |
| **Publisher** | Microsoft |
| **Used in Solutions** | [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [CrowdStrikeAPI_Definition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection/Data%20Connectors/CrowdStrikeAPI_ccp/CrowdStrikeAPI_Definition.json) |
| **DCR Definition Files** | [CrowdStrikeAPI_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection/Data%20Connectors/CrowdStrikeAPI_ccp/CrowdStrikeAPI_DCR.json) |
| **CCF Configuration** | [CrowdStrikeAPI_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection/Data%20Connectors/CrowdStrikeAPI_ccp/CrowdStrikeAPI_PollingConfig.json) |
| **CCF Capabilities** | `OAuth2`, `Paging`, `Nested` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#crowdstrike-api-data-connector-via-codeless-connector-framework) |

The [CrowdStrike Data Connector](https://www.crowdstrike.com/) allows ingesting logs from the CrowdStrike API into Microsoft Sentinel. This connector provides the capability to ingest CrowdStrike [Alerts](https://falcon.crowdstrike.com/documentation/84/detection-and-prevention-policies-apis#get-alerts), [Detections](https://falcon.crowdstrike.com/documentation/84/detection-and-prevention-policies-apis#get-detections), [Hosts](https://falcon.crowdstrike.com/documentation/84/host-and-host-group-management-apis#get-hosts), [Cases](https://falcon.crowdstrike.com/documentation/84/cases-apis#get-cases), and [Vulnerabilities](https://falcon.crowdstrike.com/documentation/84/spotlight-apis#get-vulnerabilities) into Microsoft Sentinel. This connector is built on the Microsoft Sentinel Codeless Connector Platform and uses the CrowdStrike API to fetch logs. It supports DCR-based ingestion time transformations so that queries can run more efficiently. Refer to [CrowdStrike API documentation](https://falcon.crowdstrike.com/documentation/page/a2a7fc0e/crowdstrike-oauth2-based-apis) for more information.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`CrowdStrikeAlertsV2_CL`](../tables/crowdstrikealertsv2-cl.md) | ? | ✓ | ? |
| [`CrowdStrikeCasesV2_CL`](../tables/crowdstrikecasesv2-cl.md) | ? | ✓ | ? |
| [`CrowdStrikeDetectionsV2_CL`](../tables/crowdstrikedetectionsv2-cl.md) | ? | ✓ | ? |
| [`CrowdStrikeHostsV2_CL`](../tables/crowdstrikehostsv2-cl.md) | ? | ✓ | ? |
| [`CrowdStrikeVulnerabilitiesV2_CL`](../tables/crowdstrikevulnerabilitiesv2-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Crowdstrike OAuth2 API Client and Scopes**: **API Integrations**, **App Logs**, **Alerts**, **Cases**, **Detections**, **Hosts**, **Spotlight Vulnerabilities** are required for REST API.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect CrowdStrike to Microsoft Sentinel**
Retrieve API URL and Client Credentials
Log in to your CrowdStrike Console and navigate to the API section to copy your Base API URL.
Obtain your Client ID and Client Secret from the API credentials section in your CrowdStrike account.
For detailed instructions on retrieving the Base API URL, Client ID, and Client Secret, please refer to the [Connector Tutorial](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection/Data%20Connectors/CrowdStrikeAPI_ccp/README.md).
**Solution version 3.4.0 and later uses the CrowdStrike V2 tables. Please use updated parser for any existing queries. For more information, refer to the upgrade notes [here](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection/README.md#upgrade-notes)**

**2. Manage CrowdStrike Connections**

Add, view, and manage CrowdStrike API connections
**Connector Management Interface**

This section is an interactive interface in the Microsoft Sentinel portal that allows you to manage your data collectors.

📊 **View Existing Collectors**: A management table displays all currently configured data collectors with the following information:
- **Connector Alias**
- **CrowdStrike Base URL**
- **Data Type**

➕ **Add New Collector**: Click the "Add new collector" button to configure a new data collector (see configuration form below).

🔧 **Manage Collectors**: Use the actions menu to delete or modify existing collectors.

> 💡 **Portal-Only Feature**: This configuration interface is only available when viewing the connector in the Microsoft Sentinel portal. You cannot configure data collectors through this static documentation.

**Configure CrowdStrike API Connection**

*Connect to CrowdStrike to ingest security data*

When you click the "Add Connection" button in the portal, a configuration form will open. You'll need to provide:

#### Required API Scopes
In your CrowdStrike Falcon console, go to **Support and resources > API clients and keys**, select your API client, and enable the following scopes with **Read** access: **Alerts**, **Cases**, **Detections**, **Hosts**, **Spotlight Vulnerabilities**. [See the documentation to learn more about API](https://falcon.us-2.crowdstrike.com/documentation/page/a2a7fc0e/crowdstrike-oauth2-based-apis).

- **Connection Alias** (required): Production or Sandbox
- **Query interval (in minutes)** (required): Select from available options
  - 5
  - 10
  - 15
  - 20
  - 30
  - ... and 1 more options
- **Base API URL** (required): https://api.us-2.crowdstrike.com
- **Data Types** (required): Select from available options
  - Alerts - Prevention alerts
  - Cases - Incident response cases
  - Detections - Endpoint detections
  - Hosts - Managed device inventory
  - Vulnerabilities - Spotlight vulnerability findings
*OAuth2 Credentials*

- **Client ID** (required): Your Client ID
- **Client Secret** (required): Your Client Secret

> 💡 **Portal-Only Feature**: This configuration form is only available in the Microsoft Sentinel portal.


**3. Querying Detections (after successful connection)**
Once logs are ingesting, the **CrowdStrikeDetections** table contains individual alert records grouped by `aggregate_id`. To view true detection-level behavior, use the following KQL query to aggregate alerts by their detection group:
```
CrowdStrikeDetections
| summarize
    AlertCount = count(),
    FirstSeen = min(CreatedTimestamp),
    LastSeen = max(CreatedTimestamp),
    MaxSeverity = max(Severity)
by AggregateId
```

## Additional Documentation

> 📄 *Source: [CrowdStrike Falcon Endpoint Protection\Data Connectors\CrowdStrikeAPI_ccp\README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike Falcon Endpoint Protection\Data Connectors\CrowdStrikeAPI_ccp\README.md)*

# CrowdStrike Falcon – API Data Connector (CCP Framework)

## **Summary**

This Microsoft Sentinel data connector enables ingestion of **security data** from **CrowdStrike Falcon**  Platform. The connector captures alerts, detections, incidents, host information, and vulnerability data from the CrowdStrike Falcon platform, providing comprehensive endpoint protection visibility.

This solution helps security teams monitor endpoints for threats, track security incidents, and maintain visibility into their security posture by sending normalized security data to **Microsoft Sentinel** in near real-time.

---

## **Features**

- Connects to the **CrowdStrike Falcon REST API** using OAuth2 authentication.
- Ingests five types of security data into custom Log Analytics tables:
  - `CrowdStrikeAlerts` - Security alerts and threat notifications
  - `CrowdStrikeCases` - Case management that include security incident and investigations
  - `CrowdStrikeDetections` - Threat detections and behavioral analysis
  - `CrowdStrikeIncidents`(**Deprecated**) - Security incidents and investigations
  - `CrowdStrikeHosts` - Endpoint device information and status
  - `CrowdStrikeVulnerabilities` - Vulnerability data from Falcon Spotlight
- Uses secure **OAuth 2.0 Client Credentials** for authentication with automatic token refresh.
- Supports DCR-based ingestion time transformations for optimized query performance.
- Integrates seamlessly with Sentinel analytics, hunting queries, and incident detection.

---

## **Prerequisites**

1. A valid **CrowdStrike Falcon** tenant with administrative access.
2. An **API Client** configured in CrowdStrike Falcon with:  
   - **Client ID**
   - **Client Secret**
   - **Base URL** (region-specific)
3. Appropriate API scopes assigned to the client (see scope requirements below).
4. Access to an Azure subscription with **Microsoft Sentinel** enabled and permissions to deploy Data Connectors.
5. Permissions to create and configure Data Collection Rules (DCR) in the target workspace.

---

## **Generating CrowdStrike Falcon API Credentials**

### **1. Access the Falcon Console**
1. Sign into the **CrowdStrike Falcon console**.
2. Navigate to **Support & Resources** → **API clients and keys**.

### **2. Create API Client**
1. Click **Create/Add new API client**.
2. Provide a descriptive **name** and **description** for the connector.
3. Select the required **scopes** based on the data types you want to ingest:

### **Required API Scopes by Data Type**

| **Data Type** | **CrowdStrike Scope** | **Description** |
|---------------|----------------------|-----------------|
| Alerts | `alerts:read` | Read access to security alerts |
| Cases | `cases:read` | Read access to case management |
| Detections | `detects:read` | Read access to threat detections |
| Hosts | `hosts:read` | Read access to endpoint device information |
| Incidents | `incidents:read` | Read access to security incidents |
| Vulnerabilities | `spotlight-vulnerabilities:read` | Read access to Falcon Spotlight vulnerability data |

**Note**: You can grant only the scopes for the data types you need. If you want all data types, grant all scopes listed above.

### **3. Configure API Client**
1. After creating the client, note the **Client ID** and **Client Secret** (the secret is displayed only once).
2. Identify your **Base URL** based on your CrowdStrike cloud region:

### **Base URLs by Region**

| **Region** | **Base URL** |
|------------|--------------|
| US-1 | `https://api.crowdstrike.com` |
| US-2 | `https://api.us-2.crowdstrike.com` |
| EU-1 | `https://api.eu-1.crowdstrike.com` |
| US-GOV-1 | `https://api.laggar.gcw.crowdstrike.com` |

### **4. Save Credentials**
Save the following values for connector deployment:
- **Client ID**
- **Client Secret**
- **Base URL** (from the table above)

---

## **Deployment Parameters**

When deploying the connector, you'll need to provide:

- **Base API URL**: Your region-specific CrowdStrike API endpoint
- **Client ID**: The API client identifier from CrowdStrike
- **Client Secret**: The API client secret from CrowdStrike

### **Example Configuration**
```
Base API URL: https://api.us-2.crowdstrike.com
Client ID: a1b2c3d4e5f6g7h8i9j0
Client Secret: [Your secure client secret]
```

---

## **Deployment Instructions**

### **1. Deploy the Connector**
1. Go to **Microsoft Sentinel** → **Data Connectors**.
2. Search for "**CrowdStrike API Data Connector (via Codeless Connector Framework)**".
3. Click **Open connector page**.
4. Under **Configuration**, enter your CrowdStrike credentials:
   - **Base API URL** (region-specific)
   - **Client ID**
   - **Client Secret**
5. Click **Connect**.

### **2. Verify Connection**
- The connector status should show as **Connected** within a few minutes.
- Data ingestion typically begins within 5-10 minutes of successful connection.

---

## **Post-Deployment Steps**

### **1. Verify Data Ingestion**
After deployment, verify that data is flowing into Microsoft Sentinel:

1. Go to **Microsoft Sentinel** → **Logs**.
2. Run sample queries to check for data in each table:

```kql
// Check CrowdStrike Alerts
CrowdStrikeAlertsV2_CL
| take 10

// Check Crowdstrike Cases
CrowdStrikeCasesV2_CL
| take 10

// Check CrowdStrike Detections  
CrowdStrikeDetectionsV2_CL
| take 10

// Check CrowdStrike Incidents
CrowdStrikeIncidentsV2_CL
| take 10

// Check CrowdStrike Hosts
CrowdStrikeHostsV2_CL
| take 10

// Check CrowdStrike Vulnerabilities
CrowdStrikeVulnerabilitiesV2_CL
| take 10
```

**It is highly recommended to use parser (CrowdStrikeApi) instead of individual tables for queries**

### **2. Monitor Connector Health**
- Check the connector status regularly in the **Data Connectors** page.
- Monitor ingestion metrics and error logs for any issues.

---

## **Troubleshooting**

### **Common Issues and Solutions**

#### **1. Authentication Errors (403 Forbidden)**
- **Cause**: Insufficient API scopes or incorrect credentials.
- **Solution**: 
  - Verify the Client ID and Client Secret are correct.
  - Ensure all required scopes are granted to the API client.
  - Check that the API client is enabled in CrowdStrike.

#### **2. No Data Ingestion**
- **Cause**: Incorrect Base URL or network connectivity issues.
- **Solution**:
  - Confirm the Base URL matches your CrowdStrike region.
  - Verify outbound connectivity to the CrowdStrike API endpoints.
  - Check for any firewall or proxy restrictions.

#### **3. Token Expiry Errors**
- **Cause**: Normal OAuth2 token lifecycle (tokens expire ~30 minutes).
- **Solution**: 
  - This is expected behavior; the connector automatically refreshes tokens.
  - Ensure system time synchronization is accurate.
  - Verify continuous outbound access to the token endpoint.


### **Support Resources**
- **CrowdStrike API Documentation**: Available in the Falcon console under API documentation
- **Microsoft Sentinel Documentation**: [Microsoft Learn - Sentinel Connectors](https://docs.microsoft.com/azure/sentinel/)
- **Connector Logs**: Available in the Azure portal under the data connector monitoring section

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

