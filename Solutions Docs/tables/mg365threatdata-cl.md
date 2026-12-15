# MG365ThreatData_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (28 columns)

**Source:** [Data Collection Rule definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/MailGuard%20365/Data%20Connectors/MailGuard365_ccf/MailGuard365_DCR.json)

| Column Name | Type |
|:------------|:-----|
| Action | string |
| Attachments | dynamic |
| Category | string |
| CcHeader | string |
| CustomerTenantId | string |
| Email | string |
| ForefrontAntiSpam | string |
| HasAttachment | boolean |
| HasImage | boolean |
| HeaderMessageId | string |
| IsInBlackList | boolean |
| IsInWhiteList | boolean |
| MessageDate | datetime |
| MessageId | string |
| MessageSize | real |
| MicrosoftAntiSpam | string |
| OriginCountry | string |
| ReceivedDateTime | long |
| ReceivedHeaders | dynamic |
| Recipients | dynamic |
| Score | real |
| Sender | dynamic |
| SenderHeader | string |
| Subject | string |
| TimeGenerated | datetime |
| ToHeader | string |
| UserId | string |
| Virus | boolean |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [MailGuard 365](../solutions/mailguard-365.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [MailGuard 365 Connector (Push)](../connectors/mailguard365.md) |  |

---

## Content Items Using This Table (4)

### Hunting Queries (3)

**In solution [MailGuard 365](../solutions/mailguard-365.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [MailGuard 365 - High Confidence Threats](../content/mailguard-365-mailguard-365-high-confidence-threats-5e3aa1a5-5b69-421e-a3ac-32b04cb10353-07810d8b.md) |  |
| [MailGuard 365 - Malware Threats](../content/mailguard-365-mailguard-365-malware-threats-daaae6ad-1fd0-4efa-b571-116689e67a20-d7393225.md) |  |
| [MailGuard 365 - Phishing Threats](../content/mailguard-365-mailguard-365-phishing-threats-ee15ed10-d355-474e-b8ad-a8bbb76f6d38-26ed447a.md) |  |

### Workbooks (1)

**In solution [MailGuard 365](../solutions/mailguard-365.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MailGuard365Dashboard](../content/mailguard-365-mailguard365dashboard-efc0fa81.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

