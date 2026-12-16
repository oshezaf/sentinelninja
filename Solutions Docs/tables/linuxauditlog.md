# LinuxAuditLog

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for LinuxAuditLog table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Security |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/linuxauditlog) |

## Schema (66 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/linuxauditlog)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| a0 | string |  |
| a1 | string |  |
| a2 | string |  |
| a3 | string |  |
| a4 | string |  |
| a5 | string |  |
| a6 | string |  |
| a7 | string |  |
| a8 | string |  |
| a9 | string |  |
| acct | string |  |
| addr | string |  |
| arch | string |  |
| argc | long |  |
| audit_user | string |  |
| AuditID | string |  |
| auid | long |  |
| cmd | string |  |
| comm | string |  |
| Computer | string |  |
| ComputerEnvironment | string |  |
| cwd | string |  |
| data | string |  |
| effective_group | string |  |
| effective_user | string |  |
| egid | long |  |
| euid | long |  |
| exe | string |  |
| exit | string |  |
| ExternalAgentIp | string |  |
| family | string |  |
| filetype | string |  |
| gid | long |  |
| group | string |  |
| hostname | string |  |
| icmptype | string |  |
| key | string |  |
| ManagementGroup | string |  |
| ManagementGroupName | string |  |
| node | string |  |
| op | string |  |
| path | string |  |
| pid | long |  |
| ppid | long |  |
| RawRecord | string |  |
| RecordType | string |  |
| res | string |  |
| ResourceId | string |  |
| result | string |  |
| SerialNumber | string |  |
| ses | long |  |
| SourceComputerId | string |  |
| success | string |  |
| syscall | string |  |
| terminal | string |  |
| TimeGenerated | datetime |  |
| TimeUploaded | datetime |  |
| tty | string |  |
| Type | string | The name of the table |
| uid | long |  |
| user | string |  |
| vm | string |  |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [LinuxAuditLog Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/linuxauditlog)

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

