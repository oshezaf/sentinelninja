# DugganUSA - key-shaped secret written to your logs

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Identifies a key or token in a recognized format written to one of your logs: AWS access keys, GitHub tokens, Slack tokens, Stripe live keys, Anthropic, OpenAI and Google API keys, npm tokens, Azure storage account keys and SAS signatures, private keys (PEM), DugganUSA keys, JWTs and opaque bearer tokens. Anyone who can read that log can use the secret. The alert never contains the secret: it carries the type, the tables and columns, a hint (at most one sixth of the value) and a fingerprint, the

| Attribute | Value |
|:----------|:------|
| **Type** | Analytic Rule |
| **Solution** | [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md) |
| **ID** | `67dbf549-159a-45b8-bbec-ab719f890544` |
| **Severity** | High |
| **Status** | Available |
| **Kind** | Scheduled |
| **Tactics** | CredentialAccess |
| **Techniques** | T1552 |
| **Required Connectors** | [Syslog](../connectors/syslog.md), [AzureActivity](../connectors/azureactivity.md), [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md), [CEF](../connectors/cef.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/DugganUSA%20Threat%20Intelligence/Analytic%20Rules/DugganUSALeakedSecretInLogs.yaml) |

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

↑ [Back to Analytic Rules](analytic-rules.md) · [Back to DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)

