# BoxEvents_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (72 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/BoxEvents_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| accessible_by_id_s | string |
| accessible_by_login_s | string |
| accessible_by_name_s | string |
| accessible_by_type_s | string |
| action_by_id_s | string |
| action_by_login_s | string |
| action_by_name_s | string |
| action_by_type_s | string |
| additional_details_access_token_identifier_s | string |
| additional_details_advancedFolderSettings_newOwnerOnlyInvite_b | bool |
| additional_details_advancedFolderSettings_oldOwnerOnlyInvite_b | bool |
| additional_details_annotation_id_d | real |
| additional_details_collab_id_s | string |
| additional_details_comment_id_d | real |
| additional_details_ekm_id_g | string |
| additional_details_group_id_s | string |
| additional_details_group_name_s | string |
| additional_details_is_performed_by_admin_b | bool |
| additional_details_message_s | string |
| additional_details_metadata_operationParams_s | string |
| additional_details_metadata_type_s | string |
| additional_details_role_s | string |
| additional_details_service_id_s | string |
| additional_details_service_name_s | string |
| additional_details_shared_link_id_s | string |
| additional_details_size_d | real |
| additional_details_task_assignment_assigned_to_id_d | real |
| additional_details_task_assignment_assigned_to_login_s | string |
| additional_details_task_assignment_message_s | string |
| additional_details_task_assignment_status_s | string |
| additional_details_task_created_by_id_d | real |
| additional_details_task_created_by_login_s | string |
| additional_details_task_due_at_t | datetime |
| additional_details_task_id_d | real |
| additional_details_task_message_s | string |
| additional_details_type_s | string |
| additional_details_version_id_s | string |
| created_at_t | datetime |
| created_by_id_s | string |
| created_by_login_s | string |
| created_by_name_s | string |
| created_by_type_s | string |
| event_id_g | string |
| event_type_s | string |
| ip_address_s | string |
| source_file_id_s | string |
| source_file_name_s | string |
| source_folder_id_s | string |
| source_folder_name_s | string |
| source_id_s | string |
| source_item_id_s | string |
| source_item_name_g | string |
| source_item_name_s | string |
| source_item_type_s | string |
| source_login_s | string |
| source_name_s | string |
| source_owned_by_id_s | string |
| source_owned_by_login_s | string |
| source_owned_by_name_s | string |
| source_owned_by_type_s | string |
| source_parent_id_s | string |
| source_parent_name_g | string |
| source_parent_name_s | string |
| source_parent_type_s | string |
| source_type_s | string |
| source_user_email_s | string |
| source_user_id_s | string |
| source_user_name_s | string |
| TimeGenerated | datetime |
| Type | string |
| type_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Box](../solutions/box.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Box Events (using Azure Function)](../connectors/boxdataconnector.md) |  |

---

## Content Items Using This Table (21)

### Analytic Rules (10)

**In solution [Box](../solutions/box.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Box - Abnormal user activity](../content/box-box-abnormal-user-activity-1139230c-cf10-45db-b616-fed0d1415c05-778df172.md) |  |
| [Box - Executable file in folder](../content/box-box-executable-file-in-folder-b91ec98d-5747-45c8-b2f6-a07bf47068f0-524e216a.md) |  |
| [Box - File containing sensitive data](../content/box-box-file-containing-sensitive-data-266746ae-5eaf-4068-a980-5d630f435c46-bb951f6a.md) |  |
| [Box - Forbidden file type downloaded](../content/box-box-forbidden-file-type-downloaded-8889e69c-2161-412a-94a6-76c1b2d9daa7-190c2323.md) |  |
| [Box - Inactive user login](../content/box-box-inactive-user-login-edbf38d7-e170-4af2-ad50-1a05b374611b-ede0d64c.md) |  |
| [Box - Item shared to external entity](../content/box-box-item-shared-to-external-entity-3b803560-f8a6-4db4-89cb-617d89724ba1-77c468b4.md) |  |
| [Box - Many items deleted by user](../content/box-box-many-items-deleted-by-user-1b212329-6f2c-46ca-9071-de3464f3d88d-af060c46.md) |  |
| [Box - New external user](../content/box-box-new-external-user-fd36ac88-cd92-4137-aa23-37a3648621fa-96cd22de.md) |  |
| [Box - User logged in as admin](../content/box-box-user-logged-in-as-admin-b2197d7f-4731-483c-89de-d48606b872da-6058ec71.md) |  |
| [Box - User role changed to owner](../content/box-box-user-role-changed-to-owner-174c31c9-22ec-42e5-8226-814391c08200-4e0da2af.md) |  |

### Hunting Queries (10)

**In solution [Box](../solutions/box.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Box - Deleted users](../content/box-box-deleted-users-4b4a1802-8fcc-4eeb-9ccd-b5bb16f4b64b-640b3c89.md) |  |
| [Box - Downloaded data volume per user](../content/box-box-downloaded-data-volume-per-user-47e0a82d-fd66-4d6e-a64a-ac377f136426-48750ae0.md) |  |
| [Box - IP list for admin users](../content/box-box-ip-list-for-admin-users-949aec39-304d-4fba-94b3-15337d05e3f1-35a7f33f.md) |  |
| [Box - Inactive admin users](../content/box-box-inactive-admin-users-d8ef8d5c-97f3-4552-afca-75d44339fa8f-5119ae4c.md) |  |
| [Box - Inactive users](../content/box-box-inactive-users-c0a4169e-c713-484b-95a9-d8f437b52d66-db4d3cd3.md) |  |
| [Box - New users](../content/box-box-new-users-c8e19aa5-3424-4b90-8594-79ee4613f429-1fc18e56.md) |  |
| [Box - New users](../content/box-box-new-users-5ff08015-2d1e-4c2b-862f-2759e6132d0e-618b766e.md) |  |
| [Box - Suspicious or sensitive files](../content/box-box-suspicious-or-sensitive-files-6b91dda7-d9c5-4197-9dea-0c41f7c55176-6026681b.md) |  |
| [Box - Uploaded data volume per user](../content/box-box-uploaded-data-volume-per-user-484f9c1c-a8d6-4a78-b526-d38958ade100-a4aab1ac.md) |  |
| [Box - Users with owner permissions](../content/box-box-users-with-owner-permissions-09fee766-d5ba-4e8c-8e9e-363915aee1f4-c5ab842d.md) |  |

### Workbooks (1)

**In solution [Box](../solutions/box.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Box](../content/box-box-c7528016.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [BoxEvents](../parsers/boxevents.md) | [Box](../solutions/box.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

