# DugganUSA Threat Intelligence for Microsoft Sentinel

*Solution: DugganUSA Threat Intelligence*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/DugganUSA.svg" alt="DugganUSA Threat Intelligence Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | DugganUSA LLC |
| **Support Tier** | Partner |
| **Support Link** | [https://www.dugganusa.com](https://www.dugganusa.com) |
| **Categories** | Security - Threat Intelligence |
| **Version** | 3.2.2 |
| **Author** | DugganUSA LLC - butterbot@dugganusa.com |
| **First Published** | 2026-10-19 |
| **Last Updated** | 2026-12-17 |
| **Solution Folder** | [DugganUSA Threat Intelligence](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/DugganUSA%20Threat%20Intelligence) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/dugganusa.azure-sentinel-solution-dugganusa) · Popularity: ⚪ Very Low (0%) |

The [DugganUSA](https://www.dugganusa.com) solution for Microsoft Sentinel adds a connector page, analytic rules, hunting queries and a workbook for the DugganUSA threat-intelligence feed, published as STIX 2.1 indicators over a TAXII 2.1 server. DugganUSA LLC licenses threat-intelligence data: IPv4 addresses, domains, URLs, file hashes (MD5, SHA-1, SHA-256) and X.509 certificate hashes, each with a confidence score you can filter on. Indicators from third-party sources we redistribute are labeled as such, never as our own observations, and corrections are published openly at [analytics.dugganusa.com/updates](https://analytics.dugganusa.com/updates).

Indicators arrive through Microsoft Sentinel's built-in **Threat Intelligence - TAXII** data connector and land in the **ThreatIntelIndicators** table. The solution adds a **DugganUSA Threat Intelligence (via TAXII)** connector page that sets up that connection: a one-step deployment where you paste your API key and choose a polling frequency, or the values to enter by hand. It also installs five analytic rules, eight hunting queries and a workbook.

**Before you install**

You need a DugganUSA API key. Register at [analytics.dugganusa.com/stix/register](https://analytics.dugganusa.com/stix/register). A free tier exists: 24 feed pulls a day per TAXII collection, counted apart from its 10 daily queries, which suits hourly or daily polling. Paid tiers are listed at [analytics.dugganusa.com/pricing](https://analytics.dugganusa.com/pricing).

**Connecting the feed**

After installing, open **Data connectors**, find **DugganUSA Threat Intelligence (via TAXII)** and select **Open connector page**. Use **Deploy to Azure** there, or open **Threat Intelligence - TAXII** (install the **Threat Intelligence** solution from the Content hub if it is missing), select **Add**, and enter:

| Field | Value |
|---|---|
| Friendly name | `DugganUSA` |
| API root URL | `https://analytics.dugganusa.com/api/v1/taxii/` |
| Collection ID | `dugganusa-threat-intel` |
| Username | any value, for example `sentinel` |
| Password | your DugganUSA API key |

**Prerequisites for the analytic rules and hunting queries**

The analytic rules and hunting queries match indicators against network-session and DNS activity through the [Advanced Security Information Model (ASIM)](https://learn.microsoft.com/azure/sentinel/normalization). They return results only when the workspace receives telemetry covered by the ASIM NetworkSession or Dns parsers.

Four of the hunting queries read Microsoft Defender XDR tables instead (DeviceNetworkEvents, DeviceFileEvents, DeviceProcessEvents, EmailEvents, EmailUrlInfo, UrlClickEvents). They return results when those tables reach the workspace through the Microsoft Defender XDR connector, and they run unchanged in advanced hunting in the Microsoft Defender portal when the workspace is onboarded there.

**Underlying Microsoft Technologies used:**

This solution takes a dependency on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Threat Intelligence - TAXII data connector](https://learn.microsoft.com/azure/sentinel/connect-threat-intelligence-taxii)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **1 data connector(s)**:

- [DugganUSA Threat Intelligence (via TAXII)](../connectors/dugganusathreatintelligence.md)

## Tables Used

This solution uses **26 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) | - | Analytics, Hunting, Workbooks |
| [`AGWAccessLogs`](../tables/agwaccesslogs.md) | - | Workbooks |
| [`AppDependencies`](../tables/appdependencies.md) | - | Analytics, Hunting |
| [`AppRequests`](../tables/apprequests.md) | - | Analytics, Hunting |
| [`AppServiceConsoleLogs`](../tables/appserviceconsolelogs.md) | - | Analytics, Hunting |
| [`AppServiceHTTPLogs`](../tables/appservicehttplogs.md) | - | Analytics, Hunting, Workbooks |
| [`AppTraces`](../tables/apptraces.md) | - | Analytics, Hunting |
| [`AzureActivity`](../tables/azureactivity.md) | - | Analytics, Hunting, Workbooks |
| [`AzureDiagnostics`](../tables/azurediagnostics.md) 🔶 | - | Analytics, Hunting, Workbooks |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | - | Analytics, Hunting, Workbooks |
| [`ContainerAppConsoleLogs_CL`](../tables/containerappconsolelogs-cl.md) 🔶 | - | Analytics, Hunting |
| [`ContainerLogV2`](../tables/containerlogv2.md) | - | Analytics, Hunting |
| [`DeviceFileEvents`](../tables/devicefileevents.md) | - | Hunting |
| [`DeviceNetworkEvents`](../tables/devicenetworkevents.md) | - | Hunting, Workbooks |
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) | - | Analytics, Hunting |
| [`DnsEvents`](../tables/dnsevents.md) | - | Hunting, Workbooks |
| [`DugganUSAEdgeDecisions_CL`](../tables/dugganusaedgedecisions-cl.md) | - | Workbooks |
| [`EmailEvents`](../tables/emailevents.md) | - | Hunting |
| [`EmailUrlInfo`](../tables/emailurlinfo.md) | - | Hunting, Workbooks |
| [`FunctionAppLogs`](../tables/functionapplogs.md) | - | Analytics, Hunting |
| [`OfficeActivity`](../tables/officeactivity.md) | - | Hunting, Workbooks |
| [`SecurityEvent`](../tables/securityevent.md) | - | Analytics, Hunting |
| [`SigninLogs`](../tables/signinlogs.md) | - | Analytics, Hunting, Workbooks |
| [`Syslog`](../tables/syslog.md) | - | Analytics, Hunting |
| [`UrlClickEvents`](../tables/urlclickevents.md) | - | Hunting, Workbooks |
| [`W3CIISLog`](../tables/w3ciislog.md) | - | Analytics, Hunting, Workbooks |

### Internal Tables

The following **3 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`SecurityAlert`](../tables/securityalert.md) | - | Workbooks |
| [`SecurityIncident`](../tables/securityincident.md) | - | Workbooks |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | [DugganUSA Threat Intelligence (via TAXII)](../connectors/dugganusathreatintelligence.md) | Analytics, Hunting, Workbooks |


> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## Content Items

This solution includes **14 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Hunting Queries | 8 |
| Analytic Rules | 5 |
| Workbooks | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [DugganUSA - IP indicator matched in network sessions (ASIM)](../content/dugganusa-threat-intelligence-dugganusa-ip-indicator-matched-in-network-sessions-asim-c1372b99-168e-4c12-b120-d523bbd995ee-231b51b9.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [DugganUSA - daily digest of failed sign-ins from DugganUSA IP indicators](../content/dugganusa-threat-intelligence-dugganusa-daily-digest-of-failed-sign-ins-from-dugganusa-ip-indicators-d48faa29-0c46-498d-a4d8-0270ae1af1c3-25323b80.md) | Informational | CredentialAccess | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [DugganUSA - domain indicator matched in DNS activity (ASIM)](../content/dugganusa-threat-intelligence-dugganusa-domain-indicator-matched-in-dns-activity-asim-9a82ac5f-d039-4ece-ad02-be2b2376123f-0e34de4f.md) | Medium | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [DugganUSA - key-shaped secret written to your logs](../content/dugganusa-threat-intelligence-dugganusa-key-shaped-secret-written-to-your-logs-67dbf549-159a-45b8-bbec-ab719f890544-819a4759.md) | High | CredentialAccess | [`AppDependencies`](../tables/appdependencies.md)<br>[`AppRequests`](../tables/apprequests.md)<br>[`AppServiceConsoleLogs`](../tables/appserviceconsolelogs.md)<br>[`AppServiceHTTPLogs`](../tables/appservicehttplogs.md)<br>[`AppTraces`](../tables/apptraces.md)<br>[`AzureActivity`](../tables/azureactivity.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`ContainerAppConsoleLogs_CL`](../tables/containerappconsolelogs-cl.md)<br>[`ContainerLogV2`](../tables/containerlogv2.md)<br>[`DeviceProcessEvents`](../tables/deviceprocessevents.md)<br>[`FunctionAppLogs`](../tables/functionapplogs.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`Syslog`](../tables/syslog.md)<br>[`W3CIISLog`](../tables/w3ciislog.md) |
| [DugganUSA - working credential used from a DugganUSA IP indicator](../content/dugganusa-threat-intelligence-dugganusa-working-credential-used-from-a-dugganusa-ip-indicator-6e914b6e-74f2-4589-ab52-44c06b13eb51-77ea5e27.md) | High | InitialAccess, CredentialAccess | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [DugganUSA - IP indicator seen in network sessions](../content/dugganusa-threat-intelligence-dugganusa-ip-indicator-seen-in-network-sessions-0ea80425-2d10-4c67-b546-f8b456a98184-cf8cdb2b.md) | CommandAndControl, InitialAccess | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [DugganUSA - device connected to an IP indicator (Defender for Endpoint)](../content/dugganusa-threat-intelligence-dugganusa-device-connected-to-an-ip-indicator-defender-for-endpoint-dc9dd59e-334f-4c42-a07d-fdc78297f4c4-8d3c31ac.md) | CommandAndControl | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [DugganUSA - device reached a domain or URL indicator (Defender for Endpoint)](../content/dugganusa-threat-intelligence-dugganusa-device-reached-a-domain-or-url-indicator-defender-for-endpoint-37912a95-3760-43ff-8f29-a0d781fb2218-f381752d.md) | CommandAndControl | [`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [DugganUSA - domain indicator resolved in DNS](../content/dugganusa-threat-intelligence-dugganusa-domain-indicator-resolved-in-dns-55c04d14-991c-4a2c-a103-68dea284c8bd-866e4525.md) | CommandAndControl | *Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [DugganUSA - email carried an indicator, and who clicked (Defender for Office 365)](../content/dugganusa-threat-intelligence-dugganusa-email-carried-an-indicator,-and-who-clicked-defender-for-office--a952f95b-beae-444d-b308-1e7bcaafb1af-952f6d7e.md) | InitialAccess | [`EmailEvents`](../tables/emailevents.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md)<br>[`UrlClickEvents`](../tables/urlclickevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [DugganUSA - file or process matched a file-hash indicator (Defender for Endpoint)](../content/dugganusa-threat-intelligence-dugganusa-file-or-process-matched-a-file-hash-indicator-defender-for-endpo-f9398de3-89c5-4fa6-9193-3bc04814d65a-70449c4f.md) | Execution | [`DeviceFileEvents`](../tables/devicefileevents.md)<br>[`DeviceProcessEvents`](../tables/deviceprocessevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |
| [DugganUSA - key-shaped secrets already in your logs (30-day sweep)](../content/dugganusa-threat-intelligence-dugganusa-key-shaped-secrets-already-in-your-logs-30-day-sweep-9eb2060f-fcd7-4e1e-b779-07a69e7a458c-0dd6ba9f.md) | CredentialAccess | [`AppDependencies`](../tables/appdependencies.md)<br>[`AppRequests`](../tables/apprequests.md)<br>[`AppServiceConsoleLogs`](../tables/appserviceconsolelogs.md)<br>[`AppServiceHTTPLogs`](../tables/appservicehttplogs.md)<br>[`AppTraces`](../tables/apptraces.md)<br>[`AzureActivity`](../tables/azureactivity.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`ContainerAppConsoleLogs_CL`](../tables/containerappconsolelogs-cl.md)<br>[`ContainerLogV2`](../tables/containerlogv2.md)<br>[`DeviceProcessEvents`](../tables/deviceprocessevents.md)<br>[`FunctionAppLogs`](../tables/functionapplogs.md)<br>[`SecurityEvent`](../tables/securityevent.md)<br>[`Syslog`](../tables/syslog.md)<br>[`W3CIISLog`](../tables/w3ciislog.md) |
| [DugganUSA - retro-hunt, which indicators already reached you (last 30 days)](../content/dugganusa-threat-intelligence-dugganusa-retro-hunt,-which-indicators-already-reached-you-last-30-days-682a9dc2-0ec5-4959-941a-ba34a19b9c25-635cefd5.md) | InitialAccess, CommandAndControl | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`AzureActivity`](../tables/azureactivity.md)<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`DnsEvents`](../tables/dnsevents.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md)<br>[`OfficeActivity`](../tables/officeactivity.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>[`UrlClickEvents`](../tables/urlclickevents.md)<br>*Internal use:*<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [DugganUSAThreatIntelligence](../content/dugganusa-threat-intelligence-dugganusathreatintelligence-9990ae2d.md) | - | [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md)<br>[`AGWAccessLogs`](../tables/agwaccesslogs.md)<br>[`AppServiceHTTPLogs`](../tables/appservicehttplogs.md)<br>[`AzureActivity`](../tables/azureactivity.md)<br>[`AzureDiagnostics`](../tables/azurediagnostics.md)<br>[`CommonSecurityLog`](../tables/commonsecuritylog.md)<br>[`DeviceNetworkEvents`](../tables/devicenetworkevents.md)<br>[`DnsEvents`](../tables/dnsevents.md)<br>[`DugganUSAEdgeDecisions_CL`](../tables/dugganusaedgedecisions-cl.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md)<br>[`OfficeActivity`](../tables/officeactivity.md)<br>[`SigninLogs`](../tables/signinlogs.md)<br>[`UrlClickEvents`](../tables/urlclickevents.md)<br>[`W3CIISLog`](../tables/w3ciislog.md)<br>*Internal use:*<br>[`SecurityAlert`](../tables/securityalert.md)<br>[`SecurityIncident`](../tables/securityincident.md)<br>[`ThreatIntelIndicators`](../tables/threatintelindicators.md) |

## Additional Documentation

> 📄 *Source: [DugganUSA Threat Intelligence/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/DugganUSA%20Threat%20Intelligence/README.md)*

# DugganUSA Threat Intelligence for Microsoft Sentinel

[DugganUSA LLC](https://www.dugganusa.com) licenses threat-intelligence data, published as STIX 2.1
indicators over a TAXII 2.1 server. The collection carries IPv4 addresses, domains, URLs, file
hashes (MD5, SHA-1, SHA-256) and X.509 certificate hashes. Every indicator has a confidence score.
Indicators from third-party sources we redistribute are labeled as such, never as our own
observations, and corrections, including our own mistakes, are published at
[analytics.dugganusa.com/updates](https://analytics.dugganusa.com/updates).

## How ingestion works

Indicators arrive through Microsoft Sentinel's built-in **Threat Intelligence - TAXII** connector,
which polls the DugganUSA TAXII server and writes into the `ThreatIntelIndicators` table. The
solution adds a **DugganUSA Threat Intelligence (via TAXII)** connector page that sets that
connection up, five analytic rules, eight hunting queries and a workbook.

## Setup

1. Register for an API key at
   [analytics.dugganusa.com/stix/register](https://analytics.dugganusa.com/stix/register).
   The key is the password for the TAXII server.
2. In **Data connectors**, open **DugganUSA Threat Intelligence (via TAXII)** and select
   **Open connector page**. Select **Deploy to Azure**, pick the workspace's resource group, type
   the workspace name, paste the key and choose a polling frequency. The key is a secure
   parameter: the portal masks it and deployment history does not return it. Done.
3. Or by hand: install Microsoft's **Threat Intelligence** solution from the Content hub if the
   **Threat Intelligence - TAXII** connector is missing, open it, choose **Add**, and enter:

   | Field | Value |
   |---|---|
   | Friendly name | `DugganUSA` |
   | API root URL | `https://analytics.dugganusa.com/api/v1/taxii/` |
   | Collection ID | `dugganusa-threat-intel` |
   | Username | any value, for example `sentinel` |
   | Password | your DugganUSA API key |

4. Pick a polling frequency that fits your tier (below).

Indicators appear in the **Threat intelligence** page after the first poll. To confirm:

```kusto
ThreatIntelIndicators
| where SourceSystem has "DugganUSA"
| summarize Indicators = dcount(Id), Newest = max(TimeGenerated) by ObservableKey
```

## Tiers and polling

Current tiers and limits are at [analytics.dugganusa.com/pricing](https://analytics.dugganusa.com/pricing).

- **Free:** 24 feed pulls a day per TAXII collection, counted apart from the 10 daily queries.
  Hourly or daily polling both fit.
- **Paid tiers:** Pro and Enterprise, also sold as the DugganUSA Threat Intelligence SaaS offer in
  Microsoft Marketplace.

## What ships

| Item | Purpose |
|---|---|
| DugganUSA Threat Intelligence (via TAXII) | Connector page: one-step deployment of the TAXII connection (API key, polling frequency), or the values to enter by hand, plus connection status |

*[Content truncated...]*

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|-------------|--------------------------------|--------------------|
| 3.2.2       | 13-12-2026                     | Added the solution-level customer usage attribution tracking ID from Partner Center, updated the workbook to version 1.1.1, and regenerated the package with the V3.1 packaging tool, which requires solution version 3.2.2 or later. |
| 3.1.1       | 09-12-2026                     | Initial DugganUSA Threat Intelligence solution release, published by DugganUSA LLC as a Partner-supported solution: a connector page for the built-in Threat Intelligence - TAXII connector (one-step deployment with your API key), five analytic rules (IP indicator in ASIM network sessions, domain indicator in ASIM DNS activity, a working Entra ID sign-in from an IP indicator, a daily digest of failed sign-ins from IP indicators, key-shaped secrets written to logs), eight hunting queries (ASIM, Microsoft Defender XDR, a 30-day retro-hunt and a 30-day secret sweep) and a workbook (indicators by type and confidence, a 30-day lookback against your own logs, and DugganUSA Edge Shield blocks when that table exists). |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

