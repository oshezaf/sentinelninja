# Cisco Cloud Security - Hack Tool User-Agent Detected

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Detects suspicious user agent strings used by known hack tools

| Attribute | Value |
|:----------|:------|
| **Type** | Defender Custom Detection |
| **Solution** | [CiscoUmbrella](../solutions/ciscoumbrella.md) |
| **ID** | `xdr-8d537f3c-094f-430c-a588-8a87da36ee3a` |
| **Content Version** | `3.3.4` |
| **Schema Version** | `1.0.0` |
| **Resource Type** | `Microsoft.Security/detectionRules` |
| **API Version** | `2026-06-01-preview` |
| **Deployment Scope** | tenant |
| **Query Surface** | advanced_hunting |
| **Severity** | medium |
| **Status** | disabled |
| **Kind** | CustomDetection |
| **Tactics** | Execution, Discovery, LateralMovement, Collection, CommandAndControl, Exfiltration |
| **Techniques** | T1059, T1046, T1021, T1557, T1102, T1020 |
| **Required Connectors** | [CiscoUmbrellaConnector](../connectors/ciscoumbrellaconnector.md), [CiscoUmbrellaDataConnector](../connectors/ciscoumbrelladataconnector.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CiscoUmbrella/XDR%20Detections/CiscoUmbrellaHackToolUserAgentDetected.yaml) |

## Content Provenance

| Evidence | Value |
|:---------|:------|
| **Provenance** | converted |
| **Source Content** | `Analytic Rules/CiscoUmbrellaHackToolUserAgentDetected.yaml` (AnalyticsRule) — ID `8d537f3c-094f-430c-a588-8a87da36ee3a` |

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
| [`CiscoUmbrellaAdminAudit_CL`](../tables/ciscoumbrellaadminaudit-cl.md) | ✓ | ✓ | ✓ |
| [`CiscoUmbrellaCloudFirewall_CL`](../tables/ciscoumbrellacloudfirewall-cl.md) | ? | ✓ | ? |
| [`CiscoUmbrellaDLP_CL`](../tables/ciscoumbrelladlp-cl.md) | ? | ✓ | ? |
| [`CiscoUmbrellaDNS_CL`](../tables/ciscoumbrelladns-cl.md) | ? | ✓ | ? |
| [`CiscoUmbrellaFileEvent_CL`](../tables/ciscoumbrellafileevent-cl.md) | ? | ✓ | ? |
| [`CiscoUmbrellaIPS_CL`](../tables/ciscoumbrellaips-cl.md) | ? | ✓ | ? |
| [`CiscoUmbrellaRemoteAccessVPN_CL`](../tables/ciscoumbrellaremoteaccessvpn-cl.md) | ? | ✓ | ? |
| [`CiscoUmbrellaWebTraffic_CL`](../tables/ciscoumbrellawebtraffic-cl.md) | ? | ✓ | ? |
| [`CiscoUmbrellaZeroTrustAccessFlow_CL`](../tables/ciscoumbrellazerotrustaccessflow-cl.md) | ? | ✓ | ? |
| [`CiscoUmbrellaZeroTrustAccess_CL`](../tables/ciscoumbrellazerotrustaccess-cl.md) | ? | ✓ | ? |
| [`Cisco_Umbrella_audit_CL`](../tables/cisco-umbrella-audit-cl.md) 🔶 | ✗ | ✓ | ✗ |
| [`Cisco_Umbrella_cloudfirewall_CL`](../tables/cisco-umbrella-cloudfirewall-cl.md) 🔶 | ✓ | ✓ | ✓ |
| [`Cisco_Umbrella_dlp_CL`](../tables/cisco-umbrella-dlp-cl.md) 🔶 | ✗ | ✓ | ✗ |
| [`Cisco_Umbrella_dns_CL`](../tables/cisco-umbrella-dns-cl.md) 🔶 | ✓ | ✓ | ✓ |
| [`Cisco_Umbrella_fileevent_CL`](../tables/cisco-umbrella-fileevent-cl.md) 🔶 | ✗ | ✓ | ✗ |
| [`Cisco_Umbrella_intrusion_CL`](../tables/cisco-umbrella-intrusion-cl.md) 🔶 | ✗ | ✓ | ✗ |
| [`Cisco_Umbrella_ip_CL`](../tables/cisco-umbrella-ip-cl.md) 🔶 | ✓ | ✓ | ✓ |
| [`Cisco_Umbrella_proxy_CL`](../tables/cisco-umbrella-proxy-cl.md) 🔶 | ✓ | ✓ | ✓ |
| [`Cisco_Umbrella_ravpnlogs_CL`](../tables/cisco-umbrella-ravpnlogs-cl.md) 🔶 | ✗ | ✓ | ✗ |
| [`Cisco_Umbrella_ztaflow_CL`](../tables/cisco-umbrella-ztaflow-cl.md) 🔶 | ✗ | ✓ | ✗ |
| [`Cisco_Umbrella_ztna_CL`](../tables/cisco-umbrella-ztna-cl.md) 🔶 | ✗ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Defender Custom Detections](defender-custom-detections.md) · [Back to CiscoUmbrella](../solutions/ciscoumbrella.md)

