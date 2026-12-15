# ⚠️ Check Point AI Agent Security

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/checkpoint.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `CheckPointAIAgentSecurity` |
| **Publisher** | Check Point |
| **Used in Solutions** | [Check Point AI Agent Security](../solutions/check-point-ai-agent-security.md) |
| **Collection Method** | [CCF Push](../methods/ccf-push.md) |
| **Connector Definition Files** | [CheckPointAIAgentSecurity_connectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Check%20Point%20AI%20Agent%20Security/Data%20Connectors/CheckPointAIAgentSecurity_PUSH_CCP/CheckPointAIAgentSecurity_connectorDefinition.json) |
| **DCR Definition Files** | [CheckPointAIAgentSecurity_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Check%20Point%20AI%20Agent%20Security/Data%20Connectors/CheckPointAIAgentSecurity_PUSH_CCP/CheckPointAIAgentSecurity_DCR.json) |
| **CCF Configuration** | [CheckPointAIAgentSecurity_dataConnector.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Check%20Point%20AI%20Agent%20Security/Data%20Connectors/CheckPointAIAgentSecurity_PUSH_CCP/CheckPointAIAgentSecurity_dataConnector.json) |
| **CCF Capabilities** | `Push` |
| **Ingestion API** | [Log Ingestion API](../methods/log-ingestion-api.md) — *CCF Push connectors use DCR-based Log Ingestion API* |

The [Check Point AI Agent Security](https://www.checkpoint.com) connector sends the risks Check Point identifies on AI agents to Microsoft Sentinel, where they contribute to each agent's risk in Microsoft Defender. Risks are written to the Microsoft-managed `PartnerRiskEvents` shared table through the Azure Monitor Logs Ingestion API.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`PartnerRiskEvents`](../tables/partnerriskevents.md) | ✓ | ✓ | ✓ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

**Custom Permissions:**
- **Microsoft Entra**: Permission to create an app registration in Microsoft Entra ID. Typically requires the Entra ID Application Developer role or higher.
- **Microsoft Azure**: Permission to assign the Monitoring Metrics Publisher role on the data collection rule (DCR). Typically requires Azure RBAC Owner or User Access Administrator role.
- **Check Point Infinity Portal**: An administrator account in the Check Point Infinity Portal, to connect Microsoft Sentinel as a destination.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Create Azure resources and provide the required permissions**

This connector enables Check Point to push AI agent risks directly to Microsoft Sentinel through the Azure Monitor Logs Ingestion API.
#### Automated configuration and secure data ingestion with a Microsoft Entra application
Selecting **Deploy push connector resources** creates a data collection rule (DCR) and a data collection endpoint (DCE) targeting the Microsoft-managed `PartnerRiskEvents` shared table. It also creates a Microsoft Entra application, grants it access to the DCR, and configures a client secret so Check Point can send events securely.

The `PartnerRiskEvents` table must be available in the target workspace. This connector does not create a custom table or define the shared table's schema.
Deploy push connector resources

**2. Connect Microsoft Sentinel in the Check Point Infinity Portal**

In the Check Point Infinity Portal, go to **Integrations > Microsoft Sentinel**, paste the five values below, and select **Connect**. The client secret is shown only once, so copy it before you leave this page. Check Point then sends each AI agent risk it identifies to the `PartnerRiskEvents` shared table.
- **Data Collection Endpoint**: `DataCollectionEndpoint`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Client ID (Microsoft Entra application ID)**: `ApplicationId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Client secret (shown only once)**: `ApplicationSecret`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Tenant ID (Directory ID)**: `TenantId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
- **Data Collection Rule Immutable ID**: `DataCollectionRuleId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

