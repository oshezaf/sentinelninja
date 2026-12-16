# OfficeActivity

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for OfficeActivity table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Office 365 |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/officeactivity) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (144 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/officeactivity)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable is `false` ingestion isn't billed to your Azure account |
| _ResourceId | string | A unique identifier for the resource that the record is associated with |
| _SubscriptionId | string | A unique identifier for the subscription that the record is associated with |
| AADGroupId | string | Microsoft Entra ID group id |
| AADTarget | string | The user that the action (identified by the Operation property) was performed on |
| Activity | string | The activity that the user performed. |
| Actor | string | The user or service principal that performed the action |
| ActorContextId | string | The GUID of the organization that the actor belongs to |
| ActorIpAddress | string | The actor's IP address in IPV4 or IPV6 address format |
| AddOnGuid | string | The unique identifier of the add-on generated this event |
| AddonName | string | The name of the add-on that generated this event |
| AddOnType | string | The type of add-on that generated this event |
| AffectedItems | string | Information about each item in the group |
| AppAccessContext | dynamic | The application context for the user or service principal that performed the action. |
| AppDistributionMode | string | Application distribution mode |
| AppId | string | Application ID |
| Application | string | The application name |
| ApplicationId | string | SharePoint application ID |
| AppPoolName | string | The App pool name |
| ArtifactsShared | dynamic | The artifacts shared in the meeting. |
| Attendees | dynamic | The list of attendees for the meeting. |
| AzureActiveDirectory_EventType | string | The type of Azure AD event |
| AzureADAppId | string | Teams Application Azure AD ID |
| ChannelGuid | string | A unique identifier for the channel being audited |
| ChannelName | string | The name of the channel being audited |
| ChannelType | string | The type of channel being audited (Standard/Private) |
| ChatName | string | The name of the chat |
| ChatThreadId | string | The Id of the chat thread |
| Client | string | Details about the client device, device OS, and device browser that was used for the of the account login event |
| Client_IPAddress | string | The IP address of the device that was used when the operation was logged |
| ClientAppId | string | Client application ID |
| ClientInfoString | string | Information about the email client that was used to perform the operation |
| ClientIP | string | The IP address of the device that was used when the activity was logged |
| ClientMachineName | string | The machine name that hosts the Outlook client |
| ClientProcessName | string | The email client that was used to access the mailbox |
| ClientVersion | string | The version of the email client |
| CommunicationType | string | The type of communications that was conducted |
| CrossMailboxOperations | bool | Indicates if the operation involved more than one mailbox |
| CustomEvent | string | Optional string for custom events |
| DataCenterSecurityEventType | int | The type of dmdlet event in lock box |
| DestFolder | string | The destination folder |
| DestinationFileExtension | string | The file extension of a file that is copied or moved |
| DestinationFileName | string | The name of the file that is copied or moved |
| DestinationRelativeUrl | string | The URL of the destination folder where a file is copied or moved |
| DestMailboxId | string | Set only if the CrossMailboxOperations parameter is True |
| DestMailboxOwnerMasterAccountSid | string | Set only if the CrossMailboxOperations parameter is True |
| DestMailboxOwnerSid | string | Set only if the CrossMailboxOperations parameter is True |
| DestMailboxOwnerUPN | string | Set only if the CrossMailboxOperations parameter is True |
| DeviceInformation | string | The user device information. |
| EffectiveOrganization | string | The name of the tenant that the elevation/cmdlet was targeted at |
| ElevationApprovedTime | datetime | The timestamp for when the elevation was approved |
| ElevationApprover | string | The name of a Microsoft manager |
| ElevationDuration | int | The duration for which the elevation was active (in Hours) |
| ElevationRequestId | string | A unique identifier for the elevation request |
| ElevationRole | string | The role the elevation was requested for |
| ElevationTime | datetime | The start time of the elevation |
| Event_Data | string | Optional payload for custom events |
| EventSource | string | Identifies that an event occurred in SharePoint. Possible values are SharePoint or ObjectModel |
| ExtendedProperties | string | The extended properties of the Azure AD event |
| ExternalAccess | string | Specifies whether the cmdlet was run by a user in your organization |
| ExtraProperties | dynamic | A list of extra properties |
| Folder | string | The folder where a group of items is located |
| Folders | string | Information about the source folders involved in an operation |
| GenericInfo | string | Used for comments and other generic information |
| InternalLogonType | int | Reserved for internal use |
| InterSystemsId | string | The GUID that track the actions across components within the Office 365 service |
| IntraSystemId | string | The GUID that's generated by Microsoft Entra ID to track the action |
| IsJoinedFromLobby | bool | Indicates whether the user join from the lobby. |
| IsManagedDevice | bool | Indicates if operation was created by a device managed by the organization |
| Item | string | Represents the item upon which the operation was performed |
| ItemName | string | The string in the Subject field of the email message |
| ItemType | string | The type of object that was accessed or modified. See the ItemType table for details on the types of objects |
| JoinTime | datetime | The time the user joined the meeting. |
| LeaveTime | datetime | The time the user left the meeting. |
| ListItemUniqueId | string | The Guid of uniquely an identifiable item of list. This information is present only if it is applicable. |
| LoginStatus | int | This property is from OrgIdLogon.LoginStatus directly. The mapping of various interesting logon failures could be done by alerting algorithms |
| Logon_Type | string | Indicates the type of user who accessed the mailbox and performed the operation that was logged |
| LogonUserDisplayName | string | The user-friendly name of the user who performed the operation |
| LogonUserSid | string | The SID of the user who performed the operation |
| MachineDomainInfo | string | Information about device sync operations |
| MachineId | string | Information about device sync operations |
| MailboxGuid | string | The Exchange GUID of the mailbox that was accessed |
| MailboxOwnerMasterAccountSid | string | Mailbox owner account's master account SID |
| MailboxOwnerSid | string | The SID of the mailbox owner |
| MailboxOwnerUPN | string | The email address of the person who owns the mailbox that was accessed |
| MeetingDetailId | string | The meeting detail ID. |
| Members | dynamic | A list of users within a Team |
| MessageId | string | An identifier for a chat or channel message |
| ModifiedObjectResolvedName | string | This is the user friendly name of the object that was modified by the cmdlet |
| ModifiedProperties | string | The property is included for admin events, such as adding a user as a member of a site or a site collection admin group |
| Name | string | Only present for settings events. Name of the setting that changed |
| NewValue | string | Only present for settings events. New value of the setting |
| OfficeId | string | Unique identifier of an audit record |
| OfficeObjectId | string | For SharePoint and OneDrive for Business activity |
| OfficeTenantId | string | The office tenant id |
| OfficeWorkload | string | The Office 365 service where the activity occurred |
| OldValue | string | Only present for settings events. Old value of the setting |
| Operation | string | The name of the operation that the user is performing |
| OperationProperties | dynamic | Additional operation properties |
| OperationScope | string | The scope the operation was performed on |
| OrganizationId | string | The GUID for your organization's Office 365 tenant. This value will always be the same for your organization |
| OrganizationName | string | The name of the tenant |
| OriginatingServer | string | The name of the server from which the cmdlet was executed |
| Parameters | string | The name and value for all parameters that were used with the cmdlet that is identified in the Operations property |
| RecordType | string | The type of operation indicated by the record. See the AuditLogRecordType table for details on the types of audit log records |
| ResultReasonType | string | Reason for the result reported in ResultType |
| ResultStatus | string | Indicates whether the action (specified in the Operation property) was successful or not |
| SendAsUserMailboxGuid | string | The Exchange GUID of the mailbox that was accessed to send email as |
| SendAsUserSmtp | string | SMTP address of the user who is being impersonated |
| SendonBehalfOfUserMailboxGuid | string | The Exchange GUID of the mailbox that was accessed to send mail on behalf of |
| SendOnBehalfOfUserSmtp | string | SMTP address of the user on whose behalf the email is sent |
| SensitivityLabelId | string | The current sensitivity label ID of the file. |
| SharingType | string | The type of sharing permissions that were assigned to the user that the resource was shared with. This user is identified by the UserSharedWith parameter |
| Site_ | string | The GUID of the site where the file or folder accessed by the user is located |
| Site_Url | string | The URL of the site where the file or folder accessed by the user is located |
| Source_Name | string | The entity that triggered the audited operation. Possible values are SharePoint or ObjectModel |
| SourceFileExtension | string | The file extension of the file that was accessed by the user |
| SourceFileName | string | The name of the file or folder accessed by the user |
| SourceRecordId | string | Unique identifier of an audit record |
| SourceRelativeUrl | string | The URL of the folder that contains the file accessed by the user |
| SourceSystem | string | The type of agent the event was collected by. For example, `OpsManager` for Windows agent, either direct connect or Operations Manager, `Linux` for all Linux agents, or `Azure` for Azure Diagnostics |
| SRPolicyId | string | Policy ID |
| SRPolicyName | string | Policy name |
| SRRuleMatchDetails | dynamic | Rule details |
| Start_Time | datetime | The date and time at which the cmdlet was executed |
| SupportTicketId | string | The customer support ticket ID for the action in 'act-on-behalf-of' situations |
| TabType | string | The type of tab that generated this event |
| TargetContextId | string | The GUID of the organization that the targeted user belongs to |
| TargetUserId | string | Target user id |
| TargetUserOrGroupName | string | Stores the UPN or name of the target user or group that a resource was shared with |
| TargetUserOrGroupType | string | Identifies whether the target user or group is a Member, Guest, Group, or Partner |
| TeamGuid | string | A unique identifier for the team being audited |
| TeamName | string | The name of the team being audited |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The date and time in Coordinated Universal Time (UTC) when the user performed the activity |
| Type | string | The name of the table |
| UniqueSharingId | string | The unique sharing ID associated with the sharing operation. |
| UserAgent | string | The user agent |
| UserDomain | string | The domain of the user |
| UserId | string | The UPN (User Principal Name) of the user who performed the action (specified in the Operation property) that resulted in the record being logged |
| UserKey | string | An alternative ID for the user identified in the UserId property |
| UserSharedWith | string | The user that a resource was shared with |
| UserType | string | The type of user that performed the operation. See the UserType table for details on the types of users |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [OfficeActivity Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/officeactivity)

## Solutions (27)

This table is used by the following solutions:

- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [Global Secure Access](../solutions/global-secure-access.md)
- [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Microsoft 365](../solutions/microsoft-365.md)
- [Microsoft Business Applications](../solutions/microsoft-business-applications.md)
- [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [Network Threat Protection Essentials](../solutions/network-threat-protection-essentials.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SOX IT Compliance](../solutions/sox-it-compliance.md)
- [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Teams](../solutions/teams.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [ThreatAnalysis&Response](../solutions/threatanalysis&response.md)
- [ThreatConnect](../solutions/threatconnect.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)
- [Zinc Open Source](../solutions/zinc-open-source.md)

## Connectors (1)

This table is ingested by the following connectors:

**Selection Criteria:** `OfficeWorkload in "Exchange,MicrosoftTeams,OneDrive,SharePoint"`

| Connector |
|:----------|
| [Microsoft 365 (formerly, Office 365)](../connectors/office365.md) |

---

## Content Items Using This Table (150)

### Analytic Rules (42)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-6e575295-a7e6-464c-8192-3e1d8fd6a990-c6cdb809.md) |  |
| [User agent search for log4j exploitation attempt](../content/apache-log4j-vulnerability-detection-user-agent-search-for-log4j-exploitation-attempt-29283b22-a1c0-4d16-b0a9-3460b655a46a-d67cde36.md) |  |

**In solution [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md):** `Operation == "New-InboxRule"`<br>`Parameters has "DeleteMessage"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`

| Analytic Rule |
|:-------------|
| [Malicious BEC Inbox Rule](../content/business-email-compromise-financial-fraud-malicious-bec-inbox-rule-8ac77493-3cae-4840-8634-15fb23f8fb68-ae4ecd95.md) |

**In solution [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [GreyNoise TI map IP entity to OfficeActivity](../content/greynoisethreatintelligence-greynoise-ti-map-ip-entity-to-officeactivity-c51628fe-999c-5150-9fd7-660fc4f58ed2-a0b3d699.md) |  |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Lumen TI IPAddress in OfficeActivity](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-officeactivity-0e96c419-68eb-4235-947e-7e86e136cda0-3117094c.md) |  |

**In solution [Microsoft 365](../solutions/microsoft-365.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Accessed files shared by temporary external user](../content/microsoft-365-accessed-files-shared-by-temporary-external-user-bff058b2-500e-4ae5-bb49-a5b1423cbd5b-0f3d0272.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "FileAccessed,FileUploaded"`<br>`Operation in "MemberAdded,MemberRemoved"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` |
| [Exchange AuditLog Disabled](../content/microsoft-365-exchange-auditlog-disabled-194dd92e-d6e7-4249-85a5-273350a7f5ce-9595c198.md) | `OfficeWorkload == "Exchange"`<br>`Operation == "Set-AdminAuditLogConfig"`<br>`UserType in "Admin,DcAdmin"` |
| [Exchange workflow MailItemsAccessed operation anomaly](../content/microsoft-365-exchange-workflow-mailitemsaccessed-operation-anomaly-b4ceb583-4c44-4555-8ecf-39f572e827ba-0035b923.md) | `OfficeWorkload == "Exchange"`<br>`Operation == "MailItemsAccessed"`<br>`ResultStatus == "Succeeded"` |
| [External user added and removed in short timeframe](../content/microsoft-365-external-user-added-and-removed-in-short-timeframe-bff093b2-500e-4ae5-bb49-a5b1423cbd5b-5d676e58.md) | `OfficeWorkload == "MicrosoftTeams"` |
| [Mail redirect via ExO transport rule](../content/microsoft-365-mail-redirect-via-exo-transport-rule-500415fb-bba7-4227-a08a-9857fb61b6a7-63b69125.md) | `OfficeWorkload == "Exchange"` |
| [Malicious Inbox Rule](../content/microsoft-365-malicious-inbox-rule-7b907bf7-77d4-41d0-a208-5643ff75bf9a-809a0fef.md) | `OfficeWorkload == "Exchange"`<br>`Operation == "New-InboxRule"`<br>`Parameters has "DeleteMessage"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`ResultStatus in "Succeeded,True"` |
| [Multiple Teams deleted by a single user](../content/microsoft-365-multiple-teams-deleted-by-a-single-user-173f8699-6af5-484a-8b06-8c47ba89b380-fee08c77.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "TeamDeleted"` |
| [Multiple users email forwarded to same destination](../content/microsoft-365-multiple-users-email-forwarded-to-same-destination-871ba14c-88ef-48aa-ad38-810f26760ca3-2182889a.md) | `OfficeWorkload == "Exchange"`<br>`Operation in "New-InboxRule,Set-InboxRule,Set-Mailbox"`<br>`Parameters has_any "ForwardTo"` |
| [New executable via Office FileUploaded Operation](../content/microsoft-365-new-executable-via-office-fileuploaded-operation-d722831e-88f5-4e25-b106-4ef6e29f8c13-14098899.md) | `Operation contains "download"`<br>`Operation contains "upload"` |
| [Office Policy Tampering](../content/microsoft-365-office-policy-tampering-fbd72eb8-087e-466b-bd54-1ca6ea08c6d3-dcc56d58.md) | `ClientIP has "."`<br>`ClientIP has "["`<br>`RecordType == "ExchangeAdmin"`<br>`UserType in "Admin,DcAdmin"` |
| [Office365 Sharepoint File transfer Folders above threshold](../content/microsoft-365-office365-sharepoint-file-transfer-folders-above-threshold-8a547285-801c-4290-aa2e-5e7e20ca157d-1211cb69.md) | `EventSource == "SharePoint"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Operation has_any "FileDownloaded"` |
| [Office365 Sharepoint File transfer above threshold](../content/microsoft-365-office365-sharepoint-file-transfer-above-threshold-8b4f03e7-3460-4401-824d-e65a8dd464f0-55393788.md) | `EventSource == "SharePoint"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Operation has_any "FileDownloaded"` |
| [Rare and potentially high-risk Office operations](../content/microsoft-365-rare-and-potentially-high-risk-office-operations-957cb240-f45d-4491-9ba5-93430a3c08be-0f639b30.md) | `Operation in "Add-MailboxFolderPermission,Add-MailboxPermission,New-InboxRule,New-ManagementRoleAssignment,Set-InboxRule,Set-Mailbox,Set-TransportRule"` |
| [SharePointFileOperation via devices with previously unseen user agents](../content/microsoft-365-sharepointfileoperation-via-devices-with-previously-unseen-user-agents-5dd76a87-9f87-4576-bab3-268b0e2b338b-ccd6f2dd.md) |  |
| [SharePointFileOperation via previously unseen IPs](../content/microsoft-365-sharepointfileoperation-via-previously-unseen-ips-4b11568b-3f5f-4ba1-80c8-7f1dc8390eb7-e94212cd.md) |  |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Executable uploaded to SharePoint document management site](../content/microsoft-business-applications-dataverse-executable-uploaded-to-sharepoint-document-management-site-ba5e608f-7879-4927-8b0d-a9948b4fe6f3-a46cc5a8.md) | `OfficeWorkload == "SharePoint"`<br>`Operation == "FileUploaded"` |
| [Dataverse - Malware found in SharePoint document management site](../content/microsoft-business-applications-dataverse-malware-found-in-sharepoint-document-management-site-2e3878bb-d519-43aa-9992-ea069df099e4-82c1f402.md) | `OfficeWorkload == "SharePoint"` |
| [Dataverse - Mass download from SharePoint document management](../content/microsoft-business-applications-dataverse-mass-download-from-sharepoint-document-management-95e02f1b-5886-4043-8f0e-a42e6e23330f-26e23cc8.md) | `OfficeWorkload == "SharePoint"`<br>`Operation == "FileDownloaded"` |
| [Dataverse - New user agent type that was not used with Office 365](../content/microsoft-business-applications-dataverse-new-user-agent-type-that-was-not-used-with-office-365-094b3c0a-1f63-42f7-9535-c8c7b7198328-ba0f47d1.md) |  |

**In solution [Network Threat Protection Essentials](../solutions/network-threat-protection-essentials.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [New UserAgent observed in last 24 hours](../content/network-threat-protection-essentials-new-useragent-observed-in-last-24-hours-b725d62c-eb77-42ff-96f6-bdc6745fc6e0-a94f1913.md) |  |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):** `OfficeWorkload == "Exchange"`

| Analytic Rule |
|:-------------|
| [Threat Essentials - Mail redirect via ExO transport rule](../content/securitythreatessentialsolution-threat-essentials-mail-redirect-via-exo-transport-rule-d7c575b2-84f5-48cb-92c5-70d7e8246284-30414fca.md) |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI map Email entity to OfficeActivity](../content/threat-intelligence-ti-map-email-entity-to-officeactivity-4a3f5ed7-8da5-4ce2-af6f-c9ada45060f2-5a438de0.md) |  |
| [TI map IP entity to OfficeActivity](../content/threat-intelligence-ti-map-ip-entity-to-officeactivity-f15370f4-c6fa-42c5-9be4-1d308f40284e-72906e4b.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Email entity to OfficeActivity](../content/threat-intelligence-new-ti-map-email-entity-to-officeactivity-795d43a3-6edc-4c99-971f-00d05841e5ac-60dcc528.md) |  |
| [TI Map IP entity to OfficeActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-officeactivity-f50280e5-5eb1-4e95-99fd-9d584a987bdd-172c25fa.md) |  |

**In solution [ThreatConnect](../solutions/threatconnect.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [ThreatConnect TI Map URL Entity to OfficeActivity Data](../content/threatconnect-threatconnect-ti-map-url-entity-to-officeactivity-data-12c3b31b-66a6-53ff-b6ab-6ae45e56dc92-426bca4a.md) |  |
| [ThreatConnect TI map Email entity to OfficeActivity](../content/threatconnect-threatconnect-ti-map-email-entity-to-officeactivity-4f7ade3e-7121-5274-83ea-d7ed22a01fea-d74546e3.md) |  |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [[Deprecated] - Zinc Actor IOCs domains hashes IPs and useragent - October 2022](../content/zinc-open-source-[deprecated]-zinc-actor-iocs-domains-hashes-ips-and-useragent-october-2022-95543d6d-f00d-4193-a63f-4edeefb7ec36-8da482ab.md) |  |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous login followed by Teams action](../content/standalone-content-anomalous-login-followed-by-teams-action-2b701288-b428-4fb8-805e-e4372c574786-2da015d8.md) | `CommunicationType in "GroupChat,OneonOne"`<br>`Operation in "AppInstalled,BotAddedToTeam,MemberAdded,MemberRemoved,MemberRoleChanged,TeamsAdminAction"` |
| [Detecting Impossible travel with mailbox permission tampering & Privilege Escalation attempt](../content/standalone-content-detecting-impossible-travel-with-mailbox-permission-tampering-&-privilege-escalation--1399664f-9434-497c-9cde-42e4d74ae20e-03f12b2c.md) | `Operation == "Add-MailboxPermission"`<br>`ResultStatus == "True"` |
| [Europium - Hash and IP IOCs - September 2022](../content/standalone-content-europium-hash-and-ip-iocs-september-2022-9d8b5a18-b7db-4c23-84a6-95febaf7e1e4-24b34350.md) |  |
| [High risk Office operation conducted by IP Address that recently attempted to log into a disabled account](../content/standalone-content-high-risk-office-operation-conducted-by-ip-address-that-recently-attempted-to-log-int-9adbd1c3-a4be-44ef-ac2f-503fd25692ee-6176c458.md) | `Operation in "Add-MailboxFolderPermission,Add-MailboxPermission,New-InboxRule,New-ManagementRoleAssignment,Set-InboxRule,Set-Mailbox,Set-TransportRule"` |
| [Malformed user agent](../content/standalone-content-malformed-user-agent-a357535e-f722-4afe-b375-cff362b2b376-cf52b023.md) |  |
| [Mercury - Domain, Hash and IP IOCs - August 2022](../content/standalone-content-mercury-domain,-hash-and-ip-iocs-august-2022-ae10c588-7ff7-486c-9920-ab8b0bdb6ede-8b4a9fab.md) |  |
| [Multiple Password Reset by user](../content/standalone-content-multiple-password-reset-by-user-0b9ae89d-8cad-461c-808f-0494f70ad5c4-910658bf.md) | `OfficeWorkload == "AzureActiveDirectory"` |
| [NRT Malicious Inbox Rule](../content/standalone-content-nrt-malicious-inbox-rule-b79f6190-d104-4691-b7db-823e05980895-a7d65038.md) | `OfficeWorkload == "Exchange"`<br>`Parameters has "DeleteMessage"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"` |
| [NRT Multiple users email forwarded to same destination](../content/standalone-content-nrt-multiple-users-email-forwarded-to-same-destination-3b05727d-a8d1-477d-bbdd-d957da96ac7b-d149a49e.md) | `OfficeWorkload == "Exchange"`<br>`Parameters has_any "ForwardTo"` |

### Defender Custom Detections (27)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-xdr-6e575295-a7e6-464c-8192-3e1d8fd6a990-b5d666e2.md) |  |
| [User agent search for log4j exploitation attempt](../content/apache-log4j-vulnerability-detection-user-agent-search-for-log4j-exploitation-attempt-xdr-29283b22-a1c0-4d16-b0a9-3460b655a46a-a9a3f5ff.md) |  |

**In solution [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md):** `Operation == "New-InboxRule"`<br>`Parameters has "DeleteMessage"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`

| Content Item |
|:-------------|
| [Malicious BEC Inbox Rule](../content/business-email-compromise-financial-fraud-malicious-bec-inbox-rule-xdr-8ac77493-3cae-4840-8634-15fb23f8fb68-542f1ae6.md) |

**In solution [Microsoft 365](../solutions/microsoft-365.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Accessed files shared by temporary external user](../content/microsoft-365-accessed-files-shared-by-temporary-external-user-xdr-bff058b2-500e-4ae5-bb49-a5b1423cbd5b-60a69b87.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "FileAccessed,FileUploaded"`<br>`Operation in "MemberAdded,MemberRemoved"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` |
| [Exchange AuditLog Disabled](../content/microsoft-365-exchange-auditlog-disabled-xdr-194dd92e-d6e7-4249-85a5-273350a7f5ce-5c217363.md) | `OfficeWorkload == "Exchange"`<br>`Operation == "Set-AdminAuditLogConfig"`<br>`UserType in "Admin,DcAdmin"` |
| [Exchange workflow MailItemsAccessed operation anomaly](../content/microsoft-365-exchange-workflow-mailitemsaccessed-operation-anomaly-xdr-b4ceb583-4c44-4555-8ecf-39f572e827ba-ab5a0b90.md) | `OfficeWorkload == "Exchange"`<br>`Operation == "MailItemsAccessed"`<br>`ResultStatus == "Succeeded"` |
| [External user added and removed in short timeframe](../content/microsoft-365-external-user-added-and-removed-in-short-timeframe-xdr-bff093b2-500e-4ae5-bb49-a5b1423cbd5b-00d198af.md) | `OfficeWorkload == "MicrosoftTeams"` |
| [Mail redirect via ExO transport rule](../content/microsoft-365-mail-redirect-via-exo-transport-rule-xdr-500415fb-bba7-4227-a08a-9857fb61b6a7-f09fcdd1.md) | `OfficeWorkload == "Exchange"` |
| [Malicious Inbox Rule](../content/microsoft-365-malicious-inbox-rule-xdr-7b907bf7-77d4-41d0-a208-5643ff75bf9a-0504f4e3.md) | `OfficeWorkload == "Exchange"`<br>`Operation == "New-InboxRule"`<br>`Parameters has "DeleteMessage"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`ResultStatus in "Succeeded,True"` |
| [Multiple Teams deleted by a single user](../content/microsoft-365-multiple-teams-deleted-by-a-single-user-xdr-173f8699-6af5-484a-8b06-8c47ba89b380-09706141.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "TeamDeleted"` |
| [Multiple users email forwarded to same destination](../content/microsoft-365-multiple-users-email-forwarded-to-same-destination-xdr-871ba14c-88ef-48aa-ad38-810f26760ca3-5b006369.md) | `OfficeWorkload == "Exchange"`<br>`Operation in "New-InboxRule,Set-InboxRule,Set-Mailbox"`<br>`Parameters has_any "ForwardTo"` |
| [New executable via Office FileUploaded Operation](../content/microsoft-365-new-executable-via-office-fileuploaded-operation-xdr-d722831e-88f5-4e25-b106-4ef6e29f8c13-9f9855b1.md) | `Operation contains "download"`<br>`Operation contains "upload"` |
| [Office Policy Tampering](../content/microsoft-365-office-policy-tampering-xdr-fbd72eb8-087e-466b-bd54-1ca6ea08c6d3-bdb6a5bb.md) | `ClientIP has "."`<br>`ClientIP has "["`<br>`RecordType == "ExchangeAdmin"`<br>`UserType in "Admin,DcAdmin"` |
| [Office365 Sharepoint File transfer Folders above threshold](../content/microsoft-365-office365-sharepoint-file-transfer-folders-above-threshold-xdr-8a547285-801c-4290-aa2e-5e7e20ca157d-877b37b9.md) | `EventSource == "SharePoint"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Operation has_any "FileDownloaded"` |
| [Office365 Sharepoint File transfer above threshold](../content/microsoft-365-office365-sharepoint-file-transfer-above-threshold-xdr-8b4f03e7-3460-4401-824d-e65a8dd464f0-136b931a.md) | `EventSource == "SharePoint"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Operation has_any "FileDownloaded"` |
| [Rare and potentially high-risk Office operations](../content/microsoft-365-rare-and-potentially-high-risk-office-operations-xdr-957cb240-f45d-4491-9ba5-93430a3c08be-2c2a5ded.md) | `Operation in "Add-MailboxFolderPermission,Add-MailboxPermission,New-InboxRule,New-ManagementRoleAssignment,Set-InboxRule,Set-Mailbox,Set-TransportRule"` |
| [SharePointFileOperation via devices with previously unseen user agents](../content/microsoft-365-sharepointfileoperation-via-devices-with-previously-unseen-user-agents-xdr-5dd76a87-9f87-4576-bab3-268b0e2b338b-16fd927c.md) |  |
| [SharePointFileOperation via previously unseen IPs](../content/microsoft-365-sharepointfileoperation-via-previously-unseen-ips-xdr-4b11568b-3f5f-4ba1-80c8-7f1dc8390eb7-380a86d4.md) |  |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Executable uploaded to SharePoint document management site](../content/microsoft-business-applications-dataverse-executable-uploaded-to-sharepoint-document-management-site-xdr-ba5e608f-7879-4927-8b0d-a9948b4fe6f3-fdeb1c4c.md) | `OfficeWorkload == "SharePoint"`<br>`Operation == "FileUploaded"` |
| [Dataverse - Malware found in SharePoint document management site](../content/microsoft-business-applications-dataverse-malware-found-in-sharepoint-document-management-site-xdr-2e3878bb-d519-43aa-9992-ea069df099e4-4b5c0032.md) |  |
| [Dataverse - Mass download from SharePoint document management](../content/microsoft-business-applications-dataverse-mass-download-from-sharepoint-document-management-xdr-95e02f1b-5886-4043-8f0e-a42e6e23330f-96993c75.md) | `OfficeWorkload == "SharePoint"`<br>`Operation == "FileDownloaded"` |
| [Dataverse - New user agent type that was not used with Office 365](../content/microsoft-business-applications-dataverse-new-user-agent-type-that-was-not-used-with-office-365-xdr-094b3c0a-1f63-42f7-9535-c8c7b7198328-9758614e.md) |  |

**In solution [Network Threat Protection Essentials](../solutions/network-threat-protection-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [New UserAgent observed in last 24 hours](../content/network-threat-protection-essentials-new-useragent-observed-in-last-24-hours-xdr-b725d62c-eb77-42ff-96f6-bdc6745fc6e0-414d0d97.md) |  |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):** `OfficeWorkload == "Exchange"`

| Content Item |
|:-------------|
| [Threat Essentials - Mail redirect via ExO transport rule](../content/securitythreatessentialsolution-threat-essentials-mail-redirect-via-exo-transport-rule-xdr-d7c575b2-84f5-48cb-92c5-70d7e8246284-63c8cec8.md) |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Email entity to OfficeActivity](../content/threat-intelligence-new-ti-map-email-entity-to-officeactivity-xdr-795d43a3-6edc-4c99-971f-00d05841e5ac-0adf4c22.md) |  |
| [TI Map IP entity to OfficeActivity](../content/threat-intelligence-new-ti-map-ip-entity-to-officeactivity-xdr-f50280e5-5eb1-4e95-99fd-9d584a987bdd-10eb7ada.md) |  |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [[Deprecated] - Zinc Actor IOCs domains hashes IPs and useragent - October 2022](../content/zinc-open-source-[deprecated]-zinc-actor-iocs-domains-hashes-ips-and-useragent-october-2022-xdr-95543d6d-f00d-4193-a63f-4edeefb7ec36-12104365.md) |  |

### Hunting Queries (31)

**In solution [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Email Forwarding Configuration with SAP download](../content/business-email-compromise-financial-fraud-email-forwarding-configuration-with-sap-download-0576750e-6b61-4545-845f-f5b8f29a0cc4-0b297ea9.md) |  |
| [Office Mail Rule Creation with suspicious archive mail move activity](../content/business-email-compromise-financial-fraud-office-mail-rule-creation-with-suspicious-archive-mail-move-ac-f50a26d7-ffdb-4471-90b9-3be78c60e4f2-4287ee6e.md) | `OfficeWorkload == "Exchange"` |

**In solution [Microsoft 365](../solutions/microsoft-365.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous access to other users' mailboxes](../content/microsoft-365-anomalous-access-to-other-users'-mailboxes-271e8881-3044-4332-a5f4-42264c2e0315-9868f994.md) | `Operation == "MailItemsAccessed"`<br>`ResultStatus == "Succeeded"` |
| [Bots added to multiple teams](../content/microsoft-365-bots-added-to-multiple-teams-9eb64924-ec8d-44d0-b1f2-10665150fb74-b469374c.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "BotAddedToTeam"` |
| [Exes with double file extension and access summary](../content/microsoft-365-exes-with-double-file-extension-and-access-summary-d12580c2-1474-4125-a8a3-553f50d91215-647a7b68.md) | `OfficeObjectId has ".exe."`<br>`Operation in "FileAccessed,FileDownloaded"`<br>`RecordType == "SharePointFileOperation"` |
| [External user added and removed in a short timeframe](../content/microsoft-365-external-user-added-and-removed-in-a-short-timeframe-119d9e1c-afcc-4d23-b239-cdb4e7bf851c-733c7514.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "MemberAdded,MemberRemoved"` |
| [External user from a new organisation added to Teams](../content/microsoft-365-external-user-from-a-new-organisation-added-to-teams-6fce5baf-bfc2-4c56-a6b7-9c4733fc5a45-c611f8a9.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "MemberAdded"` |
| [Files uploaded to teams and access summary](../content/microsoft-365-files-uploaded-to-teams-and-access-summary-90e198a9-efb6-4719-ad89-81b8e93633a7-969f9eb8.md) | `Operation in "FileAccessed,FileDownloaded,FileUploaded"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` |
| [Mail redirect via ExO transport rule](../content/microsoft-365-mail-redirect-via-exo-transport-rule-9891684a-1e3a-4546-9403-3439513cbc70-09a65cff.md) | `OfficeWorkload == "Exchange"` |
| [Multiple Teams deleted by a single user](../content/microsoft-365-multiple-teams-deleted-by-a-single-user-64990414-b015-4edf-bef0-343b741e68c5-4d5737ab.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "TeamDeleted"` |
| [Multiple users email forwarded to same destination](../content/microsoft-365-multiple-users-email-forwarded-to-same-destination-a1551ae4-f61c-4bca-9c57-4d0d681db2e9-2e204a61.md) | `OfficeWorkload == "Exchange"`<br>`Operation in "New-InboxRule,Set-InboxRule,Set-Mailbox"`<br>`Parameters has_any "ForwardTo"` |
| [New Admin account activity seen which was not seen historically](../content/microsoft-365-new-admin-account-activity-seen-which-was-not-seen-historically-723c5f46-133f-4f1e-ada6-5c138f811d75-81219d98.md) | `RecordType == "ExchangeAdmin"`<br>`UserType in "Admin,DcAdmin"` |
| [New Windows Reserved Filenames staged on Office file services](../content/microsoft-365-new-windows-reserved-filenames-staged-on-office-file-services-641ecd2d-27c9-4f05-8433-8205096b09fc-56b1939d.md) | `UserAgent !has "Mac OS"` |
| [Non-owner mailbox login activity](../content/microsoft-365-non-owner-mailbox-login-activity-0a8f410d-38b5-4d75-90da-32b472b97230-5ba0724d.md) | `Logon_Type != "Owner"`<br>`OfficeWorkload == "Exchange"`<br>`Operation == "MailboxLogin"` |
| [Office Mail Forwarding - Hunting Version](../content/microsoft-365-office-mail-forwarding-hunting-version-d49fc965-aef3-49f6-89ad-10cc4697eb5b-08bdc191.md) | `ClientIP has "."`<br>`ClientIP has "["`<br>`OfficeWorkload == "Exchange"`<br>`Parameters contains "ForwardTo"`<br>`Parameters contains "ForwardingSmtpAddress"`<br>`Parameters contains "RedirectTo"` |
| [PowerShell or non-browser mailbox login activity](../content/microsoft-365-powershell-or-non-browser-mailbox-login-activity-49a4f65a-fe18-408e-afec-042fde93d3ce-d9f865de.md) | `ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`OfficeWorkload == "Exchange"`<br>`Operation == "MailboxLogin"` |
| [Previously unseen bot or application added to Teams](../content/microsoft-365-previously-unseen-bot-or-application-added-to-teams-bf76e508-9282-4cf1-9cc1-5c20c3dea2ee-9699a7e1.md) | `OfficeWorkload == "MicrosoftTeams"` |
| [SharePointFileOperation via clientIP with previously unseen user agents](../content/microsoft-365-sharepointfileoperation-via-clientip-with-previously-unseen-user-agents-e8ae1375-4640-430c-ae8e-2514d09c71eb-01381674.md) | `RecordType == "SharePointFileOperation"` |
| [SharePointFileOperation via devices with previously unseen user agents](../content/microsoft-365-sharepointfileoperation-via-devices-with-previously-unseen-user-agents-f2367171-1514-4c67-88ef-27434b6a1093-8d3d8113.md) | `Operation in "FileDownloaded,FileUploaded"`<br>`RecordType == "SharePointFileOperation"` |
| [SharePointFileOperation via previously unseen IPs](../content/microsoft-365-sharepointfileoperation-via-previously-unseen-ips-e3d24cfd-b2a1-4ba7-8f80-0360892f9d57-bf177f44.md) | `Operation in "FileDownloaded,FileUploaded"`<br>`RecordType == "SharePointFileOperation"` |
| [User added to Teams and immediately uploads file](../content/microsoft-365-user-added-to-teams-and-immediately-uploads-file-3d6d0c04-7337-40cf-ace6-c471d442356d-ae882f16.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "FileUploaded,MemberAdded"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` |
| [User made Owner of multiple teams](../content/microsoft-365-user-made-owner-of-multiple-teams-558f15dd-3171-4b11-bf24-31c0610a20e0-775b29b2.md) | `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "MemberRoleChanged"` |
| [Windows Reserved Filenames staged on Office file services](../content/microsoft-365-windows-reserved-filenames-staged-on-office-file-services-61c28cd7-3139-4731-8ea7-2cbbeabb4684-b20eb95c.md) | `UserAgent !has "Mac OS"` |

**In solution [Network Threat Protection Essentials](../solutions/network-threat-protection-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Exploit and Pentest Framework User Agent](../content/network-threat-protection-essentials-exploit-and-pentest-framework-user-agent-df75ac6c-7b0b-40d2-82e4-191c012f1a07-77056d12.md) |  |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [TI Map File Entity to OfficeActivity Event](../content/threat-intelligence-ti-map-file-entity-to-officeactivity-event-410da56d-4a63-4d22-b68c-9fb1a303be6d-69933815.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [TI Map File Entity to OfficeActivity Event](../content/threat-intelligence-new-ti-map-file-entity-to-officeactivity-event-bbdb951c-9aba-4d66-85df-f564a1f86881-bfe1f81a.md) |  |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Rare domains seen in Cloud Logs](../content/standalone-content-rare-domains-seen-in-cloud-logs-66fb97d1-55c3-4268-ac22-b9742d0fdccc-81d64f4e.md) |  |
| [SharePoint file operation via previously unseen IPs](../content/standalone-content-sharepoint-file-operation-via-previously-unseen-ips-8c4c718b-bc09-4524-ad41-6c76c0d1433b-364e73f3.md) |  |
| [Tracking Password Changes](../content/standalone-content-tracking-password-changes-bac44fe4-c0bc-4e90-aa48-2e346fda803f-28bae834.md) |  |
| [Tracking Privileged Account Rare Activity](../content/standalone-content-tracking-privileged-account-rare-activity-431cccd3-2dff-46ee-b34b-61933e45f556-2c02c0bd.md) |  |

**GitHub Only:** `Parameters contains "ForwardTo"`<br>`Parameters contains "ForwardingSmtpAddress"`<br>`Parameters contains "RedirectTo"`

| Hunting Query |
|:-------------|
| [New Location Sign in with Mail forwarding activity](../content/github-only-new-location-sign-in-with-mail-forwarding-activity-a689a21c-9369-47e6-b5fa-e1f65045c1cf-7ac74009.md) |

### Workbooks (35)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Log4jPostCompromiseHunting](../content/apache-log4j-vulnerability-detection-log4jpostcompromisehunting-8811d292.md) |  |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |  |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `RecordType == "MicrosoftTeams"`

| Workbook |
|:-------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`ExternalAccess == "True"`<br>`Logon_Type != "Owner"`<br>`OfficeObjectId has ".exe."`<br>`OfficeWorkload == "Exchange"`<br>`OfficeWorkload in "AzureActiveDirectory,MicrosoftTeams"`<br>`OfficeWorkload has_any "Exchange,OneDrive"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Parameters contains "ForwardTo"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`RecordType in "ExchangeAdmin,SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"`

| Workbook |
|:-------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`ExternalAccess == "True"`<br>`Logon_Type != "Owner"`<br>`OfficeObjectId has ".exe."`<br>`OfficeWorkload == "Exchange"`<br>`OfficeWorkload in "AzureActiveDirectory,MicrosoftTeams"`<br>`OfficeWorkload has_any "Exchange,OneDrive"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Parameters contains "ForwardTo"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`RecordType in "ExchangeAdmin,SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"`

| Workbook |
|:-------------|
| [GDPRComplianceAndDataSecurity](../content/gdpr-compliance-&-data-security-gdprcomplianceanddatasecurity-a0958a9a.md) |

**In solution [Global Secure Access](../solutions/global-secure-access.md):** `OfficeWorkload in "Exchange,OneDrive,SPO/OneDrive,SharePoint,Teams"`

| Workbook |
|:-------------|
| [GSAM365EnrichedEvents](../content/global-secure-access-gsam365enrichedevents-b8162378.md) |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Lumen-Threat-Feed-Overview](../content/lumen-defender-threat-feed-lumen-threat-feed-overview-139c887c.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `OfficeWorkload == "Exchange"`<br>`RecordType == "ExchangeAdmin"`

| Workbook |
|:-------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |

**In solution [Microsoft 365](../solutions/microsoft-365.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ExchangeOnline](../content/microsoft-365-exchangeonline-c35f597f.md) | `ExternalAccess == "True"`<br>`OfficeWorkload == "Exchange"`<br>`Operation in "Add-MailboxPermission,MailboxLogin,Remove-MailboxPermission,Set-Mailbox,UpdateFolderPermissions"`<br>`Operation contains "HardDelete"`<br>`UserType == "Admin"` |
| [Office365](../content/microsoft-365-office365-0c09583c.md) | `ExternalAccess == "True"`<br>`OfficeWorkload in "Exchange,OneDrive,SharePoint"`<br>`Operation in "FileDownloaded,FileUploaded,MailboxLogin"`<br>`Operation contains "File"`<br>`Operation contains "Folder"`<br>`Operation contains "add"`<br>`Operation contains "create"`<br>`Operation contains "delete"`<br>`Operation contains "group"`<br>`Operation contains "update"`<br>`Operation contains "user"`<br>`UserType == "Admin"` |
| [SharePointAndOneDrive](../content/microsoft-365-sharepointandonedrive-f8028d14.md) | `OfficeWorkload in "OneDrive,SharePoint"` |

**In solution [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md):** `RecordType == "ExchangeAdmin"`

| Workbook |
|:-------------|
| [Microsoft Exchange Admin Activity - Online](../content/microsoft-exchange-security-exchange-online-microsoft-exchange-admin-activity-online-c51be957.md) |
| [Microsoft Exchange Search AdminAuditLog - Online](../content/microsoft-exchange-security-exchange-online-microsoft-exchange-search-adminauditlog-online-11d0bde2.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `ClientIP has "-"`<br>`ClientIP has "."`<br>`ClientIP has ":"`<br>`ClientIP has "["`<br>`ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`Logon_Type != "Owner"`<br>`OfficeObjectId has ".exe."`<br>`OfficeWorkload == "Exchange"`<br>`OfficeWorkload in "AzureActiveDirectory,MicrosoftTeams"`<br>`OfficeWorkload has_any "Exchange,OneDrive"`<br>`Operation in "MailboxLogin,MemberAdded"`<br>`Operation in "BotAddedToTeam,FileAccessed,FileDownloaded,FileUploaded,MemberRoleChanged,New-InboxRule,Set-AdminAuditLogConfig,TeamDeleted"`<br>`Operation contains "file"`<br>`Parameters contains "ForwardTo"`<br>`Parameters contains "ForwardingSmtpAddress"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`RecordType in "ExchangeAdmin,SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"`

| Workbook |
|:-------------|
| [InsiderRiskManagement](../content/microsoftpurviewinsiderriskmanagement-insiderriskmanagement-37830b82.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |  |

**In solution [SOC Handbook](../solutions/soc-handbook.md):** `Operation in "New-InboxRule,Set-Mailbox"`

| Workbook |
|:-------------|
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `Operation in "AddFolderPermissions,AddedToGroup,GroupAdded,MemberAdded,MemberRemoved,MemberRoleChanged,ModifyFolderPermissions,PermissionLevelAdded,Remove-ConditionalAccessPolicy,Set-ConditionalAccessPolicy,SharingSet"`

| Workbook |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-6426e0a3.md) |

**In solution [Teams](../solutions/teams.md):** `CommunicationType == "Team"`<br>`OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "AppInstalled,BotAddedToTeam,FileUploaded,MemberAdded,MemberRemoved,MemberRoleChanged,TeamDeleted,TeamsAdminAction"`<br>`Operation contains "Added"`<br>`Operation contains "Created"`<br>`Operation contains "Deleted"`<br>`Operation contains "Removed"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"`

| Workbook |
|:-------------|
| [MicrosoftTeams](../content/teams-microsoftteams-d6922450.md) |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DynamicThreatModeling&Response](../content/threatanalysis&response-dynamicthreatmodeling&response-54123c47.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `RecordType == "MicrosoftTeams"`

| Workbook |
|:-------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AIGovernance](../content/github-only-aigovernance-b2429b32.md) | `OfficeWorkload == ",
                    OfficeWorkload,"` |
| [AdvancedWorkbookConcepts](../content/github-only-advancedworkbookconcepts-3495e806.md) |  |
| [DataCollectionHealthMonitoring](../content/github-only-datacollectionhealthmonitoring-360bf8be.md) |  |
| [Data_Latency_Workbook](../content/github-only-data-latency-workbook-6c04e6e6.md) |  |
| [DoDZeroTrustWorkbook](../content/github-only-dodzerotrustworkbook-844294c8.md) |  |
| [ExchangeOnline](../content/github-only-exchangeonline-663577e1.md) | `ExternalAccess == "True"`<br>`OfficeWorkload == "Exchange"`<br>`Operation in "Add-MailboxPermission,MailboxLogin,Remove-MailboxPermission,Set-Mailbox,UpdateFolderPermissions"`<br>`Operation contains "HardDelete"`<br>`UserType == "Admin"` |
| [InvestigationInsights](../content/github-only-investigationinsights-8694eaf8.md) | `Operation in "New-InboxRule,Set-Mailbox"` |
| [Log4jPostCompromiseHunting](../content/github-only-log4jpostcompromisehunting-7193cd47.md) |  |
| [MicrosoftSecurityLicenseUtilization](../content/github-only-microsoftsecuritylicenseutilization-8b43f00a.md) |  |
| [MicrosoftSentinelDeploymentandMigrationTracker](../content/github-only-microsoftsentineldeploymentandmigrationtracker-1aa72202.md) |  |
| [MicrosoftTeams](../content/github-only-microsoftteams-429824b1.md) | `CommunicationType == "Team"`<br>`OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "AppInstalled,BotAddedToTeam,FileUploaded,MemberAdded,MemberRemoved,MemberRoleChanged,TeamDeleted,TeamsAdminAction"`<br>`Operation contains "Added"`<br>`Operation contains "Created"`<br>`Operation contains "Deleted"`<br>`Operation contains "Removed"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` |
| [Office365](../content/github-only-office365-fa05d9ea.md) | `ExternalAccess == "True"`<br>`OfficeWorkload in "Exchange,OneDrive,SharePoint"`<br>`Operation in "FileDownloaded,FileUploaded,MailboxLogin"`<br>`Operation contains "File"`<br>`Operation contains "Folder"`<br>`Operation contains "add"`<br>`Operation contains "create"`<br>`Operation contains "delete"`<br>`Operation contains "group"`<br>`Operation contains "update"`<br>`Operation contains "user"`<br>`UserType == "Admin"` |
| [SharePointAndOneDrive](../content/github-only-sharepointandonedrive-a82e2f82.md) | `OfficeWorkload in "OneDrive,SharePoint"` |
| [SolarWindsPostCompromiseHunting](../content/github-only-solarwindspostcompromisehunting-09062974.md) | `OfficeWorkload == "Exchange"`<br>`Operation == "MailItemsAccessed"`<br>`ResultStatus == "Succeeded"` |
| [ZeroTrustStrategyWorkbook](../content/github-only-zerotruststrategyworkbook-cd80dc2b.md) |  |

### Defender Workbooks (15)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |  |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `RecordType == "MicrosoftTeams"`

| Content Item |
|:-------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`ExternalAccess == "True"`<br>`Logon_Type != "Owner"`<br>`OfficeObjectId has ".exe."`<br>`OfficeWorkload == "Exchange"`<br>`OfficeWorkload in "AzureActiveDirectory,MicrosoftTeams"`<br>`OfficeWorkload has_any "Exchange,OneDrive"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Parameters contains "ForwardTo"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`RecordType in "ExchangeAdmin,SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"`

| Content Item |
|:-------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`ExternalAccess == "True"`<br>`Logon_Type != "Owner"`<br>`OfficeObjectId has ".exe."`<br>`OfficeWorkload == "Exchange"`<br>`OfficeWorkload in "AzureActiveDirectory,MicrosoftTeams"`<br>`OfficeWorkload has_any "Exchange,OneDrive"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Parameters contains "ForwardTo"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`RecordType in "ExchangeAdmin,SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"`

| Content Item |
|:-------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |

**In solution [Global Secure Access](../solutions/global-secure-access.md):** `OfficeWorkload in "Exchange,OneDrive,SPO/OneDrive,SharePoint,Teams"`

| Content Item |
|:-------------|
| [Enriched Microsoft 365 logs Workbook](../content/global-secure-access-enriched-microsoft-365-logs-workbook-9644d19f-1564-5c13-aa58-e18154a34367-d4d4eb8e.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `OfficeWorkload == "Exchange"`<br>`RecordType == "ExchangeAdmin"`

| Content Item |
|:-------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |

**In solution [Microsoft 365](../solutions/microsoft-365.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Exchange Online](../content/microsoft-365-exchange-online-3fc2088e-d456-51f5-a736-1eec5e9d9ec0-740677c8.md) | `ExternalAccess == "True"`<br>`OfficeWorkload == "Exchange"`<br>`Operation in "Add-MailboxPermission,MailboxLogin,Remove-MailboxPermission,Set-Mailbox,UpdateFolderPermissions"`<br>`Operation contains "HardDelete"`<br>`UserType == "Admin"` |
| [Office 365](../content/microsoft-365-office-365-12cdd514-b80a-5b86-84be-96d1770503e4-134cb1d2.md) | `ExternalAccess == "True"`<br>`OfficeWorkload in "Exchange,OneDrive,SharePoint"`<br>`Operation in "FileDownloaded,FileUploaded,MailboxLogin"`<br>`Operation contains "File"`<br>`Operation contains "Folder"`<br>`Operation contains "add"`<br>`Operation contains "create"`<br>`Operation contains "delete"`<br>`Operation contains "group"`<br>`Operation contains "update"`<br>`Operation contains "user"`<br>`UserType == "Admin"` |
| [SharePoint & OneDrive](../content/microsoft-365-sharepoint-&-onedrive-db284054-834a-5f59-bebf-e4e0cde1758d-c38c1d9b.md) | `OfficeWorkload in "OneDrive,SharePoint"` |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `ClientIP has "-"`<br>`ClientIP has "."`<br>`ClientIP has ":"`<br>`ClientIP has "["`<br>`ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`Logon_Type != "Owner"`<br>`OfficeObjectId has ".exe."`<br>`OfficeWorkload == "Exchange"`<br>`OfficeWorkload in "AzureActiveDirectory,MicrosoftTeams"`<br>`OfficeWorkload has_any "Exchange,OneDrive"`<br>`Operation in "MailboxLogin,MemberAdded"`<br>`Operation in "BotAddedToTeam,FileAccessed,FileDownloaded,FileUploaded,MemberRoleChanged,New-InboxRule,Set-AdminAuditLogConfig,TeamDeleted"`<br>`Operation contains "file"`<br>`Parameters contains "ForwardTo"`<br>`Parameters contains "ForwardingSmtpAddress"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`RecordType in "ExchangeAdmin,SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"`

| Content Item |
|:-------------|
| [Insider Risk Management](../content/microsoftpurviewinsiderriskmanagement-insider-risk-management-a64cd54c-4dbc-5796-854d-1516c9fe1892-0584c18a.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |  |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `Operation in "AddFolderPermissions,AddedToGroup,GroupAdded,MemberAdded,MemberRemoved,MemberRoleChanged,ModifyFolderPermissions,PermissionLevelAdded,Remove-ConditionalAccessPolicy,Set-ConditionalAccessPolicy,SharingSet"`

| Content Item |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-92992aac-b0c0-5748-9d46-9439c3d9a2b7-2062b30a.md) |

**In solution [Teams](../solutions/teams.md):** `CommunicationType == "Team"`<br>`OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "AppInstalled,BotAddedToTeam,FileUploaded,MemberAdded,MemberRemoved,MemberRoleChanged,TeamDeleted,TeamsAdminAction"`<br>`Operation contains "Added"`<br>`Operation contains "Created"`<br>`Operation contains "Deleted"`<br>`Operation contains "Removed"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"`

| Content Item |
|:-------------|
| [Microsoft Teams](../content/teams-microsoft-teams-847ddd82-4cda-55f4-949f-7b7dd3069496-774e116a.md) |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dynamic Threat Modeling Response](../content/threatanalysis&response-dynamic-threat-modeling-response-10651302-bb47-53a9-a6d8-ad6134d83582-5ac6388b.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `RecordType == "MicrosoftTeams"`

| Content Item |
|:-------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |

## Parsers Using This Table (2)

### ASIM Parsers (1) — Selection Criteria: `RecordType == "ExchangeAdmin"`

| Parser | Schema | Product |
|:-------|:-------|:--------|
| [ASimAuditEventMicrosoftExchangeAdmin365](../asim/asimauditeventmicrosoftexchangeadmin365.md) | AuditEvent | Microsoft SharePoint |

### Other Parsers (1) — Selection Criteria: `RecordType == "ExchangeAdmin"`

| Parser | Solution |
|:-------|:---------|
| [MESOfficeActivityLogs](../parsers/mesofficeactivitylogs.md) | [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) |

## Selection Criteria Summary (50 criteria, 94 total references)

References by type: 1 connectors, 91 content items, 1 ASIM parsers, 1 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `OfficeWorkload == "Exchange"` | - | 6 | - | - | **6** |
| `EventSource == "SharePoint"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Operation has_any "FileDownloaded"` | - | 4 | - | - | **4** |
| `RecordType == "MicrosoftTeams"` | - | 4 | - | - | **4** |
| `ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`ExternalAccess == "True"`<br>`Logon_Type != "Owner"`<br>`OfficeObjectId has ".exe."`<br>`OfficeWorkload == "Exchange"`<br>`OfficeWorkload in "AzureActiveDirectory,MicrosoftTeams"`<br>`OfficeWorkload has_any "Exchange,OneDrive"`<br>`OfficeWorkload has_any "OneDrive,SharePoint"`<br>`Parameters contains "ForwardTo"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`RecordType in "ExchangeAdmin,SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` | - | 4 | - | - | **4** |
| `RecordType == "ExchangeAdmin"` | - | 2 | 1 | 1 | **4** |
| `OfficeWorkload == "MicrosoftTeams"` | - | 3 | - | - | **3** |
| `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "TeamDeleted"` | - | 3 | - | - | **3** |
| `OfficeWorkload == "Exchange"`<br>`Operation in "New-InboxRule,Set-InboxRule,Set-Mailbox"`<br>`Parameters has_any "ForwardTo"` | - | 3 | - | - | **3** |
| `Operation in "Add-MailboxFolderPermission,Add-MailboxPermission,New-InboxRule,New-ManagementRoleAssignment,Set-InboxRule,Set-Mailbox,Set-TransportRule"` | - | 3 | - | - | **3** |
| `Operation == "New-InboxRule"`<br>`Parameters has "DeleteMessage"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"` | - | 2 | - | - | **2** |
| `OfficeWorkload == "Exchange"`<br>`Operation == "Set-AdminAuditLogConfig"`<br>`UserType in "Admin,DcAdmin"` | - | 2 | - | - | **2** |
| `OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "FileAccessed,FileUploaded"`<br>`Operation in "MemberAdded,MemberRemoved"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` | - | 2 | - | - | **2** |
| `OfficeWorkload == "Exchange"`<br>`Operation == "MailItemsAccessed"`<br>`ResultStatus == "Succeeded"` | - | 2 | - | - | **2** |
| `OfficeWorkload == "Exchange"`<br>`Operation == "New-InboxRule"`<br>`Parameters has "DeleteMessage"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`ResultStatus in "Succeeded,True"` | - | 2 | - | - | **2** |
| `ClientIP has "."`<br>`ClientIP has "["`<br>`RecordType == "ExchangeAdmin"`<br>`UserType in "Admin,DcAdmin"` | - | 2 | - | - | **2** |
| `Operation contains "download"`<br>`Operation contains "upload"` | - | 2 | - | - | **2** |
| `OfficeWorkload == "SharePoint"`<br>`Operation == "FileUploaded"` | - | 2 | - | - | **2** |
| `OfficeWorkload == "SharePoint"`<br>`Operation == "FileDownloaded"` | - | 2 | - | - | **2** |
| `Operation in "FileDownloaded,FileUploaded"`<br>`RecordType == "SharePointFileOperation"` | - | 2 | - | - | **2** |
| `UserAgent !has "Mac OS"` | - | 2 | - | - | **2** |
| `OfficeWorkload in "Exchange,OneDrive,SPO/OneDrive,SharePoint,Teams"` | - | 2 | - | - | **2** |
| `OfficeWorkload == "Exchange"`<br>`RecordType == "ExchangeAdmin"` | - | 2 | - | - | **2** |
| `ExternalAccess == "True"`<br>`OfficeWorkload == "Exchange"`<br>`Operation in "Add-MailboxPermission,MailboxLogin,Remove-MailboxPermission,Set-Mailbox,UpdateFolderPermissions"`<br>`Operation contains "HardDelete"`<br>`UserType == "Admin"` | - | 2 | - | - | **2** |
| `ExternalAccess == "True"`<br>`OfficeWorkload in "Exchange,OneDrive,SharePoint"`<br>`Operation in "FileDownloaded,FileUploaded,MailboxLogin"`<br>`Operation contains "File"`<br>`Operation contains "Folder"`<br>`Operation contains "add"`<br>`Operation contains "create"`<br>`Operation contains "delete"`<br>`Operation contains "group"`<br>`Operation contains "update"`<br>`Operation contains "user"`<br>`UserType == "Admin"` | - | 2 | - | - | **2** |
| `OfficeWorkload in "OneDrive,SharePoint"` | - | 2 | - | - | **2** |
| `ClientIP has "-"`<br>`ClientIP has "."`<br>`ClientIP has ":"`<br>`ClientIP has "["`<br>`ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`Logon_Type != "Owner"`<br>`OfficeObjectId has ".exe."`<br>`OfficeWorkload == "Exchange"`<br>`OfficeWorkload in "AzureActiveDirectory,MicrosoftTeams"`<br>`OfficeWorkload has_any "Exchange,OneDrive"`<br>`Operation in "MailboxLogin,MemberAdded"`<br>`Operation in "BotAddedToTeam,FileAccessed,FileDownloaded,FileUploaded,MemberRoleChanged,New-InboxRule,Set-AdminAuditLogConfig,TeamDeleted"`<br>`Operation contains "file"`<br>`Parameters contains "ForwardTo"`<br>`Parameters contains "ForwardingSmtpAddress"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"`<br>`RecordType in "ExchangeAdmin,SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` | - | 2 | - | - | **2** |
| `Operation in "AddFolderPermissions,AddedToGroup,GroupAdded,MemberAdded,MemberRemoved,MemberRoleChanged,ModifyFolderPermissions,PermissionLevelAdded,Remove-ConditionalAccessPolicy,Set-ConditionalAccessPolicy,SharingSet"` | - | 2 | - | - | **2** |
| `CommunicationType == "Team"`<br>`OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "AppInstalled,BotAddedToTeam,FileUploaded,MemberAdded,MemberRemoved,MemberRoleChanged,TeamDeleted,TeamsAdminAction"`<br>`Operation contains "Added"`<br>`Operation contains "Created"`<br>`Operation contains "Deleted"`<br>`Operation contains "Removed"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` | - | 2 | - | - | **2** |
| `OfficeWorkload in "Exchange,MicrosoftTeams,OneDrive,SharePoint"` | 1 | - | - | - | **1** |
| `OfficeWorkload == "SharePoint"` | - | 1 | - | - | **1** |
| `CommunicationType in "GroupChat,OneonOne"`<br>`Operation in "AppInstalled,BotAddedToTeam,MemberAdded,MemberRemoved,MemberRoleChanged,TeamsAdminAction"` | - | 1 | - | - | **1** |
| `Operation == "Add-MailboxPermission"`<br>`ResultStatus == "True"` | - | 1 | - | - | **1** |
| `OfficeWorkload == "AzureActiveDirectory"` | - | 1 | - | - | **1** |
| `OfficeWorkload == "Exchange"`<br>`Parameters has "DeleteMessage"`<br>`Parameters has "Deleted Items"`<br>`Parameters has "Junk Email"` | - | 1 | - | - | **1** |
| `OfficeWorkload == "Exchange"`<br>`Parameters has_any "ForwardTo"` | - | 1 | - | - | **1** |
| `Operation == "MailItemsAccessed"`<br>`ResultStatus == "Succeeded"` | - | 1 | - | - | **1** |
| `OfficeObjectId has ".exe."`<br>`Operation in "FileAccessed,FileDownloaded"`<br>`RecordType == "SharePointFileOperation"` | - | 1 | - | - | **1** |
| `OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "MemberAdded,MemberRemoved"` | - | 1 | - | - | **1** |
| `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "MemberAdded"` | - | 1 | - | - | **1** |
| `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "BotAddedToTeam"` | - | 1 | - | - | **1** |
| `OfficeWorkload == "MicrosoftTeams"`<br>`Operation == "MemberRoleChanged"` | - | 1 | - | - | **1** |
| `RecordType == "ExchangeAdmin"`<br>`UserType in "Admin,DcAdmin"` | - | 1 | - | - | **1** |
| `Logon_Type != "Owner"`<br>`OfficeWorkload == "Exchange"`<br>`Operation == "MailboxLogin"` | - | 1 | - | - | **1** |
| `ClientIP has "."`<br>`ClientIP has "["`<br>`OfficeWorkload == "Exchange"`<br>`Parameters contains "ForwardTo"`<br>`Parameters contains "ForwardingSmtpAddress"`<br>`Parameters contains "RedirectTo"` | - | 1 | - | - | **1** |
| `ClientInfoString == "Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client"`<br>`OfficeWorkload == "Exchange"`<br>`Operation == "MailboxLogin"` | - | 1 | - | - | **1** |
| `RecordType == "SharePointFileOperation"` | - | 1 | - | - | **1** |
| `Operation in "FileAccessed,FileDownloaded,FileUploaded"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` | - | 1 | - | - | **1** |
| `OfficeWorkload == "MicrosoftTeams"`<br>`Operation in "FileUploaded,MemberAdded"`<br>`RecordType == "SharePointFileOperation"`<br>`SourceRelativeUrl has "Microsoft Teams Chat Files"` | - | 1 | - | - | **1** |
| `Parameters contains "ForwardTo"`<br>`Parameters contains "ForwardingSmtpAddress"`<br>`Parameters contains "RedirectTo"` | - | 1 | - | - | **1** |
| `Operation in "New-InboxRule,Set-Mailbox"` | - | 1 | - | - | **1** |
| **Total** | **1** | **91** | **1** | **1** | **94** |

### ClientIP

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has .` | - | 5 | - | - | **5** |
| `has [` | - | 5 | - | - | **5** |
| `has -` | - | 2 | - | - | **2** |
| `has :` | - | 2 | - | - | **2** |

### ClientInfoString

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Client=Microsoft.Exchange.Powershell; Microsoft WinRM Client` | - | 7 | - | - | **7** |

### CommunicationType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Team` | - | 2 | - | - | **2** |
| `GroupChat` | - | 1 | - | - | **1** |
| `OneonOne` | - | 1 | - | - | **1** |

### EventSource

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `SharePoint` | - | 4 | - | - | **4** |

### ExternalAccess

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `True` | - | 8 | - | - | **8** |

### Logon_Type

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= Owner` | - | 7 | - | - | **7** |

### OfficeObjectId

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has .exe.` | - | 7 | - | - | **7** |

### OfficeWorkload

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Exchange` | 1 | 34 | - | - | **35** |
| `MicrosoftTeams` | 1 | 21 | - | - | **22** |
| `has_any OneDrive` | - | 14 | - | - | **14** |
| `SharePoint` | 1 | 11 | - | - | **12** |
| `has_any SharePoint` | - | 8 | - | - | **8** |
| `OneDrive` | 1 | 6 | - | - | **7** |
| `AzureActiveDirectory` | - | 7 | - | - | **7** |
| `has_any Exchange` | - | 6 | - | - | **6** |
| `SPO/OneDrive` | - | 2 | - | - | **2** |
| `Teams` | - | 2 | - | - | **2** |

### Operation

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `FileUploaded` | - | 14 | - | - | **14** |
| `New-InboxRule` | - | 13 | - | - | **13** |
| `MemberAdded` | - | 12 | - | - | **12** |
| `FileDownloaded` | - | 10 | - | - | **10** |
| `Set-Mailbox` | - | 9 | - | - | **9** |
| `MemberRemoved` | - | 8 | - | - | **8** |
| `MemberRoleChanged` | - | 8 | - | - | **8** |
| `MailboxLogin` | - | 8 | - | - | **8** |
| `TeamDeleted` | - | 7 | - | - | **7** |
| `FileAccessed` | - | 6 | - | - | **6** |
| `Set-InboxRule` | - | 6 | - | - | **6** |
| `Add-MailboxPermission` | - | 6 | - | - | **6** |
| `BotAddedToTeam` | - | 6 | - | - | **6** |
| `Set-AdminAuditLogConfig` | - | 4 | - | - | **4** |
| `has_any FileDownloaded` | - | 4 | - | - | **4** |
| `MailItemsAccessed` | - | 3 | - | - | **3** |
| `Add-MailboxFolderPermission` | - | 3 | - | - | **3** |
| `New-ManagementRoleAssignment` | - | 3 | - | - | **3** |
| `Set-TransportRule` | - | 3 | - | - | **3** |
| `AppInstalled` | - | 3 | - | - | **3** |
| `TeamsAdminAction` | - | 3 | - | - | **3** |
| `contains download` | - | 2 | - | - | **2** |
| `contains upload` | - | 2 | - | - | **2** |
| `Remove-MailboxPermission` | - | 2 | - | - | **2** |
| `UpdateFolderPermissions` | - | 2 | - | - | **2** |
| `contains HardDelete` | - | 2 | - | - | **2** |
| `contains File` | - | 2 | - | - | **2** |
| `contains Folder` | - | 2 | - | - | **2** |
| `contains add` | - | 2 | - | - | **2** |
| `contains create` | - | 2 | - | - | **2** |
| `contains delete` | - | 2 | - | - | **2** |
| `contains group` | - | 2 | - | - | **2** |
| `contains update` | - | 2 | - | - | **2** |
| `contains user` | - | 2 | - | - | **2** |
| `contains file` | - | 2 | - | - | **2** |
| `AddFolderPermissions` | - | 2 | - | - | **2** |
| `AddedToGroup` | - | 2 | - | - | **2** |
| `GroupAdded` | - | 2 | - | - | **2** |
| `ModifyFolderPermissions` | - | 2 | - | - | **2** |
| `PermissionLevelAdded` | - | 2 | - | - | **2** |
| `Remove-ConditionalAccessPolicy` | - | 2 | - | - | **2** |
| `Set-ConditionalAccessPolicy` | - | 2 | - | - | **2** |
| `SharingSet` | - | 2 | - | - | **2** |
| `contains Added` | - | 2 | - | - | **2** |
| `contains Created` | - | 2 | - | - | **2** |
| `contains Deleted` | - | 2 | - | - | **2** |
| `contains Removed` | - | 2 | - | - | **2** |

### Parameters

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has Deleted Items` | - | 11 | - | - | **11** |
| `has Junk Email` | - | 11 | - | - | **11** |
| `contains ForwardTo` | - | 8 | - | - | **8** |
| `has DeleteMessage` | - | 5 | - | - | **5** |
| `has_any ForwardTo` | - | 4 | - | - | **4** |
| `contains ForwardingSmtpAddress` | - | 4 | - | - | **4** |
| `contains RedirectTo` | - | 2 | - | - | **2** |

### RecordType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `SharePointFileOperation` | - | 16 | - | - | **16** |
| `ExchangeAdmin` | - | 13 | 1 | 1 | **15** |
| `MicrosoftTeams` | - | 4 | - | - | **4** |

### ResultStatus

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Succeeded` | - | 5 | - | - | **5** |
| `True` | - | 3 | - | - | **3** |

### SourceRelativeUrl

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has Microsoft Teams Chat Files` | - | 12 | - | - | **12** |

### UserAgent

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!has Mac OS` | - | 2 | - | - | **2** |

### UserType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Admin` | - | 9 | - | - | **9** |
| `DcAdmin` | - | 5 | - | - | **5** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

