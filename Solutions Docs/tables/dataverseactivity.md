# DataverseActivity

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for DataverseActivity table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Audit, Security |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/dataverseactivity) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Additional Information](#additional-information)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (32 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/dataverseactivity)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| ClientIp | string | The IP address of the device that was used when the activity was logged. |
| CorrelationId | string | A unique value used to associate related rows. |
| CrmOrganizationUniqueName | string | Unique name of the organization. |
| EntityId | string | Unique identifier of the entity. |
| EntityName | string | Name of the entity in the organization. |
| Fields | dynamic | JSON of Key Value pair reflecting the values that were created or updated. |
| InstanceUrl | string | URL to the instance. |
| ItemType | string | The type of object that was accessed or modified. See the ItemType table for details on the types of objects. |
| ItemUrl | string | URL to the record emitting the log. |
| Message | string | Name of the message called in the Dynamics 365 SDK. |
| Operation | string | The name of the operation that the user is performing. |
| OrganizationId | string | The GUID for your organization's Office 365 tenant. This value will always be the same for your organization. |
| OriginalObjectId | string | The ObjectId for Dataverse operation or business activity. |
| Query | string | The query filter parameters used while executing the FetchXML. |
| QueryResults | dynamic | One or multiple unique records returned by the Retrieve and Retrieve Multiple SDK message call. |
| ResultStatus | string | Indicates whether the action (specified in the Operation property) was successful or not. |
| ServiceContextId | string | The unique id associated with service context. |
| ServiceContextIdType | string | Application defined token to define context use. |
| ServiceName | string | Name of the Service generating the log. |
| SourceRecordId | string | Unique identifier of an audit record. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| SystemUserId | string | Unique identifier of the user GUID in the organization. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The date and time in (UTC) when the user performed the activity. |
| Type | string | The name of the table |
| UserAgent | string | The user agent. |
| UserId | string | The Dataverse user ID of the user who performed the action (specified in the Operation property) that resulted in the record being logged. |
| UserKey | string | An alternative ID for the user identified in the UserId property. |
| UserType | string | The type of user that performed the operation. See the UserType table in Office 365 management activity api schema documentation for details on the types of users. |
| UserUpn | string | The UPN (User Principal Name) of the user who performed the action (specified in the Operation property) that resulted in the record being logged. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [DataverseActivity Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/dataverseactivity)

## Additional Information

📖 **Related Documentation:** [Microsoft Dataverse activity logging](https://learn.microsoft.com/power-platform/admin/enable-use-comprehensive-auditing) - Enable and configure Dataverse auditing

## Solutions (1)

This table is used by the following solutions:

- [Microsoft Business Applications](../solutions/microsoft-business-applications.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Dataverse](../connectors/dataverse.md) |  |

---

## Content Items Using This Table (69)

### Analytic Rules (30)

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Anomalous application user activity](../content/microsoft-business-applications-dataverse-anomalous-application-user-activity-0820da12-e895-417f-9175-7c256fcfb33e-25e83157.md) |  |
| [Dataverse - Audit log data deletion](../content/microsoft-business-applications-dataverse-audit-log-data-deletion-f1634822-b7e9-44f5-95ac-fa4a04f14513-cd7a11d3.md) | `Message in "DeleteAuditData,DeleteRecordChangeHistory"` |
| [Dataverse - Audit logging disabled](../content/microsoft-business-applications-dataverse-audit-logging-disabled-ea07523b-e6b8-469b-9e25-cdef1ae6fb45-1a78c3d9.md) | `Message in "Disable Organization Audit,Update,UpdateAuditSettings,User Access Audit is Disabled on the Organization"` |
| [Dataverse - Bulk record ownership re-assignment or sharing](../content/microsoft-business-applications-dataverse-bulk-record-ownership-re-assignment-or-sharing-6e480329-84bc-409a-b97b-22e8102af3ca-962cb9c9.md) | `Message in "Assign,GrantAccess,ModifyAccess"` |
| [Dataverse - Export activity from terminated or notified employee](../content/microsoft-business-applications-dataverse-export-activity-from-terminated-or-notified-employee-0881b209-62c9-4b15-9f9a-e0c1d1b1eb7b-d925cc5f.md) |  |
| [Dataverse - Hierarchy security manipulation](../content/microsoft-business-applications-dataverse-hierarchy-security-manipulation-2df0adf5-92a8-4ee0-a123-3eb5be1eed02-f5cc5237.md) |  |
| [Dataverse - Honeypot instance activity](../content/microsoft-business-applications-dataverse-honeypot-instance-activity-11650b85-d8cc-49c4-8c04-a8a739635983-644d15f1.md) | `Message == "UserSignIn"` |
| [Dataverse - Login by a sensitive privileged user](../content/microsoft-business-applications-dataverse-login-by-a-sensitive-privileged-user-f327816b-9328-4b17-9290-a02adc2f4928-32716765.md) |  |
| [Dataverse - Login from IP in the block list](../content/microsoft-business-applications-dataverse-login-from-ip-in-the-block-list-666fef96-1bb8-4abf-ad72-e5cb49561381-2bf699c4.md) | `Message == "UserSignIn"` |
| [Dataverse - Login from IP not in the allow list](../content/microsoft-business-applications-dataverse-login-from-ip-not-in-the-allow-list-81c693fe-f6c4-4352-bc10-3526f6e22637-6a1a9333.md) |  |
| [Dataverse - Malware found in SharePoint document management site](../content/microsoft-business-applications-dataverse-malware-found-in-sharepoint-document-management-site-2e3878bb-d519-43aa-9992-ea069df099e4-82c1f402.md) |  |
| [Dataverse - Mass deletion of records](../content/microsoft-business-applications-dataverse-mass-deletion-of-records-716cf6d4-97ad-407b-923e-6790083acb58-2ea9461e.md) | `Message == "BulkDelete"` |
| [Dataverse - Mass export of records to Excel](../content/microsoft-business-applications-dataverse-mass-export-of-records-to-excel-57000f0d-ff5d-4166-94b6-aa5fb62b16ec-17a490af.md) |  |
| [Dataverse - Mass record updates](../content/microsoft-business-applications-dataverse-mass-record-updates-df577f0f-1d8a-4420-9057-a07f0edb15c8-7ce89bac.md) | `Message == "Update"` |
| [Dataverse - New Dataverse application user activity type](../content/microsoft-business-applications-dataverse-new-dataverse-application-user-activity-type-5c768e7d-7e5e-4d57-80d4-3f50c96fbf70-4573a9e7.md) |  |
| [Dataverse - New non-interactive identity granted access](../content/microsoft-business-applications-dataverse-new-non-interactive-identity-granted-access-682e230c-e5da-4085-8666-701d1f1be7de-981cd709.md) |  |
| [Dataverse - New sign-in from an unauthorized domain](../content/microsoft-business-applications-dataverse-new-sign-in-from-an-unauthorized-domain-4c1c9aee-8e44-4bb9-bd53-f3e7d6761282-361ae9c5.md) | `Message == "UserSignIn"` |
| [Dataverse - New user agent type that was not used before](../content/microsoft-business-applications-dataverse-new-user-agent-type-that-was-not-used-before-34a5d79b-8f9a-420c-aa64-7f4d262ac29a-99e2d75d.md) | `UserAgent has_any "Gecko"` |
| [Dataverse - New user agent type that was not used with Office 365](../content/microsoft-business-applications-dataverse-new-user-agent-type-that-was-not-used-with-office-365-094b3c0a-1f63-42f7-9535-c8c7b7198328-ba0f47d1.md) |  |
| [Dataverse - Organization settings modified](../content/microsoft-business-applications-dataverse-organization-settings-modified-a6f6b734-3db8-4259-a988-69e0b8eac0c2-7b2f4c63.md) | `EntityName == "organization"`<br>`Message == "Update"` |
| [Dataverse - Removal of blocked file extensions](../content/microsoft-business-applications-dataverse-removal-of-blocked-file-extensions-1b1061be-2595-4492-af6d-1c8a5fc9576d-1471a08b.md) | `EntityName == "organization"`<br>`Message == "Update"` |
| [Dataverse - SharePoint document management site added or updated](../content/microsoft-business-applications-dataverse-sharepoint-document-management-site-added-or-updated-c4c3510a-0ee0-4561-9835-47882ffa7f46-49ba329f.md) | `EntityName == "sharepointsite"`<br>`Message in "Create,Update"` |
| [Dataverse - Suspicious security role modifications](../content/microsoft-business-applications-dataverse-suspicious-security-role-modifications-e44a58b2-b63a-4eb9-92da-85660d73495c-6fcc2dde.md) |  |
| [Dataverse - Suspicious use of TDS endpoint](../content/microsoft-business-applications-dataverse-suspicious-use-of-tds-endpoint-d875af10-6bb9-4d6a-a6e4-78439a98bf4b-79440ea8.md) | `Message == "ExecutePowerBISql"` |
| [Dataverse - Suspicious use of Web API](../content/microsoft-business-applications-dataverse-suspicious-use-of-web-api-8a6ecba2-ccfe-4c8c-b086-fa3e6ff7fa86-3da7d04c.md) | `Message == "UserSignIn"` |
| [Dataverse - TI map IP to DataverseActivity](../content/microsoft-business-applications-dataverse-ti-map-ip-to-dataverseactivity-56d5aa0c-d871-4167-ba13-61c2f0fd17bf-cc32474f.md) |  |
| [Dataverse - TI map URL to DataverseActivity](../content/microsoft-business-applications-dataverse-ti-map-url-to-dataverseactivity-d88a0e22-3b6a-40c2-af28-c064b44d03b7-bcfd5ea3.md) | `Fields has "http"`<br>`Message in "Create,Update"` |
| [Dataverse - Terminated employee exfiltration to USB drive](../content/microsoft-business-applications-dataverse-terminated-employee-exfiltration-to-usb-drive-c5e75cb6-cea0-49c2-a998-da414035aac1-627b05d7.md) |  |
| [Dataverse - Unusual sign-in following disabled IP address-based cookie binding protection](../content/microsoft-business-applications-dataverse-unusual-sign-in-following-disabled-ip-address-based-cookie-bin-d7c9549c-7246-4555-8e53-d7b0db546764-05625607.md) |  |
| [Dataverse - User bulk retrieval outside normal activity](../content/microsoft-business-applications-dataverse-user-bulk-retrieval-outside-normal-activity-08cb7ffc-59c6-4e7d-88e0-327371c9431b-d673ce2b.md) | `Message == "RetrieveMultiple"` |

### Defender Custom Detections (30)

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Anomalous application user activity](../content/microsoft-business-applications-dataverse-anomalous-application-user-activity-xdr-0820da12-e895-417f-9175-7c256fcfb33e-a284edf1.md) |  |
| [Dataverse - Audit log data deletion](../content/microsoft-business-applications-dataverse-audit-log-data-deletion-xdr-f1634822-b7e9-44f5-95ac-fa4a04f14513-37826b0d.md) | `Message in "DeleteAuditData,DeleteRecordChangeHistory"` |
| [Dataverse - Audit logging disabled](../content/microsoft-business-applications-dataverse-audit-logging-disabled-xdr-ea07523b-e6b8-469b-9e25-cdef1ae6fb45-00da50e0.md) |  |
| [Dataverse - Bulk record ownership re-assignment or sharing](../content/microsoft-business-applications-dataverse-bulk-record-ownership-re-assignment-or-sharing-xdr-6e480329-84bc-409a-b97b-22e8102af3ca-4e79fdc4.md) | `Message in "Assign,GrantAccess,ModifyAccess"` |
| [Dataverse - Export activity from terminated or notified employee](../content/microsoft-business-applications-dataverse-export-activity-from-terminated-or-notified-employee-xdr-0881b209-62c9-4b15-9f9a-e0c1d1b1eb7b-8f5deb1f.md) |  |
| [Dataverse - Hierarchy security manipulation](../content/microsoft-business-applications-dataverse-hierarchy-security-manipulation-xdr-2df0adf5-92a8-4ee0-a123-3eb5be1eed02-8af160d1.md) |  |
| [Dataverse - Honeypot instance activity](../content/microsoft-business-applications-dataverse-honeypot-instance-activity-xdr-11650b85-d8cc-49c4-8c04-a8a739635983-fdb69c90.md) | `Message == "UserSignIn"` |
| [Dataverse - Login by a sensitive privileged user](../content/microsoft-business-applications-dataverse-login-by-a-sensitive-privileged-user-xdr-f327816b-9328-4b17-9290-a02adc2f4928-00ae2264.md) |  |
| [Dataverse - Login from IP in the block list](../content/microsoft-business-applications-dataverse-login-from-ip-in-the-block-list-xdr-666fef96-1bb8-4abf-ad72-e5cb49561381-ee22b184.md) | `Message == "UserSignIn"` |
| [Dataverse - Login from IP not in the allow list](../content/microsoft-business-applications-dataverse-login-from-ip-not-in-the-allow-list-xdr-81c693fe-f6c4-4352-bc10-3526f6e22637-21b59611.md) |  |
| [Dataverse - Malware found in SharePoint document management site](../content/microsoft-business-applications-dataverse-malware-found-in-sharepoint-document-management-site-xdr-2e3878bb-d519-43aa-9992-ea069df099e4-4b5c0032.md) |  |
| [Dataverse - Mass deletion of records](../content/microsoft-business-applications-dataverse-mass-deletion-of-records-xdr-716cf6d4-97ad-407b-923e-6790083acb58-e4eb88f3.md) | `Message == "BulkDelete"` |
| [Dataverse - Mass export of records to Excel](../content/microsoft-business-applications-dataverse-mass-export-of-records-to-excel-xdr-57000f0d-ff5d-4166-94b6-aa5fb62b16ec-42f7832e.md) |  |
| [Dataverse - Mass record updates](../content/microsoft-business-applications-dataverse-mass-record-updates-xdr-df577f0f-1d8a-4420-9057-a07f0edb15c8-b61b1a60.md) | `Message == "Update"` |
| [Dataverse - New Dataverse application user activity type](../content/microsoft-business-applications-dataverse-new-dataverse-application-user-activity-type-xdr-5c768e7d-7e5e-4d57-80d4-3f50c96fbf70-628ea0bd.md) |  |
| [Dataverse - New non-interactive identity granted access](../content/microsoft-business-applications-dataverse-new-non-interactive-identity-granted-access-xdr-682e230c-e5da-4085-8666-701d1f1be7de-68dc2003.md) |  |
| [Dataverse - New sign-in from an unauthorized domain](../content/microsoft-business-applications-dataverse-new-sign-in-from-an-unauthorized-domain-xdr-4c1c9aee-8e44-4bb9-bd53-f3e7d6761282-a7aed525.md) | `Message == "UserSignIn"` |
| [Dataverse - New user agent type that was not used before](../content/microsoft-business-applications-dataverse-new-user-agent-type-that-was-not-used-before-xdr-34a5d79b-8f9a-420c-aa64-7f4d262ac29a-89f2d736.md) | `UserAgent has_any "Gecko"` |
| [Dataverse - New user agent type that was not used with Office 365](../content/microsoft-business-applications-dataverse-new-user-agent-type-that-was-not-used-with-office-365-xdr-094b3c0a-1f63-42f7-9535-c8c7b7198328-9758614e.md) |  |
| [Dataverse - Organization settings modified](../content/microsoft-business-applications-dataverse-organization-settings-modified-xdr-a6f6b734-3db8-4259-a988-69e0b8eac0c2-7893b9c8.md) | `EntityName == "organization"`<br>`Message == "Update"` |
| [Dataverse - Removal of blocked file extensions](../content/microsoft-business-applications-dataverse-removal-of-blocked-file-extensions-xdr-1b1061be-2595-4492-af6d-1c8a5fc9576d-436ce839.md) | `EntityName == "organization"`<br>`Message == "Update"` |
| [Dataverse - SharePoint document management site added or updated](../content/microsoft-business-applications-dataverse-sharepoint-document-management-site-added-or-updated-xdr-c4c3510a-0ee0-4561-9835-47882ffa7f46-d558da4c.md) | `EntityName == "sharepointsite"`<br>`Message in "Create,Update"` |
| [Dataverse - Suspicious security role modifications](../content/microsoft-business-applications-dataverse-suspicious-security-role-modifications-xdr-e44a58b2-b63a-4eb9-92da-85660d73495c-e46343ab.md) |  |
| [Dataverse - Suspicious use of TDS endpoint](../content/microsoft-business-applications-dataverse-suspicious-use-of-tds-endpoint-xdr-d875af10-6bb9-4d6a-a6e4-78439a98bf4b-c11b6df3.md) | `Message == "ExecutePowerBISql"` |
| [Dataverse - Suspicious use of Web API](../content/microsoft-business-applications-dataverse-suspicious-use-of-web-api-xdr-8a6ecba2-ccfe-4c8c-b086-fa3e6ff7fa86-bcaee20a.md) | `Message == "UserSignIn"` |
| [Dataverse - TI map IP to DataverseActivity](../content/microsoft-business-applications-dataverse-ti-map-ip-to-dataverseactivity-xdr-56d5aa0c-d871-4167-ba13-61c2f0fd17bf-8ee3554c.md) |  |
| [Dataverse - TI map URL to DataverseActivity](../content/microsoft-business-applications-dataverse-ti-map-url-to-dataverseactivity-xdr-d88a0e22-3b6a-40c2-af28-c064b44d03b7-59bd1374.md) | `Fields has "http"`<br>`Message in "Create,Update"` |
| [Dataverse - Terminated employee exfiltration to USB drive](../content/microsoft-business-applications-dataverse-terminated-employee-exfiltration-to-usb-drive-xdr-c5e75cb6-cea0-49c2-a998-da414035aac1-a5144905.md) |  |
| [Dataverse - Unusual sign-in following disabled IP address-based cookie binding protection](../content/microsoft-business-applications-dataverse-unusual-sign-in-following-disabled-ip-address-based-cookie-xdr-d7c9549c-7246-4555-8e53-d7b0db546764-fee2b7c2.md) |  |
| [Dataverse - User bulk retrieval outside normal activity](../content/microsoft-business-applications-dataverse-user-bulk-retrieval-outside-normal-activity-xdr-08cb7ffc-59c6-4e7d-88e0-327371c9431b-83f026da.md) | `Message == "RetrieveMultiple"` |

### Hunting Queries (7)

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Activity after Microsoft Entra alerts](../content/microsoft-business-applications-dataverse-activity-after-microsoft-entra-alerts-428c3d41-e441-4244-994e-b059d6316bc4-b180c05f.md) |  |
| [Dataverse - Activity after failed logons](../content/microsoft-business-applications-dataverse-activity-after-failed-logons-dafcc598-2987-4aa0-947e-7d0449677689-8b8942dc.md) |  |
| [Dataverse - Cross-environment data export activity](../content/microsoft-business-applications-dataverse-cross-environment-data-export-activity-74a48db8-dc1d-414e-9709-39fa3f8a2246-f5b62c63.md) |  |
| [Dataverse - Dataverse export copied to USB devices](../content/microsoft-business-applications-dataverse-dataverse-export-copied-to-usb-devices-f9658e11-e277-4a65-8f91-2cb94cf7497c-664d805c.md) |  |
| [Dataverse - Generic client app used to access production environments](../content/microsoft-business-applications-dataverse-generic-client-app-used-to-access-production-environments-90bcbd4e-e8b5-4a5d-9fe6-d0f9f0220b4a-72c7ad56.md) |  |
| [Dataverse - Identity management activity outside of privileged directory role membership](../content/microsoft-business-applications-dataverse-identity-management-activity-outside-of-privileged-directory-r-c7e6e48a-0514-4989-bc90-4a3c9207ede1-5ce4101d.md) |  |
| [Dataverse - Identity management changes without MFA](../content/microsoft-business-applications-dataverse-identity-management-changes-without-mfa-385234b7-d96c-4dc3-9c0e-ceb46048d487-58611350.md) |  |

### Workbooks (1)

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):** `Message in "Delete,SendEmail"`<br>`Message contains "ExportToExcel"`<br>`Message contains "Retrieve"`<br>`OriginalObjectId startswith "GrantAccess"`

| Workbook |
|:-------------|
| [Dynamics365Activity](../content/microsoft-business-applications-dynamics365activity-1015284f.md) |

### Defender Workbooks (1)

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):** `Message in "Delete,SendEmail"`<br>`Message contains "ExportToExcel"`<br>`Message contains "Retrieve"`<br>`OriginalObjectId startswith "GrantAccess"`

| Content Item |
|:-------------|
| [Dynamics 365 Activity](../content/microsoft-business-applications-dynamics-365-activity-48e11353-4cf8-5253-a08c-bab36cb58429-acef940c.md) |

## Selection Criteria Summary (13 criteria, 33 total references)

References by type: 0 connectors, 33 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Message == "UserSignIn"` | - | 8 | - | - | **8** |
| `EntityName == "organization"`<br>`Message == "Update"` | - | 4 | - | - | **4** |
| `Message in "DeleteAuditData,DeleteRecordChangeHistory"` | - | 2 | - | - | **2** |
| `Message in "Assign,GrantAccess,ModifyAccess"` | - | 2 | - | - | **2** |
| `Message == "BulkDelete"` | - | 2 | - | - | **2** |
| `Message == "Update"` | - | 2 | - | - | **2** |
| `UserAgent has_any "Gecko"` | - | 2 | - | - | **2** |
| `EntityName == "sharepointsite"`<br>`Message in "Create,Update"` | - | 2 | - | - | **2** |
| `Message == "ExecutePowerBISql"` | - | 2 | - | - | **2** |
| `Fields has "http"`<br>`Message in "Create,Update"` | - | 2 | - | - | **2** |
| `Message == "RetrieveMultiple"` | - | 2 | - | - | **2** |
| `Message in "Delete,SendEmail"`<br>`Message contains "ExportToExcel"`<br>`Message contains "Retrieve"`<br>`OriginalObjectId startswith "GrantAccess"` | - | 2 | - | - | **2** |
| `Message in "Disable Organization Audit,Update,UpdateAuditSettings,User Access Audit is Disabled on the Organization"` | - | 1 | - | - | **1** |
| **Total** | **0** | **33** | **0** | **0** | **33** |

### EntityName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `organization` | - | 4 | - | - | **4** |
| `sharepointsite` | - | 2 | - | - | **2** |

### Fields

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has http` | - | 2 | - | - | **2** |

### Message

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Update` | - | 11 | - | - | **11** |
| `UserSignIn` | - | 8 | - | - | **8** |
| `Create` | - | 4 | - | - | **4** |
| `DeleteAuditData` | - | 2 | - | - | **2** |
| `DeleteRecordChangeHistory` | - | 2 | - | - | **2** |
| `Assign` | - | 2 | - | - | **2** |
| `GrantAccess` | - | 2 | - | - | **2** |
| `ModifyAccess` | - | 2 | - | - | **2** |
| `BulkDelete` | - | 2 | - | - | **2** |
| `ExecutePowerBISql` | - | 2 | - | - | **2** |
| `RetrieveMultiple` | - | 2 | - | - | **2** |
| `Delete` | - | 2 | - | - | **2** |
| `SendEmail` | - | 2 | - | - | **2** |
| `contains ExportToExcel` | - | 2 | - | - | **2** |
| `contains Retrieve` | - | 2 | - | - | **2** |
| `Disable Organization Audit` | - | 1 | - | - | **1** |
| `UpdateAuditSettings` | - | 1 | - | - | **1** |
| `User Access Audit is Disabled on the Organization` | - | 1 | - | - | **1** |

### OriginalObjectId

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `startswith GrantAccess` | - | 2 | - | - | **2** |

### UserAgent

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has_any Gecko` | - | 2 | - | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

