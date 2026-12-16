# KELA Identity Guard Unresolved Incident

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Identifies unresolved incidents ingested from the KELA Identity Guard API, regardless of their original severity.

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [KELAIdentityGuard](../solutions/kelaidentityguard.md) |
| **ID** | `1399A2AA-F54D-4265-A405-3CCE11BE226C` |
| **Severity** | Medium |
| **Status** | Available |
| **Kind** | Scheduled |
| **Tactics** | CredentialAccess, InitialAccess |
| **Techniques** | T1078, T1555 |
| **Required Connectors** | [KELAIdentityGuardCCFConnector](../connectors/kelaidentityguardccfconnector.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/KELAIdentityGuard/Analytic%20Rules/KELAIdentityGuard_Unresolved_Detection.yaml) |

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
| [`KELA_IdentityGuard_Incidents_CL`](../tables/kela-identityguard-incidents-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Analytic Rules](analytic-rules.md) · [Back to KELAIdentityGuard](../solutions/kelaidentityguard.md)

