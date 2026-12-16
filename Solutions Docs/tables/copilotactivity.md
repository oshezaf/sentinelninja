# CopilotActivity

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for CopilotActivity table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Audit, Security |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/copilotactivity) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (24 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/copilotactivity)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| ActorName | string | User principal name or email address. |
| ActorUserId | string | Internal user key or GUID. |
| ActorUserType | string | Type of user (e.g., Regular, Admin, System). |
| AgentId | string | The version number or version ID of the agent involved. |
| AgentName | string | A friendly readable name of the agent. |
| AIModelName | string | Name of the AI model used (for extensibility). |
| AIModelVersion | string | Version of the AI model used. |
| AppHost | string | Application that hosts copilot. |
| AppIdentity | string | Identity of the application hosting the copilot interaction. |
| ClientRegion | string | Region of the client. |
| LLMEventData | dynamic | Parsed LLM event data (for copilot different RecordTypes). |
| LogVersion | string | Version of the LLM log format. |
| OrganizationId | string | Organization GUID. |
| RecordId | string | Unique identifier for the audit record. |
| RecordType | string | Normalized record type name (e.g., CopilotInteraction, UpdateCopilotSettings). |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| SrcIpAddr | string | IP address of the client. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Timestamp of the audit event. |
| Type | string | The name of the table |
| Version | string | Version of the audit schema or event. |
| Workload | string | The workload or product (e.g., Copilot, AzureOpenAI). |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [CopilotActivity Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/copilotactivity)

## Solutions (2)

This table is used by the following solutions:

- [Microsoft Copilot](../solutions/microsoft-copilot.md)
- [Standalone Content](../solutions/standalone-content.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Copilot](../connectors/microsoftcopilot.md) |  |

---

## Content Items Using This Table (16)

### Analytic Rules (4)

**In solution [Microsoft Copilot](../solutions/microsoft-copilot.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Copilot - File Uploads Disabled](../content/microsoft-copilot-copilot-file-uploads-disabled-c3d4e5f6-a7b8-49c0-d1e2-f3a4b5c6d7e8-2b49efb6.md) |  |
| [Copilot - Jailbreak Attempt Detected](../content/microsoft-copilot-copilot-jailbreak-attempt-detected-e5f6a7b8-c9d0-41e2-f3a4-b5c6d7e8f9a0-37101c05.md) | `LLMEventData has "JailbreakDetected"` |
| [Copilot - Plugin Created by Non-Admin User](../content/microsoft-copilot-copilot-plugin-created-by-non-admin-user-a1b2c3d4-e5f6-47a8-b9c0-d1e2f3a4b5c6-534a022a.md) | `ActorUserType != "Admin"` |
| [Copilot - Plugin Tampering (Enable and Disable Within 5 Minutes)](../content/microsoft-copilot-copilot-plugin-tampering-enable-and-disable-within-5-minutes-d4e5f6a7-b8c9-40d1-e2f3-a4b5c6d7e8f9-e650fbfe.md) |  |

### Defender Custom Detections (4)

**In solution [Microsoft Copilot](../solutions/microsoft-copilot.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Copilot - File Uploads Disabled](../content/microsoft-copilot-copilot-file-uploads-disabled-xdr-c3d4e5f6-a7b8-49c0-d1e2-f3a4b5c6d7e8-9e220611.md) |  |
| [Copilot - Jailbreak Attempt Detected](../content/microsoft-copilot-copilot-jailbreak-attempt-detected-xdr-e5f6a7b8-c9d0-41e2-f3a4-b5c6d7e8f9a0-ea07f4bd.md) | `LLMEventData has "JailbreakDetected"` |
| [Copilot - Plugin Created by Non-Admin User](../content/microsoft-copilot-copilot-plugin-created-by-non-admin-user-xdr-a1b2c3d4-e5f6-47a8-b9c0-d1e2f3a4b5c6-c9643ecb.md) | `ActorUserType != "Admin"` |
| [Copilot - Plugin Tampering (Enable and Disable Within 5 Minutes)](../content/microsoft-copilot-copilot-plugin-tampering-enable-and-disable-within-5-minutes-xdr-d4e5f6a7-b8c9-40d1-e2f3-a4b5c6d7e8f9-e88c971b.md) |  |

### Hunting Queries (5)

**In solution [Microsoft Copilot](../solutions/microsoft-copilot.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Copilot - Access From External IP Address](../content/microsoft-copilot-copilot-access-from-external-ip-address-f6a7b8c9-d0e1-42f3-a4b5-c6d7e8f9a0b1-76209661.md) | `SrcIpAddr !startswith "10."`<br>`SrcIpAddr !startswith "172."`<br>`SrcIpAddr !startswith "192.168"` |
| [Copilot - Plugin Enabled After Being Disabled](../content/microsoft-copilot-copilot-plugin-enabled-after-being-disabled-b2c3d4e5-f6a7-48b9-c0d1-e2f3a4b5c6d7-7fec45a8.md) |  |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Copilot - Copilot used to access data shortly after a risky sign-in](../content/standalone-content-copilot-copilot-used-to-access-data-shortly-after-a-risky-sign-in-938f3d2c-39de-4c4d-93fd-0db621a41b86-9f84c319.md) |  |
| [Copilot - Cross-prompt injection (XPIA) from a shared file and the users it reached](../content/standalone-content-copilot-cross-prompt-injection-xpia-from-a-shared-file-and-the-users-it-reached-c80729fd-e3ca-4af4-9e67-52e48f4f5790-c1ac0d88.md) |  |
| [Copilot - User accesses far more sensitivity-labelled files through Copilot than their own baseline](../content/standalone-content-copilot-user-accesses-far-more-sensitivity-labelled-files-through-copilot-than-their--52dfd67e-dbc5-4281-8af6-707cb733b0b8-e39b3976.md) |  |

### Workbooks (2)

**In solution [Microsoft Copilot](../solutions/microsoft-copilot.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MicrosoftCopilotActivityMonitoring](../content/microsoft-copilot-microsoftcopilotactivitymonitoring-4219cdf5.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Copilot Activity Monitoring Workbook](../content/github-only-microsoft-copilot-activity-monitoring-workbook-c29accb1.md) |  |

### Defender Workbooks (1)

**In solution [Microsoft Copilot](../solutions/microsoft-copilot.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Copilot Activity Monitoring Workbook](../content/microsoft-copilot-microsoft-copilot-activity-monitoring-workbook-40d299b0-0c05-5d58-bb52-48f2c4541105-8315f5aa.md) |  |

## Selection Criteria Summary (3 criteria, 5 total references)

References by type: 0 connectors, 5 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `LLMEventData has "JailbreakDetected"` | - | 2 | - | - | **2** |
| `ActorUserType != "Admin"` | - | 2 | - | - | **2** |
| `SrcIpAddr !startswith "10."`<br>`SrcIpAddr !startswith "172."`<br>`SrcIpAddr !startswith "192.168"` | - | 1 | - | - | **1** |
| **Total** | **0** | **5** | **0** | **0** | **5** |

### ActorUserType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= Admin` | - | 2 | - | - | **2** |

### LLMEventData

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has JailbreakDetected` | - | 2 | - | - | **2** |

### SrcIpAddr

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!startswith 10.` | - | 1 | - | - | **1** |
| `!startswith 172.` | - | 1 | - | - | **1** |
| `!startswith 192.168` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

