# SonicWall Cloud Secure Edge

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/sonicwall_logo.svg" alt="SonicWall Cloud Secure Edge Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | SonicWall |
| **Support Tier** | Partner |
| **Support Link** | [https://www.sonicwall.com/support](https://www.sonicwall.com/support) |
| **Categories** | Security - Network,Identity |
| **Version** | 3.1.0 |
| **Author** | SonicWall |
| **First Published** | 2026-11-17 |
| **Last Updated** | 2026-12-16 |
| **Solution Folder** | [SonicWall Cloud Secure Edge](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SonicWall%20Cloud%20Secure%20Edge) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/sonicwall-inc.azure-sentinel-solution-sonicwall-cse) · Popularity: ⚪ Very Low (3%) |

The [SonicWall Cloud Secure Edge](https://www.sonicwall.com/products/cloud-secure-edge) (CSE) solution ingests CSE events into Microsoft Sentinel through the CSE events API, and includes a parser, a workbook, analytic rules, and hunting queries for CSE sign-ins, private access, device trust, and Internet Access.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Codeless Connector Framework](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

b. [Azure Monitor Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [SonicWall Cloud Secure Edge Events](../connectors/sonicwallcseevents.md)

## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CSEEvents_CL`](../tables/cseevents-cl.md) | [SonicWall Cloud Secure Edge Events](../connectors/sonicwallcseevents.md) | Analytics, Hunting, Workbooks |
| [`SentinelHealth`](../tables/sentinelhealth.md) | - | Analytics, Workbooks |

## Content Items

This solution includes **16 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 7 |
| Hunting Queries | 7 |
| Workbooks | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [SonicWall CSE - Device trust level dropped to AlwaysDeny](../content/sonicwall-cloud-secure-edge-sonicwall-cse-device-trust-level-dropped-to-alwaysdeny-2dafed9a-a8ea-4696-82ac-63ec6e5a3dab-92fed04a.md) | Medium | DefenseEvasion | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - Event connector failing to fetch data](../content/sonicwall-cloud-secure-edge-sonicwall-cse-event-connector-failing-to-fetch-data-deb9b2cb-3ada-4276-bf1f-b2e3de3adb01-4e0abf45.md) | High | DefenseEvasion | [`SentinelHealth`](../tables/sentinelhealth.md) |
| [SonicWall CSE - Failed Command Center admin login](../content/sonicwall-cloud-secure-edge-sonicwall-cse-failed-command-center-admin-login-efeba9d3-9f43-47b5-8fff-be22e0c62208-aa2df388.md) | Medium | CredentialAccess, InitialAccess | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - Malware download blocked](../content/sonicwall-cloud-secure-edge-sonicwall-cse-malware-download-blocked-8d46a42e-41a7-4f62-8708-57a89f5918da-a329bbbb.md) | High | Execution, InitialAccess | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - No events ingested](../content/sonicwall-cloud-secure-edge-sonicwall-cse-no-events-ingested-3b4df6eb-ad70-4896-a82d-07d27b22f6e8-0fd2b9bd.md) | Medium | DefenseEvasion | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - Repeated access denials for one user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-repeated-access-denials-for-one-user-9bcdb741-9d3d-485d-a6f2-e227c2c1d881-4a42a400.md) | Medium | InitialAccess, Discovery | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - Sign-in from a new country for a user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-sign-in-from-a-new-country-for-a-user-503ad035-2d18-43d5-b059-3ab2e1551707-834d6946.md) | Medium | InitialAccess | [`CSEEvents_CL`](../tables/cseevents-cl.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [SonicWall CSE - Device registrations](../content/sonicwall-cloud-secure-edge-sonicwall-cse-device-registrations-4dbfdb29-3b0d-4d65-8c9f-108d5b2e6c87-49e3f0bb.md) | Persistence | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - Internet Access blocks per user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-internet-access-blocks-per-user-9e3e97b0-450b-4914-ac6d-a9639bf53360-c7521646.md) | CommandAndControl, InitialAccess | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - New users](../content/sonicwall-cloud-secure-edge-sonicwall-cse-new-users-0339edc9-58d5-4496-8c99-9d9af67ad89c-46c18f7d.md) | InitialAccess | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - Private services accessed per user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-private-services-accessed-per-user-85d79a75-92e8-47d3-bef3-b93616f8fb8d-1acbe1a8.md) | Discovery, LateralMovement | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - Service Tunnel sessions per user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-service-tunnel-sessions-per-user-c1d2b481-cf60-45bc-963d-d820c876e33d-7b8300ea.md) | InitialAccess, Persistence | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - Sign-in locations per user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-sign-in-locations-per-user-c2fd48a8-dfb3-439d-8fa8-d3ade70b92a1-92ccea12.md) | InitialAccess | [`CSEEvents_CL`](../tables/cseevents-cl.md) |
| [SonicWall CSE - Top sources of denials](../content/sonicwall-cloud-secure-edge-sonicwall-cse-top-sources-of-denials-747c46b5-9183-4672-af58-dfddbd7d879c-fe3d32fc.md) | InitialAccess, CredentialAccess | [`CSEEvents_CL`](../tables/cseevents-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SonicWallCSEEvents](../content/sonicwall-cloud-secure-edge-sonicwallcseevents-8dfda6af.md) | - | [`CSEEvents_CL`](../tables/cseevents-cl.md)<br>[`SentinelHealth`](../tables/sentinelhealth.md) |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [CSEEvents](../parsers/cseevents.md) | - | [`CSEEvents_CL`](../tables/cseevents-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|-------------|--------------------------------|--------------------|
| 3.1.0       | 01-12-2026                     | Connector reads events from the new CSE API response format (data.events); reconnect the connector after upgrading. Records with no event ID are no longer stored. Connector no longer in preview. Workbook 1.3.0, a new hunting query, and two updated analytic rules. |
| 3.0.0       | 17-11-2026                     | Initial solution release: CCF connector, CSEEvents parser, workbook, 7 analytic rules, and 6 hunting queries. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

