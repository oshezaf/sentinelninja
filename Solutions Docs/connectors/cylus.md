# ⚠️ CylusOne via AMA

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Cylus.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `Cylus` |
| **Publisher** | Cylus |
| **Used in Solutions** | [Cylus](../solutions/cylus.md) |
| **Collection Method** | [AMA](../methods/ama.md) |
| **Connector Definition Files** | [CylusOne_CEF_AMA.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cylus/Data%20Connectors/CylusOne_CEF_AMA.json) |

The [CylusOne](https://www.cylus.com/) data connector ingests Common Event Format (CEF) logs from the CylusOne rail cybersecurity platform into Microsoft Sentinel. CylusOne sends security alerts, audit logs and system health logs. CEF is an industry standard format on top of Syslog messages, used by many security vendors to allow event interoperability. Logs are collected using the Azure Monitor Agent (AMA) via the Microsoft **Common Event Format (CEF) via AMA** solution, which must be installed in your workspace before configuring this connector.



[Learn more about the CEF via AMA connector >](https://learn.microsoft.com/azure/sentinel/connect-cef-ama)

## Tables Ingested

This connector ingests data into the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) | `DeviceEventCategory == "CylusOneAlert"`<br>`DeviceProduct == "CylusOne Platform"`<br>`DeviceVendor == "Cylus"` | ✓ | ✓ | ✓ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): read and write permissions are required.
- **Keys** (Workspace): read permissions to shared keys for the workspace are required. [See the documentation to learn more about workspace keys](https://docs.microsoft.com/azure/azure-monitor/platform/agent-windows#obtain-workspace-id-and-key).

**Custom Permissions:**

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

**1. Install the Common Event Format (CEF) via AMA solution**

This connector relies on the Microsoft **Common Event Format (CEF) via AMA** solution to collect CEF data into your workspace using the Azure Monitor Agent. If you have not already installed it, install it from the Microsoft Marketplace. Then create a Data Collection Rule (DCR) to collect CEF logs from your Linux log forwarder.

[Install Common Event Format (CEF) via AMA from Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/saas/azuresentinel.azure-sentinel-solution-commoneventformat)

**2. Configure CylusOne to forward CEF logs**

In the CylusOne web console, go to **Settings** > **Integrations** > **Library** and click **Add** on the **Sentinel AMA** card. Fill in the form:

1. **Address**: the IP address or host name of the Linux log forwarder.
2. **Port**: **514** (default).
3. **Message format**: **CEF**.
4. **Protocol**: **TCP/Syslog** or **TLS/Syslog**. For **TLS/Syslog**, add the forwarder's root CA certificate in the **Certificate Management** tab and select it in **Root CA**.
5. **Content Types**: select **Security Alerts**, **System Health Logs** and **Audit Logs**.
6. **Integration Name**: enter a name, then click **Confirm**.

In the **My Integrations** tab, click **Test Integration** to send a test message.

For help, contact Cylus support at [support@cylus.com](mailto:support@cylus.com).

**3. Validate the connection**

Allow up to 20 minutes for the first events to appear. Run this query to make sure that events arrive:

```kql
CylusOneAlerts
| take 10
```

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

