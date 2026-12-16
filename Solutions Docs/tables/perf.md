# Perf

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for Perf table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Low value |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/perf) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)
- [Resource Types](#resource-types)

## Schema (19 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/perf)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| BucketEndTime | datetime |  |
| BucketStartTime | datetime |  |
| Computer | string | Computer that the counter was collected from. |
| CounterName | string | Name of the performance counter. |
| CounterPath | string | Full path of the counter in the form \<Computer>\ObjectName(InstanceName)\CounterName. |
| CounterValue | real | Value of the performance counter sample. |
| InstanceName | string | Counter instance name. Empty when no instance applies. |
| Max | real |  |
| Min | real |  |
| ObjectName | string | Performance object for the counter. |
| SampleCount | int |  |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| StandardDeviation | real |  |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Date and time the counter was recorded. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Perf Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/perf)

## Solutions (3)

This table is used by the following solutions:

- [Barracuda CloudGen Firewall](../solutions/barracuda-cloudgen-firewall.md)
- [Forcepoint NGFW](../solutions/forcepoint-ngfw.md)
- [SOC Handbook](../solutions/soc-handbook.md)

---

## Content Items Using This Table (4)

### Workbooks (4)

**In solution [Barracuda CloudGen Firewall](../solutions/barracuda-cloudgen-firewall.md):** `InstanceName == "BNGF"`<br>`ObjectName == "Connections_New"`

| Workbook |
|:-------------|
| [Barracuda](../content/barracuda-cloudgen-firewall-barracuda-9d8c6fb5.md) |

**In solution [Forcepoint NGFW](../solutions/forcepoint-ngfw.md):** `CounterName contains "Processor Time"`

| Workbook |
|:-------------|
| [ForcepointNGFWAdvanced](../content/forcepoint-ngfw-forcepointngfwadvanced-b6a3422e.md) |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SecurityStatus](../content/soc-handbook-securitystatus-93651545.md) |  |

**GitHub Only:** `CounterName in "Available MBytes,Available MBytes Memory,Free Megabytes"`

| Workbook |
|:-------------|
| [Data collection health monitoring](../content/github-only-data-collection-health-monitoring-e5a2d0d4.md) |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.operationalinsights/workspaces`
- `microsoft.containerservice/managedclusters`
- `microsoft.kubernetes/connectedclusters`
- `microsoft.compute/virtualmachines`
- `microsoft.conenctedvmwarevsphere/virtualmachines`
- `microsoft.azurestackhci/virtualmachines`
- `microsoft.scvmm/virtualmachines`
- `microsoft.compute/virtualmachinescalesets`
- `microsoft.azurestackhci/clusters`
- `microsoft.hybridcontainerservice/provisionedclusters`

## Selection Criteria Summary (3 criteria, 3 total references)

References by type: 0 connectors, 3 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `InstanceName == "BNGF"`<br>`ObjectName == "Connections_New"` | - | 1 | - | - | **1** |
| `CounterName contains "Processor Time"` | - | 1 | - | - | **1** |
| `CounterName in "Available MBytes,Available MBytes Memory,Free Megabytes"` | - | 1 | - | - | **1** |
| **Total** | **0** | **3** | **0** | **0** | **3** |

### CounterName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains Processor Time` | - | 1 | - | - | **1** |
| `Available MBytes` | - | 1 | - | - | **1** |
| `Available MBytes Memory` | - | 1 | - | - | **1** |
| `Free Megabytes` | - | 1 | - | - | **1** |

### InstanceName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `BNGF` | - | 1 | - | - | **1** |

### ObjectName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Connections_New` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

