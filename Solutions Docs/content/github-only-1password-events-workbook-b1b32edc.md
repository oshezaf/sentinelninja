# 1Password Events Workbook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights and comprehensive monitoring into 1Password events data by analyzing traffic and user activities.
This workbook provides insights into various 1Password events types.
You can use this workbook to get visibility in to your 1Password Security Events and quickly identify threats, anamolies, traffic patterns, application usage, blocked IP addresses and more.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [1Password](../connectors/1password.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/1Password.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | 1PasswordWorkbook |
| **Title** | 1Password Events Workbook |
| **Provider** | 1Password |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | OnePasswordEventLogs_CL |
| **Data Connector Dependencies** | 1Password |
| **Logo** | 1password.svg |
| **Preview Images** | 1PasswordLogsBlack1.png, 1PasswordLogsBlack2.png, 1PasswordLogsBlack3.png, 1PasswordLogsBlack4.png, 1PasswordLogsWhite1.png, 1PasswordLogsWhite2.png, 1PasswordLogsWhite3.png, 1PasswordLogsWhite4.png |

## Alternative Source Locations

- [Solutions/1Password/Workbooks/1Password.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/1Password/Workbooks/1Password.json) — **Query-equivalent, nonidentical companion**: 29 extracted workbook queries match exactly; full parsed JSON differs

## Tables Used

This content item queries data from the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`OnePasswordEventLogs_CL`](../tables/onepasswordeventlogs-cl.md) | ✓ | ✓ | ✓ |
| [`SigninLogs`](../tables/signinlogs.md) | ✓ | ✗ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [1Password](../connectors/1password.md) | [1Password](../solutions/1password.md) |
| [1PasswordCCPDefinition](../connectors/1passwordccpdefinition.md) | [1Password](../solutions/1password.md) |
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |

**Solutions:** [1Password](../solutions/1password.md), [Microsoft Entra ID](../solutions/microsoft-entra-id.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

