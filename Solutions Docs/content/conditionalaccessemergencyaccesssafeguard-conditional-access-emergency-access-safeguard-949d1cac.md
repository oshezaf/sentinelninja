# Conditional Access Emergency Access Safeguard

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Runs daily and checks every Microsoft Entra Conditional Access policy. If either of the two designated emergency access (break-glass) accounts is not excluded from a policy, the playbook adds the missing exclusion through Microsoft Graph, re-reads the policy to verify the change, and emails a verified or failed result to the designated recipient.

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [ConditionalAccessEmergencyAccessSafeguard](../solutions/conditionalaccessemergencyaccesssafeguard.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ConditionalAccessEmergencyAccessSafeguard/Playbooks/CA-EmergencyAccessSafeguard/azuredeploy.json) |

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
| [`office365`](../logic-apps/managed-office365.md) | Managed | 1 | 2 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 3 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`office365`](../logic-apps/managed-office365.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Send_an_email_(V2) | post | `/v2/Mail` | — |
| Send_an_email_(V2)_1 | post | `/v2/Mail` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| HTTP | GET | `@{parameters('GraphEndpoint')}/v1.0/identity/conditionalAccess/policies` | — |
| HTTP_1 | PATCH | `@concat(parameters('GraphEndpoint'),'/v1.0/identity/conditionalAccess/policies/',items('For_each')?['id'])` | — |
| HTTP_2 | GET | `@concat(parameters('GraphEndpoint'),'/v1.0/identity/conditionalAccess/policies/',items('For_each')?['id'])` | — |

</details>

## Additional Documentation

> 📄 *Source: [CA-EmergencyAccessSafeguard/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ConditionalAccessEmergencyAccessSafeguard/Playbooks/CA-EmergencyAccessSafeguard/readme.md)*

# CA-EmergencyAccessSafeguard

## Summary

This playbook runs once a day and checks every Microsoft Entra Conditional Access policy. If either of your two emergency access (break-glass) accounts is not excluded from a policy, the playbook:

1. Adds the missing exclusion through Microsoft Graph.
2. Waits 15 seconds and re-reads the policy to confirm the change.
3. Emails a **remediation verified** or **remediation verification failed** message to the recipient you choose.

Policies that already exclude both accounts are left unchanged.

## Prerequisites

1. Two emergency access accounts in Microsoft Entra ID, and the object ID of each.
2. A mailbox to receive notifications.
3. Permission to grant Microsoft Graph application permissions to a managed identity (Privileged Role Administrator or Global Administrator).

## Deployment

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FConditionalAccessEmergencyAccessSafeguard%2FPlaybooks%2FCA-EmergencyAccessSafeguard%2Fazuredeploy.json)
[![Deploy to Azure Gov](https://aka.ms/deploytoazuregovbutton)](https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FAzure-Sentinel%2Fmaster%2FSolutions%2FConditionalAccessEmergencyAccessSafeguard%2FPlaybooks%2FCA-EmergencyAccessSafeguard%2Fazuredeploy.json)

| Parameter | Description |
|---|---|
| PlaybookName | Name of the Logic App. |
| BreakGlassAccountId1 | Object ID of the first emergency access account. |
| BreakGlassAccountId2 | Object ID of the second emergency access account. |
| NotificationEmail | Email address that receives results. |
| GraphEndpoint | `https://graph.microsoft.com` (Commercial/GCC), `https://graph.microsoft.us` (GCC High) or `https://dod-graph.microsoft.us` (DoD). |

## Post-deployment

1. **Grant Graph permissions to the managed identity.** Assign `Policy.Read.All` and `Policy.ReadWrite.ConditionalAccess` (application permissions) to the playbook's system-assigned managed identity. Example:

```powershell
Connect-MgGraph -Scopes "AppRoleAssignment.ReadWrite.All","Application.Read.All"
$mi    = Get-MgServicePrincipal -Filter "displayName eq '<PlaybookName>'"
$graph = Get-MgServicePrincipal -Filter "appId eq '00000003-0000-0000-c000-000000000000'"
foreach ($perm in "Policy.Read.All","Policy.ReadWrite.ConditionalAccess") {
  $role = $graph.AppRoles | Where-Object { $_.Value -eq $perm }
  New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $mi.Id -PrincipalId $mi.Id -ResourceId $graph.Id -AppRoleId $role.Id
}
```

2. **Authorize the Office 365 connection.** Open the `Office365-<PlaybookName>` API connection, select **Edit API connection**, select **Authorize**, sign in and save.

3. **Test safely.** Remove one emergency access exclusion from a Report-only or disabled test policy, run the playbook manually, and confirm the exclusion is restored and the verification email arrives.

## Considerations

- The playbook updates **every** Conditional Access policy that is missing either exclusion, including Report-only and disabled policies. Review your policies before enabling it in production.
- If you have a policy that deliberately targets your emergency access accounts (for example, to require phishing-resistant MFA for them), this playbook will add the exclusion to that policy too. Review those policies and adjust before deploying.
- Policies are read from a single Graph page. Very large tenants may need paging support.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to ConditionalAccessEmergencyAccessSafeguard](../solutions/conditionalaccessemergencyaccesssafeguard.md)

