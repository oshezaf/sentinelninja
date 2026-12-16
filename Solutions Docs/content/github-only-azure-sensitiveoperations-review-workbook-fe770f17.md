# Azure SensitiveOperations Review Workbook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Monitor Sensitive Operations in Azure Activity Logs using Azure Threat Research Matrix

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [AzureActivity](../connectors/azureactivity.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/SensitiveOperationsinAzureActivityLogReview.JSON) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | AzureSensitiveOperationsReview |
| **Title** | Azure SensitiveOperations Review Workbook |
| **Provider** | Microsoft Sentinel community |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | AzureActivity |
| **Data Connector Dependencies** | AzureActivity |
| **Logo** | Azure_Sentinel.svg |
| **Preview Images** | SensitiveoperationSecurityBlack.png, SensitiveoperationSecurityWhite.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AzureActivity`](../tables/azureactivity.md) | `ActivityStatus == "Succeeded"`<br>`ActivityStatusValue in "Accepted,Failed"`<br>`ActivityStatusValue has_any "Succeeded"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`OperationName == "Create or Update Virtual Machine Extension"`<br>`OperationNameValue in "Microsoft.Authorization/policies/deny/action,Microsoft.Authorization/policies/deployIfNotExists/action"`<br>`OperationNameValue in "MICROSOFT.RESOURCES/DEPLOYMENTS/VALIDATE/ACTION,Microsoft.Compute/disks/BeginGetAccess/action,Microsoft.ManagedServices/registrationAssignments/Write"`<br>`OperationNameValue contains "dnszones"`<br>`OperationNameValue endswith "write"`<br>`OperationNameValue has_any "ipfilterrules"`<br>`Properties contains "publicipaddress"`<br>`_ResourceId contains "VMAccessWindowsPasswordReset"` | ✗ | ✗ | ✗ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AzureActivity](../connectors/azureactivity.md) | [Azure Activity](../solutions/azure-activity.md) |

**Solutions:** [Azure Activity](../solutions/azure-activity.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

