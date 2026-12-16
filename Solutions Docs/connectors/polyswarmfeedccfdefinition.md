# ⚠️ PolySwarm Curated Feed

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/PolySwarm.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `PolySwarmFeedCCFDefinition` |
| **Publisher** | PolySwarm |
| **Used in Solutions** | [PolySwarm](../solutions/polyswarm.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [PolySwarmFeed_CCF_DataConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Data%20Connectors/PolySwarmFeed_CCF/PolySwarmFeed_CCF_DataConnectorDefinition.json) |
| **DCR Definition Files** | [PolySwarmFeed_CCF_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Data%20Connectors/PolySwarmFeed_CCF/PolySwarmFeed_CCF_DCR.json) |
| **CCF Configuration** | [PolySwarmFeed_CCF_PollerConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm/Data%20Connectors/PolySwarmFeed_CCF/PolySwarmFeed_CCF_PollerConfig.json) |
| **CCF Capabilities** | `Basic`, `Paging` |

Brings PolySwarm's curated threat intelligence feed into Microsoft Sentinel as threat indicators, even if you have not set up any PolySwarm hunts.



Each indicator is a file hash (SHA-256, SHA-1 or MD5) that PolySwarm's engines have convicted. They go into the [ThreatIntelIndicators](https://learn.microsoft.com/azure/azure-monitor/reference/tables/threatintelindicators) table, where Microsoft Sentinel's built-in threat intelligence matching, the PolySwarm analytics rules and the hunting queries use them.



The feed carries the hash, a confidence score and how long the indicator stays valid. If you also want the malware family on every indicator, connect PolySwarm Hunting as well.



**How much data.** This feed is large: about 500,000 indicators a day, roughly 0.5 GB a day, in our tests. Microsoft Sentinel charges for data it ingests, so check [Microsoft Sentinel pricing](https://azure.microsoft.com/pricing/details/microsoft-sentinel/) before you connect.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) | `LastUpdateMethod == "PolySwarm curated feed"`<br>`SourceSystem == "PolySwarm"` | ✓ | ✓ | ✗ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and write permissions are required.

**Custom Permissions:**
- **A PolySwarm plan that includes the feed**: You need your PolySwarm account number and API key, both in your account settings at polyswarm.network. Your PolySwarm plan must include the feed you choose. If you are not sure which feeds your plan includes, ask PolySwarm support before connecting.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Connect the PolySwarm Curated Feed**

1. Sign in at [polyswarm.network](https://polyswarm.network) and open your account settings.
2. Copy your **account number** into **PolySwarm Account Number** below.
3. Copy your **API key** into **PolySwarm API Key** below.
4. In **Feed**, choose the feed your PolySwarm plan includes. If you are not sure, choose the Trust Group 14-day feed.
5. Leave **Polling window** at 60 minutes unless you have a reason to change it.
6. Select **Connect**.
- **PolySwarm Account Number**: Your PolySwarm Team/Account number
- **PolySwarm API Key**: (password field)
- **Feed** (select)
  - PolySwarm Trust Group, 14-day feed (recommended)
  - Ransomware family feed
  - Freemium feed
- **Polling window (minutes)**: 60
- Click 'Connect' to establish connection

**2. What to expect after you connect**

**The fields look empty after you connect.** That is normal: Azure never shows a saved key, and the Feed box shows its hint text instead of your choice.

**Connected, nothing yet.** This is normal for the first hour, because the first check runs on the polling window (60 minutes by default). If nothing arrives after that, your plan may not include the feed you chose. Ask PolySwarm support which feeds your plan includes.

**Data arriving.** Run this query in Logs to see the feed:

`ThreatIntelIndicators | where SourceSystem == "PolySwarm" and LastUpdateMethod == "PolySwarm curated feed"`

**Something went wrong.** Usually the account number or API key is wrong. Disconnect, check both, and connect again. To check for errors, turn on health monitoring in your workspace settings, then run this query in Logs:

`SentinelHealth | where SentinelResourceType == "Data connector" and SentinelResourceName contains "PolySwarm"`

## Additional Documentation

> 📄 *Source: [PolySwarm\Data Connectors\PolySwarmFeed_CCF\readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm\Data Connectors\PolySwarmFeed_CCF\readme.md)*

# PolySwarmFeed_CCF

A Codeless Connector Framework (CCF) `RestApiPoller` connector that reads PolySwarm's
curated indicator feed directly from the PolySwarm TAXII 2.1 server and writes each
indicator object as a native indicator into Microsoft Sentinel's
`ThreatIntelIndicators` table. Intended for accounts without hunts configured, so they
still get native indicators on day one. Connector id `PolySwarmFeedCCFDefinition`.
Requires the `taxii` entitlement plus the specific feed's own entitlement (for
example `taxii_trustgroup`) on your PolySwarm account.

Files: `PolySwarmFeed_CCF_DataConnectorDefinition.json`, `PolySwarmFeed_CCF_DCR.json`,
`PolySwarmFeed_CCF_PollerConfig.json`.

## Summary

Query indicators from this connector with:

```
ThreatIntelIndicators | where SourceSystem == "PolySwarm" and LastUpdateMethod == "PolySwarm curated feed"
```

`Pattern` is passed through verbatim from the source (already a valid STIX pattern
string); `ObservableKey`/`ObservableValue` are best-effort parsed out of it via a
regex, with a documented fallback if a future non-hash SCO type does not match.
Because `Pattern`/`Data` (the fields Microsoft's TI matching actually uses) never
depend on the regex succeeding, a parse miss degrades gracefully instead of dropping
the indicator. `AdditionalFields` carries `pattern_version, observable_parse_note`.

## Live API facts this connector's design is built on

- **Discovery**: `GET https://api.polyswarm.network/v3/stix/taxii2/`, header
  `Accept: application/taxii+json;version=2.1`, returns three API roots:
  `trustgroup`, `ransomware`, `freemium`.
- **Authentication is HTTP Basic, not the `Authorization: <key>` header the rest of
  the PolySwarm v3 API uses.** Username is your PolySwarm account/Team number;
  password is the same Team API key. Confirmed live.
- **Collections**: each root currently has one collection (`trustgroup`'s is "14-Day
  Feed"). The collection ids are the same on every account (measured
  2026-10-16 with two accounts), so the Feed dropdown carries `{root}/collections/{id}`
  and the customer never types an id.
- **Objects endpoint**: `GET {root}/collections/{id}/objects/?added_after=...&limit=1..50`
  returns `{objects: [...], more: bool, next: <opaque token>}`. **Each element of the
  top-level `objects` array is itself a full STIX bundle**, not a flat STIX object,
  containing a mix of `malware`, `file`, `relationship`, `indicator`,
  `malware-analysis` and `attack-pattern` SDOs. Only the `indicator` objects map to
  `ThreatIntelIndicators`; the rest do not fit that table's shape. Server-side
  `match[type]=indicator` filtering did not reduce the bundle mix in testing, so
  filtering to indicator-only happens client-side, via
  `eventsJsonPaths: ["$.objects[*].objects[*]"]` at the CCF JSON-extraction layer
  (not `mv-expand` inside the ingestion-time transform KQL, since that subset's
  support for `mv-expand` is unconfirmed).
- `indicator` objects observed live carry only `id`, `pattern`, `pattern_type`,
  `pattern_version`, `valid_from`, `confidence` (a fixed `99` in every sample seen);
  no `labels`, family or description. This is the known, already-documented gap
  between the curated feed and connector A's metadata-rich hunt results; it is not a
  build defect.
- Live patterns observed were all file-hash indicators
  (`file:hashes.MD5`/`'SHA-1'`/`'SHA-256'`); no url/domain/ip indicators were
  observed in the collection tested. This may reflect that specific collection's
  content rather than a hard limitation of the feed.
- Paging: `nextPageTokenJsonPath: $.next`, `hasNextFlagJsonPath: $.more`.

## What you see on the connector page

The connector page tells the customer which of three states applies. Not configured:
details not entered yet, nothing expected. Configured but nothing has arrived yet:
normal on a new connection, usually because the account has no TAXII entitlement for
the chosen feed, or because the first poll is pending (up to the polling interval, 60
minutes by default). Error: check the `SentinelHealth` table. The connectivity
criterion is `HasDataConnectors`, which reports connected once the connector is
deployed and never raises an error or warning merely because no data has arrived.

The side pane, including the data volume note:

<picture><source media="(prefers-color-scheme: dark)" srcset="images/feed-side-pane-dark.png"><img alt="The PolySwarm Curated Feed side pane, including the data volume note" src="https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm%5CData%20Connectors%5CPolySwarmFeed_CCF/images/feed-side-pane.png"></picture>

The connector page after connecting:

<picture><source media="(prefers-color-scheme: dark)" srcset="images/feed-page-connected-dark.png"><img alt="The PolySwarm Curated Feed connector page after connecting" src="https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PolySwarm%5CData%20Connectors%5CPolySwarmFeed_CCF/images/feed-page-connected.png"></picture>

## Empty responses (HTTP 204)

PolySwarm answers a lookup with no result as HTTP 204 and an empty body, which is the
API's not-found answer and must be zero rows, not an error. The TAXII objects endpoint
has not been observed returning a 204 for an empty window (an empty window is expected
to be an envelope with no objects), but this is not measured. The poller config sets
nothing for empty responses: no reference CCF connector (including the other threat intelligence CCF connectors) sets any such
option and none is known, so none is invented.

## Digest types

The feed carries indicator patterns for MD5, SHA-1 and SHA-256. TAXII writes
the MD5 key unquoted (`file:hashes.MD5`) and the others quoted
(`file:hashes.'SHA-1'`, `file:hashes.'SHA-256'`). The transform passes `Pattern`
through verbatim and parses `ObservableKey` and `ObservableValue` out of it with a
regex that accepts both forms, so all three parse. Consumers that
match on `ObservableKey` must accept both the quoted and unquoted MD5 form.

## Prerequisites

- A Microsoft Sentinel workspace.
- A PolySwarm account number and Team API key with the matching `taxii`/`taxii_<feed>`
  entitlement; auth against a root you are not entitled to fails.

## Configuration fields (connector UI)

| Field | Notes |
| --- | --- |
| PolySwarm Account Number | Text. Your PolySwarm Team/Account number. This is the TAXII server's Basic-auth username, not your API key. |
| PolySwarm API Key | Password field. This is the TAXII server's Basic-auth password. |
| Feed | Dropdown: Trust Group 14-day feed, Ransomware family feed, Freemium feed. Each value carries its collection. |
| Polling window (minutes) | Number, default `60`. |

## Post-deployment steps

No Azure RBAC role assignment is needed for this connector, for the same reason as
`PolySwarmHunting_CCF`: it writes to native `ThreatIntelIndicators` through Sentinel's
own managed CCF infrastructure. After deployment, open the connector in Data
Connectors, enter the fields above (the PolySwarm Trust Group's "14-Day Feed"
collection is a reasonable default), and click Connect.

## Cross-reference with Analytic Rules and Hunting Queries

The rules and queries built against the hunting connector also accept this connector
as an alternative data source, since both write the same `ThreatIntelIndicators`
shape with `SourceSystem == "PolySwarm"`: a customer can deploy either connector alone
and still satisfy the rules' requirements. See
`Data Connectors/PolySwarmHunting_CCF/readme.md`.

## Volume

About 500,000 indicators and 0.5 GB a day into ThreatIntelIndicators for the Trust Group
14-day feed, measured in a test workspace from 16 to 19 October 2026. The connector page
says so too. Microsoft Sentinel charges for data it ingests, so check its pricing before
connecting the feed.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

