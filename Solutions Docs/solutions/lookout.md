# Lookout Mobile Threat Defense for Microsoft Sentinel

*Solution: Lookout*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Solutions/Lookout/Workbooks/Images/Logo/lookout.svg" alt="Lookout Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Lookout |
| **Support Tier** | Partner |
| **Support Link** | [https://www.lookout.com/support](https://www.lookout.com/support) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.0.7 |
| **Author** | Lookout |
| **First Published** | 2021-10-18 |
| **Last Updated** | 2026-12-11 |
| **Solution Folder** | [Lookout](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Lookout) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/lookoutinc.lookout_mtd_sentinel) · Rating: ★☆☆☆☆ 1.0/5 (2 ratings) · Popularity: ⚪ Very Low (0%) |

The [Lookout](https://lookout.com) solution provides the capability to ingest [Lookout events](https://www.lookout.com/products/mobile-endpoint-security) into Microsoft Sentinel through the Mobile Risk API. It can get events which helps to examine potential security risks and more. Refer to [API documentation](https://www.lookout.com/products/mobile-endpoint-security) for more information.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Azure Monitor HTTP Data Collector API](https://docs.microsoft.com/azure/azure-monitor/logs/data-collector-api)

b. [Microsoft Sentinel Codeless Connector Platform](https://aka.ms/Sentinel-CCP_Platform)

<p><span style='color:red; font-weight:bold;'>NOTE</span>: Microsoft recommends installation of "LookoutStreaming_Definition" (via Codeless Connector Framework). This connector is build on the Codeless Connector Framework (CCF), which uses the Log Ingestion API, which replaces ingestion via the <a href='https://aka.ms/Sentinel-Logs_migration' style='color:#1890F1;'>deprecated HTTP Data Collector API</a>. CCF-based data connectors also support <a href='https://aka.ms/Sentinel-DCR_Overview' style='color:#1890F1;'>Data Collection Rules</a> (DCRs) offering transformations and enrichment.</p>

<p><span style='color:red; font-weight:bold;'>Important</span>: While the updated connector(s) can coexist with their legacy versions, running them together will result in duplicated data ingestion. You can disable the older versions of these connectors to avoid duplication of data.</p>

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **2 data connector(s)**:

- [[DEPRECATED] Lookout](../connectors/lookoutapi.md) 🔶
- [Lookout Mobile Threat Detection Connector (via Codeless Connector Framework)](../connectors/lookoutstreaming-definition.md)

> 🔶 **CLv1:** This connector ingests into a table that uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.


## Tables Used

This solution uses **2 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) | [Lookout Mobile Threat Detection Connector (via Codeless Connector Framework)](../connectors/lookoutstreaming-definition.md) | Analytics, Hunting, Workbooks |
| [`Lookout_CL`](../tables/lookout-cl.md) 🔶 | [[DEPRECATED] Lookout](../connectors/lookoutapi.md) | Analytics |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **16 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 6 |
| Workbooks | 5 |
| Playbooks | 3 |
| Hunting Queries | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [Lookout - Critical Audit and Policy Changes (v2)](../content/lookout-lookout-critical-audit-and-policy-changes-v2-6b2d4e8a-5f7c-4b9e-8a1d-3c5e7a9b2f4d-c2a4c32f.md) | Medium | DefenseEvasion, Persistence, PrivilegeEscalation | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |
| [Lookout - Critical Smishing and Phishing Alerts (v2)](../content/lookout-lookout-critical-smishing-and-phishing-alerts-v2-7a3e5f9b-4c8d-4a2e-9f1b-6d8e2a4c7f9e-766d3a1e.md) | High | InitialAccess, CredentialAccess, Collection | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |
| [Lookout - Device Compliance and Security Status Changes (v2)](../content/lookout-lookout-device-compliance-and-security-status-changes-v2-9c5b6d8f-3a02-4e9b-af4c-2d7e9b1f5a8c-f6dcf4b4.md) | Medium | Discovery, DefenseEvasion, Persistence | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |
| [Lookout - High Severity Mobile Threats Detected (v2)](../content/lookout-lookout-high-severity-mobile-threats-detected-v2-8b4a5c7e-2f91-4d8a-9e3b-1c6f8a2d4e9f-6f91a43d.md) | High | Discovery, DefenseEvasion, Persistence, PrivilegeEscalation | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |
| [Lookout - Mobile Threat Defense connector not ingesting data (v2)](../content/lookout-lookout-mobile-threat-defense-connector-not-ingesting-data-v2-8384f1df-d854-45b3-adb4-0d4d3e62c3cc-d8c5b871.md) | Medium | DefenseEvasion | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |
| [Lookout - New Threat events found.](../content/lookout-lookout-new-threat-events-found.-7593cc60-e294-402d-9202-279fb3c7d55f-4c60e079.md) | High | Discovery | [`Lookout_CL`](../tables/lookout-cl.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [Lookout Advanced Threat Hunting - Multi-Vector Attacks](../content/lookout-lookout-advanced-threat-hunting-multi-vector-attacks-lookout-advanced-threat-hunting-4973d03a.md) | Discovery, Persistence, DefenseEvasion | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [LookoutEvents](../content/lookout-lookoutevents-591b9350.md) | - | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |
| [LookoutEventsV2](../content/lookout-lookouteventsv2-865167af.md) | - | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |
| [LookoutExecutiveDashboard](../content/lookout-lookoutexecutivedashboard-f8721bde.md) | - | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |
| [LookoutIOAInvestigationDashboard](../content/lookout-lookoutioainvestigationdashboard-3c024d7b.md) | - | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |
| [LookoutSecurityInvestigationDashboard](../content/lookout-lookoutsecurityinvestigationdashboard-1578bafc.md) | - | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Lookout-DeviceCompliance-Remediation](../content/lookout-lookout-devicecompliance-remediation-91e42a86.md) | When a device compliance or security posture degradation incident is created in Microsoft Sentinel b... | - |
| [Lookout-MobileThreat-NotifyAndEnrich](../content/lookout-lookout-mobilethreat-notifyandenrich-24480cec.md) | When a high or critical severity mobile threat incident is created in Microsoft Sentinel by Lookout,... | - |
| [Lookout-SmishingAlert-UserNotify](../content/lookout-lookout-smishingalert-usernotify-6368ad8f.md) | When a critical or high severity smishing or phishing incident is created in Microsoft Sentinel by L... | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [LookoutEvents](../parsers/lookoutevents.md) | - | [`LookoutMtdV2_CL`](../tables/lookoutmtdv2-cl.md) *(read)* |

## Additional Documentation

> 📄 *Source: [Lookout/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Lookout/README.md)*

## 🚀 Overview

The Lookout Mobile Risk API v2 solution provides comprehensive mobile threat detection, device compliance monitoring, and security intelligence for Microsoft Sentinel. This enhanced version leverages the full capabilities of Lookout's Mobile Risk API v2 to deliver advanced threat correlation, smishing detection, and sophisticated security analytics.

## ✨ What's New in v2

### 🆕 New Capabilities
- **Smishing Detection**: Advanced SMS phishing protection with impersonation analysis
- **Enhanced Device Intelligence**: 50+ v2 fields including MDM integration details
- **Audit Trail**: Complete administrative action tracking for compliance
- **Advanced Risk Scoring**: Multi-dimensional threat assessment
- **Campaign Detection**: Sophisticated coordinated attack identification

### 📊 Enhanced Components
- **4 Analytics Rules**: Comprehensive threat detection across all event types
- **6 Hunting Queries**: Advanced threat correlation scenarios
- **Enhanced Workbook**: Rich visualizations with v2 data insights
- **Validation Framework**: Complete testing and validation methodology

## 📁 Solution Structure

```
Solutions/Lookout/
├── 📋 README.md                           # This file
├── 🚀 DEPLOYMENT_GUIDE.md                 # Production deployment guide
├── 🧪 DEV_TESTING_GUIDE.md               # Development testing guide
├── 🔌 CODELESS_CONNECTOR_GUIDE.md         # 🆕 Codeless Connector Framework guide
├── 📊 UPGRADE_ANALYSIS.md                 # v1 to v2 upgrade analysis
├── 🗺️ V2_FIELD_MAPPING.md                # Complete v2 field mapping
├── 🏗️ ARCHITECTURE_DIAGRAM.md            # Solution architecture
├── 📝 TEST_DATA_SAMPLES.md               # Test data documentation
├── 📄 TEST_DATA_SAMPLES.json             # Sample v2 event data
├── 
├── 📊 Data/
│   └── Solution_Lookout.json             # Solution metadata
├── 
├── 🔌 Data Connectors/
│   ├── requirements.txt                  # Python dependencies
│   ├── LookoutAPISentinelConnector/      # Legacy function app connector
│   └── LookoutStreamingConnector_ccp/    # Enhanced CCP connector
│       ├── LookoutStreaming_DataConnectorDefinition.json
│       ├── LookoutStreaming_DCR.json     # Data Collection Rule
│       ├── LookoutStreaming_Table.json   # Table schema
│       └── LookoutStreaming_PollingConfig.json
├── 
├── 🔍 Parsers/
│   └── LookoutEvents.yaml                # Enhanced v2 parser
├── 
├── 🚨 Analytic Rules/
│   ├── LookoutThreatEvent.yaml           # Legacy threat detection
│   ├── LookoutThreatEventV2.yaml         # Enhanced threat detection
│   ├── LookoutDeviceComplianceV2.yaml    # Device compliance monitoring
│   ├── LookoutSmishingAlertV2.yaml       # 🆕 Smishing detection
│   └── LookoutAuditEventV2.yaml          # 🆕 Audit event monitoring
├── 
├── 🎯 Hunting Queries/
│   └── LookoutAdvancedThreatHunting.yaml # 🆕 6 advanced hunting scenarios
├── 
├── 📊 Workbooks/
│   ├── LookoutEvents.json                # Legacy workbook

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                 |
|-------------|--------------------------------|--------------------------------------------------------------------|
| 3.0.7       | 02-12-2026                     | Mapped analytic rules, hunting query and workbooks to the CCF connector (`LookoutStreaming_Definition`) and fixed connector metadata. Rewrote the V2 analytic rules against the MRA v2 API and added a connector health rule, corrected parser, DCR and workbook field paths, added `LookoutMtdV2_CL` column descriptions, and consolidated packaging; reconnect the connector after updating to apply the new DCR. |
| 3.0.6       | 25-06-2026                     | **Cursor timeout fix**: Changed CCF `pagingType` from `PersistentToken` to `NextPageToken`. The persistent `oid` cursor expired server-side after ~24 hours causing the connector to silently stop ingesting. `NextPageToken` scopes the `last_oid` cursor to within-cycle pagination only; between cycles the CCF uses `start_time` time-window advancement, eliminating cross-cycle cursor staleness. **DCR field path fixes**: corrected `threat.id` → `threat.guid`, `threat.action` → `threat.details.response`, `device.email_address` → `device.info.email`, `smishing_alert.id` → `smishing_alert.guid` in DCR `transformKql`, `LookoutEvents` parser, and `LookoutEvents.json` workbook. Removed `logResponseContent: true` from PollingConfig. |
| 3.0.5       | 01-06-2026                     | **Streaming CCF data-loss fix**: Lookout Mobile Risk API v2 returns the unique event identifier in the top-level `oid` field, not `id`. The DCR `streamDeclarations` did not declare `oid`, so the identifier was silently dropped on ingest, leaving `LookoutMtdV2_CL.id` empty for every record and breaking `EventId`-based correlation in analytic rules, hunting queries, and workbooks. Added `oid` to the DCR `streamDeclarations` and to the `LookoutMtdV2_CL` custom table schema, updated the DCR `transformKql` to populate `id = coalesce(tostring(id), tostring(oid))`, and updated the `LookoutEvents` parser `EventId` projection to the same `coalesce` so existing detections continue to work unchanged. **Branding fix**: `Workbooks/WorkbooksMetadata.json` — `Azure Sentinel Solution` → `Microsoft Sentinel Solution` for `LookoutEventsV2`. **Analytic rules / workbooks**: updated to use `LookoutAPI` connector with `LookoutEvents` data type. Streaming connector upgraded to `RestApiPoller`. Threat detection rule (`LookoutThreatEventV2`) now filters to `ThreatStatus in ("OPEN", "ACTIVE")` and `ThreatAction == "DETECTED"` to suppress alerts on already-remediated incidents. **Packaging**: regenerated with the supported V3 tool; package version aligned across all components. |
| 3.0.4       | 24-04-2026                     | Fixed `APIKey` bracket escaping in `mainTemplate.json`: changed `[[parameters('applicationKey')]]` to `[[parameters('applicationKey')]` to prevent ARM expression evaluation error (`expected token 'EndOfData' and actual 'RightSquareBracket'`) when Sentinel instantiates the ResourcesDataConnector template. |
| 3.0.3       | 23-04-2026                     | Version bump for certification resubmission. Fixed `workspace-location` parameter `defaultValue` to use `[resourceGroup().location]` ARM expression. |
| 3.0.2       | 11-03-2026                     | Updated `lastPublishDate` across solution metadata and package to 2026-03-11. Cleaned up stale v4.0.0 branches. Resubmission for certification after resolving link discrepancy flagged in Best Practice Test 300.4.1.1. Fixed product branding: updated "Azure Sentinel" to "Microsoft Sentinel" in workbook descriptions. Fixed DCR transform query error: undefined symbol `detections` corrected to `smishing_alert.detections`. Aligned data connector version from `1.0.0` to `3.0.2` for consistent version tracking across all solution components. Updated all template version references from `3.0.1` to `3.0.2` in package. Added **Parsers** and **Notebooks** steps to the install wizard (`createUiDefinition.json`) for improved discoverability during solution deployment. |
| 3.0.1       | 18-12-2025                     | **Parser** v3.1.0 with support for Streaming/Polling/REST API field structures. Enhanced workbooks and dashboards. **Analytic Rules** updated with MITRE ATT&CK mobile tactics. Added **Jupyter Notebooks** for threat hunting: Mobile Malware, Smishing, Device Compliance, and Audit/Insider Threat analysis. |
| 3.0.0       | 07-11-2025                     | New **CCF Connector** added to Solution - *Lookout Mobile Threat Detection Connector*.    |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

