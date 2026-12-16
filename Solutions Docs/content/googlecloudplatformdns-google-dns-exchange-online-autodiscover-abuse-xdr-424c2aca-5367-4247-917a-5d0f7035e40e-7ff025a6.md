# Google DNS - Exchange online autodiscover abuse

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Detects possible Exchange online autodiscover abuse.

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Custom Detection |
| **Solution** | [GoogleCloudPlatformDNS](../solutions/googlecloudplatformdns.md) |
| **ID** | `xdr-424c2aca-5367-4247-917a-5d0f7035e40e` |
| **Content Version** | `3.2.2` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/detectionRules` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Severity** | medium |
| **Status** | disabled |
| **Kind** | CustomDetection |
| **Tactics** | InitialAccess, CredentialAccess |
| **Techniques** | T1566, T1187 |
| **Required Connectors** | [GCPDNSDataConnector](../connectors/gcpdnsdataconnector.md), [GCPDNSLogsCCPDefinition](../connectors/gcpdnslogsccpdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/GoogleCloudPlatformDNS/XDR%20Detections/GCPDNSExchangeAutodiscoverAbuse.yaml) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | converted |
| **Source Content** | `Analytic Rules/GCPDNSExchangeAutodiscoverAbuse.yaml` (AnalyticsRule) — ID `424c2aca-5367-4247-917a-5d0f7035e40e` |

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

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`GCPDNS`](../tables/gcpdns.md) | ✓ | ✓ | ✓ |
| [`GCP_DNS_CL`](../tables/gcp-dns-cl.md) 🔶 | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Defender Custom Detections](defender-custom-detections.md) · [Back to GoogleCloudPlatformDNS](../solutions/googlecloudplatformdns.md)

