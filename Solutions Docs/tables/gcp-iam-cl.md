# GCP_IAM_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Category** | GCP |
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (77 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/GCP_IAM_CL.json)

| Column Name | Type |
|:------------|:-----|
| insert_id_s | string |
| log_name_s | string |
| payload__type_s | string |
| payload_authenticationInfo_principalEmail_s | string |
| payload_authenticationInfo_principalSubject_s | string |
| payload_authorizationInfo_s | string |
| payload_methodName_s | string |
| payload_request__type_s | string |
| payload_request_account_id_s | string |
| payload_request_full_resource_name_s | string |
| payload_request_key_types_s | string |
| payload_request_name_s | string |
| payload_request_options_requested_policy_version_d | real |
| payload_request_page_size_d | real |
| payload_request_page_token_s | string |
| payload_request_parent_s | string |
| payload_request_policy_auditConfigs_s | string |
| payload_request_policy_bindings_s | string |
| payload_request_policy_etag_s | string |
| payload_request_private_key_type_d | real |
| payload_request_remove_deleted_service_accounts_b | bool |
| payload_request_resource_s | string |
| payload_request_role_description_s | string |
| payload_request_role_id_s | string |
| payload_request_role_included_permissions_s | string |
| payload_request_role_title_s | string |
| payload_request_service_account_description_s | string |
| payload_request_service_account_display_name_s | string |
| payload_request_show_deleted_b | bool |
| payload_request_skip_visibility_check_b | bool |
| payload_request_update_mask_paths_s | string |
| payload_request_view_d | real |
| payload_requestMetadata_callerIp_s | string |
| payload_requestMetadata_callerSuppliedUserAgent_s | string |
| payload_requestMetadata_requestAttributes_time_s | string |
| payload_resourceName_s | string |
| payload_response__type_s | string |
| payload_response_auditConfigs_s | string |
| payload_response_bindings_s | string |
| payload_response_description_s | string |
| payload_response_display_name_s | string |
| payload_response_email_s | string |
| payload_response_etag_s | string |
| payload_response_group_name_s | string |
| payload_response_group_title_s | string |
| payload_response_included_permissions_s | string |
| payload_response_key_algorithm_d | real |
| payload_response_key_origin_d | real |
| payload_response_key_type_d | real |
| payload_response_name_s | string |
| payload_response_oauth2_client_id_s | string |
| payload_response_private_key_type_d | real |
| payload_response_project_id_s | string |
| payload_response_title_s | string |
| payload_response_unique_id_s | string |
| payload_response_valid_after_time_seconds_d | real |
| payload_response_valid_before_time_seconds_d | real |
| payload_serviceData__type_s | string |
| payload_serviceData_permissionDelta_addedPermissions_s | string |
| payload_serviceData_permissionDelta_removedPermissions_s | string |
| payload_serviceData_policyDelta_bindingDeltas_s | string |
| payload_serviceName_s | string |
| payload_status_code_d | real |
| payload_status_message_s | string |
| resource_labels_email_id_s | string |
| resource_labels_location_s | string |
| resource_labels_method_s | string |
| resource_labels_project_id_s | string |
| resource_labels_role_name_s | string |
| resource_labels_service_s | string |
| resource_labels_topic_id_s | string |
| resource_labels_unique_id_s | string |
| resource_labels_version_s | string |
| resource_type_s | string |
| severity_s | string |
| TimeGenerated | datetime |
| timestamp_t | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (6)

This table is used by the following solutions:

- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [GoogleCloudPlatformIAM](../solutions/googlecloudplatformiam.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [ThreatAnalysis&Response](../solutions/threatanalysis&response.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Google Cloud Platform IAM](../connectors/gcpiamdataconnector.md) |  |

---

## Content Items Using This Table (44)

### Analytic Rules (10)

**In solution [GoogleCloudPlatformIAM](../solutions/googlecloudplatformiam.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [GCP IAM - Disable Data Access Logging](../content/googlecloudplatformiam-gcp-iam-disable-data-access-logging-2530a631-9605-404d-ae58-58ef1f91b17c-b5c24a62.md) |  |
| [GCP IAM - Empty user agent](../content/googlecloudplatformiam-gcp-iam-empty-user-agent-9e0d8632-d33d-4075-979e-c972674f77b3-a16b7078.md) |  |
| [GCP IAM - High privileged role added to service account](../content/googlecloudplatformiam-gcp-iam-high-privileged-role-added-to-service-account-86112c4b-2535-4178-aa0e-ed9e32e3f054-e62bc201.md) |  |
| [GCP IAM - New Authentication Token for Service Account](../content/googlecloudplatformiam-gcp-iam-new-authentication-token-for-service-account-80e4db30-5636-4fbd-8816-24c3ded8d243-45af187b.md) |  |
| [GCP IAM - New Service Account](../content/googlecloudplatformiam-gcp-iam-new-service-account-a768aa52-453e-4e3e-80c2-62928d2e2f56-903c98c3.md) |  |
| [GCP IAM - New Service Account Key](../content/googlecloudplatformiam-gcp-iam-new-service-account-key-fc135860-8773-4ead-b5be-9789af1ff8ff-ddbcaf48.md) |  |
| [GCP IAM - Privileges Enumeration](../content/googlecloudplatformiam-gcp-iam-privileges-enumeration-52d88912-fa8b-4db2-b247-ee9225e41e8f-7998e5d2.md) |  |
| [GCP IAM - Publicly exposed storage bucket](../content/googlecloudplatformiam-gcp-iam-publicly-exposed-storage-bucket-4a433846-4b05-4a27-99d7-92093feded79-7f5ffaae.md) |  |
| [GCP IAM - Service Account Enumeration](../content/googlecloudplatformiam-gcp-iam-service-account-enumeration-50e0437e-912d-4cd0-ac19-fef0aebdd3d7-5d27b7f1.md) |  |
| [GCP IAM - Service Account Keys Enumeration](../content/googlecloudplatformiam-gcp-iam-service-account-keys-enumeration-7ad3cfed-18c0-44af-9e9d-9fb5472a2321-1e046e4f.md) |  |

### Defender Custom Detections (10)

**In solution [GoogleCloudPlatformIAM](../solutions/googlecloudplatformiam.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [GCP IAM - Disable Data Access Logging](../content/googlecloudplatformiam-gcp-iam-disable-data-access-logging-xdr-2530a631-9605-404d-ae58-58ef1f91b17c-f6759c23.md) |  |
| [GCP IAM - Empty user agent](../content/googlecloudplatformiam-gcp-iam-empty-user-agent-xdr-9e0d8632-d33d-4075-979e-c972674f77b3-831cef44.md) |  |
| [GCP IAM - High privileged role added to service account](../content/googlecloudplatformiam-gcp-iam-high-privileged-role-added-to-service-account-xdr-86112c4b-2535-4178-aa0e-ed9e32e3f054-88fa3b11.md) |  |
| [GCP IAM - New Authentication Token for Service Account](../content/googlecloudplatformiam-gcp-iam-new-authentication-token-for-service-account-xdr-80e4db30-5636-4fbd-8816-24c3ded8d243-1cc7422e.md) |  |
| [GCP IAM - New Service Account](../content/googlecloudplatformiam-gcp-iam-new-service-account-xdr-a768aa52-453e-4e3e-80c2-62928d2e2f56-dce70a2a.md) |  |
| [GCP IAM - New Service Account Key](../content/googlecloudplatformiam-gcp-iam-new-service-account-key-xdr-fc135860-8773-4ead-b5be-9789af1ff8ff-48346734.md) |  |
| [GCP IAM - Privileges Enumeration](../content/googlecloudplatformiam-gcp-iam-privileges-enumeration-xdr-52d88912-fa8b-4db2-b247-ee9225e41e8f-8078e6ce.md) |  |
| [GCP IAM - Publicly exposed storage bucket](../content/googlecloudplatformiam-gcp-iam-publicly-exposed-storage-bucket-xdr-4a433846-4b05-4a27-99d7-92093feded79-34620c55.md) |  |
| [GCP IAM - Service Account Enumeration](../content/googlecloudplatformiam-gcp-iam-service-account-enumeration-xdr-50e0437e-912d-4cd0-ac19-fef0aebdd3d7-d54b47f0.md) |  |
| [GCP IAM - Service Account Keys Enumeration](../content/googlecloudplatformiam-gcp-iam-service-account-keys-enumeration-xdr-7ad3cfed-18c0-44af-9e9d-9fb5472a2321-aa710826.md) |  |

### Hunting Queries (10)

**In solution [GoogleCloudPlatformIAM](../solutions/googlecloudplatformiam.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [GCP IAM - Changed roles](../content/googlecloudplatformiam-gcp-iam-changed-roles-0ab42aac-2c86-443c-80fa-ef8cdd0d997e-d2250be5.md) |  |
| [GCP IAM - Deleted service accounts](../content/googlecloudplatformiam-gcp-iam-deleted-service-accounts-b758750b-18e8-4aec-a831-c9a1a312d314-9ce24ba0.md) |  |
| [GCP IAM - Disabled service accounts](../content/googlecloudplatformiam-gcp-iam-disabled-service-accounts-f228b2ca-3604-475a-8bd1-33b6c5dbcd3d-71041e65.md) |  |
| [GCP IAM - New custom roles](../content/googlecloudplatformiam-gcp-iam-new-custom-roles-e9accd25-ecff-4076-b2da-3102bf95bec5-1b828f0f.md) |  |
| [GCP IAM - New service account keys](../content/googlecloudplatformiam-gcp-iam-new-service-account-keys-33bf838b-a85e-4051-8646-07f4e47ee4ea-d2e0206e.md) |  |
| [GCP IAM - New service accounts](../content/googlecloudplatformiam-gcp-iam-new-service-accounts-52518413-437b-4f79-86d3-28c8c1fafb66-85c410bc.md) |  |
| [GCP IAM - Rare IAM actions](../content/googlecloudplatformiam-gcp-iam-rare-iam-actions-85e64fe8-aeed-4021-85de-fdf539917ca1-dee16ec6.md) |  |
| [GCP IAM - Rare user agent](../content/googlecloudplatformiam-gcp-iam-rare-user-agent-ee96562f-cb40-42fd-80d6-dce38cb38f5c-c76775d3.md) |  |
| [GCP IAM - Top service accounts by failed actions](../content/googlecloudplatformiam-gcp-iam-top-service-accounts-by-failed-actions-27234847-8d3f-4d33-a3ef-5d3ec2575154-690da1f5.md) |  |
| [GCP IAM - Top source IP addresses with failed actions](../content/googlecloudplatformiam-gcp-iam-top-source-ip-addresses-with-failed-actions-2f906618-68e1-49ae-a961-8483cb7b6523-0c683ae9.md) |  |

### Workbooks (8)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |  |

**In solution [GoogleCloudPlatformIAM](../solutions/googlecloudplatformiam.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [GCP_IAM](../content/googlecloudplatformiam-gcp-iam-59739972.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |  |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |  |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DynamicThreatModeling&Response](../content/threatanalysis&response-dynamicthreatmodeling&response-54123c47.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) |  |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) |  |

### Defender Workbooks (6)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |  |

**In solution [GoogleCloudPlatformIAM](../solutions/googlecloudplatformiam.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Google Cloud Platform IAM](../content/googlecloudplatformiam-google-cloud-platform-iam-3ddd2ee2-4dbc-5c01-b838-8898bad6e495-05c82953.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |  |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |  |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dynamic Threat Modeling Response](../content/threatanalysis&response-dynamic-threat-modeling-response-10651302-bb47-53a9-a6d8-ad6134d83582-5ac6388b.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [GCP_IAM](../parsers/gcp-iam.md) | [GoogleCloudPlatformIAM](../solutions/googlecloudplatformiam.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

