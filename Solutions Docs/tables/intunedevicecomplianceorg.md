# IntuneDeviceComplianceOrg

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for IntuneDeviceComplianceOrg table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Intune |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/intunedevicecomplianceorg) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Content Items](#content-items-using-this-table)

## Schema (28 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/intunedevicecomplianceorg)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| ComplianceState | string | The compliance state of the device. |
| DeviceHealthThreatLevel | string | The device health threat level. |
| DeviceId | string | The Id of the device. |
| DeviceName | string | The name of the device. |
| DeviceType | string | The type of the device. |
| IMEI | string | The international mobile equipment identifier of the device. |
| InGracePeriodUntil | string | The device grace period end time. |
| LastContact | string | The date and time of last contact. |
| ManagementAgents | string | The management agents. |
| OS | string | The operating system of the device. |
| OSDescription | string | The operating system of the device. |
| OSVersion | string | The version of the operating system. |
| OwnerType | string | The type of owner. |
| Result | string | The result of the operation. |
| RetireAfterDatetime | string | The retire after date time. |
| SerialNumber | string | The serial number of the device |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Date and time when the report was generated. |
| Type | string | The name of the table |
| UPN | string | The user principal name. |
| UserEmail | string | The user email address. |
| UserId | string | The Id of the user. |
| UserName | string | The user name. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [IntuneDeviceComplianceOrg Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/intunedevicecomplianceorg)

---

## Content Items Using This Table (2)

### Workbooks (2)

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) |  |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

