# TI Map Domain entity to PaloAlto

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Identifies a match in Palo Alto data in CommonSecurityLog table from any Domain IOC from TI

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Custom Detection |
| **Solution** | [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md) |
| **ID** | `xdr-418192ba-01b8-4be8-89b7-5b5396a9d062` |
| **Content Version** | `3.1.1` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/detectionRules` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Severity** | medium |
| **Status** | disabled |
| **Kind** | CustomDetection |
| **Tactics** | CommandAndControl |
| **Techniques** | T1071 |
| **Required Connectors** | [MicrosoftDefenderThreatIntelligence](../connectors/microsoftdefenderthreatintelligence.md), [PaloAltoNetworks](../connectors/paloaltonetworks.md), [ThreatIntelligence](../connectors/threatintelligence.md), [ThreatIntelligenceTaxii](../connectors/threatintelligencetaxii.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Threat%20Intelligence%20%28NEW%29/XDR%20Detections/DomainEntity_PaloAlto.yaml) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | converted |
| **Source Content** | `Analytic Rules/DomainEntity_PaloAlto.yaml` (AnalyticsRule) — ID `418192ba-01b8-4be8-89b7-5b5396a9d062` |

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
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `DeviceAction != "block-url"`<br>`DeviceEventClassID == "url"`<br>`DeviceVendor == "Palo Alto Networks"` | ✓ | ✓ | ✓ |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) |  | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Defender Custom Detections](defender-custom-detections.md) · [Back to Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)

