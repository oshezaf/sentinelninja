# ⚠️ XposedOrNot

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/XposedOrNot.svg" alt="XposedOrNot Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | XposedOrNot |
| **Support Tier** | Partner |
| **Support Link** | [https://plus.xposedornot.com/contact](https://plus.xposedornot.com/contact) |
| **Categories** | Security - Threat Intelligence,Identity |
| **Version** | 3.0.0 |
| **Author** | XposedOrNot - help@xposedornot.com |
| **First Published** | 2026-11-11 |
| **Last Updated** | 2026-11-11 |
| **Solution Folder** | [XposedOrNot](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/XposedOrNot) |

The [XposedOrNot](https://xposedornot.com) solution for Microsoft Sentinel ingests breach exposure data for your verified domains and raises incidents when new exposures appear, so compromised accounts can be remediated before they are abused.

**Key Features:**
- Breach exposure monitoring for every domain verified in your XposedOrNot account
- Incidents for new breach exposures, with severity raised for plaintext and easy to crack passwords
- Configurable refresh schedule and API key entry on the data connector page
- Workbook for breach exposure analytics, risk breakdown and trends

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Codeless Connector Framework (CCF)](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

b. [Azure Monitor Data Collection Rules](https://learn.microsoft.com/azure/azure-monitor/essentials/data-collection-rule-overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **1 data connector(s)**:

- [XposedOrNot Breach Intelligence (via Codeless Connector Framework)](../connectors/xposedornot.md)

## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`XposedOrNotBreachCatalog_CL`](../tables/xposedornotbreachcatalog-cl.md) | [XposedOrNot Breach Intelligence (via Codeless Connector Framework)](../connectors/xposedornot.md) | Analytics, Workbooks |
| [`XposedOrNotExposures_CL`](../tables/xposedornotexposures-cl.md) | [XposedOrNot Breach Intelligence (via Codeless Connector Framework)](../connectors/xposedornot.md) | Analytics |

## Content Items

This solution includes **3 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 1 |
| Workbooks | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [XposedOrNot - New Breach Exposure Detected](../content/xposedornot-xposedornot-new-breach-exposure-detected-4fefb861-f370-4196-a9fd-07fe1ddbdcfc-b4b8f9c7.md) | Medium | InitialAccess, CredentialAccess | [`XposedOrNotBreachCatalog_CL`](../tables/xposedornotbreachcatalog-cl.md)<br>[`XposedOrNotExposures_CL`](../tables/xposedornotexposures-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [XposedOrNotBreachIntelligence](../content/xposedornot-xposedornotbreachintelligence-085e0ed8.md) | - | [`XposedOrNotBreachCatalog_CL`](../tables/xposedornotbreachcatalog-cl.md) |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [XposedOrNotBreachExposures](../parsers/xposedornotbreachexposures.md) | - | [`XposedOrNotBreachCatalog_CL`](../tables/xposedornotbreachcatalog-cl.md) *(read)* |

## Additional Documentation

> 📄 *Source: [XposedOrNot/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/XposedOrNot/README.md)*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/XposedOrNot.svg" alt="XposedOrNot Logo" width="75" height="75">

## Overview

The XposedOrNot solution for Microsoft Sentinel ingests breach exposure data for your verified domains and raises incidents when new exposures appear.

[XposedOrNot](https://xposedornot.com) tracks exposed records across verified data breaches. Any domain you verify in your XposedOrNot account is monitored automatically on the next poll.

## Solution Contents

| Content Type | Name | Description |
|--------------|------|-------------|
| **Data Connector** | XposedOrNot Breach Intelligence | Codeless Connector Framework (CCF) connector that polls the XposedOrNot API on the schedule you choose |
| **Parser** | XposedOrNotBreachExposures | Joins exposed email addresses with breach details and returns one row per email and breach |
| **Analytic Rule** | XposedOrNot - New Breach Exposure Detected | Creates an incident for each new breach affecting a monitored domain |
| **Workbook** | XposedOrNot Breach Intelligence | Exposure analytics, risk breakdown and timeline views |

## Prerequisites

- Microsoft Sentinel-enabled Log Analytics workspace
- XposedOrNot API key:
  - **Community (free)**: [XposedOrNot dashboard](https://xposedornot.com/dashboard)
  - **Enterprise**: [plus.xposedornot.com](https://plus.xposedornot.com)
  - Help: [how to get an API key for domain breach data](https://xposedornot.com/faq#collapse102)
- At least one domain verified in your XposedOrNot account

## Setup

1. In **Microsoft Sentinel** > **Content hub**, search for "XposedOrNot" and select **Install**.
2. Open **Data connectors** > **XposedOrNot Breach Intelligence** > **Open connector page**.
3. Enter your API key, choose a refresh schedule (every hour, 6 hours, 12 hours or day) and select **Connect**.
4. In **Analytics** > **Rule templates**, create a rule from **XposedOrNot - New Breach Exposure Detected**. The rule is installed as a template and raises no incidents until you create it.
5. In **Workbooks** > **Templates**, save **XposedOrNot Breach Intelligence** to view the dashboard.

The first data can take up to 30 minutes to appear after you connect. Exposures are refreshed on the schedule you choose; the breach catalog is refreshed once a day.

To change the API key or the refresh schedule, disconnect and connect again.

## How alerting works

- The first sync of each domain is a baseline and raises no incidents.
- After that, every breach that newly affects a monitored domain raises one alert listing the number of exposed email addresses.
- Breaches added to XposedOrNot in the last 7 days are always reported, including on the first sync.
- Severity is High when the breach exposed plaintext or easy to crack passwords, otherwise Medium.

## Data Schema

**Table:** `XposedOrNotExposures_CL`

| Column | Type | Description |
|--------|------|-------------|
| TimeGenerated | datetime | Ingestion timestamp |

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                 |
|-------------|--------------------------------|-------------------------------------------------------------------------------------|
| 3.0.0       | 11-11-2026                     | Initial Solution Release with **CCF Data Connector**, **Parser**, **Analytic Rule** and **Workbook** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

