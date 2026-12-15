# Microsoft Sentinel Documentation Statistics

This page provides comprehensive statistics across all Microsoft Sentinel solutions, connectors, tables, content items, and parsers.

**Browse:** [🏠](README.md) · [Solutions](solutions-index.md) · [Connectors](connectors-index.md) · [Methods](methods-index.md) · [Tables](tables-index.md) · [Content](content/content-index.md) · [Parsers](parsers/parsers-index.md) · [ASIM Parsers](asim/asim-index.md) · [ASIM Products](asim/asim-products-index.md) · [Logic Apps](logic-apps/logic-apps-index.md) · **📊**

---

## Table of Contents

- [Terminology](#terminology)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Tables](#tables)
- [Content](#content)
- [Parsers](#parsers)
- [ASIM Parsers](#asim-parsers)
- [ASIM Products](#asim-products)
- [Pre-requisites](#pre-requisites)

## Terminology

| Term | Description |
|:-----|:------------|
| **Published** | Available in Microsoft Sentinel Content Hub for installation |
| **Unpublished** ⚠️ | Present on GitHub but not available in Content Hub |
| **Active** | Published and not deprecated |
| **Deprecated** 🚫 | Marked as no longer maintained or replaced by newer solution |
| **Discovered** 🔍 | Found in solution folders but not listed in Solution JSON definitions |
| **In Solutions** | Listed in the Solution JSON definition file |
| **📦 Solution** | Content that is part of a published Content Hub package |
| **📄 Standalone** | GitHub content with metadata but not part of a Solution |
| **🔗 GitHub Only** | GitHub content without formal metadata |
| **Standalone Reference Tables** | Tables in Azure Monitor reference not used by any Sentinel solution |
| **Support Tier** | Support level: Microsoft, Partner, or Community |

## Solutions

### Availability

| Metric | Total | Published | Unpublished ⚠️ |
|:-------|------:|----------:|------------:|
| Solutions | **604** | 516 | 88 |
| With Connectors | **419** | 353 | 66 |
| With Content | **486** | 422 | 64 |

### Support Ownership

| Support Tier | Total | Published | Unpublished ⚠️ |
|:-------------|------:|----------:|------------:|
| Microsoft | **253** | 242 | 11 |
| Partner | **323** | 260 | 63 |
| Community | **18** | 11 | 7 |
| Unknown | **10** | 3 | 7 |
| **Total** | **604** | **516** | **88** |

### Other Metrics

| Metric | Count |
|:-------|------:|
| Unique Connectors | 608 |
| Tables Used | 1320 |

## Connectors

> **Note:** The connector count Microsoft reports publicly is the number of **active connectors published in solutions**, plus 41 connectors (at the time of writing) that are not managed through this GitHub repository — including Logic App connectors and Sentinel data lake-only connectors.

### Availability

| Metric | Total | Active | Deprecated 🚫 | Unpublished ⚠️ |
|:-------|------:|-------:|-----------:|------------:|
| In Solutions | **608** | 494 | 51 | 63 |
| Discovered 🔍 | **143** | 0 | 113 | 30 |
| **Total** | **751** | **494** | **164** | **93** |

### Support Ownership

| Support Tier | Total | Active | Deprecated 🚫 | Unpublished ⚠️ |
|:-------------|------:|-------:|-----------:|------------:|
| Microsoft | **279** | 170 | 97 | 12 |
| Partner | **439** | 309 | 59 | 71 |
| Community | **29** | 13 | 8 | 8 |
| Unknown | **4** | 2 | 0 | 2 |
| **Total** | **751** | **494** | **164** | **93** |

### Collection Methods

| Collection Method | Total | Active | Deprecated 🚫 | Unpublished ⚠️ |
|:-----------------|------:|-------:|-----------:|------------:|
| [CCF](methods/ccf.md) | **274** | 233 | 5 | 36 |
| [AMA](methods/ama.md) | **169** | 37 | 122 | 10 |
| [Azure Function](methods/azure-function.md) | **131** | 75 | 34 | 22 |
| [CCF Push](methods/ccf-push.md) | **62** | 56 | 0 | 6 |
| [REST Pull API](methods/rest-pull-api.md) | **48** | 32 | 1 | 15 |
| [Azure Diagnostics](methods/azure-diagnostics.md) | **18** | 17 | 0 | 1 |
| [Native](methods/native.md) | **17** | 15 | 1 | 1 |
| [Azure Function (TI Upload API)](methods/azure-function-ti-upload-api.md) | **15** | 12 | 1 | 2 |
| [Unknown](methods/unknown.md) | **12** | 12 | 0 | 0 |
| [Unknown (Custom Log)](methods/unknown-custom-log.md) | **2** | 2 | 0 | 0 |
| [Defender](methods/defender.md) | **1** | 1 | 0 | 0 |
| [Azure Function (TI Upload API)\|Unknown](methods/azure-function-ti-upload-api-unknown.md) | **1** | 1 | 0 | 0 |
| [MMA](methods/mma.md) | **1** | 1 | 0 | 0 |
| **Total** | **751** | **494** | **164** | **93** |

### Collection Methods by Support Tier

Each cell shows: Active / Deprecated / Unpublished / **Total**

| Collection Method | Microsoft | Partner | Community | Unknown |
|:-----------------|:---------:|:---------:|:---------:|:---------:|
| [CCF](methods/ccf.md) | 87 / 1 / 5 / **93** | 146 / 4 / 25 / **175** | 0 / 0 / 6 / **6** | - |
| [AMA](methods/ama.md) | 16 / 73 / 2 / **91** | 17 / 41 / 6 / **64** | 4 / 8 / 0 / **12** | 0 / 0 / 2 / **2** |
| [Azure Function](methods/azure-function.md) | 14 / 22 / 2 / **38** | 60 / 12 / 19 / **91** | 1 / 0 / 1 / **2** | - |
| [CCF Push](methods/ccf-push.md) | 3 / 0 / 0 / **3** | 50 / 0 / 6 / **56** | 3 / 0 / 0 / **3** | - |
| [REST Pull API](methods/rest-pull-api.md) | 3 / 0 / 2 / **5** | 23 / 1 / 13 / **37** | 4 / 0 / 0 / **4** | 2 / 0 / 0 / **2** |
| [Azure Diagnostics](methods/azure-diagnostics.md) | 17 / 0 / 0 / **17** | - | 0 / 0 / 1 / **1** | - |
| [Native](methods/native.md) | 15 / 1 / 1 / **17** | - | - | - |
| [Azure Function (TI Upload API)](methods/azure-function-ti-upload-api.md) | 1 / 0 / 0 / **1** | 10 / 1 / 2 / **13** | 1 / 0 / 0 / **1** | - |
| [Unknown](methods/unknown.md) | 12 / 0 / 0 / **12** | - | - | - |
| [Unknown (Custom Log)](methods/unknown-custom-log.md) | - | 2 / 0 / 0 / **2** | - | - |
| [Defender](methods/defender.md) | 1 / 0 / 0 / **1** | - | - | - |
| [Azure Function (TI Upload API)\|Unknown](methods/azure-function-ti-upload-api-unknown.md) | - | 1 / 0 / 0 / **1** | - | - |
| [MMA](methods/mma.md) | 1 / 0 / 0 / **1** | - | - | - |
| **Total** | 170 / 97 / 12 / **279** | 309 / 59 / 71 / **439** | 13 / 8 / 8 / **29** | 2 / 0 / 2 / **4** |

### CCF Capabilities

| Metric | Count |
|:-------|------:|
| CCF Connectors (polling) | 274 |
| CCF Push Connectors | 62 |
| CCF Legacy Connectors | 0 |
| **Total CCF** | **336** |
| With config file | 308 |
| With capabilities detected | 321 |

**Connector Kind** (non-default kinds; REST Pull API polling is the default):

| Kind | Count |
|:-----|------:|
| REST Pull API Polling *(default)* | 209 |
| Push | 62 |
| GCP | 16 |
| AmazonWebServicesS3 | 14 |
| StorageAccountBlobContainer | 5 |
| PurviewAudit | 5 |
| CiscoDuo | 3 |
| AliCloudSlsV1 | 2 |
| EdgeGrid | 1 |
| None | 1 |
| OCI | 1 |
| Oracle | 1 |
| WebSocket | 1 |

**Authentication Methods:**

| Auth Type | Count |
|:----------|------:|
| APIKey | 120 |
| OAuth2 | 45 |
| JwtToken | 28 |
| Basic | 20 |
| ServicePrincipal | 5 |
| *(none detected)* | 103 |

**Request Features:**

| Feature | Count |
|:--------|------:|
| Paging | 176 |
| POST | 37 |
| Nested | 22 |
| MvExpand | 2 |

### Ingestion API

API-based connectors use one of two APIs to send data to the workspace:

| Ingestion API | Total | Active | Deprecated 🚫 | Unpublished ⚠️ |
|:-------------|------:|-------:|-----------:|------------:|
| [Log Ingestion API](methods/log-ingestion-api.md) | **123** | 110 | 1 | 12 |
| [HTTP Data Collector API](methods/http-data-collector-api.md) | **116** | 54 | 34 | 28 |
| [Undetermined](methods/undetermined.md) | **3** | 1 | 0 | 2 |
| **Total** | **267** | **185** | **36** | **46** |

**By Collection Method:**

| Collection Method | [Log Ingestion API](methods/log-ingestion-api.md) | [HTTP Data Collector API](methods/http-data-collector-api.md) | [Undetermined](methods/undetermined.md) | **Total** |
|:-----------------|------:|------:|------:|------:|
| [Azure Function](methods/azure-function.md) | 49 | 69 | 3 | **121** |
| [CCF Push](methods/ccf-push.md) | 62 | - | - | **62** |
| [REST Pull API](methods/rest-pull-api.md) | 1 | 47 | - | **48** |
| [Azure Function (TI Upload API)](methods/azure-function-ti-upload-api.md) | - | - | - | **0** |
| [CCF](methods/ccf.md) | 11 | - | - | **11** |
| [Azure Function (TI Upload API)\|Unknown](methods/azure-function-ti-upload-api-unknown.md) | - | - | - | **0** |
| **Total** | **123** | **116** | **3** | **242** |

### Custom Log V1 (CLv1) 🔶

Connectors that use at least one Custom Log V1 table (identified by type-suffixed columns or `_CL` suffix with compatible collection method).

| Metric | Count |
|:-------|------:|
| CLv1 Connectors | **148** |
| Active | 80 |
| Deprecated 🚫 | 36 |
| Unpublished ⚠️ | 32 |

**By Collection Method:**

| Collection Method | CLv1 Connectors |
|:-----------------|----------------:|
| [Azure Function](methods/azure-function.md) | 64 |
| [REST Pull API](methods/rest-pull-api.md) | 36 |
| [CCF](methods/ccf.md) | 17 |
| [Azure Diagnostics](methods/azure-diagnostics.md) | 14 |
| [CCF Push](methods/ccf-push.md) | 9 |
| [AMA](methods/ama.md) | 7 |
| [Azure Function (TI Upload API)](methods/azure-function-ti-upload-api.md) | 1 |
| **Total** | **148** |

**By Ingestion API:**

| Ingestion API | CLv1 Connectors |
|:-------------|----------------:|
| [Log Ingestion API](methods/log-ingestion-api.md) | 12 |
| [HTTP Data Collector API](methods/http-data-collector-api.md) | 96 |
| *(no API)* | 37 |
| **Total** | **148** |

## Tables

### Overview

**2571 tables** documented across all discovery sources. **2387 tables** have schema information.

### Discovery Sources

Each table is assigned a single discovery source ("Discovered Via") by priority: Connector > Content > Docs > Schema. Within doc sources, priority is: Azure Monitor > Defender XDR > Sentinel Tables > Feature Support > Ingestion API. The "Total" column shows how many tables have each source regardless of priority, since a table can appear in multiple sources.

| Discovery Source | Discovered Via | Total |
|:-----------------|---------------:|------:|
| Connector | 1320 | 1320 |
| Content | 289 | 1015 |
| [Azure Monitor Tables Reference](https://learn.microsoft.com/azure/azure-monitor/reference/tables/tables-resourcetype) | 731 | 944 |
| [Defender XDR Advanced Hunting Schema](https://learn.microsoft.com/defender-xdr/advanced-hunting-schema-tables) | 17 | 66 |
| [Sentinel Tables and Connectors Reference](https://learn.microsoft.com/azure/sentinel/data-connectors-reference) | 22 | 694 |
| [Azure Monitor Logs Table Feature Support](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features) | 0 | 944 |
| [Azure Monitor Logs Ingestion API](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features) | 0 | 111 |
| Schema | 192 | 2387 |
| **Total** | **2571** | |

*22 tables are available in Defender XDR but not in Azure Monitor Log Analytics.*

### Schema Sources

Tables with schema information, by schema source. A single table may have schemas from multiple sources.

| Schema Source | Tables |
|:-------------|-------:|
| Azure Monitor docs | 966 |
| DCR | 34 |
| KQL validation | 1113 |
| Connector definition | 274 |
| **Total unique tables with schema** | **2387** |

### Custom Log V1 (CLv1) 🔶

**355** of 2571 tables are Custom Log V1 tables, identified by type-suffixed columns or `_CL` suffix with compatible collection method.

**By Table Category:**

| Category | CLv1 Tables |
|:---------|------------:|
| Uncategorized | 327 |
| Internal | 22 |
| GCP | 5 |
| Various | 1 |
| **Total** | **355** |

## Content

### Content Items Summary

| Metric | Total | 📦 In Solution | 📦 Discovered | 📦 Unpublished | 📄 Standalone | 🔗 GitHub Only |
|:-------|------:|---------------:|--------------:|---------------:|--------------:|---------------:|
| **Content Items** | **7,893** | 5,832 | 136 | 465 | 558 | 1,367 |

### Content Items by Type

| Type | Total | 📦 In Solution | 📦 Discovered | 📦 Unpublished | 📄 Standalone | 🔗 GitHub Only |
|:-----|------:|---------------:|--------------:|---------------:|--------------:|---------------:|
| Analytic Rules | 2,617 | 2,417 | 23 | 205 | 165 | 12 |
| Hunting Queries | 2,769 | 1,446 | 23 | 95 | 195 | 1,105 |
| Playbooks | 1,028 | 748 | 52 | 68 | 191 | 37 |
| Workbooks | 656 | 436 | 13 | 47 | 0 | 207 |
| Parsers* | 730 | 705 | 25 | 42 | 0 | 0 |
| Watchlists | 66 | 60 | 0 | 8 | 0 | 6 |
| Summary Rules | 27 | 20 | 0 | 0 | 7 | 0 |

*\* Parsers from solution content. See [Parsers](parsers/parsers-index.md) section for all parsers including legacy.*

### Playbook Logic App Connectors

Connectors and built-in actions referenced by playbooks. Managed/custom rows come from `Microsoft.Web/connections` resources; built-in rows come from walking `definition.actions` for `Http`, `Function`, `Workflow`, and `ApiManagement` types. Multiple connection or action instances of the same type within a playbook are aggregated.

| Metric | Count |
|:-------|------:|
| Playbooks using Logic App connectors / built-ins | 1,028 |
| Total connector / built-in usages (rows) | 2,637 |
| Unique managed/custom connector types | 150 |
| &nbsp;&nbsp;Managed (Microsoft-published) | 97 |
| &nbsp;&nbsp;Custom | 57 |
| Unique built-in action types | 3 |
| Total built-in action invocations | 1,915 |

**Top managed connectors by playbook usage**

| Connector | Playbooks |
|:----------|----------:|
| [`azuresentinel`](logic-apps/managed-azuresentinel.md) | 785 |
| [`keyvault`](logic-apps/managed-keyvault.md) | 192 |
| [`teams`](logic-apps/managed-teams.md) | 110 |
| [`azuremonitorlogs`](logic-apps/managed-azuremonitorlogs.md) | 93 |
| [`office365`](logic-apps/managed-office365.md) | 77 |
| [`azureloganalyticsdatacollector`](logic-apps/managed-azureloganalyticsdatacollector.md) | 74 |
| [`microsoftsentinel`](logic-apps/managed-microsoftsentinel.md) | 35 |
| [`wdatp`](logic-apps/managed-wdatp.md) | 32 |
| [`azuread`](logic-apps/managed-azuread.md) | 29 |
| [`riskiqpassivetotal`](logic-apps/managed-riskiqpassivetotal.md) | 27 |
| [`hyasinsight`](logic-apps/managed-hyasinsight.md) | 25 |
| [`virustotal`](logic-apps/managed-virustotal.md) | 24 |
| [`azureblob`](logic-apps/managed-azureblob.md) | 23 |
| [`azuresentinel_1`](logic-apps/managed-azuresentinel-1.md) | 14 |
| [`recordedfuturev2`](logic-apps/managed-recordedfuturev2.md) | 14 |

**Built-in actions by playbook usage**

| Action type | Playbooks | Action invocations |
|:------------|----------:|-------------------:|
| [`http`](logic-apps/builtin-http.md) | 532 | 1648 |
| [`workflow`](logic-apps/builtin-workflow.md) | 67 | 124 |
| [`function`](logic-apps/builtin-function.md) | 60 | 143 |

## Parsers

| Category | Count |
|:---------|------:|
| Legacy Parsers | 36 |
| Solution Parsers (in Solution JSON) | 706 |
| Discovered Parsers 🔍 | 27 |
| **Total Parsers** | **769** |
| Solutions with Parsers | 194 |

## ASIM Parsers

| Metric | Count |
|:-------|------:|
| **Schemas** | 14 |
| **Source Parser Pairs*** | 129 |
| **Union Parser Pairs*** | 8 |
| **Empty Parsers** | 0 |

\* *Each parser pair consists of an ASim filtering parser and a vim parameter-based parser.*

## ASIM Products

| Metric | Count |
|:-------|------:|
| **Products** | 127 |
| **Source Parser Pairs*** | 129 |
| **Schemas Covered** | 14 |
| **Tables Used** | 130 |

\* *Each parser pair consists of an ASim filtering parser and a vim parameter-based parser.*

### Products per Schema

| Schema | Products |
|:-------|--------:|
| Authentication | 43 |
| NetworkSession | 37 |
| AuditEvent | 21 |
| WebSession | 21 |
| Dns | 16 |
| FileEvent | 16 |
| AlertEvent | 15 |
| ProcessEvent | 11 |
| UserManagement | 10 |
| RegistryEvent | 8 |
| EmailEvent | 6 |
| AgentEvent | 2 |
| DhcpEvent | 2 |
| AssetEntity | 1 |
| **Total** | **127** |

## Pre-requisites

### Overview

| Metric | Total | Explicit (required) | ASIM (optional) |
|:-------|------:|--------------------:|----------------:|
| Dependency records | **241** | 241 | 0 |
| Solutions with dependencies | **111** | 111 | 0 |
| Unique dependency targets | **41** | 41 | 0 |

### Most Depended-Upon Solutions

| Solution | Depended On By |
|:---------|---------------:|
| [Common Event Format](solutions/common-event-format.md) | 48 |
| [Syslog](solutions/syslog.md) | 31 |
| [CustomLogsAma](solutions/customlogsama.md) | 14 |
| [Microsoft Entra ID](solutions/microsoft-entra-id.md) | 10 |
| [Microsoft Defender XDR](solutions/microsoft-defender-xdr.md) | 10 |
| [Microsoft 365](solutions/microsoft-365.md) | 9 |
| [PaloAlto-PAN-OS](solutions/paloalto-pan-os.md) | 8 |
| [Amazon Web Services](solutions/amazon-web-services.md) | 8 |
| [CiscoASA](solutions/ciscoasa.md) | 6 |
| [Azure Firewall](solutions/azure-firewall.md) | 6 |
| [Check Point](solutions/check-point.md) | 6 |
| [Windows Server DNS](solutions/windows-server-dns.md) | 5 |
| [Azure Activity](solutions/azure-activity.md) | 5 |
| [Windows Security Events](solutions/windows-security-events.md) | 5 |
| [Windows Forwarded Events](solutions/windows-forwarded-events.md) | 5 |

---

*Generated by Solutions Analyzer - December 2026*
