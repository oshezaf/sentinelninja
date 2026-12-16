# Censys

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Censys](../solutions/censys.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Censys/Workbooks/Censys.json) |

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

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`CensysRelatedInfrastructure_CL`](../tables/censysrelatedinfrastructure-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Censys_Certificate_IOC_CL`](../tables/censys-certificate-ioc-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Censys_Host_History_Data_CL`](../tables/censys-host-history-data-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Censys_Host_IOC_CL`](../tables/censys-host-ioc-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Censys_Host_Services_CL`](../tables/censys-host-services-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Censys_Web_Property_Endpoint_CL`](../tables/censys-web-property-endpoint-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Censys_Web_Property_IOC_CL`](../tables/censys-web-property-ioc-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Censys_Web_Property_Threat_CL`](../tables/censys-web-property-threat-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Censys_Web_Property_Vuln_CL`](../tables/censys-web-property-vuln-cl.md) 🔶 |  | ? | ✓ | ? |
| [`Incident_Enrich_Data_CL`](../tables/incident-enrich-data-cl.md) 🔶 |  | ? | ✓ | ? |
| [`SecurityAlert`](../tables/securityalert.md) |  | ✓ | ✗ | ✓ |
| [`SecurityIncident`](../tables/securityincident.md) | `ModifiedBy contains "playbook - censys"` | ✓ | ✗ | ✓ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Censys](../solutions/censys.md)

