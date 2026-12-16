# Google Cloud Platform Security Command Center

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/google_logo.svg" alt="Google Cloud Platform Security Command Center Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | Security - Cloud Security |
| **Version** | 3.2.5 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2023-09-11 |
| **Last Updated** | 2026-12-16 |
| **Solution Folder** | [Google Cloud Platform Security Command Center](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Cloud%20Platform%20Security%20Command%20Center) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-gcpscclogs-api) · Popularity: ⚪ Very Low (0%) |

The Google Cloud Platform (GCP) Security Command Center is a comprehensive security and risk management platform for Google Cloud, ingested from Sentinel's connector. It offers features such as asset inventory and discovery, vulnerability and threat detection, and risk mitigation and remediation to help you gain insight into your organization's security and data attack surface. This integration enables you to perform tasks related to findings and assets more effectively.

**Additional Information**

📖 **Setup Guide:** [Google Cloud Platform connectors](https://learn.microsoft.com/azure/sentinel/connect-google-cloud-platform) - Connect GCP logs to Microsoft Sentinel

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Google Security Command Center](../connectors/googlesccdefinition.md)

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`GoogleCloudSCC`](../tables/googlecloudscc.md) | [Google Security Command Center](../connectors/googlesccdefinition.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |

## Content Items

This solution includes **17 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 5 |
| Custom Detection | 5 |
| Hunting Queries | 5 |
| Workbooks | 1 |
| Defender Workbook | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [GCP Security Command Center - Detect DNSSEC disabled for DNS zones](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-dnssec-disabled-for-dns-a9c7a4be-b7e7-4045-8028-0d1ffaa049af-30e58eb2.md) | Medium | Collection, CommandAndControl, DefenseEvasion | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |
| [GCP Security Command Center - Detect Firewall rules allowing unrestricted high-risk ports](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-firewall-rules-allowing-f4f92ca4-6ebe-4f2a-90e5-b0d04b709651-ab46a4b7.md) | High | InitialAccess, LateralMovement, Discovery | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |
| [GCP Security Command Center - Detect Open/Unrestricted API Keys](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-open-unrestricted-api-k-d8e30113-373a-4f49-a0ad-1a5d8b95b729-e3f9ca23.md) | Medium | InitialAccess, CredentialAccess | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |
| [GCP Security Command Center - Detect Resources with Logging Disabled](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-resources-with-logging--d1fe8d30-4852-463a-b6ee-3b459788b75d-dd5c52f3.md) | Medium | DefenseEvasion | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |
| [GCP Security Command Center - Detect projects with API Keys present](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-projects-with-api-keys--395f3ced-3923-4b83-b05d-8d077fd48c1e-0dec98c0.md) | Medium | CredentialAccess | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [GCP Security Command Center - Detect DNSSEC disabled for DNS zones](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-dnssec-disabled-for-xdr-a9c7a4be-b7e7-4045-8028-0d1ffaa049af-396fdc99.md) | Detects Google Cloud DNS zones where DNSSEC is disabled using Security Command Center findings (DNSS... | [`GoogleCloudSCC`](../tables/googlecloudscc.md) *(read)* |
| [GCP Security Command Center - Detect Firewall rules allowing unrestricted high-risk ports](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-firewall-rules-allo-xdr-f4f92ca4-6ebe-4f2a-90e5-b0d04b709651-a50f2658.md) | This query detects GCP Firewall rules that allow unrestricted (0.0.0.0/0) ingress to high-risk ports... | [`GoogleCloudSCC`](../tables/googlecloudscc.md) *(read)* |
| [GCP Security Command Center - Detect Open/Unrestricted API Keys](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-open-unrestricted-a-xdr-d8e30113-373a-4f49-a0ad-1a5d8b95b729-ade9eb12.md) | Detects Google Cloud projects that have API keys with unrestricted API access using Security Command... | [`GoogleCloudSCC`](../tables/googlecloudscc.md) *(read)* |
| [GCP Security Command Center - Detect Resources with Logging Disabled](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-resources-with-logg-xdr-d1fe8d30-4852-463a-b6ee-3b459788b75d-44e30b06.md) | Detects Google Cloud resources where logging is disabled for services like (Cloud Storage buckets, F... | [`GoogleCloudSCC`](../tables/googlecloudscc.md) *(read)* |
| [GCP Security Command Center - Detect projects with API Keys present](../content/google-cloud-platform-security-command-center-gcp-security-command-center-detect-projects-with-api-k-xdr-395f3ced-3923-4b83-b05d-8d077fd48c1e-a256754b.md) | Detects Google Cloud projects that have API Keys present using Security Command Center API_KEY_EXIST... | [`GoogleCloudSCC`](../tables/googlecloudscc.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Identify Compute VMs with Secure Boot Disabled](../content/google-cloud-platform-security-command-center-identify-compute-vms-with-secure-boot-disabled-d87bb737-2f4e-4261-b863-23c8a8999693-ba77c545.md) | ResourceDevelopment, DefenseEvasion | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |
| [Identify GCP Instances with Full API Access](../content/google-cloud-platform-security-command-center-identify-gcp-instances-with-full-api-access-0cbdd537-b31b-41b7-a3f2-8a421ea89a43-1fe82858.md) | PrivilegeEscalation | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |
| [Identify GCP Service Account with Overly Permissive Roles](../content/google-cloud-platform-security-command-center-identify-gcp-service-account-with-overly-permissive-roles-f26cff6f-1a57-4462-a956-162639d14c3f-9e1c9851.md) | PrivilegeEscalation, Persistence | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |
| [Identify GCP User-Managed Service Account Keys](../content/google-cloud-platform-security-command-center-identify-gcp-user-managed-service-account-keys-47375801-ba85-4296-a548-7d748e3c7601-2fe8ed87.md) | CredentialAccess | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |
| [Identify Public GCP Storage Buckets](../content/google-cloud-platform-security-command-center-identify-public-gcp-storage-buckets-86b3c2e5-9f44-4f7a-9d2d-2f1a3b4c5d6e-443b5d30.md) | Exfiltration, Discovery | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [GCPSecurityCommandCenter](../content/google-cloud-platform-security-command-center-gcpsecuritycommandcenter-9721ba4c.md) | - | [`GoogleCloudSCC`](../tables/googlecloudscc.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Google Cloud Platform Security Command Center](../content/google-cloud-platform-security-command-center-google-cloud-platform-security-command-center-f6aa23b8-caad-539b-897c-2cc9789f03ed-5717ec97.md) | - | [`GoogleCloudSCC`](../tables/googlecloudscc.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                             |
|-------------|--------------------------------|------------------------------------------------|
| 3.2.5       | 03-12-2026                     | Added CCF **Data Connector** source files (`GoogleSCC_CCP`), migrated **Workbook** to Defender XDR (`XDR Workbooks/GCPSecurityCommandCenter.json`), and synchronized V3.1 hybrid package for version 3.2.5. |
| 3.2.4       | 01-12-2026                     | Updated **Data Connector** to CCF (`GoogleSCC_CCP`), restoring workspace resource ID and deployment-context parameter definitions from package 3.0.7 to fix undefined ARM references. Added **Workbook** for unified monitoring and visibility. |
| 3.2.3       | 19-11-2026                     | Updated Data Connector UI type from static to generic. |
| 3.2.2       | 22-10-2026                     | Added Defender XDR custom detections and V3.1 hybrid solution package. |
| 3.0.7       | 11-11-2025                     | Add New **Analytic Rules** and **Hunting Queries** |
| 3.0.6       | 12-11-2024                     | Modified datatype query for **Data Connector** |
| 3.0.5       | 16-05-2024                     | Modification in ** Data Connector **           |
| 3.0.4       | 28-02-2024                     | Initial solution release                       |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

