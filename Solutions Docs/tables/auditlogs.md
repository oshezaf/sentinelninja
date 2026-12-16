# AuditLogs

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for AuditLogs table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Azure Resources, Security |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Resource Types](#resource-types)

## Schema (31 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AADOperationType | string | Type of the operation. Possible values are Add Update Delete and Other. |
| AADTenantId | string | ID of the ADD tenant |
| ActivityDateTime | datetime | Date and time the activity was performed in UTC. |
| ActivityDisplayName | string | Activity name or the operation name. Examples include Create User and Add member to group. For full list see Azure AD activity list. |
| AdditionalDetails | dynamic | Indicates additional details on the activity. |
| Category | string | Currently Audit is the only supported value. |
| CorrelationId | string | Optional GUID that's passed by the client. Can help correlate client-side operations with server-side operations and is useful when tracking logs that span services. |
| DurationMs | long | Property is not used and can be ignored. |
| Id | string | GUID that uniquely identifies the activity. |
| Identity | string | Identity from the token that was presented when the request was made. The identity can be a user account system account or service principal. |
| InitiatedBy | dynamic | User or app initiated the activity. |
| Level | string | Message type. This is currently always Informational. |
| Location | string | Location of the datacenter. |
| LoggedByService | string | Service that initiated the activity (For example: Self-service Password Management Core Directory B2C Invited Users Microsoft Identity Manager Privileged Identity Management. |
| OperationName | string | Name of the operation. |
| OperationVersion | string | REST API version that's requested by the client. |
| Resource | string |  |
| ResourceGroup | string |  |
| ResourceId | string |  |
| ResourceProvider | string |  |
| Result | string | Result of the activity. Possible values are: success failure timeout unknownFutureValue. |
| ResultDescription | string | Additional description of the result. |
| ResultReason | string | Describes cause of failure or timeout results. |
| ResultSignature | string | Property is not used and can be ignored. |
| ResultType | string | Result of the operation. Possible values are Success and Failure. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TargetResources | dynamic | Indicates information on which resource was changed due to the activity. Target Resource Type can be User Device Directory App Role Group Policy or Other. |
| TimeGenerated | datetime | Date and time the record was created. |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [AuditLogs Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs)

## Solutions (23)

This table is used by the following solutions:

- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md)
- [Cloud Identity Threat Protection Essentials](../solutions/cloud-identity-threat-protection-essentials.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Microsoft Business Applications](../solutions/microsoft-business-applications.md)
- [Microsoft Entra ID](../solutions/microsoft-entra-id.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SOX IT Compliance](../solutions/sox-it-compliance.md)
- [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [UEBA Essentials](../solutions/ueba-essentials.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)
- [eDCRule](../solutions/edcrule.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Entra ID](../connectors/azureactivedirectory.md) |  |

---

## Content Items Using This Table (286)

### Analytic Rules (102)

**In solution [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Account Elevated to New Role](../content/business-email-compromise-financial-fraud-account-elevated-to-new-role-c1c66f0b-5531-4a3e-a619-9d2f770ef730-301c0a50.md) | `OperationName == "Add member to role completed (PIM activation)"` |
| [Authentication Method Changed for Privileged Account](../content/business-email-compromise-financial-fraud-authentication-method-changed-for-privileged-account-feb0a2fb-ae75-4343-8cbc-ed545f1da289-05036a5e.md) | `ActivityDisplayName == "User registered security info"`<br>`LoggedByService == "Authentication Methods"` |
| [Privileged Account Permissions Changed](../content/business-email-compromise-financial-fraud-privileged-account-permissions-changed-0433c8a3-9aa6-4577-beef-2ea23be41137-ddff1dcb.md) | `OperationName has "Add eligible member"` |
| [User Added to Admin Role](../content/business-email-compromise-financial-fraud-user-added-to-admin-role-2a09f8cb-deb7-4c40-b08b-9137667f1c0b-3a4fbb41.md) |  |

**In solution [Cloud Identity Threat Protection Essentials](../solutions/cloud-identity-threat-protection-essentials.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Multi-Factor Authentication Disabled for a User](../content/cloud-identity-threat-protection-essentials-multi-factor-authentication-disabled-for-a-user-65c78944-930b-4cae-bd79-c3664ae30ba7-478ef443.md) |  |
| [New External User Granted Admin Role](../content/cloud-identity-threat-protection-essentials-new-external-user-granted-admin-role-d7424fd9-abb3-4ded-a723-eebe023aaa0b-7be35a90.md) | `AADOperationType in "Assign,AssignEligibleRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"`<br>`OperationName in "Invite external user,Redeem external user invite"`<br>`OperationName has "Invite external user"`<br>`OperationName has "Redeem external user invite"` |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Guest user exfiltration following Power Platform defense impairment](../content/microsoft-business-applications-dataverse-guest-user-exfiltration-following-power-platform-defense-impai-39efbf4b-b347-4cc7-895e-99a868bf29ea-f29caf4d.md) | `OperationName == "Update user"` |
| [Dataverse - New non-interactive identity granted access](../content/microsoft-business-applications-dataverse-new-non-interactive-identity-granted-access-682e230c-e5da-4085-8666-701d1f1be7de-981cd709.md) | `OperationName == "Update application"` |
| [Power Apps - Bulk sharing of Power Apps to newly created guest users](../content/microsoft-business-applications-power-apps-bulk-sharing-of-power-apps-to-newly-created-guest-users-943acfa0-9285-4eb0-a9c0-42e36177ef19-41b30b81.md) | `OperationName == "Invite external user"` |
| [Power Platform - Account added to privileged Microsoft Entra roles](../content/microsoft-business-applications-power-platform-account-added-to-privileged-microsoft-entra-roles-71d829d6-eb50-4a17-8a64-655fae8d71e1-b0e60b31.md) | `Identity != "MS-PIM"`<br>`Identity != "MS-PIM-Fairfax"` |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Account Created and Deleted in Short Timeframe](../content/microsoft-entra-id-account-created-and-deleted-in-short-timeframe-bb616d82-108f-47d3-9dec-9652ea0d3bf6-8d7ac424.md) | `OperationName in "Add user,Delete user"` |
| [Account created or deleted by non-approved user](../content/microsoft-entra-id-account-created-or-deleted-by-non-approved-user-6d63efa6-7c25-4bd4-a486-aa6bf50fde8a-141ffd02.md) | `OperationName in "Add user,Delete user"` |
| [Admin promotion after Role Management Application Permission Grant](../content/microsoft-entra-id-admin-promotion-after-role-management-application-permission-grant-f80d951a-eddc-4171-b9d0-d616bb83efdc-dd72791a.md) | `AADOperationType == "Assign"`<br>`LoggedByService == "Core Directory"`<br>`OperationName == "Add app role assignment to service principal"` |
| [Authentication Methods Changed for Privileged Account](../content/microsoft-entra-id-authentication-methods-changed-for-privileged-account-694c91ee-d606-4ba9-928e-405a2dd0ff0f-513c9e02.md) |  |
| [Azure RBAC (Elevate Access)](../content/microsoft-entra-id-azure-rbac-elevate-access-132fdff4-c044-4855-a390-c1b71e0f833b-647564ba.md) | `ActivityDisplayName == "User has elevated their access to User Access Administrator for their Azure Resources"` |
| [Bulk Changes to Privileged Account Permissions](../content/microsoft-entra-id-bulk-changes-to-privileged-account-permissions-218f60de-c269-457a-b882-9966632b9dc6-1b16393e.md) |  |
| [Conditional Access - A Conditional Access Device platforms condition has changed (the Device platforms condition can be spoofed)](../content/microsoft-entra-id-conditional-access-a-conditional-access-device-platforms-condition-has-changed-the-de-e3368079-a2c0-4f1c-9fb7-287e907393ef-136313dd.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access app exclusion has changed](../content/microsoft-entra-id-conditional-access-a-conditional-access-app-exclusion-has-changed-0990a481-3bc8-4682-838c-313918dd858c-0a7b28b3.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access policy was deleted](../content/microsoft-entra-id-conditional-access-a-conditional-access-policy-was-deleted-2e96fa64-ac4d-4c92-b79e-e9c54b5d8230-ed16bbf9.md) | `OperationName == "Delete conditional access policy"` |
| [Conditional Access - A Conditional Access policy was disabled](../content/microsoft-entra-id-conditional-access-a-conditional-access-policy-was-disabled-40702da1-ae8a-4e46-ac1f-9327ca6ef588-e70c07ce.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access policy was put into report-only mode](../content/microsoft-entra-id-conditional-access-a-conditional-access-policy-was-put-into-report-only-mode-5588de32-73b1-40b9-bddc-4d9e74051859-368d42da.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access policy was updated](../content/microsoft-entra-id-conditional-access-a-conditional-access-policy-was-updated-ccca6b88-a7b6-41c9-9be2-fc3daeb65b26-8aacaca3.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access user/group/role exclusion has changed](../content/microsoft-entra-id-conditional-access-a-conditional-access-user-group-role-exclusion-has-changed-2ce7f00d-3b3c-41b9-ae9a-b79c19d2394e-f65af1a3.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A new Conditional Access policy was created](../content/microsoft-entra-id-conditional-access-a-new-conditional-access-policy-was-created-0459a1b5-909d-4783-9e27-24536b05a47f-879d4060.md) | `OperationName == "Add conditional access policy"` |
| [Conditional Access - Dynamic Group Exclusion Changes](../content/microsoft-entra-id-conditional-access-dynamic-group-exclusion-changes-c385944b-17b9-4b2b-921e-0e8d0341a675-f50f0e46.md) | `OperationName == "Update group"` |
| [Credential added after admin consented to Application](../content/microsoft-entra-id-credential-added-after-admin-consented-to-application-707494a5-8e44-486b-90f8-155d1797a8eb-a6cd2c7a.md) | `OperationName in "Add service principal credentials,Consent to application"` |
| [Cross-tenant Access Settings Organization Added](../content/microsoft-entra-id-cross-tenant-access-settings-organization-added-757e6a79-6d23-4ae6-9845-4dac170656b5-de3a14c9.md) | `OperationName has "Add a partner to cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Deleted](../content/microsoft-entra-id-cross-tenant-access-settings-organization-deleted-eb8a9c1c-f532-4630-817c-1ecd8a60ed80-b0b4095f.md) | `OperationName has "Delete partner specific cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Inbound Collaboration Settings Changed](../content/microsoft-entra-id-cross-tenant-access-settings-organization-inbound-collaboration-settings-changed-c895c5b9-0fc6-40ce-9830-e8818862f2d5-1d923bf9.md) | `OperationName has "Update a partner cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Inbound Direct Settings Changed](../content/microsoft-entra-id-cross-tenant-access-settings-organization-inbound-direct-settings-changed-276d5190-38de-4eb2-9933-b3b72f4a5737-f3d5c408.md) | `OperationName has "Update a partner cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Outbound Collaboration Settings Changed](../content/microsoft-entra-id-cross-tenant-access-settings-organization-outbound-collaboration-settings-changed-229f71ba-d83b-42a5-b83b-11a641049ed1-42360945.md) | `OperationName has "Update a partner cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Outbound Direct Settings Changed](../content/microsoft-entra-id-cross-tenant-access-settings-organization-outbound-direct-settings-changed-0101e08d-99cd-4a97-a9e0-27649c4369ad-74ca33b7.md) | `OperationName has "Update a partner cross-tenant access setting"` |
| [End-user consent to app with mailbox and offline access delegated scopes](../content/microsoft-entra-id-end-user-consent-to-app-with-mailbox-and-offline-access-delegated-scopes-43df1e4c-61f8-4ab8-bc86-65eca7ecab9a-6d815a34.md) | `LoggedByService == "Core Directory"`<br>`OperationName == "Consent to application"`<br>`TargetResources has "offline_access"` |
| [External guest invitation followed by Microsoft Entra ID PowerShell signin](../content/microsoft-entra-id-external-guest-invitation-followed-by-microsoft-entra-id-powershell-signin-acc4c247-aaf7-494b-b5da-17f18863878a-4c59ca84.md) | `OperationName == "Invite external user"` |
| [First access credential added to Application or Service Principal where no credential was present](../content/microsoft-entra-id-first-access-credential-added-to-application-or-service-principal-where-no-credential-2cfc3c6e-f424-4b88-9cc9-c89f482d016a-ec11980a.md) | `OperationName has "Certificates`<br>`secrets management"` |
| [Guest accounts added in Entra ID Groups other than the ones specified](../content/microsoft-entra-id-guest-accounts-added-in-entra-id-groups-other-than-the-ones-specified-6ab1f7b2-61b8-442f-bc81-96afe7ad8c53-a7fe96f3.md) | `InitiatedBy has_any "CUSTOM DOMAIN NAME#"`<br>`OperationName in "Add member to group,Add owner to group"` |
| [Mail.Read Permissions Granted to Application](../content/microsoft-entra-id-mail.read-permissions-granted-to-application-2560515c-07d1-434e-87fb-ebe3af267760-50b99956.md) | `ActivityDisplayName has "Consent to application"`<br>`ActivityDisplayName has_any "Add delegated permission grant"` |
| [Microsoft Entra ID Role Management Permission Grant](../content/microsoft-entra-id-microsoft-entra-id-role-management-permission-grant-1ff56009-db01-4615-8211-d4fda21da02d-2754d79c.md) | `LoggedByService == "Core Directory"`<br>`OperationName in "Add app role assignment to service principal,Add delegated permission grant"` |
| [Modified domain federation trust settings](../content/microsoft-entra-id-modified-domain-federation-trust-settings-95dc4ae3-e0f2-48bd-b996-cdd22b90f9af-cb9684ef.md) | `OperationName in "Set domain authentication,Set federation settings on domain"` |
| [Multiple admin membership removals from newly created admin.](../content/microsoft-entra-id-multiple-admin-membership-removals-from-newly-created-admin.-cda5928c-2c1e-4575-9dfa-07568bc27a4f-ebb84fce.md) |  |
| [NRT Authentication Methods Changed for VIP Users](../content/microsoft-entra-id-nrt-authentication-methods-changed-for-vip-users-29e99017-e28d-47be-8b9a-c8c711f8a903-12365352.md) |  |
| [NRT First access credential added to Application or Service Principal where no credential was present](../content/microsoft-entra-id-nrt-first-access-credential-added-to-application-or-service-principal-where-no-creden-b6988c32-4f3b-4a45-8313-b46b33061a74-b17559b5.md) | `OperationName has_any "Add service principal,Certificates`<br>`secrets management"` |
| [NRT Modified domain federation trust settings](../content/microsoft-entra-id-nrt-modified-domain-federation-trust-settings-8540c842-5bbc-4a24-9fb2-a836c0e55a51-3b2b599c.md) | `OperationName in "Set domain authentication,Set federation settings on domain"` |
| [NRT New access credential added to Application or Service Principal](../content/microsoft-entra-id-nrt-new-access-credential-added-to-application-or-service-principal-e42e889a-caaf-4dbb-aec6-371b37d64298-de5e304f.md) | `OperationName has_any "Add service principal,Certificates`<br>`secrets management"` |
| [NRT PIM Elevation Request Rejected](../content/microsoft-entra-id-nrt-pim-elevation-request-rejected-5db427b2-f406-4274-b413-e9fcb29412f8-faff1eec.md) | `ActivityDisplayName == "Add member to role request denied (PIM activation)"`<br>`ResultReason != "RoleAssignmentExists"` |
| [NRT Privileged Role Assigned Outside PIM](../content/microsoft-entra-id-nrt-privileged-role-assigned-outside-pim-14f6da04-2f96-44ee-9210-9ccc1be6401e-12969908.md) | `Identity != "MS-PIM"`<br>`Identity != "MS-PIM-Fairfax"`<br>`LoggedByService == "Core Directory"`<br>`OperationName == "Add member to role"`<br>`OperationName has "Add member to role outside of PIM"` |
| [NRT User added to Microsoft Entra ID Privileged Groups](../content/microsoft-entra-id-nrt-user-added-to-microsoft-entra-id-privileged-groups-70fc7201-f28e-4ba7-b9ea-c04b96701f13-c42c23de.md) |  |
| [New User Assigned to Privileged Role](../content/microsoft-entra-id-new-user-assigned-to-privileged-role-050b9b3d-53d0-4364-a3da-1b678b8211ec-fad23221.md) |  |
| [New access credential added to Application or Service Principal](../content/microsoft-entra-id-new-access-credential-added-to-application-or-service-principal-79566f41-df67-4e10-a703-c38a6213afd8-15b8a555.md) | `OperationName has_any "Add service principal,Certificates`<br>`secrets management"` |
| [New onmicrosoft domain added to tenant](../content/microsoft-entra-id-new-onmicrosoft-domain-added-to-tenant-4f42b94f-b210-42d1-a023-7fa1c51d969f-9b50862e.md) | `AADOperationType == "Add"`<br>`OperationName in "Add unverified domain,Add verified domain"` |
| [PIM Elevation Request Rejected](../content/microsoft-entra-id-pim-elevation-request-rejected-7d7e20f8-3384-4b71-811c-f5e950e8306c-aad39230.md) |  |
| [Possible SignIn from Azure Backdoor](../content/microsoft-entra-id-possible-signin-from-azure-backdoor-fa00014c-c5f4-4715-8f5b-ba567e19e41e-dd1ac846.md) |  |
| [Privileged Role Assigned Outside PIM](../content/microsoft-entra-id-privileged-role-assigned-outside-pim-269435e3-1db8-4423-9dfc-9bf59997da1c-d87cbe19.md) | `Identity != "MS-PIM"`<br>`Identity != "MS-PIM-Fairfax"`<br>`LoggedByService == "Core Directory"`<br>`OperationName == "Add member to role"`<br>`OperationName has "Add member to role outside of PIM"` |
| [Rare application consent](../content/microsoft-entra-id-rare-application-consent-83ba3057-9ea3-4759-bf6a-933f2e5bc7ee-a30dee09.md) | `OperationName has "Consent to application"` |
| [Suspicious Entra ID Joined Device Update](../content/microsoft-entra-id-suspicious-entra-id-joined-device-update-3a3c6835-0086-40ca-b033-a93bf26d878f-b40b663f.md) | `OperationName == "Update device"` |
| [Suspicious Service Principal creation activity](../content/microsoft-entra-id-suspicious-service-principal-creation-activity-6852d9da-8015-4b95-8ecf-d9572ee0395d-57b7f81f.md) | `OperationName == "Remove service principal"`<br>`OperationName has_all "Update application"` |
| [Suspicious Sign In Followed by MFA Modification](../content/microsoft-entra-id-suspicious-sign-in-followed-by-mfa-modification-aec77100-25c5-4254-a20a-8027ed92c46c-8c458768.md) |  |
| [Suspicious application consent for offline access](../content/microsoft-entra-id-suspicious-application-consent-for-offline-access-3533f74c-9207-4047-96e2-0eb9383be587-fa7e45f8.md) | `LoggedByService == "Core Directory"`<br>`OperationName in "Add OAuth2PermissionGrant,Add delegated permission grant,Add service principal,Consent to application"`<br>`TargetResources has "offline"` |
| [Suspicious application consent similar to O365 Attack Toolkit](../content/microsoft-entra-id-suspicious-application-consent-similar-to-o365-attack-toolkit-f948a32f-226c-4116-bddd-d95e91d97eb9-f8a2446b.md) | `LoggedByService == "Core Directory"`<br>`OperationName in "Add OAuth2PermissionGrant,Add delegated permission grant,Add service principal,Consent to application"` |
| [Suspicious application consent similar to PwnAuth](../content/microsoft-entra-id-suspicious-application-consent-similar-to-pwnauth-39198934-62a0-4781-8416-a81265c03fd6-18583afd.md) | `LoggedByService == "Core Directory"`<br>`OperationName in "Add OAuth2PermissionGrant,Add delegated permission grant,Add service principal,Consent to application"`<br>`TargetResources has "offline"` |
| [User Assigned New Privileged Role](../content/microsoft-entra-id-user-assigned-new-privileged-role-746ddb63-f51b-4563-b449-a8b13cf302ec-dac38182.md) | `AADOperationType in "Assign,AssignEligibleRole,CreateRequestGrantedRole,CreateRequestPermanentEligibleRole,CreateRequestPermanentGrantedRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"` |
| [User added to Microsoft Entra ID Privileged Groups](../content/microsoft-entra-id-user-added-to-microsoft-entra-id-privileged-groups-4d94d4a9-dc96-410a-8dea-4d4d4584188b-6ad398a6.md) |  |
| [full_access_as_app Granted To Application](../content/microsoft-entra-id-full-access-as-app-granted-to-application-54e22fed-0ec6-4fb2-8312-2a3809a93f63-6d6d5e9f.md) | `LoggedByService == "Core Directory"`<br>`OperationName == "Consent to application"`<br>`TargetResources has "full_access_as_app"` |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Threat Essentials - Multiple admin membership removals from newly created admin.](../content/securitythreatessentialsolution-threat-essentials-multiple-admin-membership-removals-from-newly-created--199978c5-cd6d-4194-b505-8ef5800739df-5a0ad1e1.md) |  |
| [Threat Essentials - NRT User added to Microsoft Entra ID Privileged Groups](../content/securitythreatessentialsolution-threat-essentials-nrt-user-added-to-microsoft-entra-id-privileged-groups-0a627f29-f0dd-4924-be92-c3d6dac84367-54eec993.md) | `LoggedByService == "Core Directory"` |
| [Threat Essentials - User Assigned Privileged Role](../content/securitythreatessentialsolution-threat-essentials-user-assigned-privileged-role-b09795c9-8dce-47ab-8f75-5a4afb78ef0c-6f988146.md) | `AADOperationType in "Assign,AssignEligibleRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"` |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map URL Entity to AuditLogs](../content/threat-intelligence-ti-map-url-entity-to-auditlogs-712fab52-2a7d-401e-a08c-ff939cc7c25e-fa07e25e.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map URL Entity to AuditLogs](../content/threat-intelligence-new-ti-map-url-entity-to-auditlogs-9991c277-e0a1-4079-8c40-fbfca2705615-eddd0de5.md) |  |

**In solution [eDCRule](../solutions/edcrule.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [[Entra ID] Application Assigned Administrator Permissions Immediately After Obtaining Role Management Permissions](../content/edcrule-[entra-id]-application-assigned-administrator-permissions-immediately-after-obtaining-role-manag-90bacdf4-e35b-47cb-92d1-29d8397eb4a0-48ff141a.md) | `AADOperationType == "Assign"`<br>`LoggedByService == "Core Directory"`<br>`OperationName == "Add app role assignment to service principal"` |
| [[Entra ID] Application Granted Administrative Permission to Assign Microsoft Entra ID Roles](../content/edcrule-[entra-id]-application-granted-administrative-permission-to-assign-microsoft-entra-id-roles-ef34b272-930c-41c8-a682-8c2093cd2024-0e05b599.md) | `LoggedByService == "Core Directory"`<br>`OperationName in "Add app role assignment to service principal,Add delegated permission grant"` |
| [[Entra ID] Authentication Method Changed for Privileged Account](../content/edcrule-[entra-id]-authentication-method-changed-for-privileged-account-9f7197b6-eeb2-46f3-83b1-a2c4dfca46a0-e18c8380.md) |  |
| [[Entra ID] Domain Federation Trust Settings Modified](../content/edcrule-[entra-id]-domain-federation-trust-settings-modified-944d0ab5-b654-47f9-a398-2e77a0b7906e-34bc2dd8.md) | `OperationName in "Set domain authentication,Set federation settings on domain"` |
| [[Entra ID] Mass Privileged Role Change Activity Detected](../content/edcrule-[entra-id]-mass-privileged-role-change-activity-detected-d6cd3c6f-1d2a-4c42-a048-dbe91cf35b18-7a3ebdd5.md) | `ActivityDisplayName has_any "Add eligible member to role"` |
| [[Entra ID] Privilege Elevation Request Denied](../content/edcrule-[entra-id]-privilege-elevation-request-denied-aceee46e-8fb3-42d9-967a-aac637bcefd4-d1a14d12.md) | `ActivityDisplayName == "Add member to role request denied (PIM activation)"`<br>`ResultReason != "RoleAssignmentExists"` |
| [[Entra ID] Privileged Role Assigned to User](../content/edcrule-[entra-id]-privileged-role-assigned-to-user-fad0f8b9-a0a5-430a-9a94-049a1144bf54-83a30e48.md) | `AADOperationType in "Assign,AssignEligibleRole,CreateRequestGrantedRole,CreateRequestPermanentEligibleRole,CreateRequestPermanentGrantedRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"` |
| [[Entra ID] Privileged Role Assigned to a New User](../content/edcrule-[entra-id]-privileged-role-assigned-to-a-new-user-b64ac0e2-a241-4b9a-ad3e-ae572630b295-a5a10709.md) |  |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Account created from non-approved sources](../content/standalone-content-account-created-from-non-approved-sources-99d589fa-7337-40d7-91a0-c96d0c4fa437-abead192.md) | `OperationName == "Add User"` |
| [Addition of a Temporary Access Pass to a Privileged Account](../content/standalone-content-addition-of-a-temporary-access-pass-to-a-privileged-account-d7feb859-f03e-4e8d-8b21-617be0213b13-1bb54eef.md) | `OperationName == "Admin registered security info"`<br>`ResultReason == "Admin registered temporary access pass method for user"` |
| [Application ID URI Changed](../content/standalone-content-application-id-uri-changed-9fb2ee72-959f-4c2b-bc38-483affc539e4-532fedef.md) | `OperationName has_any "Update Application,Update Service principal"`<br>`TargetResources has "AppIdentifierUri"` |
| [Application Redirect URL Update](../content/standalone-content-application-redirect-url-update-a1080fc1-13d1-479b-8340-255f0290d96c-91f770b3.md) | `OperationName == "Update Application"`<br>`TargetResources has "AppAddress"` |
| [Changes to Application Logout URL](../content/standalone-content-changes-to-application-logout-url-492fbe35-cbac-4a8c-9059-826782e6915a-0134247b.md) | `OperationName has_any "Update Application,Update Service principal"` |
| [Changes to Application Ownership](../content/standalone-content-changes-to-application-ownership-cc5780ce-3245-4bba-8bc1-e9048c2257ce-9e47b574.md) | `OperationName == "Add owner to application"` |
| [Changes to PIM Settings](../content/standalone-content-changes-to-pim-settings-0ed0fe7c-af29-4990-af7f-bb5ccb231198-dc0157b2.md) | `OperationName == "Update role setting in PIM"` |
| [Conditional Access Policy Modified by New User](../content/standalone-content-conditional-access-policy-modified-by-new-user-25a7f951-54b7-4cf5-9862-ebc04306c590-61566173.md) | `OperationName has "conditional access policy"` |
| [Detect PIM Alert Disabling activity](../content/standalone-content-detect-pim-alert-disabling-activity-1f3b4dfd-21ff-4ed3-8e27-afc219e05c50-6df47b64.md) | `ActivityDisplayName has "Disable PIM Alert"`<br>`LoggedByService == "PIM"` |
| [Detecting Impossible travel with mailbox permission tampering & Privilege Escalation attempt](../content/standalone-content-detecting-impossible-travel-with-mailbox-permission-tampering-&-privilege-escalation--1399664f-9434-497c-9cde-42e4d74ae20e-03f12b2c.md) | `AADOperationType == "CreateRequestEligibleRole"`<br>`ActivityDisplayName == "Add eligible member to role in PIM requested (timebound)"`<br>`TargetResources has_any "-PRIV"` |
| [End-user consent stopped due to risk-based consent](../content/standalone-content-end-user-consent-stopped-due-to-risk-based-consent-009b9bae-23dd-43c4-bcb9-11c4ba7c784a-219ca2d5.md) | `OperationName has "Consent to application"` |
| [Entra ID agent identity blueprint created by user](../content/standalone-content-entra-id-agent-identity-blueprint-created-by-user-3b9d6f2e-7c41-4a8e-9d55-1f0e6b2a8c73-05d9e9f5.md) | `OperationName in "Add application,Add user sponsor"` |
| [Entra ID authentication strength change](../content/standalone-content-entra-id-authentication-strength-change-f59e08b0-c9c0-4af8-8065-f868f2e8a040-f5325403.md) | `OperationName == "Authentication Strength Policy Update"` |
| [Entra ID cross-tenant identity sync allowed](../content/standalone-content-entra-id-cross-tenant-identity-sync-allowed-7ca69a51-4328-4104-8ceb-69d371e362f0-f1eb8532.md) | `OperationName in "Create a partner cross-tenant identity sync setting,Update a partner cross-tenant identity sync setting"` |
| [Entra ID security defaults disabled](../content/standalone-content-entra-id-security-defaults-disabled-8fdfa0c5-0a81-4b07-a36b-311a3130090e-7b481c01.md) | `OperationName == "Update security defaults"` |
| [Guest Users Invited to Tenant by New Inviters](../content/standalone-content-guest-users-invited-to-tenant-by-new-inviters-572e75ef-5147-49d9-9d65-13f2ed1e3a86-bb24a4dc.md) | `OperationName == "Invite external user"` |
| [Multiple Password Reset by user](../content/standalone-content-multiple-password-reset-by-user-0b9ae89d-8cad-461c-808f-0494f70ad5c4-910658bf.md) |  |
| [Service Principal Assigned App Role With Sensitive Access](../content/standalone-content-service-principal-assigned-app-role-with-sensitive-access-dd78a122-d377-415a-afe9-f22e08d2112c-6c8806ba.md) | `OperationName == "Add app role assignment to service principal"` |
| [Service Principal Assigned Privileged Role](../content/standalone-content-service-principal-assigned-privileged-role-84cccc86-5c11-4b3a-aca6-7c8f738ed0f7-d528609b.md) | `OperationName has_all "member to role"` |
| [Suspicious Login from deleted guest account](../content/standalone-content-suspicious-login-from-deleted-guest-account-defe4855-0d33-4362-9557-009237623976-9a77037a.md) |  |
| [Suspicious linking of existing user to external User](../content/standalone-content-suspicious-linking-of-existing-user-to-external-user-22a320c2-e1e5-4c74-a35b-39fc9cdcf859-f26ac9ac.md) | `OperationName == "Update user"` |
| [Suspicious modification of Global Administrator user properties](../content/standalone-content-suspicious-modification-of-global-administrator-user-properties-48602a24-67cf-4362-b258-3f4249e55def-fe1c2532.md) | `OperationName == "Update user"` |
| [URL Added to Application from Unknown Domain](../content/standalone-content-url-added-to-application-from-unknown-domain-017e095a-94d8-430c-a047-e51a11fb737b-9b989540.md) |  |
| [User Account Created Using Incorrect Naming Format](../content/standalone-content-user-account-created-using-incorrect-naming-format-ee55dc85-d2da-48c1-a6c0-3eaee62a8d56-8145293f.md) | `OperationName == "Add user"` |
| [User State changed from Guest to Member](../content/standalone-content-user-state-changed-from-guest-to-member-a09a0b8e-30fe-4ebf-94a0-cffe50f579cd-0a88dc5c.md) | `OperationName == "Update user"` |
| [User account created without expected attributes defined](../content/standalone-content-user-account-created-without-expected-attributes-defined-dc99e38c-f4e9-4837-94d7-353ac0b01a77-87fc0fdf.md) | `OperationName == "Add user"` |

### Defender Custom Detections (67)

**In solution [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Account Elevated to New Role](../content/business-email-compromise-financial-fraud-account-elevated-to-new-role-xdr-c1c66f0b-5531-4a3e-a619-9d2f770ef730-076585f0.md) | `OperationName == "Add member to role completed (PIM activation)"` |
| [Authentication Method Changed for Privileged Account](../content/business-email-compromise-financial-fraud-authentication-method-changed-for-privileged-account-xdr-feb0a2fb-ae75-4343-8cbc-ed545f1da289-cc093a8c.md) | `ActivityDisplayName == "User registered security info"`<br>`LoggedByService == "Authentication Methods"` |
| [Privileged Account Permissions Changed](../content/business-email-compromise-financial-fraud-privileged-account-permissions-changed-xdr-0433c8a3-9aa6-4577-beef-2ea23be41137-6203dd8f.md) | `OperationName has "Add eligible member"` |
| [User Added to Admin Role](../content/business-email-compromise-financial-fraud-user-added-to-admin-role-xdr-2a09f8cb-deb7-4c40-b08b-9137667f1c0b-09a73c8c.md) |  |

**In solution [Cloud Identity Threat Protection Essentials](../solutions/cloud-identity-threat-protection-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Multi-Factor Authentication Disabled for a User](../content/cloud-identity-threat-protection-essentials-multi-factor-authentication-disabled-for-a-user-xdr-65c78944-930b-4cae-bd79-c3664ae30ba7-e681ca96.md) |  |
| [New External User Granted Admin Role](../content/cloud-identity-threat-protection-essentials-new-external-user-granted-admin-role-xdr-d7424fd9-abb3-4ded-a723-eebe023aaa0b-5e776cea.md) | `AADOperationType in "Assign,AssignEligibleRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"`<br>`OperationName in "Invite external user,Redeem external user invite"`<br>`OperationName has "Invite external user"`<br>`OperationName has "Redeem external user invite"` |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Guest user exfiltration following Power Platform defense impairment](../content/microsoft-business-applications-dataverse-guest-user-exfiltration-following-power-platform-defense-i-xdr-39efbf4b-b347-4cc7-895e-99a868bf29ea-b5e627a7.md) | `OperationName == "Update user"` |
| [Dataverse - New non-interactive identity granted access](../content/microsoft-business-applications-dataverse-new-non-interactive-identity-granted-access-xdr-682e230c-e5da-4085-8666-701d1f1be7de-68dc2003.md) |  |
| [Power Apps - Bulk sharing of Power Apps to newly created guest users](../content/microsoft-business-applications-power-apps-bulk-sharing-of-power-apps-to-newly-created-guest-users-xdr-943acfa0-9285-4eb0-a9c0-42e36177ef19-21919154.md) | `OperationName == "Invite external user"` |
| [Power Platform - Account added to privileged Microsoft Entra roles](../content/microsoft-business-applications-power-platform-account-added-to-privileged-microsoft-entra-roles-xdr-71d829d6-eb50-4a17-8a64-655fae8d71e1-0329a812.md) | `Identity != "MS-PIM"`<br>`Identity != "MS-PIM-Fairfax"` |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Account Created and Deleted in Short Timeframe](../content/microsoft-entra-id-account-created-and-deleted-in-short-timeframe-xdr-bb616d82-108f-47d3-9dec-9652ea0d3bf6-a9d3e9eb.md) | `OperationName in "Add user,Delete user"` |
| [Account created or deleted by non-approved user](../content/microsoft-entra-id-account-created-or-deleted-by-non-approved-user-xdr-6d63efa6-7c25-4bd4-a486-aa6bf50fde8a-03c1df01.md) | `OperationName in "Add user,Delete user"` |
| [Admin promotion after Role Management Application Permission Grant](../content/microsoft-entra-id-admin-promotion-after-role-management-application-permission-grant-xdr-f80d951a-eddc-4171-b9d0-d616bb83efdc-56ac41bf.md) | `AADOperationType == "Assign"`<br>`LoggedByService == "Core Directory"`<br>`OperationName == "Add app role assignment to service principal"` |
| [Authentication Methods Changed for Privileged Account](../content/microsoft-entra-id-authentication-methods-changed-for-privileged-account-xdr-694c91ee-d606-4ba9-928e-405a2dd0ff0f-1c21c897.md) |  |
| [Azure RBAC (Elevate Access)](../content/microsoft-entra-id-azure-rbac-elevate-access-xdr-132fdff4-c044-4855-a390-c1b71e0f833b-7d8443e3.md) | `ActivityDisplayName == "User has elevated their access to User Access Administrator for their Azure Resources"` |
| [Bulk Changes to Privileged Account Permissions](../content/microsoft-entra-id-bulk-changes-to-privileged-account-permissions-xdr-218f60de-c269-457a-b882-9966632b9dc6-6deabf97.md) |  |
| [Conditional Access - A Conditional Access Device platforms condition has changed (the Device platforms condition can be ](../content/microsoft-entra-id-conditional-access-a-conditional-access-device-platforms-condition-has-changed-th-xdr-e3368079-a2c0-4f1c-9fb7-287e907393ef-a676254b.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access app exclusion has changed](../content/microsoft-entra-id-conditional-access-a-conditional-access-app-exclusion-has-changed-xdr-0990a481-3bc8-4682-838c-313918dd858c-b2d68bc5.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access policy was deleted](../content/microsoft-entra-id-conditional-access-a-conditional-access-policy-was-deleted-xdr-2e96fa64-ac4d-4c92-b79e-e9c54b5d8230-5cace6d2.md) | `OperationName == "Delete conditional access policy"` |
| [Conditional Access - A Conditional Access policy was disabled](../content/microsoft-entra-id-conditional-access-a-conditional-access-policy-was-disabled-xdr-40702da1-ae8a-4e46-ac1f-9327ca6ef588-8a459a41.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access policy was put into report-only mode](../content/microsoft-entra-id-conditional-access-a-conditional-access-policy-was-put-into-report-only-mode-xdr-5588de32-73b1-40b9-bddc-4d9e74051859-99e99515.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access policy was updated](../content/microsoft-entra-id-conditional-access-a-conditional-access-policy-was-updated-xdr-ccca6b88-a7b6-41c9-9be2-fc3daeb65b26-ea86ea98.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A Conditional Access user/group/role exclusion has changed](../content/microsoft-entra-id-conditional-access-a-conditional-access-user-group-role-exclusion-has-changed-xdr-2ce7f00d-3b3c-41b9-ae9a-b79c19d2394e-cf5337e7.md) | `OperationName == "Update conditional access policy"` |
| [Conditional Access - A new Conditional Access policy was created](../content/microsoft-entra-id-conditional-access-a-new-conditional-access-policy-was-created-xdr-0459a1b5-909d-4783-9e27-24536b05a47f-2654447b.md) | `OperationName == "Add conditional access policy"` |
| [Conditional Access - Dynamic Group Exclusion Changes](../content/microsoft-entra-id-conditional-access-dynamic-group-exclusion-changes-xdr-c385944b-17b9-4b2b-921e-0e8d0341a675-75181c64.md) | `OperationName == "Update group"` |
| [Credential added after admin consented to Application](../content/microsoft-entra-id-credential-added-after-admin-consented-to-application-xdr-707494a5-8e44-486b-90f8-155d1797a8eb-7297445d.md) | `OperationName in "Add service principal credentials,Consent to application"` |
| [Cross-tenant Access Settings Organization Added](../content/microsoft-entra-id-cross-tenant-access-settings-organization-added-xdr-757e6a79-6d23-4ae6-9845-4dac170656b5-08070775.md) | `OperationName has "Add a partner to cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Deleted](../content/microsoft-entra-id-cross-tenant-access-settings-organization-deleted-xdr-eb8a9c1c-f532-4630-817c-1ecd8a60ed80-bdfe3463.md) | `OperationName has "Delete partner specific cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Inbound Collaboration Settings Changed](../content/microsoft-entra-id-cross-tenant-access-settings-organization-inbound-collaboration-settings-changed-xdr-c895c5b9-0fc6-40ce-9830-e8818862f2d5-5d088886.md) | `OperationName has "Update a partner cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Inbound Direct Settings Changed](../content/microsoft-entra-id-cross-tenant-access-settings-organization-inbound-direct-settings-changed-xdr-276d5190-38de-4eb2-9933-b3b72f4a5737-6c3296b5.md) | `OperationName has "Update a partner cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Outbound Collaboration Settings Changed](../content/microsoft-entra-id-cross-tenant-access-settings-organization-outbound-collaboration-settings-changed-xdr-229f71ba-d83b-42a5-b83b-11a641049ed1-57eae916.md) | `OperationName has "Update a partner cross-tenant access setting"` |
| [Cross-tenant Access Settings Organization Outbound Direct Settings Changed](../content/microsoft-entra-id-cross-tenant-access-settings-organization-outbound-direct-settings-changed-xdr-0101e08d-99cd-4a97-a9e0-27649c4369ad-a86cafd7.md) | `OperationName has "Update a partner cross-tenant access setting"` |
| [End-user consent to app with mailbox and offline access delegated scopes](../content/microsoft-entra-id-end-user-consent-to-app-with-mailbox-and-offline-access-delegated-scopes-xdr-43df1e4c-61f8-4ab8-bc86-65eca7ecab9a-6608db3c.md) | `LoggedByService == "Core Directory"`<br>`OperationName == "Consent to application"`<br>`TargetResources has "offline_access"` |
| [External guest invitation followed by Microsoft Entra ID PowerShell signin](../content/microsoft-entra-id-external-guest-invitation-followed-by-microsoft-entra-id-powershell-signin-xdr-acc4c247-aaf7-494b-b5da-17f18863878a-eaaa3e5c.md) | `OperationName == "Invite external user"` |
| [First access credential added to Application or Service Principal where no credential was present](../content/microsoft-entra-id-first-access-credential-added-to-application-or-service-principal-where-no-creden-xdr-2cfc3c6e-f424-4b88-9cc9-c89f482d016a-3f2988ac.md) | `OperationName has "Certificates`<br>`secrets management"` |
| [Guest accounts added in Entra ID Groups other than the ones specified](../content/microsoft-entra-id-guest-accounts-added-in-entra-id-groups-other-than-the-ones-specified-xdr-6ab1f7b2-61b8-442f-bc81-96afe7ad8c53-8ad1beca.md) | `InitiatedBy has_any "CUSTOM DOMAIN NAME#"`<br>`OperationName in "Add member to group,Add owner to group"` |
| [Mail.Read Permissions Granted to Application](../content/microsoft-entra-id-mail.read-permissions-granted-to-application-xdr-2560515c-07d1-434e-87fb-ebe3af267760-50f1d7aa.md) | `ActivityDisplayName has "Consent to application"`<br>`ActivityDisplayName has_any "Add delegated permission grant"` |
| [Microsoft Entra ID Role Management Permission Grant](../content/microsoft-entra-id-microsoft-entra-id-role-management-permission-grant-xdr-1ff56009-db01-4615-8211-d4fda21da02d-f98a96e6.md) | `LoggedByService == "Core Directory"`<br>`OperationName in "Add app role assignment to service principal,Add delegated permission grant"` |
| [Modified domain federation trust settings](../content/microsoft-entra-id-modified-domain-federation-trust-settings-xdr-95dc4ae3-e0f2-48bd-b996-cdd22b90f9af-b619f2df.md) | `OperationName in "Set domain authentication,Set federation settings on domain"` |
| [Multiple admin membership removals from newly created admin.](../content/microsoft-entra-id-multiple-admin-membership-removals-from-newly-created-admin.-xdr-cda5928c-2c1e-4575-9dfa-07568bc27a4f-6864daed.md) |  |
| [NRT Authentication Methods Changed for VIP Users](../content/microsoft-entra-id-nrt-authentication-methods-changed-for-vip-users-xdr-29e99017-e28d-47be-8b9a-c8c711f8a903-e92fa408.md) |  |
| [NRT First access credential added to Application or Service Principal where no credential was present](../content/microsoft-entra-id-nrt-first-access-credential-added-to-application-or-service-principal-where-no-cr-xdr-b6988c32-4f3b-4a45-8313-b46b33061a74-ea5431af.md) | `OperationName has_any "Add service principal,Certificates`<br>`secrets management"` |
| [NRT Modified domain federation trust settings](../content/microsoft-entra-id-nrt-modified-domain-federation-trust-settings-xdr-8540c842-5bbc-4a24-9fb2-a836c0e55a51-f72973d4.md) | `OperationName in "Set domain authentication,Set federation settings on domain"` |
| [NRT New access credential added to Application or Service Principal](../content/microsoft-entra-id-nrt-new-access-credential-added-to-application-or-service-principal-xdr-e42e889a-caaf-4dbb-aec6-371b37d64298-d0d96e0d.md) | `OperationName has_any "Add service principal,Certificates`<br>`secrets management"` |
| [NRT PIM Elevation Request Rejected](../content/microsoft-entra-id-nrt-pim-elevation-request-rejected-xdr-5db427b2-f406-4274-b413-e9fcb29412f8-52998d0d.md) | `ActivityDisplayName == "Add member to role request denied (PIM activation)"`<br>`ResultReason != "RoleAssignmentExists"` |
| [NRT Privileged Role Assigned Outside PIM](../content/microsoft-entra-id-nrt-privileged-role-assigned-outside-pim-xdr-14f6da04-2f96-44ee-9210-9ccc1be6401e-e67b6506.md) | `Identity != "MS-PIM"`<br>`Identity != "MS-PIM-Fairfax"`<br>`LoggedByService == "Core Directory"`<br>`OperationName == "Add member to role"`<br>`OperationName has "Add member to role outside of PIM"` |
| [NRT User added to Microsoft Entra ID Privileged Groups](../content/microsoft-entra-id-nrt-user-added-to-microsoft-entra-id-privileged-groups-xdr-70fc7201-f28e-4ba7-b9ea-c04b96701f13-0b3301ab.md) |  |
| [New User Assigned to Privileged Role](../content/microsoft-entra-id-new-user-assigned-to-privileged-role-xdr-050b9b3d-53d0-4364-a3da-1b678b8211ec-6b9210f0.md) |  |
| [New access credential added to Application or Service Principal](../content/microsoft-entra-id-new-access-credential-added-to-application-or-service-principal-xdr-79566f41-df67-4e10-a703-c38a6213afd8-b5b19619.md) | `OperationName has_any "Add service principal,Certificates`<br>`secrets management"` |
| [New onmicrosoft domain added to tenant](../content/microsoft-entra-id-new-onmicrosoft-domain-added-to-tenant-xdr-4f42b94f-b210-42d1-a023-7fa1c51d969f-8b0bcf75.md) | `AADOperationType == "Add"`<br>`OperationName in "Add unverified domain,Add verified domain"` |
| [PIM Elevation Request Rejected](../content/microsoft-entra-id-pim-elevation-request-rejected-xdr-7d7e20f8-3384-4b71-811c-f5e950e8306c-5d2f250c.md) |  |
| [Possible SignIn from Azure Backdoor](../content/microsoft-entra-id-possible-signin-from-azure-backdoor-xdr-fa00014c-c5f4-4715-8f5b-ba567e19e41e-99803778.md) |  |
| [Privileged Role Assigned Outside PIM](../content/microsoft-entra-id-privileged-role-assigned-outside-pim-xdr-269435e3-1db8-4423-9dfc-9bf59997da1c-b171611d.md) | `Identity != "MS-PIM"`<br>`Identity != "MS-PIM-Fairfax"`<br>`LoggedByService == "Core Directory"`<br>`OperationName == "Add member to role"`<br>`OperationName has "Add member to role outside of PIM"` |
| [Rare application consent](../content/microsoft-entra-id-rare-application-consent-xdr-83ba3057-9ea3-4759-bf6a-933f2e5bc7ee-f5aa4c87.md) |  |
| [Suspicious Entra ID Joined Device Update](../content/microsoft-entra-id-suspicious-entra-id-joined-device-update-xdr-3a3c6835-0086-40ca-b033-a93bf26d878f-4b468cb7.md) | `OperationName == "Update device"` |
| [Suspicious Service Principal creation activity](../content/microsoft-entra-id-suspicious-service-principal-creation-activity-xdr-6852d9da-8015-4b95-8ecf-d9572ee0395d-9c5bf0c0.md) | `OperationName == "Remove service principal"`<br>`OperationName has_all "Update application"` |
| [Suspicious Sign In Followed by MFA Modification](../content/microsoft-entra-id-suspicious-sign-in-followed-by-mfa-modification-xdr-aec77100-25c5-4254-a20a-8027ed92c46c-e11bf560.md) |  |
| [Suspicious application consent for offline access](../content/microsoft-entra-id-suspicious-application-consent-for-offline-access-xdr-3533f74c-9207-4047-96e2-0eb9383be587-36546dd2.md) | `LoggedByService == "Core Directory"`<br>`OperationName in "Add OAuth2PermissionGrant,Add delegated permission grant,Add service principal,Consent to application"`<br>`TargetResources has "offline"` |
| [Suspicious application consent similar to O365 Attack Toolkit](../content/microsoft-entra-id-suspicious-application-consent-similar-to-o365-attack-toolkit-xdr-f948a32f-226c-4116-bddd-d95e91d97eb9-d2c3c56a.md) | `LoggedByService == "Core Directory"`<br>`OperationName in "Add OAuth2PermissionGrant,Add delegated permission grant,Add service principal,Consent to application"` |
| [Suspicious application consent similar to PwnAuth](../content/microsoft-entra-id-suspicious-application-consent-similar-to-pwnauth-xdr-39198934-62a0-4781-8416-a81265c03fd6-c4d68933.md) | `LoggedByService == "Core Directory"`<br>`OperationName in "Add OAuth2PermissionGrant,Add delegated permission grant,Add service principal,Consent to application"`<br>`TargetResources has "offline"` |
| [User Assigned New Privileged Role](../content/microsoft-entra-id-user-assigned-new-privileged-role-xdr-746ddb63-f51b-4563-b449-a8b13cf302ec-c267b9d7.md) | `AADOperationType in "Assign,AssignEligibleRole,CreateRequestGrantedRole,CreateRequestPermanentEligibleRole,CreateRequestPermanentGrantedRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"` |
| [User added to Microsoft Entra ID Privileged Groups](../content/microsoft-entra-id-user-added-to-microsoft-entra-id-privileged-groups-xdr-4d94d4a9-dc96-410a-8dea-4d4d4584188b-51234c54.md) |  |
| [full_access_as_app Granted To Application](../content/microsoft-entra-id-full-access-as-app-granted-to-application-xdr-54e22fed-0ec6-4fb2-8312-2a3809a93f63-2c40a351.md) | `LoggedByService == "Core Directory"`<br>`OperationName == "Consent to application"`<br>`TargetResources has "full_access_as_app"` |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Threat Essentials - Multiple admin membership removals from newly created admin.](../content/securitythreatessentialsolution-threat-essentials-multiple-admin-membership-removals-from-newly-crea-xdr-199978c5-cd6d-4194-b505-8ef5800739df-4dccddbd.md) |  |
| [Threat Essentials - NRT User added to Microsoft Entra ID Privileged Groups](../content/securitythreatessentialsolution-threat-essentials-nrt-user-added-to-microsoft-entra-id-privileged-gr-xdr-0a627f29-f0dd-4924-be92-c3d6dac84367-58b5664f.md) | `LoggedByService == "Core Directory"` |
| [Threat Essentials - User Assigned Privileged Role](../content/securitythreatessentialsolution-threat-essentials-user-assigned-privileged-role-xdr-b09795c9-8dce-47ab-8f75-5a4afb78ef0c-562da041.md) | `AADOperationType in "Assign,AssignEligibleRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"` |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map URL Entity to AuditLogs](../content/threat-intelligence-new-ti-map-url-entity-to-auditlogs-xdr-9991c277-e0a1-4079-8c40-fbfca2705615-85157a07.md) |  |

### Hunting Queries (79)

**In solution [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Risky Sign-in with new MFA method](../content/business-email-compromise-financial-fraud-risky-sign-in-with-new-mfa-method-bfacf634-c75e-4291-998c-ecbc0323d943-114a4a02.md) | `OperationName == "Update user"` |
| [User detection added to privilege groups based in Watchlist](../content/business-email-compromise-financial-fraud-user-detection-added-to-privilege-groups-based-in-watchlist-8c5bc38a-438d-48fb-ae3f-7f356d3e5ba9-ddbfdf3a.md) | `ActivityDisplayName has_any "Add eligible member to role"`<br>`LoggedByService in "Core Directory,PIM"` |

**In solution [Cloud Identity Threat Protection Essentials](../solutions/cloud-identity-threat-protection-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Application Granted EWS Permissions](../content/cloud-identity-threat-protection-essentials-application-granted-ews-permissions-c7941212-4ff9-4d2d-b38d-54d78fa087cc-2ba49c1b.md) | `OperationName has "Add app role assignment to service principal"` |
| [Interactive STS refresh token modifications](../content/cloud-identity-threat-protection-essentials-interactive-sts-refresh-token-modifications-4696e072-aca8-4a4f-bf05-89fddc5ac3c9-f22e226e.md) | `OperationName has "StsRefreshTokenValidFrom"` |
| [User Granted Access and Grants Access to Other Users](../content/cloud-identity-threat-protection-essentials-user-granted-access-and-grants-access-to-other-users-2b6a3882-d601-4298-983b-880f6dc7acdb-c6da3825.md) |  |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Federated Identity Provider Added to Tenant](../content/hybrid-attack-cloud-&-identity-federated-identity-provider-added-to-tenant-f15d8548-1af1-43d3-a726-1ffefb87b303-577b7ffc.md) | `OperationName in "Set domain authentication,Set federation settings on domain"` |
| [MFA Method Added on Risky Account](../content/hybrid-attack-cloud-&-identity-mfa-method-added-on-risky-account-d99ec2df-bcaf-4195-be29-9dd92e8d5e93-90d79d47.md) | `OperationName in "Admin deleted security info,Admin registered security info,Admin updated security info,User changed default security info,User deleted security info,User registered security info,User updated security info"` |
| [Secret Added to Dormant Service Principal](../content/hybrid-attack-cloud-&-identity-secret-added-to-dormant-service-principal-e2294d1a-ae7d-4212-94c8-6ceff148993a-229ee773.md) | `OperationName == "Add service principal credentials"` |
| [Service principal credential change followed by novel SP sign-in](../content/hybrid-attack-cloud-&-identity-service-principal-credential-change-followed-by-novel-sp-sign-in-872ac8db-7642-4907-bcb2-d7822ae6be9c-d99cf1bb.md) |  |
| [Suspicious OAuth App Consent Granting Sensitive Permissions](../content/hybrid-attack-cloud-&-identity-suspicious-oauth-app-consent-granting-sensitive-permissions-470f2af8-2b5d-41d4-9be6-686da24f370a-8a44eb7d.md) | `OperationName in "Add app role assignment to service principal,Add delegated permission grant,Consent to application"` |
| [Suspicious sign-in followed by auth method or role change](../content/hybrid-attack-cloud-&-identity-suspicious-sign-in-followed-by-auth-method-or-role-change-adaf1ceb-db2d-49e9-989f-bf4116f53153-4324add3.md) |  |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Power Apps - Anomalous bulk sharing of Power App to newly created guest users](../content/microsoft-business-applications-power-apps-anomalous-bulk-sharing-of-power-app-to-newly-created-guest-us-169428be-5ed0-4230-9103-c83df89c789a-0624080a.md) |  |

**In solution [UEBA Essentials](../solutions/ueba-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous Entra High-Privilege Role Modification](../content/ueba-essentials-anomalous-entra-high-privilege-role-modification-8741deeb-332e-4061-8873-5086040920e3-adf63a52.md) | `OperationName == "Update user"` |
| [Anomalous High-Privileged Role Assignment](../content/ueba-essentials-anomalous-high-privileged-role-assignment-5aa5083c-1de6-42bb-a128-2ec2aba1de39-89a0f496.md) | `OperationName == "Add member to role"` |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Admin consent granted to application](../content/standalone-content-admin-consent-granted-to-application-0364b6b6-65cf-4ba2-ad0d-9ce80e0ae71e-4b1d0e36.md) | `OperationName == "Consent to application"` |
| [Application registration or update with external redirect URI](../content/standalone-content-application-registration-or-update-with-external-redirect-uri-c4e0baf0-283b-49d7-8b40-a1c72e92a4b2-4881368c.md) | `OperationName in "Add application,Update application"` |
| [Audit rare activity by app](../content/standalone-content-audit-rare-activity-by-app-5d1f3e5f-ae9e-4420-8a87-f5afde580a1d-e4260ee3.md) |  |
| [Break-glass account credentials or MFA modified](../content/standalone-content-break-glass-account-credentials-or-mfa-modified-67657f61-a999-4c64-9093-e988d8d98f63-576ab707.md) |  |
| [Break-glass account role or group membership changed](../content/standalone-content-break-glass-account-role-or-group-membership-changed-4f529b32-a4ed-40d0-b40b-7ac337a705be-db47f7b8.md) | `OperationName in "Add member to group,Add member to role,Add member to role.,Add owner to group,Remove member from group,Remove member from role,Remove member from role.,Remove owner from group"`<br>`OperationName has "Add"`<br>`OperationName has "owner"` |
| [Bulk admin-initiated password reset across multiple accounts](../content/standalone-content-bulk-admin-initiated-password-reset-across-multiple-accounts-0490ce45-3f01-48e2-a042-3ba0c3e559bc-f6472eda.md) |  |
| [Bulk role assignments performed by the same actor in a short window](../content/standalone-content-bulk-role-assignments-performed-by-the-same-actor-in-a-short-window-8d2cc40f-f0e0-49bf-8983-164f7be3975d-39bbfebc.md) |  |
| [Conditional Access policy disabled or deleted](../content/standalone-content-conditional-access-policy-disabled-or-deleted-0456a783-2fd9-4e07-aa05-4aa0afdab0a6-8da2e27a.md) | `OperationName in "Delete conditional access policy,Update conditional access policy"` |
| [Conditional Access policy exclusion added](../content/standalone-content-conditional-access-policy-exclusion-added-a14106c1-af19-41fb-9fbd-6d9ef402537b-abbd9031.md) | `OperationName == "Update conditional access policy"` |
| [Consent to Application discovery](../content/standalone-content-consent-to-application-discovery-b09d6e57-c48b-491d-9c2b-ab73018e6534-7bcf5671.md) | `OperationName == "Consent to application"`<br>`OperationName != "Consent to application"` |
| [Entra ID account performs privileged operation shortly after admin password reset](../content/standalone-content-entra-id-account-performs-privileged-operation-shortly-after-admin-password-reset-a7589e25-ff97-48ab-aa2f-8de1df7ed9c0-c834fdeb.md) | `OperationName in "Reset user password,Reset user password."` |
| [Entra ID application consent investigation](../content/standalone-content-entra-id-application-consent-investigation-35da015c-c95c-4bf4-9fea-89ba15f33145-c60f6856.md) | `OperationName == "Consent to application"`<br>`OperationName != "Consent to application"` |
| [Entra ID named location deleted or modified](../content/standalone-content-entra-id-named-location-deleted-or-modified-ef54a29b-136c-42a3-9d37-49fd67e2598b-2cd74715.md) | `OperationName in "Add named location,Delete named location,Update named location"` |
| [Entra ID successful sign-in after account disabled](../content/standalone-content-entra-id-successful-sign-in-after-account-disabled-a48850af-8d89-4f31-9a6c-d0217f5ea4f6-d92c8d4e.md) | `OperationName in "Disable account,Enable account"`<br>`ResultType == "0"` |
| [Failed service logon attempt by user account with available AuditData](../content/standalone-content-failed-service-logon-attempt-by-user-account-with-available-auditdata-22f33a4c-e60f-4817-bbfe-9e2ed33cb596-0585369b.md) |  |
| [Federated domain added to Entra ID tenant](../content/standalone-content-federated-domain-added-to-entra-id-tenant-902e4b5a-4e6a-46e1-a897-4cdbda0693b3-51cfb58c.md) | `OperationName == "Set domain authentication"` |
| [Federated identity credential added to Entra ID application or service principal](../content/standalone-content-federated-identity-credential-added-to-entra-id-application-or-service-principal-2a7c50a9-5172-4ea3-8a59-b89e8117fc2c-0168b310.md) | `OperationName in "Update application,Update service principal"` |
| [Guest or external account added to a privileged Entra ID role](../content/standalone-content-guest-or-external-account-added-to-a-privileged-entra-id-role-abed6064-9406-4171-a961-5fd38de5f79a-29f73c4f.md) | `OperationName in "Add member to role,Add member to role."` |
| [Guest user account type changed to member](../content/standalone-content-guest-user-account-type-changed-to-member-d7684f21-18c0-4597-b79f-1ae5f2c7ab86-f8c66a44.md) | `OperationName == "Update user"` |
| [High-privilege application role assigned to service principal](../content/standalone-content-high-privilege-application-role-assigned-to-service-principal-840c673e-a712-49eb-a6a9-6759d5259c4b-461cb93b.md) | `OperationName == "Add app role assignment to service principal"` |
| [Inactive or new account signins](../content/standalone-content-inactive-or-new-account-signins-847c2652-547d-4d5f-9b71-d2f8d81eac62-a5fd3c40.md) | `OperationName == "Add user"` |
| [Member or owner added to a role-assignable group within 24 hours of its creation](../content/standalone-content-member-or-owner-added-to-a-role-assignable-group-within-24-hours-of-its-creation-17b75367-3b4e-4292-b985-30112acc2de0-f00086f1.md) | `OperationName in "Add group,Add member to group,Add owner to group"` |
| [New owner added to Entra ID service principal](../content/standalone-content-new-owner-added-to-entra-id-service-principal-a15c8f25-9e6c-4d1f-b685-b5113fe58307-183be4c7.md) | `OperationName == "Add owner to service principal"` |
| [New service principal granted admin consent within one hour of creation](../content/standalone-content-new-service-principal-granted-admin-consent-within-one-hour-of-creation-dc9c0f2a-68f4-4415-aa7e-81d87149c222-d0696078.md) | `OperationName in "Add app role assignment to service principal,Add service principal,Consent to application"` |
| [OAuth application consent to high-risk permission scope](../content/standalone-content-oauth-application-consent-to-high-risk-permission-scope-2a166359-a104-4d72-93ae-643ae69bf801-772e9f50.md) | `OperationName == "Consent to application"` |
| [OAuth application redirect URI modified](../content/standalone-content-oauth-application-redirect-uri-modified-32cf350a-01f8-4c84-9e47-4302e275eda3-a873a2a6.md) | `OperationName == "Update application"` |
| [OAuth consent to high-risk permission by a new or rarely seen application](../content/standalone-content-oauth-consent-to-high-risk-permission-by-a-new-or-rarely-seen-application-c449826b-d6d0-4ac8-8dad-19acc3fc75a7-6627d942.md) | `OperationName == "Consent to application"` |
| [Phone authentication method registered by an administrator](../content/standalone-content-phone-authentication-method-registered-by-an-administrator-7bd1934b-efb9-42c8-8b58-6706a542e18b-445669d0.md) | `OperationName == "Admin registered security info"`<br>`ResultReason == "Admin registered phone method for user"` |
| [Privileged Entra ID account sign-in via legacy authentication protocol](../content/standalone-content-privileged-entra-id-account-sign-in-via-legacy-authentication-protocol-57579898-8421-42a9-a7a1-bf7c777bd355-4f0eb826.md) |  |
| [Privileged directory role assigned outside PIM workflow](../content/standalone-content-privileged-directory-role-assigned-outside-pim-workflow-2df6ff4f-f90f-4158-ac4a-98c1b23d9e18-e097cfc4.md) | `OperationName in "Add member to role,Add member to role."` |
| [Privileged role assigned to newly created account](../content/standalone-content-privileged-role-assigned-to-newly-created-account-1bb5e930-18be-454d-b0d9-351eef15871a-133953c6.md) | `OperationName in "Add member to role,Add member to role.,Add user"` |
| [Rare Audit activity initiated by App](../content/standalone-content-rare-audit-activity-initiated-by-app-5c799718-b361-4a91-9cb2-0c291e602707-841dc178.md) |  |
| [Rare Audit activity initiated by User](../content/standalone-content-rare-audit-activity-initiated-by-user-ea107ccc-2b80-410e-96e1-be6607ce293b-bec1e298.md) |  |
| [Rare domains seen in Cloud Logs](../content/standalone-content-rare-domains-seen-in-cloud-logs-66fb97d1-55c3-4268-ac22-b9742d0fdccc-81d64f4e.md) |  |
| [Role-assignable group created](../content/standalone-content-role-assignable-group-created-745c2179-a7db-4185-90c1-b33d78c5a6ac-c4a830ba.md) | `OperationName == "Add group"` |
| [Service principal credential added by user granted privileged role in last 24 hours](../content/standalone-content-service-principal-credential-added-by-user-granted-privileged-role-in-last-24-hours-661d71d1-98a4-464f-bb6b-fc3c39499b3f-d2c65578.md) | `OperationName in "Add member to role,Add member to role.,Add service principal credentials,Update application – Certificates`<br>`secrets management"` |
| [Service principal credential addition by non-historical actor](../content/standalone-content-service-principal-credential-addition-by-non-historical-actor-4519bc3b-1849-4f37-b98b-6e8d67b34c71-1c253dcd.md) | `OperationName in "Add service principal credentials,Update application – Certificates`<br>`secrets management"` |
| [Service principal credential addition followed by immediate sign-in](../content/standalone-content-service-principal-credential-addition-followed-by-immediate-sign-in-02a6931e-0a49-4f78-b535-1947273c5384-957de483.md) | `OperationName == "Add service principal credentials"` |
| [Service principal or application credential addition by a rarely observed actor](../content/standalone-content-service-principal-or-application-credential-addition-by-a-rarely-observed-actor-138381e3-95d5-4d21-ab0b-13f941b82acc-e4e5a87e.md) |  |
| [Sign-in from unseen IP within 60 minutes of MFA disabled for account](../content/standalone-content-sign-in-from-unseen-ip-within-60-minutes-of-mfa-disabled-for-account-3140d3e9-f87c-48aa-8d81-1b78b6c5d7bf-214ee023.md) |  |
| [Temporary Access Pass created for user account](../content/standalone-content-temporary-access-pass-created-for-user-account-a9d39b89-25ed-4233-a825-9640ec77d83d-aeebb76a.md) | `OperationName in "Admin registered security info,Create Temporary Access Pass method for user,Update user"` |
| [Tenant authentication methods policy changed](../content/standalone-content-tenant-authentication-methods-policy-changed-92acf0e0-77e2-4149-905f-779cca97a591-97910bab.md) | `OperationName == "Authentication Methods Policy Update"` |
| [Tenant default user permissions (authorization policy) changed](../content/standalone-content-tenant-default-user-permissions-authorization-policy-changed-9d54d86c-a3ad-462f-b0fe-7bdf6ff5e0df-62880d41.md) | `OperationName == "Update authorization policy"` |
| [Tenant device registration policy changed](../content/standalone-content-tenant-device-registration-policy-changed-8a52011e-eb8a-42ea-85a4-7bfc354db2a3-629ab851.md) | `OperationName == "Set device registration policies"` |
| [Tracking Password Changes](../content/standalone-content-tracking-password-changes-bac44fe4-c0bc-4e90-aa48-2e346fda803f-28bae834.md) |  |
| [User Granted Access and associated audit activity](../content/standalone-content-user-granted-access-and-associated-audit-activity-0da142a4-b3ad-4bb6-b01d-03b572743fe9-47bd5e14.md) |  |
| [User Granted Access and created resources](../content/standalone-content-user-granted-access-and-created-resources-b6baa3bb-a231-4e50-8ad1-4e28a958a0d3-539e3d9e.md) | `OperationName has "Create"` |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Account Added to Privileged PIM Group](../content/github-only-account-added-to-privileged-pim-group-67ca982d-9d61-48cb-a409-acf029ed7311-86300711.md) | `AADOperationType == "CreateRequestEligibleRole"`<br>`ActivityDisplayName == "Add eligible member to role in PIM requested (timebound)"`<br>`TargetResources has_any "-PRIV"` |
| [Account MFA Modifications](../content/github-only-account-mfa-modifications-a3a09840-1022-4267-b9e1-d6c9799ed38a-47587ea8.md) | `OperationName in "Admin deleted security info,Admin registered security info,Admin updated security info,User changed default security info,User deleted security info,User registered all required security info,User registered security info,User started security info registration"` |
| [Approved Access Packages Details](../content/github-only-approved-access-packages-details-aff7eb5f-3359-48ab-b73b-6c466d3806dc-eab499eb.md) | `OperationName in "Approve access package assignment request,Request approved,User requests access package assignment"` |
| [BitLocker Key Retrieval](../content/github-only-bitlocker-key-retrieval-8ea8b2af-f1ce-4464-964c-6763641cc4f6-15a3a6bb.md) | `OperationName == "Read BitLocker key"` |
| [Critical user management operations followed by disabling of System Restore from admin account](../content/github-only-critical-user-management-operations-followed-by-disabling-of-system-restore-from-admin-accou-dcc15282-2bcb-496e-84db-3c90d0dc0a0c-dedc200e.md) |  |
| [Dormant User Update MFA and Logs In](../content/github-only-dormant-user-update-mfa-and-logs-in-a67834b0-3359-40be-bf11-71faac93b509-e1f0ddc9.md) |  |
| [Dormant User Update MFA and Logs In - UEBA](../content/github-only-dormant-user-update-mfa-and-logs-in-ueba-6adc74fb-37f9-4187-ba7c-84269b09a485-ad8c1897.md) | `OperationName == "User registered security info"`<br>`ResultType == "0"` |
| [High Risk Sign In Around Authentication Method Added or Device Registration](../content/github-only-high-risk-sign-in-around-authentication-method-added-or-device-registration-d61c3213-77ba-4998-8818-1da2f85dacdf-af95e228.md) |  |
| [Invited Guest User but not redeemed Invite for longer period.](../content/github-only-invited-guest-user-but-not-redeemed-invite-for-longer-period.-1ad620f0-fee4-4bb7-a2b3-62af7f18332b-ed65f3d1.md) | `OperationName in "Invite external user,Redeem external user invite"` |
| [Multiple Entra ID Admins Removed](../content/github-only-multiple-entra-id-admins-removed-18793540-3b93-4a7f-8e30-871291a1c6cf-49eec3ae.md) | `Identity !has "MS-PIM"`<br>`OperationName in "Remove eligible member from role,Remove member from role"` |
| [OAuth Application Required Resource Access Update](../content/github-only-oauth-application-required-resource-access-update-665e6075-3a3f-42c0-a6c7-7e83dc44f281-a8e15d97.md) | `ActivityDisplayName has_any "Update application"` |
| [Privileged Account Password Changes](../content/github-only-privileged-account-password-changes-d9cccaf9-d15e-4731-a62a-06d76e9c5e67-592fbe65.md) | `OperationName has_any "password,security info"` |
| [Risky Sign-in with Device Registration](../content/github-only-risky-sign-in-with-device-registration-f9f8b17c-52ed-4fd1-8edd-6278b6e2669f-6359d664.md) |  |
| [SQL Alert Correlation with CommonSecurityLogs and AuditLogs](../content/github-only-sql-alert-correlation-with-commonsecuritylogs-and-auditlogs-dc5adcc9-70ab-4fba-8690-f57767e8ca02-cdd2aa29.md) | `LoggedByService == "Core Directory"` |
| [Storage Account Key Enumeration](../content/github-only-storage-account-key-enumeration-f19f913f-292a-41ed-9ac0-f3ea5e703d36-1724f133.md) | `LoggedByService == "Core Directory"` |
| [Storage Alerts Correlation with CommonSecurityLogs & AuditLogs](../content/github-only-storage-alerts-correlation-with-commonsecuritylogs-&-auditlogs-860a8df2-8d19-4c60-bf61-de1c02422797-30bd1fb3.md) | `LoggedByService == "Core Directory"` |
| [Successful Sign-In From Non-Compliant Device with bulk download activity](../content/github-only-successful-sign-in-from-non-compliant-device-with-bulk-download-activity-a5bb38e3-5ee2-47fe-a65d-c3c9341112ef-2c20eff5.md) |  |
| [Unfamiliar Signin Correlation with AzurePortal Signin Attempts and AuditLogs](../content/github-only-unfamiliar-signin-correlation-with-azureportal-signin-attempts-and-auditlogs-6962473c-bcb8-421d-a0db-826078cad280-15192c3c.md) | `OperationName has_any "Add member to role"` |

### Workbooks (28)

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `OperationName in "Add member to role,Add user,AzureFirewallIDSLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create"`<br>`OperationName contains "delete"`<br>`OperationName contains "lockbox"`<br>`OperationName contains "remove"`<br>`OperationName contains "update"`

| Workbook |
|:-------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `OperationName contains "PIM"`

| Workbook |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `OperationName in "Add member to role,Add user,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "Add"`<br>`OperationName contains "Audit"`<br>`OperationName contains "Change"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Log"`<br>`OperationName contains "Monitor"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationName contains "Update"`<br>`OperationName contains "Write"`<br>`OperationName contains "reset"`

| Workbook |
|:-------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `OperationName in "Add member to role,Add user,Consent to application,Reset user password,Update user"`<br>`OperationName == "Sign-in activity"`<br>`OperationName != "Consent to application"`

| Workbook |
|:-------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `OperationName in "Add member to role,Add user,Consent to application,Reset user password,Update user"`<br>`OperationName == "Sign-in activity"`<br>`OperationName != "Consent to application"`

| Workbook |
|:-------------|
| [GDPRComplianceAndDataSecurity](../content/gdpr-compliance-&-data-security-gdprcomplianceanddatasecurity-a0958a9a.md) |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):** `OperationName in "Add app role assignment to service principal,Add delegated permission grant,Add service principal credentials,Admin deleted security info,Admin registered security info,Admin updated security info,Consent to application,GetBlob,ListBlobs,ListBlobsHierarchySegment,ListContainersSegment,Set domain authentication,Set federation settings on domain,User changed default security info,User deleted security info,User registered security info,User updated security info"`<br>`OperationName has_any "clusterrolebindings,rolebindings"`<br>`OperationName has_any "cronjobs,daemonsets"`<br>`OperationName has_any "cronjobs/create,daemonsets/create"`

| Workbook |
|:-------------|
| [HybridAttack-Cloud&Identity](../content/hybrid-attack-cloud-&-identity-hybridattack-cloud&identity-847f4a4f.md) |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Lumen-Threat-Feed-Overview](../content/lumen-defender-threat-feed-lumen-threat-feed-overview-139c887c.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,Reset user password,Update user"`<br>`OperationName !contains "external"`<br>`OperationName !contains "invite"`<br>`OperationName !contains "licnense"`<br>`OperationName contains "group"`<br>`OperationName contains "member"`<br>`OperationName contains "principal"`<br>`OperationName contains "role"`<br>`OperationName contains "user"`

| Workbook |
|:-------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureActiveDirectoryAuditLogs](../content/microsoft-entra-id-azureactivedirectoryauditlogs-03b0be29.md) |  |
| [ConditionalAccessSISM](../content/microsoft-entra-id-conditionalaccesssism-90abe712.md) | `OperationName in "Add conditional access policy,Add member to group,Add member to restricted management administrative unit,Delete conditional access policy,Remove member from group,Remove member from restricted management administrative unit,Update conditional access policy,Update group"` |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `OperationName in "Add member to role,Add user,Consent to application,Create Deployment,Create or Update Virtual Machine,Create role assignment,List Storage Account Keys,Reset user password,Update user"`<br>`OperationName in "Set domain authentication,Set federation settings on domain,Sign-in activity"`<br>`OperationName != "Consent to application"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Update"`<br>`OperationName contains "delet"`<br>`OperationName contains "delete"`<br>`OperationName contains "remove"`<br>`OperationName has "Create"`<br>`OperationName has_any "Create,Update"`<br>`OperationName has_any "Ip,Security Rule"`

| Workbook |
|:-------------|
| [InsiderRiskManagement](../content/microsoftpurviewinsiderriskmanagement-insiderriskmanagement-37830b82.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `OperationName contains "Delete"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`

| Workbook |
|:-------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |

**In solution [SOC Handbook](../solutions/soc-handbook.md):** `AdditionalDetails contains "fraud"`<br>`OperationName == "Consent to application"`<br>`OperationName == "Disable Strong Authentication"`<br>`OperationName contains "password"`

| Workbook |
|:-------------|
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `OperationName has_any "Add directory role member,Add member to role,Add user,Create user,Role assignment,Update user"`<br>`OperationName has_any "directory write,policy update,role assignment,role update"`

| Workbook |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-6426e0a3.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,AzureFirewallThreatIntelLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`

| Workbook |
|:-------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AI Governance](../content/github-only-ai-governance-08f8560f.md) |  |
| [Azure Log Coverage](../content/github-only-azure-log-coverage-8fd54311.md) |  |
| [Azure Threat Research Matrix Workbook](../content/github-only-azure-threat-research-matrix-workbook-b16cf121.md) | `ActivityDisplayName == "User has elevated their access to User Access Administrator for their Azure Resources"`<br>`OperationName in "Add application,Add conditional access policy,Delete conditional access policy,Invite external user,Redeem external user invite,Update application – Certificates`<br>`secrets management,Update conditional access policy"`<br>`OperationName in "Add service principal,Add user,Admin deleted security info,Admin registered security info,Admin updated security info,Register device,Unregister device,User changed default security info,User deleted security info,User registered security info"`<br>`OperationName has "Add app role assignment to service principal"`<br>`OperationName has "Add delegated permission grant"`<br>`OperationName has "Consent to application"`<br>`OperationName has_any "Update user"`<br>`TargetResources has_any "Guest"` |
| [ConditionalAccessTrendsandChanges](../content/github-only-conditionalaccesstrendsandchanges-114c89ab.md) |  |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) | `AdditionalDetails != "MFA requirement satisfied by claim in the token"`<br>`AdditionalDetails != "MFA requirement skipped due to remembered device"`<br>`OperationName in "Add app role assignment grant to user,Add application,Add group,Add member to role,Add member to role completed (PIM activation),Add user,Create access package,Reset user password,Update conditional access policy,Update user,User requests access package assignment"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create access package"`<br>`OperationName contains "permanent"`<br>`OperationName has "User requests access package assignment"`<br>`OperationName has "application"` |
| [Investigation Insights](../content/github-only-investigation-insights-d9dbec57.md) | `AdditionalDetails contains "fraud"`<br>`OperationName == "Consent to application"`<br>`OperationName == "Disable Strong Authentication"`<br>`OperationName contains "password"` |
| [Microsoft Entra ID Audit logs](../content/github-only-microsoft-entra-id-audit-logs-8317e43f.md) | `SourceSystem == "Azure AD"` |
| [Microsoft Security Feature & Telemetry Utilization](../content/github-only-microsoft-security-feature-&-telemetry-utilization-6e7bf37f.md) |  |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |
| [Sentinel Workspace Recon Tools](../content/github-only-sentinel-workspace-recon-tools-a6023dc5.md) |  |
| [SolarWinds Post Compromise Hunting](../content/github-only-solarwinds-post-compromise-hunting-75a81db2.md) | `ActivityDisplayName in "Add delegated permission grant,Consent to application"`<br>`OperationName == "Add member to group"`<br>`OperationName in "Set domain authentication,Set federation settings on domain"`<br>`OperationName has_any "Add service principal,Certificates`<br>`secrets management"` |
| [User Analytics](../content/github-only-user-analytics-431a02ba.md) | `ActivityDisplayName == "Add member to role"` |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) | `AdditionalDetails != "MFA requirement satisfied by claim in the token"`<br>`AdditionalDetails != "MFA requirement skipped due to remembered device"`<br>`OperationName in "Add app role assignment grant to user,Add application,Add group,Add member to role,Add member to role completed (PIM activation),Add user,Create access package,Reset user password,Update conditional access policy,Update user,User requests access package assignment"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create access package"`<br>`OperationName contains "permanent"`<br>`OperationName has "User requests access package assignment"`<br>`OperationName has "application"` |

### Defender Workbooks (10)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |  |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) |  |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |  |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |  |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Entra ID Audit logs](../content/microsoft-entra-id-microsoft-entra-id-audit-logs-e10c840c-9ead-500e-959a-db267f2edfa4-600524ea.md) |  |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Insider Risk Management](../content/microsoftpurviewinsiderriskmanagement-insider-risk-management-a64cd54c-4dbc-5796-854d-1516c9fe1892-0584c18a.md) |  |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |  |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-92992aac-b0c0-5748-9d46-9439c3d9a2b7-2062b30a.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |  |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.azureadgraph/tenants`
- `microsoft.graph/tenants`

## Selection Criteria Summary (113 criteria, 210 total references)

References by type: 0 connectors, 210 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `OperationName == "Update conditional access policy"` | - | 13 | - | - | **13** |
| `OperationName == "Update user"` | - | 8 | - | - | **8** |
| `OperationName has "Update a partner cross-tenant access setting"` | - | 8 | - | - | **8** |
| `OperationName in "Set domain authentication,Set federation settings on domain"` | - | 6 | - | - | **6** |
| `OperationName has_any "Add service principal,Certificates`<br>`secrets management"` | - | 6 | - | - | **6** |
| `OperationName == "Invite external user"` | - | 5 | - | - | **5** |
| `LoggedByService == "Core Directory"` | - | 5 | - | - | **5** |
| `OperationName in "Add user,Delete user"` | - | 4 | - | - | **4** |
| `LoggedByService == "Core Directory"`<br>`OperationName in "Add OAuth2PermissionGrant,Add delegated permission grant,Add service principal,Consent to application"`<br>`TargetResources has "offline"` | - | 4 | - | - | **4** |
| `Identity != "MS-PIM"`<br>`Identity != "MS-PIM-Fairfax"`<br>`LoggedByService == "Core Directory"`<br>`OperationName == "Add member to role"`<br>`OperationName has "Add member to role outside of PIM"` | - | 4 | - | - | **4** |
| `AADOperationType == "Assign"`<br>`LoggedByService == "Core Directory"`<br>`OperationName == "Add app role assignment to service principal"` | - | 3 | - | - | **3** |
| `LoggedByService == "Core Directory"`<br>`OperationName in "Add app role assignment to service principal,Add delegated permission grant"` | - | 3 | - | - | **3** |
| `ActivityDisplayName == "Add member to role request denied (PIM activation)"`<br>`ResultReason != "RoleAssignmentExists"` | - | 3 | - | - | **3** |
| `AADOperationType in "Assign,AssignEligibleRole,CreateRequestGrantedRole,CreateRequestPermanentEligibleRole,CreateRequestPermanentGrantedRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"` | - | 3 | - | - | **3** |
| `OperationName == "Add user"` | - | 3 | - | - | **3** |
| `OperationName == "Consent to application"` | - | 3 | - | - | **3** |
| `OperationName == "Add member to role completed (PIM activation)"` | - | 2 | - | - | **2** |
| `ActivityDisplayName == "User registered security info"`<br>`LoggedByService == "Authentication Methods"` | - | 2 | - | - | **2** |
| `OperationName has "Add eligible member"` | - | 2 | - | - | **2** |
| `AADOperationType in "Assign,AssignEligibleRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"`<br>`OperationName in "Invite external user,Redeem external user invite"`<br>`OperationName has "Invite external user"`<br>`OperationName has "Redeem external user invite"` | - | 2 | - | - | **2** |
| `OperationName == "Update application"` | - | 2 | - | - | **2** |
| `Identity != "MS-PIM"`<br>`Identity != "MS-PIM-Fairfax"` | - | 2 | - | - | **2** |
| `ActivityDisplayName == "User has elevated their access to User Access Administrator for their Azure Resources"` | - | 2 | - | - | **2** |
| `OperationName == "Delete conditional access policy"` | - | 2 | - | - | **2** |
| `OperationName == "Add conditional access policy"` | - | 2 | - | - | **2** |
| `OperationName == "Update group"` | - | 2 | - | - | **2** |
| `OperationName in "Add service principal credentials,Consent to application"` | - | 2 | - | - | **2** |
| `OperationName has "Add a partner to cross-tenant access setting"` | - | 2 | - | - | **2** |
| `OperationName has "Delete partner specific cross-tenant access setting"` | - | 2 | - | - | **2** |
| `LoggedByService == "Core Directory"`<br>`OperationName == "Consent to application"`<br>`TargetResources has "offline_access"` | - | 2 | - | - | **2** |
| `LoggedByService == "Core Directory"`<br>`OperationName == "Consent to application"`<br>`TargetResources has "full_access_as_app"` | - | 2 | - | - | **2** |
| `OperationName has "Certificates`<br>`secrets management"` | - | 2 | - | - | **2** |
| `InitiatedBy has_any "CUSTOM DOMAIN NAME#"`<br>`OperationName in "Add member to group,Add owner to group"` | - | 2 | - | - | **2** |
| `ActivityDisplayName has "Consent to application"`<br>`ActivityDisplayName has_any "Add delegated permission grant"` | - | 2 | - | - | **2** |
| `LoggedByService == "Core Directory"`<br>`OperationName in "Add OAuth2PermissionGrant,Add delegated permission grant,Add service principal,Consent to application"` | - | 2 | - | - | **2** |
| `AADOperationType == "Add"`<br>`OperationName in "Add unverified domain,Add verified domain"` | - | 2 | - | - | **2** |
| `OperationName has "Consent to application"` | - | 2 | - | - | **2** |
| `OperationName == "Update device"` | - | 2 | - | - | **2** |
| `OperationName == "Remove service principal"`<br>`OperationName has_all "Update application"` | - | 2 | - | - | **2** |
| `AADOperationType in "Assign,AssignEligibleRole"`<br>`ActivityDisplayName has_any "Add eligible member to role"` | - | 2 | - | - | **2** |
| `OperationName == "Add app role assignment to service principal"` | - | 2 | - | - | **2** |
| `AADOperationType == "CreateRequestEligibleRole"`<br>`ActivityDisplayName == "Add eligible member to role in PIM requested (timebound)"`<br>`TargetResources has_any "-PRIV"` | - | 2 | - | - | **2** |
| `OperationName == "Add service principal credentials"` | - | 2 | - | - | **2** |
| `OperationName == "Consent to application"`<br>`OperationName != "Consent to application"` | - | 2 | - | - | **2** |
| `OperationName in "Add member to role,Add member to role."` | - | 2 | - | - | **2** |
| `OperationName in "Add member to role,Add user,Consent to application,Reset user password,Update user"`<br>`OperationName == "Sign-in activity"`<br>`OperationName != "Consent to application"` | - | 2 | - | - | **2** |
| `AdditionalDetails contains "fraud"`<br>`OperationName == "Consent to application"`<br>`OperationName == "Disable Strong Authentication"`<br>`OperationName contains "password"` | - | 2 | - | - | **2** |
| `AdditionalDetails != "MFA requirement satisfied by claim in the token"`<br>`AdditionalDetails != "MFA requirement skipped due to remembered device"`<br>`OperationName in "Add app role assignment grant to user,Add application,Add group,Add member to role,Add member to role completed (PIM activation),Add user,Create access package,Reset user password,Update conditional access policy,Update user,User requests access package assignment"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create access package"`<br>`OperationName contains "permanent"`<br>`OperationName has "User requests access package assignment"`<br>`OperationName has "application"` | - | 2 | - | - | **2** |
| `ActivityDisplayName has_any "Add eligible member to role"` | - | 1 | - | - | **1** |
| `OperationName == "Admin registered security info"`<br>`ResultReason == "Admin registered temporary access pass method for user"` | - | 1 | - | - | **1** |
| `OperationName in "Add application,Add user sponsor"` | - | 1 | - | - | **1** |
| `OperationName has_any "Update Application,Update Service principal"`<br>`TargetResources has "AppIdentifierUri"` | - | 1 | - | - | **1** |
| `OperationName == "Update Application"`<br>`TargetResources has "AppAddress"` | - | 1 | - | - | **1** |
| `OperationName == "Authentication Strength Policy Update"` | - | 1 | - | - | **1** |
| `OperationName has_any "Update Application,Update Service principal"` | - | 1 | - | - | **1** |
| `OperationName == "Add owner to application"` | - | 1 | - | - | **1** |
| `OperationName == "Update role setting in PIM"` | - | 1 | - | - | **1** |
| `OperationName has "conditional access policy"` | - | 1 | - | - | **1** |
| `OperationName in "Create a partner cross-tenant identity sync setting,Update a partner cross-tenant identity sync setting"` | - | 1 | - | - | **1** |
| `OperationName == "Update security defaults"` | - | 1 | - | - | **1** |
| `OperationName has_all "member to role"` | - | 1 | - | - | **1** |
| `OperationName == "Add User"` | - | 1 | - | - | **1** |
| `ActivityDisplayName has "Disable PIM Alert"`<br>`LoggedByService == "PIM"` | - | 1 | - | - | **1** |
| `ActivityDisplayName has_any "Add eligible member to role"`<br>`LoggedByService in "Core Directory,PIM"` | - | 1 | - | - | **1** |
| `OperationName has "Add app role assignment to service principal"` | - | 1 | - | - | **1** |
| `OperationName has "StsRefreshTokenValidFrom"` | - | 1 | - | - | **1** |
| `OperationName in "Add app role assignment to service principal,Add delegated permission grant,Consent to application"` | - | 1 | - | - | **1** |
| `OperationName in "Admin deleted security info,Admin registered security info,Admin updated security info,User changed default security info,User deleted security info,User registered security info,User updated security info"` | - | 1 | - | - | **1** |
| `OperationName == "Add member to role"` | - | 1 | - | - | **1** |
| `OperationName in "Admin deleted security info,Admin registered security info,Admin updated security info,User changed default security info,User deleted security info,User registered all required security info,User registered security info,User started security info registration"` | - | 1 | - | - | **1** |
| `OperationName in "Add application,Update application"` | - | 1 | - | - | **1** |
| `ActivityDisplayName has_any "Update application"` | - | 1 | - | - | **1** |
| `OperationName in "Approve access package assignment request,Request approved,User requests access package assignment"` | - | 1 | - | - | **1** |
| `OperationName == "Authentication Methods Policy Update"` | - | 1 | - | - | **1** |
| `OperationName == "Read BitLocker key"` | - | 1 | - | - | **1** |
| `OperationName in "Add member to group,Add member to role,Add member to role.,Add owner to group,Remove member from group,Remove member from role,Remove member from role.,Remove owner from group"`<br>`OperationName has "Add"`<br>`OperationName has "owner"` | - | 1 | - | - | **1** |
| `OperationName in "Delete conditional access policy,Update conditional access policy"` | - | 1 | - | - | **1** |
| `OperationName == "Set device registration policies"` | - | 1 | - | - | **1** |
| `OperationName == "Set domain authentication"` | - | 1 | - | - | **1** |
| `OperationName in "Add member to role,Add member to role.,Add service principal credentials,Update application – Certificates`<br>`secrets management"` | - | 1 | - | - | **1** |
| `OperationName in "Add group,Add member to group,Add owner to group"` | - | 1 | - | - | **1** |
| `OperationName in "Add named location,Delete named location,Update named location"` | - | 1 | - | - | **1** |
| `OperationName in "Add app role assignment to service principal,Add service principal,Consent to application"` | - | 1 | - | - | **1** |
| `OperationName in "Invite external user,Redeem external user invite"` | - | 1 | - | - | **1** |
| `OperationName in "Reset user password,Reset user password."` | - | 1 | - | - | **1** |
| `OperationName == "Admin registered security info"`<br>`ResultReason == "Admin registered phone method for user"` | - | 1 | - | - | **1** |
| `OperationName in "Add member to role,Add member to role.,Add user"` | - | 1 | - | - | **1** |
| `OperationName == "Add group"` | - | 1 | - | - | **1** |
| `OperationName in "Add service principal credentials,Update application – Certificates`<br>`secrets management"` | - | 1 | - | - | **1** |
| `OperationName in "Update application,Update service principal"` | - | 1 | - | - | **1** |
| `OperationName == "Add owner to service principal"` | - | 1 | - | - | **1** |
| `OperationName in "Admin registered security info,Create Temporary Access Pass method for user,Update user"` | - | 1 | - | - | **1** |
| `OperationName == "Update authorization policy"` | - | 1 | - | - | **1** |
| `OperationName == "User registered security info"`<br>`ResultType == "0"` | - | 1 | - | - | **1** |
| `OperationName has_any "password,security info"` | - | 1 | - | - | **1** |
| `OperationName in "Disable account,Enable account"`<br>`ResultType == "0"` | - | 1 | - | - | **1** |
| `OperationName has_any "Add member to role"` | - | 1 | - | - | **1** |
| `OperationName has "Create"` | - | 1 | - | - | **1** |
| `Identity !has "MS-PIM"`<br>`OperationName in "Remove eligible member from role,Remove member from role"` | - | 1 | - | - | **1** |
| `OperationName in "Add member to role,Add user,AzureFirewallIDSLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create"`<br>`OperationName contains "delete"`<br>`OperationName contains "lockbox"`<br>`OperationName contains "remove"`<br>`OperationName contains "update"` | - | 1 | - | - | **1** |
| `OperationName contains "PIM"` | - | 1 | - | - | **1** |
| `OperationName in "Add member to role,Add user,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "Add"`<br>`OperationName contains "Audit"`<br>`OperationName contains "Change"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Log"`<br>`OperationName contains "Monitor"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationName contains "Update"`<br>`OperationName contains "Write"`<br>`OperationName contains "reset"` | - | 1 | - | - | **1** |
| `OperationName in "Add app role assignment to service principal,Add delegated permission grant,Add service principal credentials,Admin deleted security info,Admin registered security info,Admin updated security info,Consent to application,GetBlob,ListBlobs,ListBlobsHierarchySegment,ListContainersSegment,Set domain authentication,Set federation settings on domain,User changed default security info,User deleted security info,User registered security info,User updated security info"`<br>`OperationName has_any "clusterrolebindings,rolebindings"`<br>`OperationName has_any "cronjobs,daemonsets"`<br>`OperationName has_any "cronjobs/create,daemonsets/create"` | - | 1 | - | - | **1** |
| `OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,Reset user password,Update user"`<br>`OperationName !contains "external"`<br>`OperationName !contains "invite"`<br>`OperationName !contains "licnense"`<br>`OperationName contains "group"`<br>`OperationName contains "member"`<br>`OperationName contains "principal"`<br>`OperationName contains "role"`<br>`OperationName contains "user"` | - | 1 | - | - | **1** |
| `OperationName in "Add conditional access policy,Add member to group,Add member to restricted management administrative unit,Delete conditional access policy,Remove member from group,Remove member from restricted management administrative unit,Update conditional access policy,Update group"` | - | 1 | - | - | **1** |
| `OperationName in "Add member to role,Add user,Consent to application,Create Deployment,Create or Update Virtual Machine,Create role assignment,List Storage Account Keys,Reset user password,Update user"`<br>`OperationName in "Set domain authentication,Set federation settings on domain,Sign-in activity"`<br>`OperationName != "Consent to application"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Update"`<br>`OperationName contains "delet"`<br>`OperationName contains "delete"`<br>`OperationName contains "remove"`<br>`OperationName has "Create"`<br>`OperationName has_any "Create,Update"`<br>`OperationName has_any "Ip,Security Rule"` | - | 1 | - | - | **1** |
| `OperationName contains "Delete"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"` | - | 1 | - | - | **1** |
| `OperationName has_any "Add directory role member,Add member to role,Add user,Create user,Role assignment,Update user"`<br>`OperationName has_any "directory write,policy update,role assignment,role update"` | - | 1 | - | - | **1** |
| `OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,AzureFirewallThreatIntelLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"` | - | 1 | - | - | **1** |
| `SourceSystem == "Azure AD"` | - | 1 | - | - | **1** |
| `ActivityDisplayName == "User has elevated their access to User Access Administrator for their Azure Resources"`<br>`OperationName in "Add application,Add conditional access policy,Delete conditional access policy,Invite external user,Redeem external user invite,Update application – Certificates`<br>`secrets management,Update conditional access policy"`<br>`OperationName in "Add service principal,Add user,Admin deleted security info,Admin registered security info,Admin updated security info,Register device,Unregister device,User changed default security info,User deleted security info,User registered security info"`<br>`OperationName has "Add app role assignment to service principal"`<br>`OperationName has "Add delegated permission grant"`<br>`OperationName has "Consent to application"`<br>`OperationName has_any "Update user"`<br>`TargetResources has_any "Guest"` | - | 1 | - | - | **1** |
| `ActivityDisplayName in "Add delegated permission grant,Consent to application"`<br>`OperationName == "Add member to group"`<br>`OperationName in "Set domain authentication,Set federation settings on domain"`<br>`OperationName has_any "Add service principal,Certificates`<br>`secrets management"` | - | 1 | - | - | **1** |
| `ActivityDisplayName == "Add member to role"` | - | 1 | - | - | **1** |
| **Total** | **0** | **210** | **0** | **0** | **210** |

### AADOperationType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Assign` | - | 10 | - | - | **10** |
| `AssignEligibleRole` | - | 7 | - | - | **7** |
| `CreateRequestGrantedRole` | - | 3 | - | - | **3** |
| `CreateRequestPermanentEligibleRole` | - | 3 | - | - | **3** |
| `CreateRequestPermanentGrantedRole` | - | 3 | - | - | **3** |
| `Add` | - | 2 | - | - | **2** |
| `CreateRequestEligibleRole` | - | 2 | - | - | **2** |

### ActivityDisplayName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has_any Add eligible member to role` | - | 9 | - | - | **9** |
| `Add member to role request denied (PIM activation)` | - | 3 | - | - | **3** |
| `User has elevated their access to User Access Administrator for their Azure Resources` | - | 3 | - | - | **3** |
| `User registered security info` | - | 2 | - | - | **2** |
| `has Consent to application` | - | 2 | - | - | **2** |
| `has_any Add delegated permission grant` | - | 2 | - | - | **2** |
| `Add eligible member to role in PIM requested (timebound)` | - | 2 | - | - | **2** |
| `has Disable PIM Alert` | - | 1 | - | - | **1** |
| `has_any Update application` | - | 1 | - | - | **1** |
| `Add delegated permission grant` | - | 1 | - | - | **1** |
| `Consent to application` | - | 1 | - | - | **1** |
| `Add member to role` | - | 1 | - | - | **1** |

### AdditionalDetails

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains fraud` | - | 2 | - | - | **2** |
| `!= MFA requirement satisfied by claim in the token` | - | 2 | - | - | **2** |
| `!= MFA requirement skipped due to remembered device` | - | 2 | - | - | **2** |

### Identity

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= MS-PIM` | - | 6 | - | - | **6** |
| `!= MS-PIM-Fairfax` | - | 6 | - | - | **6** |
| `!has MS-PIM` | - | 1 | - | - | **1** |

### InitiatedBy

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has_any CUSTOM DOMAIN NAME#` | - | 2 | - | - | **2** |

### LoggedByService

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Core Directory` | - | 26 | - | - | **26** |
| `Authentication Methods` | - | 2 | - | - | **2** |
| `PIM` | - | 2 | - | - | **2** |

### OperationName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Consent to application` | - | 25 | - | - | **25** |
| `Add member to role` | - | 17 | - | - | **17** |
| `Update user` | - | 16 | - | - | **16** |
| `Add user` | - | 16 | - | - | **16** |
| `Update conditional access policy` | - | 15 | - | - | **15** |
| `Add app role assignment to service principal` | - | 11 | - | - | **11** |
| `Add delegated permission grant` | - | 11 | - | - | **11** |
| `Set domain authentication` | - | 10 | - | - | **10** |
| `Invite external user` | - | 9 | - | - | **9** |
| `Set federation settings on domain` | - | 9 | - | - | **9** |
| `has Update a partner cross-tenant access setting` | - | 8 | - | - | **8** |
| `Add service principal` | - | 8 | - | - | **8** |
| `Reset user password` | - | 8 | - | - | **8** |
| `Add service principal credentials` | - | 7 | - | - | **7** |
| `has_any Add service principal` | - | 7 | - | - | **7** |
| `has_any Certificates` | - | 7 | - | - | **7** |
| `Admin registered security info` | - | 7 | - | - | **7** |
| `contains PIM` | - | 7 | - | - | **7** |
| `Add member to group` | - | 6 | - | - | **6** |
| `Add OAuth2PermissionGrant` | - | 6 | - | - | **6** |
| `Delete conditional access policy` | - | 5 | - | - | **5** |
| `User registered security info` | - | 5 | - | - | **5** |
| `Add member to role.` | - | 5 | - | - | **5** |
| `!= Consent to application` | - | 5 | - | - | **5** |
| `Redeem external user invite` | - | 4 | - | - | **4** |
| `Update application` | - | 4 | - | - | **4** |
| `Delete user` | - | 4 | - | - | **4** |
| `Add conditional access policy` | - | 4 | - | - | **4** |
| `Add owner to group` | - | 4 | - | - | **4** |
| `has Add member to role outside of PIM` | - | 4 | - | - | **4** |
| `Admin deleted security info` | - | 4 | - | - | **4** |
| `Admin updated security info` | - | 4 | - | - | **4** |
| `User changed default security info` | - | 4 | - | - | **4** |
| `User deleted security info` | - | 4 | - | - | **4** |
| `Update group` | - | 3 | - | - | **3** |
| `has Consent to application` | - | 3 | - | - | **3** |
| `Add application` | - | 3 | - | - | **3** |
| `Update application – Certificates` | - | 3 | - | - | **3** |
| `AzureFirewallIDSLog` | - | 3 | - | - | **3** |
| `NetworkSecurityGroupEvents` | - | 3 | - | - | **3** |
| `contains Delete` | - | 3 | - | - | **3** |
| `Sign-in activity` | - | 3 | - | - | **3** |
| `Add member to role completed (PIM activation)` | - | 2 | - | - | **2** |
| `has Add eligible member` | - | 2 | - | - | **2** |
| `has Invite external user` | - | 2 | - | - | **2** |
| `has Redeem external user invite` | - | 2 | - | - | **2** |
| `has Add a partner to cross-tenant access setting` | - | 2 | - | - | **2** |
| `has Delete partner specific cross-tenant access setting` | - | 2 | - | - | **2** |
| `has Certificates` | - | 2 | - | - | **2** |
| `Add unverified domain` | - | 2 | - | - | **2** |
| `Add verified domain` | - | 2 | - | - | **2** |
| `Update device` | - | 2 | - | - | **2** |
| `Remove service principal` | - | 2 | - | - | **2** |
| `has_all Update application` | - | 2 | - | - | **2** |
| `has_any Update Application` | - | 2 | - | - | **2** |
| `has_any Update Service principal` | - | 2 | - | - | **2** |
| `has Add app role assignment to service principal` | - | 2 | - | - | **2** |
| `User updated security info` | - | 2 | - | - | **2** |
| `Remove member from group` | - | 2 | - | - | **2** |
| `Remove member from role` | - | 2 | - | - | **2** |
| `Add group` | - | 2 | - | - | **2** |
| `has_any Add member to role` | - | 2 | - | - | **2** |
| `has Create` | - | 2 | - | - | **2** |
| `contains delete` | - | 2 | - | - | **2** |
| `contains remove` | - | 2 | - | - | **2** |
| `contains Create` | - | 2 | - | - | **2** |
| `contains Remove` | - | 2 | - | - | **2** |
| `contains Update` | - | 2 | - | - | **2** |
| `ApplicationGatewayFirewall` | - | 2 | - | - | **2** |
| `Disable Strong Authentication` | - | 2 | - | - | **2** |
| `contains password` | - | 2 | - | - | **2** |
| `has_any Update user` | - | 2 | - | - | **2** |
| `contains create access package` | - | 2 | - | - | **2** |
| `contains permanent` | - | 2 | - | - | **2** |
| `has User requests access package assignment` | - | 2 | - | - | **2** |
| `has application` | - | 2 | - | - | **2** |
| `Add user sponsor` | - | 1 | - | - | **1** |
| `Update Application` | - | 1 | - | - | **1** |
| `Authentication Strength Policy Update` | - | 1 | - | - | **1** |
| `Add owner to application` | - | 1 | - | - | **1** |
| `Update role setting in PIM` | - | 1 | - | - | **1** |
| `has conditional access policy` | - | 1 | - | - | **1** |
| `Create a partner cross-tenant identity sync setting` | - | 1 | - | - | **1** |
| `Update a partner cross-tenant identity sync setting` | - | 1 | - | - | **1** |
| `Update security defaults` | - | 1 | - | - | **1** |
| `has_all member to role` | - | 1 | - | - | **1** |
| `Add User` | - | 1 | - | - | **1** |
| `has StsRefreshTokenValidFrom` | - | 1 | - | - | **1** |
| `User registered all required security info` | - | 1 | - | - | **1** |
| `User started security info registration` | - | 1 | - | - | **1** |
| `Approve access package assignment request` | - | 1 | - | - | **1** |
| `Request approved` | - | 1 | - | - | **1** |
| `User requests access package assignment` | - | 1 | - | - | **1** |
| `Authentication Methods Policy Update` | - | 1 | - | - | **1** |
| `Read BitLocker key` | - | 1 | - | - | **1** |
| `Remove member from role.` | - | 1 | - | - | **1** |
| `Remove owner from group` | - | 1 | - | - | **1** |
| `has Add` | - | 1 | - | - | **1** |
| `has owner` | - | 1 | - | - | **1** |
| `Set device registration policies` | - | 1 | - | - | **1** |
| `Add named location` | - | 1 | - | - | **1** |
| `Delete named location` | - | 1 | - | - | **1** |
| `Update named location` | - | 1 | - | - | **1** |
| `Reset user password.` | - | 1 | - | - | **1** |
| `Update service principal` | - | 1 | - | - | **1** |
| `Add owner to service principal` | - | 1 | - | - | **1** |
| `Create Temporary Access Pass method for user` | - | 1 | - | - | **1** |
| `Update authorization policy` | - | 1 | - | - | **1** |
| `has_any password` | - | 1 | - | - | **1** |
| `has_any security info` | - | 1 | - | - | **1** |
| `Disable account` | - | 1 | - | - | **1** |
| `Enable account` | - | 1 | - | - | **1** |
| `Remove eligible member from role` | - | 1 | - | - | **1** |
| `contains create` | - | 1 | - | - | **1** |
| `contains lockbox` | - | 1 | - | - | **1** |
| `contains update` | - | 1 | - | - | **1** |
| `contains Add` | - | 1 | - | - | **1** |
| `contains Audit` | - | 1 | - | - | **1** |
| `contains Change` | - | 1 | - | - | **1** |
| `contains Log` | - | 1 | - | - | **1** |
| `contains Monitor` | - | 1 | - | - | **1** |
| `contains Write` | - | 1 | - | - | **1** |
| `contains reset` | - | 1 | - | - | **1** |
| `GetBlob` | - | 1 | - | - | **1** |
| `ListBlobs` | - | 1 | - | - | **1** |
| `ListBlobsHierarchySegment` | - | 1 | - | - | **1** |
| `ListContainersSegment` | - | 1 | - | - | **1** |
| `has_any clusterrolebindings` | - | 1 | - | - | **1** |
| `has_any rolebindings` | - | 1 | - | - | **1** |
| `has_any cronjobs` | - | 1 | - | - | **1** |
| `has_any daemonsets` | - | 1 | - | - | **1** |
| `has_any cronjobs/create` | - | 1 | - | - | **1** |
| `has_any daemonsets/create` | - | 1 | - | - | **1** |
| `!contains external` | - | 1 | - | - | **1** |
| `!contains invite` | - | 1 | - | - | **1** |
| `!contains licnense` | - | 1 | - | - | **1** |
| `contains group` | - | 1 | - | - | **1** |
| `contains member` | - | 1 | - | - | **1** |
| `contains principal` | - | 1 | - | - | **1** |
| `contains role` | - | 1 | - | - | **1** |
| `contains user` | - | 1 | - | - | **1** |
| `Add member to restricted management administrative unit` | - | 1 | - | - | **1** |
| `Remove member from restricted management administrative unit` | - | 1 | - | - | **1** |
| `Create Deployment` | - | 1 | - | - | **1** |
| `Create or Update Virtual Machine` | - | 1 | - | - | **1** |
| `Create role assignment` | - | 1 | - | - | **1** |
| `List Storage Account Keys` | - | 1 | - | - | **1** |
| `contains delet` | - | 1 | - | - | **1** |
| `has_any Create` | - | 1 | - | - | **1** |
| `has_any Update` | - | 1 | - | - | **1** |
| `has_any Ip` | - | 1 | - | - | **1** |
| `has_any Security Rule` | - | 1 | - | - | **1** |
| `has_any Add directory role member` | - | 1 | - | - | **1** |
| `has_any Add user` | - | 1 | - | - | **1** |
| `has_any Create user` | - | 1 | - | - | **1** |
| `has_any Role assignment` | - | 1 | - | - | **1** |
| `has_any directory write` | - | 1 | - | - | **1** |
| `has_any policy update` | - | 1 | - | - | **1** |
| `has_any role assignment` | - | 1 | - | - | **1** |
| `has_any role update` | - | 1 | - | - | **1** |
| `AzureFirewallThreatIntelLog` | - | 1 | - | - | **1** |
| `Register device` | - | 1 | - | - | **1** |
| `Unregister device` | - | 1 | - | - | **1** |
| `has Add delegated permission grant` | - | 1 | - | - | **1** |

### ResultReason

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= RoleAssignmentExists` | - | 3 | - | - | **3** |
| `Admin registered temporary access pass method for user` | - | 1 | - | - | **1** |
| `Admin registered phone method for user` | - | 1 | - | - | **1** |

### ResultType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `0` | - | 2 | - | - | **2** |

### SourceSystem

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Azure AD` | - | 1 | - | - | **1** |

### TargetResources

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has offline` | - | 4 | - | - | **4** |
| `has offline_access` | - | 2 | - | - | **2** |
| `has full_access_as_app` | - | 2 | - | - | **2** |
| `has_any -PRIV` | - | 2 | - | - | **2** |
| `has AppIdentifierUri` | - | 1 | - | - | **1** |
| `has AppAddress` | - | 1 | - | - | **1** |
| `has_any Guest` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

