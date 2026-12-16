# Sentinel Solution for SAP® BTP

*Solution: SAP BTP*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/SAPBTP.svg" alt="SAP BTP Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Application,Cloud Provider |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2023-04-04 |
| **Last Updated** | 2026-11-05 |
| **Solution Folder** | [SAP BTP](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SAP%20BTP) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/sentinel4sap.sap_btp_sentinel_solution) · Popularity: ⚪ Very Low (0%) |

SAP Business Technology Platform (BTP) is SAP's platform-as-a-service for building, extending, and integrating SAP and third-party applications. It brings together services such as Cloud Integration (CPI), Cloud Identity Services, Business Application Studio, and Build Work Zone that organizations rely on to run business-critical processes.

The SAP BTP Solution for Microsoft Sentinel ingests audit and activity events from SAP BTP Audit Log Service and custom application vulnerability findings from SAP Application Vulnerability Report Service using codeless data connectors. It ships detections and a workbook to help security teams monitor BTP for identity abuse, integration threats, developer-workspace risks, vulnerable applications, and audit coverage gaps.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **2 data connector(s)**:

- [Application Vulnerability Report for SAP BTP](../connectors/sapbtpavl.md)
- [SAP BTP](../connectors/sapbtpauditevents.md)

## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SAPBTPAVL_CL`](../tables/sapbtpavl-cl.md) | [Application Vulnerability Report for SAP BTP](../connectors/sapbtpavl.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |
| [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) | [SAP BTP](../connectors/sapbtpauditevents.md) | Analytics, Custom Detection, Defender Workbook, Workbooks |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | - | Defender Workbook, Workbooks |

## Content Items

This solution includes **36 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 17 |
| Custom Detection | 17 |
| Workbooks | 1 |
| Defender Workbook | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [SAP BTP - Audit log service unavailable](../content/sap-btp-sap-btp-audit-log-service-unavailable-8a3b5c7d-9e1f-4a2b-8c6d-3e5f7a9b1c2d-59dbfe2c.md) | High | DefenseEvasion | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Build Work Zone unauthorized access and role tampering](../content/sap-btp-sap-btp-build-work-zone-unauthorized-access-and-role-tampering-8e5f3a2c-9d1b-4c6e-a7f8-3b2d1e0c9a5f-6a78fea6.md) | High | InitialAccess, Persistence, DefenseEvasion, Impact | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Cloud Identity Service application configuration monitor](../content/sap-btp-sap-btp-cloud-identity-service-application-configuration-monitor-3f8a2c5e-7b9d-4e1a-8f6c-2d4b9a1e3c7f-40dbddc8.md) | Medium | CredentialAccess, PrivilegeEscalation | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Cloud Integration JDBC data source changes](../content/sap-btp-sap-btp-cloud-integration-jdbc-data-source-changes-b2c3d4e5-6f7a-8b9c-0d1e-2f3a4b5c6d7e-19fed39d.md) | High | CredentialAccess, LateralMovement | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Cloud Integration access policy tampering](../content/sap-btp-sap-btp-cloud-integration-access-policy-tampering-9e6f4b2c-0d3e-5a8f-c9b7-2f5d8a1e4c6b-b2a65d94.md) | High | DefenseEvasion, PrivilegeEscalation | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Cloud Integration artifact deployment](../content/sap-btp-sap-btp-cloud-integration-artifact-deployment-a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d-f66f50e2.md) | High | Execution, Persistence | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Cloud Integration package import or transport](../content/sap-btp-sap-btp-cloud-integration-package-import-or-transport-c3d4e5f6-7a8b-9c0d-1e2f-3a4b5c6d7e8f-6a94c9be.md) | Medium | InitialAccess, Persistence | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Cloud Integration tampering with security material](../content/sap-btp-sap-btp-cloud-integration-tampering-with-security-material-8d5f3a1b-9c2e-4f7d-b8a6-1e4c7f9d2b5a-5a633e0d.md) | Medium | CredentialAccess, DefenseEvasion | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Failed access attempts across multiple BAS subaccounts](../content/sap-btp-sap-btp-failed-access-attempts-across-multiple-bas-subaccounts-74b243a6-3046-48aa-8b03-e43b3c529cc1-c240bea2.md) | Medium | Reconnaissance, Discovery | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Malware detected in BAS dev space](../content/sap-btp-sap-btp-malware-detected-in-bas-dev-space-31997e9a-7447-47f3-8208-4f5d7efe497c-0069aa3f.md) | Medium | ResourceDevelopment, Execution, Persistence | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Mass user deletion in Cloud Identity Service](../content/sap-btp-sap-btp-mass-user-deletion-in-cloud-identity-service-a3b8e7c4-5f2d-4a1e-9c6b-8d7f3e2a1b0c-0fccee33.md) | Medium | Impact | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Mass user deletion in a sub account](../content/sap-btp-sap-btp-mass-user-deletion-in-a-sub-account-6f1e58bd-cd95-4dfb-8883-94207f30929a-f868505a.md) | Medium | Impact | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Trust and authorization Identity Provider monitor](../content/sap-btp-sap-btp-trust-and-authorization-identity-provider-monitor-62357c23-ecdc-4edc-9349-8338063af1ef-9cbceca7.md) | Medium | CredentialAccess, PrivilegeEscalation | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Unaudited custom app with login-only activity](../content/sap-btp-sap-btp-unaudited-custom-app-with-login-only-activity-5e8f2a1b-7c3d-4b9e-a6f0-1d2e3c4b5a6f-c689ff8c.md) | Medium | DefenseEvasion | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - Use of custom app with high or critical vulnerability](../content/sap-btp-sap-btp-use-of-custom-app-with-high-or-critical-vulnerability-8a4c9e2f-6b1d-4e7a-9c3f-2d5b8f1a6e4c-1f4a73ac.md) | Medium | InitialAccess | [`SAPBTPAVL_CL`](../tables/sapbtpavl-cl.md)<br>[`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - User added to Cloud Identity Service privileged Administrators list](../content/sap-btp-sap-btp-user-added-to-cloud-identity-service-privileged-administrators-list-7d4e9f2a-8b1c-4a5d-9e3f-6c2b1a0d8e7f-c3f4a14a.md) | High | LateralMovement, PrivilegeEscalation | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |
| [SAP BTP - User added to sensitive privileged role collection](../content/sap-btp-sap-btp-user-added-to-sensitive-privileged-role-collection-5acbe4cb-a379-4acc-9ad3-28dc48ad33d3-137fda25.md) | Low | LateralMovement, PrivilegeEscalation | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SAP BTP - Audit log service unavailable](../content/sap-btp-sap-btp-audit-log-service-unavailable-xdr-8a3b5c7d-9e1f-4a2b-8c6d-3e5f7a9b1c2d-b0cd8c7d.md) | Identifies SAP BTP subaccounts that have not reported audit logs for an unusual period. This could i... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Build Work Zone unauthorized access and role tampering](../content/sap-btp-sap-btp-build-work-zone-unauthorized-access-and-role-tampering-xdr-8e5f3a2c-9d1b-4c6e-a7f8-3b2d1e0c9a5f-0a0969f3.md) | Identifies unauthorized OData access attempts and mass role/user deletions in SAP Build Work Zone St... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Cloud Identity Service application configuration monitor](../content/sap-btp-sap-btp-cloud-identity-service-application-configuration-monitor-xdr-3f8a2c5e-7b9d-4e1a-8f6c-2d4b9a1e3c7f-f00bab02.md) | Identifies CRUD operations on Application (SSO Domain/Service Provider) configurations within SAP Cl... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Cloud Integration JDBC data source changes](../content/sap-btp-sap-btp-cloud-integration-jdbc-data-source-changes-xdr-b2c3d4e5-6f7a-8b9c-0d1e-2f3a4b5c6d7e-10ea9bea.md) | Identifies deployment and undeployment of JDBC data source configurations in SAP Cloud Integration. ... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Cloud Integration access policy tampering](../content/sap-btp-sap-btp-cloud-integration-access-policy-tampering-xdr-9e6f4b2c-0d3e-5a8f-c9b7-2f5d8a1e4c6b-4958ba8b.md) | Identifies changes to access policies in SAP Cloud Integration. Access policies control authorizatio... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Cloud Integration artifact deployment](../content/sap-btp-sap-btp-cloud-integration-artifact-deployment-xdr-a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d-fccf5e48.md) | Identifies deployment and undeployment of integration artifacts in SAP Cloud Integration. Integratio... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Cloud Integration package import or transport](../content/sap-btp-sap-btp-cloud-integration-package-import-or-transport-xdr-c3d4e5f6-7a8b-9c0d-1e2f-3a4b5c6d7e8f-b7913f14.md) | Identifies import and transport operations for integration packages and artifacts in SAP Cloud Integ... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Cloud Integration tampering with security material](../content/sap-btp-sap-btp-cloud-integration-tampering-with-security-material-xdr-8d5f3a1b-9c2e-4f7d-b8a6-1e4c7f9d2b5a-36d1371d.md) | Identifies operations on security material (credentials, certificates, and keys) within SAP Cloud In... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Failed access attempts across multiple BAS subaccounts](../content/sap-btp-sap-btp-failed-access-attempts-across-multiple-bas-subaccounts-xdr-74b243a6-3046-48aa-8b03-e43b3c529cc1-c2d384af.md) | Identifies failed Business Application Studio access attempts over a predefined number of subaccount... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Malware detected in BAS dev space](../content/sap-btp-sap-btp-malware-detected-in-bas-dev-space-xdr-31997e9a-7447-47f3-8208-4f5d7efe497c-a8e51b36.md) | Identifies instances of malware detected using SAP internal malware agent within Business Applicatio... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Mass user deletion in Cloud Identity Service](../content/sap-btp-sap-btp-mass-user-deletion-in-cloud-identity-service-xdr-a3b8e7c4-5f2d-4a1e-9c6b-8d7f3e2a1b0c-312aa59e.md) | Identifies mass user deletion activity in SAP Cloud Identity Service where the amount of deleted use... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Mass user deletion in a sub account](../content/sap-btp-sap-btp-mass-user-deletion-in-a-sub-account-xdr-6f1e58bd-cd95-4dfb-8883-94207f30929a-f043d70b.md) | Identifies user account deletion activity where the amount of deleted users exceeds a predefined thr... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Trust and authorization Identity Provider monitor](../content/sap-btp-sap-btp-trust-and-authorization-identity-provider-monitor-xdr-62357c23-ecdc-4edc-9349-8338063af1ef-f5512552.md) | Identifies CRUD operations on Identity Provider settings within a sub account. | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Unaudited custom app with login-only activity](../content/sap-btp-sap-btp-unaudited-custom-app-with-login-only-activity-xdr-5e8f2a1b-7c3d-4b9e-a6f0-1d2e3c4b5a6f-9f3989cd.md) | Identifies SAP BTP custom applications (CloudFoundry, SAP CAP, etc.) that only produce XSUAA authent... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - Use of custom app with high or critical vulnerability](../content/sap-btp-sap-btp-use-of-custom-app-with-high-or-critical-vulnerability-xdr-8a4c9e2f-6b1d-4e7a-9c3f-2d5b8f1a6e4c-816aed00.md) | Identifies use of SAP BTP custom applications that have an open high or critical vulnerability findi... | [`SAPBTPAVL_CL`](../tables/sapbtpavl-cl.md) *(read)*<br>[`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - User added to Cloud Identity Service privileged Administrators list](../content/sap-btp-sap-btp-user-added-to-cloud-identity-service-privileged-administrators-list-xdr-7d4e9f2a-8b1c-4a5d-9e3f-6c2b1a0d8e7f-d59a8c65.md) | Identifies when a user is granted privileged administrator permissions in SAP Cloud Identity Service... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |
| [SAP BTP - User added to sensitive privileged role collection](../content/sap-btp-sap-btp-user-added-to-sensitive-privileged-role-collection-xdr-5acbe4cb-a379-4acc-9ad3-28dc48ad33d3-25742639.md) | Identifies identity management actions whereby a user is added to a set of monitored privileged role... | [`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)* |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SAPBTPActivity](../content/sap-btp-sapbtpactivity-8f5b3a2b.md) | - | [`SAPBTPAVL_CL`](../tables/sapbtpavl-cl.md)<br>[`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [SAP BTP Activity](../content/sap-btp-sap-btp-activity-6e116eaa-1c1a-5502-abcb-c2373057e781-5ad4570a.md) | - | [`SAPBTPAVL_CL`](../tables/sapbtpavl-cl.md) *(read)*<br>[`SAPBTPAuditLog_CL`](../tables/sapbtpauditlog-cl.md) *(read)*<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                  |
|-------------|--------------------------------|---------------------------------------------------------------------|
| 3.2.2       | 03-11-2026                     | Added Microsoft Defender XDR Custom Detections and Defender XDR Workbook (`SAPBTPActivity.json`), and repackaged the solution using V3.1 tooling. |
| 3.2.1       | 21-10-2026                     | Improved the AVL vulnerability rule to alert on name-matched interactive XSUAA logins to apps with high or critical findings; same-space audit activity is separate context only. Lowered severity to Medium, aggregated findings per app, extended the lookback to 14 days for weekly scans, added account and vulnerability context, and used ingestion time to break equal finding timestamps where available. |
| 3.2.0       | 28-09-2026                     | Added SAP BTP AVL connector for SAP Application Vulnerability Report Service findings (`SAPBTPAVL_CL`). Added an analytic rule for critical vulnerability findings in custom apps, with incident grouping per app and subaccount. Added an "Application Vulnerabilities" workbook tab and a vulnerability posture KPI on the Overview tab. |
| 3.1.1       | 22-07-2026                     |New analytic rule: detect unaudited custom apps with login-only activity. Renamed analytic rules with `SAP BTP` prefix for improved discoverability.|
| 3.1.0       | 08-06-2026                     |Reworked BTP Cloud Integration artifact deployment rule to use audit.configuration events with richer artifact, actor, and tenant context|
| 3.0.12      | 29-12-2025                     |Updated grid view UI with new subaccount onboarding properties|
| 3.0.11      | 29-12-2025                     |Added queryWindowDelayInMin for SAP log delays and included the SAP CIS analytic rules.|
| 3.0.10      | 03-10-2025                     |Resolves data connector duplicate handle pagination errors|
| 3.0.9       | 02-09-2025                     |Connector UI fix|
| 3.0.8       | 03-12-2024                     |Removal of Function App data connector|
| 3.0.7       | 24-07-2024                     |Updated BAS malware rule after changes in source message format|
| 3.0.6       | 23-07-2024                     |Resolves ContentTemplateNotFound error for CCP|
| 3.0.5       | 15-07-2024                     |Remove data source mappings for deprecated function app connector|
| 3.0.4       | 11-07-2024                     |Move codeless connector to GA and deprecated function app connector|
| 3.0.3       | 21-06-2024                     |Fixes issue with data connector TokenEndpoint query parameter|
| 3.0.2       | 21-03-2024                     |Fix data connector version mismatch|
| 3.0.1       | 19-03-2024                     |Add data connector based on CCP with support for multiple subaccounts|

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

