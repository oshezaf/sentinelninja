# RedRays SAP Security Findings

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Review SAP security findings, scan coverage and scheduled export health.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [RedRays SAP Security Findings](../solutions/redrays-sap-security-findings.md) |
| **Content Version** | `1.0.2` |
| **Required Connectors** | [RedRaysSAPSecurityFindings](../connectors/redrayssapsecurityfindings.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/RedRays%20SAP%20Security%20Findings/Workbooks/RedRaysSAPSecurityFindings.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | RedRaysSAPSecurityFindings |
| **Title** | RedRays SAP Security Findings |
| **Provider** | RedRays, Inc. |
| **Version** | 1.0.2 |
| **Data Type Dependencies** | RedRaysAbapFindings_CL, RedRaysCloudFindings_CL, RedRaysExportHealth_CL, RedRaysPasswordFindings_CL, RedRaysProfileChecks_CL, RedRaysScanRuns_CL, RedRaysSoDFindings_CL, RedRaysVulnerabilities_CL |
| **Data Connector Dependencies** | RedRaysSAPSecurityFindings |
| **Logo** | RedRays.svg |
| **Preview Images** | RedRaysSAPSecurityFindingsWhite.png, RedRaysSAPSecurityFindingsBlack.png |

## Alternative Source Locations

- [Workbooks/RedRaysSAPSecurityFindings.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/RedRaysSAPSecurityFindings.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`RedRaysAbapFindings_CL`](../tables/redraysabapfindings-cl.md) | ? | ✓ | ? |
| [`RedRaysCloudFindings_CL`](../tables/redrayscloudfindings-cl.md) | ? | ✓ | ? |
| [`RedRaysExportHealth_CL`](../tables/redraysexporthealth-cl.md) | ? | ✓ | ? |
| [`RedRaysPasswordFindings_CL`](../tables/redrayspasswordfindings-cl.md) | ? | ✓ | ? |
| [`RedRaysProfileChecks_CL`](../tables/redraysprofilechecks-cl.md) | ? | ✓ | ? |
| [`RedRaysScanRuns_CL`](../tables/redraysscanruns-cl.md) | ? | ✓ | ? |
| [`RedRaysSoDFindings_CL`](../tables/redrayssodfindings-cl.md) | ? | ✓ | ? |
| [`RedRaysVulnerabilities_CL`](../tables/redraysvulnerabilities-cl.md) | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to RedRays SAP Security Findings](../solutions/redrays-sap-security-findings.md)

