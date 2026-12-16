# PaloAltoCortexXDR_Audit_Management_CL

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

## Schema (20 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Palo%20Alto%20Cortex%20XDR%5CData%20Connectors%5CCortexXDR_ccp/table_managment.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AuditAssetJSON | dynamic | Audit asset json |
| AuditAssetNames | string | Audit asset names |
| AuditCaseId | int | Audit case id |
| AuditDescription | string | Audit description |
| AuditEntity | string | Audit entity |
| AuditEntitySubtype | string | Audit entity subtype |
| AuditHostName | string | Audit host name |
| AuditId | int | Audit id |
| AuditInsertTime | datetime | Audit insert time |
| AuditOwnerEmail | string | Audit owner email |
| AuditOwnerName | string | Audit owner name |
| AuditReason | string | Audit reason |
| AuditResult | string | Audit result |
| AuditSessionId | int | Audit session id |
| AuditSeverity | string | Audit severity |
| AuditSourceIp | string | Audit source ip |
| AuditUserAgent | string | Audit user agent |
| AuditUserRoles | dynamic | Audit user roles |
| ConnectorName | string | Connector name |
| TimeGenerated | datetime |  |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Palo Alto Cortex XDR (via Codeless Connector Framework)](../connectors/cortexxdrdataconnector.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

