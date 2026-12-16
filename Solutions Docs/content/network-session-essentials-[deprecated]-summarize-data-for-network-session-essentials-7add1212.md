# [Deprecated] Summarize Data for Network Session Essentials

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This playbook summarizes data for Network Session Essentials and lands it into custom tables. **NOTE: It uses the legacy HTTP data collector API to ingest the data, which is about to be deprecated, so it is recommended to use the SummarizeData_NSE_Logingestionapi playbook instead.**

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [Network Session Essentials](../solutions/network-session-essentials.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Network%20Session%20Essentials/Playbooks/SummarizeData_NSE/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Tables Used

This content item queries data from the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`NetworkCustomAnalytics_CL`](../tables/networkcustomanalytics-cl.md) 🔶 | ? | ✓ | ? |
| [`NetworkCustomAnalytics_country_CL`](../tables/networkcustomanalytics-country-cl.md) 🔶 | ? | ✓ | ? |
| [`NetworkCustomAnalytics_ip_CL`](../tables/networkcustomanalytics-ip-cl.md) 🔶 | ? | ✓ | ? |
| [`NetworkCustomAnalytics_protocol_CL`](../tables/networkcustomanalytics-protocol-cl.md) 🔶 | ? | ✓ | ? |
| [`NetworkCustomAnalytics_rule_CL`](../tables/networkcustomanalytics-rule-cl.md) 🔶 | ? | ✓ | ? |
| [`NetworkCustomAnalytics_sourceInfo_CL`](../tables/networkcustomanalytics-sourceinfo-cl.md) 🔶 | ? | ✓ | ? |
| [`NetworkCustomAnalytics_source_port_CL`](../tables/networkcustomanalytics-source-port-cl.md) 🔶 | ? | ✓ | ? |
| [`NetworkCustomAnalytics_threat_CL`](../tables/networkcustomanalytics-threat-cl.md) 🔶 | ? | ✓ | ? |
| [`NetworkCustomAnalytics_threat_ioc_CL`](../tables/networkcustomanalytics-threat-ioc-cl.md) 🔶 | ? | ✓ | ? |

## Logic App Connectors

This playbook uses **2** Logic App connectors / built-in actions:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`azureloganalyticsdatacollector`](../logic-apps/managed-azureloganalyticsdatacollector.md) | Managed | 1 | 9 |
| [`azuremonitorlogs`](../logic-apps/managed-azuremonitorlogs.md) | Managed | 1 | 9 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azureloganalyticsdatacollector`](../logic-apps/managed-azureloganalyticsdatacollector.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Send_Data_-_IP | post | `/api/logs` | — |
| Send_Data_-_Port | post | `/api/logs` | — |
| Send_Data_-_GeoCountry | post | `/api/logs` | — |
| Send_Data_-_Overall | post | `/api/logs` | — |
| Send_Data_-_Protocol | post | `/api/logs` | — |
| Send_Data_-_SourceInfo | post | `/api/logs` | — |
| Send_Data_-_Threat | post | `/api/logs` | — |
| Send_Data_-_Threat_IOC | post | `/api/logs` | — |
| Send_Data_-_Rule | post | `/api/logs` | — |

#### [`azuremonitorlogs`](../logic-apps/managed-azuremonitorlogs.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Run_query_and_list_results_-_IP | post | `/queryData` | — |
| Run_query_and_list_results_-_Port | post | `/queryData` | — |
| Run_query_and_list_results_-_GeoCountry | post | `/queryData` | — |
| Run_query_and_list_results_-_Overall | post | `/queryData` | — |
| Run_query_and_list_results_-_Protocol | post | `/queryData` | — |
| Run_query_and_list_results_-_Rules | post | `/queryData` | — |
| Run_query_and_list_results_-_SourceInfo | post | `/queryData` | — |
| Run_query_and_list_results_-_Threat | post | `/queryData` | — |
| Run_query_and_list_results_-_Threat_IOC | post | `/queryData` | — |

</details>

## Additional Documentation

> 📄 *Source: [SummarizeData_NSE/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Network%20Session%20Essentials/Playbooks/SummarizeData_NSE/readme.md)*

# Network Session Essentials Solution Summarization capability

This logic app helps to summarize Network session data into custom tables. This would incur additional cost.

 ## Summary
 To ensure good performance of Network Session Essentials solution, summarization capability can be used. This would create various custom tables containing analytics based on different parameters of ASIM Network Session Schema.

### Deployment instructions 
1. Deploy the playbook by clicking on "Deploy to Azure" button. This will take you to deploying an ARM Template wizard.
[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://aka.ms/sentinel-NetworkSessionEssentials-SummarizeData)
[![Deploy to Azure Gov](https://aka.ms/deploytoazuregovernbutton)](https://aka.ms/sentinel-NetworkSessionEssentials-SummarizeData-gov)

2. Fill in the required parameter:
    * Playbook Name: Enter the playbook name here (Ex: SummarizeData)

### Post-Deployment instructions 
#### a. Authorize connections (Perform this action if needed)
Once deployment is complete, you will need to authorize each connection.
1.	Click the Azure Monitor Logs
2.	Click edit API connection
3.	Click Authorize
4.	Sign in
5.	Click Save
6.  Click the Azure Log Analytics Data Collector
7.	Click edit API connection
8.	Add value for workspace id and key which is associated with the Sentinel instance
9.	Click Save

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to Network Session Essentials](../solutions/network-session-essentials.md)

