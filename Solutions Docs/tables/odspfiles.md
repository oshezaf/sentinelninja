# ODSPFiles

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for ODSPFiles table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | - |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/odspfiles) |
| **Azure Monitor Logs Ingestion API** | [View Documentation](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) |

## Schema (49 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/odspfiles)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable is `false` ingestion isn't billed to your Azure account |
| AADTenantId | string | The AADTenantId value. |
| AdditionalFields | dynamic | The AdditionalFields value. |
| AssetId | string | The AssetId value. |
| AssetName | string | The AssetName value. |
| AssetOwner | dynamic | The AssetOwner value. |
| AssetPath | string | The AssetPath value. |
| AssetPermissions | dynamic | The AssetPermissions value. |
| AssetSize | long | The AssetSize value. |
| AssetSource | string | The AssetSource value. |
| AssetType | string | The AssetType value. |
| Classification | dynamic | The Classification value. |
| ClassificationLastScanDateTime | datetime | The ClassificationLastScanDateTime value. |
| CreatedDateTime | datetime | The CreatedDateTime value. |
| CreationTime | datetime | The CreationTime value from the source asset record. |
| DeviceName | string | The DeviceName value. |
| Extension | string | The Extension value. |
| ExternalUserWithPermissionCount | long | The ExternalUserWithPermissionCount value. |
| FeedType | string | The FeedType value. |
| FeedTypeVersion | string | The version of the asset feed type. |
| IdentityDirectorySource | string | The IdentityDirectorySource value. |
| IngestionTime | datetime | The IngestionTime value. |
| InternalUserWithPermissionCount | long | The InternalUserWithPermissionCount value. |
| IsAssetRemoved | bool | The IsAssetRemoved value. |
| IsProtectedByDlp | bool | The IsProtectedByDlp value. |
| LastAccessDateTime | datetime | The LastAccessDateTime value. |
| LastModifiedDateTime | datetime | The LastModifiedDateTime value. |
| Location | string | The Location value. |
| MD5 | string | The MD5 value. |
| Provider | string | The Provider value. |
| Region | string | The Region value. |
| RelatedIndicators | string | The RelatedIndicators value. |
| RequestDestinationIP | string | The RequestDestinationIP value. |
| RequestSourceIP | string | The RequestSourceIP value. |
| Risks | string | The Risks value. |
| SensitivityLabel | string | The SensitivityLabel value. |
| SHA1 | string | The SHA1 value. |
| SHA256 | string | The SHA256 value. |
| SignatureStatus | string | The SignatureStatus value. |
| SourceSystem | string | The type of agent the event was collected by. For example, `OpsManager` for Windows agent, either direct connect or Operations Manager, `Linux` for all Linux agents, or `Azure` for Azure Diagnostics |
| SubWorkload | string | The SubWorkload value. |
| TenantId | string | The Log Analytics workspace ID |
| ThreatCategory | string | The ThreatCategory value. |
| ThreatDetected | bool | The ThreatDetected value. |
| ThreatName | string | The ThreatName value. |
| TimeGenerated | datetime | The TimeGenerated value. |
| Type | string | The name of the table |
| Workload | string | The Workload value. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [ODSPFiles Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/odspfiles)

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

