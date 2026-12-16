# Okta_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (74 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/Okta_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ItemId | string |
| _ResourceId | string |
| actor_alternateId_s | string |
| actor_displayName_s | string |
| actor_id_s | string |
| actor_type_s | string |
| authenticationContext_authenticationProvider_s | string |
| authenticationContext_authenticationStep_d | real |
| authenticationContext_credentialProvider_s | string |
| authenticationContext_credentialType_s | string |
| authenticationContext_externalSessionId_s | string |
| client_device_s | string |
| client_geographicalContext_city_s | string |
| client_geographicalContext_country_s | string |
| client_geographicalContext_geolocation_lat_d | real |
| client_geographicalContext_geolocation_lon_d | real |
| client_geographicalContext_postalCode_s | string |
| client_geographicalContext_state_s | string |
| client_ipAddress_s | string |
| client_userAgent_browser_s | string |
| client_userAgent_os_s | string |
| client_userAgent_rawUserAgent_s | string |
| client_zone_s | string |
| Computer | string |
| debugContext_debugData_appname_s | string |
| debugContext_debugData_attributesAdded_s | string |
| debugContext_debugData_attributesDeleted_s | string |
| debugContext_debugData_attributesModified_s | string |
| debugContext_debugData_authnRequestId_s | string |
| debugContext_debugData_countryCallingCode_s | string |
| debugContext_debugData_detailedmessage_s | string |
| debugContext_debugData_deviceFingerprint_g | string |
| debugContext_debugData_factor_s | string |
| debugContext_debugData_groupAppAssignmentId_s | string |
| debugContext_debugData_importLastToken_s | string |
| debugContext_debugData_importTrigger_s | string |
| debugContext_debugData_importType_s | string |
| debugContext_debugData_initiationType_s | string |
| debugContext_debugData_jobId_s | string |
| debugContext_debugData_loginResult_s | string |
| debugContext_debugData_logOnlySecurityData_s | string |
| debugContext_debugData_requestId_s | string |
| debugContext_debugData_requestUri_s | string |
| debugContext_debugData_signOnMode_s | string |
| debugContext_debugData_smsProvider_s | string |
| debugContext_debugData_threatDetections_s | string |
| debugContext_debugData_threatSuspected_s | string |
| debugContext_debugData_transactionId_g | string |
| debugContext_debugData_url_s | string |
| displayMessage_s | string |
| eventType_s | string |
| legacyEventType_s | string |
| ManagementGroupName | string |
| MG | string |
| outcome_reason_s | string |
| outcome_result_s | string |
| published_t | datetime |
| RawData | string |
| request_ipChain_s | string |
| securityContext_asNumber_d | real |
| securityContext_asOrg_s | string |
| securityContext_domain_s | string |
| securityContext_isp_s | string |
| securityContext_isProxy_b | bool |
| severity_s | string |
| SourceSystem | string |
| target_s | string |
| TenantId | string |
| TimeGenerated | datetime |
| transaction_id_s | string |
| transaction_type_s | string |
| Type | string |
| uuid_g | string |
| version_s | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Okta Single Sign-On](../solutions/okta-single-sign-on.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[DEPRECATED] Okta Single Sign-On (using Azure Function)](../connectors/oktasso.md) |  |

---

## Content Items Using This Table (30)

### Analytic Rules (9)

**In solution [Okta Single Sign-On](../solutions/okta-single-sign-on.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Device Registration from Malicious IP](../content/okta-single-sign-on-device-registration-from-malicious-ip-e36c6bd6-f86a-4282-93a5-b4a1b48dd849-7384eb46.md) |  |
| [Failed Logins from Unknown or Invalid User](../content/okta-single-sign-on-failed-logins-from-unknown-or-invalid-user-884be6e7-e568-418e-9c12-89229865ffde-0b05185e.md) |  |
| [High-Risk Admin Activity](../content/okta-single-sign-on-high-risk-admin-activity-9f82a735-ae43-4c03-afb4-d5d153e1ace1-497c8fc0.md) |  |
| [MFA Fatigue (OKTA)](../content/okta-single-sign-on-mfa-fatigue-okta-c2697b81-7fe9-4f57-ba1d-de46c6f91f9c-44b7ecc7.md) |  |
| [New Device/Location sign-in along with critical operation](../content/okta-single-sign-on-new-device-location-sign-in-along-with-critical-operation-41e843a8-92e7-444d-8d72-638f1145d1e1-06c1784b.md) |  |
| [Okta Fast Pass phishing Detection](../content/okta-single-sign-on-okta-fast-pass-phishing-detection-78d2b06c-8dc0-40e1-91c8-66d916c186f3-fefae1c8.md) |  |
| [Potential Password Spray Attack](../content/okta-single-sign-on-potential-password-spray-attack-e27dd7e5-4367-4c40-a2b7-fcd7e7a8a508-8d39fbf2.md) |  |
| [User Login from Different Countries within 3 hours](../content/okta-single-sign-on-user-login-from-different-countries-within-3-hours-2954d424-f786-4677-9ffc-c24c44c6e7d5-965998c8.md) |  |
| [User Session Impersonation(Okta)](../content/okta-single-sign-on-user-session-impersonation-okta-35846296-4052-4de2-8098-beb6bb5f2203-cf2f2ba3.md) |  |

### Defender Custom Detections (9)

**In solution [Okta Single Sign-On](../solutions/okta-single-sign-on.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Device Registration from Malicious IP](../content/okta-single-sign-on-device-registration-from-malicious-ip-xdr-e36c6bd6-f86a-4282-93a5-b4a1b48dd849-73c195fb.md) |  |
| [Failed Logins from Unknown or Invalid User](../content/okta-single-sign-on-failed-logins-from-unknown-or-invalid-user-xdr-884be6e7-e568-418e-9c12-89229865ffde-845db695.md) |  |
| [High-Risk Admin Activity](../content/okta-single-sign-on-high-risk-admin-activity-xdr-9f82a735-ae43-4c03-afb4-d5d153e1ace1-5ee97d5f.md) |  |
| [MFA Fatigue (OKTA)](../content/okta-single-sign-on-mfa-fatigue-okta-xdr-c2697b81-7fe9-4f57-ba1d-de46c6f91f9c-ae05bb45.md) |  |
| [New Device/Location sign-in along with critical operation](../content/okta-single-sign-on-new-device-location-sign-in-along-with-critical-operation-xdr-41e843a8-92e7-444d-8d72-638f1145d1e1-a6038991.md) |  |
| [Okta Fast Pass phishing Detection](../content/okta-single-sign-on-okta-fast-pass-phishing-detection-xdr-78d2b06c-8dc0-40e1-91c8-66d916c186f3-4dd3668b.md) |  |
| [Potential Password Spray Attack](../content/okta-single-sign-on-potential-password-spray-attack-xdr-e27dd7e5-4367-4c40-a2b7-fcd7e7a8a508-be846775.md) |  |
| [User Login from Different Countries within 3 hours](../content/okta-single-sign-on-user-login-from-different-countries-within-3-hours-xdr-2954d424-f786-4677-9ffc-c24c44c6e7d5-fd56b9e5.md) |  |
| [User Session Impersonation(Okta)](../content/okta-single-sign-on-user-session-impersonation-okta-xdr-35846296-4052-4de2-8098-beb6bb5f2203-39f2c720.md) |  |

### Hunting Queries (10)

**In solution [Okta Single Sign-On](../solutions/okta-single-sign-on.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Admin privilege granted (Okta)](../content/okta-single-sign-on-admin-privilege-granted-okta-5309ea6b-463c-4449-a3c4-2fc8ee0080ee-23fe94ba.md) |  |
| [Create API Token (Okta)](../content/okta-single-sign-on-create-api-token-okta-c5134bac-044d-447a-a260-d1d439653ae7-0e45b431.md) |  |
| [Initiate impersonation session (Okta)](../content/okta-single-sign-on-initiate-impersonation-session-okta-96fb9b37-e2b7-45f6-9b2a-cb9cdfd2b0fc-8f019c66.md) |  |
| [Logins originating from VPS Providers](../content/okta-single-sign-on-logins-originating-from-vps-providers-f262fc3a-0acc-4c8b-9a73-fdc09f55fff2-61a9231a.md) |  |
| [New device registration from unfamiliar location](../content/okta-single-sign-on-new-device-registration-from-unfamiliar-location-4355f601-1421-4ac4-b2ce-88f0859cc101-e402fdf2.md) |  |
| [Okta Login from multiple locations](../content/okta-single-sign-on-okta-login-from-multiple-locations-37381608-bcd7-46bc-954e-1fd418023c26-5c569b3c.md) |  |
| [Okta login attempts using Legacy Auth](../content/okta-single-sign-on-okta-login-attempts-using-legacy-auth-6a9199ec-bc32-4935-9f82-4aa848edb3fc-6f88bf06.md) |  |
| [Rare MFA Operations (Okta)](../content/okta-single-sign-on-rare-mfa-operations-okta-18667b4a-18e5-4982-ba75-92ace62bc79c-204f5119.md) |  |
| [Sign-ins from Nord VPN Providers](../content/okta-single-sign-on-sign-ins-from-nord-vpn-providers-708c33ec-22a2-4739-b248-c14919500cdd-3c19da48.md) |  |
| [User password reset (Okta)](../content/okta-single-sign-on-user-password-reset-okta-38da2aa3-4778-4d88-9178-3c5c14758b05-9e55e2be.md) |  |

### Workbooks (1)

**In solution [Okta Single Sign-On](../solutions/okta-single-sign-on.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [OktaSingleSignOn](../content/okta-single-sign-on-oktasinglesignon-21c9f54c.md) |  |

### Defender Workbooks (1)

**In solution [Okta Single Sign-On](../solutions/okta-single-sign-on.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [OktaSingleSignOn](../content/okta-single-sign-on-oktasinglesignon-5f45c040-f93a-5821-88b3-98703519f076-24fe3369.md) |  |

## Parsers Using This Table (2)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAuthenticationOktaSSO](../asim/asimauthenticationoktasso.md) | Authentication | Okta |  |

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [OktaSSO](../parsers/oktasso.md) | [Okta Single Sign-On](../solutions/okta-single-sign-on.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

