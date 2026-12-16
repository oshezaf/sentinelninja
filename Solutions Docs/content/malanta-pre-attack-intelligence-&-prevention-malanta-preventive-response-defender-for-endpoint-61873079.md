# Malanta - Preventive response (Defender for Endpoint)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Decides, per domain or IP in an incident, whether Malanta intelligence justifies a preventive Microsoft Defender for Endpoint indicator, using the MalantaResponseDecision function (active, fresh, allowed class, score, TLP, allowlist, internal match, no existing action, daily cap). Modes: Recommend (default: comment only), Approval (acts when a user adds the approval tag; the approver is recorded), Auto (acts on incident creation). DryRun is on by default: nothing is created in Defender for Endpo

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention/Playbooks/Malanta-PreventiveResponse-MDE/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Logic App Connectors

This playbook uses **2** Logic App connectors / built-in actions:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`azuresentinel`](../logic-apps/managed-azuresentinel.md) | Managed | 0 | 6 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 8 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`azuresentinel`](../logic-apps/managed-azuresentinel.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Entities_-_Get_IPs | post | `/entities/ip` | — |
| Entities_-_Get_DNS | post | `/entities/dnsresolution` | — |
| Entities_-_Get_URLs | post | `/entities/url` | — |
| Entities_-_Get_Hosts | post | `/entities/host` | — |
| Post_comment | post | `/Incidents/Comment` | — |
| Add_tag | put | `/Incidents` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Decide_indicator | POST | `@{parameters('LogQueryEndpoint')}` | — |
| Find_existing_MDE_indicator | GET | `@{parameters('MdeApiUrl')}/api/indicators?$filter=@{encodeUriComponent(outputs('Mde_filter'))}` | — |
| Create_MDE_indicator | POST | `@{parameters('MdeApiUrl')}/api/indicators` | — |
| Find_existing_MDE_indicator_auto | GET | `@{parameters('MdeApiUrl')}/api/indicators?$filter=@{encodeUriComponent(outputs('Mde_filter_auto'))}` | — |
| Create_MDE_indicator_auto | POST | `@{parameters('MdeApiUrl')}/api/indicators` | — |
| Active_actions | POST | `@{parameters('LogQueryEndpoint')}` | — |
| Delete_MDE_indicator | DELETE | `@{parameters('MdeApiUrl')}/api/indicators/@{encodeUriComponent(string(items('For_each_rollback')?[1]))}` | — |
| Write_audit | POST | `@{parameters('AuditEndpoint')}` | — |

</details>

## Additional Documentation

> 📄 *Source: [Malanta-PreventiveResponse-MDE/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention/Playbooks/Malanta-PreventiveResponse-MDE/readme.md)*

Decides, for each domain and public IP address in an incident (up to `MaxIndicators`, default 5, domains first), whether Malanta intelligence justifies a preventive Microsoft Defender for Endpoint indicator. Where allowed, it creates one. It doesn't call the Malanta API: the decision uses the intelligence already in the workspace.

## Decision
The `MalantaResponseDecision` function (part of this solution) runs in the workspace through the Log Analytics query API. It returns **act** only when every check passes:
- the indicator is active (not withdrawn by Malanta, revoked or deleted);
- Malanta observed it within `MaxAgeDays` (default 30);
- its class is allowed (default IOPA; an indicator carrying any allowed class passes, so IOPA+IOC does too);
- its score is at least `MinScore` (default 0.75);
- its TLP is allowed (RED never is);
- it isn't in the `MalantaAllowlist` watchlist;
- a Malanta alert matched it internally in the last 14 days, or the incident itself has a Malanta alert (`RequireInternalMatch`);
- no active action from this playbook exists for it;
- the daily action cap isn't reached.

Every skipped indicator is listed in the comment with its reasons.

## Modes
| Mode | Behavior |
|---|---|
| Recommend (default) | Comments the decisions. No action. An approval tag added in this mode is answered with a comment that it was ignored. |
| Approval | On creation, comments the decisions. When a **user** adds the `Malanta-ApproveBlock` tag, it acts on the indicators marked act and records the approver (taken from the incident update, `incidentUpdates.updatedBy`). Tags added by automation or playbooks are ignored. |
| Auto | Acts on incident creation. |

- **DryRun** is on by default: the comment and audit rows show what would be created, and nothing is created in Defender for Endpoint.
- **Indicators:** created with action `Audit` by default (`Warn` or `Block` by configuration), expiring after 30 days, optionally scoped to device groups (`RbacGroupNames`). A device that contacts the indicator raises a Defender alert with severity `MdeAlertSeverity` (default Medium). The description carries the Malanta evidence and a link to the incident in the Microsoft Defender portal (`DefenderPortalUrl`), or in the Azure portal for incidents not synced with Defender XDR.
- **Rollback:** a user adding `Malanta-RollbackBlock` deletes the Defender for Endpoint indicators this playbook created for the incident's domains and IPs (whichever incident they were created for). The comment lists each delete and whether it succeeded; a failed delete is recorded as `mde-delete-failed`, and that indicator stays active.
- **Audit and tags:** every decision and action is written to `MalantaPlaybookAudit_CL` (a Defender call that fails or times out is recorded as `mde-create-failed` or `mde-delete-failed`, so it neither blocks a later attempt nor counts toward the cap), and the incident is tagged `Malanta-Response-*` (`Recommended`, `DryRun`, `Actioned`, `NoAction`, `RolledBack` or `ApprovalIgnored`).
- The playbook never closes or downgrades an incident.

## Prerequisites
- Microsoft Defender for Endpoint Plan 2 or Microsoft Defender for Business, with **Custom network indicators** turned on (Defender portal -> **Settings** -> **Endpoints** -> **Advanced features**) and network protection in block mode on devices. Without them, domain and IP indicators are created but not enforced.
- The workspace in the playbook's resource group, with the Malanta solution's `MalantaResponseDecision` function.
- No Key Vault: this playbook doesn't use the Malanta API key.

## After deployment
1. As an Application Administrator, Cloud Application Administrator or Privileged Role Administrator (Microsoft Entra roles; a Global Administrator also can), run in Cloud Shell (PowerShell):

   ```powershell
   Invoke-WebRequest -OutFile Grant-MdePermission.ps1 -Uri "https://github.com/Azure/Azure-Sentinel/raw/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention/Playbooks/Malanta-PreventiveResponse-MDE/Grant-MdePermission.ps1"
   ./Grant-MdePermission.ps1 -ResourceGroupName <resource group>
   ```

   It grants the managed identity the Defender for Endpoint `Ti.ReadWrite.All` application permission; the portal has no option for this. `-WhatIf` shows what it would do.
2. In the Microsoft Defender portal, **Settings** -> **Microsoft Sentinel** -> **Playbook permissions**, allow Microsoft Sentinel to run playbooks in this resource group (the setup form does this for you).
3. Create automation rules:
   - one on incident creation (Malanta rules) that runs the playbook;
   - for Approval mode and rollback, one on incident update when a tag is added, also running the playbook.
4. Keep `DryRun` true until the comments show the decisions you expect, then set it to false.

## Limits

*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)

