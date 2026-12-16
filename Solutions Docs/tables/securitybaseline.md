# SecurityBaseline

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for SecurityBaseline table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Security |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securitybaseline) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)
- [Resource Types](#resource-types)

## Schema (31 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securitybaseline)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| ActualResult | string |  |
| AnalyzeOperation | string |  |
| AnalyzeResult | string |  |
| AssessmentId | string |  |
| AzId | string |  |
| BaselineRuleType | string |  |
| BaselineType | string |  |
| CceId | string |  |
| Computer | string |  |
| ComputerEnvironment | string |  |
| Description | string |  |
| ExpectedResult | string |  |
| ManagementGroupName | string |  |
| OSName | string |  |
| Resource | string |  |
| ResourceGroup | string |  |
| ResourceId | string |  |
| ResourceProvider | string |  |
| ResourceType | string |  |
| RuleSetting | string |  |
| RuleSeverity | string |  |
| SitePath | string |  |
| SourceComputerId | string |  |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| SubscriptionId | string |  |
| TimeGenerated | datetime |  |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [SecurityBaseline Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securitybaseline)

## Solutions (5)

This table is used by the following solutions:

- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)

---

## Content Items Using This Table (12)

### Workbooks (9)

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `AnalyzeResult in "Failed,Passed"`

| Workbook |
|:-------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `AnalyzeResult in "Failed,Passed"`

| Workbook |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `AnalyzeResult in "Failed,Passed"`<br>`RuleSetting contains "DisableLockScreenAppNotifications"`<br>`RuleSetting contains "DisablePasswordReveal"`<br>`RuleSetting contains "DisableRemovableDriveScanning"`<br>`RuleSetting contains "EnableInstallerDetection"`<br>`RuleSetting contains "EnableSmartScreen"`<br>`RuleSetting contains "NoDriveTypeAutoRun"`

| Workbook |
|:-------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |

**In solution [SOC Handbook](../solutions/soc-handbook.md):** `AnalyzeResult == "Failed"`

| Workbook |
|:-------------|
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `AnalyzeResult in "Failed,Passed"`

| Workbook |
|:-------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ASC Compliance and Protection](../content/github-only-asc-compliance-and-protection-5bbbcf96.md) | `AnalyzeResult != "Passed"` |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) | `AnalyzeResult in "Failed,Passed"` |
| [Investigation Insights](../content/github-only-investigation-insights-d9dbec57.md) | `AnalyzeResult == "Failed"` |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) | `AnalyzeResult in "Failed,Passed"` |

### Defender Workbooks (3)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `AnalyzeResult in "Failed,Passed"`

| Content Item |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `AnalyzeResult in "Failed,Passed"`<br>`RuleSetting contains "DisableLockScreenAppNotifications"`<br>`RuleSetting contains "DisablePasswordReveal"`<br>`RuleSetting contains "DisableRemovableDriveScanning"`<br>`RuleSetting contains "EnableInstallerDetection"`<br>`RuleSetting contains "EnableSmartScreen"`<br>`RuleSetting contains "NoDriveTypeAutoRun"`

| Content Item |
|:-------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `AnalyzeResult in "Failed,Passed"`

| Content Item |
|:-------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.compute/virtualmachines`
- `microsoft.conenctedvmwarevsphere/virtualmachines`
- `microsoft.azurestackhci/virtualmachines`
- `microsoft.scvmm/virtualmachines`
- `microsoft.compute/virtualmachinescalesets`

## Selection Criteria Summary (4 criteria, 12 total references)

References by type: 0 connectors, 12 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `AnalyzeResult in "Failed,Passed"` | - | 7 | - | - | **7** |
| `AnalyzeResult in "Failed,Passed"`<br>`RuleSetting contains "DisableLockScreenAppNotifications"`<br>`RuleSetting contains "DisablePasswordReveal"`<br>`RuleSetting contains "DisableRemovableDriveScanning"`<br>`RuleSetting contains "EnableInstallerDetection"`<br>`RuleSetting contains "EnableSmartScreen"`<br>`RuleSetting contains "NoDriveTypeAutoRun"` | - | 2 | - | - | **2** |
| `AnalyzeResult == "Failed"` | - | 2 | - | - | **2** |
| `AnalyzeResult != "Passed"` | - | 1 | - | - | **1** |
| **Total** | **0** | **12** | **0** | **0** | **12** |

### AnalyzeResult

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Failed` | - | 11 | - | - | **11** |
| `Passed` | - | 9 | - | - | **9** |
| `!= Passed` | - | 1 | - | - | **1** |

### RuleSetting

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains DisableLockScreenAppNotifications` | - | 2 | - | - | **2** |
| `contains DisablePasswordReveal` | - | 2 | - | - | **2** |
| `contains DisableRemovableDriveScanning` | - | 2 | - | - | **2** |
| `contains EnableInstallerDetection` | - | 2 | - | - | **2** |
| `contains EnableSmartScreen` | - | 2 | - | - | **2** |
| `contains NoDriveTypeAutoRun` | - | 2 | - | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

