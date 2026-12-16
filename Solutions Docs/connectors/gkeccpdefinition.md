# Google Kubernetes Engine (via Codeless Connector Framework)

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/google_logo.svg" alt="" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Connector ID** | `GKECCPDefinition` |
| **Publisher** | Microsoft |
| **Used in Solutions** | [Google Kubernetes Engine](../solutions/google-kubernetes-engine.md) |
| **Collection Method** | [CCF](../methods/ccf.md) |
| **Connector Definition Files** | [GoogleKubernetesEngineLogs_ConnectorDefinition.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Kubernetes%20Engine/Data%20Connectors/GoogleKubernetesEngineLogs_ccp/GoogleKubernetesEngineLogs_ConnectorDefinition.json) |
| **DCR Definition Files** | [GoogleKubernetesEngineLogs_DCR.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Kubernetes%20Engine/Data%20Connectors/GoogleKubernetesEngineLogs_ccp/GoogleKubernetesEngineLogs_DCR.json) |
| **CCF Configuration** | [GoogleKubernetesEngineLogs_PollingConfig.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google%20Kubernetes%20Engine/Data%20Connectors/GoogleKubernetesEngineLogs_ccp/GoogleKubernetesEngineLogs_PollingConfig.json) |
| **CCF Capabilities** | `GCP` |
| **Microsoft Learn** | [View on Learn](https://learn.microsoft.com/azure/sentinel/data-connectors-reference#google-kubernetes-engine-via-codeless-connector-framework) |

The Google Kubernetes Engine (GKE) Logs enable you to capture cluster activity, workload behavior, and security events, allowing you to monitor Kubernetes workloads, analyze performance, and detect potential threats across GKE clusters.



**Use one collector per Pub/Sub subscription.** Never share a subscription across Google/GCP data connectors, such as this connector and GCP Pub/Sub Audit Logs. Collectors compete for messages, and the wrong collector can acknowledge a message without ingesting it, causing data loss in Microsoft Sentinel. We strongly recommend using the [provided Terraform setup scripts](https://github.com/Azure/Azure-Sentinel/tree/master/DataConnectors/GCP/Terraform/sentinel_resources_creation) to create GCP resources with a dedicated subscription for each connector.

## Tables Ingested

This connector ingests data into the following tables:

| Table | Transformations | Ingestion API | Lake-Only |
|:------|:---------------:|:-------------:|:---------:|
| [`GKEAPIServer`](../tables/gkeapiserver.md) | ✓ | ✓ | ✓ |
| [`GKEApplication`](../tables/gkeapplication.md) | ✓ | ✓ | ✓ |
| [`GKEAudit`](../tables/gkeaudit.md) | ✓ | ✓ | ✓ |
| [`GKEControllerManager`](../tables/gkecontrollermanager.md) | ✓ | ✓ | ✓ |
| [`GKEHPADecision`](../tables/gkehpadecision.md) | ✓ | ✓ | ✓ |
| [`GKEScheduler`](../tables/gkescheduler.md) | ✓ | ✓ | ✓ |

> 💡 **Tip:** Tables with Ingestion API support allow data ingestion via the [Azure Monitor Data Collector API](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview), which also enables custom transformations during ingestion.

## Permissions

**Resource Provider Permissions:**
- **Workspace** (Workspace): Read and Write permissions are required.

## Setup Instructions

> ⚠️ **Note**: These instructions were automatically generated from the connector's user interface definition file using AI and may not be fully accurate. Please verify all configuration steps in the Microsoft Sentinel portal.

#### Please reference [Ingest Google Cloud Platform log data into Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=terraform%2Cauditlogs) 
1. Set up your GCP environment 
You must have the following GCP resources defined and configured: topic, subscription for the topic, workload identity pool, workload identity provider, and service account with permissions to get and consume from the subscription.

To configure this data connector, execute the following Terraform scripts:

1. Setup Authentication: [Authentication tutorial](https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform?tabs=terraform%2Cauditlogs#gcp-authentication-setup). Note: If Authentication is already setup using another GCP data connector, kindly skip this step and use the existing service account and workload identity pool.
2. Setup Required Resources: [Configuration Guide](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation/GoogleKubernetesEngineLogsSetup/readme.md)
- **Tenant ID: A unique identifier that is used as an input in the Terraform configuration within a GCP environment.**: `TenantId`
  > *Note: The value above is dynamically provided when these instructions are presented within Microsoft Sentinel.*
#### 2. Enable Kubernetes Engine Logging 
In your GCP account, navigate to the Kubernetes Engine section. Enable Cloud Logging for your clusters. Within Cloud Logging, ensure that the specific logs you want to ingest—such as API server, scheduler, controller manager, HPA decision, and application logs—are enabled for effective monitoring and security analysis.
#### How logs are routed
The connector checks the full Cloud Logging `logName` (for example, `projects/PROJECT_ID/logs/cloudaudit.googleapis.com%2Factivity`) against each table's filter. `%2F` is an encoded slash.

| Sentinel table | Filter on `logName` |
| --- | --- |
| `GKEAudit` | Has `cloudaudit.googleapis.com%2Factivity`, `cloudaudit.googleapis.com%2Fdata_access`, or `container.googleapis.com%2Fcluster-autoscaler-visibility` |
| `GKEAPIServer` | Has `container.googleapis.com%2Fapiserver` |
| `GKEScheduler` | Has `container.googleapis.com%2Fscheduler` |
| `GKEControllerManager` | Contains `container.googleapis.com%2Fcontroller-manager` |
| `GKEHPADecision` | Has `container.googleapis.com%2Fhpa-controller` |
| `GKEApplication` | Has `stdout` or `stderr` |

Logs that match none of these filters are not ingested into these tables. When querying the stored log name, use `logName` in `GKEAudit` and `LogName` in the other five tables.
#### 3. Connect one collector per Pub/Sub subscription
One collector routes logs to all six GKE tables. If upgrading from the six-collector configuration, save the connection settings and disconnect all existing GKE collectors for this subscription before connecting the replacement. Keep the GCP subscription and topic in place so messages can queue during the switch. Click **Add new collector**, enter the settings, and click **Connect** once.
**GCP Collector Management**

📊 **View GCP Collectors**: A management interface displays your configured Google Cloud Platform data collectors.

➕ **Add New Collector**: Click "Add new collector" to configure a new GCP data connection.

> 💡 **Portal-Only Feature**: This configuration interface is only available in the Microsoft Sentinel portal.

**GCP Connection Configuration**

When you click "Add new collector" in the portal, you'll be prompted to provide:
- **Project ID**: Your Google Cloud Platform project ID
- **Service Account**: GCP service account credentials with appropriate permissions
- **Subscription**: The Pub/Sub subscription to monitor for log data

> 💡 **Portal-Only Feature**: This configuration form is only available in the Microsoft Sentinel portal.

## Additional Documentation

> 📄 *Source: [Google Kubernetes Engine\Data Connectors\GoogleKubernetesEngineLogs_ccp\README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Google Kubernetes Engine\Data Connectors\GoogleKubernetesEngineLogs_ccp\README.md)*

# Test the GKE logs connector

Use a non-production cluster and workspace. Complete the [connector and Google Cloud setup](../../README.md#prepare-a-test-deployment) first. In particular, enable **Admin Read** and **Data Read** for **Kubernetes Engine API**, grant the Cloud Logging reader **Private Logs Viewer** or access to a suitable log view, and enable the required cluster logging components. The **node** autoscaler supplies autoscaler visibility logs; use an autoscaled lab cluster without forcing node scale-up.

## 1. Generate real logs

Run the following in Google Cloud Shell with Python 3, `gcloud`, and `kubectl`. Start in this connector directory (`GoogleKubernetesEngineLogs_ccp`) in your checkout, or upload the files from [`tests/`](tests/) to a `tests` folder in Cloud Shell and start in its parent. The test identity needs Kubernetes permission to create/delete a test namespace and manage its workload.

```bash
PROJECT='your-gcp-project'
gcloud container clusters list --project="$PROJECT" --format='table(name,location,status)'
CLUSTER='your-lab-cluster'
LOCATION='your-cluster-region-or-zone'
gcloud container clusters get-credentials "$CLUSTER" --location="$LOCATION" --project="$PROJECT"
kubectl config current-context  # Expect gke_<project>_<location>_<cluster>
kubectl auth can-i create namespaces
gcloud container clusters describe "$CLUSTER" --location="$LOCATION" --project="$PROJECT" \
  --format='yaml(loggingConfig,nodePools.autoscaling)'

RUN="$HOME/gke-e2e-$(date -u +%Y%m%dT%H%M%SZ)"
python3 tests/generate_gke_logs.py generate \
  --project "$PROJECT" --cluster "$CLUSTER" --location "$LOCATION" \
  --out "$RUN" --minutes 8
```

The script creates a disposable namespace, performs Kubernetes reads and writes, emits stdout/stderr from a small workload, and exercises an HPA. It requests cleanup of that namespace on exit after checking its UID. If interrupted, use `run.json` to verify the context, namespace, and UID before cleaning up only that namespace. If needed, use `--image` to select an approved image with `sh` and `sleep`.

## 2. Verify sampled delivery and routing

After allowing a few minutes for Cloud Logging and Sentinel ingestion, run:

```bash
python3 tests/generate_gke_logs.py collect --out "$RUN" --samples 5
CAPTURE=$(ls -td "$RUN"/capture-* | head -1)
cat "$CAPTURE/verify.kql"
```

The collector checks nine log names: Admin Activity, Data Access, and autoscaler visibility go to `GKEAudit`; API server, scheduler, controller manager, and HPA go to their respective tables; stdout and stderr go to `GKEApplication`. `9/9` means all source types were observed. If a category has zero source samples, it is **untested**, not a Sentinel loss finding. For Data Access, check audit settings, reader access, and the Cloud Logging query scope. Rerun `collect` on the same `$RUN` for late-visible records, or generate a new run after changing logging settings.

Paste `verify.kql` into **Log Analytics > Logs** in the connected workspace, with the time picker covering the run. Expect `OK` for each sampled entry. The query checks the log name, `InsertId`, destination table, and audit operation stage; it uses lowercase `logName` for `GKEAudit`. Recheck `MISSING` after ingestion has settled and investigate any `WRONG_TABLE`. For an audit row reported missing, an ID-only lookup can distinguish an absent row from a row with an empty or different `logName`.

If `verify.kql` reports `DUPLICATE`, use [`tests/inspect_duplicate.kql`](tests/inspect_duplicate.kql) with that result's ID and run window to compare the event timestamps, ingestion times, and operation fields; **Kubernetes can emit distinct first and last audit entries with the same `InsertId`, so matching on ID alone can produce a false duplicate.** The current verifier separates those stages and still flags repeated copies of a sampled stage. Keep the original result and confirm whether the rows are distinct before calling them duplicate deliveries.

## 3. Check the full test window for loss and extra copies

The sample query alone cannot establish that all records in a window arrived. After the run has settled, compare the complete **visible** Cloud Logging window against all six destination tables:

```bash
CHECK="${RUN}-reconcile"
python3 tests/reconcile_gke_logs.py prepare --run "$RUN/run.json" --out "$CHECK"
cat "$CHECK/sentinel.kql"
```

Run `sentinel.kql` in the same workspace with the time picker covering the test window. Export the entire results grid as CSV (including the `control` row), upload it to Cloud Shell as `$CHECK/sentinel.csv`, then run:

```bash
python3 tests/reconcile_gke_logs.py compare --dir "$CHECK" --result "$CHECK/sentinel.csv"
```

Pass criteria: all nine source log names are present and the comparator reports `MATCH` with no missing, wrong-table, or excess rows. Keep `source.json`, the LA export, and the differences CSV as evidence. The source capture has a size cap and the LA export is checked for truncation. An apparent LA-only or extra row can also come from a Cloud Logging query that hides same-timestamp duplicates; confirm the source operation fields or compare with raw exports from a separate observer subscription created before the test. **Never pull from the connector's own subscription.** The result is limited to this cluster, time window, and the logs visible to the reader; it is not an exactly-once guarantee.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Connectors Index](../connectors-index.md)

