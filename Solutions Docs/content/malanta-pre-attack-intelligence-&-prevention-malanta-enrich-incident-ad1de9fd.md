# Malanta - Enrich incident

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Adds Malanta context to a Microsoft Sentinel incident, from the live Malanta API: for each IP, domain, URL host and host FQDN (up to 20, de-duplicated), the verdict, score band, IOPA/IOC classes, first and last observed times and source-provided attribution; the infrastructure clusters it belongs to (type, confidence, status, actor names, members) and which other members your DNS, network, web and Defender for Endpoint data shows contact with; and, for domains, the latest DNS records, WHOIS regi

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention/Playbooks/Malanta-EnrichIncident/azuredeploy.json) |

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
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 14 |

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
| Get_Malanta_API_key | GET | `@{parameters('KeyVaultSecretAddress')}` | — |
| Already_enriched | POST | `@{parameters('LogQueryEndpoint')}` | — |
| IP_reputation | GET | `@{parameters('MalantaBaseUrl')}/ips/@{encodeUriComponent(items('For_each_entity')?['value'])}/reputation` | — |
| Domain_reputation | GET | `@{parameters('MalantaBaseUrl')}/domains/@{encodeUriComponent(variables('LookupName'))}/reputation` | — |
| Clusters_call | GET | `@{parameters('MalantaBaseUrl')}/clusters?indicator=@{encodeUriComponent(variables('LookupName'))}` | — |
| Sightings_query | POST | `@{parameters('LogQueryEndpoint')}` | — |
| DNS_call | GET | `@{parameters('MalantaBaseUrl')}/domains/@{encodeUriComponent(variables('LookupName'))}/dns-records` | — |
| Whois_call | GET | `@{parameters('MalantaBaseUrl')}/domains/@{encodeUriComponent(variables('LookupName'))}/whois` | — |
| Certificates_call | GET | `@{parameters('MalantaBaseUrl')}/domains/@{encodeUriComponent(variables('LookupName'))}/certificates?history=true&limit=1` | — |
| Cohosted_call | GET | `@{parameters('MalantaBaseUrl')}/domains/@{encodeUriComponent(variables('LookupName'))}/co-hosted-domains?limit=100` | — |
| Cohosted_reputation | POST | `@{parameters('MalantaBaseUrl')}/domains/reputation` | — |
| Repos_call | GET | `@{parameters('MalantaBaseUrl')}/domains/@{encodeUriComponent(variables('LookupName'))}/code-repos?include_evidence=false&limit=20` | — |
| Repos_reputation | POST | `@{parameters('MalantaBaseUrl')}/code-repos/reputation` | — |
| Write_audit | POST | `@{parameters('AuditEndpoint')}` | — |

</details>

## Additional Documentation

> 📄 *Source: [Malanta-EnrichIncident/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Malanta%20Pre-Attack%20Intelligence%20%26%20Prevention/Playbooks/Malanta-EnrichIncident/readme.md)*

Adds Malanta context to a Microsoft Sentinel incident, in one comment per run.

For each domain, URL host and public IP address in the incident (up to `MaxEntities`, default 20, de-duplicated, domains first), the comment shows, from the live Malanta API:
- **Verdict:** verdict and score band, IOPA/IOC classes, first observed, last observed and last classified times, and source-provided attribution (Malanta `apt_names`).
- **Clusters** (up to 3; infrastructure groupings, not actors): type, class, confidence, status, member count, actor names, and the first members with their classes (`MaxClusterMembers`, default 5). IP addresses have clusters too.
- **Seen in your environment:** which other members of those clusters appear in your DNS (ASIM), web and network sessions (ASIM) and Defender for Endpoint network events in the last `SightingDays` days (default 14; 0 turns it off), with the number of hosts and the last date.
- For domains (`IncludeInfrastructure`, on by default):
  - **DNS:** Malanta's latest A, AAAA, CNAME, NS and MX records, with the date last seen.
  - **WHOIS:** registration date, expiry, registrar and name servers. Registrant contacts are never shown.
  - **Certificate:** the latest certificate Malanta observed (subject, issuer, validity, number of SAN names, self-signed, SHA-256 fingerprint), marked if expired. The SHA-256 fingerprint can be searched in public Certificate Transparency logs and in Malanta's API.
  - **Co-hosted domains:** how many domains share the domain's IP addresses, and how many of the first 100 Malanta flags, with examples.
- **Malicious code repositories** (`IncludeCodeRepos`, on by default): public repositories that contain the domain and that Malanta's repository verdict flags as malicious. Repositories that merely mention the domain (for example blocklists) are counted but not listed.

Each section says "n/a (HTTP ...)" when a lookup fails, and the comment ends with the time of the lookup. The same details are written to `MalantaPlaybookAudit_CL` (`Detail`) for the workbook and hunting.
- **Subdomains:** Malanta answers for registrable domains. When a subdomain is rejected, the playbook strips one label at a time (up to four) and labels the result as an apex-level verdict.
- **UNKNOWN** is shown as "not flagged by Malanta", never as benign.
- **Re-runs:** entities already enriched for the incident are skipped (from `MalantaPlaybookAudit_CL`), so re-runs don't repeat comments; a lookup that failed is tried again on the next run.
- **What leaves your tenant:** only domains and public IP addresses. Private, loopback, link-local and carrier-grade NAT addresses and single-label names are never sent to Malanta, and neither are your machines' host names unless you turn on `IncludeHostNames`.
- **Run history:** the Malanta API key never appears in it, but the lookup results the playbook copies into its comment, variables and audit rows do. They are Malanta intelligence (TLP:AMBER): give access to the playbook's run history as you would to the incidents.
- The comment starts with a TLP banner and is capped at 30,000 characters.
- The playbook tags the incident `Malanta-Enriched` and never closes or downgrades an incident.
- **Malanta API calls per domain:** up to 9 read-only calls (reputation, clusters, DNS records, WHOIS, certificates, co-hosted domains, code repositories, and two batch reputation checks), plus up to 4 more reputation lookups when a subdomain is reduced to its registrable domain; about 10-25 seconds per domain.

## Audit record (`MalantaPlaybookAudit_CL`, `Action == "enrich"`)

One row per entity and run. `Result` is the Malanta verdict (or `HTTP <code>` when the lookup failed); `Detail` holds:

| Field | Meaning |
|---|---|
| `lookupName` | The name looked up: the entity itself, or the registrable domain of a host name |
| `status` | HTTP status of the reputation lookup |
| `tlp` | The playbook's `TlpLevel` (for example `AMBER`): the handling level for this record and anything copied from it |
| `scoreBand`, `labels` | Malanta score band and classes (IOPA, IOC) |
| `clusters` | Up to 3 clusters: `id`, `type`, `class`, `confidenceBand`, `members` (count), `actors` (source-provided actor names), `membersShown` (the listed members: `value`, `labels`) |
| `seenMembers` | Other members of those clusters seen in your logs: one `[member, hosts, sources, lastSeen]` entry each (`sources` like `DNS/Defender`, `lastSeen` as yyyy-MM-dd) |
| `seenStatus` | The search behind `seenMembers`: `ok` (ran; an empty list means none seen), `failed` (the query failed), `not run` (no other members, or `SightingDays` is 0) |
| `dnsRecords` | Malanta's latest A, AAAA, CNAME, NS and MX records, as `TYPE value` |
| `registeredAt` | WHOIS registration date |

*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)

