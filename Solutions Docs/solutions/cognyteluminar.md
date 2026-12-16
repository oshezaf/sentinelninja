# Luminar Threat Intelligence for Microsoft Sentinel

*Solution: CognyteLuminar*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/CognyteLuminar.svg" alt="CognyteLuminar Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Cognyte Luminar |
| **Support Tier** | Partner |
| **Support Link** | [https://www.cognyte.com/contact/](https://www.cognyte.com/contact/) |
| **Categories** | Security - Automation (SOAR),Security - Threat Intelligence |
| **Version** | 3.2.2 |
| **Author** | Cognyte |
| **First Published** | 2023-09-15 |
| **Solution Folder** | [CognyteLuminar](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CognyteLuminar) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/cognytetechnologiesisraelltd.microsoft-sentinel-solution-cognyte-luminar) · Popularity: ⚪ Very Low (0%) |

The [Cognyte Luminar](https://www.cognyte.com/) solution for Microsoft Sentinel ingests Luminar threat intelligence from the IOCs and Cyber Feeds collections as STIX 2.1 indicators, threat actors, identities and relationships. Indicators from Cyber Feeds are enriched with context from Luminar reports, and expired indicators are skipped. The data lands in the ThreatIntelIndicators and ThreatIntelObjects tables for use by threat intelligence analytics rules, hunting and investigation.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Microsoft Sentinel threat intelligence upload API](https://learn.microsoft.com/azure/sentinel/stix-objects-api)

b. [Azure Functions](https://azure.microsoft.com/services/functions/#overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Cognyte Luminar Threat Intelligence](../connectors/cognyteluminar.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ThreatIntelObjects`](../tables/threatintelobjects.md) | [Cognyte Luminar Threat Intelligence](../connectors/cognyteluminar.md) | - |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | [Cognyte Luminar Threat Intelligence](../connectors/cognyteluminar.md) | - |

## Additional Documentation

> 📄 *Source: [CognyteLuminar/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CognyteLuminar/README.md)*

# Cognyte Luminar Threat Intelligence for Microsoft Sentinel

Version 3.2.2

This solution brings Cognyte Luminar threat intelligence into Microsoft Sentinel. An Azure Function pulls indicators of compromise and their threat context from Luminar and uploads them through the [Microsoft Sentinel threat intelligence upload API](https://learn.microsoft.com/azure/sentinel/stix-objects-api). The data lands in the `ThreatIntelIndicators` and `ThreatIntelObjects` tables. From there, threat intelligence analytics rules, the Threat intelligence page and your own queries can use it.

**What is ingested**

- **IOCs collection.** URL and IPv4 indicators, with Luminar's confidence score, labels and expiry date.
- **Cyber Feeds collection.** File-hash, IPv4 and domain indicators, the threat actors and targeted organisations around them, and the relationships between them. Indicators are tagged with related malware, actors and campaigns from Luminar reports.
- **Not ingested.** Expired indicators are skipped. Leaked Records are not sent, because that collection describes compromised accounts rather than indicators.

## Before you start

You need:

- A Log Analytics workspace with Microsoft Sentinel enabled.
- A Luminar API account. For access, contact luminar@cognyte.com.
- Permission to register an application in Microsoft Entra ID.
- **Owner**, **User Access Administrator** or **Role Based Access Control Administrator** on the workspace, to assign a role to that application. Contributor is not enough.
- **Contributor** on the resource group where the Function App will be created.

Steps 1 to 3 collect the values that the deployment template asks for in step 5. Note each one as you go:

| Value | Where you get it | Template parameter |
|---|---|---|
| Workspace ID | Step 1 | `WorkspaceID` |
| Workspace resource ID | Step 1 | `AppInsightsWorkspaceResourceID` |
| Directory (tenant) ID | Step 2 | `TenantID` |
| Application (client) ID | Step 2 | `ApplicationID` |
| Client secret value | Step 2 | `ClientSecret` |
| Luminar Account ID, Client ID and Client Secret | Cognyte | `LuminarAPIAccountID`, `LuminarAPIClientID`, `LuminarAPIClientSecret` |

## Step 1. Identify the Microsoft Sentinel workspace

1. In the Azure portal, open **Log Analytics workspaces** and select the workspace that Microsoft Sentinel uses.
2. On the **Overview** page, copy the **Workspace ID**. It is a GUID.
3. Still on the Overview page, select **JSON View** and copy the **Resource ID**. It starts with `/subscriptions/`.

## Step 2. Register a Microsoft Entra application

1. Open **Microsoft Entra ID > App registrations > New registration**.
2. Enter a name, for example `CognyteLuminar-Sentinel`. Keep the default account type, leave the redirect URI empty, and select **Register**.
3. On the application's **Overview** page, copy the **Application (client) ID** and the **Directory (tenant) ID**.

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|-------------|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 3.2.2       | 25-11-2026                     | Moved ingestion from the retired Microsoft Graph tiIndicators API to the Microsoft Sentinel STIX objects upload API (ThreatIntelIndicators / ThreatIntelObjects). Native STIX 2.1 pass-through for the `iocs` and `cyberfeeds` collections, including threat actors, identities and relationships; Cyber Feeds indicators enriched from Luminar reports. Expired indicators are no longer uploaded. Per-collection checkpoints saved after each uploaded batch, with a 25-minute run budget per execution. New settings: WorkspaceID, LuminarBaseURL, LuminarCollections, DefaultIndicatorValidityDays, DefaultConfidence, TLPLevel. The Entra app now needs the Microsoft Sentinel Contributor role on the workspace instead of a Graph permission. Leaked records are no longer converted into indicators. |
| 3.0.2       | 15-04-2025                     | Added Cognyte Luminar Taxii Server                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 3.0.1       | 07-08-2024                     | Updated the python runtime version to 3.11                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 3.0.0       | 15-09-2023                     | Initial Solution Release                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

