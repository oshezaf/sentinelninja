# Atlassian Organization Audit

*Solution: AtlassianOrganizationAudit*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/atlassian.svg" alt="AtlassianOrganizationAudit Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.0.4 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2026-07-06 |
| **Last Updated** | 2026-10-26 |
| **Solution Folder** | [AtlassianOrganizationAudit](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/AtlassianOrganizationAudit) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-atlassianorganizationaudit) · Popularity: 🟡 Low (13%) |

The Atlassian Organization Audit solution for Microsoft Sentinel enables ingestion of organization audit events from Atlassian Cloud into Microsoft Sentinel through the Codeless Connector Framework (CCF). It provides comprehensive security monitoring and compliance auditing across Atlassian Cloud products including Jira, Confluence, Bitbucket, Trello, Opsgenie, Statuspage, and Loom. Audit events cover user management, authentication activity, group changes, product access modifications, administrative actions, and policy changes. For more information about the Atlassian Organization Events API, see the official Atlassian documentation: https://developer.atlassian.com/cloud/admin/organization/rest/

Underlying Microsoft Technologies used:
- Microsoft Sentinel
- Azure Monitor Logs
- Data Collection Rules (DCR)
- Codeless Connector Framework (CCF)

Dependencies:
- A valid Atlassian Cloud organization
- An Atlassian API key with the read-only `read:events:admin` OAuth scope
- API access to the Atlassian Organization Events API

## Data Connectors

This solution provides **1 data connector(s)**:

- [Atlassian Organization Audit Events (via Codeless Connector Framework)](../connectors/atlassianauditeventsconnector.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AtlassianAuditEvents_CL`](../tables/atlassianauditevents-cl.md) | [Atlassian Organization Audit Events (via Codeless Connector Framework)](../connectors/atlassianauditeventsconnector.md) | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|---|---|---|
| 3.0.4       | 30-09-2026                     | Updated request and pagination parameters to reduce historical event polling and mitigate API rate limiting. |
| 3.0.3       | 21-09-2026                     | Updated the Atlassian Organization Audit data connector to enable multi-select connection management. |
| 3.0.2       | 13-08-2026                     | Promoted the Atlassian Organization Audit data connector to GA. |
| 3.0.1       | 12-08-2026                     | Updated DCR transformKql to derive TimeGenerated from the event time with fallback to now(), and reduced poller timeout to 30 seconds. |
| 3.0.0 | 06-07-2026 | First version of the Atlassian Organization Audit CCF Connector. <br/> Added Atlassian organization audit events ingestion support using CCF pollers, DCR, and parsers. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

