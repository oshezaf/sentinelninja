# Data Security - Sensitive Data Impact Assessment

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Identify sensitive data blast radius (i.e., who accessed sensitive data, what kinds of sensitive data, from where and when) in a given data security incident investigation or as part of Threat Hunting. Prioritize your investigation based on insights provided with integrations with Watchlists(VIPUsers, TerminatedEmployees and HighValueAssets), Threat Intelligence feed, UEBA baselines and much more.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.9.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/DSTIMWorkbook.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | DSTIMWorkbook |
| **Title** | Data Security - Sensitive Data Impact Assessment |
| **Provider** | Microsoft |
| **Version** | 1.9.0 |
| **Data Type Dependencies** | DSMAzureBlobStorageLogs, DSMDataClassificationLogs, DSMDataLabelingLogs, Anomalies, ThreatIntelligenceIndicator, AADManagedIdentitySignInLogs, SecurityAlert, SigninLogs |
| **Logo** | DSTIM.svg |
| **Preview Images** | DSTIMWorkbookBlack.png, DSTIMWorkbookWhite.png |

## Tables Used

This content item queries data from the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`AADManagedIdentitySignInLogs`](../tables/aadmanagedidentitysigninlogs.md) | ✓ | ✗ | ✓ |
| [`Anomalies`](../tables/anomalies.md) | ✓ | ✓ | ✓ |
| [`DSMAzureBlobStorageLogs`](../tables/dsmazureblobstoragelogs.md) | ✗ | ✗ | ✗ |
| [`DSMDataClassificationLogs`](../tables/dsmdataclassificationlogs.md) | ✓ | ✗ | ✗ |
| [`DSMDataLabelingLogs`](../tables/dsmdatalabelinglogs.md) | ✓ | ✗ | ✗ |
| [`SecurityAlert`](../tables/securityalert.md) | ✓ | ✗ | ✓ |
| [`SigninLogs`](../tables/signinlogs.md) | ✓ | ✗ | ✓ |
| [`ThreatIntelligenceIndicator`](../tables/threatintelligenceindicator.md) | ✓ | ✓ | ✗ |
| [`Watchlist`](../tables/watchlist.md) | ✓ | ✗ | ✗ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |
| [MimecastTIRegionalConnectorAzureFunctions](../connectors/mimecasttiregionalconnectorazurefunctions.md) | [MimecastTIRegional (legacy connector)](../solutions/mimecasttiregional.md) |

**Solutions:** [Microsoft Entra ID](../solutions/microsoft-entra-id.md), [MimecastTIRegional (legacy connector)](../solutions/mimecasttiregional.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

