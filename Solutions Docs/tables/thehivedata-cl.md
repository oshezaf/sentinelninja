# TheHiveData_CL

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

## Schema (36 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/TheHive%5CData%20Connectors%5CCCF/table_TheHiveData.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| Access | dynamic | TheHive access information identifying who may reach the record. |
| AlertSource | string | Originating system or feed identified by the producer of the alert. |
| Assignee | string | TheHive account responsible for handling the record. |
| CreatedAt | long | Time the record was first stored in TheHive, in milliseconds since the Unix epoch. |
| CreatedBy | string | TheHive account that originally added the record. |
| Description | string | Free-form text providing details about the case, task, or alert. |
| ExtraData | dynamic | Additional structured attributes returned with the record outside its core fields. |
| Flag | bool | True when the record is marked for attention in TheHive. |
| Follow | bool | True when the querying account has subscribed to updates for the record. |
| Id | string | Internal identifier assigned by TheHive to the case, task, or alert. |
| Mandatory | bool | True when TheHive marks the task as required for the case workflow. |
| NewDate | long | First entry into the New workflow stage, in milliseconds since the Unix epoch. |
| Number | int | Human-readable case sequence identifier assigned by TheHive. |
| ObjectTitle | string | Short human-readable summary displayed for the case, task, or alert. |
| ObjectType | string | Category of record returned by TheHive, such as a case, task, or alert. |
| ObservableCount | int | Total number of investigation artifacts, such as IP addresses or hashes, associated with the record. |
| PermissibleActionsProtocol | int | Numeric PAP classification indicating what recipients may do with the information. |
| PermissibleActionsProtocolLabel | string | Display text for the classification that limits actions recipients may take. |
| Severity | int | Numeric priority level indicating the seriousness of a case or alert. |
| SeverityLabel | string | Display text for the seriousness of a case or alert, such as High. |
| SourceRef | string | External identifier assigned by the alert producer, interpreted together with the alert source. |
| Stage | string | Broader lifecycle phase associated with the case or alert's current workflow status. |
| StartDate | long | When the case or task began, in milliseconds since the Unix epoch. |
| Status | string | Current workflow state reported by TheHive for this record. |
| Tags | dynamic | Array of classification labels attached to the record for filtering and correlation. |
| TaskGroup | string | Category used to organize this task with related tasks in a case. |
| TaskOrder | int | Numeric position used to display the task relative to other tasks. |
| TheHiveBaseUrl | string | Base URL of the TheHive instance that produced the event. |
| TheHiveCustomFields | dynamic | Structured values for organization-defined attributes attached to the record. |
| TimeGenerated | datetime | UTC timestamp derived from object creation, falling back to the last update and then the time the transform runs. |
| TimeToDetect | int | TheHive KPI for elapsed time from the original event to first entry into the New stage. |
| TrafficLightProtocol | int | Numeric TLP classification controlling how widely the information may be shared. |
| TrafficLightProtocolLabel | string | Display text for the record's information-sharing classification, such as AMBER. |
| UpdatedAt | long | Time of the most recent record modification, in milliseconds since the Unix epoch. |
| UpdatedBy | string | TheHive account that most recently modified the record. |
| UserPermissions | dynamic | Permissions returned for the querying account on this record. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [TheHive](../solutions/thehive.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [TheHive (via Codeless Connector Framework)](../connectors/thehiveconnector.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

