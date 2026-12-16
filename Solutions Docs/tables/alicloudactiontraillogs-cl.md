# AliCloudActionTrailLogs_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Parsers](#parsers-using-this-table)

## Schema (27 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Alibaba%20Cloud%20ActionTrail%5CData%20Connectors%5CAliCloudCloudTrailConnector_CCP/AliCloudActionTrail_table.json)

| Column Name | Type |
|:------------|:-----|
| acsRegion | string |
| additionalEventData | dynamic |
| apiVersion | string |
| errorCode | string |
| errorMessage | string |
| eventAttributes | dynamic |
| eventCategory | string |
| eventId | string |
| eventName | string |
| eventRW | string |
| eventSource | string |
| eventTime | string |
| eventType | string |
| eventVersion | string |
| isGlobal | bool |
| referencedResources | dynamic |
| requestId | string |
| requestParameterJson | string |
| requestParameters | dynamic |
| resourceName | string |
| resourceType | string |
| responseElements | dynamic |
| serviceName | string |
| sourceIpAddress | string |
| TimeGenerated | datetime |
| userAgent | string |
| userIdentity | dynamic |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Alibaba Cloud ActionTrail](../solutions/alibaba-cloud-actiontrail.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Alibaba Cloud ActionTrail (via Codeless Connector Framework)](../connectors/alicloudactiontrailccpdefinition.md) |  |

---

## Parsers Using This Table (3)

### ASIM Parsers (3)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAuditEventAlibabaCloudActionTrail](../asim/asimauditeventalibabacloudactiontrail.md) | AuditEvent | Alibaba Cloud ActionTrail |  |
| [ASimAuthenticationAlibabaCloudActionTrail](../asim/asimauthenticationalibabacloudactiontrail.md) | Authentication | Alibaba Cloud ActionTrail |  |
| [ASimUserManagementAlibabaCloudActionTrail](../asim/asimusermanagementalibabacloudactiontrail.md) | UserManagement | Alibaba Cloud ActionTrail |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

