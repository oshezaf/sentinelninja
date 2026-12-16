# AZFWIdpsSignature

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for AZFWIdpsSignature table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Security |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azfwidpssignature) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Resource Types](#resource-types)

## Schema (18 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azfwidpssignature)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| Action | string | Action taken by the firewall following the IDPS signature hit. |
| Category | string | Category of the matched IDPS signature. |
| Description | string | Description of the matched IDPS signature. |
| DestinationIp | string | Packet's destination IP address. |
| DestinationPort | int | Packet's destination port. |
| Protocol | string | Packet's network protocol. For example: UDP, TCP. |
| Severity | int | Severity of the matched IDPS signature. |
| SignatureId | string | ID of the matched IDPS signature. |
| SourceIp | string | Packet's source IP address. |
| SourcePort | int | Packet's source port. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Timestamp (UTC) when the data plane log was created. |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [AZFWIdpsSignature Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azfwidpssignature)

## Solutions (1)

This table is used by the following solutions:

- [Azure Firewall](../solutions/azure-firewall.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Azure Firewall](../connectors/azurefirewall.md) |  |

---

## Content Items Using This Table (16)

### Analytic Rules (7)

**In solution [Azure Firewall](../solutions/azure-firewall.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Abnormal Deny Rate for Source IP](../content/azure-firewall-abnormal-deny-rate-for-source-ip-d36bb1e3-5abc-4037-ad9a-24ba3469819e-bcaa208f.md) |  |
| [DDoS attack detected](../content/azure-firewall-ddos-attack-detected-c3ffdbe6-2e62-4984-9e80-933ed90b2f6a-59acf5f9.md) |  |
| [Elevation of Privilege attempt detected](../content/azure-firewall-elevation-of-privilege-attempt-detected-7a0f78b3-9a55-4ad0-a56d-b6616fdbff6a-b129ebd8.md) |  |
| [High severity malicious activity detected](../content/azure-firewall-high-severity-malicious-activity-detected-504257c1-81e2-4609-8d40-b395e62f11c7-f6b4b12e.md) |  |
| [Medium severity malicious activity detected](../content/azure-firewall-medium-severity-malicious-activity-detected-dfbe3963-42fb-4ebe-a00c-1cc44e2aa9f0-618233f6.md) |  |
| [Several deny actions registered](../content/azure-firewall-several-deny-actions-registered-f8dad4e9-3f19-4d70-ab7f-8f19ccd43a3e-e192f460.md) |  |
| [Web Application attack detected](../content/azure-firewall-web-application-attack-detected-8159a8d2-13a5-49af-847b-e062c45ab92b-0ae6b75d.md) |  |

### Defender Custom Detections (7)

**In solution [Azure Firewall](../solutions/azure-firewall.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Abnormal Deny Rate for Source IP](../content/azure-firewall-abnormal-deny-rate-for-source-ip-xdr-d36bb1e3-5abc-4037-ad9a-24ba3469819e-8be57d1a.md) |  |
| [DDoS attack detected](../content/azure-firewall-ddos-attack-detected-xdr-c3ffdbe6-2e62-4984-9e80-933ed90b2f6a-c2f64e86.md) |  |
| [Elevation of Privilege attempt detected](../content/azure-firewall-elevation-of-privilege-attempt-detected-xdr-7a0f78b3-9a55-4ad0-a56d-b6616fdbff6a-c0950709.md) |  |
| [High severity malicious activity detected](../content/azure-firewall-high-severity-malicious-activity-detected-xdr-504257c1-81e2-4609-8d40-b395e62f11c7-fada82f9.md) |  |
| [Medium severity malicious activity detected](../content/azure-firewall-medium-severity-malicious-activity-detected-xdr-dfbe3963-42fb-4ebe-a00c-1cc44e2aa9f0-55dd30f8.md) |  |
| [Several deny actions registered](../content/azure-firewall-several-deny-actions-registered-xdr-f8dad4e9-3f19-4d70-ab7f-8f19ccd43a3e-ab8fe09b.md) |  |
| [Web Application attack detected](../content/azure-firewall-web-application-attack-detected-xdr-8159a8d2-13a5-49af-847b-e062c45ab92b-3833fc7e.md) |  |

### Workbooks (1)

**In solution [Azure Firewall](../solutions/azure-firewall.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureFirewallWorkbook-StructuredLogs](../content/azure-firewall-azurefirewallworkbook-structuredlogs-e125f99e.md) |  |

### Defender Workbooks (1)

**In solution [Azure Firewall](../solutions/azure-firewall.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Azure Firewall Structured Logs](../content/azure-firewall-azure-firewall-structured-logs-c52afa7e-b977-51b7-ae2f-6f1e83df7f41-e557c0f9.md) |  |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.network/azurefirewalls`

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

