# Microsoft 365 solution for Sentinel

*Solution: Microsoft 365*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Workbooks/Images/Logos/office365_logo.svg" alt="Microsoft 365 Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Application |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-23 |
| **Last Updated** | 2026-10-28 |
| **Solution Folder** | [Microsoft 365](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Microsoft%20365) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-office365) · Popularity: 🟢 High (85%) |

The Microsoft 365 solution for Microsoft Sentinel enables you to ingest operational logs from Microsoft 365 (formerly, Office 365) to gain insights into user and admin activity across your collaboration platforms such as Teams, SharePoint and Exchange.
  
  **Underlying Microsoft Technologies used:**

  This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

  a. [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Microsoft 365 (formerly, Office 365)](../connectors/office365.md)

## Tables Used

This solution uses **3 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`OfficeActivity`](../tables/officeactivity.md) | [Microsoft 365 (formerly, Office 365)](../connectors/office365.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`Operation`](../tables/operation.md) | - | Defender Workbook, Workbooks |
| [`SigninLogs`](../tables/signinlogs.md) | - | Hunting |

## Content Items

This solution includes **58 content item(s)** (57 in solution, 1 discovered 🔍):

| Content Type | Total | In Solution | Discovered |
|:-------------|------:|------------:|-----------:|
| Hunting Queries | 21 | 21 | - |
| Analytic Rules | 16 | 15 | 1 |
| Custom Detection | 15 | 15 | - |
| Workbooks | 3 | 3 | - |
| Defender Workbook | 3 | 3 | - |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Accessed files shared by temporary external user](../content/microsoft-365-accessed-files-shared-by-temporary-external-user-bff058b2-500e-4ae5-bb49-a5b1423cbd5b-0f3d0272.md) | Low | InitialAccess | [`OfficeActivity`](../tables/officeactivity.md) |
| [Exchange AuditLog Disabled](../content/microsoft-365-exchange-auditlog-disabled-194dd92e-d6e7-4249-85a5-273350a7f5ce-9595c198.md) | Medium | DefenseEvasion | [`OfficeActivity`](../tables/officeactivity.md) |
| [Exchange workflow MailItemsAccessed operation anomaly](../content/microsoft-365-exchange-workflow-mailitemsaccessed-operation-anomaly-b4ceb583-4c44-4555-8ecf-39f572e827ba-0035b923.md) | Medium | Collection | [`OfficeActivity`](../tables/officeactivity.md) |
| [External user added and removed in short timeframe](../content/microsoft-365-external-user-added-and-removed-in-short-timeframe-bff093b2-500e-4ae5-bb49-a5b1423cbd5b-5d676e58.md) | Low | Persistence | [`OfficeActivity`](../tables/officeactivity.md) |
| [Mail redirect via ExO transport rule](../content/microsoft-365-mail-redirect-via-exo-transport-rule-500415fb-bba7-4227-a08a-9857fb61b6a7-63b69125.md) | Medium | Collection, Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [Malicious Inbox Rule](../content/microsoft-365-malicious-inbox-rule-7b907bf7-77d4-41d0-a208-5643ff75bf9a-809a0fef.md) | Medium | Persistence, DefenseEvasion | [`OfficeActivity`](../tables/officeactivity.md) |
| [Multiple Teams deleted by a single user](../content/microsoft-365-multiple-teams-deleted-by-a-single-user-173f8699-6af5-484a-8b06-8c47ba89b380-fee08c77.md) | Low | Impact | [`OfficeActivity`](../tables/officeactivity.md) |
| [Multiple users email forwarded to same destination](../content/microsoft-365-multiple-users-email-forwarded-to-same-destination-871ba14c-88ef-48aa-ad38-810f26760ca3-2182889a.md) | Medium | Collection, Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [New executable via Office FileUploaded Operation](../content/microsoft-365-new-executable-via-office-fileuploaded-operation-d722831e-88f5-4e25-b106-4ef6e29f8c13-14098899.md) | Low | CommandAndControl, LateralMovement | [`OfficeActivity`](../tables/officeactivity.md) |
| [Office Policy Tampering](../content/microsoft-365-office-policy-tampering-fbd72eb8-087e-466b-bd54-1ca6ea08c6d3-dcc56d58.md) | Medium | Persistence, DefenseEvasion | [`OfficeActivity`](../tables/officeactivity.md) |
| [Office365 Sharepoint File transfer Folders above threshold](../content/microsoft-365-office365-sharepoint-file-transfer-folders-above-threshold-8a547285-801c-4290-aa2e-5e7e20ca157d-1211cb69.md) | Medium | Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [Office365 Sharepoint File transfer above threshold](../content/microsoft-365-office365-sharepoint-file-transfer-above-threshold-8b4f03e7-3460-4401-824d-e65a8dd464f0-55393788.md) | Medium | Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [Rare and potentially high-risk Office operations](../content/microsoft-365-rare-and-potentially-high-risk-office-operations-957cb240-f45d-4491-9ba5-93430a3c08be-0f639b30.md) | Low | Persistence, Collection | [`OfficeActivity`](../tables/officeactivity.md) |
| [SharePointFileOperation via devices with previously unseen user agents](../content/microsoft-365-sharepointfileoperation-via-devices-with-previously-unseen-user-agents-5dd76a87-9f87-4576-bab3-268b0e2b338b-ccd6f2dd.md) | Medium | Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [SharePointFileOperation via previously unseen IPs](../content/microsoft-365-sharepointfileoperation-via-previously-unseen-ips-4b11568b-3f5f-4ba1-80c8-7f1dc8390eb7-e94212cd.md) | Medium | Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |

#### Retired/Deprecated Rules

| Name | Status | Description |
|:-----|:-------|:------------|
| [Possible Forest Blizzard attempted credential harvesting - Sept 2020](../content/microsoft-365-possible-forest-blizzard-attempted-credential-harvesting-sept-2020-04384937-e927-4595-8f3c-89ff58ed231f-c339f23c.md) ⚠️ | Retired | This analytic rule is retired because IoCs are outdated. It is recommended to use Microsoft Entra ID Solution's Analytic rules instead to detect crede... |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Accessed files shared by temporary external user](../content/microsoft-365-accessed-files-shared-by-temporary-external-user-xdr-bff058b2-500e-4ae5-bb49-a5b1423cbd5b-60a69b87.md) | 'This detection identifies when an external user is added to a Team or Teams chat and shares a file ... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Exchange AuditLog Disabled](../content/microsoft-365-exchange-auditlog-disabled-xdr-194dd92e-d6e7-4249-85a5-273350a7f5ce-5c217363.md) | 'Identifies when the exchange audit logging has been disabled which may be an adversary attempt to e... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Exchange workflow MailItemsAccessed operation anomaly](../content/microsoft-365-exchange-workflow-mailitemsaccessed-operation-anomaly-xdr-b4ceb583-4c44-4555-8ecf-39f572e827ba-ab5a0b90.md) | 'Identifies anomalous increases in Exchange mail items accessed operations. The query leverages KQL ... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [External user added and removed in short timeframe](../content/microsoft-365-external-user-added-and-removed-in-short-timeframe-xdr-bff093b2-500e-4ae5-bb49-a5b1423cbd5b-00d198af.md) | 'This detection flags the occurrences of external user accounts that are added to a Team and then re... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Mail redirect via ExO transport rule](../content/microsoft-365-mail-redirect-via-exo-transport-rule-xdr-500415fb-bba7-4227-a08a-9857fb61b6a7-f09fcdd1.md) | 'Identifies when Exchange Online transport rule configured to forward emails. This could be an adver... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Malicious Inbox Rule](../content/microsoft-365-malicious-inbox-rule-xdr-7b907bf7-77d4-41d0-a208-5643ff75bf9a-0504f4e3.md) | 'Often times after the initial compromise the attackers create inbox rules to delete emails that con... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Multiple Teams deleted by a single user](../content/microsoft-365-multiple-teams-deleted-by-a-single-user-xdr-173f8699-6af5-484a-8b06-8c47ba89b380-09706141.md) | 'This detection flags the occurrences of deleting multiple teams within an hour. This data is a part... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Multiple users email forwarded to same destination](../content/microsoft-365-multiple-users-email-forwarded-to-same-destination-xdr-871ba14c-88ef-48aa-ad38-810f26760ca3-5b006369.md) | 'Identifies when multiple (more than one) users mailboxes are configured to forward to the same dest... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [New executable via Office FileUploaded Operation](../content/microsoft-365-new-executable-via-office-fileuploaded-operation-xdr-d722831e-88f5-4e25-b106-4ef6e29f8c13-9f9855b1.md) | 'Identifies when executable file types are uploaded to Office services such as SharePoint and OneDri... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Office Policy Tampering](../content/microsoft-365-office-policy-tampering-xdr-fbd72eb8-087e-466b-bd54-1ca6ea08c6d3-bdb6a5bb.md) | 'Identifies if any tampering is done to either auditlog, ATP Safelink, SafeAttachment, AntiPhish or ... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Office365 Sharepoint File transfer Folders above threshold](../content/microsoft-365-office365-sharepoint-file-transfer-folders-above-threshold-xdr-8a547285-801c-4290-aa2e-5e7e20ca157d-877b37b9.md) | 'Identifies Office365 Sharepoint File Transfers with distinct folder count above certain threshold i... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Office365 Sharepoint File transfer above threshold](../content/microsoft-365-office365-sharepoint-file-transfer-above-threshold-xdr-8b4f03e7-3460-4401-824d-e65a8dd464f0-136b931a.md) | 'Identifies Office365 Sharepoint File Transfers above certain threshold in a 15min time period. Plea... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [Rare and potentially high-risk Office operations](../content/microsoft-365-rare-and-potentially-high-risk-office-operations-xdr-957cb240-f45d-4491-9ba5-93430a3c08be-2c2a5ded.md) | 'Identifies Office operations that are typically rare and can provide capabilities useful to attacke... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [SharePointFileOperation via devices with previously unseen user agents](../content/microsoft-365-sharepointfileoperation-via-devices-with-previously-unseen-user-agents-xdr-5dd76a87-9f87-4576-bab3-268b0e2b338b-16fd927c.md) | 'Identifies anomalies if the number of documents uploaded or downloaded from device(s) associated wi... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |
| [SharePointFileOperation via previously unseen IPs](../content/microsoft-365-sharepointfileoperation-via-previously-unseen-ips-xdr-4b11568b-3f5f-4ba1-80c8-7f1dc8390eb7-380a86d4.md) | 'Identifies anomalies using user behavior by setting a threshold for significant changes in file upl... | [`OfficeActivity`](../tables/officeactivity.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Anomalous access to other users' mailboxes](../content/microsoft-365-anomalous-access-to-other-users'-mailboxes-271e8881-3044-4332-a5f4-42264c2e0315-9868f994.md) | Collection | [`OfficeActivity`](../tables/officeactivity.md) |
| [Bots added to multiple teams](../content/microsoft-365-bots-added-to-multiple-teams-9eb64924-ec8d-44d0-b1f2-10665150fb74-b469374c.md) | Persistence, Collection | [`OfficeActivity`](../tables/officeactivity.md) |
| [Exes with double file extension and access summary](../content/microsoft-365-exes-with-double-file-extension-and-access-summary-d12580c2-1474-4125-a8a3-553f50d91215-647a7b68.md) | DefenseEvasion | [`OfficeActivity`](../tables/officeactivity.md) |
| [External user added and removed in a short timeframe](../content/microsoft-365-external-user-added-and-removed-in-a-short-timeframe-119d9e1c-afcc-4d23-b239-cdb4e7bf851c-733c7514.md) | Persistence | [`OfficeActivity`](../tables/officeactivity.md) |
| [External user from a new organisation added to Teams](../content/microsoft-365-external-user-from-a-new-organisation-added-to-teams-6fce5baf-bfc2-4c56-a6b7-9c4733fc5a45-c611f8a9.md) | Persistence | [`OfficeActivity`](../tables/officeactivity.md) |
| [Files uploaded to teams and access summary](../content/microsoft-365-files-uploaded-to-teams-and-access-summary-90e198a9-efb6-4719-ad89-81b8e93633a7-969f9eb8.md) | InitialAccess, Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [Mail redirect via ExO transport rule](../content/microsoft-365-mail-redirect-via-exo-transport-rule-9891684a-1e3a-4546-9403-3439513cbc70-09a65cff.md) | Collection, Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [Multiple Teams deleted by a single user](../content/microsoft-365-multiple-teams-deleted-by-a-single-user-64990414-b015-4edf-bef0-343b741e68c5-4d5737ab.md) | Impact | [`OfficeActivity`](../tables/officeactivity.md) |
| [Multiple users email forwarded to same destination](../content/microsoft-365-multiple-users-email-forwarded-to-same-destination-a1551ae4-f61c-4bca-9c57-4d0d681db2e9-2e204a61.md) | Collection, Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [New Admin account activity seen which was not seen historically](../content/microsoft-365-new-admin-account-activity-seen-which-was-not-seen-historically-723c5f46-133f-4f1e-ada6-5c138f811d75-81219d98.md) | PrivilegeEscalation, Collection | [`OfficeActivity`](../tables/officeactivity.md) |
| [New Windows Reserved Filenames staged on Office file services](../content/microsoft-365-new-windows-reserved-filenames-staged-on-office-file-services-641ecd2d-27c9-4f05-8433-8205096b09fc-56b1939d.md) | CommandAndControl | [`OfficeActivity`](../tables/officeactivity.md) |
| [Non-owner mailbox login activity](../content/microsoft-365-non-owner-mailbox-login-activity-0a8f410d-38b5-4d75-90da-32b472b97230-5ba0724d.md) | Collection, Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [Office Mail Forwarding - Hunting Version](../content/microsoft-365-office-mail-forwarding-hunting-version-d49fc965-aef3-49f6-89ad-10cc4697eb5b-08bdc191.md) | Collection, Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [PowerShell or non-browser mailbox login activity](../content/microsoft-365-powershell-or-non-browser-mailbox-login-activity-49a4f65a-fe18-408e-afec-042fde93d3ce-d9f865de.md) | Execution, Persistence, Collection | [`OfficeActivity`](../tables/officeactivity.md) |
| [Previously unseen bot or application added to Teams](../content/microsoft-365-previously-unseen-bot-or-application-added-to-teams-bf76e508-9282-4cf1-9cc1-5c20c3dea2ee-9699a7e1.md) | Persistence, Collection | [`OfficeActivity`](../tables/officeactivity.md) |
| [SharePointFileOperation via clientIP with previously unseen user agents](../content/microsoft-365-sharepointfileoperation-via-clientip-with-previously-unseen-user-agents-e8ae1375-4640-430c-ae8e-2514d09c71eb-01381674.md) | Exfiltration | [`OfficeActivity`](../tables/officeactivity.md) |
| [SharePointFileOperation via devices with previously unseen user agents](../content/microsoft-365-sharepointfileoperation-via-devices-with-previously-unseen-user-agents-f2367171-1514-4c67-88ef-27434b6a1093-8d3d8113.md) | Exfiltration | [`OfficeActivity`](../tables/officeactivity.md)<br>[`SigninLogs`](../tables/signinlogs.md) |
| [SharePointFileOperation via previously unseen IPs](../content/microsoft-365-sharepointfileoperation-via-previously-unseen-ips-e3d24cfd-b2a1-4ba7-8f80-0360892f9d57-bf177f44.md) | Exfiltration | [`OfficeActivity`](../tables/officeactivity.md)<br>[`SigninLogs`](../tables/signinlogs.md) |
| [User added to Teams and immediately uploads file](../content/microsoft-365-user-added-to-teams-and-immediately-uploads-file-3d6d0c04-7337-40cf-ace6-c471d442356d-ae882f16.md) | InitialAccess | [`OfficeActivity`](../tables/officeactivity.md) |
| [User made Owner of multiple teams](../content/microsoft-365-user-made-owner-of-multiple-teams-558f15dd-3171-4b11-bf24-31c0610a20e0-775b29b2.md) | PrivilegeEscalation | [`OfficeActivity`](../tables/officeactivity.md) |
| [Windows Reserved Filenames staged on Office file services](../content/microsoft-365-windows-reserved-filenames-staged-on-office-file-services-61c28cd7-3139-4731-8ea7-2cbbeabb4684-b20eb95c.md) | CommandAndControl | [`OfficeActivity`](../tables/officeactivity.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Exchange Online](../content/microsoft-365-exchange-online-a0551a34.md) | Gain insights into Microsoft Exchange online by tracing and analyzing all Exchange operations and user activities. This workbook let you monitor user activit... | [`OfficeActivity`](../tables/officeactivity.md)<br>[`Operation`](../tables/operation.md) |
| [Office 365](../content/microsoft-365-office-365-910d090a.md) | Gain insights into Office 365 by tracing and analyzing all operations and activities. You can drill down into your SharePoint, OneDrive, and Exchange. This w... | [`OfficeActivity`](../tables/officeactivity.md)<br>[`Operation`](../tables/operation.md) |
| [SharePointAndOneDrive](../content/microsoft-365-sharepointandonedrive-f8028d14.md) | Gain insights into SharePoint and OneDrive by tracing and analyzing all operations and activities. You can view trends across user operation, find correlatio... | [`OfficeActivity`](../tables/officeactivity.md)<br>[`Operation`](../tables/operation.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Exchange Online](../content/microsoft-365-exchange-online-3fc2088e-d456-51f5-a736-1eec5e9d9ec0-740677c8.md) | - | [`OfficeActivity`](../tables/officeactivity.md) *(read)*<br>[`Operation`](../tables/operation.md) *(read)* |
| [Office 365](../content/microsoft-365-office-365-12cdd514-b80a-5b86-84be-96d1770503e4-134cb1d2.md) | - | [`OfficeActivity`](../tables/officeactivity.md) *(read)*<br>[`Operation`](../tables/operation.md) *(read)* |
| [SharePoint & OneDrive](../content/microsoft-365-sharepoint-&-onedrive-db284054-834a-5f59-bebf-e4e0cde1758d-c38c1d9b.md) | - | [`OfficeActivity`](../tables/officeactivity.md) *(read)*<br>[`Operation`](../tables/operation.md) *(read)* |

> ⚠️ Items marked with ⚠️ are not listed in the Solution JSON file. They were discovered by scanning the solution folder and may be legacy items, under development, or excluded from the official solution package.

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.2.2       | 25-10-2026                     | Added Defender XDR **Custom Detections** and **XDR Workbooks** for Sentinel to Defender XDR migration. |
| 3.0.5       | 04-02-2025                     | Updated **Analytic Rule** MailItemsAccessedTimeSeries.yaml    |
| 3.0.4       | 27-08-2024                     | Updated **Analytic Rule**  for Same names     |
| 3.0.3       | 12-06-2024                     | Updated **Analytic Rule**  for Bug Fixes ExternalUserAddedRemovedInTeams.yaml      |
| 3.0.2       | 09-05-2024					   | Updated **Analytic Rule** to get expected result and Entity Mapping exchange_auditlogdisabled.yaml	and fixed typo description in **Analytic Rules** ExternalUserAddedRemovedInTeams.yaml	   |
| 3.0.1       | 04-01-2024                     | Updated **Analytic Rules**, **Hunting Queries** and **Workbook** for Bug Fixes |
| 3.0.0       | 08-08-2023                     | Renamed **Data Connector** in the solution to Microsoft 365 (formerly, Office 365) so that the naming aligns in Content Hub and Data Connector gallery.<br/> Updated **Hunting Queries** to have descriptions that meet the 255 characters limit.      |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

