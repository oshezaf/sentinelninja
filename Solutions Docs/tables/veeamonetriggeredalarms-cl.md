# VeeamOneTriggeredAlarms_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (25 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/VeeamOneTriggeredAlarms_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| AlarmTemplateId | int |
| ChildAlarmsCount | int |
| Comment | string |
| Computer | string |
| Description | string |
| ManagementGroupName | string |
| MG | string |
| Name | string |
| ObjectId | int |
| ObjectName | string |
| ObjectType | string |
| PredefinedAlarmId | int |
| RawData | string |
| RemediationDescription | string |
| RemediationMode | string |
| RepeatCount | int |
| SourceSystem | string |
| Status | string |
| TenantId | string |
| TimeGenerated | datetime |
| TriggeredAlarmId | int |
| TriggeredTime | datetime |
| Type | string |
| VoneHostName | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Veeam](../solutions/veeam.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Veeam Data Connector (using Azure Functions)](../connectors/veeamcustomtablesdataconnector.md) |  |

---

## Content Items Using This Table (20)

### Analytic Rules (18)

**In solution [Veeam](../solutions/veeam.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Veeam ONE Application with No Recent Data Backup Sessions](../content/veeam-veeam-one-application-with-no-recent-data-backup-sessions-73e36985-d65d-4852-b3cc-5e8f4b64b39c-18d04ddc.md) |  |
| [Veeam ONE Backup Copy RPO](../content/veeam-veeam-one-backup-copy-rpo-7fb6d1b6-48e4-442b-ba4d-1b5fb5fa379b-100c041e.md) |  |
| [Veeam ONE Backup Server Security and Compliance State](../content/veeam-veeam-one-backup-server-security-and-compliance-state-7ad4b9ff-8089-4b70-b98e-a2ca995611e9-2f1962bd.md) |  |
| [Veeam ONE Computer with No Backup](../content/veeam-veeam-one-computer-with-no-backup-c0ead324-d8e8-484d-b590-9639f5ac5d93-344752d4.md) |  |
| [Veeam ONE Immutability Change Tracking](../content/veeam-veeam-one-immutability-change-tracking-21ef1e12-75ac-43be-a77e-d2cee4c69225-44705314.md) |  |
| [Veeam ONE Immutability State](../content/veeam-veeam-one-immutability-state-b5785a66-3722-4bdc-9d12-bb40f2cf4824-591ab1f0.md) |  |
| [Veeam ONE Job Disabled](../content/veeam-veeam-one-job-disabled-1a9e31d6-2116-4ff1-8ee7-abc957c34350-e6ef7112.md) |  |
| [Veeam ONE Job Disabled (Veeam Backup for Microsoft 365)](../content/veeam-veeam-one-job-disabled-veeam-backup-for-microsoft-365-176abf3c-392a-47bd-b565-a4ecfd0ff7ec-25ee2a1f.md) |  |
| [Veeam ONE Malware Detection Change Tracking](../content/veeam-veeam-one-malware-detection-change-tracking-2a860019-0eda-4b49-bc62-8f683aed4929-cb3c5094.md) |  |
| [Veeam ONE Possible Ransomware Activity (Hyper-V)](../content/veeam-veeam-one-possible-ransomware-activity-hyper-v-d48f9671-adc0-45e5-a477-670ef38bc132-af6c3fee.md) |  |
| [Veeam ONE Possible Ransomware Activity (vSphere)](../content/veeam-veeam-one-possible-ransomware-activity-vsphere-37d97c4d-a42f-495b-a523-376416b278b5-8f775dfd.md) |  |
| [Veeam ONE Suspicious Incremental Backup Size](../content/veeam-veeam-one-suspicious-incremental-backup-size-8bb38c66-ca2a-4ad0-9b49-1e60368f8a19-23fe1def.md) |  |
| [Veeam ONE Unusual Job Duration](../content/veeam-veeam-one-unusual-job-duration-04530ba4-b26e-4a83-8057-a4fc286de848-0b7485c8.md) |  |
| [Veeam ONE Unusual Job Duration (Veeam Backup for Microsoft 365)](../content/veeam-veeam-one-unusual-job-duration-veeam-backup-for-microsoft-365-cab7396a-9a18-45e7-b685-945e8bf825cb-5c51314b.md) |  |
| [Veeam ONE VM with No Backup](../content/veeam-veeam-one-vm-with-no-backup-0e76e420-fa55-4718-adc6-40a1a76411af-aa1124e9.md) |  |
| [Veeam ONE VM with No Backup (Hyper-V)](../content/veeam-veeam-one-vm-with-no-backup-hyper-v-ae880194-5766-46d3-a17b-c8c53e9ca96c-8666a76e.md) |  |
| [Veeam ONE VM with No Replica](../content/veeam-veeam-one-vm-with-no-replica-128ea2a4-1047-4f28-ad55-b1b88357d172-1cdf365f.md) |  |
| [Veeam ONE VM with No Replica (Hyper-V)](../content/veeam-veeam-one-vm-with-no-replica-hyper-v-6117e317-4b90-4bcc-a71f-0c1f29d82ce3-5e9c3162.md) |  |

### Workbooks (2)

**In solution [Veeam](../solutions/veeam.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [VeeamSecurityActivities](../content/veeam-veeamsecurityactivities-f559a349.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [VeeamSecurityActivites](../content/github-only-veeamsecurityactivites-4f8fb3e5.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

