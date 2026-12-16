# Enrich incident with the TAJ APPS Android C2 Feed

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

When an incident is created, looks up every IP address, domain, URL and file hash entity of the incident in the TAJ APPS Android C2 Feed (GET /v1/indicator/{value}) and adds a comment with each match: the indicator (defanged) and its type (C2, delivery site or payload), live or historical, malware family, confidence, first seen, valid until, sample SHA-256, TLP, the brands and countries targeted, and the campaign chain (delivery site, payload, C2s, sister sites) when the feed returns links. Tags

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Playbooks/TajAppsAndroidC2-EnrichIncident/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Logic App Connectors

This playbook uses **3** Logic App connectors / built-in actions:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 1 | 5 |
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 1 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 2 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Add_key_failed_comment | post | `/Incidents/Comment` | — |
| Add_feed_comment | post | `/Incidents/Comment` | — |
| Add_incident_tag | put | `/Incidents` | — |
| Add_Defender_comment | post | `/Incidents/Comment` | — |
| Add_not_found_comment | post | `/Incidents/Comment` | — |

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_feed_API_key | get | `[concat('/secrets/@{encodeURIComponent(''', parameters('KeyVaultSecretName'), ''')}/value')]` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Look_up_in_feed | GET | `@{parameters('FeedApiBaseUrl')}/v1/indicator/@{encodeUriComponent(items('For_each_entity_value'))}` | — |
| Submit_Defender_indicator | POST | `https://api.securitycenter.microsoft.com/api/indicators` | — |

</details>

## Additional Documentation

> 📄 *Source: [TajAppsAndroidC2-EnrichIncident/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Playbooks/TajAppsAndroidC2-EnrichIncident/readme.md)*

## Summary

When a Microsoft Sentinel incident is created, this playbook looks up every IP address, domain, URL
and file hash entity of the incident (up to 15) in the TAJ APPS Android C2 Feed with
`GET https://feed.tajapps.com/v1/indicator/{value}` and adds one comment to the incident:

- for each match: the indicator (defanged) and its type (**C2**, **delivery site** that hands out the
  APK, or **payload**, the APK's SHA-256), whether it is **live** or **historical** (historical
  indicators are for hunting, not blocking), the malware family, confidence, first seen, valid until,
  the sample SHA-256 and how many samples share it, the TLP marking, once released the ThreatFox IOC
  id, and the brands and countries the campaign targets;
- the **campaign chain** when the feed returns links (since 3.3.0): for each matched record, the
  delivery sites that served the payload, the payload hash, the C2s it contacts and sister sites of
  the same campaign, all defanged;
- when nothing matches: that none of the incident's entities is in the feed.

It adds the tag **TajApps Android C2** when a live indicator is found (parameter `AddIncidentTag`).

**Optional Defender for Endpoint step (off by default).** With `EnableDefenderStep = true`, live
feed C2s and delivery sites of the incident with at least `DefenderMinConfidence` (default 80) are
added to Microsoft Defender for Endpoint as custom indicators with the action `DefenderAction`
(default **Audit**, or **Block**), the feed's expiry date (delivery sites: 14 days when the feed
gives none) and the title `TajApps Android C2: <sample SHA-256>` (`... delivery site ...` for
delivery sites). Domains and URLs qualify from the minimum confidence; IP addresses only at
confidence 100, because an IP indicator has no port and covers the whole server. Historical and
revoked indicators are never sent, payload hashes are never sent (file indicators do not act on
Android phones), and a shared platform (code hosting, file sharing, link shorteners; workflow
parameter `SharedHosts`, comma-separated, editable in the designer) is never sent as a domain, only
as a URL. If you
use the TAJ APPS Defender integration on app.tajapps.com, leave this step off: the platform already
keeps your Defender indicators in sync and removes revoked ones within one hour.

![The playbook in the Logic Apps designer (deployed in a test workspace, 2026-12-09)](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TAJ%20APPS%20Android%20C2%20Feed/Playbooks/TajAppsAndroidC2-EnrichIncident/images/designer-light.png)

## Prerequisites

1. A subscription to the **Android Malware C2 Threat Intelligence Feed** (Microsoft Marketplace, free
   trial available) and a feed API key created at
   [app.tajapps.com/dashboard/c2feed](https://app.tajapps.com/dashboard/c2feed). The key starts with `tcf_`.
2. An Azure Key Vault with the Azure RBAC permission model, holding the key as a secret (default name
   `TajAppsAndroidC2FeedApiKey`). Paste the key itself, without `Bearer`, in the portal (Key Vault >
   Secrets > Generate/Import). Never put the key in a template parameter.
3. Optional Defender step only: Microsoft Defender for Endpoint with **Network Protection in block
   mode** and the advanced feature **Custom network indicators** turned on.

## Deployment

1. Select **Deploy to Azure** in [the playbooks overview](../README.md), or install the playbook
   template from the solution in Content hub.
2. Fill in `KeyVaultName` (and `KeyVaultSecretName` if you chose another name). Leave
   `FeedApiBaseUrl` at `https://feed.tajapps.com`.

## Post-deployment

1. **Key Vault**: on the vault, Access control (IAM) > Add role assignment > **Key Vault Secrets
   User** > Managed identity > Logic app > this playbook.
2. **Microsoft Sentinel**: on the workspace's resource group, give the same managed identity
   **Microsoft Sentinel Responder** (comments and tags).
3. **Automation rule**: Microsoft Sentinel > Automation > Create > Automation rule, trigger *When
   incident is created*, condition *Analytic rule name contains "TAJ APPS Android C2 Feed"*, action
   *Run playbook*. The Microsoft Sentinel service account needs **Microsoft Sentinel Automation
   Contributor** on the playbook's resource group. You can also run the playbook by hand on any incident.
4. **Optional Defender step**: give the managed identity the application permission
   `Ti.ReadWrite.All` of the WindowsDefenderATP API (an administrator runs this once in PowerShell):

   ```powershell
   Connect-MgGraph -Scopes "AppRoleAssignment.ReadWrite.All","Application.Read.All"
   $mi  = Get-MgServicePrincipal -Filter "displayName eq 'TajAppsAndroidC2-EnrichIncident'"
   $mde = Get-MgServicePrincipal -Filter "appId eq 'fc780465-2017-40d4-a0c5-307022471b92'"
   $role = $mde.AppRoles | Where-Object { $_.Value -eq "Ti.ReadWrite.All" }
   New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $mi.Id -PrincipalId $mi.Id -ResourceId $mde.Id -AppRoleId $role.Id

*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md)

