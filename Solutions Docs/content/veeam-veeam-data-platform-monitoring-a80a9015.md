# Veeam Data Platform Monitoring

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

The Veeam Data Platform Monitoring dashboard shows an aggregated view of job activity on your Veeam Backup & Replication servers.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Veeam](../solutions/veeam.md) |
| **Content Version** | `1.0.1` |
| **Required Connectors** | [Syslog](../connectors/syslog.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Veeam/Workbooks/VeeamDataPlatformMonitoring.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | VeeamDataPlatformMonitoringWorkbook |
| **Title** | Veeam Data Platform Monitoring |
| **Provider** | Veeam |
| **Version** | 1.0.1 |
| **Data Type Dependencies** | Syslog |
| **Data Connector Dependencies** | Syslog |
| **Logo** | VeeamLogo.svg |
| **Preview Images** | VeeamDataPlatformMontoringPreviewWhite1.png, VeeamDataPlatformMontoringPreviewWhite2.png, VeeamDataPlatformMontoringPreviewWhite3.png, VeeamDataPlatformMontoringPreviewWhite4.png, VeeamDataPlatformMontoringPreviewWhite5.png, VeeamDataPlatformMontoringPreviewBlack1.png, VeeamDataPlatformMontoringPreviewBlack2.png, VeeamDataPlatformMontoringPreviewBlack3.png, VeeamDataPlatformMontoringPreviewBlack4.png, VeeamDataPlatformMontoringPreviewBlack5.png |

## Alternative Source Locations

- [Workbooks/VeeamDataPlatformMonitoring.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/VeeamDataPlatformMonitoring.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`Syslog`](../tables/syslog.md) | `SyslogMessage has "instanceId"` | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Veeam](../solutions/veeam.md)

