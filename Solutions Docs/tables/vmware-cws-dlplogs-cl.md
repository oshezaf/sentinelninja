# VMware_CWS_DLPLogs_CL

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

## Schema (20 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/VMware_CWS_DLPLogs_CL.json)

| Column Name | Type |
|:------------|:-----|
| action | string |
| alerted | string |
| ccl | dynamic |
| domain | string |
| dstUrl | string |
| eventId | string |
| eventTime | datetime |
| filename | string |
| fileType | string |
| protocol | string |
| requestType | string |
| ruleId | string |
| ruleName | string |
| sha256 | string |
| srcUrl | string |
| status | string |
| streamName | string |
| TimeGenerated | datetime |
| userId | string |
| userInput | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [VMware SASE](../solutions/vmware-sase.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [VMware SD-WAN and SASE Connector](../connectors/vmwaresdwan.md) |  |

---

## Content Items Using This Table (1)

### Analytic Rules (1)

**In solution [VMware SASE](../solutions/vmware-sase.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [VMware Cloud Web Security - Data Loss Prevention Violation](../content/vmware-sase-vmware-cloud-web-security-data-loss-prevention-violation-d811ef72-66b9-43a3-ba29-cd9e4bf75b74-2c6b5792.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

