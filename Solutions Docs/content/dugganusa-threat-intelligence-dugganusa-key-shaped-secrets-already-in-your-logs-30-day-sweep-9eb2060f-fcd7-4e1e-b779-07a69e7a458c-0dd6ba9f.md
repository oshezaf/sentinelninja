# DugganUSA - key-shaped secrets already in your logs (30-day sweep)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Run at install and after any incident: the leaked-secret rule over 30 days. Finds keys and tokens written to your logs. Alerts carry the type, location, a short hint and a SHA-256 fingerprint, never the secret. Missing tables are skipped.

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md) |
| **ID** | `9eb2060f-fcd7-4e1e-b779-07a69e7a458c` |
| **Tactics** | CredentialAccess |
| **Techniques** | T1552 |
| **Required Connectors** | [Syslog](../connectors/syslog.md), [AzureActivity](../connectors/azureactivity.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/DugganUSA%20Threat%20Intelligence/Hunting%20Queries/DugganUSALeakedSecretSweep.yaml) |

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
| [`AppDependencies`](../tables/appdependencies.md) | ✓ | ✗ | ✗ |
| [`AppRequests`](../tables/apprequests.md) | ✓ | ✗ | ✗ |
| [`AppServiceConsoleLogs`](../tables/appserviceconsolelogs.md) | ✓ | ✗ | ✗ |
| [`AppServiceHTTPLogs`](../tables/appservicehttplogs.md) | ✓ | ✗ | ✗ |
| [`AppTraces`](../tables/apptraces.md) | ✓ | ✗ | ✗ |
| [`AzureActivity`](../tables/azureactivity.md) | ✗ | ✗ | ✗ |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | ✗ | ✗ | ✗ |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | ✓ | ✓ | ✓ |
| [`ContainerAppConsoleLogs_CL`](../tables/containerappconsolelogs-cl.md) 🔶 | ? | ✓ | ? |
| [`ContainerLogV2`](../tables/containerlogv2.md) | ✓ | ✗ | ✗ |
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) | ✓ | ✗ | ✓ |
| [`FunctionAppLogs`](../tables/functionapplogs.md) | ✓ | ✗ | ✗ |
| [`SecurityEvent`](../tables/securityevent.md) | ✓ | ✓ | ✓ |
| [`Syslog`](../tables/syslog.md) | ✓ | ✓ | ✓ |
| [`W3CIISLog`](../tables/w3ciislog.md) | ✓ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Hunting Queries](hunting-queries.md) · [Back to DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)

