# Credential errors stateful anomaly on database

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This query batches of distinct SQL queries that failed with error codes that might indicate malicious attempts to gain illegitimate access to the data. When Brute Force attacks are attempted, majority of logins will use wrong credentials, thus will fail with error code 18456. Thus, if we see a large number of logins with such error codes, this could indicate Brute Force attack.

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Custom Detection |
| **Solution** | [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md) |
| **ID** | `xdr-daa32afa-b5b6-427d-93e9-e32f3f359dd7` |
| **Content Version** | `3.1.0` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/detectionRules` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Severity** | medium |
| **Status** | disabled |
| **Kind** | CustomDetection |
| **Tactics** | InitialAccess, CredentialAccess |
| **Techniques** | T1190, T1110 |
| **Required Connectors** | [AzureSql](../connectors/azuresql.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Azure%20SQL%20Database%20solution%20for%20sentinel/XDR%20Detections/Detection-ErrorsCredentialStatefulAnomalyOnDatabase.yaml) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | converted |
| **Source Content** | `Analytic Rules/Detection-ErrorsCredentialStatefulAnomalyOnDatabase.yaml` (AnalyticsRule) — ID `daa32afa-b5b6-427d-93e9-e32f3f359dd7` |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `payload_and_registration` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | `Category == "SQLSecurityAuditEvents"` | ✗ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Defender Custom Detections](defender-custom-detections.md) · [Back to Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md)

