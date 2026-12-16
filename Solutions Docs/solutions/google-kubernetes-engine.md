# Google Kubernetes Engine

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/google_logo.svg" alt="Google Kubernetes Engine Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | DevOps,Security - Network |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2025-04-04 |
| **Last Updated** | 2026-12-07 |
| **Solution Folder** | [Google Kubernetes Engine](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Kubernetes%20Engine) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-gkelogs-api) · Popularity: ⚪ Very Low (0%) |

The Google Cloud Platform (GCP) Kubernetes Engine data connector allows you to monitor containerized applications, track performance metrics, and detect potential threats across your GKE environment.

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Additional Documentation](#additional-documentation)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Google Kubernetes Engine (via Codeless Connector Framework)](../connectors/gkeccpdefinition.md)

## Tables Used

This solution uses **6 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`GKEAPIServer`](../tables/gkeapiserver.md) | [Google Kubernetes Engine (via Codeless Connector Framework)](../connectors/gkeccpdefinition.md) | - |
| [`GKEApplication`](../tables/gkeapplication.md) | [Google Kubernetes Engine (via Codeless Connector Framework)](../connectors/gkeccpdefinition.md) | - |
| [`GKEAudit`](../tables/gkeaudit.md) | [Google Kubernetes Engine (via Codeless Connector Framework)](../connectors/gkeccpdefinition.md) | - |
| [`GKEControllerManager`](../tables/gkecontrollermanager.md) | [Google Kubernetes Engine (via Codeless Connector Framework)](../connectors/gkeccpdefinition.md) | - |
| [`GKEHPADecision`](../tables/gkehpadecision.md) | [Google Kubernetes Engine (via Codeless Connector Framework)](../connectors/gkeccpdefinition.md) | - |
| [`GKEScheduler`](../tables/gkescheduler.md) | [Google Kubernetes Engine (via Codeless Connector Framework)](../connectors/gkeccpdefinition.md) | - |

## Additional Documentation

> 📄 *Source: [Google Kubernetes Engine/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Kubernetes%20Engine/README.md)*

# Google Kubernetes Engine for Microsoft Sentinel

The GKE connector uses **one collector per Pub/Sub subscription** and a shared DCR input (`Custom-GKELogs`) to route logs to six existing Log Analytics tables. See the [one-page design report](DESIGN.md) for the architecture, migration tradeoffs, and lab evidence.

## Prepare a test deployment

1. Use a non-production GKE cluster and a lab Log Analytics workspace. For an existing connector, keep the GCP sink, topic, subscription, and identity. In Sentinel, install the updated content, disconnect all legacy collectors for that subscription, and connect one **GKE Logs Collector** to the existing subscription. Verify that the connected collector targets the updated DCR and `Custom-GKELogs`. Do not pull from the connector's subscription to test it.
2. In Google Cloud Console, select the cluster's project. Go to **IAM & Admin > Audit Logs**, select **Kubernetes Engine API**, enable **Admin Read** and **Data Read**, and save. **Data Write** is not needed for this test. Make sure the test identity is not exempt from those audit types. Go to **Kubernetes Engine > Clusters > your cluster > Details > Features > Logging**. Retain existing settings and enable **System, Workload, API server, Scheduler, Controller manager**, and **HPA decision** logs as needed. Review [GKE logs](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/view-logs) and the [HPA logging requirements](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/view-horizontalpodautoscaling-events) first: changing control-plane logging can restart the control plane, and extra logging can incur costs.
3. Give the account that will run `gcloud logging read` access to Data Access logs. In the project that stores the logs, an IAM administrator can use **IAM & Admin > IAM > Grant access** to grant **Private Logs Viewer** (`roles/logging.privateLogViewer`) for `_Default` log storage, or provide access to an approved filtered log view instead. This is separate from the connector identity and from enabling audit logging. See [Cloud Logging IAM](https://docs.cloud.google.com/logging/docs/access-control).
4. After audit settings propagate, run the [connector test runbook](Data%20Connectors/GoogleKubernetesEngineLogs_ccp/README.md) to generate fresh GKE activity and verify the actual Log Analytics rows. Enabling audit logging does not backfill old events.

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                          |
|-------------|--------------------------------|---------------------------------------------|
| 3.2.2       | 03-12-2026                     | Updated the GKE **Data Connector** to use one collector per Pub/Sub subscription, route logs to the six existing tables, and populate `GKEAudit.logName` for new records. Disconnect legacy collectors before connecting the replacement; the connector UI warns against subscription sharing and recommends using the provided Terraform scripts. |
| 3.0.2       | 27-02-2026                     | Update Google Kubernetes Engine CCF **Data Connector** with GA Public Documentation, updated GCP Grid to have Stream information.  |
| 3.0.1       | 06-10-2025                     | Google Kubernetes Engine CCF **Data Connector** Moving to GA.  |
| 3.0.0       | 08-04-2025                     | Initial Solution Release.<br/>New CCF **Data Connector** 'Google Kubernetes Engine'.  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

