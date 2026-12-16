# Veeam Security Activities

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

The Veeam Security Activities dashboard shows an aggregated view of security events from your Veeam Backup & Replication servers and Veeam ONE servers, as well as Coveware findings.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Veeam](../solutions/veeam.md) |
| **Content Version** | `1.0.1` |
| **Required Connectors** | [VeeamCustomTablesDataConnector](../connectors/veeamcustomtablesdataconnector.md), [Syslog](../connectors/syslog.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Veeam/Workbooks/VeeamSecurityActivities.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | VeeamSecurityActivitiesWorkbook |
| **Title** | Veeam Security Activities |
| **Provider** | Veeam |
| **Version** | 1.0.1 |
| **Data Type Dependencies** | VeeamMalwareEvents_CL, VeeamAuthorizationEvents_CL, VeeamOneTriggeredAlarms_CL, VeeamSecurityComplianceAnalyzer_CL, VeeamCovewareFindings_CL, Syslog |
| **Data Connector Dependencies** | VeeamCustomTablesDataConnector, Syslog |
| **Logo** | VeeamLogo.svg |
| **Preview Images** | VeeamSecurityActivitiesPreviewWhite1.png, VeeamSecurityActivitiesPreviewWhite2.png, VeeamSecurityActivitiesPreviewWhite3.png, VeeamSecurityActivitiesPreviewWhite4.png, VeeamSecurityActivitiesPreviewWhite5.png, VeeamSecurityActivitiesPreviewBlack1.png, VeeamSecurityActivitiesPreviewBlack2.png, VeeamSecurityActivitiesPreviewBlack3.png, VeeamSecurityActivitiesPreviewBlack4.png, VeeamSecurityActivitiesPreviewBlack5.png |

## Alternative Source Locations

- [Workbooks/VeeamSecurityActivities.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/VeeamSecurityActivities.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`Syslog`](../tables/syslog.md) | `SyslogMessage has "instanceId"`<br>`SyslogMessage has "predefined_alarm_id"`<br>`SyslogMessage has "instanceId"` | ✓ | ✓ | ✓ |
| [`VeeamAuthorizationEvents_CL`](../tables/veeamauthorizationevents-cl.md) |  | ✓ | ✓ | ✓ |
| [`VeeamCovewareFindings_CL`](../tables/veeamcovewarefindings-cl.md) |  | ✓ | ✓ | ✓ |
| [`VeeamMalwareEvents_CL`](../tables/veeammalwareevents-cl.md) |  | ✓ | ✓ | ✓ |
| [`VeeamOneTriggeredAlarms_CL`](../tables/veeamonetriggeredalarms-cl.md) |  | ✓ | ✓ | ✓ |
| [`VeeamSecurityComplianceAnalyzer_CL`](../tables/veeamsecuritycomplianceanalyzer-cl.md) |  | ✓ | ✓ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Veeam](../solutions/veeam.md)

