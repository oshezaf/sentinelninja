# Proofpoint On-Demand Email Security

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain insights into your Proofpoint on Demand Email Security activities, including maillog and messages data. The Workbook provides users with an executive dashboard showing the reporting capabilities, message traceability and monitoring.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | [Proofpoint On demand(POD) Email Security](../solutions/proofpoint-on-demand-pod-email-security.md) |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [ProofpointCCPDefinition](../connectors/proofpointccpdefinition.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Proofpoint%20On%20demand%28POD%29%20Email%20Security/Workbooks/ProofpointPOD.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | ProofpointPODWorkbook |
| **Title** | Proofpoint On-Demand Email Security |
| **Provider** | Proofpoint |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | ProofpointPODMailLog_CL, ProofpointPODMessage_CL |
| **Data Connector Dependencies** | ProofpointCCPDefinition |
| **Logo** | proofpointlogo.svg |
| **Preview Images** | ProofpointPODMainBlack1.png, ProofpointPODMainBlack2.png, ProofpointPODMainWhite1.png, ProofpointPODMainWhite2.png, ProofpointPODMessageSummaryBlack.png, ProofpointPODMessageSummaryWhite.png, ProofpointPODTLSBlack.png, ProofpointPODTLSWhite.png |

## Alternative Source Locations

- [Workbooks/ProofpointPOD.json](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/ProofpointPOD.json) — **Exact parsed-JSON copy**: Full parsed JSON equality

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
| [`ProofpointPODMailLog_CL`](../tables/proofpointpodmaillog-cl.md) | ✓ | ✓ | ✓ |
| [`ProofpointPODMessage_CL`](../tables/proofpointpodmessage-cl.md) | ✓ | ✓ | ✓ |
| [`ProofpointPOD_maillog_CL`](../tables/proofpointpod-maillog-cl.md) 🔶 | ? | ✓ | ? |
| [`ProofpointPOD_message_CL`](../tables/proofpointpod-message-cl.md) 🔶 | ? | ✓ | ? |
| [`maillog_CL`](../tables/maillog-cl.md) 🔶 | ? | ✓ | ? |
| [`message_CL`](../tables/message-cl.md) 🔶 | ? | ✓ | ? |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md) · [Back to Proofpoint On demand(POD) Email Security](../solutions/proofpoint-on-demand-pod-email-security.md)

