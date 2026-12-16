# ASC Compliance and Protection

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insight into regulatory compliance, alert trends, security posture, and more with this workbook based on Azure Security Center data.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.2.0` |
| **Required Connectors** | [AzureSecurityCenter](../connectors/azuresecuritycenter.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/ASC-ComplianceandProtection.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | ASC-ComplianceandProtection |
| **Title** | ASC Compliance and Protection |
| **Provider** | Microsoft Sentinel community |
| **Version** | 1.2.0 |
| **Data Type Dependencies** | SecurityAlert, ProtectionStatus, SecurityRecommendation, SecurityBaseline, SecurityBaselineSummary, Update, ConfigurationChange |
| **Data Connector Dependencies** | AzureSecurityCenter |
| **Logo** | Azure_Sentinel.svg |
| **Preview Images** | ASCCaPBlack.png, ASCCaPWhite.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`ConfigurationChange`](../tables/configurationchange.md) |  | ✓ | ✗ | ✗ |
| [`ProtectionStatus`](../tables/protectionstatus.md) | `ThreatStatusRank != "150"` | ✓ | ✗ | ✗ |
| [`SecurityAlert`](../tables/securityalert.md) |  | ✓ | ✗ | ✓ |
| [`SecurityBaseline`](../tables/securitybaseline.md) | `AnalyzeResult != "Passed"` | ✓ | ✗ | ✗ |
| [`SecurityBaselineSummary`](../tables/securitybaselinesummary.md) |  | ✓ | ✗ | ✗ |
| [`SecurityRecommendation`](../tables/securityrecommendation.md) | `RecommendationState contains "unhealthy"` | ✓ | ✗ | ✗ |
| [`Update`](../tables/update.md) | `UpdateState != "Installed"` | ✓ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

