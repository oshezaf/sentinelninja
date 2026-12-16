# ZPA_CL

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
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (8 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/ZPA_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ItemId | string |
| _ResourceId | string |
| Computer | string |
| Message | string |
| SourceSystem | string |
| TenantId | string |
| TimeGenerated | datetime |
| Type | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (2)

This table is used by the following solutions:

- [CustomLogsAma](../solutions/customlogsama.md)
- [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Custom logs via AMA](../connectors/customlogsviaama.md) |  |
| [[Deprecated] Zscaler Private Access](../connectors/zscalerprivateaccess.md) |  |

---

## Content Items Using This Table (32)

### Analytic Rules (10)

**In solution [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Zscaler - Connections by dormant user](../content/zscaler-private-access-zpa-zscaler-connections-by-dormant-user-66bc77ee-3e45-11ec-9bbc-0242ac130002-f761f156.md) |  |
| [Zscaler - Forbidden countries](../content/zscaler-private-access-zpa-zscaler-forbidden-countries-b3d112b4-3e1e-11ec-9bbc-0242ac130002-e3dd2b4c.md) |  |
| [Zscaler - Shared ZPA session](../content/zscaler-private-access-zpa-zscaler-shared-zpa-session-40a98355-0e52-479f-8c91-4ab659cba878-34f5ac2f.md) |  |
| [Zscaler - Unexpected ZPA session duration](../content/zscaler-private-access-zpa-zscaler-unexpected-zpa-session-duration-e07846e0-43ad-11ec-81d3-0242ac130003-e4bc983b.md) |  |
| [Zscaler - Unexpected event count of rejects by policy](../content/zscaler-private-access-zpa-zscaler-unexpected-event-count-of-rejects-by-policy-593e3e2a-43ce-11ec-81d3-0242ac130003-671436d7.md) |  |
| [Zscaler - Unexpected update operation](../content/zscaler-private-access-zpa-zscaler-unexpected-update-operation-672e2846-4226-11ec-81d3-0242ac130003-ca8c0527.md) |  |
| [Zscaler - ZPA connections by new user](../content/zscaler-private-access-zpa-zscaler-zpa-connections-by-new-user-236a7ec1-0120-40f2-a157-c1a72dde8bcb-6ed3d7b4.md) |  |
| [Zscaler - ZPA connections from new IP](../content/zscaler-private-access-zpa-zscaler-zpa-connections-from-new-ip-24f0779d-3927-403a-aac1-cc8791653606-b6a233fe.md) |  |
| [Zscaler - ZPA connections from new country](../content/zscaler-private-access-zpa-zscaler-zpa-connections-from-new-country-c4902121-7a7e-44d1-810b-88d26db622ff-6623ecbd.md) |  |
| [Zscaler - ZPA connections outside operational hours](../content/zscaler-private-access-zpa-zscaler-zpa-connections-outside-operational-hours-2859ad22-46c8-4cc7-ad7b-80ce0cba0af3-55a9e7fc.md) |  |

### Defender Custom Detections (10)

**In solution [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Zscaler - Connections by dormant user](../content/zscaler-private-access-zpa-zscaler-connections-by-dormant-user-xdr-66bc77ee-3e45-11ec-9bbc-0242ac130002-b1da6fbd.md) |  |
| [Zscaler - Forbidden countries](../content/zscaler-private-access-zpa-zscaler-forbidden-countries-xdr-b3d112b4-3e1e-11ec-9bbc-0242ac130002-b0b4fe89.md) |  |
| [Zscaler - Shared ZPA session](../content/zscaler-private-access-zpa-zscaler-shared-zpa-session-xdr-40a98355-0e52-479f-8c91-4ab659cba878-6c0dc361.md) |  |
| [Zscaler - Unexpected ZPA session duration](../content/zscaler-private-access-zpa-zscaler-unexpected-zpa-session-duration-xdr-e07846e0-43ad-11ec-81d3-0242ac130003-9c5e009c.md) |  |
| [Zscaler - Unexpected event count of rejects by policy](../content/zscaler-private-access-zpa-zscaler-unexpected-event-count-of-rejects-by-policy-xdr-593e3e2a-43ce-11ec-81d3-0242ac130003-61fcd403.md) |  |
| [Zscaler - Unexpected update operation](../content/zscaler-private-access-zpa-zscaler-unexpected-update-operation-xdr-672e2846-4226-11ec-81d3-0242ac130003-ab107fcf.md) |  |
| [Zscaler - ZPA connections by new user](../content/zscaler-private-access-zpa-zscaler-zpa-connections-by-new-user-xdr-236a7ec1-0120-40f2-a157-c1a72dde8bcb-17057932.md) |  |
| [Zscaler - ZPA connections from new IP](../content/zscaler-private-access-zpa-zscaler-zpa-connections-from-new-ip-xdr-24f0779d-3927-403a-aac1-cc8791653606-432c1b45.md) |  |
| [Zscaler - ZPA connections from new country](../content/zscaler-private-access-zpa-zscaler-zpa-connections-from-new-country-xdr-c4902121-7a7e-44d1-810b-88d26db622ff-a97b9b0c.md) |  |
| [Zscaler - ZPA connections outside operational hours](../content/zscaler-private-access-zpa-zscaler-zpa-connections-outside-operational-hours-xdr-2859ad22-46c8-4cc7-ad7b-80ce0cba0af3-c3ae89a9.md) |  |

### Hunting Queries (10)

**In solution [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Zscaler - Abnormal total bytes size](../content/zscaler-private-access-zpa-zscaler-abnormal-total-bytes-size-181dc982-4631-11ec-81d3-0242ac130003-e7032088.md) |  |
| [Zscaler - Applications using by accounts](../content/zscaler-private-access-zpa-zscaler-applications-using-by-accounts-6ae7b9e0-462a-11ec-81d3-0242ac130003-1ebaabc5.md) |  |
| [Zscaler - Connection close reasons](../content/zscaler-private-access-zpa-zscaler-connection-close-reasons-5467efc0-422c-11ec-81d3-0242ac130003-b72f2e60.md) |  |
| [Zscaler - Destination ports by IP](../content/zscaler-private-access-zpa-zscaler-destination-ports-by-ip-20733e72-4231-11ec-81d3-0242ac130003-28998a41.md) |  |
| [Zscaler - Rare urlhostname requests](../content/zscaler-private-access-zpa-zscaler-rare-urlhostname-requests-d311eb1e-4231-11ec-81d3-0242ac130003-f54f8f3b.md) |  |
| [Zscaler - Server error by user](../content/zscaler-private-access-zpa-zscaler-server-error-by-user-22545900-422d-11ec-81d3-0242ac130003-ce586a93.md) |  |
| [Zscaler - Top connectors](../content/zscaler-private-access-zpa-zscaler-top-connectors-26d5244a-462f-11ec-81d3-0242ac130003-404c3d4b.md) |  |
| [Zscaler - Top source IP](../content/zscaler-private-access-zpa-zscaler-top-source-ip-baf67720-4623-11ec-81d3-0242ac130003-f7a6f7b3.md) |  |
| [Zscaler - Users access groups](../content/zscaler-private-access-zpa-zscaler-users-access-groups-018e11f4-4627-11ec-81d3-0242ac130003-595e360a.md) |  |
| [Zscaler - Users by source location countries](../content/zscaler-private-access-zpa-zscaler-users-by-source-location-countries-bf8ce3e8-422a-11ec-81d3-0242ac130003-b3a2653a.md) |  |

### Workbooks (1)

**In solution [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ZscalerZPA](../content/zscaler-private-access-zpa-zscalerzpa-0c8a39a9.md) |  |

### Defender Workbooks (1)

**In solution [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Zscaler Private Access (ZPA)](../content/zscaler-private-access-zpa-zscaler-private-access-zpa-2e550322-63c4-5a6e-8547-980aad2b23e0-e8c00a49.md) |  |

## Parsers Using This Table (3)

### ASIM Parsers (2)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAuthenticationZscalerZPA](../asim/asimauthenticationzscalerzpa.md) | Authentication | Zscaler Private Access |  |
| [ASimNetworkSessionZscalerZPA](../asim/asimnetworksessionzscalerzpa.md) | NetworkSession | Zscaler Private Access (ZPA) |  |

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [ZPAEvent](../parsers/zpaevent.md) | [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

