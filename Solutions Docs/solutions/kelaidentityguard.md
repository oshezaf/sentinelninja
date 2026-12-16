# ⚠️ KELAIdentityGuard

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/kela-logo-72px.svg" alt="KELAIdentityGuard Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | KELA Cyber |
| **Support Tier** | Partner |
| **Support Link** | [https://www.kelacyber.com/contact-us/](https://www.kelacyber.com/contact-us/) |
| **Categories** | Security - Threat Protection,Security - Others |
| **Version** | 3.0.0 |
| **Author** | KELA Cyber |
| **First Published** | 2026-08-06 |
| **Last Updated** | 2026-08-06 |
| **Solution Folder** | [KELAIdentityGuard](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KELAIdentityGuard) |

The [KELA Identity Guard](https://docs.ke-la.com/kela-docs) solution for Microsoft Sentinel provides the capability to ingest [KELA Identity Guard events and incidents](https://docs.ke-la.com/kela-docs) into your Microsoft Sentinel workspace, enabling correlation, analytics, and automated response.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Codeless Connector Framework (CCF)](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)

b. [Azure Monitor Data Collection Rules](https://learn.microsoft.com/azure/azure-monitor/essentials/data-collection-rule-overview)

c. [Log Analytics workspace](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [KELA - Identity Guard Connector](../connectors/kelaidentityguardccfconnector.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`KELA_IdentityGuard_Incidents_CL`](../tables/kela-identityguard-incidents-cl.md) | [KELA - Identity Guard Connector](../connectors/kelaidentityguardccfconnector.md) | Analytics |

## Content Items

This solution includes **1 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [KELA Identity Guard Unresolved Incident](../content/kelaidentityguard-kela-identity-guard-unresolved-incident-1399a2aa-f54d-4265-a405-3cce11be226c-dfcc6c1e.md) | Medium | CredentialAccess, InitialAccess | [`KELA_IdentityGuard_Incidents_CL`](../tables/kela-identityguard-incidents-cl.md) |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|-------------|--------------------------------|--------------------|
| 3.0.0       | 07-10-2026                     | Initial Solution Release. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

