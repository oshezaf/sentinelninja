# Okta Single Sign-On Solution

*Solution: Okta Single Sign-On*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/okta_logo.svg" alt="Okta Single Sign-On Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Identity,Security - Automation (SOAR) |
| **Version** | 3.2.3 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-03-24 |
| **Last Updated** | 2026-12-04 |
| **Solution Folder** | [Okta Single Sign-On](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Okta%20Single%20Sign-On) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-okta) · Rating: ★☆☆☆☆ 1.0/5 (1 ratings) · Popularity: 🔵 Medium (64%) |

The [Okta Single Sign-On (SSO)](https://www.okta.com/products/single-sign-on) solution for Microsoft Sentinel provides the capability to ingest [audit and event logs](https://www.okta.com/integrate/documentation/isv-syslog-references/) into Microsoft Sentinel using the Okta API.
  
  **Underlying Microsoft Technologies used:** 

 This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

  a. [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api)



  b. [Azure Functions](https://azure.microsoft.com/services/functions/#overview)



 c. [Codeless Connector Platform (CCP)](https://docs.microsoft.com/azure/sentinel/create-codeless-connector?tabs=deploy-via-arm-template%2Cconnect-via-the-azure-portal)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)** (plus 2 discovered⚠️):

- [[DEPRECATED] Okta Single Sign-On (using Azure Function)](../connectors/oktasso.md) ⚠️ 🔶
- [Okta Single Sign-On (Polling CCP)](../connectors/oktasso-polling.md) ⚠️
- [Okta Single Sign-On (via Codeless Connector Framework)](../connectors/oktassov2.md)

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **3 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`OktaNativePoller_CL`](../tables/oktanativepoller-cl.md) | [Okta Single Sign-On (Polling CCP)](../connectors/oktasso-polling.md) | - |
| [`OktaV2_CL`](../tables/oktav2-cl.md) | [Okta Single Sign-On (via Codeless Connector Framework)](../connectors/oktassov2.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |
| [`Okta_CL`](../tables/okta-cl.md) 🔶 | [[DEPRECATED] Okta Single Sign-On (using Azure Function)](../connectors/oktasso.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **34 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Hunting Queries | 10 |
| Analytic Rules | 9 |
| Custom Detection | 9 |
| Playbooks | 3 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Device Registration from Malicious IP](../content/okta-single-sign-on-device-registration-from-malicious-ip-e36c6bd6-f86a-4282-93a5-b4a1b48dd849-7384eb46.md) | High | Persistence | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Failed Logins from Unknown or Invalid User](../content/okta-single-sign-on-failed-logins-from-unknown-or-invalid-user-884be6e7-e568-418e-9c12-89229865ffde-0b05185e.md) | Medium | CredentialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [High-Risk Admin Activity](../content/okta-single-sign-on-high-risk-admin-activity-9f82a735-ae43-4c03-afb4-d5d153e1ace1-497c8fc0.md) | Medium | Persistence, PrivilegeEscalation | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [MFA Fatigue (OKTA)](../content/okta-single-sign-on-mfa-fatigue-okta-c2697b81-7fe9-4f57-ba1d-de46c6f91f9c-44b7ecc7.md) | Medium | CredentialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [New Device/Location sign-in along with critical operation](../content/okta-single-sign-on-new-device-location-sign-in-along-with-critical-operation-41e843a8-92e7-444d-8d72-638f1145d1e1-06c1784b.md) | Medium | InitialAccess, Persistence, PrivilegeEscalation | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Okta Fast Pass phishing Detection](../content/okta-single-sign-on-okta-fast-pass-phishing-detection-78d2b06c-8dc0-40e1-91c8-66d916c186f3-fefae1c8.md) | Medium | InitialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Potential Password Spray Attack](../content/okta-single-sign-on-potential-password-spray-attack-e27dd7e5-4367-4c40-a2b7-fcd7e7a8a508-8d39fbf2.md) | Medium | CredentialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [User Login from Different Countries within 3 hours](../content/okta-single-sign-on-user-login-from-different-countries-within-3-hours-2954d424-f786-4677-9ffc-c24c44c6e7d5-965998c8.md) | High | InitialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [User Session Impersonation(Okta)](../content/okta-single-sign-on-user-session-impersonation-okta-35846296-4052-4de2-8098-beb6bb5f2203-cf2f2ba3.md) | Medium | PrivilegeEscalation | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Device Registration from Malicious IP](../content/okta-single-sign-on-device-registration-from-malicious-ip-xdr-e36c6bd6-f86a-4282-93a5-b4a1b48dd849-73c195fb.md) | This rule identifies successful Okta device registration events that originate from IP addresses als... | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |
| [Failed Logins from Unknown or Invalid User](../content/okta-single-sign-on-failed-logins-from-unknown-or-invalid-user-xdr-884be6e7-e568-418e-9c12-89229865ffde-845db695.md) | This rule alerts when an unknown or invalid user generates more than 15 failed Okta management conso... | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |
| [High-Risk Admin Activity](../content/okta-single-sign-on-high-risk-admin-activity-xdr-9f82a735-ae43-4c03-afb4-d5d153e1ace1-5ee97d5f.md) | The Okta risk engine auto-assigns risk levels to each login attempt. This rule identifies successful... | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |
| [MFA Fatigue (OKTA)](../content/okta-single-sign-on-mfa-fatigue-okta-xdr-c2697b81-7fe9-4f57-ba1d-de46c6f91f9c-ae05bb45.md) | MFA fatigue attack is a cybersecurity threat where attackers exploit user exhaustion from multi-fact... | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |
| [New Device/Location sign-in along with critical operation](../content/okta-single-sign-on-new-device-location-sign-in-along-with-critical-operation-xdr-41e843a8-92e7-444d-8d72-638f1145d1e1-a6038991.md) | This query identifies users seen login from a new geo location/country and a new device, then correl... | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |
| [Okta Fast Pass phishing Detection](../content/okta-single-sign-on-okta-fast-pass-phishing-detection-xdr-78d2b06c-8dc0-40e1-91c8-66d916c186f3-4dd3668b.md) | This query detects cases in which Okta FastPass effectively prevented access to a known phishing web... | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |
| [Potential Password Spray Attack](../content/okta-single-sign-on-potential-password-spray-attack-xdr-e27dd7e5-4367-4c40-a2b7-fcd7e7a8a508-be846775.md) | This query searches for failed attempts to log into the Okta console from more than 15 various users... | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |
| [User Login from Different Countries within 3 hours](../content/okta-single-sign-on-user-login-from-different-countries-within-3-hours-xdr-2954d424-f786-4677-9ffc-c24c44c6e7d5-fd56b9e5.md) | This rule detects successful user logins to the Okta Console from different countries within 3 hours... | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |
| [User Session Impersonation(Okta)](../content/okta-single-sign-on-user-session-impersonation-okta-xdr-35846296-4052-4de2-8098-beb6bb5f2203-39f2c720.md) | This query detects instances of user session impersonation, where an attacker successfully initiates... | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Admin privilege granted (Okta)](../content/okta-single-sign-on-admin-privilege-granted-okta-5309ea6b-463c-4449-a3c4-2fc8ee0080ee-23fe94ba.md) | Persistence, PrivilegeEscalation | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Create API Token (Okta)](../content/okta-single-sign-on-create-api-token-okta-c5134bac-044d-447a-a260-d1d439653ae7-0e45b431.md) | CredentialAccess, Persistence | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Initiate impersonation session (Okta)](../content/okta-single-sign-on-initiate-impersonation-session-okta-96fb9b37-e2b7-45f6-9b2a-cb9cdfd2b0fc-8f019c66.md) | PrivilegeEscalation, Persistence | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Logins originating from VPS Providers](../content/okta-single-sign-on-logins-originating-from-vps-providers-f262fc3a-0acc-4c8b-9a73-fdc09f55fff2-61a9231a.md) | InitialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [New device registration from unfamiliar location](../content/okta-single-sign-on-new-device-registration-from-unfamiliar-location-4355f601-1421-4ac4-b2ce-88f0859cc101-e402fdf2.md) | Persistence | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Okta Login from multiple locations](../content/okta-single-sign-on-okta-login-from-multiple-locations-37381608-bcd7-46bc-954e-1fd418023c26-5c569b3c.md) | CredentialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Okta login attempts using Legacy Auth](../content/okta-single-sign-on-okta-login-attempts-using-legacy-auth-6a9199ec-bc32-4935-9f82-4aa848edb3fc-6f88bf06.md) | CredentialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Rare MFA Operations (Okta)](../content/okta-single-sign-on-rare-mfa-operations-okta-18667b4a-18e5-4982-ba75-92ace62bc79c-204f5119.md) | DefenseEvasion, CredentialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [Sign-ins from Nord VPN Providers](../content/okta-single-sign-on-sign-ins-from-nord-vpn-providers-708c33ec-22a2-4739-b248-c14919500cdd-3c19da48.md) | InitialAccess | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |
| [User password reset (Okta)](../content/okta-single-sign-on-user-password-reset-okta-38da2aa3-4778-4d88-9178-3c5c14758b05-9e55e2be.md) | Persistence | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [OktaSingleSignOn](../content/okta-single-sign-on-oktasinglesignon-21c9f54c.md) | - | [`OktaV2_CL`](../tables/oktav2-cl.md)<br>[`Okta_CL`](../tables/okta-cl.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [OktaSingleSignOn](../content/okta-single-sign-on-oktasinglesignon-5f45c040-f93a-5821-88b3-98703519f076-24fe3369.md) | - | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Prompt Okta user](../content/okta-single-sign-on-prompt-okta-user-beec822e.md) | This playbook uses the OKTA connector to prompt the risky user on Teams. User is asked action was ta... | - |
| [Response on Okta user from Teams](../content/okta-single-sign-on-response-on-okta-user-from-teams-0dfd8bc2.md) | This playbooks sends an adaptive card to the SOC Teams channel with information about the Okta user ... | - |
| [User enrichment - Okta](../content/okta-single-sign-on-user-enrichment-okta-3d8dea7d.md) | This playbook will collect user information from Okta and post a report on the incident. | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [OktaSSO](../parsers/oktasso.md) | - | [`OktaV2_CL`](../tables/oktav2-cl.md) *(read)*<br>[`Okta_CL`](../tables/okta-cl.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                            |
|-------------|--------------------------------|---------------------------------------------------------------|
| 3.2.3       | 01-12-2026                     | Updated Okta V2 connector rate-limit evaluation, custom rate-limit response headers, and setup guidance; added table and column descriptions to the **Data Connector** schema. |
| 3.2.2 | 25-10-2026 | Restored `DeployParser` parameter and `Parser` resource deployment condition for the `OktaSSO` **Parser** alongside the nine disabled **Defender XDR Custom Detections** and one **Defender XDR Workbook** so Content Hub installation and multi-workspace deployment succeed. |
| 3.2.1 | 15-10-2026 | Added 9 disabled **Defender XDR Custom Detections** and 1 **Defender XDR Workbook** (`OktaSingleSignOn.json`) alongside the existing Sentinel content, updated the reference link in `azuredeploy_Okta_native_poller_connector_v2.json`, and updated the solution package to 3.2.1. |
| 3.1.11       | 28-09-2026                     | Removed the deprecated Okta Single Sign-On Azure Function data connector from the solution package |
| 3.1.10      | 09-09-2026                     | Updated the Okta **Data Connector** to retrieve up to 1000 events per page, throttle initial and paginated requests, and handle HTTP 429 responses using rate-limit-aware retries. |
| 3.1.9       | 30-07-2026                     | Update KQL queries of Okta **Analytics rules** <br> Updated Azure Gov button image link. |
| 3.1.8       | 10-07-2026                     | Update **Analytic rule** and **Hunting Queries** for Okta SSO.|
| 3.1.7       | 28-04-2026                     | Update query with OktaSSO **parser** so that the OktaV2_CL table is considered. |
| 3.1.6       | 14-04-2026                     | Deprecate Okta Single Sign-On (using Azure Function) |
| 3.1.5       | 02-04-2026                     | Rename CCF solution to Okta Single Sign-On (via Codeless Connector Framework).<br> Add SessionId variable and reference in template. |
| 3.1.4       | 13-01-2026                     | Updated non-functional link from MFA Fatigue (OKTA) **Analytic rule** |
| 3.1.3       | 05-02-2025                     | Version Update |
| 3.1.2       | 06-01-2025                     | Removing Custom Entity mappings from **Analytic Rule**                         |
| 3.1.1       | 08-11-2024                     | Fixed CCP **Data Connector** connection bug                          |
| 3.1.0       | 27-11-2024                     | Fixed Solution version in Maintemplate and resolved ARM template error                           |
| 3.0.10      | 08-11-2024                     | Updated **Parser** to fix the schema                          |
| 3.0.9       | 17-10-2024                     | Updated package to fix connectivity of CCP connector |
| 3.0.8       | 14-08-2024                     | Data Connector Globally Available         |
| 3.0.7       | 25-04-2024                     | Repackaged for parser issue with old names       |
| 3.0.6       | 17-04-2024                     | Repackaged solution for parser fix   |
| 3.0.5       | 08-04-2024                     | Added Azure Deploy button for government portal deployments   |
| 3.0.4       | 18-03-2024                     | Updated description in data file, data connector and added logo for ccp data connector                    |
| 3.0.3       | 08-03-2024                     | Updated ccp with domainname in dcr, tables, name change in definition and poller                     |
| 3.0.2       | 20-02-2024                     | Updated _solutionVersion to resource specific version and repackage                    |
| 3.0.1       | 24-01-2024                     | New **Analytic Rule** added (UserSessionImpersonation.yaml)  |
| 3.0.0       | 10-10-2023                     | Manual deployment instructions updated for **Data Connector** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

