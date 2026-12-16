# AADNonInteractiveUserSignInLogs

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for AADNonInteractiveUserSignInLogs table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Entra |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadnoninteractiveusersigninlogs) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (86 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadnoninteractiveusersigninlogs)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AADTenantId | string | The AADTenantId GUID that's associated with the logs |
| Agent | string | Details of agentic sign-in. |
| AlternateSignInName | string | Provides the on-premises UPN of the user sign-ing into Azure AD.e.g. Phone number sign-in. |
| AppDisplayName | string | App name displayed in the Azure portal. |
| AppId | string | Unique GUID representing the app ID in the Azure Active Directory. |
| AppliedEventListeners | dynamic | Detailed information about the applied event listeners or listeners that are triggered by the corresponding events in an authentication activity. It's called appliedEventListeners in ALP and MSGraph, but use Authentication Events to match name on UX. |
| AppOwnerTenantId | string | The tenant identifier of the owenr of the application in Azure Active Directory. |
| AuthenticationContextClassReferences | string | The authentication contexts of the sign-in. |
| AuthenticationDetails | string | A record of each step of authentication undertaken in the sign-in. |
| AuthenticationMethodsUsed | string | List of authentication methods used. |
| AuthenticationProcessingDetails | string | Provides the details associated with authentication processor. |
| AuthenticationProtocol | string | Lists the protocol type or grant type used in the authentication. The possible values are: none, oAuth2, ropc, wsFederation, saml20, deviceCode, unknownFutureValue. For authentications that use protocols other than the possible values listed, the protocol type is listed as none. |
| AuthenticationRequirement | string | Type of authentication required for the sign-in. If set to multiFactorAuthentication, an MFA step was required. If set to singleFactorAuthentication, no MFA was required. |
| AuthenticationRequirementPolicies | string | Set of CA policies that apply to this sign-in, each as CA: policy name, and/or MFA: Per-user. |
| AuthenticatorAppLocation | string | The location of the authenticator app. |
| AutonomousSystemNumber | string | Autonomous System Number for the network. |
| Category | string | Category of the sign-in event. |
| ClientAppUsed | string | Details outlining app auth used (Legacy vs non Legacy) Eg: Modern Browser, Native App, Exchange Activty Sync and Older Clients. |
| ClientCredentialType | string | The type of client credential used. Examples include client assertion, client secret, etc. |
| ClientSessionId | string | The client session ID associated with the sign-in. |
| ConditionalAccessAudiences | string | Details of the conditional access audiences being applied for the sign-in. |
| ConditionalAccessPolicies | string | Details of the conditional access policies being applied for the sign-in. |
| ConditionalAccessStatus | string | Status of all the conditionalAccess policies related to the sign-in. |
| CorrelationId | string | ID to provide sign-in trail. |
| CreatedDateTime | datetime | Datetime of the sign-in activity. |
| CrossTenantAccessType | string | Describes the type of cross-tenant access used by the actor to access the resource. Possible values are: none, b2bCollaboration, b2bDirectConnect, microsoftSupport, serviceProvider, unknownFutureValue. If the sign in did not cross tenant boundaries, the value is none. |
| DeviceDetail | string | Details of the device used for the sign-in. |
| DurationMs | long | The duration of the operation in milliseconds. |
| FederatedCredentialId | string | Federated Credential Id. |
| GlobalSecureAccessIpAddress | string | Global secure IP address that user signed in from. |
| HomeTenantId | string | The home tenant ID for cross-tenant scenarios. |
| HomeTenantName | string | The tenant name of the external tenant who homes the entitity taking action in the customer's tenant. |
| Id | string | Unique ID representing the sign-in activity. |
| Identity | string | The identity from the token that was presented when you made the request. It can be a user account, system account, or service principal. |
| IncomingTokenType | string | The type of token utilized to signIn (examples: primary refresh token, saml assertion). |
| IPAddress | string | IP address of the client used to sign in. |
| IsInteractive | bool | Indicates if a sign-in is interactive or not. |
| IsRisky | bool | Indicates if a sign-in is considered risky or not. |
| IsTenantRestricted | bool | Indicates if a signIn is under a tenant restrictions policy or not. |
| IsThroughGlobalSecureAccess | bool | Displays whether or not a user came through Global Secure Access service or not. |
| Level | string | The severity level of the event. |
| Location | string | The region of the resource emitting the event. |
| LocationDetails | string | Details of the sign-in location. |
| MfaDetail | string | Details of the Multi-factor authentication. |
| NetworkLocationDetails | string | Provides the details associated with authentication processor. |
| OperationName | string | For sign-ins, this value is always Sign-in activity. |
| OperationVersion | string | The REST API version that's requested by the client. |
| OriginalRequestId | string | The request id of the first request in the authentication sequence. |
| OriginalTransferMethod | string | Transfer method used to initiate a session throughout all subsequent requests. |
| ProcessingTimeInMs | string | Request processing time in milliseconds in AD STS. |
| ResourceDisplayName | string | Name of the resource that the user signed into. |
| ResourceGroup | string | Resource group for the logs. |
| ResourceIdentity | string | ID of the resource that the user signed into. |
| ResourceOwnerTenantId | string | The tenant identifier of the owner of the resource referenced in the sign in. |
| ResourceServicePrincipalId | string | Service Principal Id of the resource. |
| ResourceTenantId | string | The resource tenant ID for cross-tenant scenarios. |
| ResultDescription | string | Provides the error description for the sign-in operation. |
| ResultSignature | string | Contains the error code, if any, for the sign-in operation. |
| ResultType | string | The result of the sign-in operation can be Success or Failure. |
| RiskDetail | string | Risky user state details. |
| RiskEventTypes | string | The list of risk event types associated with the sign-in. |
| RiskEventTypes_V2 | string | The list of risk event types associated with the sign-in. These are strings. |
| RiskLevelAggregated | string | Aggregated risk level. |
| RiskLevelDuringSignIn | string | Risk level during sign-in. |
| RiskState | string | Risky user state. |
| ServicePrincipalId | string | ID of the service principal who initiated the sign-in. |
| SessionId | string | Id of the session that was generated during the signIn. |
| SessionLifetimePolicies | string | Policies and settings that applied to the sign-in that enforced or revoked a session lifetime. |
| SignInEventTypes | string | The types that are associated with the sign-in. Examples include "interactive", "refreshToken", "managedIdentity", "continuousAccessEvaluation" and many more. |
| SignInIdentifierType | string | The type of sign in identifier. Possible values are: userPrincipalName, phoneNumber, proxyAddress, qrCode, onPremisesUserPrincipalName, unknownFutureValue. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| Status | string | Details of the sign-in status. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The date and time of the event in UTC. |
| TokenIssuerName | string | Name of the identity provider (e.g. sts.microsoft.com ). |
| TokenIssuerType | string | Type of identityProvider (Azure AD, AD Federation Services). |
| TokenProtectionStatusDetails | string | Token protection creates a cryptographically secure tie between the token and the device it's issued to. This field indicates whether the signin token was bound to the device or not. |
| Type | string | The name of the table |
| UniqueTokenIdentifier | string | Unique token identifier for the request. |
| UserAgent | string | User Agent for the sign-in. |
| UserDisplayName | string | Display name of the user that initiated the sign-in. |
| UserId | string | ID of the user that initiated the sign-in. |
| UserPrincipalName | string | User principal name of the user that initiated the sign-in. |
| UserType | string | Identifies whether the user is a member or guest in the tenant. Possible values are: member, guest, unknownFutureValue. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [AADNonInteractiveUserSignInLogs Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadnoninteractiveusersigninlogs)

## Solutions (17)

This table is used by the following solutions:

- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)
- [Elliot by Vision](../solutions/elliot-by-vision.md)
- [FalconFriday](../solutions/falconfriday.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [HoneyLabs](../solutions/honeylabs.md)
- [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)
- [Microsoft Entra ID](../solutions/microsoft-entra-id.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [eDCRule](../solutions/edcrule.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Entra ID](../connectors/azureactivedirectory.md) |  |

---

## Content Items Using This Table (65)

### Analytic Rules (20)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-6e575295-a7e6-464c-8192-3e1d8fd6a990-c6cdb809.md) |  |
| [User agent search for log4j exploitation attempt](../content/apache-log4j-vulnerability-detection-user-agent-search-for-log4j-exploitation-attempt-29283b22-a1c0-4d16-b0a9-3460b655a46a-d67cde36.md) |  |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - daily digest of failed sign-ins from DugganUSA IP indicators](../content/dugganusa-threat-intelligence-dugganusa-daily-digest-of-failed-sign-ins-from-dugganusa-ip-indicators-d48faa29-0c46-498d-a4d8-0270ae1af1c3-25323b80.md) |  |
| [DugganUSA - working credential used from a DugganUSA IP indicator](../content/dugganusa-threat-intelligence-dugganusa-working-credential-used-from-a-dugganusa-ip-indicator-6e914b6e-74f2-4589-ab52-44c06b13eb51-77ea5e27.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Vision - sign-in from flagged infrastructure (Entra ID)](../content/elliot-by-vision-vision-sign-in-from-flagged-infrastructure-entra-id-7a0bc7b1-5e64-4594-bde2-aafa4df4d807-cbeeb12c.md) |  |

**In solution [FalconFriday](../solutions/falconfriday.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Entra ID Rare UserAgent App Sign-in](../content/falconfriday-microsoft-entra-id-rare-useragent-app-sign-in-87d5cd18-211d-4fd4-9b86-65d23fed87ea-f1fc55a9.md) |  |
| [Microsoft Entra ID UserAgent OS Missmatch](../content/falconfriday-microsoft-entra-id-useragent-os-missmatch-6a638d80-f6b2-473b-9087-3cac78a84b40-e6a7d745.md) |  |

**In solution [HoneyLabs](../solutions/honeylabs.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [HoneyLabs TI Map IP Entity to SigninLogs](../content/honeylabs-honeylabs-ti-map-ip-entity-to-signinlogs-a573396f-06ed-4139-bccc-e0f88a2cf625-0baeb445.md) |  |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Lumen TI IPAddress in IdentityLogonEvents](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-identitylogonevents-a7cd18cd-1503-47ec-8dca-65d750540637-db253b1e.md) |  |

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Malanta - Sign-in from a Malanta-flagged IP address](../content/malanta-pre-attack-intelligence-&-prevention-malanta-sign-in-from-a-malanta-flagged-ip-address-3e4df7e6-6dad-4f05-8dc6-02afacad13d6-c345f11c.md) |  |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous sign-in location by user account and authenticating application](../content/microsoft-entra-id-anomalous-sign-in-location-by-user-account-and-authenticating-application-7cb8f77d-c52f-4e46-b82f-3cf2e106224a-c5368fb1.md) |  |
| [External guest invitation followed by Microsoft Entra ID PowerShell signin](../content/microsoft-entra-id-external-guest-invitation-followed-by-microsoft-entra-id-powershell-signin-acc4c247-aaf7-494b-b5da-17f18863878a-4c59ca84.md) |  |
| [Password spray attack against Microsoft Entra ID Seamless SSO](../content/microsoft-entra-id-password-spray-attack-against-microsoft-entra-id-seamless-sso-fb7ca1c9-e14c-40a3-856e-28f3c14ea1ba-0de0d722.md) | `ResultType == "81016"`<br>`ResultType startswith "81"` |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map IP Entity to SigninLogs](../content/threat-intelligence-ti-map-ip-entity-to-signinlogs-f2eb15bd-8a88-4b24-9281-e133edfba315-bfc1548d.md) |  |
| [TI map Email entity to SigninLogs](../content/threat-intelligence-ti-map-email-entity-to-signinlogs-30fa312c-31eb-43d8-b0cc-bcbdfb360822-7878c95a.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Email entity to SigninLogs](../content/threat-intelligence-new-ti-map-email-entity-to-signinlogs-4b5a7f32-899d-4d22-8de2-0ec90b911a72-493f3f65.md) |  |
| [TI Map IP Entity to SigninLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-signinlogs-edfc9d8a-6fb3-49e2-80c9-fea15d941799-78ede5a3.md) |  |

**In solution [eDCRule](../solutions/edcrule.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [[Entra ID] Suspicious Continuous OAuth Token Usage](../content/edcrule-[entra-id]-suspicious-continuous-oauth-token-usage-67802748-435b-4f80-9f61-b9a9ac6ea15c-abe74de3.md) |  |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Authentication Attempt from New Country](../content/standalone-content-authentication-attempt-from-new-country-ef895ada-e8e8-4cf0-9313-b1ab67fab69f-340ffa85.md) |  |
| [Malformed user agent](../content/standalone-content-malformed-user-agent-a357535e-f722-4afe-b375-cff362b2b376-cf52b023.md) |  |

### Defender Custom Detections (7)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-xdr-6e575295-a7e6-464c-8192-3e1d8fd6a990-b5d666e2.md) |  |
| [User agent search for log4j exploitation attempt](../content/apache-log4j-vulnerability-detection-user-agent-search-for-log4j-exploitation-attempt-xdr-29283b22-a1c0-4d16-b0a9-3460b655a46a-a9a3f5ff.md) |  |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous sign-in location by user account and authenticating application](../content/microsoft-entra-id-anomalous-sign-in-location-by-user-account-and-authenticating-application-xdr-7cb8f77d-c52f-4e46-b82f-3cf2e106224a-97e113e6.md) |  |
| [External guest invitation followed by Microsoft Entra ID PowerShell signin](../content/microsoft-entra-id-external-guest-invitation-followed-by-microsoft-entra-id-powershell-signin-xdr-acc4c247-aaf7-494b-b5da-17f18863878a-eaaa3e5c.md) |  |
| [Password spray attack against Microsoft Entra ID Seamless SSO](../content/microsoft-entra-id-password-spray-attack-against-microsoft-entra-id-seamless-sso-xdr-fb7ca1c9-e14c-40a3-856e-28f3c14ea1ba-9d943006.md) | `ResultType == "81016"`<br>`ResultType startswith "81"` |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Email entity to SigninLogs](../content/threat-intelligence-new-ti-map-email-entity-to-signinlogs-xdr-4b5a7f32-899d-4d22-8de2-0ec90b911a72-7ff2d8a3.md) |  |
| [TI Map IP Entity to SigninLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-signinlogs-xdr-edfc9d8a-6fb3-49e2-80c9-fea15d941799-a44ccec5.md) |  |

### Hunting Queries (14)

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - retro-hunt, which indicators already reached you (last 30 days)](../content/dugganusa-threat-intelligence-dugganusa-retro-hunt,-which-indicators-already-reached-you-last-30-days-682a9dc2-0ec5-4959-941a-ba34a19b9c25-635cefd5.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Vision - sign-ins from infrastructure in the context watchlist](../content/elliot-by-vision-vision-sign-ins-from-infrastructure-in-the-context-watchlist-5b7d3e92-8f1a-4c6d-b0e4-6d2a8c1f7e35-c94b2d3f.md) |  |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Identity and app enumeration followed by novel non-interactive tuple](../content/hybrid-attack-cloud-&-identity-identity-and-app-enumeration-followed-by-novel-non-interactive-tuple-c59f5f45-42fc-4f30-9f22-08908fc4d1ea-4e94a17e.md) |  |
| [Novel identity then Key Vault secret burst](../content/hybrid-attack-cloud-&-identity-novel-identity-then-key-vault-secret-burst-7d8e22b3-2f90-4f2d-ae4d-bf2e8059cb11-ea7a919e.md) |  |
| [Novel sign-in context followed by IAM reconnaissance burst](../content/hybrid-attack-cloud-&-identity-novel-sign-in-context-followed-by-iam-reconnaissance-burst-a7e1e6bf-7a91-4ec7-91b2-13322089e3d8-737590ad.md) |  |
| [Rare kernel load followed by novel non-interactive sign-in tuple](../content/hybrid-attack-cloud-&-identity-rare-kernel-load-followed-by-novel-non-interactive-sign-in-tuple-6f8a8f48-e63b-4afb-9d2a-3ef5f6e2d1bc-1cd5ae04.md) |  |
| [Suspicious sign-in followed by cloud network exposure writes](../content/hybrid-attack-cloud-&-identity-suspicious-sign-in-followed-by-cloud-network-exposure-writes-ae4f0362-8ba1-43db-9899-4d05e0890133-1c5c2934.md) |  |
| [VPN Credential Stuffing and Password Spray](../content/hybrid-attack-cloud-&-identity-vpn-credential-stuffing-and-password-spray-a1b2c3d4-e5f6-7890-abcd-ef1234567890-f34272b4.md) |  |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Entra ID rare user agent per app](../content/standalone-content-entra-id-rare-user-agent-per-app-d190464d-83ac-4734-9953-2cf19826a28f-38ccddb6.md) |  |
| [Entra ID successful sign-in after account disabled](../content/standalone-content-entra-id-successful-sign-in-after-account-disabled-a48850af-8d89-4f31-9a6c-d0217f5ea4f6-d92c8d4e.md) |  |
| [Password spray at a fixed machine rhythm](../content/standalone-content-password-spray-at-a-fixed-machine-rhythm-e7b201a4-74da-5018-b569-0125ba753c3e-9a838e21.md) |  |
| [Short-window IP failure burst followed by successful sign-in](../content/standalone-content-short-window-ip-failure-burst-followed-by-successful-sign-in-5c3a480b-d7a8-4a9c-a6b5-5bb2e3ebac89-8986ee67.md) |  |
| [Short-window sign-in mismatch between interactive and non-interactive activity](../content/standalone-content-short-window-sign-in-mismatch-between-interactive-and-non-interactive-activity-868599d4-84f7-4c31-ba00-d2a2c87efaab-1195d0e0.md) |  |
| [Sign-ins after employee termination date](../content/standalone-content-sign-ins-after-employee-termination-date-e31cdf89-afae-4fec-ae33-10cfb44cc990-7a203968.md) |  |

### Workbooks (20)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Log4jPostCompromiseHunting](../content/apache-log4j-vulnerability-detection-log4jpostcompromisehunting-8811d292.md) |  |

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `OperationName in "Add member to role,Add user,AzureFirewallIDSLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create"`<br>`OperationName contains "delete"`<br>`OperationName contains "lockbox"`<br>`OperationName contains "remove"`<br>`OperationName contains "update"`

| Workbook |
|:-------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) |  |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSAThreatIntelligence](../content/dugganusa-threat-intelligence-dugganusathreatintelligence-9990ae2d.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) |  |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [GDPRComplianceAndDataSecurity](../content/gdpr-compliance-&-data-security-gdprcomplianceanddatasecurity-a0958a9a.md) |  |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):** `OperationName in "Add app role assignment to service principal,Add delegated permission grant,Add service principal credentials,Admin deleted security info,Admin registered security info,Admin updated security info,Consent to application,GetBlob,ListBlobs,ListBlobsHierarchySegment,ListContainersSegment,Set domain authentication,Set federation settings on domain,User changed default security info,User deleted security info,User registered security info,User updated security info"`<br>`OperationName has_any "clusterrolebindings,rolebindings"`<br>`OperationName has_any "cronjobs,daemonsets"`<br>`OperationName has_any "cronjobs/create,daemonsets/create"`

| Workbook |
|:-------------|
| [HybridAttack-Cloud&Identity](../content/hybrid-attack-cloud-&-identity-hybridattack-cloud&identity-847f4a4f.md) |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureActiveDirectorySignins](../content/microsoft-entra-id-azureactivedirectorysignins-97204667.md) |  |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [InsiderRiskManagement](../content/microsoftpurviewinsiderriskmanagement-insiderriskmanagement-37830b82.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AAD NonInteractive User SignInLogs](../content/github-only-aad-noninteractive-user-signinlogs-7c5288bf.md) | `ResultType != "0"` |
| [Azure Log Coverage](../content/github-only-azure-log-coverage-8fd54311.md) |  |
| [Azure OpenAI Monitoring Workbook](../content/github-only-azure-openai-monitoring-workbook-82a8cd6f.md) | `AppDisplayName == "Azure OpenAI Studio"`<br>`OperationName in "Analyze Image,Analyze Text,ChatCompletions_Create,Creates a completion for the chat message"` |
| [ConditionalAccessTrendsandChanges](../content/github-only-conditionalaccesstrendsandchanges-114c89ab.md) |  |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) |  |
| [Microsoft Copilot For Security Monitoring](../content/github-only-microsoft-copilot-for-security-monitoring-0b6e671b.md) |  |
| [Microsoft Entra ID Sign-in logs](../content/github-only-microsoft-entra-id-sign-in-logs-ce9e2560.md) |  |
| [Microsoft Security Feature & Telemetry Utilization](../content/github-only-microsoft-security-feature-&-telemetry-utilization-6e7bf37f.md) |  |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |
| [Sentinel Workspace Recon Tools](../content/github-only-sentinel-workspace-recon-tools-a6023dc5.md) |  |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) |  |

### Defender Workbooks (4)

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |  |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |  |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Entra ID Sign-in logs](../content/microsoft-entra-id-microsoft-entra-id-sign-in-logs-e3225544-e3af-594a-a57d-538115cb8ec8-82140f54.md) |  |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Insider Risk Management](../content/microsoftpurviewinsiderriskmanagement-insider-risk-management-a64cd54c-4dbc-5796-854d-1516c9fe1892-0584c18a.md) |  |

## Parsers Using This Table (1)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAuthenticationAADNonInteractiveUserSignInLogs](../asim/asimauthenticationaadnoninteractiveusersigninlogs.md) | Authentication | Microsoft Entra ID |  |

## Selection Criteria Summary (5 criteria, 6 total references)

References by type: 0 connectors, 6 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ResultType == "81016"`<br>`ResultType startswith "81"` | - | 2 | - | - | **2** |
| `OperationName in "Add member to role,Add user,AzureFirewallIDSLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create"`<br>`OperationName contains "delete"`<br>`OperationName contains "lockbox"`<br>`OperationName contains "remove"`<br>`OperationName contains "update"` | - | 1 | - | - | **1** |
| `OperationName in "Add app role assignment to service principal,Add delegated permission grant,Add service principal credentials,Admin deleted security info,Admin registered security info,Admin updated security info,Consent to application,GetBlob,ListBlobs,ListBlobsHierarchySegment,ListContainersSegment,Set domain authentication,Set federation settings on domain,User changed default security info,User deleted security info,User registered security info,User updated security info"`<br>`OperationName has_any "clusterrolebindings,rolebindings"`<br>`OperationName has_any "cronjobs,daemonsets"`<br>`OperationName has_any "cronjobs/create,daemonsets/create"` | - | 1 | - | - | **1** |
| `ResultType != "0"` | - | 1 | - | - | **1** |
| `AppDisplayName == "Azure OpenAI Studio"`<br>`OperationName in "Analyze Image,Analyze Text,ChatCompletions_Create,Creates a completion for the chat message"` | - | 1 | - | - | **1** |
| **Total** | **0** | **6** | **0** | **0** | **6** |

### AppDisplayName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Azure OpenAI Studio` | - | 1 | - | - | **1** |

### OperationName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Add member to role` | - | 1 | - | - | **1** |
| `Add user` | - | 1 | - | - | **1** |
| `AzureFirewallIDSLog` | - | 1 | - | - | **1** |
| `NetworkSecurityGroupEvents` | - | 1 | - | - | **1** |
| `Reset user password` | - | 1 | - | - | **1** |
| `Update user` | - | 1 | - | - | **1** |
| `contains PIM` | - | 1 | - | - | **1** |
| `contains create` | - | 1 | - | - | **1** |
| `contains delete` | - | 1 | - | - | **1** |
| `contains lockbox` | - | 1 | - | - | **1** |
| `contains remove` | - | 1 | - | - | **1** |
| `contains update` | - | 1 | - | - | **1** |
| `Add app role assignment to service principal` | - | 1 | - | - | **1** |
| `Add delegated permission grant` | - | 1 | - | - | **1** |
| `Add service principal credentials` | - | 1 | - | - | **1** |
| `Admin deleted security info` | - | 1 | - | - | **1** |
| `Admin registered security info` | - | 1 | - | - | **1** |
| `Admin updated security info` | - | 1 | - | - | **1** |
| `Consent to application` | - | 1 | - | - | **1** |
| `GetBlob` | - | 1 | - | - | **1** |
| `ListBlobs` | - | 1 | - | - | **1** |
| `ListBlobsHierarchySegment` | - | 1 | - | - | **1** |
| `ListContainersSegment` | - | 1 | - | - | **1** |
| `Set domain authentication` | - | 1 | - | - | **1** |
| `Set federation settings on domain` | - | 1 | - | - | **1** |
| `User changed default security info` | - | 1 | - | - | **1** |
| `User deleted security info` | - | 1 | - | - | **1** |
| `User registered security info` | - | 1 | - | - | **1** |
| `User updated security info` | - | 1 | - | - | **1** |
| `has_any clusterrolebindings` | - | 1 | - | - | **1** |
| `has_any rolebindings` | - | 1 | - | - | **1** |
| `has_any cronjobs` | - | 1 | - | - | **1** |
| `has_any daemonsets` | - | 1 | - | - | **1** |
| `has_any cronjobs/create` | - | 1 | - | - | **1** |
| `has_any daemonsets/create` | - | 1 | - | - | **1** |
| `Analyze Image` | - | 1 | - | - | **1** |
| `Analyze Text` | - | 1 | - | - | **1** |
| `ChatCompletions_Create` | - | 1 | - | - | **1** |
| `Creates a completion for the chat message` | - | 1 | - | - | **1** |

### ResultType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `81016` | - | 2 | - | - | **2** |
| `startswith 81` | - | 2 | - | - | **2** |
| `!= 0` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

