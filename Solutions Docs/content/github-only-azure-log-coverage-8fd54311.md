# Azure Log Coverage

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This Workbook pulls the current Azure inventory via Azure Resource Graph explorer and compares it with data written to one or more selected Log Analytics workspaces to determine which resources are sending data and which ones are not. This can be used to expose gaps in your logging coverage and/or identify inactive resources.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.1.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/AzureLogCoverage.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | AzureLogCoverage |
| **Title** | Azure Log Coverage |
| **Provider** | Microsoft Sentinel Community |
| **Version** | 1.1.0 |
| **Logo** | Azure_Sentinel.svg |
| **Preview Images** | AzureLogCoverageWhite1.png, AzureLogCoverageWhite2.png, AzureLogCoverageBlack1.png, AzureLogCoverageBlack2.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AADManagedIdentitySignInLogs`](../tables/aadmanagedidentitysigninlogs.md) |  | ✓ | ✗ | ✓ |
| [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) |  | ✓ | ✗ | ✓ |
| [`AADProvisioningLogs`](../tables/aadprovisioninglogs.md) |  | ✓ | ✗ | ✓ |
| [`AADRiskyServicePrincipals`](../tables/aadriskyserviceprincipals.md) |  | ✓ | ✗ | ✓ |
| [`AADRiskyUsers`](../tables/aadriskyusers.md) |  | ✓ | ✗ | ✓ |
| [`AADServicePrincipalRiskEvents`](../tables/aadserviceprincipalriskevents.md) |  | ✓ | ✗ | ✓ |
| [`AADServicePrincipalSignInLogs`](../tables/aadserviceprincipalsigninlogs.md) |  | ✓ | ✗ | ✓ |
| [`AADUserRiskEvents`](../tables/aaduserriskevents.md) |  | ✓ | ✗ | ✓ |
| [`ADFSSignInLogs`](../tables/adfssigninlogs.md) |  | ✓ | ✗ | ✓ |
| [`AppServiceAppLogs`](../tables/appserviceapplogs.md) |  | ✓ | ✗ | ✗ |
| [`AppServiceAuditLogs`](../tables/appserviceauditlogs.md) |  | ✓ | ✗ | ✗ |
| [`AppServiceConsoleLogs`](../tables/appserviceconsolelogs.md) |  | ✓ | ✗ | ✗ |
| [`AppServiceHTTPLogs`](../tables/appservicehttplogs.md) |  | ✓ | ✗ | ✗ |
| [`AppServiceIPSecAuditLogs`](../tables/appserviceipsecauditlogs.md) |  | ✓ | ✗ | ✗ |
| [`AppServicePlatformLogs`](../tables/appserviceplatformlogs.md) |  | ✓ | ✗ | ✗ |
| [`AuditLogs`](../tables/auditlogs.md) |  | ✓ | ✗ | ✓ |
| [`AzureActivity`](../tables/azureactivity.md) |  | ✗ | ✗ | ✗ |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 |  | ✗ | ✗ | ✗ |
| [`AzureNetworkAnalytics_CL`](../tables/azurenetworkanalytics-cl.md) 🔶 |  | ? | ✓ | ? |
| [`ContainerRegistryLoginEvents`](../tables/containerregistryloginevents.md) |  | ✓ | ✗ | ✗ |
| [`ContainerRegistryRepositoryEvents`](../tables/containerregistryrepositoryevents.md) |  | ✓ | ✗ | ✗ |
| [`Heartbeat`](../tables/heartbeat.md) |  | ✗ | ✗ | ✗ |
| [`LAQueryLogs`](../tables/laquerylogs.md) |  | ✓ | ✗ | ✓ |
| [`MicrosoftAzureBastionAuditLogs`](../tables/microsoftazurebastionauditlogs.md) |  | ✓ | ✗ | ✗ |
| [`SigninLogs`](../tables/signinlogs.md) |  | ✓ | ✗ | ✓ |
| [`StorageBlobLogs`](../tables/storagebloblogs.md) |  | ✓ | ✗ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |
| [AzureActivity](../connectors/azureactivity.md) | [Azure Activity](../solutions/azure-activity.md) |
| [AzureStorageAccount](../connectors/azurestorageaccount.md) | [Azure Storage](../solutions/azure-storage.md) |

**Solutions:** [Azure Activity](../solutions/azure-activity.md), [Azure Storage](../solutions/azure-storage.md), [Microsoft Entra ID](../solutions/microsoft-entra-id.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

