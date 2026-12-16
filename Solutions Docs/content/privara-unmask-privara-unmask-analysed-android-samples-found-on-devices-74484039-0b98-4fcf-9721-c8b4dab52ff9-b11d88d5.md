# Privara Unmask - Analysed Android samples found on devices

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Lists devices on which a file with the SHA-256 of an Android sample you analysed with Privara Unmask appeared during the hunting time range, with the analysis outcome (live C2, dead C2 or no C2 found). Samples analysed in the last 180 days are included.

| Attribute | Value |
|:----------|:------|
| **Type** | Hunting Query |
| **Solution** | [Privara Unmask](../solutions/privara-unmask.md) |
| **ID** | `74484039-0b98-4fcf-9721-c8b4dab52ff9` |
| **Tactics** | Execution |
| **Techniques** | T1204 |
| **Required Connectors** | [PrivaraUnmaskCCFDefinition](../connectors/privaraunmaskccfdefinition.md), [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Privara%20Unmask/Hunting%20Queries/PrivaraUnmask_SampleOnDevices.yaml) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Tables Used

This content item queries data from the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`PrivaraUnmaskJobs_CL`](../tables/privaraunmaskjobs-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Hunting Queries](hunting-queries.md) · [Back to Privara Unmask](../solutions/privara-unmask.md)

