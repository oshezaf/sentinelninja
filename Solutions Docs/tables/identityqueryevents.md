# IdentityQueryEvents

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Queries for Active Directory objects, such as users, groups, devices, and domains

| Attribute | Value |
|:----------|:------|
| **Category** | Security, XDR |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/identityqueryevents) |
| **Defender XDR Advanced Hunting Schema** | [View Documentation](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-identityqueryevents-table) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (30 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/identityqueryevents)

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
| Location | string | City, country, or other geographic location associated with the event |
| Port | string | TCP port used during communication |
| Protocol | string | Protocol used during the communication |
| Query | string | String used to run the query |
| QueryTarget | string | Name of user, group, device, domain, or any other entity type being queried |
| QueryType | string | Type of query, such as QueryGroup, QueryUser, or EnumerateUsers |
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

- [IdentityQueryEvents Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/identityqueryevents)
- [IdentityQueryEvents Schema Reference (Defender XDR)](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-identityqueryevents-table)

## Solutions (1)

This table is used by the following solutions:

- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Defender XDR](../connectors/microsoftthreatprotection.md) |  |

---

## Content Items Using This Table (14)

### Hunting Queries (10)

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [DNSPattern [Nobelium]](../content/github-only-dnspattern-[nobelium]-6c87bdb8-a44e-452a-b782-542640d985e3-79e5127f.md) | `ActionType in "DNS query,DnsQueryResponse"` |
| [EncodedDomainURL [Nobelium]](../content/github-only-encodeddomainurl-[nobelium]-c561bf69-6a6c-4d0a-960a-b69e0e7c8f51-72f5ce64.md) | `ActionType in "DNS query,DnsQueryResponse"` |
| [MultipleLdaps](../content/github-only-multipleldaps-13476066-24d0-4b19-8fd5-28fe42ab35f6-3119160b.md) | `ActionType == "LDAP query"` |
| [MultipleSensitiveLdaps](../content/github-only-multiplesensitiveldaps-36582cd7-ddd2-43bc-be79-293a61c42cbe-4ebd792d.md) | `ActionType == "LDAP query"` |
| [PasswordSearch](../content/github-only-passwordsearch-ba3da496-7559-4288-834e-8de26a90eb6e-d2a90c36.md) | `ActionType == "LDAP query"` |
| [Roasting](../content/github-only-roasting-17a34f6c-b3ba-42a0-810a-1746281e672d-a36a08fa.md) |  |
| [SensitiveLdaps](../content/github-only-sensitiveldaps-86d343dd-1b7c-496f-adba-be52469574d6-2e1f5877.md) | `ActionType == "LDAP query"` |
| [VulnComputers](../content/github-only-vulncomputers-ab8b5893-0c82-4a8c-ae19-43669b3d1eba-ede06b6b.md) | `ActionType == "LDAP query"` |
| [c2-lookup-from-nonbrowser[Nobelium] (1)](../content/github-only-c2-lookup-from-nonbrowser[nobelium]-1-58899f81-6ad4-4f42-9003-5e315c43585e-46ad1ee8.md) | `ActionType == "DNS query"`<br>`QueryTarget has "appsync-api"`<br>`QueryTarget has "avsvmcloud.com"` |
| [c2-lookup-response[Nobelium] (1)](../content/github-only-c2-lookup-response[nobelium]-1-10a55c6e-8cce-4c6a-891c-99ead1771446-c97085fc.md) | `ActionType == "DNS query"`<br>`QueryTarget has "appsync-api"`<br>`QueryTarget has "avsvmcloud.com"` |

### Workbooks (3)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):** `ActionType in "LogonFailed,LogonSuccess"`

| Workbook |
|:-------------|
| [MicrosoftDefenderForIdentity](../content/microsoft-defender-xdr-microsoftdefenderforidentity-19dcc30d.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |
| [Workspace Usage Report](../content/github-only-workspace-usage-report-bc24c7df.md) |  |

### Defender Workbooks (1)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):** `ActionType in "LogonFailed,LogonSuccess"`

| Content Item |
|:-------------|
| [Microsoft Defender For Identity](../content/microsoft-defender-xdr-microsoft-defender-for-identity-200c5dd2-9786-5619-8425-4508a238d76a-5d1e0dd6.md) |

## Selection Criteria Summary (4 criteria, 11 total references)

References by type: 0 connectors, 11 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ActionType == "LDAP query"` | - | 5 | - | - | **5** |
| `ActionType == "DNS query"`<br>`QueryTarget has "appsync-api"`<br>`QueryTarget has "avsvmcloud.com"` | - | 2 | - | - | **2** |
| `ActionType in "DNS query,DnsQueryResponse"` | - | 2 | - | - | **2** |
| `ActionType in "LogonFailed,LogonSuccess"` | - | 2 | - | - | **2** |
| **Total** | **0** | **11** | **0** | **0** | **11** |

### ActionType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `LDAP query` | - | 5 | - | - | **5** |
| `DNS query` | - | 4 | - | - | **4** |
| `DnsQueryResponse` | - | 2 | - | - | **2** |
| `LogonFailed` | - | 2 | - | - | **2** |
| `LogonSuccess` | - | 2 | - | - | **2** |

### QueryTarget

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has appsync-api` | - | 2 | - | - | **2** |
| `has avsvmcloud.com` | - | 2 | - | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

