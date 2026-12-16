# CloudAppEvents

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Events involving accounts and objects in Office 365 and other cloud apps and services

| Attribute | Value |
|:----------|:------|
| **Category** | Security, XDR |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/cloudappevents) |
| **Defender XDR Advanced Hunting Schema** | [View Documentation](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-cloudappevents-table) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (41 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/cloudappevents)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AccountDisplayName | string | Name displayed in the address book entry for the account user. This is usually a combination of the given name, middle initial, and surname of the user. |
| AccountId | string | An identifier for the account as found by Microsoft Cloud App Security. Could be Azure Active Directory ID, user principal name, or other identifiers |
| AccountObjectId | string | Unique identifier for the account in Azure AD |
| AccountType | string | Type of user account, indicating its general role and access levels, such as Regular, System, Admin, Application |
| ActionType | string | Type of activity that triggered the event |
| ActivityObjects | dynamic | List of objects, such as files or folders, that were involved in the recorded activity |
| ActivityType | string | Type of activity that triggered the event |
| AdditionalFields | dynamic | Additional information about the entity or event |
| AppInstanceId | int | Unique identifier for the instance of an application |
| Application | string | Application that performed the recorded action |
| ApplicationId | int | Unique identifier for the application |
| AuditSource | string | Cloud enviorment source of the cloud audit event. Cloud be Azure, AWS, GCP, AliCloud or other |
| City | string | City where the client IP address is geolocated |
| CountryCode | string | Two-letter code indicating the country where the client IP address is geolocated |
| DeviceType | string | Type of device based on purpose and functionality, such as network device, workstation, server, mobile, gaming console, or printer |
| IPAddress | string | IP address assigned to the device during communication |
| IPCategory | string | Additional information about the IP address |
| IPTags | dynamic | Customer-defined information applied to specific IP addresses and IP address ranges |
| IsAdminOperation | bool | Indicates whether the activity was performed by an administrator |
| IsAnonymousProxy | bool | Indicates whether the IP address belongs to a known anonymous proxy |
| IsExternalUser | bool | Indicates whether a user inside the network doesn't belong to the organization's domain |
| IsImpersonated | bool | Indicates whether the activity was performed by one user for another (impersonated) user |
| ISP | string | Internet service provider associated with the IP address |
| LastSeenForUser | dynamic | Number of days since each statistical feature for the user was last seen |
| OAuthAppId | string | A unique identifier that's assigned to an application when it's registered to Entra with OAuth 2.0. |
| ObjectId | string | Unique identifier of the object that the recorded action was applied to |
| ObjectName | string | Name of the object that the recorded action was applied to |
| ObjectType | string | The type of object, such as a file or a folder, that the recorded action was applied to |
| OSPlatform | string | Platform of the operating system running on the device. This indicates specific operating systems, including variations within the same family, such as Windows 10 and Windows 7 |
| RawEventData | dynamic | Raw event information from the source application or service in JSON format |
| ReportId | string | Unique identifier for the event |
| SessionData | dynamic | Session identifiers (if provided by the audit source) |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Date and time (UTC) when the record was generated |
| Type | string | The name of the table |
| UncommonForUser | dynamic | List of features observed to be statistically uncommon for the user that performed the activity |
| UserAgent | string | User agent information from the web browser or other client application |
| UserAgentTags | dynamic | More information provided by Microsoft Defender for Cloud Apps in a tag in the user agent field. Can have any of the following values: Native client, Outdated browser, Outdated operating system, Robot |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [CloudAppEvents Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/cloudappevents)
- [CloudAppEvents Schema Reference (Defender XDR)](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-cloudappevents-table)

## Solutions (8)

This table is used by the following solutions:

- [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)
- [Microsoft Defender for Office 365](../solutions/microsoft-defender-for-office-365.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Defender XDR](../connectors/microsoftthreatprotection.md) |  |

---

## Content Items Using This Table (225)

### Analytic Rules (10)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Unusual Volume of file deletion by users](../content/microsoft-defender-xdr-unusual-volume-of-file-deletion-by-users-e5f8e196-3544-4a8b-96a9-17c1b6a49710-7af46276.md) |  |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Preview - TI map Domain entity to Cloud App Events](../content/threat-intelligence-preview-ti-map-domain-entity-to-cloud-app-events-b97e118c-b7fa-42a6-84de-2e13443fbb8f-9a4d26f1.md) |  |
| [Preview - TI map Email entity to Cloud App Events](../content/threat-intelligence-preview-ti-map-email-entity-to-cloud-app-events-47b9bb10-d216-4359-8cef-08ca2c67e5be-e757d151.md) |  |
| [Preview - TI map IP entity to Cloud App Events](../content/threat-intelligence-preview-ti-map-ip-entity-to-cloud-app-events-4e0a6fc8-697e-4455-be47-831b41ea91ac-e0fcbf3b.md) |  |
| [Preview - TI map URL entity to Cloud App Events](../content/threat-intelligence-preview-ti-map-url-entity-to-cloud-app-events-e8ae92dd-1d41-4530-8be8-85c5014c7b47-7067e6da.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Domain entity to Cloud App Events](../content/threat-intelligence-new-ti-map-domain-entity-to-cloud-app-events-a7d2b1e4-dd9c-40fd-9651-1a136eb8f0df-4cdc56ef.md) |  |
| [TI Map Email entity to Cloud App Events](../content/threat-intelligence-new-ti-map-email-entity-to-cloud-app-events-0385e99c-ae45-45f4-aecf-00104485cd6b-b1b7b44f.md) |  |
| [TI Map IP entity to Cloud App Events](../content/threat-intelligence-new-ti-map-ip-entity-to-cloud-app-events-16a45aee-5e39-4d1b-b508-40f847c99353-3c95cde8.md) |  |
| [TI Map URL entity to Cloud App Events](../content/threat-intelligence-new-ti-map-url-entity-to-cloud-app-events-526df43b-f514-477c-af7a-c8d3586457fb-d0a8ae7b.md) |  |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Mass Download & copy to USB device by single user](../content/standalone-content-mass-download-&-copy-to-usb-device-by-single-user-6267ce44-1e9d-471b-9f1e-ae76a6b7aa84-8c8cd6f4.md) |  |

### Defender Custom Detections (4)

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Domain entity to Cloud App Events](../content/threat-intelligence-new-ti-map-domain-entity-to-cloud-app-events-xdr-a7d2b1e4-dd9c-40fd-9651-1a136eb8f0df-509818ac.md) |  |
| [TI Map Email entity to Cloud App Events](../content/threat-intelligence-new-ti-map-email-entity-to-cloud-app-events-xdr-0385e99c-ae45-45f4-aecf-00104485cd6b-c0242f5f.md) |  |
| [TI Map IP entity to Cloud App Events](../content/threat-intelligence-new-ti-map-ip-entity-to-cloud-app-events-xdr-16a45aee-5e39-4d1b-b508-40f847c99353-dc1d436b.md) |  |
| [TI Map URL entity to Cloud App Events](../content/threat-intelligence-new-ti-map-url-entity-to-cloud-app-events-xdr-526df43b-f514-477c-af7a-c8d3586457fb-943db8df.md) |  |

### Hunting Queries (199)

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Multi-Mailbox Access by Single IP via Cloud App Permissions](../content/hybrid-attack-cloud-&-identity-multi-mailbox-access-by-single-ip-via-cloud-app-permissions-c53bf4ae-bd8b-4c72-b9c3-10baa8c13885-6d487c75.md) | `ActionType == "MailItemsAccessed"` |
| [OAuth consent change followed by first-seen OAuthAppId burst](../content/hybrid-attack-cloud-&-identity-oauth-consent-change-followed-by-first-seen-oauthappid-burst-10faf58e-d006-482f-87f0-a95b019cbf6f-619e7560.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [AIR investigation actions insight](../content/microsoft-defender-xdr-air-investigation-actions-insight-77104824-b41e-412d-8e50-26971fe97ab0-128f9b33.md) | `ActionType == "AirInvestigationData"` |
| [ATP policy status check](../content/microsoft-defender-xdr-atp-policy-status-check-518e6938-10ef-4165-af19-82f1287141bc-99dce879.md) | `ActionType == "Set-AtpPolicyForO365"`<br>`Application == "Microsoft Exchange Online"` |
| [Admin Submission Trend (FN)](../content/microsoft-defender-xdr-admin-submission-trend-fn-c51b0367-573a-42c3-a4a2-2d8b1ef6bea9-9d96e671.md) | `ActionType == "AdminSubmissionSubmitted"`<br>`ActionType contains "Submission"` |
| [Admin Submission Trend (FP)](../content/microsoft-defender-xdr-admin-submission-trend-fp-e3a11181-3ff9-4ba0-908d-3e229b476ce3-73bd2293.md) | `ActionType == "AdminSubmissionSubmitted"`<br>`ActionType contains "Submission"` |
| [Admin Submissions by Detection Type](../content/microsoft-defender-xdr-admin-submissions-by-detection-type-8f82894a-1b18-4d1e-a580-1dcaff739a32-822ef034.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Admin Submissions by DetectionMethod (Phish FP)](../content/microsoft-defender-xdr-admin-submissions-by-detectionmethod-phish-fp-515a98db-49a5-4592-80b7-8227998da9ed-c6d9e1ae.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Admin Submissions by DetectionMethod (Spam FP)](../content/microsoft-defender-xdr-admin-submissions-by-detectionmethod-spam-fp-5cb9399f-e4d7-46c1-bdfa-d66eec278bf2-63e16950.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Admin Submissions by Grading verdict (FN-FP)](../content/microsoft-defender-xdr-admin-submissions-by-grading-verdict-fn-fp-8425234b-f09d-490e-be3d-a7ecf081c5d0-817c2b20.md) | `ActionType contains "AdminSubmissionTriage"` |
| [Admin Submissions by Submission State (FN)](../content/microsoft-defender-xdr-admin-submissions-by-submission-state-fn-60cddbbb-2244-4a61-ad73-b20b1c6f5027-c4812a5b.md) | `ActionType contains "AdminSubmission"` |
| [Admin Submissions by Submission State (FP)](../content/microsoft-defender-xdr-admin-submissions-by-submission-state-fp-354d78b3-91b7-4219-9079-57e63e281077-741b14a3.md) | `ActionType contains "AdminSubmission"` |
| [Admin Submissions by Submission Type (FN)](../content/microsoft-defender-xdr-admin-submissions-by-submission-type-fn-a7f2dae2-2e33-4744-b013-37dc5628d939-377d80db.md) | `ActionType == "AdminSubmissionSubmitted"`<br>`ActionType contains "Submission"` |
| [Admin Submissions by Submission Type (FP)](../content/microsoft-defender-xdr-admin-submissions-by-submission-type-fp-de074419-2ec5-4c7f-a7f6-0a49178b314c-c5fac397.md) | `ActionType == "AdminSubmissionSubmitted"`<br>`ActionType contains "Submission"` |
| [Audit Email Preview-Download action](../content/microsoft-defender-xdr-audit-email-preview-download-action-ba1a91ad-1f99-4386-b191-06a76ef213f8-334fb71d.md) |  |
| [BEC - File sharing tactics - Dropbox](../content/microsoft-defender-xdr-bec-file-sharing-tactics-dropbox-85dea577-1c76-44ff-8cad-b47182874ddb-d6e15c9c.md) | `ActionType in "Added users and/or groups to shared file/folder,Invited user to Dropbox`<br>`added them to shared file/folder"`<br>`Application == "Dropbox"`<br>`ObjectType == "File"` |
| [BEC - File sharing tactics - OneDrive or SharePoint](../content/microsoft-defender-xdr-bec-file-sharing-tactics-onedrive-or-sharepoint-da745698-da8a-40c5-b527-2e9328c2cefe-dcd744e3.md) | `ActionType in "AddedToSecureLink,SecureLinkCreated"`<br>`Application in "Microsoft OneDrive for Business,Microsoft SharePoint Online"` |
| [Calculate overall MDO efficacy](../content/microsoft-defender-xdr-calculate-overall-mdo-efficacy-ff56a21d-fc95-4c11-8f9d-cc59c48cd4e6-2e8ef8fb.md) | `ActionType in "AdminSubmissionSubmitted,Malware ZAP,Phish ZAP,Redelivery"` |
| [Detect Teams IT Helpdesk Impersonation Msg Phishing & Vishing](../content/microsoft-defender-xdr-detect-teams-it-helpdesk-impersonation-msg-phishing-&-vishing-7c4dad1a-ac02-476b-898d-192d8ef20afb-dc496711.md) | `ActionType == "ChatCreated"`<br>`Application == "Microsoft Teams"` |
| [Email containing malware accessed on a unmanaged device](../content/microsoft-defender-xdr-email-containing-malware-accessed-on-a-unmanaged-device-439f817c-845c-4dda-a8d9-5c1f6831cee9-3e8d09b8.md) |  |
| [File Malware Detection Trend](../content/microsoft-defender-xdr-file-malware-detection-trend-817043be-4b30-4e66-a742-8f601a78b08f-46ed5e59.md) | `ActionType == "FileMalwareDetected"` |
| [File Malware by Top Malware Families (Anti Virus)](../content/microsoft-defender-xdr-file-malware-by-top-malware-families-anti-virus-a924de5a-89ce-43c7-8adc-b130e5f1924c-678bcc36.md) | `ActionType == "FileMalwareDetected"` |
| [File Malware by Top Malware Families (Safe Attachments)](../content/microsoft-defender-xdr-file-malware-by-top-malware-families-safe-attachments-2de2de5d-87a3-4e13-9b97-5f42e44d0954-11fa443b.md) | `ActionType == "FileMalwareDetected"`<br>`UserAgent == "MS Scanner ATP"` |
| [Group quarantine release](../content/microsoft-defender-xdr-group-quarantine-release-a12cac64-ea6d-46d4-91a6-262b165fb9ad-e8d4ae12.md) | `ActionType == "QuarantineReleaseMessage"` |
| [High Confidence Phish Released](../content/microsoft-defender-xdr-high-confidence-phish-released-9e8faa62-7222-48a5-a78f-ef2d22f866dc-1957e796.md) | `ActionType == "QuarantineReleaseMessage"` |
| [Hunt for Admin email access](../content/microsoft-defender-xdr-hunt-for-admin-email-access-e55e178e-48ba-4313-918a-2d3e16a95441-f6af219e.md) | `ActionType == "AdminMailAccess"` |
| [Hunt for TABL changes](../content/microsoft-defender-xdr-hunt-for-tabl-changes-bc2d8214-afb6-4876-b210-25b69325b9b2-61da6233.md) | `ActionType contains "TenantAllowBlockListItems"` |
| [Hunt for alerts correlated with Teams messages](../content/microsoft-defender-xdr-hunt-for-alerts-correlated-with-teams-messages-d0232a68-41e1-4fdf-aa17-bf67001fe7b2-10902042.md) | `ActionType == "ChatCreated"` |
| [Identify acting user for reported phish](../content/microsoft-defender-xdr-identify-acting-user-for-reported-phish-a5888069-ad78-4ac5-9241-5ee83eb19d5d-c0081e9e.md) | `ActionType in "MoveToDeletedItems,MovedToDeletedItems"` |
| [Inbox rule changes which forward-redirect email](../content/microsoft-defender-xdr-inbox-rule-changes-which-forward-redirect-email-54569b06-47fc-41ae-9b00-f7d9b61337b6-8075b72d.md) | `ActionType contains "Set-InboxRule"` |
| [MDO Threat Protection Detections trend over time](../content/microsoft-defender-xdr-mdo-threat-protection-detections-trend-over-time-eb0e4edb-f423-49f8-a02a-4ededdd30dd5-227c1309.md) | `ActionType in "AdminSubmission,Malware ZAP,Phish ZAP,UserSubmission"` |
| [MDO daily detection summary report](../content/microsoft-defender-xdr-mdo-daily-detection-summary-report-deb4b2c6-c10e-4044-8cf4-84243e40db73-ce48d397.md) | `ActionType in "AdminSubmission,UserSubmission"`<br>`ActionType contains "ZAP"` |
| [Mail item accessed](../content/microsoft-defender-xdr-mail-item-accessed-81ede5df-2ec3-40a5-9dff-1fe6a841079d-2af7c70a.md) |  |
| [Malware detections by Workload Locations](../content/microsoft-defender-xdr-malware-detections-by-workload-locations-ef29d6b6-9192-46aa-b16a-082c2da2f78f-1fe5ecb9.md) | `ActionType == "FileMalwareDetected"` |
| [Malware detections by Workload Type](../content/microsoft-defender-xdr-malware-detections-by-workload-type-af541ae2-9bb4-4737-a8ea-4fa261bc3866-14585ca9.md) | `ActionType == "FileMalwareDetected"` |
| [Microsoft Teams Call and Message Submissions Over Time](../content/microsoft-defender-xdr-microsoft-teams-call-and-message-submissions-over-time-ef13dc37-6205-4cea-b969-2b6e0d8ab509-700dac99.md) | `ActionType in "AdminSubmission,UserSubmission"` |
| [Microsoft Teams Calls and Impersonation-Style Calls by Hour of Day](../content/microsoft-defender-xdr-microsoft-teams-calls-and-impersonation-style-calls-by-hour-of-day-55e28f8e-cc6d-4cc9-af24-398a6e2a721d-0ccfd1ef.md) | `ActionType == "CallParticipantDetail"` |
| [Microsoft Teams Impersonation Identities by Fake Display Name](../content/microsoft-defender-xdr-microsoft-teams-impersonation-identities-by-fake-display-name-7614cfa2-0fa4-446c-9f03-f0980d67ee20-ff94d9e6.md) | `ActionType == "TeamsImpersonationDetected"` |
| [New TABL Items](../content/microsoft-defender-xdr-new-tabl-items-92b76a34-502e-4a53-93ec-9fc37c3b358c-979994c7.md) | `ActionType == "New-TenantAllowBlockListItems"` |
| [Number of unique accounts performing Teams message Admin submissions](../content/microsoft-defender-xdr-number-of-unique-accounts-performing-teams-message-admin-submissions-dc230eec-acc2-482f-8601-25125c8ff122-d6ba0e2a.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Number of unique accounts performing Teams message User  submissions](../content/microsoft-defender-xdr-number-of-unique-accounts-performing-teams-message-user-submissions-489ad959-48eb-4c34-bed6-764cfd39214d-5f3551da.md) | `ActionType == "UserSubmission"` |
| [Quarantine Release Email Details](../content/microsoft-defender-xdr-quarantine-release-email-details-6f96f6d7-d972-421e-a59f-6b9a8de81324-190bb1b5.md) | `ActionType == "QuarantineReleaseMessage"` |
| [Quarantine release trend](../content/microsoft-defender-xdr-quarantine-release-trend-9f135aef-ad25-4df2-bdab-8399978a36a2-1547d717.md) | `ActionType == "QuarantineReleaseMessage"` |
| [Reported Microsoft Teams Calls](../content/microsoft-defender-xdr-reported-microsoft-teams-calls-225da6aa-6b34-448d-ab0b-72219d52bd44-184ac4aa.md) | `ActionType in "AdminSubmission,UserSubmission"` |
| [Suspicious Microsoft Teams Callers by Impersonation-Style Identity](../content/microsoft-defender-xdr-suspicious-microsoft-teams-callers-by-impersonation-style-identity-37f3d0f5-8ac3-46a3-9b27-a4fd082b6348-8657cfbc.md) | `ActionType == "CallParticipantDetail"` |
| [Suspicious sign-in attempts from QR code phishing campaigns](../content/microsoft-defender-xdr-suspicious-sign-in-attempts-from-qr-code-phishing-campaigns-3131d0ba-32c9-483e-a25c-82e26a07e116-b0a8170e.md) | `ActionType == "MailItemsAccessed"` |
| [Teams Admin submission of Malware and Phish daily trend](../content/microsoft-defender-xdr-teams-admin-submission-of-malware-and-phish-daily-trend-fc47e222-c348-43ca-ba11-b4628fe243cd-821a40de.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Teams Admin submission of No Threats daily trend](../content/microsoft-defender-xdr-teams-admin-submission-of-no-threats-daily-trend-b2a6440b-6ebd-4d86-aa33-cfe11f9defcf-321ed5ca.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Teams Admin-User Submissions Grading Verdicts](../content/microsoft-defender-xdr-teams-admin-user-submissions-grading-verdicts-20c9d89a-ad65-48f4-ba14-605715af640a-11968695.md) | `ActionType in "AdminSubmissionTriage,UserSubmissionTriage"` |
| [Teams User submissions daily trend](../content/microsoft-defender-xdr-teams-user-submissions-daily-trend-ace8e98a-660b-4fa9-a877-60644eb83344-25981de9.md) | `ActionType == "UserSubmission"` |
| [Top 10 Detection Overrides - Admin Email Submissions (FN)](../content/microsoft-defender-xdr-top-10-detection-overrides-admin-email-submissions-fn-72f939fe-c77b-4c25-91b4-3f784c9c58c3-3cb89584.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 sender domains - Admin Teams message submissions FN](../content/microsoft-defender-xdr-top-10-sender-domains-admin-teams-message-submissions-fn-132dffdf-3ee0-4748-8509-fbd3a92e5c9f-45ad68b4.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 sender domains - Admin email submissions (FN)](../content/microsoft-defender-xdr-top-10-sender-domains-admin-email-submissions-fn-da7eecca-ecb8-4b8e-a111-62d2b48e2e69-9ba81930.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 sender domains - Admin email submissions (FP)](../content/microsoft-defender-xdr-top-10-sender-domains-admin-email-submissions-fp-4c786e9a-b570-47bc-877f-7f3da87a4673-70144cae.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 sender domains - Teams user submissions FN or FP](../content/microsoft-defender-xdr-top-10-sender-domains-teams-user-submissions-fn-or-fp-bebb6652-3c52-4358-a946-ecd63cddf082-b18626f1.md) | `ActionType == "UserSubmission"` |
| [Top 10 senders - Teams users submissions FN or FP](../content/microsoft-defender-xdr-top-10-senders-teams-users-submissions-fn-or-fp-2d8448f5-c0a2-46d7-a004-e062970ccb7b-7b2596a2.md) | `ActionType == "UserSubmission"` |
| [Top 10 senders of  Admin Teams message submissions FN](../content/microsoft-defender-xdr-top-10-senders-of-admin-teams-message-submissions-fn-49071a21-fbb6-472f-932f-5b6ca1a25883-bcf9b4fd.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 senders of  Admin Teams message submissions FP](../content/microsoft-defender-xdr-top-10-senders-of-admin-teams-message-submissions-fp-f82f3d63-b7f2-494d-8254-612405702dd4-4652dba3.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top Reporters of Microsoft Teams Calls and Messages](../content/microsoft-defender-xdr-top-reporters-of-microsoft-teams-calls-and-messages-2324aae0-6628-4842-aa36-ae5bf13f3400-f503aebc.md) | `ActionType == "UserSubmission"` |
| [Top accounts performing Teams admin submissions FN or FP](../content/microsoft-defender-xdr-top-accounts-performing-teams-admin-submissions-fn-or-fp-0a29c9f0-e8d4-4339-a196-52bb3a090a79-83e0c9bf.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top accounts performing Teams user submissions FN or FP](../content/microsoft-defender-xdr-top-accounts-performing-teams-user-submissions-fn-or-fp-9ffbd78f-c87c-4fd2-96ec-fd46e27bbd21-dfe1925c.md) | `ActionType == "UserSubmission"` |
| [Top accounts performing admin submissions (FN)](../content/microsoft-defender-xdr-top-accounts-performing-admin-submissions-fn-d236f728-8b0f-4b4f-acf7-e4707993b841-6d85f0eb.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top accounts performing admin submissions (FP)](../content/microsoft-defender-xdr-top-accounts-performing-admin-submissions-fp-8b0bae20-687f-47ca-bc2e-8dabbed9cbae-ce0b898d.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top accounts performing user submissions](../content/microsoft-defender-xdr-top-accounts-performing-user-submissions-47506508-dee4-4d4d-93a8-1c78d63cd2eb-ed374abf.md) | `ActionType == "UserSubmission"` |
| [Top accounts performing user submissions (FP)](../content/microsoft-defender-xdr-top-accounts-performing-user-submissions-fp-2bf1fded-7eb8-4cff-9e1d-efd204cac3f6-2a2f1b21.md) | `ActionType == "UserSubmission"` |
| [Total Submissions by Submission Type](../content/microsoft-defender-xdr-total-submissions-by-submission-type-53c58a33-668d-46e1-9714-5892c87650d9-17869076.md) | `ActionType in "AdminSubmission,UserSubmission"` |
| [Total Submissions by Submission Type](../content/microsoft-defender-xdr-total-submissions-by-submission-type-8cde246b-7ed1-429c-933a-f7d0363dbbc0-38a58290.md) | `ActionType in "AdminSubmission,UserSubmission"` |
| [Total number of detections by MDO](../content/microsoft-defender-xdr-total-number-of-detections-by-mdo-0717b136-a1ef-4af0-a911-e189d0064099-8ced6caf.md) | `ActionType in "AdminSubmission,Malware ZAP,Phish ZAP,UserSubmission"` |
| [Unusual Volume of file deletion by users](../content/microsoft-defender-xdr-unusual-volume-of-file-deletion-by-users-2bdd260c-c687-4cb2-9992-87e5ce677678-3b144d45.md) |  |
| [User Email Submission Trend (FN)](../content/microsoft-defender-xdr-user-email-submission-trend-fn-9c4359a1-0bf9-45b3-9a1a-f333c437a061-6ae2a9dd.md) | `ActionType in "AttackSimUserSubmission,UserSubmission"`<br>`ActionType contains "UserSubmission"` |
| [User Email Submission Trend (FP)](../content/microsoft-defender-xdr-user-email-submission-trend-fp-97f0d020-be70-4732-b5d7-abcfeecc459c-9d7646cc.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) - Top Detection Overrides by Admins](../content/microsoft-defender-xdr-user-email-submissions-fn-top-detection-overrides-by-admins-58acf93f-27de-4af4-8a5f-d87ee59326f9-fef2e72b.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) - Top Detection Overrides by Users](../content/microsoft-defender-xdr-user-email-submissions-fn-top-detection-overrides-by-users-0a9385bc-2ef9-4b0e-8834-12f796b08ca8-531a183e.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) - Top Intra-Org P2 Senders](../content/microsoft-defender-xdr-user-email-submissions-fn-top-intra-org-p2-senders-b78eddd9-ebe5-42ab-95b4-928a782b52b5-886ff278.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) - Top Intra-Org Subjects](../content/microsoft-defender-xdr-user-email-submissions-fn-top-intra-org-subjects-cbf3abc0-2b2d-4852-ab7a-9f7a1231997e-735b38b9.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) by Submission Type](../content/microsoft-defender-xdr-user-email-submissions-fn-by-submission-type-289283e9-9f63-488c-8d62-fe9c598f3cd5-fe9e0c5a.md) | `ActionType in "AttackSimUserSubmission,UserSubmission"`<br>`ActionType contains "UserSubmission"` |
| [User Email Submissions (FN-FP) by Grading verdict](../content/microsoft-defender-xdr-user-email-submissions-fn-fp-by-grading-verdict-abdca3e6-c198-404a-b95c-f09ddfed2027-d1a3df7e.md) | `ActionType contains "UserSubmissionTriage"` |
| [User Email Submissions (FP) - Top Inbound P2 Senders](../content/microsoft-defender-xdr-user-email-submissions-fp-top-inbound-p2-senders-37511ce4-f88e-4e2d-b505-27411af1a226-60212493.md) |  |
| [User Email Submissions (FP) - Top Inbound Subjects](../content/microsoft-defender-xdr-user-email-submissions-fp-top-inbound-subjects-3f252bcb-71a8-4c04-bed9-4dd53419ecb6-bb2077e5.md) |  |
| [User Email Submissions (FP) - Top Intra-Org P2 Senders](../content/microsoft-defender-xdr-user-email-submissions-fp-top-intra-org-p2-senders-6b26701a-a1c7-4782-a662-f44cdca5bb5f-ab52681b.md) |  |
| [User Email Submissions (FP) - Top P2 Sender Domains](../content/microsoft-defender-xdr-user-email-submissions-fp-top-p2-sender-domains-97f19cad-130a-47b3-a3bb-cbc2e66845f0-45db855d.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions accuracy vs Admin review verdict](../content/microsoft-defender-xdr-user-email-submissions-accuracy-vs-admin-review-verdict-d78bad8c-3d94-4a73-bdbe-1c567e3d6d62-56fcb8ae.md) | `ActionType in "SubmissionNotification,UserSubmission"` |
| [User Email Submissions by Admin review status (Mark and Notify)](../content/microsoft-defender-xdr-user-email-submissions-by-admin-review-status-mark-and-notify-201cb524-b4b4-479a-9637-da35cfa1e30a-695a9a27.md) | `ActionType in "SubmissionNotification,UserSubmission"` |
| [User Submissions by Detection Method - Phish (FP)](../content/microsoft-defender-xdr-user-submissions-by-detection-method-phish-fp-4ae87c11-4030-42cb-b87d-993198ca40e0-e1152402.md) |  |
| [User Submissions by Detection Method - Spam (FP)](../content/microsoft-defender-xdr-user-submissions-by-detection-method-spam-fp-05d933db-f605-48d5-a177-af64be537cf4-20a4c5b9.md) |  |
| [User Submissions by Submission State (FP)](../content/microsoft-defender-xdr-user-submissions-by-submission-state-fp-2f8a0226-b3f3-4a31-b32b-2dd15d644625-77c67bc7.md) | `ActionType == "UserSubmission"` |
| [User email submissions (FN) from Junk Folder](../content/microsoft-defender-xdr-user-email-submissions-fn-from-junk-folder-300b0d05-e99e-4349-ab2b-ec12ff5c2da1-b559b01f.md) | `ActionType == "UserSubmission"` |
| [User reported submissions](../content/microsoft-defender-xdr-user-reported-submissions-0bd33643-c517-48b1-8211-25a7fbd15a50-18ee082b.md) | `ActionType == "UserSubmission"` |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Risky Sign-in with Device Registration](../content/standalone-content-risky-sign-in-with-device-registration-ce2b03f8-92a4-4ec7-b55b-e9fa562fafa4-9d63df93.md) | `ActionType == "Add registered owner to device."` |
| [Risky Sign-in with new MFA method](../content/standalone-content-risky-sign-in-with-new-mfa-method-0f57238b-e764-4246-b101-f78bf8c942a7-f7edbdb7.md) | `ActionType == "Update user."` |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [ADFSDomainTrustMods[Nobelium]](../content/github-only-adfsdomaintrustmods[nobelium]-8b55db72-9ece-4e93-b551-cd7eb7355104-b7fc6a3c.md) | `ActionType in "Set domain authentication.,Set federation settings on domain."` |
| [AIR investigation actions insight](../content/github-only-air-investigation-actions-insight-28a1ce89-ee88-47b3-872b-fb5c3c8b350c-95763a95.md) | `ActionType == "AirInvestigationData"` |
| [ATP policy status check](../content/github-only-atp-policy-status-check-518e6938-10ef-4165-af19-82f1287141bc-7b521f21.md) | `ActionType == "Set-AtpPolicyForO365"`<br>`Application == "Microsoft Exchange Online"` |
| [Add uncommon credential type to application [Nobelium]](../content/github-only-add-uncommon-credential-type-to-application-[nobelium]-63a191f4-a0ad-4ed7-b994-24ffc89b3596-aff5bb4b.md) | `ActionType in "Add service principal credentials.,Update application - Certificates`<br>`secrets management"`<br>`Application == "Office 365"` |
| [AddedCredentialFromContryXAndSigninFromCountryY](../content/github-only-addedcredentialfromcontryxandsigninfromcountryy-9644e2ae-07a2-4086-a85a-6ee2bca45f4e-5872c09f.md) | `ActionType in "Add service principal credentials.,Update application - Certificates`<br>`secrets management"` |
| [Admin Submission Trend (FN)](../content/github-only-admin-submission-trend-fn-4ec96a3b-94b0-4662-8ee6-b95102e20430-2f8535a0.md) | `ActionType == "AdminSubmissionSubmitted"`<br>`ActionType contains "Submission"` |
| [Admin Submission Trend (FP)](../content/github-only-admin-submission-trend-fp-8220d7f5-47e8-4040-b701-16bade7fa218-045118f0.md) | `ActionType == "AdminSubmissionSubmitted"`<br>`ActionType contains "Submission"` |
| [Admin Submissions by Detection Type](../content/github-only-admin-submissions-by-detection-type-4d525db4-ce23-49f7-844e-d06db21cdfa9-e882d947.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Admin Submissions by DetectionMethod (Phish FP)](../content/github-only-admin-submissions-by-detectionmethod-phish-fp-665e50c0-f808-4cc3-a309-45bbbcc59bd0-99dadc9b.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Admin Submissions by DetectionMethod (Spam FP)](../content/github-only-admin-submissions-by-detectionmethod-spam-fp-8f031737-b561-47ef-960b-66d307ac01b1-8c4b246c.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Admin Submissions by Grading verdict (FN-FP)](../content/github-only-admin-submissions-by-grading-verdict-fn-fp-f7a36ec9-f708-420c-b248-7dfe6cc39d0a-02e0bd4b.md) | `ActionType contains "AdminSubmissionTriage"` |
| [Admin Submissions by Submission State (FN)](../content/github-only-admin-submissions-by-submission-state-fn-eb1a6d00-aa08-4e27-9eb4-47f4ac37ccb4-f99242a5.md) | `ActionType contains "AdminSubmission"` |
| [Admin Submissions by Submission State (FP)](../content/github-only-admin-submissions-by-submission-state-fp-598e2ee8-8d1d-4ded-998e-52cc43cf1160-33fd0159.md) | `ActionType contains "AdminSubmission"` |
| [Admin Submissions by Submission Type (FN)](../content/github-only-admin-submissions-by-submission-type-fn-71aeb41d-c85c-4569-bb08-6f1cd38bca49-1239acca.md) | `ActionType == "AdminSubmissionSubmitted"`<br>`ActionType contains "Submission"` |
| [Admin Submissions by Submission Type (FP)](../content/github-only-admin-submissions-by-submission-type-fp-6f45e3cc-e810-43ce-a8df-289aaa2e0ca2-ed0be480.md) | `ActionType == "AdminSubmissionSubmitted"`<br>`ActionType contains "Submission"` |
| [Anomaly of MailItemAccess by GraphAPI [Nobelium]](../content/github-only-anomaly-of-mailitemaccess-by-graphapi-[nobelium]-5cb88a85-f9d9-48eb-a23a-55960f0f8ad4-855d8001.md) | `ActionType == "MailItemsAccessed"` |
| [Anomaly of MailItemAccess by Other Users Mailbox [Nobelium]](../content/github-only-anomaly-of-mailitemaccess-by-other-users-mailbox-[nobelium]-6a927d9a-66c3-4491-815d-a31d4bbb2948-9d9a8a7a.md) | `ActionType == "MailItemsAccessed"` |
| [Audit Email Preview-Download action](../content/github-only-audit-email-preview-download-action-ba1a91ad-1f99-4386-b191-06a76ef213f8-137ebb20.md) |  |
| [BEC - File sharing tactics - Dropbox](../content/github-only-bec-file-sharing-tactics-dropbox-6e056084-8951-460d-93f9-525880062de9-871269e7.md) | `ActionType in "Added users and/or groups to shared file/folder,Invited user to Dropbox`<br>`added them to shared file/folder"`<br>`Application == "Dropbox"`<br>`ObjectType == "File"` |
| [BEC - File sharing tactics - OneDrive or SharePoint](../content/github-only-bec-file-sharing-tactics-onedrive-or-sharepoint-cf8d2c27-8310-4b13-b135-1ba59ae0a3a2-fbbd5245.md) | `ActionType in "AddedToSecureLink,SecureLinkCreated"`<br>`Application in "Microsoft OneDrive for Business,Microsoft SharePoint Online"` |
| [Calculate overall MDO efficacy](../content/github-only-calculate-overall-mdo-efficacy-f2206cb7-62ca-4596-9d3a-544b61963799-36a197b0.md) | `ActionType in "AdminSubmissionSubmitted,Malware ZAP,Phish ZAP,Redelivery"` |
| [Changes to Blocked Teams Domains](../content/github-only-changes-to-blocked-teams-domains-3fb50170-4048-473e-acc0-af9ae186f4a3-38df3c33.md) | `ActionType == "TeamsAdminAction"` |
| [Changes to Blocked Teams Domains (NRT)](../content/github-only-changes-to-blocked-teams-domains-nrt-f3ceca1b-8190-4511-beac-06b3368b8360-f9fcf37d.md) | `ActionType == "TeamsAdminAction"` |
| [CredentialsAddAfterAdminConsentedToApp[Nobelium]](../content/github-only-credentialsaddafteradminconsentedtoapp[nobelium]-0d49b34e-ac5a-441f-a79f-672ad045870e-006b3161.md) | `ActionType in "Add service principal credentials.,Consent to application.,Update application - Certificates`<br>`secrets management"`<br>`Application == "Office 365"` |
| [Display Name - Detect Teams IT Helpdesk Impersonation Msg Phishing & Vishing](../content/github-only-display-name-detect-teams-it-helpdesk-impersonation-msg-phishing-&-vishing-d9fee5bc-e4f8-4ae2-a729-dc399a419cce-1028ae30.md) | `ActionType == "ChatCreated"`<br>`Application == "Microsoft Teams"` |
| [Display Name - Helpdesk theme impersonation attack detection](../content/github-only-display-name-helpdesk-theme-impersonation-attack-detection-edd48210-532e-4560-a8fe-065240cd2f20-3b00897a.md) | `ActionType == "TeamsImpersonationDetected"` |
| [Email containing malware accessed on a unmanaged device](../content/github-only-email-containing-malware-accessed-on-a-unmanaged-device-439f817c-845c-4dda-a8d9-5c1f6831cee9-2e5f8871.md) |  |
| [File Malware Detection Trend](../content/github-only-file-malware-detection-trend-71cdf9cb-39b7-40fe-a81f-2c125efc7d07-0d9e4ad5.md) | `ActionType == "FileMalwareDetected"` |
| [File Malware by Top Malware Families (Anti Virus)](../content/github-only-file-malware-by-top-malware-families-anti-virus-db287ba5-344a-4e43-a94f-26e686203598-a949b17b.md) | `ActionType == "FileMalwareDetected"` |
| [File Malware by Top Malware Families (Safe Attachments)](../content/github-only-file-malware-by-top-malware-families-safe-attachments-afd90d9e-f8f5-41c7-823a-616907392503-682bc828.md) | `ActionType == "FileMalwareDetected"`<br>`UserAgent == "MS Scanner ATP"` |
| [Group quarantine release](../content/github-only-group-quarantine-release-a12cac64-ea6d-46d4-91a6-262b165fb9ad-9e1fce5c.md) | `ActionType == "QuarantineReleaseMessage"` |
| [High Confidence Phish Released](../content/github-only-high-confidence-phish-released-9e8faa62-7222-48a5-a78f-ef2d22f866dc-1ada080f.md) | `ActionType == "QuarantineReleaseMessage"` |
| [Hunt for Admin email access](../content/github-only-hunt-for-admin-email-access-e55e178e-48ba-4313-918a-2d3e16a95441-d5705ebe.md) | `ActionType == "AdminMailAccess"` |
| [Hunt for TABL changes](../content/github-only-hunt-for-tabl-changes-bc2d8214-afb6-4876-b210-25b69325b9b2-e8de7769.md) | `ActionType contains "TenantAllowBlockListItems"` |
| [Hunt for alerts correlated with Teams messages](../content/github-only-hunt-for-alerts-correlated-with-teams-messages-d0232a68-41e1-4fdf-aa17-bf67001fe7b2-5cff556f.md) | `ActionType == "ChatCreated"` |
| [Identify acting user for reported phish](../content/github-only-identify-acting-user-for-reported-phish-a5888069-ad78-4ac5-9241-5ee83eb19d5d-a6696a99.md) | `ActionType in "MoveToDeletedItems,MovedToDeletedItems"` |
| [Inbox rule changes which forward-redirect email](../content/github-only-inbox-rule-changes-which-forward-redirect-email-54569b06-47fc-41ae-9b00-f7d9b61337b6-0da7ab8f.md) | `ActionType contains "Set-InboxRule"` |
| [Integrate Purview with Cloud App Events](../content/github-only-integrate-purview-with-cloud-app-events-a1adce9c-5945-4a20-984e-d95b6071a791-32b130d4.md) |  |
| [MDO Threat Protection Detections trend over time](../content/github-only-mdo-threat-protection-detections-trend-over-time-02698387-5bf0-4111-a6ca-0f592a238a8f-f1170f50.md) | `ActionType in "AdminSubmission,Malware ZAP,Phish ZAP,UserSubmission"` |
| [MDO daily detection summary report](../content/github-only-mdo-daily-detection-summary-report-deb4b2c6-c10e-4044-8cf4-84243e40db73-5c96ae0a.md) | `ActionType in "AdminSubmission,UserSubmission"`<br>`ActionType contains "ZAP"` |
| [Mail item accessed](../content/github-only-mail-item-accessed-81ede5df-2ec3-40a5-9dff-1fe6a841079d-d3832633.md) |  |
| [MailItemsAccessed Throttling [Nobelium]](../content/github-only-mailitemsaccessed-throttling-[nobelium]-67c763f7-c4fd-4b0f-9d4b-19246d1ec6d7-6db39084.md) | `ActionType == "MailItemsAccessed"` |
| [MailItemsAccessedTimeSeries[Solarigate]](../content/github-only-mailitemsaccessedtimeseries[solarigate]-148de00b-e647-4767-9201-c3cbf51befb1-67d44b1f.md) | `ActionType == "MailItemsAccessed"`<br>`Application has "Exchange"` |
| [MailPermissionsAddedToApplication[Nobelium]](../content/github-only-mailpermissionsaddedtoapplication[nobelium]-2c80af05-53c1-4a77-82e7-a649e8e32506-d90582ab.md) | `ActionType in "Add delegated permission grant.,Consent to application."` |
| [Malware detections by Workload Locations](../content/github-only-malware-detections-by-workload-locations-bb6afb85-8e80-4c98-b73b-c2c821528a1c-7bfc3456.md) | `ActionType == "FileMalwareDetected"` |
| [Malware detections by Workload Type](../content/github-only-malware-detections-by-workload-type-094a9823-e053-4b36-8678-cd70f048db91-571968ce.md) | `ActionType == "FileMalwareDetected"` |
| [Microsoft Teams Call and Message Submissions Over Time](../content/github-only-microsoft-teams-call-and-message-submissions-over-time-6dcfd16d-d9f0-45d1-a9d3-cb08fbf8465b-87f19948.md) | `ActionType in "AdminSubmission,UserSubmission"` |
| [Microsoft Teams Calls and Impersonation-Style Calls by Hour of Day](../content/github-only-microsoft-teams-calls-and-impersonation-style-calls-by-hour-of-day-cdfc54c4-ea78-4008-9b50-da7e886bd8e2-4dd2b1c9.md) | `ActionType == "CallParticipantDetail"` |
| [Microsoft Teams Impersonation Identities by Fake Display Name](../content/github-only-microsoft-teams-impersonation-identities-by-fake-display-name-588c9935-c17b-4681-9bb1-ede0da2667bd-40636372.md) | `ActionType == "TeamsImpersonationDetected"` |
| [Multiple Entra ID Admin Removals](../content/github-only-multiple-entra-id-admin-removals-7ffb31ee-f164-4613-a9a7-4d04d0dba5d7-8058f067.md) | `ActionType in "Remove eligible member from role.,Remove member from role."`<br>`ApplicationId == "11161"` |
| [New TABL Items](../content/github-only-new-tabl-items-92b76a34-502e-4a53-93ec-9fc37c3b358c-0701ce38.md) | `ActionType == "New-TenantAllowBlockListItems"` |
| [NewAppOrServicePrincipalCredential[Nobelium]](../content/github-only-newapporserviceprincipalcredential[nobelium]-bf246545-504c-4bea-a6a2-3b6e7f65b202-c9ff79bc.md) | `ActionType in "Add service principal credentials.,Add service principal.,Update application  Certificates`<br>`secrets management"` |
| [Number of unique accounts performing Teams message Admin submissions](../content/github-only-number-of-unique-accounts-performing-teams-message-admin-submissions-dc230eec-acc2-482f-8601-25125c8ff122-8e35aeb2.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Number of unique accounts performing Teams message User  submissions](../content/github-only-number-of-unique-accounts-performing-teams-message-user-submissions-489ad959-48eb-4c34-bed6-764cfd39214d-0f066014.md) | `ActionType == "UserSubmission"` |
| [OAuth Apps accessing user mail via GraphAPI [Nobelium]](../content/github-only-oauth-apps-accessing-user-mail-via-graphapi-[nobelium]-19cbed50-3554-44ed-b8de-90f275b69c8a-0abcf539.md) | `ActionType == "MailItemsAccessed"`<br>`RawEventData has "00000003-0000-0000-c000-000000000000"`<br>`RawEventData has "ClientAppId"` |
| [OAuth Apps reading mail both via GraphAPI and directly [Nobelium]](../content/github-only-oauth-apps-reading-mail-both-via-graphapi-and-directly-[nobelium]-8ea80cde-a211-45e3-a7c3-62fae160026c-a816b2f6.md) | `ActionType == "MailItemsAccessed"` |
| [OAuth Apps reading mail via GraphAPI anomaly [Nobelium]](../content/github-only-oauth-apps-reading-mail-via-graphapi-anomaly-[nobelium]-010d76aa-f2e9-4b88-8134-1ae59655aafe-f5708c74.md) | `ActionType == "MailItemsAccessed"` |
| [Policy configuration changes for CloudApp Events](../content/github-only-policy-configuration-changes-for-cloudapp-events-fcd4d774-a0c2-4d12-9e9f-f51dfc310873-988943c1.md) | `ActionType in "Add owner to policy.,Add policy to service principal.,Add policy.,Delete policy.,Remove-CrossTenantAccessPolicy,Remove-LabelPolicy,Update authorization policy.,Update policy.,Write PolicyAssignments,Write PolicyExemptions"` |
| [Quarantine Release Email Details](../content/github-only-quarantine-release-email-details-6f96f6d7-d972-421e-a59f-6b9a8de81324-4e2cbc7d.md) | `ActionType == "QuarantineReleaseMessage"` |
| [Quarantine release trend](../content/github-only-quarantine-release-trend-9f135aef-ad25-4df2-bdab-8399978a36a2-1a59411f.md) | `ActionType == "QuarantineReleaseMessage"` |
| [Reported Microsoft Teams Calls](../content/github-only-reported-microsoft-teams-calls-27cb923c-8d66-4caa-b52b-bce52e51d585-3a07133b.md) | `ActionType in "AdminSubmission,UserSubmission"` |
| [Risky Sign-in with ElevateAccess](../content/github-only-risky-sign-in-with-elevateaccess-158b565b-411b-4dec-81de-2d2bcaf0c34c-455b10c6.md) |  |
| [ServicePrincipalAddedToRole [Nobelium]](../content/github-only-serviceprincipaladdedtorole-[nobelium]-ca7c93e0-49d3-44ff-b07e-ae117ba13c9a-529dc696.md) | `ActionType == "Add member to role."`<br>`Application == "Office 365"` |
| [Status of submissions](../content/github-only-status-of-submissions-1c390fd7-2668-4445-9b7d-055f3851be5f-c0279593.md) | `ActionType in "AdminSubmission,UserSubmission"` |
| [Suspicious Microsoft Teams Callers by Impersonation-Style Identity](../content/github-only-suspicious-microsoft-teams-callers-by-impersonation-style-identity-f905bb00-9c5f-4889-bc39-7d0765521228-65047600.md) | `ActionType == "CallParticipantDetail"` |
| [Suspicious sign-in attempts from QR code phishing campaigns](../content/github-only-suspicious-sign-in-attempts-from-qr-code-phishing-campaigns-3131d0ba-32c9-483e-a25c-82e26a07e116-57676ddf.md) | `ActionType == "MailItemsAccessed"` |
| [Teams Admin submission of Malware and Phish daily trend](../content/github-only-teams-admin-submission-of-malware-and-phish-daily-trend-13db68a8-bce1-4929-b8db-2589ee552e75-1ded940b.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Teams Admin submission of No Threats daily trend](../content/github-only-teams-admin-submission-of-no-threats-daily-trend-1a942d90-1e14-4fe9-8ad2-8af56ed16279-66b8202b.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Teams Admin-User Submissions Grading Verdicts](../content/github-only-teams-admin-user-submissions-grading-verdicts-459c6943-0162-4bf5-8d0b-c5904f03f5a7-9a085443.md) | `ActionType in "AdminSubmissionTriage,UserSubmissionTriage"` |
| [Teams User submissions daily trend](../content/github-only-teams-user-submissions-daily-trend-ace8e98a-660b-4fa9-a877-60644eb83344-4cd44e87.md) | `ActionType == "UserSubmission"` |
| [Top 10 Detection Overrides - Admin Email Submissions (FN)](../content/github-only-top-10-detection-overrides-admin-email-submissions-fn-286d115b-7ddb-4422-81d6-711fedae3a92-0f0d7b84.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 sender domains - Admin Teams message submissions FN](../content/github-only-top-10-sender-domains-admin-teams-message-submissions-fn-132dffdf-3ee0-4748-8509-fbd3a92e5c9f-0940b001.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 sender domains - Admin email submissions (FN)](../content/github-only-top-10-sender-domains-admin-email-submissions-fn-138681b2-442b-46cb-b086-fbe9e407aa2c-3382c095.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 sender domains - Admin email submissions (FP)](../content/github-only-top-10-sender-domains-admin-email-submissions-fp-c438f85f-4527-4358-a3b6-fe6a6ff7a202-74967041.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 sender domains - Teams user submissions FN or FP](../content/github-only-top-10-sender-domains-teams-user-submissions-fn-or-fp-bebb6652-3c52-4358-a946-ecd63cddf082-b935995d.md) | `ActionType == "UserSubmission"` |
| [Top 10 senders - Teams users submissions FN or FP](../content/github-only-top-10-senders-teams-users-submissions-fn-or-fp-2d8448f5-c0a2-46d7-a004-e062970ccb7b-e70f5a13.md) | `ActionType == "UserSubmission"` |
| [Top 10 senders of  Admin Teams message submissions FN](../content/github-only-top-10-senders-of-admin-teams-message-submissions-fn-49071a21-fbb6-472f-932f-5b6ca1a25883-10055242.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top 10 senders of  Admin Teams message submissions FP](../content/github-only-top-10-senders-of-admin-teams-message-submissions-fp-f82f3d63-b7f2-494d-8254-612405702dd4-5337068d.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top Reporters of Microsoft Teams Calls and Messages](../content/github-only-top-reporters-of-microsoft-teams-calls-and-messages-d9ca4ab6-de3f-4c24-aaef-00d41332caf4-62e80e5e.md) | `ActionType == "UserSubmission"` |
| [Top accounts performing Teams admin submissions FN or FP](../content/github-only-top-accounts-performing-teams-admin-submissions-fn-or-fp-0a29c9f0-e8d4-4339-a196-52bb3a090a79-25958bf1.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top accounts performing Teams user submissions FN or FP](../content/github-only-top-accounts-performing-teams-user-submissions-fn-or-fp-9ffbd78f-c87c-4fd2-96ec-fd46e27bbd21-2eada9ca.md) | `ActionType == "UserSubmission"` |
| [Top accounts performing admin submissions (FN)](../content/github-only-top-accounts-performing-admin-submissions-fn-220448c8-f9cd-4a91-bde0-1f30d8c81936-dde98ae9.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top accounts performing admin submissions (FP)](../content/github-only-top-accounts-performing-admin-submissions-fp-f458535d-f977-4392-90ce-663fcf4ac703-340e4946.md) | `ActionType == "AdminSubmissionSubmitted"` |
| [Top accounts performing user submissions](../content/github-only-top-accounts-performing-user-submissions-dda13716-d906-45c5-877d-4df46ceb39e6-7a8cfc3e.md) | `ActionType == "UserSubmission"` |
| [Top accounts performing user submissions (FP)](../content/github-only-top-accounts-performing-user-submissions-fp-fa0ce1b0-59fa-4fea-87e8-6752951cec3f-b73e8391.md) | `ActionType == "UserSubmission"` |
| [Total Submissions by Submission State](../content/github-only-total-submissions-by-submission-state-47e8ea7f-a7eb-4fe3-a96b-efe01155d9d3-5774f28b.md) | `ActionType in "AdminSubmission,UserSubmission"` |
| [Total Submissions by Submission Type](../content/github-only-total-submissions-by-submission-type-9fd55150-611d-400c-a27f-b18f33c18a41-31b1705c.md) | `ActionType in "AdminSubmission,UserSubmission"` |
| [Total number of detections by MDO](../content/github-only-total-number-of-detections-by-mdo-e1903106-9b25-472e-b4b7-4bcc05328a48-65f69a82.md) | `ActionType in "AdminSubmission,Malware ZAP,Phish ZAP,UserSubmission"` |
| [Unusual volume of file deletion by user.](../content/github-only-unusual-volume-of-file-deletion-by-user.-611ebbc2-c789-42ad-93e3-6dc02bfa5e3d-b849c152.md) |  |
| [UpdateStsRefreshToken[Solorigate]](../content/github-only-updatestsrefreshtoken[solorigate]-634dfbd6-0a42-40da-854e-2161cf137f14-89e3d513.md) | `ActionType == "Update StsRefreshTokenValidFrom Timestamp."`<br>`RawEventData !has "Directorysync"` |
| [User Email Submission Trend (FN)](../content/github-only-user-email-submission-trend-fn-395047c1-254e-43fb-ad6e-ae74c8e0a873-b9601c69.md) | `ActionType in "AttackSimUserSubmission,UserSubmission"`<br>`ActionType contains "UserSubmission"` |
| [User Email Submission Trend (FP)](../content/github-only-user-email-submission-trend-fp-98ed7471-ce5e-4d48-b9f9-dae4cf045b3e-f278cb32.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) - Top Detection Overrides by Admins](../content/github-only-user-email-submissions-fn-top-detection-overrides-by-admins-a52e4273-cf3c-4125-b03d-41b99f64197f-ab3590ca.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) - Top Detection Overrides by Users](../content/github-only-user-email-submissions-fn-top-detection-overrides-by-users-764c0e82-33af-4694-a552-b2de24d1d477-9f86bf12.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) - Top Intra-Org P2 Senders](../content/github-only-user-email-submissions-fn-top-intra-org-p2-senders-2adae71b-42b9-47b8-9cb7-ccea9fece3e2-2614f9df.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) - Top Intra-Org Subjects](../content/github-only-user-email-submissions-fn-top-intra-org-subjects-02949291-cc6c-48ff-bc99-bb3736a3c967-4bd51866.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions (FN) by Submission Type](../content/github-only-user-email-submissions-fn-by-submission-type-0b2cbdf4-12e4-46e9-a8f6-99e559583cd7-7f30a082.md) | `ActionType in "AttackSimUserSubmission,UserSubmission"`<br>`ActionType contains "UserSubmission"` |
| [User Email Submissions (FN-FP) by Grading verdict](../content/github-only-user-email-submissions-fn-fp-by-grading-verdict-3b9e6da0-3504-463f-80d3-31fe3f0261ff-1d5052d0.md) | `ActionType contains "UserSubmissionTriage"` |
| [User Email Submissions (FP) - Top Inbound P2 Senders](../content/github-only-user-email-submissions-fp-top-inbound-p2-senders-e1973a95-fd22-4669-8758-dba8f9828c8f-19aa7fe2.md) |  |
| [User Email Submissions (FP) - Top Inbound Subjects](../content/github-only-user-email-submissions-fp-top-inbound-subjects-b2c772f0-f6b2-406f-9a80-756b596f0b57-edd7e061.md) |  |
| [User Email Submissions (FP) - Top Intra-Org P2 Senders](../content/github-only-user-email-submissions-fp-top-intra-org-p2-senders-2e5e39ae-99f9-4ba0-b5c4-9e76919a0f53-5e9ac908.md) |  |
| [User Email Submissions (FP) - Top P2 Sender Domains](../content/github-only-user-email-submissions-fp-top-p2-sender-domains-d090ed89-3c2b-4bd7-9b87-d8a5f552e174-9d172a45.md) | `ActionType == "UserSubmission"` |
| [User Email Submissions accuracy vs Admin review verdict](../content/github-only-user-email-submissions-accuracy-vs-admin-review-verdict-0d03314a-ecbe-47f0-b411-2a9471f26b46-7034a4a0.md) | `ActionType in "SubmissionNotification,UserSubmission"` |
| [User Email Submissions by Admin review status (Mark and Notify)](../content/github-only-user-email-submissions-by-admin-review-status-mark-and-notify-6923a80a-e3df-4d81-a90d-63fc5b7f0bb5-8e95120c.md) | `ActionType in "SubmissionNotification,UserSubmission"` |
| [User Submissions by Detection Method - Phish (FP)](../content/github-only-user-submissions-by-detection-method-phish-fp-5990abd3-7e11-4441-947b-17e60c69f28f-03c0b9f7.md) |  |
| [User Submissions by Detection Method - Spam (FP)](../content/github-only-user-submissions-by-detection-method-spam-fp-91a1a3f0-1386-4c70-9c66-215f59b2af28-57f593cc.md) |  |
| [User Submissions by Submission State (FP)](../content/github-only-user-submissions-by-submission-state-fp-f8637343-8fbc-48de-b31a-ed4bb68b60f2-3565ccc5.md) | `ActionType == "UserSubmission"` |
| [User email submissions (FN) from Junk Folder](../content/github-only-user-email-submissions-fn-from-junk-folder-a1eb19d6-9d86-425c-bd1d-86495c2ca714-e5bed1d6.md) | `ActionType == "UserSubmission"` |
| [User reported submissions](../content/github-only-user-reported-submissions-0bd33643-c517-48b1-8211-25a7fbd15a50-b5232da7.md) | `ActionType == "UserSubmission"` |

### Workbooks (8)

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):** `ActionType in "MailItemsAccessed,New-InboxRule,Set-InboxRule,Set-Mailbox"`

| Workbook |
|:-------------|
| [HybridAttack-Cloud&Identity](../content/hybrid-attack-cloud-&-identity-hybridattack-cloud&identity-847f4a4f.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `ActionType in "Add member to role,Add user,InteractiveLogon,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"`

| Workbook |
|:-------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):** `ActionType in "AdminSubmission,AdminSubmissionSubmitted,AttackSimUserSubmission,CallParticipantDetail,CallReported,ClickAllowed,ClickBlocked,ClickBlockedByTenantPolicy,Malware ZAP,Phish ZAP,Spam ZAP,SubmissionNotification,TeamsImpersonationDetected,UserSubmission"`<br>`ActionType == "Automated Remediation"`<br>`ActionType contains "AdminSubmission"`<br>`ActionType contains "AdminSubmissionTriage"`<br>`ActionType contains "Submission"`<br>`ActionType contains "UserSubmission"`<br>`ActionType contains "UserSubmissionTriage"`<br>`ActionType contains "ZAP"`<br>`ActionType has "ClickAllowed"`<br>`ActionType has "ClickBlocked"`<br>`ActionType has "Malware ZAP"`<br>`ActionType has "Phish ZAP"`<br>`ActionType has "Spam ZAP"`<br>`ActionType has "ZAP"`<br>`ActionType has_any "ClickAllowed"`<br>`ActionType has_any "ClickBlocked"`<br>`ActionType has_any "UrlErrorPage"`<br>`ActionType has_any "UrlScanInProgress"`<br>`ActionType startswith "AdminSubmission"`<br>`ActionType startswith "UserSubmission"`

| Workbook |
|:-------------|
| [MicrosoftDefenderForOffice365detectionsandinsights](../content/microsoft-defender-xdr-microsoftdefenderforoffice365detectionsandinsights-c34bc8fb.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `ActionType in "Add member to role,Add user,InteractiveLogon,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"`<br>`ActivityType == "LogOn"`

| Workbook |
|:-------------|
| [InsiderRiskManagement](../content/microsoftpurviewinsiderriskmanagement-insiderriskmanagement-37830b82.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) | `ActionType in "Add member to role,Add service principal.,Add user,InteractiveLogon,LogonSuccess,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"` |
| [Microsoft Copilot For Security Monitoring](../content/github-only-microsoft-copilot-for-security-monitoring-0b6e671b.md) | `ActionType in "Register Microsoft.SecurityCopilot,Write Capacities"` |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) | `ActionType in "Add member to role,Add service principal.,Add user,InteractiveLogon,LogonSuccess,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"` |

### Defender Workbooks (4)

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `ActionType in "Add member to role,Add user,InteractiveLogon,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"`

| Content Item |
|:-------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):** `ActionType in "AdminSubmission,AdminSubmissionSubmitted,AttackSimUserSubmission,CallParticipantDetail,CallReported,ClickAllowed,ClickBlocked,ClickBlockedByTenantPolicy,Malware ZAP,Phish ZAP,Spam ZAP,SubmissionNotification,TeamsImpersonationDetected,UserSubmission"`<br>`ActionType == "Automated Remediation"`<br>`ActionType contains "AdminSubmission"`<br>`ActionType contains "AdminSubmissionTriage"`<br>`ActionType contains "Submission"`<br>`ActionType contains "UserSubmission"`<br>`ActionType contains "UserSubmissionTriage"`<br>`ActionType contains "ZAP"`<br>`ActionType has "ClickAllowed"`<br>`ActionType has "ClickBlocked"`<br>`ActionType has "Malware ZAP"`<br>`ActionType has "Phish ZAP"`<br>`ActionType has "Spam ZAP"`<br>`ActionType has "ZAP"`<br>`ActionType has_any "ClickAllowed"`<br>`ActionType has_any "ClickBlocked"`<br>`ActionType has_any "UrlErrorPage"`<br>`ActionType has_any "UrlScanInProgress"`<br>`ActionType startswith "AdminSubmission"`<br>`ActionType startswith "UserSubmission"`

| Content Item |
|:-------------|
| [Microsoft Defender for Office 365 Detections and Insights](../content/microsoft-defender-xdr-microsoft-defender-for-office-365-detections-and-insights-e39952df-ba60-50cf-80f6-76f7a2ebf57c-6e21dedc.md) |

**In solution [Microsoft Defender for Office 365](../solutions/microsoft-defender-for-office-365.md):** `ActionType in "AdminSubmission,AdminSubmissionSubmitted,AttackSimUserSubmission,CallParticipantDetail,CallReported,ClickAllowed,ClickBlocked,ClickBlockedByTenantPolicy,Malware ZAP,Phish ZAP,Spam ZAP,SubmissionNotification,TeamsImpersonationDetected,UserSubmission"`<br>`ActionType == "Automated Remediation"`<br>`ActionType contains "AdminSubmission"`<br>`ActionType contains "AdminSubmissionTriage"`<br>`ActionType contains "Submission"`<br>`ActionType contains "UserSubmission"`<br>`ActionType contains "UserSubmissionTriage"`<br>`ActionType contains "ZAP"`<br>`ActionType has "ClickAllowed"`<br>`ActionType has "ClickBlocked"`<br>`ActionType has "Malware ZAP"`<br>`ActionType has "Phish ZAP"`<br>`ActionType has "Spam ZAP"`<br>`ActionType has "ZAP"`<br>`ActionType has_any "ClickAllowed"`<br>`ActionType has_any "ClickBlocked"`<br>`ActionType has_any "UrlErrorPage"`<br>`ActionType has_any "UrlScanInProgress"`<br>`ActionType startswith "AdminSubmission"`<br>`ActionType startswith "UserSubmission"`

| Content Item |
|:-------------|
| [Microsoft Defender for Office 365 Detections and Insights - ISOC](../content/microsoft-defender-for-office-365-microsoft-defender-for-office-365-detections-and-insights-isoc-55a394cc-f0af-55c1-8ff2-ec483e3e68a3-128f10ae.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `ActionType in "Add member to role,Add user,InteractiveLogon,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"`<br>`ActivityType == "LogOn"`

| Content Item |
|:-------------|
| [Insider Risk Management](../content/microsoftpurviewinsiderriskmanagement-insider-risk-management-a64cd54c-4dbc-5796-854d-1516c9fe1892-0584c18a.md) |

## Selection Criteria Summary (51 criteria, 189 total references)

References by type: 0 connectors, 189 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ActionType == "UserSubmission"` | - | 34 | - | - | **34** |
| `ActionType == "AdminSubmissionSubmitted"` | - | 30 | - | - | **30** |
| `ActionType in "AdminSubmission,UserSubmission"` | - | 9 | - | - | **9** |
| `ActionType == "MailItemsAccessed"` | - | 8 | - | - | **8** |
| `ActionType == "FileMalwareDetected"` | - | 8 | - | - | **8** |
| `ActionType == "QuarantineReleaseMessage"` | - | 8 | - | - | **8** |
| `ActionType == "AdminSubmissionSubmitted"`<br>`ActionType contains "Submission"` | - | 8 | - | - | **8** |
| `ActionType in "AdminSubmission,Malware ZAP,Phish ZAP,UserSubmission"` | - | 4 | - | - | **4** |
| `ActionType == "CallParticipantDetail"` | - | 4 | - | - | **4** |
| `ActionType contains "AdminSubmission"` | - | 4 | - | - | **4** |
| `ActionType in "SubmissionNotification,UserSubmission"` | - | 4 | - | - | **4** |
| `ActionType in "AttackSimUserSubmission,UserSubmission"`<br>`ActionType contains "UserSubmission"` | - | 4 | - | - | **4** |
| `ActionType == "TeamsImpersonationDetected"` | - | 3 | - | - | **3** |
| `ActionType in "AdminSubmission,AdminSubmissionSubmitted,AttackSimUserSubmission,CallParticipantDetail,CallReported,ClickAllowed,ClickBlocked,ClickBlockedByTenantPolicy,Malware ZAP,Phish ZAP,Spam ZAP,SubmissionNotification,TeamsImpersonationDetected,UserSubmission"`<br>`ActionType == "Automated Remediation"`<br>`ActionType contains "AdminSubmission"`<br>`ActionType contains "AdminSubmissionTriage"`<br>`ActionType contains "Submission"`<br>`ActionType contains "UserSubmission"`<br>`ActionType contains "UserSubmissionTriage"`<br>`ActionType contains "ZAP"`<br>`ActionType has "ClickAllowed"`<br>`ActionType has "ClickBlocked"`<br>`ActionType has "Malware ZAP"`<br>`ActionType has "Phish ZAP"`<br>`ActionType has "Spam ZAP"`<br>`ActionType has "ZAP"`<br>`ActionType has_any "ClickAllowed"`<br>`ActionType has_any "ClickBlocked"`<br>`ActionType has_any "UrlErrorPage"`<br>`ActionType has_any "UrlScanInProgress"`<br>`ActionType startswith "AdminSubmission"`<br>`ActionType startswith "UserSubmission"` | - | 3 | - | - | **3** |
| `ActionType == "Set-AtpPolicyForO365"`<br>`Application == "Microsoft Exchange Online"` | - | 2 | - | - | **2** |
| `ActionType in "AdminSubmissionSubmitted,Malware ZAP,Phish ZAP,Redelivery"` | - | 2 | - | - | **2** |
| `ActionType == "AdminMailAccess"` | - | 2 | - | - | **2** |
| `ActionType contains "TenantAllowBlockListItems"` | - | 2 | - | - | **2** |
| `ActionType in "AdminSubmission,UserSubmission"`<br>`ActionType contains "ZAP"` | - | 2 | - | - | **2** |
| `ActionType == "New-TenantAllowBlockListItems"` | - | 2 | - | - | **2** |
| `ActionType in "Added users and/or groups to shared file/folder,Invited user to Dropbox`<br>`added them to shared file/folder"`<br>`Application == "Dropbox"`<br>`ObjectType == "File"` | - | 2 | - | - | **2** |
| `ActionType in "AddedToSecureLink,SecureLinkCreated"`<br>`Application in "Microsoft OneDrive for Business,Microsoft SharePoint Online"` | - | 2 | - | - | **2** |
| `ActionType contains "Set-InboxRule"` | - | 2 | - | - | **2** |
| `ActionType == "FileMalwareDetected"`<br>`UserAgent == "MS Scanner ATP"` | - | 2 | - | - | **2** |
| `ActionType == "ChatCreated"` | - | 2 | - | - | **2** |
| `ActionType in "AdminSubmissionTriage,UserSubmissionTriage"` | - | 2 | - | - | **2** |
| `ActionType == "AirInvestigationData"` | - | 2 | - | - | **2** |
| `ActionType == "ChatCreated"`<br>`Application == "Microsoft Teams"` | - | 2 | - | - | **2** |
| `ActionType contains "AdminSubmissionTriage"` | - | 2 | - | - | **2** |
| `ActionType in "MoveToDeletedItems,MovedToDeletedItems"` | - | 2 | - | - | **2** |
| `ActionType contains "UserSubmissionTriage"` | - | 2 | - | - | **2** |
| `ActionType == "TeamsAdminAction"` | - | 2 | - | - | **2** |
| `ActionType in "Add member to role,Add user,InteractiveLogon,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"` | - | 2 | - | - | **2** |
| `ActionType in "Add member to role,Add user,InteractiveLogon,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"`<br>`ActivityType == "LogOn"` | - | 2 | - | - | **2** |
| `ActionType in "Add member to role,Add service principal.,Add user,InteractiveLogon,LogonSuccess,RemoteInteractiveLogon,Reset user password,ResourceAccess,Sign-in,Update user"` | - | 2 | - | - | **2** |
| `ActionType in "Add owner to policy.,Add policy to service principal.,Add policy.,Delete policy.,Remove-CrossTenantAccessPolicy,Remove-LabelPolicy,Update authorization policy.,Update policy.,Write PolicyAssignments,Write PolicyExemptions"` | - | 1 | - | - | **1** |
| `ActionType == "MailItemsAccessed"`<br>`Application has "Exchange"` | - | 1 | - | - | **1** |
| `ActionType in "Set domain authentication.,Set federation settings on domain."` | - | 1 | - | - | **1** |
| `ActionType in "Add delegated permission grant.,Consent to application."` | - | 1 | - | - | **1** |
| `ActionType == "Update StsRefreshTokenValidFrom Timestamp."`<br>`RawEventData !has "Directorysync"` | - | 1 | - | - | **1** |
| `ActionType == "MailItemsAccessed"`<br>`RawEventData has "00000003-0000-0000-c000-000000000000"`<br>`RawEventData has "ClientAppId"` | - | 1 | - | - | **1** |
| `ActionType in "Add service principal credentials.,Update application - Certificates`<br>`secrets management"` | - | 1 | - | - | **1** |
| `ActionType in "Add service principal credentials.,Consent to application.,Update application - Certificates`<br>`secrets management"`<br>`Application == "Office 365"` | - | 1 | - | - | **1** |
| `ActionType in "Remove eligible member from role.,Remove member from role."`<br>`ApplicationId == "11161"` | - | 1 | - | - | **1** |
| `ActionType in "Add service principal credentials.,Add service principal.,Update application  Certificates`<br>`secrets management"` | - | 1 | - | - | **1** |
| `ActionType == "Add registered owner to device."` | - | 1 | - | - | **1** |
| `ActionType == "Update user."` | - | 1 | - | - | **1** |
| `ActionType in "Add service principal credentials.,Update application - Certificates`<br>`secrets management"`<br>`Application == "Office 365"` | - | 1 | - | - | **1** |
| `ActionType == "Add member to role."`<br>`Application == "Office 365"` | - | 1 | - | - | **1** |
| `ActionType in "MailItemsAccessed,New-InboxRule,Set-InboxRule,Set-Mailbox"` | - | 1 | - | - | **1** |
| `ActionType in "Register Microsoft.SecurityCopilot,Write Capacities"` | - | 1 | - | - | **1** |
| **Total** | **0** | **189** | **0** | **0** | **189** |

### ActionType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `UserSubmission` | - | 60 | - | - | **60** |
| `AdminSubmissionSubmitted` | - | 43 | - | - | **43** |
| `AdminSubmission` | - | 18 | - | - | **18** |
| `MailItemsAccessed` | - | 11 | - | - | **11** |
| `contains Submission` | - | 11 | - | - | **11** |
| `FileMalwareDetected` | - | 10 | - | - | **10** |
| `Malware ZAP` | - | 9 | - | - | **9** |
| `Phish ZAP` | - | 9 | - | - | **9** |
| `QuarantineReleaseMessage` | - | 8 | - | - | **8** |
| `CallParticipantDetail` | - | 7 | - | - | **7** |
| `contains AdminSubmission` | - | 7 | - | - | **7** |
| `SubmissionNotification` | - | 7 | - | - | **7** |
| `AttackSimUserSubmission` | - | 7 | - | - | **7** |
| `contains UserSubmission` | - | 7 | - | - | **7** |
| `TeamsImpersonationDetected` | - | 6 | - | - | **6** |
| `Add member to role` | - | 6 | - | - | **6** |
| `Add user` | - | 6 | - | - | **6** |
| `InteractiveLogon` | - | 6 | - | - | **6** |
| `RemoteInteractiveLogon` | - | 6 | - | - | **6** |
| `Reset user password` | - | 6 | - | - | **6** |
| `ResourceAccess` | - | 6 | - | - | **6** |
| `Sign-in` | - | 6 | - | - | **6** |
| `Update user` | - | 6 | - | - | **6** |
| `contains ZAP` | - | 5 | - | - | **5** |
| `contains AdminSubmissionTriage` | - | 5 | - | - | **5** |
| `contains UserSubmissionTriage` | - | 5 | - | - | **5** |
| `ChatCreated` | - | 4 | - | - | **4** |
| `Add service principal credentials.` | - | 4 | - | - | **4** |
| `Update application - Certificates` | - | 3 | - | - | **3** |
| `Add service principal.` | - | 3 | - | - | **3** |
| `CallReported` | - | 3 | - | - | **3** |
| `ClickAllowed` | - | 3 | - | - | **3** |
| `ClickBlocked` | - | 3 | - | - | **3** |
| `ClickBlockedByTenantPolicy` | - | 3 | - | - | **3** |
| `Spam ZAP` | - | 3 | - | - | **3** |
| `Automated Remediation` | - | 3 | - | - | **3** |
| `has ClickAllowed` | - | 3 | - | - | **3** |
| `has ClickBlocked` | - | 3 | - | - | **3** |
| `has Malware ZAP` | - | 3 | - | - | **3** |
| `has Phish ZAP` | - | 3 | - | - | **3** |
| `has Spam ZAP` | - | 3 | - | - | **3** |
| `has ZAP` | - | 3 | - | - | **3** |
| `has_any ClickAllowed` | - | 3 | - | - | **3** |
| `has_any ClickBlocked` | - | 3 | - | - | **3** |
| `has_any UrlErrorPage` | - | 3 | - | - | **3** |
| `has_any UrlScanInProgress` | - | 3 | - | - | **3** |
| `startswith AdminSubmission` | - | 3 | - | - | **3** |
| `startswith UserSubmission` | - | 3 | - | - | **3** |
| `Set-AtpPolicyForO365` | - | 2 | - | - | **2** |
| `Redelivery` | - | 2 | - | - | **2** |
| `AdminMailAccess` | - | 2 | - | - | **2** |
| `contains TenantAllowBlockListItems` | - | 2 | - | - | **2** |
| `New-TenantAllowBlockListItems` | - | 2 | - | - | **2** |
| `Added users and/or groups to shared file/folder` | - | 2 | - | - | **2** |
| `Invited user to Dropbox` | - | 2 | - | - | **2** |
| `AddedToSecureLink` | - | 2 | - | - | **2** |
| `SecureLinkCreated` | - | 2 | - | - | **2** |
| `contains Set-InboxRule` | - | 2 | - | - | **2** |
| `AdminSubmissionTriage` | - | 2 | - | - | **2** |
| `UserSubmissionTriage` | - | 2 | - | - | **2** |
| `AirInvestigationData` | - | 2 | - | - | **2** |
| `MoveToDeletedItems` | - | 2 | - | - | **2** |
| `MovedToDeletedItems` | - | 2 | - | - | **2** |
| `Consent to application.` | - | 2 | - | - | **2** |
| `TeamsAdminAction` | - | 2 | - | - | **2** |
| `LogonSuccess` | - | 2 | - | - | **2** |
| `Add owner to policy.` | - | 1 | - | - | **1** |
| `Add policy to service principal.` | - | 1 | - | - | **1** |
| `Add policy.` | - | 1 | - | - | **1** |
| `Delete policy.` | - | 1 | - | - | **1** |
| `Remove-CrossTenantAccessPolicy` | - | 1 | - | - | **1** |
| `Remove-LabelPolicy` | - | 1 | - | - | **1** |
| `Update authorization policy.` | - | 1 | - | - | **1** |
| `Update policy.` | - | 1 | - | - | **1** |
| `Write PolicyAssignments` | - | 1 | - | - | **1** |
| `Write PolicyExemptions` | - | 1 | - | - | **1** |
| `Set domain authentication.` | - | 1 | - | - | **1** |
| `Set federation settings on domain.` | - | 1 | - | - | **1** |
| `Add delegated permission grant.` | - | 1 | - | - | **1** |
| `Update StsRefreshTokenValidFrom Timestamp.` | - | 1 | - | - | **1** |
| `Remove eligible member from role.` | - | 1 | - | - | **1** |
| `Remove member from role.` | - | 1 | - | - | **1** |
| `Update application  Certificates` | - | 1 | - | - | **1** |
| `Add registered owner to device.` | - | 1 | - | - | **1** |
| `Update user.` | - | 1 | - | - | **1** |
| `Add member to role.` | - | 1 | - | - | **1** |
| `New-InboxRule` | - | 1 | - | - | **1** |
| `Set-InboxRule` | - | 1 | - | - | **1** |
| `Set-Mailbox` | - | 1 | - | - | **1** |
| `Register Microsoft.SecurityCopilot` | - | 1 | - | - | **1** |
| `Write Capacities` | - | 1 | - | - | **1** |

### ActivityType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `LogOn` | - | 2 | - | - | **2** |

### Application

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Office 365` | - | 3 | - | - | **3** |
| `Microsoft Exchange Online` | - | 2 | - | - | **2** |
| `Dropbox` | - | 2 | - | - | **2** |
| `Microsoft OneDrive for Business` | - | 2 | - | - | **2** |
| `Microsoft SharePoint Online` | - | 2 | - | - | **2** |
| `Microsoft Teams` | - | 2 | - | - | **2** |
| `has Exchange` | - | 1 | - | - | **1** |

### ApplicationId

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `11161` | - | 1 | - | - | **1** |

### ObjectType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `File` | - | 2 | - | - | **2** |

### RawEventData

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!has Directorysync` | - | 1 | - | - | **1** |
| `has 00000003-0000-0000-c000-000000000000` | - | 1 | - | - | **1** |
| `has ClientAppId` | - | 1 | - | - | **1** |

### UserAgent

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `MS Scanner ATP` | - | 2 | - | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

