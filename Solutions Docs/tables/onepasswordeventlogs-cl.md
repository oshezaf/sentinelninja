# OnePasswordEventLogs_CL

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

## Schema (33 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/1Password%5CData%20Connectors%5C1Password_ccpv2/1Password_tables.json)

| Column Name | Type |
|:------------|:-----|
| account_uuid | string |
| action | string |
| action_type | string |
| actor_account_uuid | string |
| actor_details | dynamic |
| actor_type | string |
| actor_uuid | string |
| aux_details | dynamic |
| aux_id | int |
| aux_info | string |
| aux_uuid | string |
| category | string |
| client | dynamic |
| country | string |
| details | dynamic |
| item_uuid | string |
| location | dynamic |
| log_source | string |
| object_details | dynamic |
| object_type | string |
| object_uuid | string |
| session | dynamic |
| session_uuid | string |
| SourceSystem | string |
| target_user | dynamic |
| TimeGenerated | datetime |
| timestamp | datetime |
| used_version | int |
| user | dynamic |
| user_account_uuid | string |
| user_type | string |
| uuid_s | string |
| vault_uuid | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [1Password](../solutions/1password.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [1Password](../connectors/1password.md) |  |
| [1Password (Serverless)](../connectors/1passwordccpdefinition.md) |  |

---

## Content Items Using This Table (20)

### Analytic Rules (18)

**In solution [1Password](../solutions/1password.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [1Password - Changes to SSO configuration](../content/1password-1password-changes-to-sso-configuration-9406f5ab-1197-4db9-8042-9f3345be061c-c5a1c84d.md) |  |
| [1Password - Changes to firewall rules](../content/1password-1password-changes-to-firewall-rules-54e6bb8e-2935-422f-9387-dba1961abfd7-9690ea4a.md) |  |
| [1Password - Disable MFA factor or type for all user accounts](../content/1password-1password-disable-mfa-factor-or-type-for-all-user-accounts-92ab0938-1e7c-4671-9810-392e8b9714da-d13d6a77.md) |  |
| [1Password - Log Ingestion Failure](../content/1password-1password-log-ingestion-failure-bf9132c7-9d4d-4244-98c7-7d994703c208-217b4f7e.md) |  |
| [1Password - Manual account creation](../content/1password-1password-manual-account-creation-9a264487-bcb8-4c7f-a461-b289a46377b8-3f30b56e.md) |  |
| [1Password - New service account integration created](../content/1password-1password-new-service-account-integration-created-26daed54-cea5-469c-9b6e-0d85a40dc463-c480d628.md) |  |
| [1Password - Non-privileged vault user permission change](../content/1password-1password-non-privileged-vault-user-permission-change-327e0579-7c03-4ec7-acf5-a29dcc4a12b6-b42d57cf.md) |  |
| [1Password - Potential insider privilege escalation via group](../content/1password-1password-potential-insider-privilege-escalation-via-group-398a1cf1-f56f-4700-912c-9bf4c8409ebc-10242ec4.md) |  |
| [1Password - Potential insider privilege escalation via vault](../content/1password-1password-potential-insider-privilege-escalation-via-vault-a00ffbd8-1d1c-47a3-b0a6-7d70bd8017ed-0695ae07.md) |  |
| [1Password - Privileged vault permission change](../content/1password-1password-privileged-vault-permission-change-76e386eb-f51a-4600-97d1-f0db3b7e41f1-d7bf4cbc.md) |  |
| [1Password - Secret extraction post vault access change by administrator](../content/1password-1password-secret-extraction-post-vault-access-change-by-administrator-6711b747-16d7-4df4-9f61-8633617f45d7-a849665c.md) |  |
| [1Password - Service account integration token adjustment](../content/1password-1password-service-account-integration-token-adjustment-d54a3cf9-6169-449c-83f1-e7def3359702-00249edb.md) |  |
| [1Password - Successful anomalous sign-in](../content/1password-1password-successful-anomalous-sign-in-ceb20a5c-adce-4eba-9728-541361d47d87-0111372a.md) |  |
| [1Password - User account MFA settings changed](../content/1password-1password-user-account-mfa-settings-changed-3c8140eb-e946-4bf2-8c61-03e4df56d400-944dedc7.md) |  |
| [1Password - User added to privileged group](../content/1password-1password-user-added-to-privileged-group-849ea271-cd9c-4afe-a13b-ddbbac5fc6d3-de7a1516.md) |  |
| [1Password - Vault export](../content/1password-1password-vault-export-dae4c601-51c9-47f5-83d3-e6eaef929cf6-0a4f08e7.md) |  |
| [1Password - Vault export post account creation](../content/1password-1password-vault-export-post-account-creation-969e2e5c-9cc6-423c-a3de-514f7ad75fe7-d1a1cf0f.md) |  |
| [1Password - Vault export prior to account suspension or deletion](../content/1password-1password-vault-export-prior-to-account-suspension-or-deletion-51617533-cf51-4415-9020-b15bd47d69d2-cff5f5fb.md) |  |

### Workbooks (2)

**In solution [1Password](../solutions/1password.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [1Password](../content/1password-1password-c64d377e.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [1Password Events Workbook](../content/github-only-1password-events-workbook-b1b32edc.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

