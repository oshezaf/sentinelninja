# Anomalies

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for Anomalies table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Internal |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/anomalies) |
| **Azure Monitor Logs Ingestion API** | [View Documentation](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)

## Schema (38 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/anomalies)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| ActivityInsights | dynamic | Insights about the activites corresponding to the generated anomaly as JSON. |
| AnomalyDetails | dynamic | JSON object containing general information about the rule and algorithm that generated the anomaly as well as explanations for the anomaly. |
| AnomalyReasons | dynamic | The detailed explanation of the generated anomaly as JSON. |
| AnomalyTemplateId | string | The ID of the Anomaly template that generated this anomaly. |
| AnomalyTemplateName | string | The name of the Anomaly template that generated this anomaly. |
| AnomalyTemplateVersion | string | The version of the Anomaly template that generated this anomaly. |
| Description | string | The description of the anomaly. |
| DestinationDevice | string | The destination device for which the anomaly was generated. |
| DestinationIpAddress | string | The destination ip address for which the anomaly was generated. |
| DestinationLocation | dynamic | Info about the destination location for which the anomaly was generated as JSON. |
| DeviceInsights | dynamic | Insights about the devices corresponding to the generated anomaly as JSON. |
| EndTime | datetime | The time (UTC) when the anomaly ended. |
| Entities | dynamic | JSON object containing all entities involved in the generated anomaly. |
| ExtendedLinks | dynamic | List of links pointing to the data that generated the anomaly. |
| ExtendedProperties | dynamic | JSON object with additional data on the anomaly as key-value pairs. |
| Id | string | The ID of the generated anomaly. |
| RuleConfigVersion | string | The configuration version of the Anomaly analytics rule that generated this anomaly. |
| RuleId | string | The ID of the Anomaly analytics rule that generated this anomaly. |
| RuleName | string | The name of the Anomaly analytics rule that generated this anomaly. |
| RuleStatus | string | The status (Flighting/Production) of the Anomaly analytics rule that generated this anomaly. |
| Score | real | The score of the anomaly. |
| SourceDevice | string | The source device for which the anomaly was generated. |
| SourceIpAddress | string | The source ip address for which the anomaly was generated. |
| SourceLocation | dynamic | Info about the source location for which the anomaly was generated as JSON. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| StartTime | datetime | The time (UTC) when the anomaly started. |
| Tactics | string | List of MITRE ATT&CK tactics (strings) corresponding to the anomaly. |
| Techniques | string | List MITRE ATT&CK techniques (strings) corresponding to the anomaly. |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | The timestamp (UTC) of when the anomaly was generated. |
| Type | string | The name of the table |
| UserInsights | dynamic | Insights about the users corresponding to the generated anomaly as JSON. |
| UserName | string | The username for which the anomaly was generated. |
| UserPrincipalName | string | The UPN of the user for which the anomaly was generated. |
| VendorName | string | The name of the vendor that generated this anomaly. |
| WorkspaceId | string | The ID of the Sentinel workspace. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Anomalies Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/anomalies)

## Solutions (9)

This table is used by the following solutions:

- [DNS Essentials](../solutions/dns-essentials.md)
- [Microsoft Entra ID](../solutions/microsoft-entra-id.md)
- [Network Session Essentials](../solutions/network-session-essentials.md)
- [PCI DSS Compliance](../solutions/pci-dss-compliance.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md)
- [Standalone Content](../solutions/standalone-content.md)
- [UEBA Essentials](../solutions/ueba-essentials.md)
- [Web Session Essentials](../solutions/web-session-essentials.md)

---

## Content Items Using This Table (42)

### Analytic Rules (13)

**In solution [DNS Essentials](../solutions/dns-essentials.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Detect DNS queries reporting multiple errors from different clients - Anomaly Based (ASIM DNS Solution)](../content/dns-essentials-detect-dns-queries-reporting-multiple-errors-from-different-clients-anomaly-based-asim-dn-cf687598-5a2c-46f8-81c8-06b15ed489b1-e7ae2b7d.md) |  |
| [Detect excessive NXDOMAIN DNS queries - Anomaly based (ASIM DNS Solution)](../content/dns-essentials-detect-excessive-nxdomain-dns-queries-anomaly-based-asim-dns-solution-02f23312-1a33-4390-8b80-f7cd4df4dea0-980141b9.md) |  |
| [Potential DGA(Domain Generation Algorithm) detected via Repetitive Failures - Anomaly based (ASIM DNS Solution)](../content/dns-essentials-potential-dga-domain-generation-algorithm-detected-via-repetitive-failures-anomaly-based--01191239-274e-43c9-b154-3a042692af06-1a7b8167.md) |  |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous sign-in location by user account and authenticating application](../content/microsoft-entra-id-anomalous-sign-in-location-by-user-account-and-authenticating-application-7cb8f77d-c52f-4e46-b82f-3cf2e106224a-c5368fb1.md) |  |
| [Brute Force Attack against GitHub Account](../content/microsoft-entra-id-brute-force-attack-against-github-account-97ad74c4-fdd9-4a3f-b6bf-5e28f4f71e06-409b9696.md) |  |
| [Privileged Accounts - Sign in Failure Spikes](../content/microsoft-entra-id-privileged-accounts-sign-in-failure-spikes-34c5aff9-a8c2-4601-9654-c7e46342d03b-ebff2fbe.md) |  |
| [User Accounts - Sign in Failure due to CA Spikes](../content/microsoft-entra-id-user-accounts-sign-in-failure-due-to-ca-spikes-3a9d5ede-2b9d-43a2-acc4-d272321ff77c-0daea6fb.md) |  |

**In solution [Network Session Essentials](../solutions/network-session-essentials.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Anomaly found in Network Session Traffic (ASIM Network Session schema)](../content/network-session-essentials-anomaly-found-in-network-session-traffic-asim-network-session-schema-cd6def0d-3ef0-4d55-a7e3-faa96c46ba12-0317d139.md) |  |
| [Detect port misuse by anomaly based detection (ASIM Network Session schema)](../content/network-session-essentials-detect-port-misuse-by-anomaly-based-detection-asim-network-session-schema-cbf07406-fa2a-48b0-82b8-efad58db14ec-0bc6af2a.md) |  |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Threat Essentials - Time series anomaly for data size transferred to public internet](../content/securitythreatessentialsolution-threat-essentials-time-series-anomaly-for-data-size-transferred-to-publi-b49a1093-cbf6-4973-89ac-2eef98f533c6-bc9cced1.md) |  |

**In solution [Web Session Essentials](../solutions/web-session-essentials.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Detect unauthorized data transfers using timeseries anomaly (ASIM Web Session)](../content/web-session-essentials-detect-unauthorized-data-transfers-using-timeseries-anomaly-asim-web-session-5965d3e7-8ed0-477c-9b42-e75d9237fab0-8fc606c8.md) |  |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Time series anomaly for data size transferred to public internet](../content/standalone-content-time-series-anomaly-for-data-size-transferred-to-public-internet-f2dd4a3a-ebac-4994-9499-1a859938c947-b66aa17e.md) |  |

**GitHub Only:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Unusual Anomaly](../content/github-only-unusual-anomaly-d0255b5f-2a3c-4112-8744-e6757af3283a-77d2d4f7.md) |  |

### Defender Custom Detections (9)

**In solution [DNS Essentials](../solutions/dns-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Detect DNS queries reporting multiple errors from different clients - Anomaly Based (ASIM DNS Solution)](../content/dns-essentials-detect-dns-queries-reporting-multiple-errors-from-different-clients-anomaly-based-asi-xdr-cf687598-5a2c-46f8-81c8-06b15ed489b1-6295c9da.md) |  |
| [Detect excessive NXDOMAIN DNS queries - Anomaly based (ASIM DNS Solution)](../content/dns-essentials-detect-excessive-nxdomain-dns-queries-anomaly-based-asim-dns-solution-xdr-02f23312-1a33-4390-8b80-f7cd4df4dea0-a7a30213.md) |  |
| [Potential DGA(Domain Generation Algorithm) detected via Repetitive Failures - Anomaly based (ASIM DNS Solution)](../content/dns-essentials-potential-dga-domain-generation-algorithm-detected-via-repetitive-failures-anomaly-ba-xdr-01191239-274e-43c9-b154-3a042692af06-7d6f6da7.md) |  |

**In solution [Microsoft Entra ID](../solutions/microsoft-entra-id.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous sign-in location by user account and authenticating application](../content/microsoft-entra-id-anomalous-sign-in-location-by-user-account-and-authenticating-application-xdr-7cb8f77d-c52f-4e46-b82f-3cf2e106224a-97e113e6.md) |  |
| [Brute Force Attack against GitHub Account](../content/microsoft-entra-id-brute-force-attack-against-github-account-xdr-97ad74c4-fdd9-4a3f-b6bf-5e28f4f71e06-131fe58b.md) |  |
| [Privileged Accounts - Sign in Failure Spikes](../content/microsoft-entra-id-privileged-accounts-sign-in-failure-spikes-xdr-34c5aff9-a8c2-4601-9654-c7e46342d03b-bfcad647.md) |  |
| [User Accounts - Sign in Failure due to CA Spikes](../content/microsoft-entra-id-user-accounts-sign-in-failure-due-to-ca-spikes-xdr-3a9d5ede-2b9d-43a2-acc4-d272321ff77c-bf4a0641.md) |  |

**In solution [SecurityThreatEssentialSolution](../solutions/securitythreatessentialsolution.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Threat Essentials - Time series anomaly for data size transferred to public internet](../content/securitythreatessentialsolution-threat-essentials-time-series-anomaly-for-data-size-transferred-to-p-xdr-b49a1093-cbf6-4973-89ac-2eef98f533c6-02607c52.md) |  |

**In solution [Web Session Essentials](../solutions/web-session-essentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Detect unauthorized data transfers using timeseries anomaly (ASIM Web Session)](../content/web-session-essentials-detect-unauthorized-data-transfers-using-timeseries-anomaly-asim-web-session-xdr-5965d3e7-8ed0-477c-9b42-e75d9237fab0-0e99c7e0.md) |  |

### Hunting Queries (9)

**In solution [DNS Essentials](../solutions/dns-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [[Anomaly] Anomalous Increase in DNS activity by clients (ASIM DNS Solution)](../content/dns-essentials-[anomaly]-anomalous-increase-in-dns-activity-by-clients-asim-dns-solution-50f0cdfb-8b01-4eca-823d-2bbe6b8a5b95-eb2b2313.md) |  |

**In solution [Network Session Essentials](../solutions/network-session-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Detect port misuse by anomaly (ASIM Network Session schema)](../content/network-session-essentials-detect-port-misuse-by-anomaly-asim-network-session-schema-906c20c6-b62c-4af7-be91-d7300e3bded2-d8a6fcbc.md) |  |

**In solution [UEBA Essentials](../solutions/ueba-essentials.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Anomalous High-Score Activity Triage](../content/ueba-essentials-anomalous-high-score-activity-triage-a7b8c9d0-e1f2-3456-7890-abcdef123456-fb3e9dc1.md) |  |
| [Anomaly Detection Trend Analysis](../content/ueba-essentials-anomaly-detection-trend-analysis-d0e1f2a3-b4c5-6789-0123-def456789012-8fe6ea06.md) |  |
| [Anomaly Template Distribution by Tactics and Techniques](../content/ueba-essentials-anomaly-template-distribution-by-tactics-and-techniques-b8c9d0e1-f2a3-4567-8901-bcdef2345678-bf92b782.md) |  |
| [Top Anomalous Source IP Triage](../content/ueba-essentials-top-anomalous-source-ip-triage-e1f2a3b4-c5d6-7890-1234-abcdef567890-63722402.md) |  |
| [UEBA Multi-Source Anomalous Activity Overview](../content/ueba-essentials-ueba-multi-source-anomalous-activity-overview-b2c3d4e5-f6g7-8901-bcde-fg2345678901-43dc4d3b.md) | `AnomalyTemplateName in "UEBA Anomalous Activity in GCP Audit Logs,UEBA Anomalous Activity in Okta_CL,UEBA Anomalous Authentication,UEBA Anomalous Logon in AwsCloudTrail,UEBA Anomalous MFA Failures in Okta_CL"` |
| [User-Centric Anomaly Investigation](../content/ueba-essentials-user-centric-anomaly-investigation-c9d0e1f2-a3b4-5678-9012-cdef34567890-0fcdf7d4.md) | `UserPrincipalName == "myuser@mydomain.com"` |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [User Accounts - Successful Sign in Spikes](../content/github-only-user-accounts-successful-sign-in-spikes-3c7fcea1-ec9f-4ea2-a555-156073b2d183-277cd450.md) |  |

### Workbooks (9)

**In solution [PCI DSS Compliance](../solutions/pci-dss-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PCIDSSCompliance](../content/pci-dss-compliance-pcidsscompliance-b201eb3d.md) |  |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AnomaliesVisualization](../content/soc-handbook-anomaliesvisualization-8cb75567.md) |  |
| [AnomalyData](../content/soc-handbook-anomalydata-44d72d0f.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Data Security - Sensitive Data Impact Assessment](../content/github-only-data-security-sensitive-data-impact-assessment-30fa7d6b.md) |  |
| [Data collection health monitoring](../content/github-only-data-collection-health-monitoring-e5a2d0d4.md) |  |
| [Firewall Log Optimization](../content/github-only-firewall-log-optimization-a253ac22.md) |  |
| [Microsoft Sentinel Optimization Workbook](../content/github-only-microsoft-sentinel-optimization-workbook-4f8d9513.md) |  |
| [SolarWinds Post Compromise Hunting](../content/github-only-solarwinds-post-compromise-hunting-75a81db2.md) |  |
| [User And Entity Behavior Analytics](../content/github-only-user-and-entity-behavior-analytics-9461c470.md) |  |

### Defender Workbooks (2)

**In solution [PCI DSS Compliance](../solutions/pci-dss-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [PCI DSS Compliance](../content/pci-dss-compliance-pci-dss-compliance-741b5044-a5e9-5460-b64c-697e2d9be3b0-bdc175fa.md) |  |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [AnomaliesVisulization](../content/soc-handbook-anomaliesvisulization-3fd46ee4-5c63-5663-8854-640a0ccd17ed-1994ad69.md) |  |

## Selection Criteria Summary (2 criteria, 2 total references)

References by type: 0 connectors, 2 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `AnomalyTemplateName in "UEBA Anomalous Activity in GCP Audit Logs,UEBA Anomalous Activity in Okta_CL,UEBA Anomalous Authentication,UEBA Anomalous Logon in AwsCloudTrail,UEBA Anomalous MFA Failures in Okta_CL"` | - | 1 | - | - | **1** |
| `UserPrincipalName == "myuser@mydomain.com"` | - | 1 | - | - | **1** |
| **Total** | **0** | **2** | **0** | **0** | **2** |

### AnomalyTemplateName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `UEBA Anomalous Activity in GCP Audit Logs` | - | 1 | - | - | **1** |
| `UEBA Anomalous Activity in Okta_CL` | - | 1 | - | - | **1** |
| `UEBA Anomalous Authentication` | - | 1 | - | - | **1** |
| `UEBA Anomalous Logon in AwsCloudTrail` | - | 1 | - | - | **1** |
| `UEBA Anomalous MFA Failures in Okta_CL` | - | 1 | - | - | **1** |

### UserPrincipalName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `myuser@mydomain.com` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

