# VMware_VECO_EventLogs_CL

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

## Schema (7 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/VMware_VECO_EventLogs_CL.json)

| Column Name | Type |
|:------------|:-----|
| category | string |
| detail | string |
| event | string |
| eventTime | datetime |
| message | string |
| severity | string |
| TimeGenerated | datetime |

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

## Content Items Using This Table (9)

### Analytic Rules (8)

**In solution [VMware SASE](../solutions/vmware-sase.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [VMware Cloud Web Security - Policy Change Detected](../content/vmware-sase-vmware-cloud-web-security-policy-change-detected-3efebd49-c985-431b-9da8-d7d397092d18-1ae30e0f.md) |  |
| [VMware Cloud Web Security - Policy Publish Event](../content/vmware-sase-vmware-cloud-web-security-policy-publish-event-b26a7d97-6b6e-43ab-870e-eb18460ae602-67b089d5.md) |  |
| [VMware Edge Cloud Orchestrator - New LAN-Side Client Device Detected](../content/vmware-sase-vmware-edge-cloud-orchestrator-new-lan-side-client-device-detected-69c0644f-4ad5-41b6-9e09-a94c072ab80e-2b32f172.md) |  |
| [VMware SD-WAN - Orchestrator Audit Event](../content/vmware-sase-vmware-sd-wan-orchestrator-audit-event-50c86f92-86b0-4ae3-bb94-698da076ca9e-44d74c43.md) |  |
| [VMware SD-WAN Edge - All Cloud Security Service Tunnels DOWN](../content/vmware-sase-vmware-sd-wan-edge-all-cloud-security-service-tunnels-down-8d05cc90-d337-41f5-b5fa-614cbfe1a879-a749ecfb.md) |  |
| [VMware SD-WAN Edge - Device Congestion Alert - Packet Drops](../content/vmware-sase-vmware-sd-wan-edge-device-congestion-alert-packet-drops-a88ead0a-f022-48d6-8f53-e5a164c4c72e-a9ad804c.md) |  |
| [VMware SD-WAN Edge - IDS/IPS Signature Update Failed](../content/vmware-sase-vmware-sd-wan-edge-ids-ips-signature-update-failed-27553108-4aaf-4a3e-8ecd-5439d820d474-3b61e165.md) |  |
| [VMware SD-WAN Edge - IDS/IPS Signature Update Succeeded](../content/vmware-sase-vmware-sd-wan-edge-ids-ips-signature-update-succeeded-6364be84-9f13-4fd8-8b4a-8ccb43a89376-e2a9b6f0.md) |  |

### Workbooks (1)

**In solution [VMware SASE](../solutions/vmware-sase.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [VMwareSASESOCDashboard](../content/vmware-sase-vmwaresasesocdashboard-36b12705.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

