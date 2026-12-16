# PrivaraUnmaskIndicators_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (29 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/PrivaraUnmaskIndicators_CL.json)

| Column Name | Type |
|:------------|:-----|
| BatchId | string |
| CompletedAt | datetime |
| Confidence | real |
| Defanged | string |
| EvidenceSource | string |
| Family | string |
| FamilyConfidence | real |
| FileName | string |
| Host | string |
| HostType | string |
| IndicatorId | string |
| IndicatorType | string |
| IntelKnown | bool |
| IsLive | bool |
| JobId | string |
| Kind | string |
| Label | string |
| LivenessReason | string |
| LivenessState | string |
| Outcome | string |
| PackageName | string |
| Port | int |
| ReportUrl | string |
| SampleSHA256 | string |
| StixId | string |
| StixPattern | string |
| TimeGenerated | datetime |
| Value | string |
| WebUrl | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Privara Unmask](../solutions/privara-unmask.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Privara Unmask](../connectors/privaraunmaskccfdefinition.md) |  |

---

## Content Items Using This Table (9)

### Analytic Rules (5)

**In solution [Privara Unmask](../solutions/privara-unmask.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Privara Unmask - Android malware sample with a recovered C2 seen on a device (ASIM File Event)](../content/privara-unmask-privara-unmask-android-malware-sample-with-a-recovered-c2-seen-on-a-device-asim-file-even-54b7a9ca-c557-41e5-bb59-9e84a3a1b8b4-6d1bb654.md) |  |
| [Privara Unmask - DNS query for a recovered Android C2 domain (ASIM DNS)](../content/privara-unmask-privara-unmask-dns-query-for-a-recovered-android-c2-domain-asim-dns-972c145b-a67d-49e4-adb8-4e75e4659244-8022ec8a.md) |  |
| [Privara Unmask - Network connection to a recovered Android C2 IP address (ASIM Network Session)](../content/privara-unmask-privara-unmask-network-connection-to-a-recovered-android-c2-ip-address-asim-network-sessi-ea1a48ca-9d80-46f8-abd4-e696d3d02a70-60d1ec5b.md) |  |
| [Privara Unmask - New live Android C2 server recovered](../content/privara-unmask-privara-unmask-new-live-android-c2-server-recovered-19fbd69c-6196-4f49-a460-940176c12700-32fb24c5.md) |  |
| [Privara Unmask - Web request to a recovered Android C2 host (ASIM Web Session)](../content/privara-unmask-privara-unmask-web-request-to-a-recovered-android-c2-host-asim-web-session-ce8bf310-7738-4ff2-89dd-a056335c54b8-068ea0ed.md) |  |

### Hunting Queries (3)

**In solution [Privara Unmask](../solutions/privara-unmask.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Privara Unmask - Any contact with recovered Android C2 servers (retro hunt)](../content/privara-unmask-privara-unmask-any-contact-with-recovered-android-c2-servers-retro-hunt-7eefe16d-bf77-43ac-87f6-961b3dbc9f55-e6823b9e.md) |  |
| [Privara Unmask - C2 servers shared by several samples or families](../content/privara-unmask-privara-unmask-c2-servers-shared-by-several-samples-or-families-f99e6fba-bd44-419f-9708-b34a99bcf75e-e52435e6.md) |  |
| [Privara Unmask - Live C2 servers not yet in public threat feeds](../content/privara-unmask-privara-unmask-live-c2-servers-not-yet-in-public-threat-feeds-e42c8376-46b4-47a5-9eff-4af76c010a47-e252f858.md) |  |

### Workbooks (1)

**In solution [Privara Unmask](../solutions/privara-unmask.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PrivaraUnmask](../content/privara-unmask-privaraunmask-3dacf0ab.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

