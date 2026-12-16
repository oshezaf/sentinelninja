# Forcepoint Next Generation Firewall (NGFW) Advanced Workbook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain threat intelligence correlated security and application insights on Forcepoint NGFW (Next Generation Firewall). Monitor Forcepoint logging servers health.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Forcepoint NGFW](../solutions/forcepoint-ngfw.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [ThreatIntelligence](../connectors/threatintelligence.md), [CefAma](../connectors/cefama.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Forcepoint%20NGFW/Workbooks/ForcepointNGFWAdvanced.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | ForcepointNGFWAdvanced |
| **Title** | Forcepoint Next Generation Firewall (NGFW) Advanced Workbook |
| **Provider** | Forcepoint |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | CommonSecurityLog, ThreatIntelligenceIndicator |
| **Data Connector Dependencies** | ThreatIntelligence, CefAma |
| **Logo** | FPAdvLogo.svg |
| **Preview Images** | ForcepointNGFWAdvancedWhite.png, ForcepointNGFWAdvancedBlack.png |

## Alternative Source Locations

- [Workbooks/ForcepointNGFWAdvanced.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/ForcepointNGFWAdvanced.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `Activity in "File_Malware-Blocked,URL_Category-Accounting"`<br>`DeviceAction == "Discard"`<br>`DeviceAction != "Discard"`<br>`DeviceAction != "Terminate"`<br>`DeviceFacility == "Inspection"`<br>`DeviceProduct in "Alert,Audit"`<br>`DeviceVendor in "FORCEPOINT,Forcepoint"`<br>`Message contains "Login succeeded"`<br>`Message contains "Logout"`<br>`Message contains "created"`<br>`Message contains "modified"` | ✓ | ✓ | ✓ |
| [`Heartbeat`](../tables/heartbeat.md) |  | ✗ | ✗ | ✗ |
| [`Perf`](../tables/perf.md) | `CounterName contains "Processor Time"` | ✓ | ✗ | ✗ |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) |  | ✓ | ✓ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Forcepoint NGFW](../solutions/forcepoint-ngfw.md)

