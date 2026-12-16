# Zoom Reports

*Solution: ZoomReports*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="ZoomReports Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Application |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-23 |
| **Last Updated** | 2026-12-14 |
| **Solution Folder** | [ZoomReports](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ZoomReports) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-zoomreports) · Popularity: ⚪ Very Low (0%) |

The [Zoom](https://zoom.us/) Reports solution enables you to ingest Zoom Reports' events into Microsoft Sentinel through the [Zoom Report REST API](https://developers.zoom.us/docs/api/)
  
  **Underlying Microsoft Technologies used:**

  This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

  a.	 [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api)

  b.	 [Azure Functions](https://azure.microsoft.com/services/functions/#overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **2 data connector(s)**:

- [[DEPRECATED] Zoom Reports](../connectors/zoom.md)
- [Zoom Reports Connector (via Codeless Connector Framework)](../connectors/zoomreportsconnector.md)

## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ZoomV2_CL`](../tables/zoomv2-cl.md) | [Zoom Reports Connector (via Codeless Connector Framework)](../connectors/zoomreportsconnector.md) | Workbooks |
| [`Zoom_CL`](../tables/zoom-cl.md) | [[DEPRECATED] Zoom Reports](../connectors/zoom.md) | Workbooks |

## Content Items

This solution includes **2 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Workbooks | 1 |
| Parsers | 1 |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [ZoomReports](../content/zoomreports-zoomreports-c76868a1.md) | - | [`ZoomV2_CL`](../tables/zoomv2-cl.md)<br>[`Zoom_CL`](../tables/zoom-cl.md) |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Zoom](../parsers/zoom.md) | - | [`ZoomV2_CL`](../tables/zoomv2-cl.md) *(read)*<br>[`Zoom_CL`](../tables/zoom-cl.md) *(read)* |

## Additional Documentation

> 📄 *Source: [ZoomReports/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ZoomReports/README.md)*

# Deploy a Function App for collecting Zoom data into Azure Sentinel
This function app will be used to get the zoom reports.

## Configure your Zoom API app.
You also need to configure your Zoom account. To do this go to https://marketplace.zoom.us/ and log in with a user who has admin access to your Zoom account i.e. by signin to zoom with your credentials i.e. username/password & zoom verfication code.
1. Select ‘Develop’ in the top right hand corner and click ‘Build App’.
2. Select ‘Server to Server Oauth App’ as your app type.
3. Give your app a name.
4. Fill out the required Basic Information and click continue.
5. App credentials: View your account ID, client ID and client secret. You'll use these credentials to authenticate with Zoom.so copy these credentials
6. Under the Feature Tab enable the ‘Event Subscriptions’ toggle ,Please make sure to disble it.
7. Scopes: Choose Add Scopes to search for and add all scope for  Report, Marketplace, Billing, Meeting and User.
8. Activation: Your app should be activated. If you see errors that prevent activation, please address them. You will not be able to generate an access token to make API calls unless your app is activated.

Once you have done the above steps
1. Get the App credentials from step 5 i.e. account ID, client ID and client secret use it in during deployment.

If you run into issues while creating for [Server to Server Oauth App](https://developers.zoom.us/docs/internal-apps/create/) .

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.2.2       | 04-12-2026                     | Added multi-account support in Zoom Reports CCF connector 3.2.2, with account and connection attribution in `ZoomV2_CL` for new connections. Existing connections continue to collect data without reconfiguration. |
| 3.0.11      | 15-06-2026                     | Deprecate Zoom Reports (using Azure Function) |
| 3.0.10      | 29-04-2026                     | Bump version to 3.0.10 for a new publishing, same connector content as the previous one |
| 3.0.9       | 29-04-2026                     | Update Cloud recording api polling interval to one day with one day delay to reduce duplication |
| 3.0.8       | 27-04-2026                     | ZoomReports CCF Connector GA with updated parser |
| 3.0.7       | 18-03-2026                     | Updated ZoomReports CCF to use a different table name and schema |
| 3.0.6       | 13-03-2026                     | Added ZoomReports CCF Connector Public Preview |
| 3.0.5       | 29-08-2024                     | Updated the python runtime version to 3.11  | 
| 3.0.4       | 26-04-2024                     | Repackaged for fix on parser in maintemplate to have old parsername and parentid                    |
| 3.0.3       | 18-04-2024                     | Repackaged for fix on parser in maintemplate                    |
| 3.0.2       | 10-04-2024                     | Added Azure Deploy button for government portal deployments                    |
| 3.0.1       | 04-12-2023                     | Authentication changes for zoom reports with server to server **Oauth app**     | 
| 3.0.0       | 04-07-2023                     | Fixed broken links for **Data Connector** & Added **Workbook** in Solution content      |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

