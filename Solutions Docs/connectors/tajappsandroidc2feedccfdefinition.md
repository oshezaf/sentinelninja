# TAJ APPS Android C2 Feed

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/TajAppsAndroidC2Feed.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `TajAppsAndroidC2FeedCCFDefinition` |
| **Publisher** | TAJ APPS |
| **Used in Solutions** | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [TajAppsAndroidC2_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Data%20Connectors/TajAppsAndroidC2Feed_ccf/TajAppsAndroidC2_ConnectorDefinition.json) |
| **DCR Definition Files** | [TajAppsAndroidC2_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Data%20Connectors/TajAppsAndroidC2Feed_ccf/TajAppsAndroidC2_DCR.json) |
| **CCF Configuration** | [TajAppsAndroidC2_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Data%20Connectors/TajAppsAndroidC2Feed_ccf/TajAppsAndroidC2_PollerConfig.json) |
| **CCF Capabilities** | `APIKey`, `Paging` |

The **Android Malware C2 Threat Intelligence Feed** by TAJ APPS delivers command-and-control (C2) servers of Android malware, recovered by detonating each sample in a sandbox on virtual devices that look like real phones, together with the sites that hand out the malware (delivery sites) and the SHA-256 of each APK (payloads), linked into campaigns (delivery site, payload, C2) with the countries and brands they target. Every C2 comes with the malware family, a confidence score, first and last seen times, whether the C2 answered at discovery, the SHA-256 of the sample and how many samples share it. A C2 that was on none of the public lists TAJ APPS checks (abuse.ch ThreatFox, URLhaus and Feodo Tracker) when TAJ APPS found it is marked **first found by TAJ APPS** (`PubliclyKnown` false, label `first-found`). The C2s TAJ APPS finds first, and the APK hashes, reach subscribers 7 days before TAJ APPS publishes them on abuse.ch ThreatFox and MalwareBazaar (TLP:AMBER during those 7 days, TLP:CLEAR after); delivery sites are shared at once, because they infect people now. Shared infrastructure (Firebase, Google, GitHub, CDNs, public DNS, Telegram and similar services) is filtered out, and false positives are revoked within one hour.



**Two ways to receive the feed. Use both.**



1. **Threat intelligence push (recommended, primary).** Sign in at [app.tajapps.com/dashboard/c2feed](https://app.tajapps.com/dashboard/c2feed), select **Connect with Microsoft**, grant admin consent and give the TAJ APPS app the **Microsoft Sentinel Contributor** role on this workspace. TAJ APPS then uploads every live indicator to Microsoft Sentinel threat intelligence (table `ThreatIntelIndicators`, source **TAJ APPS Android C2 Feed**) every 15 minutes with the STIX upload API, and removes revoked ones. The dashboard shows the connection status and the last delivery. The analytics rules of this solution and Microsoft's own threat intelligence rules use these indicators.

2. **This data connector.** It reads the feed's REST API with your feed API key and writes two tables:

   - **TajAppsAndroidC2_CL**: the live collection (changes every 5 minutes, the full active set once a day; column `PollType` says which, and an indicator missing from the latest full set is no longer counted as live), with all feed fields including the indicator class, target countries, brands and links, for the workbook, the hunting queries and the analytics rules.

   - **TajAppsAndroidC2Historical_CL**: the historical collection (C2s that are no longer live), included free with every plan, **for hunting and incident response only, never for blocking**. Dead C2 addresses are often handed to someone else, so this table is used only by the historical hunting queries and the workbook's historical tab, never by an analytics rule, and it never reaches `ThreatIntelIndicators` as an active indicator.



Indicator values are live malware infrastructure. The tables keep the raw value for matching (`Value`) and a defanged form for display (`Defanged`): show `Defanged` to people.



Microsoft Sentinel bills the data it ingests. The feed adds well under 5 MB a day.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`TajAppsAndroidC2Historical_CL`](../tables/tajappsandroidc2historical-cl.md) | ? | ✓ | ? |
| [`TajAppsAndroidC2_CL`](../tables/tajappsandroidc2-cl.md) | ? | ✓ | ? |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and write permissions on the workspace are required.

**Custom Permissions:**
- **Feed subscription and API key**: A subscription to the **Android Malware C2 Threat Intelligence Feed** (Microsoft Marketplace, free trial available) and a feed API key, created at [app.tajapps.com/dashboard/c2feed](https://app.tajapps.com/dashboard/c2feed). The key starts with `tcf_` and only reads the feed.
- **Threat intelligence push (optional, recommended)**: An administrator who can grant tenant-wide admin consent, and Owner or User Access Administrator on the workspace to give the TAJ APPS app the **Microsoft Sentinel Contributor** role. Nothing else is installed in your tenant.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Create a feed API key**

1. Subscribe to the **Android Malware C2 Threat Intelligence Feed** in Microsoft Marketplace (or start the free trial) and activate it.
2. Sign in at [app.tajapps.com/dashboard/c2feed](https://app.tajapps.com/dashboard/c2feed) and create an API key named, for example, **Microsoft Sentinel**.
3. Copy the key. It starts with `tcf_` and is shown only once. You can revoke it on the same page at any time.

**2. Recommended: push live indicators to Microsoft Sentinel threat intelligence**

On [app.tajapps.com/dashboard/c2feed](https://app.tajapps.com/dashboard/c2feed):

1. Select **Connect with Microsoft** and sign in with an administrator of this tenant. Review and accept the consent screen of the **TAJ APPS Android C2 Feed** app.
2. In the Azure portal open this workspace, **Access control (IAM)** > **Add role assignment** > **Microsoft Sentinel Contributor** > assign it to the **TAJ APPS Android C2 Feed** app.
3. Back on the dashboard, pick this workspace. The page shows the connection status, the last delivery and any error.

TAJ APPS uploads live indicators every 15 minutes (source **TAJ APPS Android C2 Feed** in Threat intelligence) and removes revoked ones within one hour. Historical indicators are never uploaded as active indicators. Check it in Logs:

`ThreatIntelIndicators | where SourceSystem == "TAJ APPS Android C2 Feed" | summarize Indicators = dcount(Id), LastIngestion = max(TimeGenerated)`

**3. Connect the feed tables**

Paste the key below and select **Connect**. Leave **Feed address** empty to use `https://feed.tajapps.com`; fill it in only if TAJ APPS support gave you another one (no trailing slash).

**Target countries (optional)**: a comma-separated list of ISO 3166 two-letter codes, for example `IN,BR`. The tables then receive the indicators of campaigns that target those countries plus every indicator without a known target country (most C2s). Leave it empty to receive everything. To change it later, disconnect and connect again.
- **Feed API key**: (password field)
- **Feed address (optional)**: https://feed.tajapps.com
- **Target countries (optional)**: IN,BR (empty = all)
- Click 'Connect' to establish connection

**1. What to expect**

**The key field is empty again after you connect.** That is normal: Azure never shows a saved secret.

**First data.** Live changes arrive every 5 minutes and the full set of active live indicators once a day, starting within 24 hours of connecting. The full historical collection arrives once a day (the first copy when you connect) and its changes every hour.

**Check the data** in Logs:

`TajAppsAndroidC2_CL | summarize arg_max(TimeGenerated, *) by IndicatorId | project FirstSeen, Defanged, Family, Confidence, Collection`

**Nothing arrives.** Usually the key is wrong, revoked or the subscription has ended. Disconnect, create a new key and connect again. To see connector errors, turn on health monitoring for the workspace and run:

`SentinelHealth | where SentinelResourceType == "Data connector" and SentinelResourceName has "TajAppsAndroidC2"`

**Help.** [tajapps.com/feed](https://tajapps.com/feed/) or support@tajapps.com.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

