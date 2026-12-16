# Netskope

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights and comprehensive monitoring into Netskope events data by analyzing traffic and user activities.
This workbook provides insights into various Netskope events types such as Cloud Firewall, Network Private Access, Applications, Security Alerts as well as Web Transactions.
You can use this workbook to get visibility in to your Netskope Security Cloud and quickly identify threats, anamolies, traffic patterns, cloud application useage, blocked URL addresses and more.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Netskope](../solutions/netskope.md) |
| **Content Version** | `1.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Netskope/Workbooks/NetskopeEvents.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | NetskopeWorkbook |
| **Title** | Netskope |
| **Provider** | Netskope |
| **Version** | 1.0 |
| **Data Type Dependencies** | Netskope_Events_CL, Netskope_Alerts_CL, Netskope_WebTX_CL |
| **Logo** | Netskope_logo.svg |
| **Preview Images** | Netskope-ApplicationEvents-Black.png, Netskope-ApplicationEvents-White.png, Netskope-SecurityAlerts-DLP-Black.png, Netskope-SecurityAlerts-DLP-White.png, Netskope-NetworkEvents-CFW-Black.png, Netskope-NetworkEvents-CFW-White.png, Netskope-SecurityAlerts-Malsite-Black.png, Netskope-SecurityAlerts-Malsite-White.png, Netskope-NetworkEvents-NPA-Black.png, Netskope-NetworkEvents-NPA-White.png, Netskope-SecurityAlerts-Malware-White.png, Netskope-SecurityAlerts-Malware-Black.png, Netskope-SecurityAlerts-BehaviorAnalytics-Black.png, Netskope-SecurityAlerts-BehaviorAnalytics-White.png, Netskope-SecurityAlerts-Overview-Black.png, Netskope-SecurityAlerts-Overview-White.png, Netskope-SecurityAlerts-CompormisedCredentials-Black.png, Netskope-SecurityAlerts-CompromisedCredentials-White.png, Netskope-WebTransactions-Black.png, Netskope-WebTransactions-White.png |

## Alternative Source Locations

- [Workbooks/NetskopeEvents.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/NetskopeEvents.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`Netskope_Alerts_CL`](../tables/netskope-alerts-cl.md) 🔶 | ? | ✓ | ? |
| [`Netskope_Events_CL`](../tables/netskope-events-cl.md) 🔶 | ? | ✓ | ? |
| [`Netskope_WebTX_CL`](../tables/netskope-webtx-cl.md) 🔶 | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Netskope](../solutions/netskope.md)

