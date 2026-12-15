# CSEEvents_CL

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
- [Parsers](#parsers-using-this-table)

## Schema (12 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/CSEEvents_CL.json)

| Column Name | Type |
|:------------|:-----|
| Action | string |
| CorrelationId | string |
| CreatedAtMs | long |
| EventId | string |
| EventSubType | string |
| EventType | string |
| Message | string |
| OrgId | string |
| RawEvent | dynamic |
| Result | string |
| Severity | string |
| TimeGenerated | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [SonicWall Cloud Secure Edge Events](../connectors/sonicwallcseevents.md) |  |

---

## Content Items Using This Table (14)

### Analytic Rules (6)

**In solution [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [SonicWall CSE - Device trust level dropped to AlwaysDeny](../content/sonicwall-cloud-secure-edge-sonicwall-cse-device-trust-level-dropped-to-alwaysdeny-2dafed9a-a8ea-4696-82ac-63ec6e5a3dab-92fed04a.md) |  |
| [SonicWall CSE - Failed Command Center admin login](../content/sonicwall-cloud-secure-edge-sonicwall-cse-failed-command-center-admin-login-efeba9d3-9f43-47b5-8fff-be22e0c62208-aa2df388.md) |  |
| [SonicWall CSE - Malware download blocked](../content/sonicwall-cloud-secure-edge-sonicwall-cse-malware-download-blocked-8d46a42e-41a7-4f62-8708-57a89f5918da-a329bbbb.md) |  |
| [SonicWall CSE - No events ingested](../content/sonicwall-cloud-secure-edge-sonicwall-cse-no-events-ingested-3b4df6eb-ad70-4896-a82d-07d27b22f6e8-0fd2b9bd.md) |  |
| [SonicWall CSE - Repeated access denials for one user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-repeated-access-denials-for-one-user-9bcdb741-9d3d-485d-a6f2-e227c2c1d881-4a42a400.md) |  |
| [SonicWall CSE - Sign-in from a new country for a user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-sign-in-from-a-new-country-for-a-user-503ad035-2d18-43d5-b059-3ab2e1551707-834d6946.md) |  |

### Hunting Queries (7)

**In solution [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [SonicWall CSE - Device registrations](../content/sonicwall-cloud-secure-edge-sonicwall-cse-device-registrations-4dbfdb29-3b0d-4d65-8c9f-108d5b2e6c87-49e3f0bb.md) |  |
| [SonicWall CSE - Internet Access blocks per user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-internet-access-blocks-per-user-9e3e97b0-450b-4914-ac6d-a9639bf53360-c7521646.md) |  |
| [SonicWall CSE - New users](../content/sonicwall-cloud-secure-edge-sonicwall-cse-new-users-0339edc9-58d5-4496-8c99-9d9af67ad89c-46c18f7d.md) |  |
| [SonicWall CSE - Private services accessed per user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-private-services-accessed-per-user-85d79a75-92e8-47d3-bef3-b93616f8fb8d-1acbe1a8.md) |  |
| [SonicWall CSE - Service Tunnel sessions per user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-service-tunnel-sessions-per-user-c1d2b481-cf60-45bc-963d-d820c876e33d-7b8300ea.md) |  |
| [SonicWall CSE - Sign-in locations per user](../content/sonicwall-cloud-secure-edge-sonicwall-cse-sign-in-locations-per-user-c2fd48a8-dfb3-439d-8fa8-d3ade70b92a1-92ccea12.md) |  |
| [SonicWall CSE - Top sources of denials](../content/sonicwall-cloud-secure-edge-sonicwall-cse-top-sources-of-denials-747c46b5-9183-4672-af58-dfddbd7d879c-fe3d32fc.md) |  |

### Workbooks (1)

**In solution [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SonicWallCSEEvents](../content/sonicwall-cloud-secure-edge-sonicwallcseevents-8dfda6af.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [CSEEvents](../parsers/cseevents.md) | [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

