# SentinelHealth

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for SentinelHealth table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Security |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/sentinelhealth) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)

## Schema (17 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/sentinelhealth)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| Description | string | The operation description. |
| ExtendedProperties | dynamic | Additional information based on the resource type. |
| OperationName | string | The name of the operation that triggered the event. |
| Reason | string | The operation reason. |
| RecordId | string | A unique record identifier. |
| SentinelResourceId | string | The Sentinel resource ID. |
| SentinelResourceKind | string | The resource kind, for example: connector kind (such as Office365, AmazonWebServicesCloudTrail), alert rule kind (scheduld). |
| SentinelResourceName | string | The Sentinel resource name. |
| SentinelResourceType | string | The resource type, for example: DataConnector, AlertRule, etc. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| Status | string | Status of the operation, for example: Success, Failure, Warning, Informational, Partial Success. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The timestamp (UTC) of when the event was generated. |
| Type | string | The name of the table |
| WorkspaceId | string | The workspace ID. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [SentinelHealth Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/sentinelhealth)

## Solutions (4)

This table is used by the following solutions:

- [Elliot by Vision](../solutions/elliot-by-vision.md)
- [PolySwarm](../solutions/polyswarm.md)
- [SentinelSOARessentials](../solutions/sentinelsoaressentials.md)
- [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md)

---

## Content Items Using This Table (10)

### Analytic Rules (1)

**In solution [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md):** `SentinelResourceKind == "ApiPolling"`<br>`SentinelResourceName contains "CSEEventsPoller"`<br>`SentinelResourceType == "Data connector"`

| Analytic Rule |
|:-------------|
| [SonicWall CSE - Event connector failing to fetch data](../content/sonicwall-cloud-secure-edge-sonicwall-cse-event-connector-failing-to-fetch-data-deb9b2cb-3ada-4276-bf1f-b2e3de3adb01-4e0abf45.md) |

### Workbooks (8)

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) |  |

**In solution [PolySwarm](../solutions/polyswarm.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PolySwarmStatus](../content/polyswarm-polyswarmstatus-3bcb742f.md) |  |

**In solution [SentinelSOARessentials](../solutions/sentinelsoaressentials.md):** `SentinelResourceType in "Automation rule,Playbook"`

| Workbook |
|:-------------|
| [AutomationHealth](../content/sentinelsoaressentials-automationhealth-09dce6f5.md) |

**In solution [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md):** `SentinelResourceKind == "ApiPolling"`<br>`SentinelResourceName endswith "CSEEventsPoller"`

| Workbook |
|:-------------|
| [SonicWallCSEEvents](../content/sonicwall-cloud-secure-edge-sonicwallcseevents-8dfda6af.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Automation health](../content/github-only-automation-health-833b97f7.md) | `SentinelResourceType in "Automation rule,Playbook"` |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) | `SentinelResourceType has "Data connector"`<br>`SentinelResourceType has "analytics rule"` |
| [Microsoft Sentinel Optimization Workbook](../content/github-only-microsoft-sentinel-optimization-workbook-4f8d9513.md) | `SentinelResourceType in "Analytics Rule,Automation rule,Playbook"` |
| [Sentinel Health](../content/github-only-sentinel-health-20ea524f.md) | `Reason == "The analytics rule is disabled`<br>`was not executed."`<br>`SentinelResourceType in "Analytics rule,Data connector"` |

### Defender Workbooks (1)

**In solution [SentinelSOARessentials](../solutions/sentinelsoaressentials.md):** `SentinelResourceType in "Automation rule,Playbook"`

| Content Item |
|:-------------|
| [Automation health](../content/sentinelsoaressentials-automation-health-08ca7ffc-dcee-5754-9257-0f267d99ff02-7b24e03a.md) |

## Selection Criteria Summary (6 criteria, 8 total references)

References by type: 0 connectors, 8 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `SentinelResourceType in "Automation rule,Playbook"` | - | 3 | - | - | **3** |
| `SentinelResourceKind == "ApiPolling"`<br>`SentinelResourceName contains "CSEEventsPoller"`<br>`SentinelResourceType == "Data connector"` | - | 1 | - | - | **1** |
| `SentinelResourceKind == "ApiPolling"`<br>`SentinelResourceName endswith "CSEEventsPoller"` | - | 1 | - | - | **1** |
| `SentinelResourceType has "Data connector"`<br>`SentinelResourceType has "analytics rule"` | - | 1 | - | - | **1** |
| `SentinelResourceType in "Analytics Rule,Automation rule,Playbook"` | - | 1 | - | - | **1** |
| `Reason == "The analytics rule is disabled`<br>`was not executed."`<br>`SentinelResourceType in "Analytics rule,Data connector"` | - | 1 | - | - | **1** |
| **Total** | **0** | **8** | **0** | **0** | **8** |

### Reason

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `The analytics rule is disabled` | - | 1 | - | - | **1** |

### SentinelResourceKind

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ApiPolling` | - | 2 | - | - | **2** |

### SentinelResourceName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains CSEEventsPoller` | - | 1 | - | - | **1** |
| `endswith CSEEventsPoller` | - | 1 | - | - | **1** |

### SentinelResourceType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Automation rule` | - | 4 | - | - | **4** |
| `Playbook` | - | 4 | - | - | **4** |
| `Data connector` | - | 2 | - | - | **2** |
| `has Data connector` | - | 1 | - | - | **1** |
| `has analytics rule` | - | 1 | - | - | **1** |
| `Analytics Rule` | - | 1 | - | - | **1** |
| `Analytics rule` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

