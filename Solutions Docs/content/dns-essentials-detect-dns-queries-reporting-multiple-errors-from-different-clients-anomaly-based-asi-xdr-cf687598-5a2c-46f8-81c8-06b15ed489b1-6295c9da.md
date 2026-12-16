# Detect DNS queries reporting multiple errors from different clients - Anomaly Based (ASIM DNS Solution)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

'This rule makes use of the series decompose anomaly method to generate an alert when multiple clients report errors for the same DNS query. This rule monitors DNS traffic over a period of 14 days to detect possible similar C2 communication originating from different clients. It utilizes [ASIM](https://aka.ms/AboutASIM) normalization and is applied to any source that supports the ASIM DNS schema. The rule also depends on the "**DNSEssentialsCustomParser**" Parser, so please make sure it is insta

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Custom Detection |
| **Solution** | [DNS Essentials](../solutions/dns-essentials.md) |
| **ID** | `xdr-cf687598-5a2c-46f8-81c8-06b15ed489b1` |
| **Content Version** | `3.1.0` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/detectionRules` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Severity** | medium |
| **Status** | disabled |
| **Kind** | CustomDetection |
| **Tactics** | CommandAndControl |
| **Techniques** | T1568, T1573, T1008 |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/DNS%20Essentials/XDR%20Detections/MultipleErrorsReportedForSameDNSQueryAnomalyBased.yaml) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | converted |
| **Source Content** | `Analytic Rules/MultipleErrorsReportedForSameDNSQueryAnomalyBased.yaml` (AnalyticsRule) — ID `cf687598-5a2c-46f8-81c8-06b15ed489b1` |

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
| [`Anomalies`](../tables/anomalies.md) | ✓ | ✓ | ✓ |
| [`DNS_Summarized_Logs_ipV1_CL`](../tables/dns-summarized-logs-ipv1-cl.md) 🔶 | ? | ✓ | ? |
| [`DNS_Summarized_Logs_ip_CL`](../tables/dns-summarized-logs-ip-cl.md) 🔶 | ? | ✓ | ? |
| [`DNS_Summarized_Logs_sourceInfoV1_CL`](../tables/dns-summarized-logs-sourceinfov1-cl.md) 🔶 | ? | ✓ | ? |
| [`DNS_Summarized_Logs_sourceInfo_CL`](../tables/dns-summarized-logs-sourceinfo-cl.md) 🔶 | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Defender Custom Detections](defender-custom-detections.md) · [Back to DNS Essentials](../solutions/dns-essentials.md)

