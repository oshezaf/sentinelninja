# SigninLogs

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for SigninLogs table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Azure Resources, Security |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)
- [Resource Types](#resource-types)

## Schema (95 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AADTenantId | string |  |
| Agent | dynamic | The agentic property for sign in logs. Includes the agentType and the parentAppId when the type is AgenticInstance. |
| AlternateSignInName | string | The identification that the user provided to sign in. It may be the userPrincipalName but it's also populated when a user signs in using other identifiers. |
| AppDisplayName | string | The application name displayed in the Azure Portal. |
| AppId | string | The application identifier in Azure Active Directory. |
| AppliedConditionalAccessPolicies | string |  |
| AppliedEventListeners | dynamic | Detailed information about the listeners, such as Azure Logic Apps and Azure Functions, that were triggered by the corresponding events in the sign-in event. |
| AppOwnerTenantId | string | The tenant identifier of the owenr of the application in Azure Active Directory. |
| AuthenticationAppDeviceDetails | string | Details of the app and device state used during the most recent authentication step using an authentication app. |
| AuthenticationAppPolicyEvaluationDetails | string | The details of the policies applied and enforced related to the authentication app during the latest signIn step. |
| AuthenticationContextClassReferences | string | Contains a collection of values that represent the conditional access authentication contexts applied to the sign-in. |
| AuthenticationDetails | string | The result of the authentication attempt and additional details on the authentication method. |
| AuthenticationMethodsUsed | string | The authentication methods used. Possible values: SMS, Authenticator App, App Verification code, Password, FIDO, PTA, or PHS. |
| AuthenticationProcessingDetails | string | Additional authentication processing details, such as the agent name in case of PTA/PHS or Server/farm name in case of federated authentication. |
| AuthenticationProtocol | string | Lists the protocol type or grant type used in the authentication. The possible values are: none, oAuth2, ropc, wsFederation, saml20, deviceCode. For authentications that use protocols other than the possible values listed, the protocol type is listed as none. |
| AuthenticationRequirement | string | This holds the highest level of authentication needed through all the sign-in steps, for sign-in to succeed. |
| AuthenticationRequirementPolicies | string | Sources of authentication requirement, such as conditional access, per-user MFA, identity protection, and security defaults. |
| AuthenticatorAppLocation | string | The location of the authenticator app. |
| AutonomousSystemNumber | string | The Autonomous System Number (ASN) of the network used by the actor. |
| Category | string |  |
| ClientAppUsed | string | The legacy client used for sign-in activity. For example: Browser, Exchange ActiveSync, Modern clients, IMAP, MAPI, SMTP, or POP. |
| ClientCredentialType | string | The type of client credential used. Examples include client assertion, client secret, etc. |
| ConditionalAccessAudiences | string | The audiences targeted by the conditional access policy. |
| ConditionalAccessPolicies | dynamic | A list of conditional access policies that are triggered by the corresponding sign-in activity. |
| ConditionalAccessStatus | string | The status of the conditional access policy triggered. Possible values: success, failure, or notApplied. |
| CorrelationId | string | The identifier that's sent from the client when sign-in is initiated. This is used for troubleshooting the corresponding sign-in activity when calling for support. |
| CreatedDateTime | datetime | The date and time the sign-in was initiated. The Timestamp type is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. |
| CrossTenantAccessType | string | Describes the type of cross-tenant access used by the actor to access the resource. |
| DeviceDetail | dynamic | The device information from where the sign-in occurred. Includes information such as deviceId, OS, and browser. |
| DurationMs | long |  |
| FederatedCredentialId | string | Federated Credential Id. |
| FlaggedForReview | bool | During a failed sign in, a user may click a button in the Azure portal to mark the failed event for tenant admins. If a user clicked the button to flag the failed sign in, this value is true. |
| GlobalSecureAccessIpAddress | string | Global secure IP address that user signed in from. |
| HomeTenantId | string | The tenant identifier of the user initiating the sign in. Not applicable in Managed Identity or service principal sign ins. |
| HomeTenantName | string | The tenant name of the external tenant who homes the entitity taking action in the customer's tenant. |
| Id | string | The identifier representing the sign-in activity. |
| Identity | string | The display name of the actor identified in the signin. |
| IncomingTokenType | string | The type of token utilized to signIn (examples: primary refresh token, saml assertion). |
| IPAddress | string | The IP address of the client from where the sign-in occurred. |
| IPAddressFromResourceProvider | string | The IP address a user used to reach a resource provider, used to determine Conditional Access compliance for some policies. For example, when a user interacts with Exchange Online, the IP address Exchange receives from the user may be recorded here. This value is often null. |
| IsInteractive | bool | Indicates whether a user sign in is interactive. In interactive sign in, the user provides an authentication factor to Azure AD. These factors include passwords, responses to MFA challenges, biometric factors, or QR codes that a user provides to Azure AD or an associated app. In non-interactive sign in, the user doesn't provide an authentication factor. Instead, the client app uses a token or code to authenticate or access a resource on behalf of a user. Non-interactive sign ins are commonly used for a client to sign in on a user's behalf in a process transparent to the user. |
| IsRisky | bool |  |
| IsTenantRestricted | bool | Indicates if a signIn is under a tenant restrictions policy or not. |
| IsThroughGlobalSecureAccess | bool | Displays whether or not a user came through Global Secure Access service or not. |
| Level | string |  |
| Location | string | The 2 letter country code from where the sign-in occurred. Depending on IP address provided, this value may not always resolve to a city or region level of detail. |
| LocationDetails | dynamic | Provides the city, state, country/region and latitude and longitude from where the sign-in happened. |
| MfaDetail | dynamic | This property is deprecated. |
| NetworkLocationDetails | string | The network location details including the type of network used and its names. |
| OperationName | string |  |
| OperationVersion | string |  |
| OriginalRequestId | string | The request identifier of the first request in the authentication sequence. |
| OriginalTransferMethod | string | Transfer method used to initiate a session throughout all subsequent requests. |
| ProcessingTimeInMilliseconds | string |  |
| Resource | string |  |
| ResourceDisplayName | string | The name of the resource that the user signed in to. |
| ResourceGroup | string |  |
| ResourceId | string | The identifier of the resource that the user signed in to. |
| ResourceIdentity | string | The resource that the user signed in to. |
| ResourceOwnerTenantId | string | The tenant identifier of the owner of the resource referenced in the sign in. |
| ResourceProvider | string |  |
| ResourceServicePrincipalId | string | The identifier of the service principal representing the target resource in the sign-in event. |
| ResourceTenantId | string | The tenant identifier of the resource referenced in the sign in. |
| ResultDescription | string | Provides the error message or the reason for failure for the corresponding sign-in activity. |
| ResultSignature | string |  |
| ResultType | string | Provides the 5-6 digit error code that's generated during a sign-in event. 0 indicates success; other values are failures. You can find more information using the Azure AD Error Codes documentation orhttps://login.microsoftonline.com/error. |
| RiskDetail | string | The reason behind a specific state of a risky user, sign-in, or a risk event. Possible values: none, adminGeneratedTemporaryPassword, userPerformedSecuredPasswordChange, userPerformedSecuredPasswordReset, adminConfirmedSigninSafe, aiConfirmedSigninSafe, userPassedMFADrivenByRiskBasedPolicy, adminDismissedAllRiskForUser, or adminConfirmedSigninCompromised. The value none means that no action has been performed on the user or sign-in so far. Note: Details for this property are only available for Azure AD Premium P2 customers. All other customers are returned hidden. |
| RiskEventTypes | string | This property is deprecated. |
| RiskEventTypes_V2 | string | The list of risk event types associated with the sign-in. Possible values: unlikelyTravel, anonymizedIPAddress, maliciousIPAddress, unfamiliarFeatures, malwareInfectedIPAddress, suspiciousIPAddress, leakedCredentials, investigationsThreatIntelligence, or generic. |
| RiskLevel | string |  |
| RiskLevelAggregated | string | The aggregated risk level. Possible values: none, low, medium, high, or hidden. The value hidden means the user or sign-in was not enabled for Azure AD Identity Protection. Note: Details for this property are only available for Azure AD Premium P2 customers. All other customers are returned hidden. |
| RiskLevelDuringSignIn | string | The risk level during sign-in. Possible values: none, low, medium, high, or hidden. The value hidden means the user or sign-in was not enabled for Azure AD Identity Protection. Note: Details for this property are only available for Azure AD Premium P2 customers. All other customers are returned hidden. |
| RiskState | string | The risk state of a risky user, sign-in, or a risk event. Possible values: none, confirmedSafe, remediated, dismissed, atRisk, or confirmedCompromised. |
| ServicePrincipalId | string | The application identifier used for sign-in. This field is populated when you are signing in using an application. |
| ServicePrincipalName | string | The application name used for sign-in. This field is populated when you are signing in using an application. |
| SessionId | string | Id of the session that was generated during the signIn. |
| SessionLifetimePolicies | string | Any conditional access session management policies that were applied during the sign-in event. |
| SignInIdentifier | string | The identification that the user provided to sign in. It may be the userPrincipalName but it's also populated when a user signs in using other identifiers. |
| SignInIdentifierType | string | The type of sign in identifier. Possible values are: userPrincipalName, phoneNumber, proxyAddress, qrCode, onPremisesUserPrincipalName. |
| SourceAppClientId | string | The Source App's Client ID for Target Identities. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| Status | dynamic | The sign-in status. Includes the error code and description of the error (in case of a sign-in failure). |
| TimeGenerated | datetime |  |
| TokenIssuerName | string | The name of the identity provider. For example, sts.microsoft.com. |
| TokenIssuerType | string | The type of identity provider. The possible values are: AzureAD, or ADFederationServices, AzureADBackupAuth, ADFederationServicesMFAAdapter, NPSExtension. |
| TokenProtectionStatusDetails | dynamic | Token protection creates a cryptographically secure tie between the token and the device it's issued to. This field indicates whether the signin token was bound to the device or not. |
| Type | string | The name of the table |
| UniqueTokenIdentifier | string | A unique base64 encoded request identifier used to track tokens issued by Azure AD as they are redeemed at resource providers. |
| UserAgent | string | The user agent information related to sign-in. |
| UserDisplayName | string | The display name of the user. |
| UserId | string | The identifier of the user. |
| UserPrincipalName | string | The UPN of the user. |
| UserType | string | Identifies whether the user is a member or guest in the tenant. Possible values are: member and guest. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [SigninLogs Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs)

## Solutions (42)

This table is used by the following solutions:

- [1Password](../solutions/1password.md)
- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md)
- [Cloud Identity Threat Protection Essentials](../solutions/cloud-identity-threat-protection-essentials.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)
- [Elliot by Vision](../solutions/elliot-by-vision.md)
- [FalconFriday](../solutions/falconfriday.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [GitLab](../solutions/gitlab.md)
- [Global Secure Access](../solutions/global-secure-access.md)
- [HIPAA Compliance](../solutions/hipaa-compliance.md)
- [HoneyLabs](../solutions/honeylabs.md)
- [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md)
- [Lastpass Enterprise Activity Monitoring](../solutions/lastpass-enterprise-activity-monitoring.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Microsoft 365](../solutions/microsoft-365.md)
- [Microsoft Business Applications](../solutions/microsoft-business-applications.md)
- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)
- [Microsoft Entra ID](../solutions/microsoft-entra-id.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SOX IT Compliance](../solutions/sox-it-compliance.md)
- [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md)
- [Standalone Content](../solutions/standalone-content.md)
- [StratoSecure](../solutions/stratosecure.md)
- [Teams](../solutions/teams.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [ThreatAnalysis&Response](../solutions/threatanalysis&response.md)
- [UEBA Essentials](../solutions/ueba-essentials.md)
- [Windows Firewall](../solutions/windows-firewall.md)
- [Windows Server DNS](../solutions/windows-server-dns.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)
- [eDCRule](../solutions/edcrule.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Entra ID](../connectors/azureactivedirectory.md) |  |

---

## Content Items Using This Table (227)

### Analytic Rules (52)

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
| [Expired access credentials being used in Azure](../content/falconfriday-expired-access-credentials-being-used-in-azure-433c3b0a-7278-4d74-b137-963ac6f9a7e7-965eac08.md) |  |
| [Microsoft Entra ID Rare UserAgent App Sign-in](../content/falconfriday-microsoft-entra-id-rare-useragent-app-sign-in-87d5cd18-211d-4fd4-9b86-65d23fed87ea-f1fc55a9.md) |  |
| [Microsoft Entra ID UserAgent OS Missmatch](../content/falconfriday-microsoft-entra-id-useragent-os-missmatch-6a638d80-f6b2-473b-9087-3cac78a84b40-e6a7d745.md) |  |

**In solution [GitLab](../solutions/gitlab.md):** `ResultType == "0"`

| Analytic Rule |
|:-------------|
| [GitLab - SSO - Sign-Ins Burst](../content/gitlab-gitlab-sso-sign-ins-burst-57b1634b-531d-4eab-a456-8b855887428f-5a07493b.md) |

**In solution [HoneyLabs](../solutions/honeylabs.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [HoneyLabs TI Map IP Entity to SigninLogs](../content/honeylabs-honeylabs-ti-map-ip-entity-to-signinlogs-a573396f-06ed-4139-bccc-e0f88a2cf625-0baeb445.md) |  |

**In solution [Lastpass Enterprise Activity Monitoring](../solutions/lastpass-enterprise-activity-monitoring.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Failed sign-ins into LastPass due to MFA](../content/lastpass-enterprise-activity-monitoring-failed-sign-ins-into-lastpass-due-to-mfa-760b8467-e6cc-4006-9149-5696845c1a54-fcbe15ea.md) |  |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Lumen TI IPAddress in SigninLogs](../content/lumen-defender-threat-feed-lumen-ti-ipaddress-in-signinlogs-1425aea5-a9e5-4288-886e-934b90664a91-470061c8.md) |  |

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Malanta - Sign-in from a Malanta-flagged IP address](../content/malanta-pre-attack-intelligence-&-prevention-malanta-sign-in-from-a-malanta-flagged-ip-address-3e4df7e6-6dad-4f05-8dc6-02afacad13d6-c345f11c.md) |  |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Suspicious use of Web API](../content/microsoft-business-applications-dataverse-suspicious-use-of-web-api-8a6ecba2-ccfe-4c8c-b086-fa3e6ff7fa86-3da7d04c.md) | `ResourceIdentity == "00000007-0000-0000-c000-000000000000"` |
| [F&O - Unusual sign-in activity using single factor authentication](../content/microsoft-business-applications-f&o-unusual-sign-in-activity-using-single-factor-authentication-919e939f-95e2-4978-846e-13a721c89ea1-0df016bb.md) | `NetworkLocationDetails !has "trustedNamedLocation"`<br>`ResultType == "0"` |
| [Power Apps - App activity from unauthorized geo](../content/microsoft-business-applications-power-apps-app-activity-from-unauthorized-geo-7ec1e61d-f3b7-4f40-bb1a-357a63913c23-0cf6ffb9.md) |  |
| [Power Platform - Possibly compromised user accesses Power Platform services](../content/microsoft-business-applications-power-platform-possibly-compromised-user-accesses-power-platform-service-54d48840-1c64-4399-afee-ad39a069118d-23dcba32.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Unusual Volume of file deletion by users](../content/microsoft-defender-xdr-unusual-volume-of-file-deletion-by-users-e5f8e196-3544-4a8b-96a9-17c1b6a49710-7af46276.md) |  |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous sign-in location by user account and authenticating application](../content/microsoft-entra-id-anomalous-sign-in-location-by-user-account-and-authenticating-application-7cb8f77d-c52f-4e46-b82f-3cf2e106224a-c5368fb1.md) |  |
| [Brute force attack against an Entra-authenticated Windows device](../content/microsoft-entra-id-brute-force-attack-against-an-entra-authenticated-windows-device-3fbc20a4-04c4-464e-8fcb-6667f53e4987-a6e41f5c.md) | `AppDisplayName == "Windows Sign In"` |
| [External guest invitation followed by Microsoft Entra ID PowerShell signin](../content/microsoft-entra-id-external-guest-invitation-followed-by-microsoft-entra-id-powershell-signin-acc4c247-aaf7-494b-b5da-17f18863878a-4c59ca84.md) |  |
| [MFA Rejected by User](../content/microsoft-entra-id-mfa-rejected-by-user-d99cf5c3-d660-436c-895b-8a8f8448da23-b3c993fb.md) | `ResultType == "500121"` |
| [MFA Spamming followed by Successful login](../content/microsoft-entra-id-mfa-spamming-followed-by-successful-login-a8cc6d5c-4e7e-4b48-b4ac-d8a116c62a8b-5935aa09.md) | `AuthenticationRequirement == "multiFactorAuthentication"` |
| [Password spray attack against Microsoft Entra ID Seamless SSO](../content/microsoft-entra-id-password-spray-attack-against-microsoft-entra-id-seamless-sso-fb7ca1c9-e14c-40a3-856e-28f3c14ea1ba-0de0d722.md) |  |
| [Possible SignIn from Azure Backdoor](../content/microsoft-entra-id-possible-signin-from-azure-backdoor-fa00014c-c5f4-4715-8f5b-ba567e19e41e-dd1ac846.md) | `OperationName == "Add unverified domain"` |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `RiskState == "atRisk"`

| Analytic Rule |
|:-------------|
| [Insider Risk_Risky User Access By Application](../content/microsoftpurviewinsiderriskmanagement-insider-risk-risky-user-access-by-application-15386bba-dc70-463f-a09f-d392e7731c63-dfb68560.md) |

**In solution [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cross-Cloud Password Spray detection](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-password-spray-detection-1f40ed57-f54b-462f-906a-ac3a89cc90d4-5128b308.md) |  |
| [Cross-Cloud Unauthorized Credential Access Detection From AWS RDS Login](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-unauthorized-credential-access-detecti-122fbc6a-57ab-4aa7-b9a9-51ac4970cac1-bb7f7aa6.md) |  |
| [High-Risk Cross-Cloud User Impersonation](../content/multi-cloud-attack-coverage-essentials-resource-abuse-high-risk-cross-cloud-user-impersonation-f4a28082-2808-4783-9736-33c1ae117475-11195fd6.md) | `AppDisplayName in "ADFS Trust,Azure Portal,Microsoft Azure PowerShell"`<br>`RiskLevelAggregated == "high"`<br>`RiskLevelDuringSignIn == "high"` |
| [Unauthorized user access across AWS and Azure](../content/multi-cloud-attack-coverage-essentials-resource-abuse-unauthorized-user-access-across-aws-and-azure-60f31001-018a-42bf-8045-a92e1f361b7b-6d3ff85e.md) |  |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Possible AiTM Phishing Attempt Against Microsoft Entra ID](../content/securitythreatessentialsolution-possible-aitm-phishing-attempt-against-microsoft-entra-id-16daa67c-b137-48dc-8eb7-76598a44791a-98f6165b.md) |  |

**In solution [StratoSecure](../solutions/stratosecure.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [SAST Auth Finding Correlated with Brute Force](../content/stratosecure-sast-auth-finding-correlated-with-brute-force-4ae9f294-410d-4c11-9072-0d8fcf5162d8-94b377e7.md) |  |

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
| [Account created from non-approved sources](../content/standalone-content-account-created-from-non-approved-sources-99d589fa-7337-40d7-91a0-c96d0c4fa437-abead192.md) |  |
| [Anomalous Single Factor Signin](../content/standalone-content-anomalous-single-factor-signin-f7c3f5c8-71ea-49ff-b8b3-148f0e346291-7999fe17.md) | `AuthenticationRequirement == "singleFactorAuthentication"`<br>`ResultType == "0"` |
| [Anomaly Sign In Event from an IP](../content/standalone-content-anomaly-sign-in-event-from-an-ip-9c1e9381-79dd-4ddf-9570-b73a1dc59fe0-27f41692.md) |  |
| [Authentication Attempt from New Country](../content/standalone-content-authentication-attempt-from-new-country-ef895ada-e8e8-4cf0-9313-b1ab67fab69f-340ffa85.md) |  |
| [Authentications of Privileged Accounts Outside of Expected Controls](../content/standalone-content-authentications-of-privileged-accounts-outside-of-expected-controls-af435ca1-fb70-4de1-92c1-7435c48482a9-4ae23dd0.md) | `ResultType == "0"` |
| [Failed AWS Console logons but success logon to AzureAD](../content/standalone-content-failed-aws-console-logons-but-success-logon-to-azuread-910124df-913c-47e3-a7cd-29e1643fa55e-c02ad301.md) | `ResultType in "0,50125,50140"` |
| [High risk Office operation conducted by IP Address that recently attempted to log into a disabled account](../content/standalone-content-high-risk-office-operation-conducted-by-ip-address-that-recently-attempted-to-log-int-9adbd1c3-a4be-44ef-ac2f-503fd25692ee-6176c458.md) | `ResultType in "0,50057"` |
| [M365D Alerts Correlation to non-Microsoft Network device network activity involved in successful sign-in Activity](../content/standalone-content-m365d-alerts-correlation-to-non-microsoft-network-device-network-activity-involved-in-779731f7-8ba0-4198-8524-5701b7defddc-15ad9d20.md) |  |
| [Malformed user agent](../content/standalone-content-malformed-user-agent-a357535e-f722-4afe-b375-cff362b2b376-cf52b023.md) |  |
| [New country signIn with correct password](../content/standalone-content-new-country-signin-with-correct-password-7808c05a-3afd-4d13-998a-a59e2297693f-319c8619.md) | `ResultType != "0"` |
| [Privileged User Logon from new ASN](../content/standalone-content-privileged-user-logon-from-new-asn-55073036-bb86-47d3-a85a-b113ac3d9396-417005b2.md) | `ResultType == "0"` |
| [Repeated failed MFA challenges for one user from one IP (AADSTS50074 / AADSTS500121)](../content/standalone-content-repeated-failed-mfa-challenges-for-one-user-from-one-ip-aadsts50074-aadsts500121-284c73e0-3e14-4698-9202-36fcd458034e-0c0fb369.md) | `ResultType in "500121,50074"` |
| [Risky user signin observed in non-Microsoft network device](../content/standalone-content-risky-user-signin-observed-in-non-microsoft-network-device-042f2801-a375-4cfd-bd29-041fc7ed88a0-a75f8abe.md) | `ResultType == "0"`<br>`RiskState == "atRisk"` |
| [Suspicious Login from deleted guest account](../content/standalone-content-suspicious-login-from-deleted-guest-account-defe4855-0d33-4362-9557-009237623976-9a77037a.md) | `OperationName == "Delete user"` |
| [URL Added to Application from Unknown Domain](../content/standalone-content-url-added-to-application-from-unknown-domain-017e095a-94d8-430c-a047-e51a11fb737b-9b989540.md) | `OperationName == "Update Application"` |

### ISOC Customer Detections (22)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-xdr-6e575295-a7e6-464c-8192-3e1d8fd6a990-b5d666e2.md) |  |
| [User agent search for log4j exploitation attempt](../content/apache-log4j-vulnerability-detection-user-agent-search-for-log4j-exploitation-attempt-xdr-29283b22-a1c0-4d16-b0a9-3460b655a46a-a9a3f5ff.md) |  |

**In solution [GitLab](../solutions/gitlab.md):** `ResultType == "0"`

| Content Item |
|:-------------|
| [GitLab - SSO - Sign-Ins Burst](../content/gitlab-gitlab-sso-sign-ins-burst-xdr-57b1634b-531d-4eab-a456-8b855887428f-7c0dbd1f.md) |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Suspicious use of Web API](../content/microsoft-business-applications-dataverse-suspicious-use-of-web-api-xdr-8a6ecba2-ccfe-4c8c-b086-fa3e6ff7fa86-bcaee20a.md) | `ResourceIdentity == "00000007-0000-0000-c000-000000000000"` |
| [F&O - Unusual sign-in activity using single factor authentication](../content/microsoft-business-applications-f&o-unusual-sign-in-activity-using-single-factor-authentication-xdr-919e939f-95e2-4978-846e-13a721c89ea1-9d8ddf9a.md) | `NetworkLocationDetails !has "trustedNamedLocation"`<br>`ResultType == "0"` |
| [Power Apps - App activity from unauthorized geo](../content/microsoft-business-applications-power-apps-app-activity-from-unauthorized-geo-xdr-7ec1e61d-f3b7-4f40-bb1a-357a63913c23-bf7d2bd0.md) |  |
| [Power Platform - Possibly compromised user accesses Power Platform services](../content/microsoft-business-applications-power-platform-possibly-compromised-user-accesses-power-platform-ser-xdr-54d48840-1c64-4399-afee-ad39a069118d-e301bc2d.md) |  |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous sign-in location by user account and authenticating application](../content/microsoft-entra-id-anomalous-sign-in-location-by-user-account-and-authenticating-application-xdr-7cb8f77d-c52f-4e46-b82f-3cf2e106224a-97e113e6.md) |  |
| [Brute force attack against an Entra-authenticated Windows device](../content/microsoft-entra-id-brute-force-attack-against-an-entra-authenticated-windows-device-xdr-3fbc20a4-04c4-464e-8fcb-6667f53e4987-36a027a3.md) | `AppDisplayName == "Windows Sign In"` |
| [External guest invitation followed by Microsoft Entra ID PowerShell signin](../content/microsoft-entra-id-external-guest-invitation-followed-by-microsoft-entra-id-powershell-signin-xdr-acc4c247-aaf7-494b-b5da-17f18863878a-eaaa3e5c.md) |  |
| [MFA Rejected by User](../content/microsoft-entra-id-mfa-rejected-by-user-xdr-d99cf5c3-d660-436c-895b-8a8f8448da23-f016b2d4.md) | `ResultType == "500121"` |
| [MFA Spamming followed by Successful login](../content/microsoft-entra-id-mfa-spamming-followed-by-successful-login-xdr-a8cc6d5c-4e7e-4b48-b4ac-d8a116c62a8b-bda45e5e.md) | `AuthenticationRequirement == "multiFactorAuthentication"` |
| [Password spray attack against Microsoft Entra ID Seamless SSO](../content/microsoft-entra-id-password-spray-attack-against-microsoft-entra-id-seamless-sso-xdr-fb7ca1c9-e14c-40a3-856e-28f3c14ea1ba-9d943006.md) |  |
| [Possible SignIn from Azure Backdoor](../content/microsoft-entra-id-possible-signin-from-azure-backdoor-xdr-fa00014c-c5f4-4715-8f5b-ba567e19e41e-99803778.md) | `OperationName == "Add unverified domain"` |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `RiskState == "atRisk"`

| Content Item |
|:-------------|
| [Insider Risk_Risky User Access By Application](../content/microsoftpurviewinsiderriskmanagement-insider-risk-risky-user-access-by-application-xdr-15386bba-dc70-463f-a09f-d392e7731c63-c8abd162.md) |

**In solution [Multi Cloud Attack Coverage Essentials - Resource Abuse](../solutions/multi-cloud-attack-coverage-essentials-resource-abuse.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Cross-Cloud Password Spray detection](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-password-spray-detection-xdr-1f40ed57-f54b-462f-906a-ac3a89cc90d4-9f8438e2.md) |  |
| [Cross-Cloud Unauthorized Credential Access Detection From AWS RDS Login](../content/multi-cloud-attack-coverage-essentials-resource-abuse-cross-cloud-unauthorized-credential-access-det-xdr-122fbc6a-57ab-4aa7-b9a9-51ac4970cac1-4005f77f.md) |  |
| [High-Risk Cross-Cloud User Impersonation](../content/multi-cloud-attack-coverage-essentials-resource-abuse-high-risk-cross-cloud-user-impersonation-xdr-f4a28082-2808-4783-9736-33c1ae117475-285e0256.md) | `AppDisplayName in "ADFS Trust,Azure Portal,Microsoft Azure PowerShell"`<br>`RiskLevelAggregated == "high"`<br>`RiskLevelDuringSignIn == "high"` |
| [Unauthorized user access across AWS and Azure](../content/multi-cloud-attack-coverage-essentials-resource-abuse-unauthorized-user-access-across-aws-and-azure-xdr-60f31001-018a-42bf-8045-a92e1f361b7b-343efaa3.md) |  |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Possible AiTM Phishing Attempt Against Microsoft Entra ID](../content/securitythreatessentialsolution-possible-aitm-phishing-attempt-against-microsoft-entra-id-xdr-16daa67c-b137-48dc-8eb7-76598a44791a-77924655.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map Email entity to SigninLogs](../content/threat-intelligence-new-ti-map-email-entity-to-signinlogs-xdr-4b5a7f32-899d-4d22-8de2-0ec90b911a72-7ff2d8a3.md) |  |
| [TI Map IP Entity to SigninLogs](../content/threat-intelligence-new-ti-map-ip-entity-to-signinlogs-xdr-edfc9d8a-6fb3-49e2-80c9-fea15d941799-a44ccec5.md) |  |

### Hunting Queries (92)

**In solution [Business Email Compromise - Financial Fraud](../solutions/business-email-compromise-financial-fraud.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Login attempts using Legacy Auth](../content/business-email-compromise-financial-fraud-login-attempts-using-legacy-auth-b7918a0a-c6fe-4b6d-9111-b0b0c477f1a8-3c2feb3c.md) |  |
| [Microsoft Entra ID signins from new locations](../content/business-email-compromise-financial-fraud-microsoft-entra-id-signins-from-new-locations-41fa6e2d-afe9-4398-9356-cec3a927e44e-6ce1e4de.md) |  |
| [Risky Sign-in with new MFA method](../content/business-email-compromise-financial-fraud-risky-sign-in-with-new-mfa-method-bfacf634-c75e-4291-998c-ecbc0323d943-114a4a02.md) | `OperationName == "Update user"` |
| [Successful Signin From Non-Compliant Device](../content/business-email-compromise-financial-fraud-successful-signin-from-non-compliant-device-99885ff5-00cf-49e8-9452-6de6aba2a5c7-20eaa2d1.md) | `ResultType == "0"` |
| [User Accounts - Unusual authentications occurring when countries do not conduct normal business operations.](../content/business-email-compromise-financial-fraud-user-accounts-unusual-authentications-occurring-when-countries-f56b2223-0d4d-4347-9de4-822d195624ee-ea198d62.md) |  |
| [User Login IP Address Teleportation](../content/business-email-compromise-financial-fraud-user-login-ip-address-teleportation-09a7c5fc-0649-4f7d-a21b-36a754cef6b6-e3c0bf58.md) | `AppDisplayName == "Office 365 Exchange Online"`<br>`ConditionalAccessStatus == "success"` |

**In solution [Cloud Identity Threat Protection Essentials](../solutions/cloud-identity-threat-protection-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Detect Disabled Account Sign-in Attempts by Account Name](../content/cloud-identity-threat-protection-essentials-detect-disabled-account-sign-in-attempts-by-account-name-b00f127c-46fa-40bd-9ab6-b266974d29cc-dff302a4.md) | `ResultType == "50057"` |
| [Detect Disabled Account Sign-in Attempts by IP Address](../content/cloud-identity-threat-protection-essentials-detect-disabled-account-sign-in-attempts-by-ip-address-0cd51b2e-d3b2-4001-8e3f-5cbb604f69b2-58dcd212.md) | `ResultType == "50057"` |
| [Sign-ins From VPS Providers](../content/cloud-identity-threat-protection-essentials-sign-ins-from-vps-providers-86490334-5371-40a2-971a-3749c2654954-088cc628.md) | `ResultType == "0"` |
| [Sign-ins from Nord VPN Providers](../content/cloud-identity-threat-protection-essentials-sign-ins-from-nord-vpn-providers-cdc9b092-8a16-4559-9e5e-831877e8209a-d746cc8d.md) | `ResultType == "0"` |
| [Suspicious Sign-ins to Privileged Account](../content/cloud-identity-threat-protection-essentials-suspicious-sign-ins-to-privileged-account-a73c52f2-b3a5-4fe4-be7d-4d59b8558590-502c7b31.md) |  |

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
| [Federated Identity Provider Added to Tenant](../content/hybrid-attack-cloud-&-identity-federated-identity-provider-added-to-tenant-f15d8548-1af1-43d3-a726-1ffefb87b303-577b7ffc.md) | `OperationName in "Set domain authentication,Set federation settings on domain"` |
| [MFA Method Added on Risky Account](../content/hybrid-attack-cloud-&-identity-mfa-method-added-on-risky-account-d99ec2df-bcaf-4195-be29-9dd92e8d5e93-90d79d47.md) | `OperationName in "Admin deleted security info,Admin registered security info,Admin updated security info,User changed default security info,User deleted security info,User registered security info,User updated security info"` |
| [Novel identity then Key Vault secret burst](../content/hybrid-attack-cloud-&-identity-novel-identity-then-key-vault-secret-burst-7d8e22b3-2f90-4f2d-ae4d-bf2e8059cb11-ea7a919e.md) |  |
| [Novel sign-in context followed by IAM reconnaissance burst](../content/hybrid-attack-cloud-&-identity-novel-sign-in-context-followed-by-iam-reconnaissance-burst-a7e1e6bf-7a91-4ec7-91b2-13322089e3d8-737590ad.md) |  |
| [Risky Successful Sign-in to VPN or Network Access Application](../content/hybrid-attack-cloud-&-identity-risky-successful-sign-in-to-vpn-or-network-access-application-482a1615-5bc6-4b23-b2c5-97a4c3179240-5cf359b4.md) |  |
| [Suspicious sign-in followed by auth method or role change](../content/hybrid-attack-cloud-&-identity-suspicious-sign-in-followed-by-auth-method-or-role-change-adaf1ceb-db2d-49e9-989f-bf4116f53153-4324add3.md) |  |
| [Suspicious sign-in followed by cloud network exposure writes](../content/hybrid-attack-cloud-&-identity-suspicious-sign-in-followed-by-cloud-network-exposure-writes-ae4f0362-8ba1-43db-9899-4d05e0890133-1c5c2934.md) |  |
| [VPN Credential Stuffing and Password Spray](../content/hybrid-attack-cloud-&-identity-vpn-credential-stuffing-and-password-spray-a1b2c3d4-e5f6-7890-abcd-ef1234567890-f34272b4.md) |  |

**In solution [Lastpass Enterprise Activity Monitoring](../solutions/lastpass-enterprise-activity-monitoring.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Failed sign-ins into LastPass due to MFA.](../content/lastpass-enterprise-activity-monitoring-failed-sign-ins-into-lastpass-due-to-mfa.-b43fc364-69fc-4d3e-8834-6743ab5725e9-ed093fc6.md) |  |
| [Login into LastPass from a previously unknown IP.](../content/lastpass-enterprise-activity-monitoring-login-into-lastpass-from-a-previously-unknown-ip.-d292d770-69a4-4399-9272-6e86c4e53e58-cac0163b.md) |  |

**In solution [Microsoft 365](../solutions/microsoft-365.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [SharePointFileOperation via devices with previously unseen user agents](../content/microsoft-365-sharepointfileoperation-via-devices-with-previously-unseen-user-agents-f2367171-1514-4c67-88ef-27434b6a1093-8d3d8113.md) |  |
| [SharePointFileOperation via previously unseen IPs](../content/microsoft-365-sharepointfileoperation-via-previously-unseen-ips-e3d24cfd-b2a1-4ba7-8f80-0360892f9d57-bf177f44.md) |  |

**In solution [Microsoft Business Applications](../solutions/microsoft-business-applications.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Dataverse - Activity after failed logons](../content/microsoft-business-applications-dataverse-activity-after-failed-logons-dafcc598-2987-4aa0-947e-7d0449677689-8b8942dc.md) | `ResultType in "50125,50140,70043,70044"` |
| [Dataverse - Generic client app used to access production environments](../content/microsoft-business-applications-dataverse-generic-client-app-used-to-access-production-environments-90bcbd4e-e8b5-4a5d-9fe6-d0f9f0220b4a-72c7ad56.md) | `ResourceIdentity == "00000007-0000-0000-c000-000000000000"`<br>`ResultType == "0"` |
| [Dataverse - Identity management changes without MFA](../content/microsoft-business-applications-dataverse-identity-management-changes-without-mfa-385234b7-d96c-4dc3-9c0e-ceb46048d487-58611350.md) | `AuthenticationRequirement == "singleFactorAuthentication"`<br>`ResourceIdentity == "00000007-0000-0000-c000-000000000000"`<br>`ResultType == "0"` |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Unusual Volume of file deletion by users](../content/microsoft-defender-xdr-unusual-volume-of-file-deletion-by-users-2bdd260c-c687-4cb2-9992-87e5ce677678-3b144d45.md) |  |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Insider Risk_Sign In Risk Followed By Sensitive Data Access](../content/microsoftpurviewinsiderriskmanagement-insider-risk-sign-in-risk-followed-by-sensitive-data-access-45ec52c2-99e1-4de1-9adc-bae0f79d4e23-f2037089.md) |  |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):** `ResultType == "0"`

| Hunting Query |
|:-------------|
| [Threat Essentials - Signins From VPS Providers](../content/securitythreatessentialsolution-threat-essentials-signins-from-vps-providers-f347ff55-6443-46b6-9abb-4f8f9b3209f8-41e64544.md) |
| [Threat Essentials - Signins from Nord VPN Providers](../content/securitythreatessentialsolution-threat-essentials-signins-from-nord-vpn-providers-1eaad895-7796-466b-8bf3-cec0fa78d0e4-2239dde4.md) |

**In solution [UEBA Essentials](../solutions/ueba-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous Failed Logon](../content/ueba-essentials-anomalous-failed-logon-77a58c08-bc8e-48b3-8fe9-6c38fd011cd9-d88b0a61.md) |  |
| [Anomalous Sign-in by New or Dormant Account](../content/ueba-essentials-anomalous-sign-in-by-new-or-dormant-account-bb3bb9da-9598-4d1f-af78-7cc2fd413b0b-02e8af9c.md) | `RiskDetail != "none"` |

**In solution [Windows Server DNS](../solutions/windows-server-dns.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Solorigate Encoded Domain in URL](../content/windows-server-dns-solorigate-encoded-domain-in-url-29a1815a-3ada-4182-a178-e52c483d2f95-55f1aaa9.md) |  |

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous Microsoft Entra ID apps based on authentication location](../content/standalone-content-anomalous-microsoft-entra-id-apps-based-on-authentication-location-73ac88c0-f073-4b23-8ac4-9f40ea11308d-a7ccd2d4.md) | `OperationName == "Sign-in activity"` |
| [Anomalous non-interactive token issuance after interactive sign-in (AiTM pattern)](../content/standalone-content-anomalous-non-interactive-token-issuance-after-interactive-sign-in-aitm-pattern-2a2c676e-885f-43d9-90cb-2c035772e31c-8b8b5297.md) |  |
| [Anomalous sign-in behavior based on location changes](../content/standalone-content-anomalous-sign-in-behavior-based-on-location-changes-4f4b5316-2225-4bc5-8cc7-d77369476e8b-ebfed091.md) |  |
| [Anomalous sign-in location by user account and authenticating application](../content/standalone-content-anomalous-sign-in-location-by-user-account-and-authenticating-application-8159c663-6724-41b8-9ae8-b328aa8d0c4c-2d3b97c6.md) |  |
| [Anomalous sign-in location by user account and authenticating application - with sign-in details](../content/standalone-content-anomalous-sign-in-location-by-user-account-and-authenticating-application-with-sign-i-7f6e8f14-62fa-4ce6-a490-c07f1d9888ba-4c892312.md) |  |
| [Anomalous sign-in locations increase](../content/standalone-content-anomalous-sign-in-locations-increase-2c67a0a5-62f1-4eab-8a6c-e93a27f2c3e8-cf456f72.md) |  |
| [Break-glass account sign-in detected](../content/standalone-content-break-glass-account-sign-in-detected-1685c69b-d03b-4e71-8171-879d6fefad2d-81b84672.md) |  |
| [Bulk role assignments performed by the same actor in a short window](../content/standalone-content-bulk-role-assignments-performed-by-the-same-actor-in-a-short-window-8d2cc40f-f0e0-49bf-8983-164f7be3975d-39bbfebc.md) | `OperationName in "Add member to role,Add member to role."` |
| [Copilot - Copilot used to access data shortly after a risky sign-in](../content/standalone-content-copilot-copilot-used-to-access-data-shortly-after-a-risky-sign-in-938f3d2c-39de-4c4d-93fd-0db621a41b86-9f84c319.md) |  |
| [Daily location trend per user or app in SignInLogs](../content/standalone-content-daily-location-trend-per-user-or-app-in-signinlogs-2d38f19f-dc97-4f4f-b27f-f093594ab10a-6697723a.md) |  |
| [Daily sign-in location trend per user and app](../content/standalone-content-daily-sign-in-location-trend-per-user-and-app-3e85edb0-2c62-4ad8-94a6-9610410e949c-4630f185.md) |  |
| [Device code authentication from unseen autonomous system](../content/standalone-content-device-code-authentication-from-unseen-autonomous-system-562647c0-5edb-4a47-afa2-fa662efa89bf-e5288b77.md) | `AuthenticationDetails has "deviceCode"`<br>`ResultType == "0"` |
| [Disabled accounts using Squid proxy](../content/standalone-content-disabled-accounts-using-squid-proxy-959fe0f0-7ac0-467c-944f-5b8c6fdc9e72-ec4ae627.md) |  |
| [Dormant privileged identities with no recent sign-ins](../content/standalone-content-dormant-privileged-identities-with-no-recent-sign-ins-0a70fd03-6f58-4df3-ab39-f9d123d538cd-c3ea19c2.md) | `ResultType == "0"` |
| [Entra ID rare user agent per app](../content/standalone-content-entra-id-rare-user-agent-per-app-d190464d-83ac-4734-9953-2cf19826a28f-38ccddb6.md) |  |
| [Entra ID successful sign-in after account disabled](../content/standalone-content-entra-id-successful-sign-in-after-account-disabled-a48850af-8d89-4f31-9a6c-d0217f5ea4f6-d92c8d4e.md) |  |
| [Failed Login Attempt by Expired account](../content/standalone-content-failed-login-attempt-by-expired-account-562900b1-39c4-4baf-a050-9cad1641db35-d62dcff7.md) |  |
| [Failed attempt to access Azure Portal](../content/standalone-content-failed-attempt-to-access-azure-portal-cf83633e-5dfd-4887-993b-c910452439da-614be104.md) | `AppDisplayName contains "Azure Portal"`<br>`ResultType in "50020,50126"` |
| [Failed service logon attempt by user account with available AuditData](../content/standalone-content-failed-service-logon-attempt-by-user-account-with-available-auditdata-22f33a4c-e60f-4817-bbfe-9e2ed33cb596-0585369b.md) |  |
| [Guest account initiating privileged Entra ID operation](../content/standalone-content-guest-account-initiating-privileged-entra-id-operation-bb135137-8f33-45b0-8d0f-78437f79d558-efcddcb9.md) |  |
| [Inactive or new account signins](../content/standalone-content-inactive-or-new-account-signins-847c2652-547d-4d5f-9b71-d2f8d81eac62-a5fd3c40.md) | `OperationName == "Add user"` |
| [Login attempt by Blocked MFA user](../content/standalone-content-login-attempt-by-blocked-mfa-user-75fd68a2-9ed4-4a1c-8bd7-18efe4c99081-5904d25a.md) |  |
| [Login spike with increase failure rate](../content/standalone-content-login-spike-with-increase-failure-rate-528c1708-a67e-4e2f-b76d-d5e5e88a22aa-3bf718cc.md) | `ResultType in "0,50057,50074,50126,51004"` |
| [MFA Spamming](../content/standalone-content-mfa-spamming-7f87c43a-6aff-44fe-907f-651986cbf956-1ec9d2a3.md) | `AuthenticationRequirement == "multiFactorAuthentication"` |
| [MFA method registered from an IP address not seen in user sign-in history](../content/standalone-content-mfa-method-registered-from-an-ip-address-not-seen-in-user-sign-in-history-3d36b19f-cd62-4522-8869-23cdd9cc0c9f-5f452383.md) | `OperationName == "User registered security info"` |
| [Microsoft Entra ID sign-in burst from multiple locations](../content/standalone-content-microsoft-entra-id-sign-in-burst-from-multiple-locations-745a22ec-fed8-49b9-9f62-4570b7709da4-246c7446.md) |  |
| [Password spray at a fixed machine rhythm](../content/standalone-content-password-spray-at-a-fixed-machine-rhythm-e7b201a4-74da-5018-b569-0125ba753c3e-9a838e21.md) |  |
| [Privileged Entra ID account sign-in via legacy authentication protocol](../content/standalone-content-privileged-entra-id-account-sign-in-via-legacy-authentication-protocol-57579898-8421-42a9-a7a1-bf7c777bd355-4f0eb826.md) | `OperationName in "Add member to role,Add member to role."` |
| [Rare domains seen in Cloud Logs](../content/standalone-content-rare-domains-seen-in-cloud-logs-66fb97d1-55c3-4268-ac22-b9742d0fdccc-81d64f4e.md) |  |
| [Same User - Successful logon for a given App and failure on another App within 1m and low distribution](../content/standalone-content-same-user-successful-logon-for-a-given-app-and-failure-on-another-app-within-1m-and-l-bc17381e-07ee-48a2-931f-06a3d9e149c9-2d59aad0.md) |  |
| [Short-window IP failure burst followed by successful sign-in](../content/standalone-content-short-window-ip-failure-burst-followed-by-successful-sign-in-5c3a480b-d7a8-4a9c-a6b5-5bb2e3ebac89-8986ee67.md) |  |
| [Short-window sign-in mismatch between interactive and non-interactive activity](../content/standalone-content-short-window-sign-in-mismatch-between-interactive-and-non-interactive-activity-868599d4-84f7-4c31-ba00-d2a2c87efaab-1195d0e0.md) |  |
| [Sign-in from new country followed by sensitive operation within one hour](../content/standalone-content-sign-in-from-new-country-followed-by-sensitive-operation-within-one-hour-271f4bf9-e387-48ef-a537-654bd53ca8e8-d3920a50.md) |  |
| [Sign-in from unseen IP within 60 minutes of MFA disabled for account](../content/standalone-content-sign-in-from-unseen-ip-within-60-minutes-of-mfa-disabled-for-account-3140d3e9-f87c-48aa-8d81-1b78b6c5d7bf-214ee023.md) | `OperationName in "Disable Strong Authentication,User deleted security info"` |
| [Sign-ins after employee termination date](../content/standalone-content-sign-ins-after-employee-termination-date-e31cdf89-afae-4fec-ae33-10cfb44cc990-7a203968.md) |  |
| [Signin Logs with expanded Conditional Access Policies](../content/standalone-content-signin-logs-with-expanded-conditional-access-policies-4eb6d052-9873-4092-b989-66eae780e203-95b234ca.md) |  |
| [Tracking Password Changes](../content/standalone-content-tracking-password-changes-bac44fe4-c0bc-4e90-aa48-2e346fda803f-28bae834.md) |  |
| [Tracking Privileged Account Rare Activity](../content/standalone-content-tracking-privileged-account-rare-activity-431cccd3-2dff-46ee-b34b-61933e45f556-2c02c0bd.md) |  |
| [Users completing MFA with SMS text message](../content/standalone-content-users-completing-mfa-with-sms-text-message-5338fc52-a928-4971-99b0-0e87e4c42e7f-4d93ee86.md) |  |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Administrators Authenticating to Another Microsoft Entra ID Tenant](../content/github-only-administrators-authenticating-to-another-microsoft-entra-id-tenant-3a0447c1-7f43-43d0-aeac-d5e1247964a8-2f7868c7.md) | `ResultType == "0"`<br>`RiskLevelAggregated != "none"` |
| [Anomalous Sign Ins Based on Time](../content/github-only-anomalous-sign-ins-based-on-time-8ed5b8f1-a43a-49dc-847c-e44d7a590c17-dc2eb175.md) |  |
| [Dormant Service Principal Update Creds and Logs In](../content/github-only-dormant-service-principal-update-creds-and-logs-in-e7cdfacc-d112-45c7-9e8f-2b52948d075c-2b79fa66.md) |  |
| [Dormant User Update MFA and Logs In](../content/github-only-dormant-user-update-mfa-and-logs-in-a67834b0-3359-40be-bf11-71faac93b509-e1f0ddc9.md) | `OperationName == "User registered security info"` |
| [Dormant User Update MFA and Logs In - UEBA](../content/github-only-dormant-user-update-mfa-and-logs-in-ueba-6adc74fb-37f9-4187-ba7c-84269b09a485-ad8c1897.md) |  |
| [High Risk Sign In Around Authentication Method Added or Device Registration](../content/github-only-high-risk-sign-in-around-authentication-method-added-or-device-registration-d61c3213-77ba-4998-8818-1da2f85dacdf-af95e228.md) | `NetworkLocationDetails == "[]"`<br>`OperationName in "Register device,User registered security info"`<br>`RiskLevelDuringSignIn == "high"` |
| [Low & slow password attempts with volatile IP addresses](../content/github-only-low-&-slow-password-attempts-with-volatile-ip-addresses-3d217bb4-9cc2-4aba-838a-48e606e910e6-6761ead7.md) | `ResultType == "0"` |
| [New Location Sign in with Mail forwarding activity](../content/github-only-new-location-sign-in-with-mail-forwarding-activity-a689a21c-9369-47e6-b5fa-e1f65045c1cf-7ac74009.md) |  |
| [Privileged Accounts Locked Out](../content/github-only-privileged-accounts-locked-out-fc12c925-84ce-4371-bcff-e745cd937da6-285eba43.md) | `ResultType == "50053"` |
| [Risky Sign-in with Device Registration](../content/github-only-risky-sign-in-with-device-registration-f9f8b17c-52ed-4fd1-8edd-6278b6e2669f-6359d664.md) | `OperationName == "Add registered owner to device"` |
| [Sign-ins from IPs that attempt sign-ins to disabled accounts](../content/github-only-sign-ins-from-ips-that-attempt-sign-ins-to-disabled-accounts-53b6d42e-ff74-46a8-abee-ec72181f66ba-e036bce2.md) | `ResultType in "0,50057"` |
| [Smart Lockouts](../content/github-only-smart-lockouts-02e86bf2-172c-4444-ae8e-e94c5ce2bea3-cf06fb78.md) | `ResultType == "50053"` |
| [Spike in failed sign-in events](../content/github-only-spike-in-failed-sign-in-events-51f4faf9-c3b1-4e9f-9c90-5d6afd191552-ac3569e5.md) |  |
| [Storage Account Key Enumeration](../content/github-only-storage-account-key-enumeration-f19f913f-292a-41ed-9ac0-f3ea5e703d36-1724f133.md) | `AppDisplayName !in "Office 365 Exchange Online,Skype for Business Online,Office 365 SharePoint Online"` |
| [Successful Sign-In From Non-Compliant Device with bulk download activity](../content/github-only-successful-sign-in-from-non-compliant-device-with-bulk-download-activity-a5bb38e3-5ee2-47fe-a65d-c3c9341112ef-2c20eff5.md) | `ConditionalAccessStatus == "success"`<br>`OperationName has_any "Download group members,Download groups,Download user registration details,Download users"` |
| [Unfamiliar Signin Correlation with AzurePortal Signin Attempts and AuditLogs](../content/github-only-unfamiliar-signin-correlation-with-azureportal-signin-attempts-and-auditlogs-6962473c-bcb8-421d-a0db-826078cad280-15192c3c.md) | `AppDisplayName == "Azure Portal"`<br>`OperationName has_any "Add member to role"` |
| [User Account Linked to Storage Account File Upload](../content/github-only-user-account-linked-to-storage-account-file-upload-bee57113-7b9d-4158-958c-a7f3d534c6c4-d30a8c48.md) | `OperationName in "PutBlob,PutRange"` |
| [Users Authenticating to Other Microsoft Entra ID Tenants](../content/github-only-users-authenticating-to-other-microsoft-entra-id-tenants-9b4a1f38-2fae-44dd-9e85-685a2e4b9bb5-c7672be4.md) | `ResultType == "0"`<br>`RiskLevelAggregated != "none"` |

### Workbooks (46)

**In solution [1Password](../solutions/1password.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [1Password](../content/1password-1password-c64d377e.md) |  |

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Log4jPostCompromiseHunting](../content/apache-log4j-vulnerability-detection-log4jpostcompromisehunting-8811d292.md) |  |

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `OperationName in "Add member to role,Add user,AzureFirewallIDSLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create"`<br>`OperationName contains "delete"`<br>`OperationName contains "lockbox"`<br>`OperationName contains "remove"`<br>`OperationName contains "update"`

| Workbook |
|:-------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `OperationName contains "PIM"`

| Workbook |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `AuthenticationRequirement == "multiFactorAuthentication"`<br>`OperationName in "Add member to role,Add user,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "Add"`<br>`OperationName contains "Audit"`<br>`OperationName contains "Change"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Log"`<br>`OperationName contains "Monitor"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationName contains "Update"`<br>`OperationName contains "Write"`<br>`OperationName contains "reset"`<br>`UserPrincipalName !contains "["`

| Workbook |
|:-------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `OperationName in "Add member to role,Add user,Consent to application,Reset user password,Update user"`<br>`OperationName == "Sign-in activity"`<br>`OperationName != "Consent to application"`

| Workbook |
|:-------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSAThreatIntelligence](../content/dugganusa-threat-intelligence-dugganusathreatintelligence-9990ae2d.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) |  |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `OperationName in "Add member to role,Add user,Consent to application,Reset user password,Update user"`<br>`OperationName == "Sign-in activity"`<br>`OperationName != "Consent to application"`

| Workbook |
|:-------------|
| [GDPRComplianceAndDataSecurity](../content/gdpr-compliance-&-data-security-gdprcomplianceanddatasecurity-a0958a9a.md) |

**In solution [Global Secure Access](../solutions/global-secure-access.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [GSANetworkTraffic](../content/global-secure-access-gsanetworktraffic-b1c45294.md) |  |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):** `AuthenticationRequirement == "multiFactorAuthentication"`

| Workbook |
|:-------------|
| [HIPAACompliance](../content/hipaa-compliance-hipaacompliance-3850f8c8.md) |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):** `OperationName in "Add app role assignment to service principal,Add delegated permission grant,Add service principal credentials,Admin deleted security info,Admin registered security info,Admin updated security info,Consent to application,GetBlob,ListBlobs,ListBlobsHierarchySegment,ListContainersSegment,Set domain authentication,Set federation settings on domain,User changed default security info,User deleted security info,User registered security info,User updated security info"`<br>`OperationName has_any "clusterrolebindings,rolebindings"`<br>`OperationName has_any "cronjobs,daemonsets"`<br>`OperationName has_any "cronjobs/create,daemonsets/create"`

| Workbook |
|:-------------|
| [HybridAttack-Cloud&Identity](../content/hybrid-attack-cloud-&-identity-hybridattack-cloud&identity-847f4a4f.md) |

**In solution [Lastpass Enterprise Activity Monitoring](../solutions/lastpass-enterprise-activity-monitoring.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [LastPassWorkbook](../content/lastpass-enterprise-activity-monitoring-lastpassworkbook-a0d8c4ef.md) |  |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Lumen-Threat-Feed-Overview](../content/lumen-defender-threat-feed-lumen-threat-feed-overview-139c887c.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `AppDisplayName in "Azure Active Directory PowerShell,Microsoft Azure CLI"`<br>`AppDisplayName contains "ACOM"`<br>`AppDisplayName contains "CLI"`<br>`AppDisplayName contains "PowerShell"`<br>`AppDisplayName contains "command"`<br>`AppDisplayName contains "graph"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,Reset user password,Update user"`<br>`OperationName !contains "external"`<br>`OperationName !contains "invite"`<br>`OperationName !contains "licnense"`<br>`OperationName contains "group"`<br>`OperationName contains "member"`<br>`OperationName contains "principal"`<br>`OperationName contains "role"`<br>`OperationName contains "user"`

| Workbook |
|:-------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureActiveDirectorySignins](../content/microsoft-entra-id-azureactivedirectorysignins-97204667.md) |  |
| [ConditionalAccessSISM](../content/microsoft-entra-id-conditionalaccesssism-90abe712.md) | `OperationName in "Add conditional access policy,Add member to group,Add member to restricted management administrative unit,Delete conditional access policy,Remove member from group,Remove member from restricted management administrative unit,Update conditional access policy,Update group"` |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `AppDisplayName contains "Portal"`<br>`OperationName in "Add member to role,Add user,Consent to application,Create Deployment,Create or Update Virtual Machine,Create role assignment,List Storage Account Keys,Reset user password,Update user"`<br>`OperationName in "Set domain authentication,Set federation settings on domain,Sign-in activity"`<br>`OperationName != "Consent to application"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Update"`<br>`OperationName contains "delet"`<br>`OperationName contains "delete"`<br>`OperationName contains "remove"`<br>`OperationName has "Create"`<br>`OperationName has_any "Create,Update"`<br>`OperationName has_any "Ip,Security Rule"`

| Workbook |
|:-------------|
| [InsiderRiskManagement](../content/microsoftpurviewinsiderriskmanagement-insiderriskmanagement-37830b82.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `OperationName contains "Delete"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`

| Workbook |
|:-------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |

**In solution [SOC Handbook](../solutions/soc-handbook.md):** `AppDisplayName == "Windows Sign In"`<br>`OperationName == "Consent to application"`<br>`OperationName == "Disable Strong Authentication"`<br>`OperationName contains "password"`

| Workbook |
|:-------------|
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `OperationName has_any "Add directory role member,Add member to role,Add user,Create user,Role assignment,Update user"`<br>`OperationName has_any "directory write,policy update,role assignment,role update"`

| Workbook |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-6426e0a3.md) |

**In solution [Teams](../solutions/teams.md):** `AppDisplayName startswith "Microsoft Teams"`<br>`ResultType == "0"`<br>`ResultType !in "0,50140"`

| Workbook |
|:-------------|
| [MicrosoftTeams](../content/teams-microsoftteams-d6922450.md) |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DynamicThreatModeling&Response](../content/threatanalysis&response-dynamicthreatmodeling&response-54123c47.md) |  |

**In solution [Windows Firewall](../solutions/windows-firewall.md):** `ResultType == "0"`<br>`ResultType != "0"`

| Workbook |
|:-------------|
| [WindowsFirewall](../content/windows-firewall-windowsfirewall-6cfebfa8.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `AppDisplayName has_any "teams"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,AzureFirewallThreatIntelLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`

| Workbook |
|:-------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [1Password Events Workbook](../content/github-only-1password-events-workbook-b1b32edc.md) |  |
| [Advanced Workbook Concepts](../content/github-only-advanced-workbook-concepts-92a4c50b.md) |  |
| [Azure AD Audit, Activity and Sign-in logs](../content/github-only-azure-ad-audit,-activity-and-sign-in-logs-303521d2.md) |  |
| [Azure Log Coverage](../content/github-only-azure-log-coverage-8fd54311.md) |  |
| [ConditionalAccessTrendsandChanges](../content/github-only-conditionalaccesstrendsandchanges-114c89ab.md) | `OperationName in "Add conditional access policy,Add member to group,Delete conditional access policy,Update conditional access policy"`<br>`OperationName contains "group"` |
| [Data Security - Sensitive Data Impact Assessment](../content/github-only-data-security-sensitive-data-impact-assessment-30fa7d6b.md) |  |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) | `AuthenticationRequirement in "multiFactorAuthentication,singleFactorAuthentication"`<br>`ConditionalAccessStatus == "notApplied"`<br>`NetworkLocationDetails == "[]"`<br>`OperationName in "Add app role assignment grant to user,Add application,Add group,Add member to role,Add member to role completed (PIM activation),Add user,Create access package,Reset user password,Update conditional access policy,Update user,User requests access package assignment"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create access package"`<br>`OperationName contains "permanent"`<br>`OperationName has "User requests access package assignment"`<br>`OperationName has "application"` |
| [Insecure Protocols](../content/github-only-insecure-protocols-c9781489.md) | `ClientAppUsed !in "Browser,Mobile Apps`<br>`Desktop clients"`<br>`ResultType == "0"` |
| [Investigation Insights](../content/github-only-investigation-insights-d9dbec57.md) | `AppDisplayName == "Windows Sign In"`<br>`OperationName == "Consent to application"`<br>`OperationName == "Disable Strong Authentication"`<br>`OperationName contains "password"` |
| [Licensing Governance](../content/github-only-licensing-governance-9e10bebb.md) | `ResultType == "0"` |
| [Microsoft Copilot For Security Monitoring](../content/github-only-microsoft-copilot-for-security-monitoring-0b6e671b.md) |  |
| [Microsoft Entra ID Sign-in logs](../content/github-only-microsoft-entra-id-sign-in-logs-ce9e2560.md) |  |
| [Microsoft Security Feature & Telemetry Utilization](../content/github-only-microsoft-security-feature-&-telemetry-utilization-6e7bf37f.md) |  |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |
| [Sentinel Workspace Recon Tools](../content/github-only-sentinel-workspace-recon-tools-a6023dc5.md) |  |
| [SolarWinds Post Compromise Hunting](../content/github-only-solarwinds-post-compromise-hunting-75a81db2.md) | `OperationName == "Add member to group"`<br>`OperationName in "Set domain authentication,Set federation settings on domain"`<br>`OperationName has_any "Add service principal,Certificates`<br>`secrets management"`<br>`TokenIssuerType == "AzureAD"` |
| [User Analytics](../content/github-only-user-analytics-431a02ba.md) |  |
| [User Map information](../content/github-only-user-map-information-34f6bdcc.md) |  |
| [Windows Firewall via AMA](../content/github-only-windows-firewall-via-ama-1497e7c2.md) | `ResultType == "0"`<br>`ResultType != "0"` |
| [Workspace Usage Report](../content/github-only-workspace-usage-report-bc24c7df.md) | `AuthenticationRequirement in "multiFactorAuthentication,singleFactorAuthentication"`<br>`AuthenticationRequirement != "multiFactorAuthentication"` |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) | `AuthenticationRequirement in "multiFactorAuthentication,singleFactorAuthentication"`<br>`ConditionalAccessStatus == "notApplied"`<br>`NetworkLocationDetails == "[]"`<br>`OperationName in "Add app role assignment grant to user,Add application,Add group,Add member to role,Add member to role completed (PIM activation),Add user,Create access package,Reset user password,Update conditional access policy,Update user,User requests access package assignment"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create access package"`<br>`OperationName contains "permanent"`<br>`OperationName has "User requests access package assignment"`<br>`OperationName has "application"` |

### ISOC Workbooks (15)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `OperationName contains "PIM"`

| Content Item |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `AuthenticationRequirement == "multiFactorAuthentication"`<br>`OperationName in "Add member to role,Add user,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "Add"`<br>`OperationName contains "Audit"`<br>`OperationName contains "Change"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Log"`<br>`OperationName contains "Monitor"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationName contains "Update"`<br>`OperationName contains "Write"`<br>`OperationName contains "reset"`<br>`UserPrincipalName !contains "["`

| Content Item |
|:-------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `OperationName in "Add member to role,Add user,Consent to application,Reset user password,Update user"`<br>`OperationName == "Sign-in activity"`<br>`OperationName != "Consent to application"`

| Content Item |
|:-------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `OperationName in "Add member to role,Add user,Consent to application,Reset user password,Update user"`<br>`OperationName == "Sign-in activity"`<br>`OperationName != "Consent to application"`

| Content Item |
|:-------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |

**In solution [Global Secure Access](../solutions/global-secure-access.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Network Traffic Insights](../content/global-secure-access-network-traffic-insights-6a3b856c-b1cc-5220-9e0c-2fb02c806c6e-f2d016ba.md) |  |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):** `AuthenticationRequirement == "multiFactorAuthentication"`

| Content Item |
|:-------------|
| [HIPAA Compliance Workbook (Preview)](../content/hipaa-compliance-hipaa-compliance-workbook-preview-30cac020-0a57-5d5b-abeb-282bc1b66a9d-2108bec2.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `AppDisplayName in "Azure Active Directory PowerShell,Microsoft Azure CLI"`<br>`AppDisplayName contains "ACOM"`<br>`AppDisplayName contains "CLI"`<br>`AppDisplayName contains "PowerShell"`<br>`AppDisplayName contains "command"`<br>`AppDisplayName contains "graph"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,Reset user password,Update user"`<br>`OperationName !contains "external"`<br>`OperationName !contains "invite"`<br>`OperationName !contains "licnense"`<br>`OperationName contains "group"`<br>`OperationName contains "member"`<br>`OperationName contains "principal"`<br>`OperationName contains "role"`<br>`OperationName contains "user"`

| Content Item |
|:-------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Entra ID Sign-in logs](../content/microsoft-entra-id-microsoft-entra-id-sign-in-logs-e3225544-e3af-594a-a57d-538115cb8ec8-82140f54.md) |  |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):** `AppDisplayName contains "Portal"`<br>`OperationName in "Add member to role,Add user,Consent to application,Create Deployment,Create or Update Virtual Machine,Create role assignment,List Storage Account Keys,Reset user password,Update user"`<br>`OperationName in "Set domain authentication,Set federation settings on domain,Sign-in activity"`<br>`OperationName != "Consent to application"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Update"`<br>`OperationName contains "delet"`<br>`OperationName contains "delete"`<br>`OperationName contains "remove"`<br>`OperationName has "Create"`<br>`OperationName has_any "Create,Update"`<br>`OperationName has_any "Ip,Security Rule"`

| Content Item |
|:-------------|
| [Insider Risk Management](../content/microsoftpurviewinsiderriskmanagement-insider-risk-management-a64cd54c-4dbc-5796-854d-1516c9fe1892-0584c18a.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `OperationName contains "Delete"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`

| Content Item |
|:-------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |

**In solution [SOX IT Compliance](../solutions/sox-it-compliance.md):** `OperationName has_any "Add directory role member,Add member to role,Add user,Create user,Role assignment,Update user"`<br>`OperationName has_any "directory write,policy update,role assignment,role update"`

| Content Item |
|:-------------|
| [SOXITCompliance](../content/sox-it-compliance-soxitcompliance-92992aac-b0c0-5748-9d46-9439c3d9a2b7-2062b30a.md) |

**In solution [Teams](../solutions/teams.md):** `AppDisplayName startswith "Microsoft Teams"`<br>`ResultType == "0"`<br>`ResultType !in "0,50140"`

| Content Item |
|:-------------|
| [Microsoft Teams](../content/teams-microsoft-teams-847ddd82-4cda-55f4-949f-7b7dd3069496-774e116a.md) |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dynamic Threat Modeling Response](../content/threatanalysis&response-dynamic-threat-modeling-response-10651302-bb47-53a9-a6d8-ad6134d83582-5ac6388b.md) |  |

**In solution [Windows Firewall](../solutions/windows-firewall.md):** `ResultType == "0"`<br>`ResultType != "0"`

| Content Item |
|:-------------|
| [Windows Firewall](../content/windows-firewall-windows-firewall-80c9fb2b-e992-5547-a029-b7d28fd287b3-c3ec5aaa.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `AppDisplayName has_any "teams"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,AzureFirewallThreatIntelLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`

| Content Item |
|:-------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |

## Parsers Using This Table (1)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAuthenticationSigninLogs](../asim/asimauthenticationsigninlogs.md) | Authentication | Microsoft Entra ID |  |

## Resource Types

This table collects data from the following Azure resource types:

- `microsoft.graph/tenants`

## Selection Criteria Summary (61 criteria, 104 total references)

References by type: 0 connectors, 104 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ResultType == "0"` | - | 12 | - | - | **12** |
| `AuthenticationRequirement == "multiFactorAuthentication"` | - | 5 | - | - | **5** |
| `OperationName in "Add member to role,Add user,Consent to application,Reset user password,Update user"`<br>`OperationName == "Sign-in activity"`<br>`OperationName != "Consent to application"` | - | 4 | - | - | **4** |
| `ResultType == "0"`<br>`ResultType != "0"` | - | 3 | - | - | **3** |
| `ResourceIdentity == "00000007-0000-0000-c000-000000000000"` | - | 2 | - | - | **2** |
| `NetworkLocationDetails !has "trustedNamedLocation"`<br>`ResultType == "0"` | - | 2 | - | - | **2** |
| `AppDisplayName == "Windows Sign In"` | - | 2 | - | - | **2** |
| `ResultType == "500121"` | - | 2 | - | - | **2** |
| `OperationName == "Add unverified domain"` | - | 2 | - | - | **2** |
| `RiskState == "atRisk"` | - | 2 | - | - | **2** |
| `AppDisplayName in "ADFS Trust,Azure Portal,Microsoft Azure PowerShell"`<br>`RiskLevelAggregated == "high"`<br>`RiskLevelDuringSignIn == "high"` | - | 2 | - | - | **2** |
| `ResultType in "0,50057"` | - | 2 | - | - | **2** |
| `ResultType == "50057"` | - | 2 | - | - | **2** |
| `ResultType == "0"`<br>`RiskLevelAggregated != "none"` | - | 2 | - | - | **2** |
| `OperationName in "Add member to role,Add member to role."` | - | 2 | - | - | **2** |
| `OperationName == "User registered security info"` | - | 2 | - | - | **2** |
| `ResultType == "50053"` | - | 2 | - | - | **2** |
| `OperationName contains "PIM"` | - | 2 | - | - | **2** |
| `AuthenticationRequirement == "multiFactorAuthentication"`<br>`OperationName in "Add member to role,Add user,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "Add"`<br>`OperationName contains "Audit"`<br>`OperationName contains "Change"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Log"`<br>`OperationName contains "Monitor"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"`<br>`OperationName contains "Update"`<br>`OperationName contains "Write"`<br>`OperationName contains "reset"`<br>`UserPrincipalName !contains "["` | - | 2 | - | - | **2** |
| `AppDisplayName in "Azure Active Directory PowerShell,Microsoft Azure CLI"`<br>`AppDisplayName contains "ACOM"`<br>`AppDisplayName contains "CLI"`<br>`AppDisplayName contains "PowerShell"`<br>`AppDisplayName contains "command"`<br>`AppDisplayName contains "graph"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,Reset user password,Update user"`<br>`OperationName !contains "external"`<br>`OperationName !contains "invite"`<br>`OperationName !contains "licnense"`<br>`OperationName contains "group"`<br>`OperationName contains "member"`<br>`OperationName contains "principal"`<br>`OperationName contains "role"`<br>`OperationName contains "user"` | - | 2 | - | - | **2** |
| `AppDisplayName contains "Portal"`<br>`OperationName in "Add member to role,Add user,Consent to application,Create Deployment,Create or Update Virtual Machine,Create role assignment,List Storage Account Keys,Reset user password,Update user"`<br>`OperationName in "Set domain authentication,Set federation settings on domain,Sign-in activity"`<br>`OperationName != "Consent to application"`<br>`OperationName contains "Create"`<br>`OperationName contains "Delete"`<br>`OperationName contains "Update"`<br>`OperationName contains "delet"`<br>`OperationName contains "delete"`<br>`OperationName contains "remove"`<br>`OperationName has "Create"`<br>`OperationName has_any "Create,Update"`<br>`OperationName has_any "Ip,Security Rule"` | - | 2 | - | - | **2** |
| `OperationName contains "Delete"`<br>`OperationName contains "PIM"`<br>`OperationName contains "Remove"` | - | 2 | - | - | **2** |
| `AppDisplayName == "Windows Sign In"`<br>`OperationName == "Consent to application"`<br>`OperationName == "Disable Strong Authentication"`<br>`OperationName contains "password"` | - | 2 | - | - | **2** |
| `OperationName has_any "Add directory role member,Add member to role,Add user,Create user,Role assignment,Update user"`<br>`OperationName has_any "directory write,policy update,role assignment,role update"` | - | 2 | - | - | **2** |
| `AppDisplayName startswith "Microsoft Teams"`<br>`ResultType == "0"`<br>`ResultType !in "0,50140"` | - | 2 | - | - | **2** |
| `AppDisplayName has_any "teams"`<br>`OperationName in "Add member to role,Add user,ApplicationGatewayFirewall,AzureFirewallIDSLog,AzureFirewallThreatIntelLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"` | - | 2 | - | - | **2** |
| `AuthenticationRequirement in "multiFactorAuthentication,singleFactorAuthentication"`<br>`ConditionalAccessStatus == "notApplied"`<br>`NetworkLocationDetails == "[]"`<br>`OperationName in "Add app role assignment grant to user,Add application,Add group,Add member to role,Add member to role completed (PIM activation),Add user,Create access package,Reset user password,Update conditional access policy,Update user,User requests access package assignment"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create access package"`<br>`OperationName contains "permanent"`<br>`OperationName has "User requests access package assignment"`<br>`OperationName has "application"` | - | 2 | - | - | **2** |
| `OperationName == "Update Application"` | - | 1 | - | - | **1** |
| `ResultType in "0,50125,50140"` | - | 1 | - | - | **1** |
| `ResultType == "0"`<br>`RiskState == "atRisk"` | - | 1 | - | - | **1** |
| `OperationName == "Delete user"` | - | 1 | - | - | **1** |
| `AuthenticationRequirement == "singleFactorAuthentication"`<br>`ResultType == "0"` | - | 1 | - | - | **1** |
| `ResultType in "500121,50074"` | - | 1 | - | - | **1** |
| `ResultType != "0"` | - | 1 | - | - | **1** |
| `OperationName == "Update user"` | - | 1 | - | - | **1** |
| `AppDisplayName == "Office 365 Exchange Online"`<br>`ConditionalAccessStatus == "success"` | - | 1 | - | - | **1** |
| `OperationName in "Set domain authentication,Set federation settings on domain"` | - | 1 | - | - | **1** |
| `OperationName in "Admin deleted security info,Admin registered security info,Admin updated security info,User changed default security info,User deleted security info,User registered security info,User updated security info"` | - | 1 | - | - | **1** |
| `ResultType in "50125,50140,70043,70044"` | - | 1 | - | - | **1** |
| `ResourceIdentity == "00000007-0000-0000-c000-000000000000"`<br>`ResultType == "0"` | - | 1 | - | - | **1** |
| `AuthenticationRequirement == "singleFactorAuthentication"`<br>`ResourceIdentity == "00000007-0000-0000-c000-000000000000"`<br>`ResultType == "0"` | - | 1 | - | - | **1** |
| `RiskDetail != "none"` | - | 1 | - | - | **1** |
| `OperationName in "PutBlob,PutRange"` | - | 1 | - | - | **1** |
| `AuthenticationDetails has "deviceCode"`<br>`ResultType == "0"` | - | 1 | - | - | **1** |
| `NetworkLocationDetails == "[]"`<br>`OperationName in "Register device,User registered security info"`<br>`RiskLevelDuringSignIn == "high"` | - | 1 | - | - | **1** |
| `OperationName in "Disable Strong Authentication,User deleted security info"` | - | 1 | - | - | **1** |
| `ConditionalAccessStatus == "success"`<br>`OperationName has_any "Download group members,Download groups,Download user registration details,Download users"` | - | 1 | - | - | **1** |
| `AppDisplayName !in "Office 365 Exchange Online,Skype for Business Online,Office 365 SharePoint Online"` | - | 1 | - | - | **1** |
| `AppDisplayName == "Azure Portal"`<br>`OperationName has_any "Add member to role"` | - | 1 | - | - | **1** |
| `OperationName == "Sign-in activity"` | - | 1 | - | - | **1** |
| `OperationName == "Add user"` | - | 1 | - | - | **1** |
| `ResultType in "0,50057,50074,50126,51004"` | - | 1 | - | - | **1** |
| `OperationName == "Add registered owner to device"` | - | 1 | - | - | **1** |
| `AppDisplayName contains "Azure Portal"`<br>`ResultType in "50020,50126"` | - | 1 | - | - | **1** |
| `OperationName in "Add member to role,Add user,AzureFirewallIDSLog,NetworkSecurityGroupEvents,Reset user password,Update user"`<br>`OperationName contains "PIM"`<br>`OperationName contains "create"`<br>`OperationName contains "delete"`<br>`OperationName contains "lockbox"`<br>`OperationName contains "remove"`<br>`OperationName contains "update"` | - | 1 | - | - | **1** |
| `OperationName in "Add app role assignment to service principal,Add delegated permission grant,Add service principal credentials,Admin deleted security info,Admin registered security info,Admin updated security info,Consent to application,GetBlob,ListBlobs,ListBlobsHierarchySegment,ListContainersSegment,Set domain authentication,Set federation settings on domain,User changed default security info,User deleted security info,User registered security info,User updated security info"`<br>`OperationName has_any "clusterrolebindings,rolebindings"`<br>`OperationName has_any "cronjobs,daemonsets"`<br>`OperationName has_any "cronjobs/create,daemonsets/create"` | - | 1 | - | - | **1** |
| `OperationName in "Add conditional access policy,Add member to group,Add member to restricted management administrative unit,Delete conditional access policy,Remove member from group,Remove member from restricted management administrative unit,Update conditional access policy,Update group"` | - | 1 | - | - | **1** |
| `OperationName in "Add conditional access policy,Add member to group,Delete conditional access policy,Update conditional access policy"`<br>`OperationName contains "group"` | - | 1 | - | - | **1** |
| `ClientAppUsed !in "Browser,Mobile Apps`<br>`Desktop clients"`<br>`ResultType == "0"` | - | 1 | - | - | **1** |
| `OperationName == "Add member to group"`<br>`OperationName in "Set domain authentication,Set federation settings on domain"`<br>`OperationName has_any "Add service principal,Certificates`<br>`secrets management"`<br>`TokenIssuerType == "AzureAD"` | - | 1 | - | - | **1** |
| `AuthenticationRequirement in "multiFactorAuthentication,singleFactorAuthentication"`<br>`AuthenticationRequirement != "multiFactorAuthentication"` | - | 1 | - | - | **1** |
| **Total** | **0** | **104** | **0** | **0** | **104** |

### AppDisplayName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Windows Sign In` | - | 4 | - | - | **4** |
| `Azure Portal` | - | 3 | - | - | **3** |
| `ADFS Trust` | - | 2 | - | - | **2** |
| `Microsoft Azure PowerShell` | - | 2 | - | - | **2** |
| `Azure Active Directory PowerShell` | - | 2 | - | - | **2** |
| `Microsoft Azure CLI` | - | 2 | - | - | **2** |
| `contains ACOM` | - | 2 | - | - | **2** |
| `contains CLI` | - | 2 | - | - | **2** |
| `contains PowerShell` | - | 2 | - | - | **2** |
| `contains command` | - | 2 | - | - | **2** |
| `contains graph` | - | 2 | - | - | **2** |
| `contains Portal` | - | 2 | - | - | **2** |
| `startswith Microsoft Teams` | - | 2 | - | - | **2** |
| `has_any teams` | - | 2 | - | - | **2** |
| `Office 365 Exchange Online` | - | 1 | - | - | **1** |
| `!= Office 365 Exchange Online` | - | 1 | - | - | **1** |
| `!= Skype for Business Online` | - | 1 | - | - | **1** |
| `!= Office 365 SharePoint Online` | - | 1 | - | - | **1** |
| `contains Azure Portal` | - | 1 | - | - | **1** |

### AuthenticationDetails

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has deviceCode` | - | 1 | - | - | **1** |

### AuthenticationRequirement

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `multiFactorAuthentication` | - | 10 | - | - | **10** |
| `singleFactorAuthentication` | - | 5 | - | - | **5** |
| `!= multiFactorAuthentication` | - | 1 | - | - | **1** |

### ClientAppUsed

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= Browser` | - | 1 | - | - | **1** |
| `!= Mobile Apps` | - | 1 | - | - | **1** |

### ConditionalAccessStatus

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `success` | - | 2 | - | - | **2** |
| `notApplied` | - | 2 | - | - | **2** |

### NetworkLocationDetails

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `[]` | - | 3 | - | - | **3** |
| `!has trustedNamedLocation` | - | 2 | - | - | **2** |

### OperationName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Add member to role` | - | 15 | - | - | **15** |
| `Update user` | - | 14 | - | - | **14** |
| `Add user` | - | 14 | - | - | **14** |
| `Reset user password` | - | 13 | - | - | **13** |
| `contains PIM` | - | 11 | - | - | **11** |
| `Consent to application` | - | 9 | - | - | **9** |
| `Sign-in activity` | - | 7 | - | - | **7** |
| `contains Delete` | - | 6 | - | - | **6** |
| `!= Consent to application` | - | 6 | - | - | **6** |
| `Set domain authentication` | - | 5 | - | - | **5** |
| `Set federation settings on domain` | - | 5 | - | - | **5** |
| `User registered security info` | - | 5 | - | - | **5** |
| `AzureFirewallIDSLog` | - | 5 | - | - | **5** |
| `NetworkSecurityGroupEvents` | - | 5 | - | - | **5** |
| `contains Create` | - | 4 | - | - | **4** |
| `contains Remove` | - | 4 | - | - | **4** |
| `contains Update` | - | 4 | - | - | **4** |
| `ApplicationGatewayFirewall` | - | 4 | - | - | **4** |
| `User deleted security info` | - | 3 | - | - | **3** |
| `Disable Strong Authentication` | - | 3 | - | - | **3** |
| `has_any Add member to role` | - | 3 | - | - | **3** |
| `contains delete` | - | 3 | - | - | **3** |
| `contains remove` | - | 3 | - | - | **3** |
| `contains group` | - | 3 | - | - | **3** |
| `Add member to group` | - | 3 | - | - | **3** |
| `Add unverified domain` | - | 2 | - | - | **2** |
| `Admin deleted security info` | - | 2 | - | - | **2** |
| `Admin registered security info` | - | 2 | - | - | **2** |
| `Admin updated security info` | - | 2 | - | - | **2** |
| `User changed default security info` | - | 2 | - | - | **2** |
| `User updated security info` | - | 2 | - | - | **2** |
| `Add member to role.` | - | 2 | - | - | **2** |
| `contains Add` | - | 2 | - | - | **2** |
| `contains Audit` | - | 2 | - | - | **2** |
| `contains Change` | - | 2 | - | - | **2** |
| `contains Log` | - | 2 | - | - | **2** |
| `contains Monitor` | - | 2 | - | - | **2** |
| `contains Write` | - | 2 | - | - | **2** |
| `contains reset` | - | 2 | - | - | **2** |
| `!contains external` | - | 2 | - | - | **2** |
| `!contains invite` | - | 2 | - | - | **2** |
| `!contains licnense` | - | 2 | - | - | **2** |
| `contains member` | - | 2 | - | - | **2** |
| `contains principal` | - | 2 | - | - | **2** |
| `contains role` | - | 2 | - | - | **2** |
| `contains user` | - | 2 | - | - | **2** |
| `Add conditional access policy` | - | 2 | - | - | **2** |
| `Delete conditional access policy` | - | 2 | - | - | **2** |
| `Update conditional access policy` | - | 2 | - | - | **2** |
| `Create Deployment` | - | 2 | - | - | **2** |
| `Create or Update Virtual Machine` | - | 2 | - | - | **2** |
| `Create role assignment` | - | 2 | - | - | **2** |
| `List Storage Account Keys` | - | 2 | - | - | **2** |
| `contains delet` | - | 2 | - | - | **2** |
| `has Create` | - | 2 | - | - | **2** |
| `has_any Create` | - | 2 | - | - | **2** |
| `has_any Update` | - | 2 | - | - | **2** |
| `has_any Ip` | - | 2 | - | - | **2** |
| `has_any Security Rule` | - | 2 | - | - | **2** |
| `contains password` | - | 2 | - | - | **2** |
| `has_any Add directory role member` | - | 2 | - | - | **2** |
| `has_any Add user` | - | 2 | - | - | **2** |
| `has_any Create user` | - | 2 | - | - | **2** |
| `has_any Role assignment` | - | 2 | - | - | **2** |
| `has_any Update user` | - | 2 | - | - | **2** |
| `has_any directory write` | - | 2 | - | - | **2** |
| `has_any policy update` | - | 2 | - | - | **2** |
| `has_any role assignment` | - | 2 | - | - | **2** |
| `has_any role update` | - | 2 | - | - | **2** |
| `AzureFirewallThreatIntelLog` | - | 2 | - | - | **2** |
| `contains create access package` | - | 2 | - | - | **2** |
| `contains permanent` | - | 2 | - | - | **2** |
| `has User requests access package assignment` | - | 2 | - | - | **2** |
| `has application` | - | 2 | - | - | **2** |
| `Update Application` | - | 1 | - | - | **1** |
| `Delete user` | - | 1 | - | - | **1** |
| `PutBlob` | - | 1 | - | - | **1** |
| `PutRange` | - | 1 | - | - | **1** |
| `Register device` | - | 1 | - | - | **1** |
| `has_any Download group members` | - | 1 | - | - | **1** |
| `has_any Download groups` | - | 1 | - | - | **1** |
| `has_any Download user registration details` | - | 1 | - | - | **1** |
| `has_any Download users` | - | 1 | - | - | **1** |
| `Add registered owner to device` | - | 1 | - | - | **1** |
| `contains create` | - | 1 | - | - | **1** |
| `contains lockbox` | - | 1 | - | - | **1** |
| `contains update` | - | 1 | - | - | **1** |
| `Add app role assignment to service principal` | - | 1 | - | - | **1** |
| `Add delegated permission grant` | - | 1 | - | - | **1** |
| `Add service principal credentials` | - | 1 | - | - | **1** |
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
| `Add member to restricted management administrative unit` | - | 1 | - | - | **1** |
| `Remove member from group` | - | 1 | - | - | **1** |
| `Remove member from restricted management administrative unit` | - | 1 | - | - | **1** |
| `Update group` | - | 1 | - | - | **1** |
| `has_any Add service principal` | - | 1 | - | - | **1** |
| `has_any Certificates` | - | 1 | - | - | **1** |

### ResourceIdentity

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `00000007-0000-0000-c000-000000000000` | - | 4 | - | - | **4** |

### ResultType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `0` | - | 31 | - | - | **31** |
| `!= 0` | - | 6 | - | - | **6** |
| `50057` | - | 5 | - | - | **5** |
| `500121` | - | 3 | - | - | **3** |
| `50125` | - | 2 | - | - | **2** |
| `50140` | - | 2 | - | - | **2** |
| `50074` | - | 2 | - | - | **2** |
| `50053` | - | 2 | - | - | **2** |
| `50126` | - | 2 | - | - | **2** |
| `!= 50140` | - | 2 | - | - | **2** |
| `70043` | - | 1 | - | - | **1** |
| `70044` | - | 1 | - | - | **1** |
| `51004` | - | 1 | - | - | **1** |
| `50020` | - | 1 | - | - | **1** |

### RiskDetail

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= none` | - | 1 | - | - | **1** |

### RiskLevelAggregated

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `high` | - | 2 | - | - | **2** |
| `!= none` | - | 2 | - | - | **2** |

### RiskLevelDuringSignIn

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `high` | - | 3 | - | - | **3** |

### RiskState

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `atRisk` | - | 3 | - | - | **3** |

### TokenIssuerType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `AzureAD` | - | 1 | - | - | **1** |

### UserPrincipalName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!contains [` | - | 2 | - | - | **2** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

