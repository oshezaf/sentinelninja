# Mulesoft

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="Mulesoft Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | DevOps, IT Operations |
| **Version** | 3.2.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-07-12 |
| **Last Updated** | 2026-12-14 |
| **Solution Folder** | [Mulesoft](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Mulesoft) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-mulesoft) · Popularity: 🔵 Medium (55%) |

The [MuleSoft Cloudhub](https://www.mulesoft.com/platform/saas/cloudhub-ipaas-cloud-based-integration) solution ingests CloudHub data into Microsoft Sentinel. Its Alerts CCF connector uses Connected App OAuth2 for CloudHub 1.0 or 2.0 to collect alert configuration snapshots using the corresponding API. The separate Logs CCF connector receives application logs from a customer-configured, Azure Monitor-compatible sender. A legacy Azure Function connector is also included.

**Underlying Microsoft Technologies used:**

Dependencies can be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) or incur additional costs:

a. [Codeless Connector Framework](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

b. [Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)

c. [Data Collection Rules](https://learn.microsoft.com/azure/azure-monitor/essentials/data-collection-rule-overview)

d. [Azure Functions](https://azure.microsoft.com/services/functions/)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **3 data connector(s)**:

- [MuleSoft Cloudhub](../connectors/mulesoft.md) 🔶
- [Mulesoft CloudHub Alerts Connector (via Codeless Connector Framework)](../connectors/mulesoftcloudhubconnector.md)
- [MuleSoft CloudHub Logs (Push Connector via Codeless Connector Framework)](../connectors/mulesoftcloudhubpushconnector.md)

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **3 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`MuleSoftCloudhubLogs_CL`](../tables/mulesoftcloudhublogs-cl.md) | [MuleSoft CloudHub Logs (Push Connector via Codeless Connector Framework)](../connectors/mulesoftcloudhubpushconnector.md) | - |
| [`MuleSoft_Cloudhub_CL`](../tables/mulesoft-cloudhub-cl.md) 🔶 | [MuleSoft Cloudhub](../connectors/mulesoft.md) | - |
| [`MulesoftCloudhubAlerts_CL`](../tables/mulesoftcloudhubalerts-cl.md) | [Mulesoft CloudHub Alerts Connector (via Codeless Connector Framework)](../connectors/mulesoftcloudhubconnector.md) | - |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **1 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Parsers | 1 |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [MuleSoftCloudhub](../parsers/mulesoftcloudhub.md) | - | [`Alerts_CL`](../tables/alerts-cl.md) *(read)*<br>[`MuleSoftCloudhubLogs_CL`](../tables/mulesoftcloudhublogs-cl.md) *(read)*<br>[`MuleSoft_Cloudhub_CL`](../tables/mulesoft-cloudhub-cl.md) *(read)* |

## Additional Documentation

> 📄 *Source: [Mulesoft/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Mulesoft/README.md)*

# MuleSoft CloudHub CCF connectors

## Application logs: push setup

The Logs CCF connector receives records in `MuleSoftCloudhubLogs_CL`; it does
not discover applications or call the CloudHub application/log APIs.
Deploying it creates receiving resources, not a MuleSoft sender.

1. Open the **MuleSoft CloudHub Logs** connector in Microsoft Sentinel and select
   **Deploy**. Copy the sender configuration values displayed after deployment.
   Verify the Entra application has **Monitoring Metrics Publisher** access on
   the DCR.
2. Select a custom asynchronous Log4j appender compatible with Azure Monitor
   Logs Ingestion, or an external collector that implements that API.
   No ready-made sender is supplied with this solution.
3. Configure each Mule application's `pom.xml` and
   `src/main/resources/log4j2.xml` using the appender's instructions.
   Follow the [CloudHub 1.0 guide](https://docs.mulesoft.com/cloudhub/custom-log-appender)
   or [CloudHub 2.0 guide](https://docs.mulesoft.com/cloudhub-2/ch2-integrate-log-system)
   for your deployment; their configurations are not interchangeable.
4. Use the connector's copied Entra tenant ID, client ID, protected secret,
   DCE URL, DCR immutable ID and stream name in the sender. It must implement
   token refresh, DCR field mapping, batching, retries and delivery monitoring.
   Use Entra credentials, not MuleSoft Connected App credentials; the DCE is an
   endpoint, not an authentication method. Do not hardcode secrets in
   `log4j2.xml`. A generic HTTP appender alone is insufficient. See the
   [Logs Ingestion API examples](https://learn.microsoft.com/azure/azure-monitor/logs/tutorial-logs-ingestion-code).
5. Send a uniquely identifiable test log and verify its message and application
   context in `MuleSoftCloudhubLogs_CL` before rolling out or disabling existing
   logging. The connector UI includes the ingestion request and schema guidance.

```kusto
MuleSoftCloudhubLogs_CL
| where TimeGenerated > ago(1h)
| project TimeGenerated, ApplicationDomainName, Level, Message
| take 10
```

If the test log is missing, inspect sender delivery errors: check the Entra token
for 401, DCR permissions for 403, and stream/schema mapping for 400.
Confirm network access to the DCE and token endpoint.

## Alerts

### Select the CloudHub platform

The **CloudHub deployment platform** radio selector displays the fields required
for CloudHub 1.0 or CloudHub 2.0. API version `v2` does not identify the deployment
platform. Customers using both can create separate connections in the same
connector; each connection selects one platform and environment.

| Selection | Authentication and fields | API and destination |
| --- | --- | --- |
| CloudHub 1.0 | Connected App client ID/secret; environment ID; optional application filter | `/cloudhub/api/v2/alerts` -> `MulesoftCloudhubAlerts_CL` |

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                              |
|-------------|--------------------------------|---------------------------------------------------|
| 3.2.3       | 11-12-2026                    | Promoted the MuleSoft CloudHub Application Logs Push CCF **Data Connector** to General Availability (GA). Added descriptions for log and alert table timestamps; polling configurations are unchanged. |
| 3.2.2       | 23-11-2026                    | Added CloudHub 1.0/2.0 selection with shared Connected App OAuth2 credentials and one MulesoftCloudhubAlerts_CL destination, distinguished by CloudHubVersion; preserved parser access to historical 2.0 data, removed Basic for new CCF connections and corrected ARM workspace resolution. Simplified the CCF configuration UI, documented snapshots and migration, and changed Alerts polling to every 24 hours with a 48-hour connectivity window to reduce repeated collection without claiming ingestion deduplication. |
| 3.2.1       | 17-08-2026                    | Promoted MuleSoft CloudHub Alerts CCF connector from Public Preview to GA. |
| 3.2.0       | 02-07-2026                    | Fixed Data Connectors Count issue on UI. |
| 3.1.0       | 17-06-2026                    | Added MuleSoft CloudHub `Alerts` CCF Connector & `Logs` CCF Push Connector for real-time log streaming via Log4j HTTP appender.<br> Updated Definition file by removing empty instructions. |
| 3.0.2       | 09-09-2024                    | Updated the python runtime version to 3.11         |
| 3.0.1       | 13-06-2024                    | Updated **Data Connector** instructions to notify Cloudhub Application support.     |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

