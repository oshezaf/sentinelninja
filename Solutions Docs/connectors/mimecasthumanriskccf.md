# Mimecast Human Risk (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Mimecast.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `MimecastHumanRiskCCF` |
| **Publisher** | Mimecast |
| **Used in Solutions** | [Mimecast](../solutions/mimecast.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [MimecastHumanRisk_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Mimecast/Data%20Connectors/MimecastHumanRisk_ccf/MimecastHumanRisk_ConnectorDefinition.json) |
| **DCR Definition Files** | [MimecastHumanRisk_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Mimecast/Data%20Connectors/MimecastHumanRisk_ccf/MimecastHumanRisk_DCR.json) |
| **CCF Configuration** | [MimecastHumanRisk_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Mimecast/Data%20Connectors/MimecastHumanRisk_ccf/MimecastHumanRisk_PollerConfig.json) |
| **CCF Capabilities** | `OAuth2`, `Paging`, `POST` |

The data connector for [Mimecast Human Risk](https://integrations.mimecast.com/tech-partners/microsoft-sentinel/) provides customers with visibility into the human risk posture of their organization within Microsoft Sentinel. The data connector provides pre-created dashboards to allow analysts to view risk trends, understand which behaviors and attacks drive risk, and identify the individuals, departments and locations with the highest human risk.  

The Mimecast Human Risk data included within the connector are: 

- Organization risk trends 

- Behaviors 

- Attacks 

- Individuals



## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`MimecastHumanRisk_Attacks_CL`](../tables/mimecasthumanrisk-attacks-cl.md) | ? | ✓ | ? |
| [`MimecastHumanRisk_Behaviors_CL`](../tables/mimecasthumanrisk-behaviors-cl.md) | ? | ✓ | ? |
| [`MimecastHumanRisk_Individuals_CL`](../tables/mimecasthumanrisk-individuals-cl.md) | ? | ✓ | ? |
| [`MimecastHumanRisk_Organization_CL`](../tables/mimecasthumanrisk-organization-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Mimecast API 2.0 application**: A Mimecast API 2.0 application (Client ID and Client Secret) with the Human Risk READ permission.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Create a Mimecast API 2.0 application**

1. Sign in to the Mimecast Administration Console.
2. Go to **Integrations** > **API and Platform Integrations** and create (or open) an API 2.0 application.
3. Grant the application the **Human Risk - Read** permission.
4. Copy the **Client ID** and **Client Secret**.
5. Identify your regional API base URL: `https://api.services.mimecast.com` (global), `https://uk-api.services.mimecast.com` (UK) or `https://us-api.services.mimecast.com` (US).

**2. Connect**

Enter the details below and click Connect.
- **Mimecast API Base URL**: https://api.services.mimecast.com

ℹ️ Required. Include https:// and do not add a trailing slash.
- **Client ID**: Mimecast API 2.0 Client ID
- **Client Secret**: (password field)

ℹ️ Required. Use the Client ID and Client Secret from step 1.
- **Months of data to request**: 3

ℹ️ Required. Whole number of months, minimum 1 (the Mimecast API accepts 1 to 12; default 3), sent as monthsBack to the organization, behaviors and attacks endpoints. For behaviors and attacks it counts calendar months from the 1st of the starting month through today (1 = month-to-date). It does not apply to the individuals search.
- **Polling interval** (select)
  - 1 hour
  - 4 hours
  - 8 hours
  - 12 hours
  - 24 hours
  - ... and 2 more options

ℹ️ Required. Select how often Sentinel queries the Mimecast Human Risk API (12 hours is recommended). Each poll writes a new snapshot, so shorter intervals increase ingestion volume. The Mimecast rate limits are far above what this connector uses.
- Click 'Connect' to establish connection

**3. Verify the connection (post deployment)**

After you click **Connect**, verify that the connector is working:
1. The connector status changes to **Connected** and **Data received** shows the last received time. The first data can take up to 30 minutes to appear.
2. In **Logs**, run the below query to confirm that data is arriving in all four tables:
```
union withsource=TableName MimecastHumanRisk_Organization_CL, MimecastHumanRisk_Behaviors_CL, MimecastHumanRisk_Attacks_CL, MimecastHumanRisk_Individuals_CL
| summarize Records = count(), LastReceived = max(TimeGenerated) by TableName
```
3. Confirm that the parsers return data, for example `MimecastHumanRiskIndividuals | take 10`.
4. If a table stays empty, check the **Mimecast API Base URL**, the **Client ID**, the **Client Secret** and that the application has the **Human Risk - Read** permission, then disconnect and connect again.
5. Each poll adds a new snapshot at the selected polling interval. Open the **Mimecast Human Risk Workbook** to view the latest data.

## Additional Documentation

> 📄 *Source: [Mimecast\Data Connectors\MimecastHumanRisk_ccf\README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Mimecast\Data Connectors\MimecastHumanRisk_ccf\README.md)*

# Mimecast Human Risk (CCF)

Codeless Connector Framework (CCF) data connector for the [Mimecast Human Risk API](https://developer.services.mimecast.com/docs/human-risk/1/overview).
One Connect deploys four `RestApiPoller` rules that share a single OAuth 2.0 client-credentials configuration.

| Poller | Endpoint | Table | Events path |
|---|---|---|---|
| Organization | `GET /human-risk/v1/organization` (`monthsBack` = user setting, `fields=attackTotal,riskResponses,totals.*`) | `MimecastHumanRisk_Organization_CL` | `$.trends[*]` and `$.totals` |
| Behaviors | `GET /human-risk/v1/organization/behaviors` (`monthsBack` = user setting, `fields=events`) | `MimecastHumanRisk_Behaviors_CL` | `$.behaviors[*]` |
| Attacks | `GET /human-risk/v1/organization/attacks` (`monthsBack` = user setting, `fields=attackTypes`) | `MimecastHumanRisk_Attacks_CL` | `$` |
| Individuals | `POST /human-risk/v1/individuals/search` (no filter: all individuals, `pageSize=1000`, all optional fields) | `MimecastHumanRisk_Individuals_CL` | `$.individuals[*]` |

## Prerequisites
- A Mimecast API 2.0 application (Client ID / Client Secret) with the **Human Risk READ** permission.
- Your regional API base URL: `https://api.services.mimecast.com` (global), `https://uk-api.services.mimecast.com` or `https://us-api.services.mimecast.com` (no trailing slash).

## Configuration (connector page)
- **Mimecast API Base URL**, **Client ID**, **Client Secret**: required.
- **Months of data to request**: whole number 1-12 (default 3). Applied as `monthsBack` to the three organization endpoints. Not used by the individuals search.
- **Polling interval**: dropdown (1, 4, 8, 12, 24, 48 hours, 7 days; default 12 hours). Applied as `queryWindowInMin` to all pollers.

## Behavior notes
- The API has no event timestamps or time-window parameters. Each poll writes a snapshot and `TimeGenerated` is the ingestion time. Use `arg_max(TimeGenerated, *)` to get the latest snapshot (see the connector sample queries and the workbook).
- The organization response holds the monthly rows under `trends` and one aggregate `totals` object. Both land in `MimecastHumanRisk_Organization_CL`; the totals row has an empty `Month`.
- Individuals are paged with `meta.nextPage` -> `pageToken`. The request body is an empty `{}` (no filters, default sort `humanRiskScore:desc`), so every individual is ingested. Add a `filters` object to `queryParametersTemplate` in `MimecastHumanRisk_PollerConfig.json` to narrow it.
- Rate limits (per tenant): organization endpoints 10 RPS / 120 req/min, individuals search 2 RPS / 30 req/min. Pollers use `rateLimitQPS: 1`.

## Files
- `Data Connectors/MimecastHumanRisk_ccf/` - connector definition (UI), DCR, tables, pollers.
- Package with `Tools/Create-Azure-Sentinel-Solution/V3/createSolutionV3.ps1`.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

