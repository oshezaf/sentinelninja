# ProofPoint Threat Dashboard

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Provides an overview of email threat activity based on log data provided by ProofPoint

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.0` |
| **Required Connectors** | [ProofpointTAP](../connectors/proofpointtap.md), [ProofpointPOD](../connectors/proofpointpod.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/ProofPointThreatDashboard.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | ProofPointThreatDashboard |
| **Title** | ProofPoint Threat Dashboard |
| **Provider** | Microsoft Sentinel Community |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | ProofpointPOD_message_CL, ProofpointPOD_maillog_CL, ProofPointTAPClicksBlocked_CL, ProofPointTAPClicksPermitted_CL, ProofPointTAPMessagesBlocked_CL, ProofPointTAPMessagesDelivered_CL |
| **Data Connector Dependencies** | ProofpointTAP, ProofpointPOD |
| **Logo** | proofpointlogo.svg |
| **Preview Images** | ProofPointThreatDashboardBlack1.png, ProofPointThreatDashboardWhite1.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`ProofPointTAPClicksBlocked_CL`](../tables/proofpointtapclicksblocked-cl.md) 🔶 |  | ? | ✓ | ? |
| [`ProofPointTAPClicksPermitted_CL`](../tables/proofpointtapclickspermitted-cl.md) 🔶 |  | ? | ✓ | ? |
| [`ProofPointTAPMessagesBlocked_CL`](../tables/proofpointtapmessagesblocked-cl.md) 🔶 |  | ? | ✓ | ? |
| [`ProofPointTAPMessagesDelivered_CL`](../tables/proofpointtapmessagesdelivered-cl.md) 🔶 |  | ? | ✓ | ? |
| [`ProofpointPODMailLog_CL`](../tables/proofpointpodmaillog-cl.md) |  | ✓ | ✓ | ✓ |
| [`ProofpointPODMessage_CL`](../tables/proofpointpodmessage-cl.md) |  | ✓ | ✓ | ✓ |
| [`ProofpointPOD_maillog_CL`](../tables/proofpointpod-maillog-cl.md) 🔶 |  | ? | ✓ | ? |
| [`ProofpointPOD_message_CL`](../tables/proofpointpod-message-cl.md) 🔶 |  | ? | ✓ | ? |
| [`maillog_CL`](../tables/maillog-cl.md) 🔶 |  | ? | ✓ | ? |
| [`message_CL`](../tables/message-cl.md) 🔶 |  | ? | ✓ | ? |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [ProofpointCCPDefinition](../connectors/proofpointccpdefinition.md) | [Proofpoint On demand(POD) Email Security](../solutions/proofpoint-on-demand-pod-email-security.md) |
| [ProofpointPOD](../connectors/proofpointpod.md) | [Proofpoint On demand(POD) Email Security (legacy connector)](../solutions/proofpoint-on-demand-pod-email-security.md) |

**Solutions:** [Proofpoint On demand(POD) Email Security (legacy connector)](../solutions/proofpoint-on-demand-pod-email-security.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

