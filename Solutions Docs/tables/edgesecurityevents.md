# EdgeSecurityEvents

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for EdgeSecurityEvents table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | - |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/edgesecurityevents) |

## Schema (40 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/edgesecurityevents)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable is `false` ingestion isn't billed to your Azure account |
| BrowserChannel | string | Browser release channel for crash events. |
| BrowserVersion | string | Microsoft Edge browser version. |
| ClientType | string | Client source type: EDGE_BROWSER when device info exists; otherwise EDGE_BROWSER_PROFILE. |
| ContentHash | string | SHA-256 or content hash when available. |
| ContentName | string | File/content name; dangerousDownloadEvent observed captures use the download URL. |
| ContentSize | string | Content size as emitted by Edge reporting. |
| ContentType | string | Content MIME/type value when available. |
| Destination | string | Destination for data transfer events. |
| DeviceId | string | Device identifier when available. |
| DeviceName | string | Device name when available. |
| DeviceUser | string | Machine user reported by the browser. |
| EventType | string | Edge security event type discriminator. |
| ExtensionAction | string | Browser extension action. |
| ExtensionDescription | string | Browser extension description. |
| ExtensionId | string | Browser extension identifier. |
| ExtensionName | string | Browser extension name. |
| ExtensionSource | string | Browser extension source. |
| ExtensionVersion | string | Browser extension version. |
| FederatedOrigin | string | Federated origin for login events. |
| IsFederated | bool | Whether the login event was federated. |
| OsPlatform | string | Operating system platform. |
| OsVersion | string | Operating system version. |
| ProfileUser | string | Browser profile user associated with the event. |
| Reason | string | Event-specific reason or threat classification. |
| Referrers | dynamic | Referrer chain entries with url and ip fields; empty array when unavailable. |
| ReportId | string | Browser crash report identifier. |
| Result | string | Event result. |
| SourceSystem | string | The type of agent the event was collected by. For example, `OpsManager` for Windows agent, either direct connect or Operations Manager, `Linux` for all Linux agents, or `Azure` for Azure Diagnostics |
| TabUrl | string | Browser tab URL associated with the event. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Event generation time converted from the Edge service Unix timestamp in seconds. |
| TransferMethod | string | Content transfer method with CONTENT_TRANSFER_METHOD_ prefix removed; defaults to UNKNOWN when unavailable. |
| TriggeredRules | string | Stringified list of triggered rule names as emitted by Edge reporting. |
| TriggerType | string | Event-specific trigger type. |
| TriggerUser | string | User that triggered the event when available. |
| Type | string | The name of the table |
| Url | string | Event URL, or a stringified breached identity URL list for passwordBreachEvent. |
| UserAgent | string | Browser user agent. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [EdgeSecurityEvents Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/edgesecurityevents)

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

