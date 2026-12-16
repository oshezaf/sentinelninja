# Privara Unmask

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/PrivaraUnmask.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `PrivaraUnmaskCCFDefinition` |
| **Publisher** | TAJ APPS |
| **Used in Solutions** | [Privara Unmask](../solutions/privara-unmask.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [PrivaraUnmask_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Data%20Connectors/PrivaraUnmaskLogs_ccf/PrivaraUnmask_ConnectorDefinition.json) |
| **DCR Definition Files** | [PrivaraUnmask_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Data%20Connectors/PrivaraUnmaskLogs_ccf/PrivaraUnmask_DCR.json) |
| **CCF Configuration** | [PrivaraUnmask_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Data%20Connectors/PrivaraUnmaskLogs_ccf/PrivaraUnmask_PollerConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |

[Privara Unmask](https://tajapps.com/unmask/) detonates Android malware samples (APK, XAPK, APKM and .apks) on a sandboxed Android 17 phone, retrying on Android 14 when a sample needs it, and recovers the command-and-control (C2) server each sample talks to. Every C2 comes with the evidence it was found from, a liveness check and a confidence score. SDK, CDN and analytics hosts are rejected, and an AI verifier double-checks the results.



This connector brings the results of **your own** Privara Unmask analyses into Microsoft Sentinel every five minutes:



- **PrivaraUnmaskIndicators_CL**: one row per C2 server recovered from a finished analysis, with its kind (URL, domain, IP or host and port), liveness, confidence, malware family, the sample's SHA-256 and a STIX 2.1 pattern.

- **PrivaraUnmaskJobs_CL**: one row per finished analysis, with its outcome, malware family, the C2 servers found, the candidates the verifier rejected and the amount charged.



The solution's analytics rules match these C2 servers and sample hashes against your network, DNS, web and file events, and the **Privara Unmask** workbook gives an overview of your results. To submit samples, use the Privara Unmask dashboard, API or command-line client: this connector only reads results and never submits anything, so it never causes a charge.



C2 values are live malware infrastructure. The tables keep the raw value for matching (`Value`) and a defanged form for display (`Defanged`): show `Defanged` to people.



Microsoft Sentinel bills the data it ingests. A typical account adds well under 1 MB a day. See [Microsoft Sentinel pricing](https://azure.microsoft.com/pricing/details/microsoft-sentinel/).

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`PrivaraUnmaskIndicators_CL`](../tables/privaraunmaskindicators-cl.md) | ? | ✓ | ? |
| [`PrivaraUnmaskJobs_CL`](../tables/privaraunmaskjobs-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and write permissions on the workspace are required.

**Custom Permissions:**
- **Privara Unmask account and API key**: A Privara Unmask account ([sign up](https://tajapps.com/unmask/)) and an Unmask API key with the **read** scope, created at [app.tajapps.com/dashboard/unmask/api](https://app.tajapps.com/dashboard/unmask/api). The read scope is enough: the connector never submits samples.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Create a read-only Unmask API key**

1. Sign in at [app.tajapps.com/dashboard/unmask/api](https://app.tajapps.com/dashboard/unmask/api).
2. Create a key, give it a name such as **Microsoft Sentinel**, and tick only the **read** scope.
3. Copy the key. It starts with `pvu_` and is shown only once.

A key with only the read scope can list your results but cannot submit samples, so it cannot cause a charge. You can revoke it on the same page at any time.

**2. Connect Privara Unmask to Microsoft Sentinel**

Paste the key below and select **Connect**. Leave **API address** empty to use the standard address `https://unmask-api.tajapps.com/api/unmask/v1`; fill it in only if Privara Unmask support gave you another one (no trailing slash).
- **Unmask API key**: (password field)
- **API address (optional)**: https://unmask-api.tajapps.com/api/unmask/v1
- Click 'Connect' to establish connection

**1. What to expect**

**The key field is empty again after you connect.** That is normal: Azure never shows a saved secret.

**First data.** The connector asks for new results every five minutes, starting when you connect. Results of analyses that finished before you connected are not imported. Rows appear as soon as an analysis finishes; an analysis usually takes 20 to 60 minutes, and a silent C2 is checked again about an hour later before its result is final.

**Check the data** in Logs:

`PrivaraUnmaskIndicators_CL | sort by TimeGenerated desc | project TimeGenerated, Defanged, LivenessState, Family`

**Nothing arrives.** Usually the key is wrong, revoked or lacks the read scope. Disconnect, create a new key, and connect again. To see connector errors, turn on health monitoring for the workspace and run:

`SentinelHealth | where SentinelResourceType == "Data connector" and SentinelResourceName has "PrivaraUnmask"`

**Help.** [Privara Unmask API documentation](https://tajapps.com/unmask/api/) or support@tajapps.com.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

