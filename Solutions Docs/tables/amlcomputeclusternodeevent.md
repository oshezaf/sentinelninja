# AmlComputeClusterNodeEvent

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for AmlComputeClusterNodeEvent table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Azure Resources |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/amlcomputeclusternodeevent) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Resource Types](#resource-types)

## Schema (26 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/amlcomputeclusternodeevent)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| ClusterCreationTime | string | Time when cluster was created |
| ClusterName | string | Name of the cluster |
| InternalOperationName | string |  |
| NodeAllocationTime | datetime | Time when Node was allocated |
| NodeBootTime | datetime | Time when Node was booted up |
| NodeId | string | ID of the cluster node created |
| Offer | string | Offer associated with the VM creation |
| OperationName | string | Name of the operation associated with the log event |
| Publisher | string | Publisher of the vm image. For example, microsoft-dsvm |
| ResizeEndTime | datetime | Time when cluster scale up/down ended |
| ResizeStartTime | datetime | Time when cluster scale up/down started |
| ResultSignature | string |  |
| Sku | string | Sku of the Node/VM created |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| StartTaskEndTime | datetime | Time when task assigned to a node ended |
| StartTaskStartTime | datetime | Time when task was assigned to a node and started |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Time when the log entry was generated |
| TotalE2ETimeInSeconds | string | Total time node was active |
| Type | string | The name of the table |
| Version | string | Version of the image used while Node/VM is created |
| VmFamilyName | string | Vm family to which the node belongs |
| VmPriority | string | Priority of the node created Dedicated/LowPriority |
| VmSize | string | Vm size of the node |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [AmlComputeClusterNodeEvent Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/amlcomputeclusternodeevent)

---

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.machinelearningservices/workspaces`

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

