# Rubrik Quarantine Files

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This playbook is an HTTP Request-triggered child playbook that quarantines a batch of files reported by a Rubrik Security Cloud DSPM violation. It is called by the RubrikDSPMViolationRemediation playbook with the whole files array in a single call and iterates internally, so it runs once per incident instead of once per file. It branches on objectType into three paths: ONEDRIVE files are quarantined via Microsoft Graph (the analyst is asked once per run for a share link to a single destination q

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [RubrikSecurityCloud](../solutions/rubriksecuritycloud.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/RubrikSecurityCloud/Playbooks/RubrikQuarantineFiles/azuredeploy.json) |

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
| [`keyvault`](../logic-apps/managed-keyvault.md) | Managed | 1 | 2 |
| [`teams`](../logic-apps/managed-teams.md) | Managed | 1 | 0 |
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 15 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`keyvault`](../logic-apps/managed-keyvault.md) (Managed)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_Graph_Client_Id | get | `/secrets/@{encodeURIComponent('Graph-App-ClientId')}/value` | — |
| Get_Graph_Client_Secret | get | `/secrets/@{encodeURIComponent('Graph-App-ClientSecret')}/value` | — |

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Get_Graph_Token | POST | `[uri(environment().authentication.loginEndpoint, format('{0}/oauth2/v2.0/token', parameters('TenantId')))]` | — |
| Resolve_quarantine_share_link | GET | `@{variables('Graph_Base_URL')}/v1.0/shares/u!@{replace(replace(replace(trim(base64(variables('Quarantine_Share_Link'))), '=', ''), '/', '_'), '+', '-')}/driveItem` | — |
| Batch_get_site_by_url | GET | `@{variables('Graph_Base_URL')}/v1.0/sites/@{first(split(replace(replace(trim(coalesce(first(coalesce(triggerBody()?['files'], json('[]')))?['siteUrl'], '')), 'https://', ''), 'http://', ''), '/'))}:@{if(greater(length(split(replace(replace(trim(coalesce(first(coalesce(triggerBody()?['files'], json('[]')))?['siteUrl'], '')), 'https://', ''), 'http://', ''), '/')), 1), join(createArray('', join(skip(split(replace(replace(trim(coalesce(first(coalesce(triggerBody()?['files'], json('[]')))?['siteUrl'], '')), 'https://', ''), 'http://', ''), '/'), 1), '/')), '/'), '')}` | — |
| Batch_get_site_drives | GET | `@{variables('Graph_Base_URL')}/v1.0/sites/@{encodeURIComponent(coalesce(body('Batch_get_site_by_url')?['id'], ''))}/drives` | — |
| Get_user_drive | GET | `@{variables('Graph_Base_URL')}/v1.0/users/@{encodeURIComponent(trim(items('For_each_file')?['driveOwnerUpn']))}/drive` | — |
| Get_item_by_path | GET | `@{variables('Graph_Base_URL')}/v1.0/drives/@{encodeURIComponent(variables('Target_Drive_Id'))}/root:/@{replace(encodeURIComponent(variables('Item_Path_Final')), '%2F', '/')}` | — |
| Copy_to_quarantine | POST | `@{variables('Graph_Base_URL')}/v1.0/drives/@{encodeURIComponent(variables('Matched_Resource')?['parentReference']?['driveId'])}/items/@{encodeURIComponent(variables('Matched_Resource')?['id'])}/copy?@{concat('@', 'microsoft.graph.conflictBehavior')}=rename` | — |
| Get_copy_status | GET | `@{outputs('Copy_to_quarantine')?['headers']?['Location']}` | — |
| Get_quarantine_item | GET | `@{variables('Graph_Base_URL')}/v1.0/drives/@{encodeURIComponent(variables('Quarantine_Drive_Id'))}/items/@{encodeURIComponent(body('Get_copy_status')?['resourceId'])}` | — |
| Delete_source_file | DELETE | `@{variables('Graph_Base_URL')}/v1.0/drives/@{encodeURIComponent(variables('Matched_Resource')?['parentReference']?['driveId'])}/items/@{encodeURIComponent(variables('Matched_Resource')?['id'])}` | — |
| Get_MDE_Token | POST | `[uri(environment().authentication.loginEndpoint, format('{0}/oauth2/v2.0/token', parameters('TenantId')))]` | — |
| Get_MDE_Machine | GET | `@{variables('MDE_Base_URL')}/api/machines?$filter=computerDnsName eq '@{replace(coalesce(items('For_each_ntfs_file')?['physicalHost'], ''), '''', '''''')}'` | — |
| Run_advanced_hunting_for_sha1 | POST | `@{variables('MDE_Base_URL')}/api/advancedqueries/run` | — |
| Create_stop_and_quarantine | POST | `@{variables('MDE_Base_URL')}/api/machines/@{encodeURIComponent(variables('MDE_Machine_Id'))}/StopAndQuarantineFile` | — |
| Get_action_status | GET | `@{variables('MDE_Base_URL')}/api/machineactions/@{encodeURIComponent(variables('MDE_Action_Id'))}` | — |

</details>

## Additional Documentation

> 📄 *Source: [RubrikQuarantineFiles/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/RubrikSecurityCloud/Playbooks/RubrikQuarantineFiles/readme.md)*

## Summary

This is a child (HTTP Request-triggered) playbook that quarantines a batch of files reported in a Rubrik DSPM violation. The caller (RubrikDSPMViolationRemediation) passes the whole files array in a single call, and this playbook iterates internally and routes on `objectType`: OneDrive / SharePoint files are moved to a quarantine folder via Microsoft Graph, and Windows file-share (NTFS) files are quarantined on their host via Microsoft Defender for Endpoint. It returns a per-file result set to the caller.

Template version: **3.2.0** (`hidden-SentinelTemplateVersion`).

### Request and response contract

The caller sends the whole batch in one call:

```json
{
  "objectType": "O365_ONEDRIVE",
  "files": [
    {
      "filename":      "OrgwideFile.json",
      "filePath":      "/Documents/CrestTesting/OrgwideFile.json",
      "nativePath":    "/Documents/CrestTesting/OrgwideFile.json",
      "directory":     "/Documents/CrestTesting",
      "ownerUpn":      "admin@contoso.com",
      "objectType":    "O365",
      "physicalHost":  "fileserver01.contoso.com",
      "driveOwnerUpn": "alex.carter@contoso.com",
      "siteUrl":       "https://contoso.sharepoint.com/sites/Finance"
    }
  ]
}
```

The response carries the overall status, the per-file results and a top-level error summary:

```json
{
  "status": "success",
  "results": [
    { "filename": "OrgwideFile.json", "status": "Success",
      "newLocation": "https://contoso.sharepoint.com/.../Quarantine/OrgwideFile.json",
      "error": "" }
  ],
  "error": ""
}
```

`status` is `success` only when no per-file result is `Failed`. The caller uses exactly this value to decide whether the violation may be marked `REMEDIATED`.

### Routing on objectType

`objectType` is taken from the request body, falling back to the first file's own `objectType`, and is upper-cased before matching. Raw RSC object types are accepted directly — there is no need for the caller to normalise them:

| Routed to | Matches |
|-----------|---------|
| OneDrive / SharePoint (Graph) | anything containing `ONEDRIVE`, plus `O365_SITE`, `O365_ONEDRIVE`, `O365_MAILBOX`, `O365_SHAREPOINT_DRIVE` |
| NTFS (Defender for Endpoint) | anything containing `WINDOWS_FILESET`, `WINDOWS_FILESHARE` or `NTFS` |
| Unsupported | anything else — reported as an unknown object type, nothing is modified |

### How O365 files are located (v3.2.0)

Each O365 file is resolved **directly by drive and path** — never by a tenant-wide search:

1. The target drive comes from the RSC snappable identity supplied by the caller:
   * `driveOwnerUpn` (from `O365Onedrive.userPrincipalName`) -> `GET /v1.0/users/{upn}/drive`
   * `siteUrl` (from `O365Site.url`) -> `GET /v1.0/sites/{host}:{path}` -> `GET /v1.0/sites/{siteId}/drives`
2. The item comes from `filePath` (RSC `nativePath`). RSC may prefix this with the
   document-library name (e.g. `/Documents/CrestTesting/report.csv`), but Graph's
   `root:` **is** that library — so the playbook strips a leading segment matching the
   resolved drive's own `name` before the lookup:
   `GET /v1.0/drives/{driveId}/root:/{path}`

   The strip uses the actual drive name, so it works for any library name, is a no-op
   for unprefixed paths, and will not remove a genuine folder that merely looks similar.

Backslashes in `filePath` are normalised to forward slashes and any leading slash is removed before the lookup.

#### Sites with multiple document libraries

A SharePoint site can host more than the default `Documents` library, and the library
can vary **file by file within a single violation** (e.g. one violation containing both
`/Documents/report.csv` and `/TestLibrary2/hr-records.csv`).

The playbook therefore enumerates **all** libraries for the site once per file batch via
`GET /v1.0/sites/{siteId}/drives`, then for each file matches the leading segment of
`filePath` against each library's `name` — and, as a fallback, the last segment of its
`webUrl` (these differ for renamed libraries, e.g. display name `Documents` vs URL
segment `Shared Documents`). The matched library supplies the `driveId` used for the
lookup, and the leading segment is then stripped from the path.

If no library matches the leading segment, the playbook falls back to the site's default
library and treats the whole path as drive-relative — the original behavior, which is
correct for single-library sites and for paths that carry no library prefix.

This is a per-file match against one already-fetched list, not a per-library probe: there
is exactly one extra-cost-free Graph call per site (`/drives` replaces `/drive`), and no
retry loop. The quarantine folder and the moved copy are created in the **same** library
as the source file, because every downstream call derives its drive from the resolved
item's own `parentReference.driveId`.

If the file cannot be resolved at that exact drive and path, it is reported as `Failed` and **nothing is

*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to RubrikSecurityCloud](../solutions/rubriksecuritycloud.md)

