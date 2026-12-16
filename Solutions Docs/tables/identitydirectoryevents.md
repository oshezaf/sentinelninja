# IdentityDirectoryEvents

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Events involving an on-premises domain controller running Active Directory (AD). This table covers a range of identity-related events and system events on the domain controller.

| Attribute | Value |
|:----------|:------|
| **Category** | Security, XDR |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/identitydirectoryevents) |
| **Defender XDR Advanced Hunting Schema** | [View Documentation](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-identitydirectoryevents-table) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (28 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/identitydirectoryevents)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AccountDisplayName | string | Name of the account user displayed in the address book |
| AccountDomain | string | Domain of the account |
| AccountName | string | User name of the account |
| AccountObjectId | string | Unique identifier for the account in Azure AD |
| AccountSid | string | Security Identifier (SID) of the account |
| AccountUpn | string | User principal name (UPN) of the account |
| ActionType | string | Type of activity that triggered the event |
| AdditionalFields | dynamic | Additional information about the entity or event |
| Application | string | Application that performed the recorded action |
| DestinationDeviceName | string | Name of the device running the server application that processed the recorded action |
| DestinationIPAddress | string | IP address of the device running the server application that processed the recorded action |
| DestinationPort | string | Destination port of related network communications |
| DeviceName | string | Fully qualified domain name (FQDN) of the device |
| IPAddress | string | IP address assigned to the endpoint and used during related network communications |
| ISP | string | Internet service provider (ISP) associated with the endpoint IP address |
| Location | string | City, country, or other geographic location associated with the event |
| Port | string | TCP port used during communication |
| Protocol | string | Protocol used during the communication |
| ReportId | string | Unique identifier for the event |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TargetAccountDisplayName | string | Display name of the account that the recorded action was applied to |
| TargetAccountUpn | string | User principal name (UPN) of the account that the recorded action was applied to |
| TargetDeviceName | string | Fully qualified domain name (FQDN) of the device that the recorded action was applied to |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Date and time (UTC) when the record was generated |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [IdentityDirectoryEvents Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/identitydirectoryevents)
- [IdentityDirectoryEvents Schema Reference (Defender XDR)](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-identitydirectoryevents-table)

## Solutions (3)

This table is used by the following solutions:

- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)
- [SOX IT Compliance](../solutions/sox-it-compliance.md)
- [Standalone Content](../solutions/standalone-content.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Defender XDR](../connectors/microsoftthreatprotection.md) |  |

---

## Content Items Using This Table (16)

### Hunting Queries (9)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [SAM Name Change CVE-2021-42278](../content/microsoft-defender-xdr-sam-name-change-cve-2021-42278-1299962c-804e-459a-8d3d-41d68bc45ba2-fdacc34d.md) | `ActionType == "SAM Account Name changed"` |
| [detect-remote-code-execution-via-wmi-tasks-services](../content/microsoft-defender-xdr-detect-remote-code-execution-via-wmi-tasks-services-304c5b69-0f17-47bf-8f76-0e79c284cd5b-4b47f29c.md) | `ActionType in "Service creation,Task scheduling,WMI execution"` |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Active Directory Account lockout and unlocks](../content/standalone-content-active-directory-account-lockout-and-unlocks-9f384f37-ff17-446d-b49a-40c6fb98b1ba-0da18d82.md) | `ActionType == "Account Unlock changed"` |
| [Find_deleted_accounts_and_by_whom](../content/standalone-content-find-deleted-accounts-and-by-whom-e5b0ee9b-7fa4-4641-8363-bd2d72f1bf5b-af461c5b.md) | `ActionType == "Account deleted"` |
| [MDI_Group_Memebership_Changes](../content/standalone-content-mdi-group-memebership-changes-b66fb322-247a-4472-a231-2533b34ed059-9c3957c4.md) | `ActionType == "Group Membership changed"`<br>`Application == "Active Directory"` |
| [MDI_Objects_Moving_OUs](../content/standalone-content-mdi-objects-moving-ous-4a6fc14d-5f8e-49fe-8623-c20dd0d826a8-d5857b66.md) | `ActionType == "Account Path changed"` |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Active Directory Sensitive Group Modifications](../content/github-only-active-directory-sensitive-group-modifications-20774145-ef68-42ab-9f3f-19fecbcdbac9-aff95e29.md) | `ActionType == "Group Membership changed"` |
| [SAM-Name-Changes-CVE-2021-42278](../content/github-only-sam-name-changes-cve-2021-42278-89ce68d5-dd48-4f3f-b102-336fc4ebdda9-e19aa6ce.md) | `ActionType == "SAM Account Name changed"` |
| [detect-remote-code-execution-via-wmi-tasks-services](../content/github-only-detect-remote-code-execution-via-wmi-tasks-services-304c5b69-0f17-47bf-8f76-0e79c284cd5b-4468b64e.md) | `ActionType in "Service creation,Task scheduling,WMI execution"` |

### Workbooks (5)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MicrosoftDefenderForIdentity](../content/microsoft-defender-xdr-microsoftdefenderforidentity-19dcc30d.md) |  |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `ActionType in "DirectoryRoleMembershipChanged,GroupMembershipChanged,PrivilegeEscalation,SensitiveAccountChanged,UserAccountControlChanged"`

| Workbook |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-6426e0a3.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) |  |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) |  |

### Defender Workbooks (2)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Defender For Identity](../content/microsoft-defender-xdr-microsoft-defender-for-identity-200c5dd2-9786-5619-8425-4508a238d76a-5d1e0dd6.md) |  |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `ActionType in "DirectoryRoleMembershipChanged,GroupMembershipChanged,PrivilegeEscalation,SensitiveAccountChanged,UserAccountControlChanged"`

| Content Item |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-92992aac-b0c0-5748-9d46-9439c3d9a2b7-2062b30a.md) |

## Selection Criteria Summary (8 criteria, 11 total references)

References by type: 0 connectors, 11 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ActionType in "Service creation,Task scheduling,WMI execution"` | - | 2 | - | - | **2** |
| `ActionType == "SAM Account Name changed"` | - | 2 | - | - | **2** |
| `ActionType in "DirectoryRoleMembershipChanged,GroupMembershipChanged,PrivilegeEscalation,SensitiveAccountChanged,UserAccountControlChanged"` | - | 2 | - | - | **2** |
| `ActionType == "Group Membership changed"` | - | 1 | - | - | **1** |
| `ActionType == "Account deleted"` | - | 1 | - | - | **1** |
| `ActionType == "Group Membership changed"`<br>`Application == "Active Directory"` | - | 1 | - | - | **1** |
| `ActionType == "Account Path changed"` | - | 1 | - | - | **1** |
| `ActionType == "Account Unlock changed"` | - | 1 | - | - | **1** |
| **Total** | **0** | **11** | **0** | **0** | **11** |

### ActionType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Service creation` | - | 2 | - | - | **2** |
| `Task scheduling` | - | 2 | - | - | **2** |
| `WMI execution` | - | 2 | - | - | **2** |
| `SAM Account Name changed` | - | 2 | - | - | **2** |
| `Group Membership changed` | - | 2 | - | - | **2** |
| `DirectoryRoleMembershipChanged` | - | 2 | - | - | **2** |
| `GroupMembershipChanged` | - | 2 | - | - | **2** |
| `PrivilegeEscalation` | - | 2 | - | - | **2** |
| `SensitiveAccountChanged` | - | 2 | - | - | **2** |
| `UserAccountControlChanged` | - | 2 | - | - | **2** |
| `Account deleted` | - | 1 | - | - | **1** |
| `Account Path changed` | - | 1 | - | - | **1** |
| `Account Unlock changed` | - | 1 | - | - | **1** |

### Application

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Active Directory` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

