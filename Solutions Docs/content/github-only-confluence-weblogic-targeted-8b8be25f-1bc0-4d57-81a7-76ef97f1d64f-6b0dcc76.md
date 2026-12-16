# confluence-weblogic-targeted

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This query was originally published in the threat analytics report, Confluence and WebLogic abuse. 2019 has seen several seemingly related campaigns targeting Atlassian Confluence Server and Oracle WebLogic Server. Although these campaigns use different implants and delivery methods, they consistently use the same infrastructure, and exploit the same vulnerabilities. The campaigns have specifically targeted: 1. CVE-2019-3396 - Software update 2. CVE-2019-2725 - Software update The following quer

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | GitHub Only |
| **ID** | `8b8be25f-1bc0-4d57-81a7-76ef97f1d64f` |
| **Tactics** | Vulnerability |
| **Required Connectors** | [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Hunting Queries/Microsoft%20365%20Defender/Campaigns/confluence-weblogic-targeted.yaml) |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`DeviceProcessEvents`](../tables/deviceprocessevents.md) | `InitiatingProcessCommandLine contains "//confluence"`<br>`InitiatingProcessFileName == "beasvc.exe"`<br>`InitiatingProcessParentFileName == "beasvc.exe"`<br>`ProcessCommandLine !contains "ApplicationNo"`<br>`ProcessCommandLine !contains "Cosmos"`<br>`ProcessCommandLine !contains "CustomerGroup"`<br>`ProcessCommandLine !contains "Unrestricted"`<br>`ProcessCommandLine !startswith "POWERSHELL.EXE  -C \"`<br>`ProcessCommandLine contains "$"`<br>`ProcessCommandLine contains "-e"`<br>`ProcessCommandLine contains "-split"`<br>`ProcessCommandLine contains ">"`<br>`ProcessCommandLine contains "@echo"`<br>`ProcessCommandLine contains "encodedcommand"`<br>`ProcessCommandLine contains "wget"` | ✓ | ✗ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Hunting Queries](hunting-queries.md)

