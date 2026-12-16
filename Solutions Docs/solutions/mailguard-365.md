# MailGuard 365 for Microsoft Sentinel

*Solution: MailGuard 365*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/MailGuard365_logo.svg" alt="MailGuard 365 Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | MailGuard 365 |
| **Support Tier** | Partner |
| **Support Link** | [https://www.mailguard365.com/support/](https://www.mailguard365.com/support/) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.0.1 |
| **Author** | MailGuard 365 - support@mailguard365.com |
| **First Published** | 2023-05-09 |
| **Last Updated** | 2026-11-26 |
| **Solution Folder** | [MailGuard 365](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/MailGuard%20365) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/mailguardptylimited.microsoft-sentinel-solution-mailguard365) · Popularity: ⚪ Very Low (0%) |

Strengthen your Microsoft 365 email security against advanced zero-day phishing, ransomware & BEC attacks with MailGuard 365 enhanced email security. This Microsoft Sentinel Solution enables you to ingest threat data from MailGuard 365 via the Azure Monitor Logs Ingestion API, using a dedicated Entra application.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [MailGuard 365 Connector (Push)](../connectors/mailguard365.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`MG365ThreatData_CL`](../tables/mg365threatdata-cl.md) | [MailGuard 365 Connector (Push)](../connectors/mailguard365.md) | Hunting, Workbooks |

## Content Items

This solution includes **4 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Hunting Queries | 3 |
| Workbooks | 1 |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [MailGuard 365 - High Confidence Threats](../content/mailguard-365-mailguard-365-high-confidence-threats-5e3aa1a5-5b69-421e-a3ac-32b04cb10353-07810d8b.md) | Reconnaissance | [`MG365ThreatData_CL`](../tables/mg365threatdata-cl.md) |
| [MailGuard 365 - Malware Threats](../content/mailguard-365-mailguard-365-malware-threats-daaae6ad-1fd0-4efa-b571-116689e67a20-d7393225.md) | InitialAccess, Reconnaissance | [`MG365ThreatData_CL`](../tables/mg365threatdata-cl.md) |
| [MailGuard 365 - Phishing Threats](../content/mailguard-365-mailguard-365-phishing-threats-ee15ed10-d355-474e-b8ad-a8bbb76f6d38-26ed447a.md) | InitialAccess, Reconnaissance, CredentialAccess | [`MG365ThreatData_CL`](../tables/mg365threatdata-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [MailGuard365Dashboard](../content/mailguard-365-mailguard365dashboard-efc0fa81.md) | - | [`MG365ThreatData_CL`](../tables/mg365threatdata-cl.md) |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.0.1       | 14-09-2026                     | Migrated data connector from the deprecated HTTP Data Collector API to the Azure Monitor Logs Ingestion API (Codeless Connector Framework Push pattern). Data now lands in the `MG365ThreatData_CL` table via a Data Collection Rule; the legacy `MailGuard365_Threats_CL` table is no longer written to. Updated workbook and hunting queries to the new schema. |
| 3.0.0       | 31-08-2023                     | Initial Solution Release                     |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

