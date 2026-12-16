# GWorkspace_ReportsAPI_drive_CL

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

## Schema (33 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/GWorkspace_ReportsAPI_drive_CL.json)

| Column Name | Type |
|:------------|:-----|
| actor_email_s | string |
| actor_profileId_s | string |
| destination_folder_id_s | string |
| destination_folder_title_s | string |
| doc_id_s | string |
| doc_title_s | string |
| doc_type_s | string |
| etag_s | string |
| event_name_s | string |
| event_type_s | string |
| EventProduct | string |
| events_s | string |
| EventVendor | string |
| id_applicationName_s | string |
| id_customerId_s | string |
| id_time_t | datetime |
| id_uniqueQualifier_s | string |
| IPAddress | string |
| ishared_drive_id_s | string |
| kind_s | string |
| new_value_s | string |
| old_value_s | string |
| old_visibility_s | string |
| originating_app_id_s | string |
| owner_s | string |
| source_folder_id_s | string |
| source_folder_title_s | string |
| target_domain_s | string |
| target_user_s | string |
| team_drive_id_s | string |
| TimeGenerated | datetime |
| visibility_change_s | string |
| visibility_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [GoogleWorkspaceReports](../solutions/googleworkspacereports.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Google Workspace (G Suite)](../connectors/googleworkspacereportsapi.md) |  |

---

## Content Items Using This Table (35)

### Analytic Rules (10)

**In solution [GoogleWorkspaceReports](../solutions/googleworkspacereports.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [GWorkspace - API Access Granted](../content/googleworkspacereports-gworkspace-api-access-granted-c45a9804-5da8-11ec-bf63-0242ac130002-333bb900.md) |  |
| [GWorkspace - Admin permissions granted](../content/googleworkspacereports-gworkspace-admin-permissions-granted-03f25156-6172-11ec-90d6-0242ac120003-8b9cd6f1.md) |  |
| [GWorkspace - Alert events](../content/googleworkspacereports-gworkspace-alert-events-e369d246-5da8-11ec-bf63-0242ac130002-80adb373.md) |  |
| [GWorkspace - An Outbound Relay has been added to a G Suite Domain](../content/googleworkspacereports-gworkspace-an-outbound-relay-has-been-added-to-a-g-suite-domain-ead87cd6-5da7-11ec-bf63-0242ac130002-3aa2c162.md) |  |
| [GWorkspace - Multiple user agents for single source](../content/googleworkspacereports-gworkspace-multiple-user-agents-for-single-source-6ff0e16e-5999-11ec-bf63-0242ac130002-8d165429.md) |  |
| [GWorkspace - Possible brute force attack](../content/googleworkspacereports-gworkspace-possible-brute-force-attack-8f6cd9a4-5e57-11ec-bf63-0242ac130002-c5d8d00d.md) |  |
| [GWorkspace - Possible maldoc file name in Google drive](../content/googleworkspacereports-gworkspace-possible-maldoc-file-name-in-google-drive-d80d02a8-5da6-11ec-bf63-0242ac130002-cd813548.md) |  |
| [GWorkspace - Two-step authentification disabled for a user](../content/googleworkspacereports-gworkspace-two-step-authentification-disabled-for-a-user-c8cc02d0-5da6-11ec-bf63-0242ac130002-5aea9b56.md) |  |
| [GWorkspace - Unexpected OS update](../content/googleworkspacereports-gworkspace-unexpected-os-update-c02b0c8e-5da6-11ec-bf63-0242ac130002-b0fa8bff.md) |  |
| [GWorkspace - User access has been changed](../content/googleworkspacereports-gworkspace-user-access-has-been-changed-92fae638-5da8-11ec-bf63-0242ac130002-d415780d.md) |  |

### Defender Custom Detections (10)

**In solution [GoogleWorkspaceReports](../solutions/googleworkspacereports.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [GWorkspace - API Access Granted](../content/googleworkspacereports-gworkspace-api-access-granted-xdr-c45a9804-5da8-11ec-bf63-0242ac130002-3be17876.md) |  |
| [GWorkspace - Admin permissions granted](../content/googleworkspacereports-gworkspace-admin-permissions-granted-xdr-03f25156-6172-11ec-90d6-0242ac120003-f41f0207.md) |  |
| [GWorkspace - Alert events](../content/googleworkspacereports-gworkspace-alert-events-xdr-e369d246-5da8-11ec-bf63-0242ac130002-2226c283.md) |  |
| [GWorkspace - An Outbound Relay has been added to a G Suite Domain](../content/googleworkspacereports-gworkspace-an-outbound-relay-has-been-added-to-a-g-suite-domain-xdr-ead87cd6-5da7-11ec-bf63-0242ac130002-feebb8ea.md) |  |
| [GWorkspace - Multiple user agents for single source](../content/googleworkspacereports-gworkspace-multiple-user-agents-for-single-source-xdr-6ff0e16e-5999-11ec-bf63-0242ac130002-4f39f60e.md) |  |
| [GWorkspace - Possible brute force attack](../content/googleworkspacereports-gworkspace-possible-brute-force-attack-xdr-8f6cd9a4-5e57-11ec-bf63-0242ac130002-9b6d7fa3.md) |  |
| [GWorkspace - Possible maldoc file name in Google drive](../content/googleworkspacereports-gworkspace-possible-maldoc-file-name-in-google-drive-xdr-d80d02a8-5da6-11ec-bf63-0242ac130002-e5481ae4.md) |  |
| [GWorkspace - Two-step authentification disabled for a user](../content/googleworkspacereports-gworkspace-two-step-authentification-disabled-for-a-user-xdr-c8cc02d0-5da6-11ec-bf63-0242ac130002-91544177.md) |  |
| [GWorkspace - Unexpected OS update](../content/googleworkspacereports-gworkspace-unexpected-os-update-xdr-c02b0c8e-5da6-11ec-bf63-0242ac130002-e1d1f541.md) |  |
| [GWorkspace - User access has been changed](../content/googleworkspacereports-gworkspace-user-access-has-been-changed-xdr-92fae638-5da8-11ec-bf63-0242ac130002-603a483c.md) |  |

### Hunting Queries (14)

**In solution [GoogleWorkspaceReports](../solutions/googleworkspacereports.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [GWorkspace - Document Copied from Share Drive to Private Drive](../content/googleworkspacereports-gworkspace-document-copied-from-share-drive-to-private-drive-69e8a40f-6508-4f43-8eef-2f78ad6174df-0174362a.md) |  |
| [GWorkspace - Document shared externally](../content/googleworkspacereports-gworkspace-document-shared-externally-00d743e2-5dac-11ec-bf63-0242ac130002-a98aa9d1.md) |  |
| [GWorkspace - Document shared publicy in web](../content/googleworkspacereports-gworkspace-document-shared-publicy-in-web-e37c86ea-5dab-11ec-bf63-0242ac130002-99cd7239.md) |  |
| [GWorkspace - Document shared publicy with link](../content/googleworkspacereports-gworkspace-document-shared-publicy-with-link-c7c65c78-5dab-11ec-bf63-0242ac130002-0fdc40e9.md) |  |
| [GWorkspace - License Revoke and Assignment to User](../content/googleworkspacereports-gworkspace-license-revoke-and-assignment-to-user-b1235ce0-06a0-446b-baad-852874f57bd4-cc080246.md) |  |
| [GWorkspace - Multi IP addresses by user](../content/googleworkspacereports-gworkspace-multi-ip-addresses-by-user-bb6bf88e-5dab-11ec-bf63-0242ac130002-a6582e26.md) |  |
| [GWorkspace - Possible SCAM/SPAM or Phishing via Calendar](../content/googleworkspacereports-gworkspace-possible-scam-spam-or-phishing-via-calendar-29ce9d14-5dab-11ec-bf63-0242ac130002-697b529a.md) |  |
| [GWorkspace - Rare document types by users](../content/googleworkspacereports-gworkspace-rare-document-types-by-users-0b20d206-5dab-11ec-bf63-0242ac130002-44fbad2a.md) |  |
| [GWorkspace - Shared private document](../content/googleworkspacereports-gworkspace-shared-private-document-2da2122e-5da9-11ec-bf63-0242ac130002-2bc65996.md) |  |
| [GWorkspace - Suspended users](../content/googleworkspacereports-gworkspace-suspended-users-26cea052-5da9-11ec-bf63-0242ac130002-6c4c92c6.md) |  |
| [GWorkspace - Uncommon user agent strings](../content/googleworkspacereports-gworkspace-uncommon-user-agent-strings-1efb71b6-5da9-11ec-bf63-0242ac130002-66b8775f.md) |  |
| [GWorkspace - Unknown login type](../content/googleworkspacereports-gworkspace-unknown-login-type-05189314-5e58-11ec-bf63-0242ac130002-b588e2da.md) |  |
| [GWorkspace - User reported calendar invite as spam](../content/googleworkspacereports-gworkspace-user-reported-calendar-invite-as-spam-181bda98-5da9-11ec-bf63-0242ac130002-91c2be7a.md) |  |
| [GWorkspace - Users with several devices](../content/googleworkspacereports-gworkspace-users-with-several-devices-1087fb40-5da9-11ec-bf63-0242ac130002-691cd7c6.md) |  |

### Workbooks (1)

**In solution [GoogleWorkspaceReports](../solutions/googleworkspacereports.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [GoogleWorkspace](../content/googleworkspacereports-googleworkspace-6948e392.md) |  |

## Parsers Using This Table (2)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimFileEventGoogleWorkspace](../asim/asimfileeventgoogleworkspace.md) | FileEvent | Google Workspace |  |

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [GWorkspaceActivityReports](../parsers/gworkspaceactivityreports.md) | [GoogleWorkspaceReports](../solutions/googleworkspacereports.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

