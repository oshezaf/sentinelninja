# SlackAudit_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (30 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/SlackAudit_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| action_description_s | string |
| action_s | string |
| actor_type_s | string |
| actor_user_email_s | string |
| actor_user_id_s | string |
| actor_user_name_s | string |
| actor_user_team_s | string |
| Computer | string |
| context_ip_address_s | string |
| context_location_domain_s | string |
| context_location_id_s | string |
| context_location_name_s | string |
| context_location_type_s | string |
| context_session_id_d | real |
| context_ua_s | string |
| date_create_d | real |
| entity_file_filetype_s | string |
| entity_file_id_s | string |
| entity_file_name_s | string |
| entity_file_title_s | string |
| entity_type_s | string |
| id_g | string |
| ManagementGroupName | string |
| MG | string |
| RawData | string |
| SourceSystem | string |
| TenantId | string |
| TimeGenerated | datetime |
| Type | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [SlackAudit](../solutions/slackaudit.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Slack Audit](../connectors/slackauditapi.md) |  |

---

## Content Items Using This Table (30)

### Analytic Rules (9)

**In solution [SlackAudit](../solutions/slackaudit.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [SlackAudit - Empty User Agent](../content/slackaudit-slackaudit-empty-user-agent-04528635-a5f1-438b-ab74-21ca7bc3aa32-dc53a71b.md) |  |
| [SlackAudit - Multiple archived files uploaded in short period of time](../content/slackaudit-slackaudit-multiple-archived-files-uploaded-in-short-period-of-time-3db0cb83-5fa4-4310-a8a0-d8d66183f0bd-21e5a2f1.md) |  |
| [SlackAudit - Multiple failed logins for user](../content/slackaudit-slackaudit-multiple-failed-logins-for-user-93a91c37-032c-4380-847c-957c001957ad-b5073227.md) |  |
| [SlackAudit - Public link created for file which can contain sensitive information.](../content/slackaudit-slackaudit-public-link-created-for-file-which-can-contain-sensitive-information.-279316e8-8965-47d2-9788-b94dc352c853-de99164f.md) |  |
| [SlackAudit - Suspicious file downloaded.](../content/slackaudit-slackaudit-suspicious-file-downloaded.-132b98a5-07e9-401a-9b6f-453e52a53979-c4dde0cb.md) |  |
| [SlackAudit - Unknown User Agent](../content/slackaudit-slackaudit-unknown-user-agent-3b11f06e-4afd-4ae6-8477-c61136619ac8-6974a0f1.md) |  |
| [SlackAudit - User email linked to account changed.](../content/slackaudit-slackaudit-user-email-linked-to-account-changed.-9d85feb3-7f54-4181-b143-68abb1a86823-d563d143.md) |  |
| [SlackAudit - User login after deactivated.](../content/slackaudit-slackaudit-user-login-after-deactivated.-e6e99dcb-4dff-48d2-8012-206ca166b36b-e5724d2b.md) |  |
| [SlackAudit - User role changed to admin or owner](../content/slackaudit-slackaudit-user-role-changed-to-admin-or-owner-be6c5fc9-2ac3-43e6-8fb0-cb139e04e43e-2ec5dec7.md) |  |

### Defender Custom Detections (9)

**In solution [SlackAudit](../solutions/slackaudit.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [SlackAudit - Empty User Agent](../content/slackaudit-slackaudit-empty-user-agent-xdr-04528635-a5f1-438b-ab74-21ca7bc3aa32-8752d6ad.md) |  |
| [SlackAudit - Multiple archived files uploaded in short period of time](../content/slackaudit-slackaudit-multiple-archived-files-uploaded-in-short-period-of-time-xdr-3db0cb83-5fa4-4310-a8a0-d8d66183f0bd-33088e9e.md) |  |
| [SlackAudit - Multiple failed logins for user](../content/slackaudit-slackaudit-multiple-failed-logins-for-user-xdr-93a91c37-032c-4380-847c-957c001957ad-1dae1ac3.md) |  |
| [SlackAudit - Public link created for file which can contain sensitive information.](../content/slackaudit-slackaudit-public-link-created-for-file-which-can-contain-sensitive-information.-xdr-279316e8-8965-47d2-9788-b94dc352c853-4f186035.md) |  |
| [SlackAudit - Suspicious file downloaded.](../content/slackaudit-slackaudit-suspicious-file-downloaded.-xdr-132b98a5-07e9-401a-9b6f-453e52a53979-15a40b73.md) |  |
| [SlackAudit - Unknown User Agent](../content/slackaudit-slackaudit-unknown-user-agent-xdr-3b11f06e-4afd-4ae6-8477-c61136619ac8-5fbd219b.md) |  |
| [SlackAudit - User email linked to account changed.](../content/slackaudit-slackaudit-user-email-linked-to-account-changed.-xdr-9d85feb3-7f54-4181-b143-68abb1a86823-a1435208.md) |  |
| [SlackAudit - User login after deactivated.](../content/slackaudit-slackaudit-user-login-after-deactivated.-xdr-e6e99dcb-4dff-48d2-8012-206ca166b36b-921ac586.md) |  |
| [SlackAudit - User role changed to admin or owner](../content/slackaudit-slackaudit-user-role-changed-to-admin-or-owner-xdr-be6c5fc9-2ac3-43e6-8fb0-cb139e04e43e-e0d64715.md) |  |

### Hunting Queries (10)

**In solution [SlackAudit](../solutions/slackaudit.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [SlackAudit - Applications installed](../content/slackaudit-slackaudit-applications-installed-cefd7f18-9359-4a99-bd18-965983bb724d-453a5c0c.md) |  |
| [SlackAudit - Deactivated users](../content/slackaudit-slackaudit-deactivated-users-f2b2cd0d-6190-44aa-8e0e-265de45ee379-fbc0a693.md) |  |
| [SlackAudit - Downloaded files stats](../content/slackaudit-slackaudit-downloaded-files-stats-7865b00c-26c8-46db-9422-bb9e4ee696ac-6f7c397c.md) |  |
| [SlackAudit - Failed logins with unknown username](../content/slackaudit-slackaudit-failed-logins-with-unknown-username-b62b5a97-41e5-47cb-9b90-aa079f65f0c0-6f1116d0.md) |  |
| [SlackAudit - New User created](../content/slackaudit-slackaudit-new-user-created-d65400c2-50a3-46cc-b3e6-1cb72b953e72-63039815.md) |  |
| [SlackAudit - Suspicious files downloaded](../content/slackaudit-slackaudit-suspicious-files-downloaded-31e54776-f2db-4465-b951-410880e009ad-6895491d.md) |  |
| [SlackAudit - Uploaded files stats](../content/slackaudit-slackaudit-uploaded-files-stats-aa9bc100-012a-4348-820d-06606fc11299-ca14633c.md) |  |
| [SlackAudit - User Permission Changed](../content/slackaudit-slackaudit-user-permission-changed-7adbe474-debf-47c2-9d76-49efd4d2953b-dd08ba0e.md) |  |
| [SlackAudit - User logins by IP](../content/slackaudit-slackaudit-user-logins-by-ip-85850974-acbf-47bd-a635-4e3511b553c0-d29da94a.md) |  |
| [SlackAudit - Users joined channels without invites](../content/slackaudit-slackaudit-users-joined-channels-without-invites-ef815b70-e6f6-427b-ac9f-56d73472c4c3-40b271cd.md) |  |

### Workbooks (1)

**In solution [SlackAudit](../solutions/slackaudit.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SlackAudit](../content/slackaudit-slackaudit-1483bfeb.md) |  |

### Defender Workbooks (1)

**In solution [SlackAudit](../solutions/slackaudit.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [SlackAudit](../content/slackaudit-slackaudit-1f30fdae-d5fe-5c30-b13d-897d762e0a06-d2886b09.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [SlackAudit](../parsers/slackaudit.md) | [SlackAudit](../solutions/slackaudit.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

