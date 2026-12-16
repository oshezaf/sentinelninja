# Update

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for Update table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | IT & Management Tools, Security |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/update) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)
- [Resource Types](#resource-types)

## Schema (46 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/update)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| ApprovalSource | string |  |
| Approved | bool |  |
| BulletinID | string |  |
| BulletinUrl | string |  |
| Classification | string |  |
| Computer | string |  |
| ComputerEnvironment | string |  |
| CVENumbers | string |  |
| InstallTimeAvailable | bool |  |
| InstallTimeDeviationRangeSeconds | real |  |
| InstallTimePredictionSeconds | real |  |
| KBID | string |  |
| ManagementGroupName | string |  |
| MSRCBulletinID | string |  |
| MSRCSeverity | string |  |
| Optional | bool |  |
| OSFullName | string |  |
| OSName | string |  |
| OSType | string |  |
| OSVersion | string |  |
| PackageRepository | string |  |
| PackageSeverity | string |  |
| Product | string |  |
| ProductArch | string |  |
| ProductVersion | string |  |
| PublishedDate | datetime |  |
| RebootBehavior | string |  |
| Resource | string |  |
| ResourceGroup | string |  |
| ResourceId | string |  |
| ResourceProvider | string |  |
| ResourceType | string |  |
| RevisionNumber | string |  |
| SourceComputerId | string |  |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| SubscriptionId | string |  |
| TimeGenerated | datetime |  |
| Title | string |  |
| Type | string | The name of the table |
| UpdateID | string |  |
| UpdateState | string |  |
| VMUUID | string |  |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Update Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/update)

## Solutions (2)

This table is used by the following solutions:

- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [SOC Handbook](../solutions/soc-handbook.md)

---

## Content Items Using This Table (6)

### Workbooks (5)

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |  |

**In solution [SOC Handbook](../solutions/soc-handbook.md):** `UpdateState != "Installed"`

| Workbook |
|:-------------|
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ASC Compliance and Protection](../content/github-only-asc-compliance-and-protection-5bbbcf96.md) | `UpdateState != "Installed"` |
| [Investigation Insights](../content/github-only-investigation-insights-d9dbec57.md) | `UpdateState != "Installed"` |
| [Sentinel Workspace Recon Tools](../content/github-only-sentinel-workspace-recon-tools-a6023dc5.md) |  |

### Defender Workbooks (1)

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |  |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.compute/virtualmachines`
- `microsoft.conenctedvmwarevsphere/virtualmachines`
- `microsoft.azurestackhci/virtualmachines`
- `microsoft.scvmm/virtualmachines`
- `microsoft.compute/virtualmachinescalesets`
- `microsoft.automation/automationaccounts`

## Selection Criteria Summary (1 criteria, 3 total references)

References by type: 0 connectors, 3 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `UpdateState != "Installed"` | - | 3 | - | - | **3** |
| **Total** | **0** | **3** | **0** | **0** | **3** |

### UpdateState

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= Installed` | - | 3 | - | - | **3** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

