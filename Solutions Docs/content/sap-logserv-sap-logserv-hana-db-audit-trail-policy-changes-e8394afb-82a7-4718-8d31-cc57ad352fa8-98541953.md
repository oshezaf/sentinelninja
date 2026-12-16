# SAP LogServ - HANA DB - Audit Trail Policy Changes

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Identifies changes for HANA DB audit trail policies.  Source Action: Create / update existing audit policy in security definitions.  *Data Sources: SAP LogServ - HANA DB (Syslog)*

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [SAP LogServ](../solutions/sap-logserv.md) |
| **ID** | `e8394afb-82a7-4718-8d31-cc57ad352fa8` |
| **Severity** | High |
| **Status** | Available |
| **Kind** | Scheduled |
| **Tactics** | Persistence, LateralMovement, DefenseEvasion |
| **Required Connectors** | [SAPLogServ](../connectors/saplogserv.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SAP%20LogServ/Analytic%20Rules/SAPLogServ-AuditTrailPolicyChanges.yaml) |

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

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`Syslog`](../tables/syslog.md) | `CollectorHostName == "SAPLogServ"`<br>`SourceSystem == "HANADB"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Analytic Rules](analytic-rules.md) · [Back to SAP LogServ](../solutions/sap-logserv.md)

