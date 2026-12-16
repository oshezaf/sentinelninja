# Azure Threat Research Matrix Workbook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This Workbook provides detection methods for various tactics & techniques used by threat actors to compromise an Azure resource or Entra ID. This workbook leverages detection methods provided in Azure Threat Research Matrix framework.This Workbook utilizes Azure Activity Logs and Entra ID Audit Logs as a data source.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [AzureActivity](../connectors/azureactivity.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/AzureThreatResearchMatrixWorkbook.JSON) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | AzureThreatResearchMatrixWorkbook |
| **Title** | Azure Threat Research Matrix Workbook |
| **Provider** | Microsoft Sentinel Community |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | AzureActivity |
| **Data Connector Dependencies** | AzureActivity |
| **Preview Images** | AzureThreatResearchMatrixWhite.png, AzureThreatResearchMatrixBlack.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AuditLogs`](../tables/auditlogs.md) | `ActivityDisplayName == "User has elevated their access to User Access Administrator for their Azure Resources"`<br>`TargetResources has_any "Guest"` | ✓ | ✗ | ✓ |
| [`AzureActivity`](../tables/azureactivity.md) | `ActivityStatus == "Succeeded"`<br>`ActivityStatusValue in "Accepted,Failed,Start,Succeeded,Success"`<br>`ActivityStatusValue != "Start"`<br>`ActivityStatusValue has_any "Succeeded"`<br>`ActivitySubstatusValue in "Created,OK"`<br>`CategoryValue == "Security"`<br>`OperationName in "Add application,Add conditional access policy,Delete conditional access policy,Invite external user,Redeem external user invite,Update application – Certificates`<br>`secrets management,Update conditional access policy"`<br>`OperationName in "Add service principal,Add user,Admin deleted security info,Admin registered security info,Admin updated security info,Register device,Unregister device,User changed default security info,User deleted security info,User registered security info"`<br>`OperationName has "Add app role assignment to service principal"`<br>`OperationName has "Add delegated permission grant"`<br>`OperationName has "Consent to application"`<br>`OperationName has_any "Update user"`<br>`OperationNameValue in "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE,Microsoft.Authorization/policies/deny/action,Microsoft.Authorization/policies/deployIfNotExists/action,Microsoft.Management"`<br>`OperationNameValue in "MICROSOFT.COMPUTE/SNAPSHOTS/WRITE,MICROSOFT.COMPUTE/VIRTUALMACHINES/EXTENSIONS/WRITE,MICROSOFT.MANAGEMENT/MANAGEMENTGROUPS/DELETE,MICROSOFT.MANAGEMENT/MANAGEMENTGROUPS/WRITE,MICROSOFT.RESOURCES/DEPLOYMENTS/VALIDATE/ACTION,MICROSOFT.RESOURCES/SUBSCRIPTIONS/RESOURCEGROUPS/MOVERESOURCES/ACTION,MICROSOFT.SERIALCONSOLE/SERIALPORTS/CONNECT/ACTION,Microsoft.Compute/disks/BeginGetAccess/action,Microsoft.ManagedServices/registrationAssignments/Write"`<br>`OperationNameValue contains "dnszones"`<br>`OperationNameValue endswith "write"`<br>`OperationNameValue has_any "ipfilterrules"`<br>`Properties contains "got moved from tenant"`<br>`Properties contains "publicipaddress"`<br>`ResourceProviderValue == "MICROSOFT.STORAGE"`<br>`_ResourceId contains "VMAccessWindowsPasswordReset"` | ✗ | ✗ | ✗ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |
| [AzureActivity](../connectors/azureactivity.md) | [Azure Activity](../solutions/azure-activity.md) |

**Solutions:** [Azure Activity](../solutions/azure-activity.md), [Microsoft Entra ID](../solutions/microsoft-entra-id.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

