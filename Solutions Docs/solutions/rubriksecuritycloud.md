# Rubrik Integration with Sentinel for Ransomware Protection

*Solution: RubrikSecurityCloud*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/rubrikLogo.svg" alt="RubrikSecurityCloud Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Rubrik |
| **Support Tier** | Partner |
| **Support Link** | [https://support.rubrik.com](https://support.rubrik.com) |
| **Categories** | Security - Others |
| **Version** | 3.5.6 |
| **Author** | Ben Meadowcroft - ben.meadowcroft@rubrik.com |
| **First Published** | 2022-07-19 |
| **Last Updated** | 2026-12-15 |
| **Solution Folder** | [RubrikSecurityCloud](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/RubrikSecurityCloud) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/rubrik_inc.rubrik_sentinel) · Rating: ★★★★★ 5.0/5 (1 ratings) · Popularity: 🟡 Low (10%) |

The [Rubrik Security Cloud](https://www.rubrik.com/) solution enables security operations teams to integrate insights from Rubrik’s Data Observability services into Microsoft Sentinel. 

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Azure Monitor HTTP Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/data-collector-api)

b. [Azure Functions](https://azure.microsoft.com/products/functions/#overview)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **2 data connector(s)**:

- [[DEPRECATED] Rubrik Security Cloud data connector](../connectors/rubriksecuritycloudazurefunctions.md) 🔶
- [Rubrik Security Cloud Security Events (Push)](../connectors/rubriksecurityeventspush.md) 🔶

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **5 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`Rubrik_Anomaly_Data_CL`](../tables/rubrik-anomaly-data-cl.md) 🔶 | [Rubrik Security Cloud Security Events (Push)](../connectors/rubriksecurityeventspush.md), [[DEPRECATED] Rubrik Security Cloud data connector](../connectors/rubriksecuritycloudazurefunctions.md) | Analytics |
| [`Rubrik_Events_Data_CL`](../tables/rubrik-events-data-cl.md) 🔶 | [Rubrik Security Cloud Security Events (Push)](../connectors/rubriksecurityeventspush.md), [[DEPRECATED] Rubrik Security Cloud data connector](../connectors/rubriksecuritycloudazurefunctions.md) | Analytics |
| [`Rubrik_Ransomware_Data_CL`](../tables/rubrik-ransomware-data-cl.md) 🔶 | [Rubrik Security Cloud Security Events (Push)](../connectors/rubriksecurityeventspush.md), [[DEPRECATED] Rubrik Security Cloud data connector](../connectors/rubriksecuritycloudazurefunctions.md) | - |
| [`Rubrik_ThreatHunt_Data_CL`](../tables/rubrik-threathunt-data-cl.md) 🔶 | [Rubrik Security Cloud Security Events (Push)](../connectors/rubriksecurityeventspush.md), [[DEPRECATED] Rubrik Security Cloud data connector](../connectors/rubriksecuritycloudazurefunctions.md) | - |
| [`Rubrik_Violation_Data_CL`](../tables/rubrik-violation-data-cl.md) 🔶 | [[DEPRECATED] Rubrik Security Cloud data connector](../connectors/rubriksecuritycloudazurefunctions.md) | Analytics |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **25 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 20 |
| Analytic Rules | 5 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Create Incident for Classification events for non DSPM license users](../content/rubriksecuritycloud-create-incident-for-classification-events-for-non-dspm-license-users-9563dc15-ea0a-438a-9d50-7ab243378241-56b33746.md) | Medium | Collection | [`Rubrik_Violation_Data_CL`](../tables/rubrik-violation-data-cl.md) |
| [Create Incident for Data Security Violation events for DSPM license users](../content/rubriksecuritycloud-create-incident-for-data-security-violation-events-for-dspm-license-users-5b70b78e-397c-474c-a556-f6c37fccbb18-9b5b2cab.md) | Medium | Exfiltration | [`Rubrik_Violation_Data_CL`](../tables/rubrik-violation-data-cl.md) |
| [Create Incident for Identity Security Violation and Identity Alerts events for IR violations](../content/rubriksecuritycloud-create-incident-for-identity-security-violation-and-identity-alerts-events-for-ir-vi-77e7519f-be7e-41fc-8f02-76bb0a7d5496-9309d2bd.md) | Medium | InitialAccess | [`Rubrik_Violation_Data_CL`](../tables/rubrik-violation-data-cl.md) |
| [Rubrik Critical Anomaly](../content/rubriksecuritycloud-rubrik-critical-anomaly-54c70d21-696f-4f03-9238-9d7118d079fe-12070b5e.md) | Medium | Persistence | [`Rubrik_Anomaly_Data_CL`](../tables/rubrik-anomaly-data-cl.md) |
| [Rubrik Threat Monitoring](../content/rubriksecuritycloud-rubrik-threat-monitoring-0083cbc4-776e-42ca-8694-6950fd605df9-8e319268.md) | Medium | Persistence | [`Rubrik_Events_Data_CL`](../tables/rubrik-events-data-cl.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Rubrik Advanced Threat Hunt](../content/rubriksecuritycloud-rubrik-advanced-threat-hunt-f99aa45a.md) | This playbook fetches the object mapped with incident and starts advance threat hunt. | - |
| [Rubrik Anomaly Analysis](../content/rubriksecuritycloud-rubrik-anomaly-analysis-bb96264b.md) | This playbook queries Rubrik Security Cloud to enrich the Anomaly event with additional information ... | - |
| [Rubrik Anomaly Generate Downloadable Link](../content/rubriksecuritycloud-rubrik-anomaly-generate-downloadable-link-81d9c2dd.md) | This playbook will generate downloadable links according to objectType (VMware, Fileset or VolumeGro... | - |
| [Rubrik Anomaly Incident Response](../content/rubriksecuritycloud-rubrik-anomaly-incident-response-1cd87630.md) | This playbook provides an end to end example of the collection of Ransomware Anomaly information fro... | - |
| [Rubrik DSPM Violation Remediation](../content/rubriksecuritycloud-rubrik-dspm-violation-remediation-dd445d4a.md) | Incident-triggered playbook that remediates Rubrik Security Cloud (RSC) DSPM violations. Branches on... | - |
| [Rubrik Data Object Discovery](../content/rubriksecuritycloud-rubrik-data-object-discovery-a4b676ba.md) | This playbook queries Rubrik Security Cloud to enrich the incoming event with additional information... | - |
| [Rubrik File Object Context Analysis](../content/rubriksecuritycloud-rubrik-file-object-context-analysis-30d5a377.md) | This playbook will retrieve policy hits from Rubrik Security Cloud for a given object, for a particu... | - |
| [Rubrik Fileset Ransomware Discovery](../content/rubriksecuritycloud-rubrik-fileset-ransomware-discovery-b9e9d03e.md) | This playbook queries Rubrik Security Cloud to enrich the incoming event with additional information... | - |
| [Rubrik IOC Scan](../content/rubriksecuritycloud-rubrik-ioc-scan-bb9c8030.md) | This playbook interacts with Rubrik Security Cloud to scan backups for specified IOCs. This playbook... | - |
| [Rubrik IR Violation](../content/rubriksecuritycloud-rubrik-ir-violation-35c16a06.md) | Incident-triggered playbook that reads a Rubrik IR (Identity) violation ID from the Microsoft Sentin... | - |
| [Rubrik Poll Async Result](../content/rubriksecuritycloud-rubrik-poll-async-result-e7e4eb05.md) | This playbook is used by other playbooks to poll for results from some of the asynchronous API calls... | - |
| [Rubrik Quarantine Files](../content/rubriksecuritycloud-rubrik-quarantine-files-2c378d2b.md) | This playbook is an HTTP Request-triggered child playbook that quarantines a batch of files reported... | - |
| [Rubrik Ransomware Discovery and File Recovery](../content/rubriksecuritycloud-rubrik-ransomware-discovery-and-file-recovery-ed889b97.md) | This playbook interacts with Rubrik Security Cloud to (1) optionally preserve evidence by creating a... | - |
| [Rubrik Ransomware Discovery and VM Recovery](../content/rubriksecuritycloud-rubrik-ransomware-discovery-and-vm-recovery-d3cd3154.md) | This playbook interacts with Rubrik Security Cloud to (1) optionally preserve evidence by creating a... | - |
| [Rubrik Retrieve User Intelligence Information](../content/rubriksecuritycloud-rubrik-retrieve-user-intelligence-information-063a46dd.md) | This playbook queries Rubrik Security Cloud to get risk detail and policy hits details for a usernam... | - |
| [Rubrik Turbo Threat Hunt](../content/rubriksecuritycloud-rubrik-turbo-threat-hunt-1e54eed3.md) | This playbook fetches the object mapped with incident and starts turbo threat hunt. | - |
| [Rubrik Update Anomaly Status](../content/rubriksecuritycloud-rubrik-update-anomaly-status-9538265e.md) | This playbook will resolve or report false positive to unresolved anomaly and update status as resol... | - |
| [Rubrik Update Anomaly Status Via Incident](../content/rubriksecuritycloud-rubrik-update-anomaly-status-via-incident-31d4f8cc.md) | This playbook queries Rubrik Security Cloud to enrich the Anomaly event with additional information ... | - |
| [Rubrik User Intelligence Analysis](../content/rubriksecuritycloud-rubrik-user-intelligence-analysis-4de09304.md) | This playbook queries Rubrik Security Cloud to get user sensitive data and update severity of incide... | - |
| [RubrikWorkloadAnalysis](../content/rubriksecuritycloud-rubrikworkloadanalysis-298e0346.md) | This playbook retrieves sensitive IP and Host data to enrich the incident details, and adjusts the i... | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.5.6       | 18-11-2026                     | Removed the unreleased RubrikSecurityCloud CCF (Protection Status) data connector. Marked the Azure Function based Rubrik Security Cloud data connector as deprecated, with guidance to migrate to the Rubrik Security Cloud Security Events (Push) CCF data connector. |
| 3.5.5       | 26-10-2026                     | Added support of DSPM & IR Violation events collection as part of Azure function app based dta connector, Added analytic rules and playbooks rleated DSPM & IR Violation and quarntine.
| 3.5.4       | 12-10-2026                     | Updated Events Data table schema for CCF Connector.
| 3.5.3       | 03-09-2026                     | Added RubrikCCFConnector to ingest Anomaly, Ransomware, ThreatHunt and other events data along with audit logs via webhook. |
| 3.5.2       | 16-07-2026                     | Added RubrikSecurityCloud CCF (Codeless Connector Framework) Data Connector for ingesting Rubrik Protection Status data into Microsoft Sentinel. Enables backup compliance monitoring, ransomware recovery assessment, and incident correlation with protection status for Azure VMs. Update python package version to resolve vulnerability |
| 3.5.1       | 05-11-2025                     | Updated API Host Name default value in playbooks and custom connector |
| 3.5.0       | 25-07-2025                     | Added RubrikTurboThreatHunt and RubrikAdvanceThreatHunt playbooks. RubrikThreatMonitoring and RubrikCriticalAnomaly Analytic Rules also added.
| 3.4.0       | 07-04-2025                     | Added RubrikUpdateAnomalyStatusViaIncident and RubrikUpdateAnomalyStatus playbook. Enhanced RubrikAnomalyAnalysis playbook. Added User-Agent in every API call of each playbook. Removed policy creation resources from data connector Arm template.
| 3.3.0       | 19-11-2024                     | Added one new Playbook(RubrikWorkloadAnalysis) and updated the RubrikWebhookEvents Data Connector to add a new Orchestrator for Rubrik Events.
| 3.2.1       | 11-11-2024                     | Fixed the issue of Custom Connector id parameter in RubrikRansomwareDiscoveryAndVmRecovery playbook. |
| 3.2.0       | 24-02-2024                     | Added 3 new Playbooks(RubrikFileObjectContextAnalysis, RubrikUserIntelligenceAnalysis, RubrikRetrieveUserIntelligenceInformation) for FileObject and User, fixed clusterLocation issue of Collect_IOC_Scan_Data adaptive card in RubrikRansomwareDiscoveryAndVmRecovery playbook and updated python packages to fix vulnerability CVE-2023-50782 of cryptography module. Enhanced Anomaly Analysis playbook and added RubrikAnomalyGenerateDownloadableLink playbook. |
| 3.1.0       | 20-10-2023                     | Updated the **DataConnector** code by implementing Durable Function App. |
| 3.0.0       | 14-07-2023                     | Updated the title in such a way that user can identify the adaptive card based on incident. |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

