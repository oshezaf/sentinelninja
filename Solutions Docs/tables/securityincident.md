# SecurityIncident

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for SecurityIncident table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Internal |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityincident) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)

## Schema (33 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityincident)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AdditionalData | dynamic | Additional data on the incident |
| AlertIds | dynamic | The IDs of the alerts related to the incident |
| BookmarkIds | dynamic | The IDs of the bookmarks related to the incident |
| Classification | string | The classification the incident was given when closed |
| ClassificationComment | string | Description of the reason the incident was closed |
| ClassificationReason | string | The classification reason the incident was given when closed |
| ClosedTime | datetime | Timestamp (UTC) of when the incident was last closed |
| Comments | dynamic | The comments added to the incident |
| CreatedTime | datetime | Timestamp (UTC) of when the incident was created |
| Description | string | The description of the incident |
| FirstActivityTime | datetime | Timestamp (UTC) of when the first activity in the incident occurred |
| FirstModifiedTime | datetime | Timestamp (UTC) of when the incident was first modified |
| IncidentName | string | The resource name of the incident |
| IncidentNumber | int | The sequential number of the incident |
| IncidentUrl | string | The URI to open the incident in Azure Sentinel portal |
| Labels | dynamic | The labels added to the incident |
| LastActivityTime | datetime | Timestamp (UTC) of when the last activity in the incident occurred |
| LastModifiedTime | datetime | Timestamp (UTC) of when the incident was last modified |
| ModifiedBy | string | The source of the change in the incident |
| Owner | dynamic | The user the incident is assigned to |
| ProviderIncidentId | string | The incident ID assigned by the incident provider |
| ProviderName | string | The name of the source provider that generated the incident |
| RelatedAnalyticRuleIds | dynamic | The IDs of the Analytic rules associated with the incident |
| Severity | string | The severity of the incident |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| Status | string | The status of the incident |
| Tasks | dynamic | The tasks added to the incident |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Timestamp (UTC) of when the incident was ingested |
| Title | string | The title of the incident |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [SecurityIncident Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityincident)

## Solutions (41)

This table is used by the following solutions:

- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [Azure Key Vault](../solutions/azure-key-vault.md)
- [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md)
- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [Cayosoft Guardian](../solutions/cayosoft-guardian.md)
- [Censys](../solutions/censys.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)
- [DORA Compliance](../solutions/dora-compliance.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)
- [Elliot by Vision](../solutions/elliot-by-vision.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md)
- [HIPAA Compliance](../solutions/hipaa-compliance.md)
- [Infoblox](../solutions/infoblox.md)
- [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md)
- [IoTOTThreatMonitoringwithDefenderforIoT](../solutions/iototthreatmonitoringwithdefenderforiot.md)
- [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md)
- [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [Microsoft Active Directory Tier Model](../solutions/microsoft-active-directory-tier-model.md)
- [Microsoft Defender Threat Intelligence](../solutions/microsoft-defender-threat-intelligence.md)
- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)
- [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [Recorded Future](../solutions/recorded-future.md)
- [ReversingLabs](../solutions/reversinglabs.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SOC-Process-Framework](../solutions/soc-process-framework.md)
- [SOCRadar](../solutions/socradar.md)
- [SentinelSOARessentials](../solutions/sentinelsoaressentials.md)
- [Standalone Content](../solutions/standalone-content.md)
- [StratoSecure](../solutions/stratosecure.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [ThreatAnalysis&Response](../solutions/threatanalysis&response.md)
- [ThreatConnect](../solutions/threatconnect.md)
- [UniFi Site Manager (CCF)](../solutions/unifi-site-manager-ccf.md)
- [Vectra XDR](../solutions/vectra-xdr.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)

---

## Content Items Using This Table (99)

### Analytic Rules (4)

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Malanta - IoPA contact not blocked within 24 hours](../content/malanta-pre-attack-intelligence-&-prevention-malanta-iopa-contact-not-blocked-within-24-hours-0f74d49b-3623-4aec-958d-21792b341bb9-43a83ae2.md) |  |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Insider Risk_High User Security Alert Correlations](../content/microsoftpurviewinsiderriskmanagement-insider-risk-high-user-security-alert-correlations-a4fb4255-f55b-4c24-b396-976ee075d406-d76ca4d2.md) |  |
| [Insider Risk_High User Security Incidents Correlation](../content/microsoftpurviewinsiderriskmanagement-insider-risk-high-user-security-incidents-correlation-28a75d10-9b75-4192-9863-e452c3ad24db-6bbae8c7.md) |  |

**In solution [SOCRadar](../solutions/socradar.md):** `Labels has "SOCRadar"`<br>`Labels has "Synced"`

| Analytic Rule |
|:-------------|
| [SOCRadar Unsynced Closed Incident](../content/socradar-socradar-unsynced-closed-incident-6e2f8d4b-5a71-4c9e-b3f6-8a1c9d4e7b2a-ea970a79.md) |

### Hunting Queries (2)

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):** `Title has_any "travel"`

| Hunting Query |
|:-------------|
| [Vision - location incidents with relay context, for analyst review](../content/elliot-by-vision-vision-location-incidents-with-relay-context,-for-analyst-review-9a4c2f70-1d6b-4b8e-a3f5-2c7e9d0b4a61-2435bad0.md) |

**In solution [SOCRadar](../solutions/socradar.md):** `Labels has "SOCRadar"`

| Hunting Query |
|:-------------|
| [SOCRadar Incident Correlation](../content/socradar-socradar-incident-correlation-3a665ce4-b824-4a79-861b-c9f80ab4daba-143cdc23.md) |

### Workbooks (68)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Log4jImpactAssessment](../content/apache-log4j-vulnerability-detection-log4jimpactassessment-68e9e1d6.md) |  |

**In solution [Azure Key Vault](../solutions/azure-key-vault.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AzureKeyVaultWorkbook](../content/azure-key-vault-azurekeyvaultworkbook-72b1692d.md) |  |

**In solution [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Workbook-AzureSQLSecurity](../content/azure-sql-database-solution-for-sentinel-workbook-azuresqlsecurity-2448278c.md) |  |

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `Severity == "High"`<br>`Title !contains "URL"`<br>`Title !contains "net"`<br>`Title !contains "normalization"`<br>`Title !contains "web"`<br>`Title contains "AAD"`<br>`Title contains "Account"`<br>`Title contains "Identity"`<br>`Title contains "Login"`<br>`Title contains "Sign"`<br>`Title contains "User"`<br>`Title contains "WAF"`<br>`Title contains "access"`<br>`Title contains "anti"`<br>`Title contains "app"`<br>`Title contains "auth"`<br>`Title contains "cert"`<br>`Title contains "certificate"`<br>`Title contains "cred"`<br>`Title contains "data"`<br>`Title contains "dns"`<br>`Title contains "dos"`<br>`Title contains "exploit"`<br>`Title contains "impersonate"`<br>`Title contains "inject"`<br>`Title contains "intrusion"`<br>`Title contains "key"`<br>`Title contains "mal"`<br>`Title contains "mining"`<br>`Title contains "password"`<br>`Title contains "program"`<br>`Title contains "secret"`<br>`Title contains "sensitive"`<br>`Title contains "service principal"`<br>`Title contains "tool"`<br>`Title contains "travel"`<br>`Title contains "virus"`<br>`Title contains "ware"`<br>`Title contains "worm"`

| Workbook |
|:-------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |

**In solution [Cayosoft Guardian](../solutions/cayosoft-guardian.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [WorkbookContent](../content/cayosoft-guardian-workbookcontent-32aebefa.md) |  |

**In solution [Censys](../solutions/censys.md):** `ModifiedBy contains "playbook - censys"`

| Workbook |
|:-------------|
| [Censys](../content/censys-censys-21c23ffd.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |  |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `Classification in "BenignPositive,FalsePositive,TruePositive,Undetermined"`<br>`Severity == "High"`<br>`Title contains "PII"`<br>`Title contains "USB"`<br>`Title contains "access"`<br>`Title contains "account"`<br>`Title contains "backdoor"`<br>`Title contains "beacon"`<br>`Title contains "brute"`<br>`Title contains "c2"`<br>`Title contains "confidential"`<br>`Title contains "cred"`<br>`Title contains "data"`<br>`Title contains "deny"`<br>`Title contains "drive"`<br>`Title contains "execution"`<br>`Title contains "exfil"`<br>`Title contains "exploit"`<br>`Title contains "file"`<br>`Title contains "intellectual"`<br>`Title contains "leak"`<br>`Title contains "logon"`<br>`Title contains "loss"`<br>`Title contains "media"`<br>`Title contains "removable"`<br>`Title contains "restricted"`<br>`Title contains "sensitive"`<br>`Title contains "shared"`<br>`Title contains "sign"`<br>`Title contains "software"`<br>`Title contains "spill"`<br>`Title contains "storage"`<br>`Title contains "test"`<br>`Title contains "tool"`<br>`Title contains "trojan"`<br>`Title contains "usb"`<br>`Title contains "virus"`<br>`Title contains "ware"`

| Workbook |
|:-------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) |

**In solution [DORA Compliance](../solutions/dora-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DORACompliance](../content/dora-compliance-doracompliance-21bcc12f.md) |  |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) |  |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSAThreatIntelligence](../content/dugganusa-threat-intelligence-dugganusathreatintelligence-9990ae2d.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):** `Classification in "BenignPositive,FalsePositive,TruePositive"`<br>`Classification !in "TruePositive,BenignPositive,FalsePositive"`<br>`Title has_any "travel"`<br>`Title startswith "VH LAB"`<br>`Title startswith "VH TEST"`

| Workbook |
|:-------------|
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [GDPRComplianceAndDataSecurity](../content/gdpr-compliance-&-data-security-gdprcomplianceanddatasecurity-a0958a9a.md) |  |

**In solution [GreyNoiseThreatIntelligence](../solutions/greynoisethreatintelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [GreyNoiseOverview](../content/greynoisethreatintelligence-greynoiseoverview-879c7a2d.md) |  |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [HIPAACompliance](../content/hipaa-compliance-hipaacompliance-3850f8c8.md) |  |

**In solution [Infoblox](../solutions/infoblox.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Infoblox_Lookup_Workbook](../content/infoblox-infoblox-lookup-workbook-5d6a67bf.md) |  |
| [Infoblox_Workbook](../content/infoblox-infoblox-workbook-0b2c239e.md) | `Title has "Infoblox - IQ for TD Insight"` |

**In solution [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [InfobloxSOCInsightsWorkbook](../content/infoblox-soc-insights-infobloxsocinsightsworkbook-004063d9.md) |  |

**In solution [IoTOTThreatMonitoringwithDefenderforIoT](../solutions/iototthreatmonitoringwithdefenderforiot.md):** `AdditionalData contains "T0801"`<br>`AdditionalData contains "T0803"`<br>`AdditionalData contains "T0806"`<br>`AdditionalData contains "T0807"`<br>`AdditionalData contains "T0809"`<br>`AdditionalData contains "T0811"`<br>`AdditionalData contains "T0814"`<br>`AdditionalData contains "T0816"`<br>`AdditionalData contains "T0817"`<br>`AdditionalData contains "T0821"`<br>`AdditionalData contains "T0822"`<br>`AdditionalData contains "T0826"`<br>`AdditionalData contains "T0828"`<br>`AdditionalData contains "T0831"`<br>`AdditionalData contains "T0836"`<br>`AdditionalData contains "T0838"`<br>`AdditionalData contains "T0839"`<br>`AdditionalData contains "T0842"`<br>`AdditionalData contains "T0843"`<br>`AdditionalData contains "T0845"`<br>`AdditionalData contains "T0846"`<br>`AdditionalData contains "T0847"`<br>`AdditionalData contains "T0848"`<br>`AdditionalData contains "T0849"`<br>`AdditionalData contains "T0851"`<br>`AdditionalData contains "T0855"`<br>`AdditionalData contains "T0857"`<br>`AdditionalData contains "T0858"`<br>`AdditionalData contains "T0859"`<br>`AdditionalData contains "T0861"`<br>`AdditionalData contains "T0863"`<br>`AdditionalData contains "T0865"`<br>`AdditionalData contains "T0866"`<br>`AdditionalData contains "T0867"`<br>`AdditionalData contains "T0869"`<br>`AdditionalData contains "T0871"`<br>`AdditionalData contains "T0874"`<br>`AdditionalData contains "T0874T0812"`<br>`AdditionalData contains "T0881"`<br>`AdditionalData contains "T0882"`<br>`AdditionalData contains "T0883"`<br>`AdditionalData contains "T0884"`<br>`AdditionalData contains "T0885"`<br>`AdditionalData contains "T0886"`<br>`AdditionalData contains "T0889"`<br>`Severity in "High,Low,Medium"`<br>`Title contains "(MDIoT)"`

| Workbook |
|:-------------|
| [IoTOTThreatMonitoringwithDefenderforIoT](../content/iototthreatmonitoringwithdefenderforiot-iototthreatmonitoringwithdefenderforiot-d8edfecb.md) |

**In solution [Lumen Defender Threat Feed](../solutions/lumen-defender-threat-feed.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Lumen-Threat-Feed-Overview](../content/lumen-defender-threat-feed-lumen-threat-feed-overview-139c887c.md) |  |

**In solution [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md):** `Classification in "BenignPositive,FalsePositive,TruePositive"`<br>`Classification has "IOC"`<br>`Classification has "IOPA"`<br>`Title !has "not blocked within"`<br>`Title !startswith "Malanta feed:"`<br>`Title has "Malanta"`<br>`Title startswith "Malanta"`

| Workbook |
|:-------------|
| [MalantaThreatIntelligence](../content/malanta-pre-attack-intelligence-&-prevention-malantathreatintelligence-d42afbf5.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |  |

**In solution [Microsoft Active Directory Tier Model](../solutions/microsoft-active-directory-tier-model.md):** `Severity in "High,Informational,Low,Medium"`

| Workbook |
|:-------------|
| [MicrosoftADTierModel](../content/microsoft-active-directory-tier-model-microsoftadtiermodel-3fad41c8.md) |

**In solution [Microsoft Defender Threat Intelligence](../solutions/microsoft-defender-threat-intelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MicrosoftThreatIntelligence](../content/microsoft-defender-threat-intelligence-microsoftthreatintelligence-e224017f.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):** `Classification == "TruePositive"`

| Workbook |
|:-------------|
| [MicrosoftDefenderForOffice365detectionsandinsights](../content/microsoft-defender-xdr-microsoftdefenderforoffice365detectionsandinsights-c34bc8fb.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [InsiderRiskManagement](../content/microsoftpurviewinsiderriskmanagement-insiderriskmanagement-37830b82.md) |  |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |  |

**In solution [Recorded Future](../solutions/recorded-future.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [RecordedFutureMalwareThreatHunting](../content/recorded-future-recordedfuturemalwarethreathunting-8c8ddaa1.md) |  |
| [RecordedFutureThreatActorHunting](../content/recorded-future-recordedfuturethreatactorhunting-26a6d59e.md) |  |

**In solution [ReversingLabs](../solutions/reversinglabs.md):** `Comments !contains "Comment created from playbook"`

| Workbook |
|:-------------|
| [ReversingLabs-CapabilitiesOverview](../content/reversinglabs-reversinglabs-capabilitiesoverview-cf6695da.md) |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AnalyticsEfficiency](../content/soc-handbook-analyticsefficiency-ba1ee629.md) |  |
| [AnomaliesVisualization](../content/soc-handbook-anomaliesvisualization-8cb75567.md) |  |
| [AnomalyData](../content/soc-handbook-anomalydata-44d72d0f.md) |  |
| [IncidentOverview](../content/soc-handbook-incidentoverview-c120b199.md) | `ModifiedBy != "Incident created from alert"` |
| [InvestigationInsights](../content/soc-handbook-investigationinsights-6227a80b.md) |  |
| [SecurityOperationsEfficiency](../content/soc-handbook-securityoperationsefficiency-d083776e.md) | `ModifiedBy !in "Alert Grouping,Fusion,Incident created from alert"` |
| [SentinelCentral](../content/soc-handbook-sentinelcentral-27b23efc.md) |  |

**In solution [SOC-Process-Framework](../solutions/soc-process-framework.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SOCIRPlanning](../content/soc-process-framework-socirplanning-18961eff.md) |  |
| [SOCProcessFramework](../content/soc-process-framework-socprocessframework-5c770df0.md) |  |
| [UpdateSOCMaturityScore](../content/soc-process-framework-updatesocmaturityscore-d96c410d.md) |  |

**In solution [SentinelSOARessentials](../solutions/sentinelsoaressentials.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AutomationHealth](../content/sentinelsoaressentials-automationhealth-09dce6f5.md) |  |
| [IncidentTasksWorkbook](../content/sentinelsoaressentials-incidenttasksworkbook-37a89581.md) | `Owner == "Unassigned"`<br>`Owner != "Unassigned"`<br>`Tasks != "[]"` |
| [SecurityOperationsEfficiency](../content/sentinelsoaressentials-securityoperationsefficiency-4e91f3d3.md) | `ModifiedBy !in "Alert Grouping,Fusion,Incident created from alert"` |

**In solution [StratoSecure](../solutions/stratosecure.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [StratoSecure_SOC](../content/stratosecure-stratosecure-soc-464ce49d.md) |  |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ThreatIntelligence](../content/threat-intelligence-threatintelligence-3dd5d2b4.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ThreatIntelligenceNew](../content/threat-intelligence-new-threatintelligencenew-535206c7.md) |  |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DynamicThreatModeling&Response](../content/threatanalysis&response-dynamicthreatmodeling&response-54123c47.md) |  |

**In solution [ThreatConnect](../solutions/threatconnect.md):** `SourceSystem startswith "ThreatConnect-"`

| Workbook |
|:-------------|
| [ThreatConnectOverview](../content/threatconnect-threatconnectoverview-c70716b8.md) |

**In solution [UniFi Site Manager (CCF)](../solutions/unifi-site-manager-ccf.md):** `Title contains "Critical"`<br>`Title contains "IPS"`<br>`Title contains "adopted"`<br>`Title contains "data connector"`<br>`Title contains "log shipping"`<br>`Title startswith "UniFi Site Manager"`

| Workbook |
|:-------------|
| [UnifiSiteManager](../content/unifi-site-manager-ccf-unifisitemanager-eafe5588.md) |

**In solution [Vectra XDR](../solutions/vectra-xdr.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [VectraRUXDetectionTimeline](../content/vectra-xdr-vectraruxdetectiontimeline-0e8c0b9f.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `AdditionalData contains "Microsoft Defender for Endpoint"`

| Workbook |
|:-------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [AMA migration tracker](../content/github-only-ama-migration-tracker-d81c8f00.md) |  |
| [Advanced Workbook Concepts](../content/github-only-advanced-workbook-concepts-92a4c50b.md) |  |
| [Analytics Efficiency](../content/github-only-analytics-efficiency-83fc3cb8.md) |  |
| [Analytics Health & Audit](../content/github-only-analytics-health-&-audit-c03e6850.md) |  |
| [Azure Key Vault Security](../content/github-only-azure-key-vault-security-eec4c183.md) |  |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) |  |
| [Incident Tasks Workbook](../content/github-only-incident-tasks-workbook-66259c86.md) | `Owner == "Unassigned"`<br>`Owner != "Unassigned"`<br>`Tasks != "[]"` |
| [Investigation Insights](../content/github-only-investigation-insights-d9dbec57.md) |  |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) | `Classification in "BenignPositive,FalsePositive,TruePositive,Undetermined"` |
| [Microsoft Sentinel Optimization Workbook](../content/github-only-microsoft-sentinel-optimization-workbook-4f8d9513.md) | `ModifiedBy !has "automation"`<br>`ModifiedBy !has "automation rule"`<br>`ModifiedBy !has "playbook"`<br>`ModifiedBy has "automation"`<br>`ModifiedBy has_any "playbook"`<br>`Tasks != "[]"` |
| [Security Operations Efficiency](../content/github-only-security-operations-efficiency-416c43df.md) | `ModifiedBy !in "Alert Grouping,Fusion,Incident created from alert"` |
| [Sentinel Central](../content/github-only-sentinel-central-1e8e85ae.md) |  |
| [Sentinel Workspace Recon Tools](../content/github-only-sentinel-workspace-recon-tools-a6023dc5.md) |  |
| [Threat Intelligence](../content/github-only-threat-intelligence-f4adda0b.md) |  |
| [User Analytics](../content/github-only-user-analytics-431a02ba.md) |  |
| [User And Entity Behavior Analytics](../content/github-only-user-and-entity-behavior-analytics-9461c470.md) |  |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) |  |

### Defender Workbooks (17)

**In solution [Azure Key Vault](../solutions/azure-key-vault.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Azure Key Vault Security](../content/azure-key-vault-azure-key-vault-security-ee5fd11b-dc37-50a1-a63d-5a9428fc20f0-31d125e6.md) |  |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |  |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `Classification in "BenignPositive,FalsePositive,TruePositive,Undetermined"`<br>`Severity == "High"`<br>`Title contains "PII"`<br>`Title contains "USB"`<br>`Title contains "access"`<br>`Title contains "account"`<br>`Title contains "backdoor"`<br>`Title contains "beacon"`<br>`Title contains "brute"`<br>`Title contains "c2"`<br>`Title contains "confidential"`<br>`Title contains "cred"`<br>`Title contains "data"`<br>`Title contains "deny"`<br>`Title contains "drive"`<br>`Title contains "execution"`<br>`Title contains "exfil"`<br>`Title contains "exploit"`<br>`Title contains "file"`<br>`Title contains "intellectual"`<br>`Title contains "leak"`<br>`Title contains "logon"`<br>`Title contains "loss"`<br>`Title contains "media"`<br>`Title contains "removable"`<br>`Title contains "restricted"`<br>`Title contains "sensitive"`<br>`Title contains "shared"`<br>`Title contains "sign"`<br>`Title contains "software"`<br>`Title contains "spill"`<br>`Title contains "storage"`<br>`Title contains "test"`<br>`Title contains "tool"`<br>`Title contains "trojan"`<br>`Title contains "usb"`<br>`Title contains "virus"`<br>`Title contains "ware"`

| Content Item |
|:-------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) |

**In solution [DORA Compliance](../solutions/dora-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [DORA Compliance Workbook (Preview)](../content/dora-compliance-dora-compliance-workbook-preview-ee40cbe9-c36a-5a73-80a2-5dadefae5d03-93d521be.md) |  |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |  |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |  |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [HIPAA Compliance Workbook (Preview)](../content/hipaa-compliance-hipaa-compliance-workbook-preview-30cac020-0a57-5d5b-abeb-282bc1b66a9d-2108bec2.md) |  |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |  |

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):** `Classification == "TruePositive"`

| Content Item |
|:-------------|
| [Microsoft Defender for Office 365 Detections and Insights](../content/microsoft-defender-xdr-microsoft-defender-for-office-365-detections-and-insights-e39952df-ba60-50cf-80f6-76f7a2ebf57c-6e21dedc.md) |

**In solution [MicrosoftPurviewInsiderRiskManagement](../solutions/microsoftpurviewinsiderriskmanagement.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Insider Risk Management](../content/microsoftpurviewinsiderriskmanagement-insider-risk-management-a64cd54c-4dbc-5796-854d-1516c9fe1892-0584c18a.md) |  |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |  |

**In solution [SentinelSOARessentials](../solutions/sentinelsoaressentials.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Automation health](../content/sentinelsoaressentials-automation-health-08ca7ffc-dcee-5754-9257-0f267d99ff02-7b24e03a.md) |  |
| [Incident Tasks Workbook](../content/sentinelsoaressentials-incident-tasks-workbook-8c6c41b0-1c44-59fa-87ce-be87def92069-2f68f0a7.md) |  |
| [Security Operations Efficiency](../content/sentinelsoaressentials-security-operations-efficiency-0e463800-898b-56a8-bc5d-5e130875634b-73547077.md) | `ModifiedBy !in "Alert Grouping,Fusion,Incident created from alert"` |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Threat Intelligence](../content/threat-intelligence-new-threat-intelligence-95ed1b54-3b77-50d2-931c-ec25a70092ba-effb3eca.md) |  |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Dynamic Threat Modeling Response](../content/threatanalysis&response-dynamic-threat-modeling-response-10651302-bb47-53a9-a6d8-ad6134d83582-5ac6388b.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `AdditionalData contains "Microsoft Defender for Endpoint"`

| Content Item |
|:-------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |

## Selection Criteria Summary (21 criteria, 28 total references)

References by type: 0 connectors, 28 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `ModifiedBy !in "Alert Grouping,Fusion,Incident created from alert"` | - | 4 | - | - | **4** |
| `Classification in "BenignPositive,FalsePositive,TruePositive,Undetermined"`<br>`Severity == "High"`<br>`Title contains "PII"`<br>`Title contains "USB"`<br>`Title contains "access"`<br>`Title contains "account"`<br>`Title contains "backdoor"`<br>`Title contains "beacon"`<br>`Title contains "brute"`<br>`Title contains "c2"`<br>`Title contains "confidential"`<br>`Title contains "cred"`<br>`Title contains "data"`<br>`Title contains "deny"`<br>`Title contains "drive"`<br>`Title contains "execution"`<br>`Title contains "exfil"`<br>`Title contains "exploit"`<br>`Title contains "file"`<br>`Title contains "intellectual"`<br>`Title contains "leak"`<br>`Title contains "logon"`<br>`Title contains "loss"`<br>`Title contains "media"`<br>`Title contains "removable"`<br>`Title contains "restricted"`<br>`Title contains "sensitive"`<br>`Title contains "shared"`<br>`Title contains "sign"`<br>`Title contains "software"`<br>`Title contains "spill"`<br>`Title contains "storage"`<br>`Title contains "test"`<br>`Title contains "tool"`<br>`Title contains "trojan"`<br>`Title contains "usb"`<br>`Title contains "virus"`<br>`Title contains "ware"` | - | 2 | - | - | **2** |
| `Classification == "TruePositive"` | - | 2 | - | - | **2** |
| `Owner == "Unassigned"`<br>`Owner != "Unassigned"`<br>`Tasks != "[]"` | - | 2 | - | - | **2** |
| `AdditionalData contains "Microsoft Defender for Endpoint"` | - | 2 | - | - | **2** |
| `Labels has "SOCRadar"`<br>`Labels has "Synced"` | - | 1 | - | - | **1** |
| `Title has_any "travel"` | - | 1 | - | - | **1** |
| `Labels has "SOCRadar"` | - | 1 | - | - | **1** |
| `Severity == "High"`<br>`Title !contains "URL"`<br>`Title !contains "net"`<br>`Title !contains "normalization"`<br>`Title !contains "web"`<br>`Title contains "AAD"`<br>`Title contains "Account"`<br>`Title contains "Identity"`<br>`Title contains "Login"`<br>`Title contains "Sign"`<br>`Title contains "User"`<br>`Title contains "WAF"`<br>`Title contains "access"`<br>`Title contains "anti"`<br>`Title contains "app"`<br>`Title contains "auth"`<br>`Title contains "cert"`<br>`Title contains "certificate"`<br>`Title contains "cred"`<br>`Title contains "data"`<br>`Title contains "dns"`<br>`Title contains "dos"`<br>`Title contains "exploit"`<br>`Title contains "impersonate"`<br>`Title contains "inject"`<br>`Title contains "intrusion"`<br>`Title contains "key"`<br>`Title contains "mal"`<br>`Title contains "mining"`<br>`Title contains "password"`<br>`Title contains "program"`<br>`Title contains "secret"`<br>`Title contains "sensitive"`<br>`Title contains "service principal"`<br>`Title contains "tool"`<br>`Title contains "travel"`<br>`Title contains "virus"`<br>`Title contains "ware"`<br>`Title contains "worm"` | - | 1 | - | - | **1** |
| `ModifiedBy contains "playbook - censys"` | - | 1 | - | - | **1** |
| `Classification in "BenignPositive,FalsePositive,TruePositive"`<br>`Classification !in "TruePositive,BenignPositive,FalsePositive"`<br>`Title has_any "travel"`<br>`Title startswith "VH LAB"`<br>`Title startswith "VH TEST"` | - | 1 | - | - | **1** |
| `Title has "Infoblox - IQ for TD Insight"` | - | 1 | - | - | **1** |
| `AdditionalData contains "T0801"`<br>`AdditionalData contains "T0803"`<br>`AdditionalData contains "T0806"`<br>`AdditionalData contains "T0807"`<br>`AdditionalData contains "T0809"`<br>`AdditionalData contains "T0811"`<br>`AdditionalData contains "T0814"`<br>`AdditionalData contains "T0816"`<br>`AdditionalData contains "T0817"`<br>`AdditionalData contains "T0821"`<br>`AdditionalData contains "T0822"`<br>`AdditionalData contains "T0826"`<br>`AdditionalData contains "T0828"`<br>`AdditionalData contains "T0831"`<br>`AdditionalData contains "T0836"`<br>`AdditionalData contains "T0838"`<br>`AdditionalData contains "T0839"`<br>`AdditionalData contains "T0842"`<br>`AdditionalData contains "T0843"`<br>`AdditionalData contains "T0845"`<br>`AdditionalData contains "T0846"`<br>`AdditionalData contains "T0847"`<br>`AdditionalData contains "T0848"`<br>`AdditionalData contains "T0849"`<br>`AdditionalData contains "T0851"`<br>`AdditionalData contains "T0855"`<br>`AdditionalData contains "T0857"`<br>`AdditionalData contains "T0858"`<br>`AdditionalData contains "T0859"`<br>`AdditionalData contains "T0861"`<br>`AdditionalData contains "T0863"`<br>`AdditionalData contains "T0865"`<br>`AdditionalData contains "T0866"`<br>`AdditionalData contains "T0867"`<br>`AdditionalData contains "T0869"`<br>`AdditionalData contains "T0871"`<br>`AdditionalData contains "T0874"`<br>`AdditionalData contains "T0874T0812"`<br>`AdditionalData contains "T0881"`<br>`AdditionalData contains "T0882"`<br>`AdditionalData contains "T0883"`<br>`AdditionalData contains "T0884"`<br>`AdditionalData contains "T0885"`<br>`AdditionalData contains "T0886"`<br>`AdditionalData contains "T0889"`<br>`Severity in "High,Low,Medium"`<br>`Title contains "(MDIoT)"` | - | 1 | - | - | **1** |
| `Classification in "BenignPositive,FalsePositive,TruePositive"`<br>`Classification has "IOC"`<br>`Classification has "IOPA"`<br>`Title !has "not blocked within"`<br>`Title !startswith "Malanta feed:"`<br>`Title has "Malanta"`<br>`Title startswith "Malanta"` | - | 1 | - | - | **1** |
| `Severity in "High,Informational,Low,Medium"` | - | 1 | - | - | **1** |
| `Comments !contains "Comment created from playbook"` | - | 1 | - | - | **1** |
| `ModifiedBy != "Incident created from alert"` | - | 1 | - | - | **1** |
| `SourceSystem startswith "ThreatConnect-"` | - | 1 | - | - | **1** |
| `Title contains "Critical"`<br>`Title contains "IPS"`<br>`Title contains "adopted"`<br>`Title contains "data connector"`<br>`Title contains "log shipping"`<br>`Title startswith "UniFi Site Manager"` | - | 1 | - | - | **1** |
| `Classification in "BenignPositive,FalsePositive,TruePositive,Undetermined"` | - | 1 | - | - | **1** |
| `ModifiedBy !has "automation"`<br>`ModifiedBy !has "automation rule"`<br>`ModifiedBy !has "playbook"`<br>`ModifiedBy has "automation"`<br>`ModifiedBy has_any "playbook"`<br>`Tasks != "[]"` | - | 1 | - | - | **1** |
| **Total** | **0** | **28** | **0** | **0** | **28** |

### AdditionalData

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains Microsoft Defender for Endpoint` | - | 2 | - | - | **2** |
| `contains T0801` | - | 1 | - | - | **1** |
| `contains T0803` | - | 1 | - | - | **1** |
| `contains T0806` | - | 1 | - | - | **1** |
| `contains T0807` | - | 1 | - | - | **1** |
| `contains T0809` | - | 1 | - | - | **1** |
| `contains T0811` | - | 1 | - | - | **1** |
| `contains T0814` | - | 1 | - | - | **1** |
| `contains T0816` | - | 1 | - | - | **1** |
| `contains T0817` | - | 1 | - | - | **1** |
| `contains T0821` | - | 1 | - | - | **1** |
| `contains T0822` | - | 1 | - | - | **1** |
| `contains T0826` | - | 1 | - | - | **1** |
| `contains T0828` | - | 1 | - | - | **1** |
| `contains T0831` | - | 1 | - | - | **1** |
| `contains T0836` | - | 1 | - | - | **1** |
| `contains T0838` | - | 1 | - | - | **1** |
| `contains T0839` | - | 1 | - | - | **1** |
| `contains T0842` | - | 1 | - | - | **1** |
| `contains T0843` | - | 1 | - | - | **1** |
| `contains T0845` | - | 1 | - | - | **1** |
| `contains T0846` | - | 1 | - | - | **1** |
| `contains T0847` | - | 1 | - | - | **1** |
| `contains T0848` | - | 1 | - | - | **1** |
| `contains T0849` | - | 1 | - | - | **1** |
| `contains T0851` | - | 1 | - | - | **1** |
| `contains T0855` | - | 1 | - | - | **1** |
| `contains T0857` | - | 1 | - | - | **1** |
| `contains T0858` | - | 1 | - | - | **1** |
| `contains T0859` | - | 1 | - | - | **1** |
| `contains T0861` | - | 1 | - | - | **1** |
| `contains T0863` | - | 1 | - | - | **1** |
| `contains T0865` | - | 1 | - | - | **1** |
| `contains T0866` | - | 1 | - | - | **1** |
| `contains T0867` | - | 1 | - | - | **1** |
| `contains T0869` | - | 1 | - | - | **1** |
| `contains T0871` | - | 1 | - | - | **1** |
| `contains T0874` | - | 1 | - | - | **1** |
| `contains T0874T0812` | - | 1 | - | - | **1** |
| `contains T0881` | - | 1 | - | - | **1** |
| `contains T0882` | - | 1 | - | - | **1** |
| `contains T0883` | - | 1 | - | - | **1** |
| `contains T0884` | - | 1 | - | - | **1** |
| `contains T0885` | - | 1 | - | - | **1** |
| `contains T0886` | - | 1 | - | - | **1** |
| `contains T0889` | - | 1 | - | - | **1** |

### Classification

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `TruePositive` | - | 7 | - | - | **7** |
| `BenignPositive` | - | 5 | - | - | **5** |
| `FalsePositive` | - | 5 | - | - | **5** |
| `Undetermined` | - | 3 | - | - | **3** |
| `!= TruePositive` | - | 1 | - | - | **1** |
| `!= BenignPositive` | - | 1 | - | - | **1** |
| `!= FalsePositive` | - | 1 | - | - | **1** |
| `has IOC` | - | 1 | - | - | **1** |
| `has IOPA` | - | 1 | - | - | **1** |

### Comments

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!contains Comment created from playbook` | - | 1 | - | - | **1** |

### Labels

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has SOCRadar` | - | 2 | - | - | **2** |
| `has Synced` | - | 1 | - | - | **1** |

### ModifiedBy

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= Incident created from alert` | - | 5 | - | - | **5** |
| `!= Alert Grouping` | - | 4 | - | - | **4** |
| `!= Fusion` | - | 4 | - | - | **4** |
| `contains playbook - censys` | - | 1 | - | - | **1** |
| `!has automation` | - | 1 | - | - | **1** |
| `!has automation rule` | - | 1 | - | - | **1** |
| `!has playbook` | - | 1 | - | - | **1** |
| `has automation` | - | 1 | - | - | **1** |
| `has_any playbook` | - | 1 | - | - | **1** |

### Owner

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Unassigned` | - | 2 | - | - | **2** |
| `!= Unassigned` | - | 2 | - | - | **2** |

### Severity

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `High` | - | 5 | - | - | **5** |
| `Low` | - | 2 | - | - | **2** |
| `Medium` | - | 2 | - | - | **2** |
| `Informational` | - | 1 | - | - | **1** |

### SourceSystem

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `startswith ThreatConnect-` | - | 1 | - | - | **1** |

### Tasks

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!= []` | - | 3 | - | - | **3** |

### Title

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains access` | - | 3 | - | - | **3** |
| `contains cred` | - | 3 | - | - | **3** |
| `contains data` | - | 3 | - | - | **3** |
| `contains exploit` | - | 3 | - | - | **3** |
| `contains sensitive` | - | 3 | - | - | **3** |
| `contains tool` | - | 3 | - | - | **3** |
| `contains virus` | - | 3 | - | - | **3** |
| `contains ware` | - | 3 | - | - | **3** |
| `has_any travel` | - | 2 | - | - | **2** |
| `contains PII` | - | 2 | - | - | **2** |
| `contains USB` | - | 2 | - | - | **2** |
| `contains account` | - | 2 | - | - | **2** |
| `contains backdoor` | - | 2 | - | - | **2** |
| `contains beacon` | - | 2 | - | - | **2** |
| `contains brute` | - | 2 | - | - | **2** |
| `contains c2` | - | 2 | - | - | **2** |
| `contains confidential` | - | 2 | - | - | **2** |
| `contains deny` | - | 2 | - | - | **2** |
| `contains drive` | - | 2 | - | - | **2** |
| `contains execution` | - | 2 | - | - | **2** |
| `contains exfil` | - | 2 | - | - | **2** |
| `contains file` | - | 2 | - | - | **2** |
| `contains intellectual` | - | 2 | - | - | **2** |
| `contains leak` | - | 2 | - | - | **2** |
| `contains logon` | - | 2 | - | - | **2** |
| `contains loss` | - | 2 | - | - | **2** |
| `contains media` | - | 2 | - | - | **2** |
| `contains removable` | - | 2 | - | - | **2** |
| `contains restricted` | - | 2 | - | - | **2** |
| `contains shared` | - | 2 | - | - | **2** |
| `contains sign` | - | 2 | - | - | **2** |
| `contains software` | - | 2 | - | - | **2** |
| `contains spill` | - | 2 | - | - | **2** |
| `contains storage` | - | 2 | - | - | **2** |
| `contains test` | - | 2 | - | - | **2** |
| `contains trojan` | - | 2 | - | - | **2** |
| `contains usb` | - | 2 | - | - | **2** |
| `!contains URL` | - | 1 | - | - | **1** |
| `!contains net` | - | 1 | - | - | **1** |
| `!contains normalization` | - | 1 | - | - | **1** |
| `!contains web` | - | 1 | - | - | **1** |
| `contains AAD` | - | 1 | - | - | **1** |
| `contains Account` | - | 1 | - | - | **1** |
| `contains Identity` | - | 1 | - | - | **1** |
| `contains Login` | - | 1 | - | - | **1** |
| `contains Sign` | - | 1 | - | - | **1** |
| `contains User` | - | 1 | - | - | **1** |
| `contains WAF` | - | 1 | - | - | **1** |
| `contains anti` | - | 1 | - | - | **1** |
| `contains app` | - | 1 | - | - | **1** |
| `contains auth` | - | 1 | - | - | **1** |
| `contains cert` | - | 1 | - | - | **1** |
| `contains certificate` | - | 1 | - | - | **1** |
| `contains dns` | - | 1 | - | - | **1** |
| `contains dos` | - | 1 | - | - | **1** |
| `contains impersonate` | - | 1 | - | - | **1** |
| `contains inject` | - | 1 | - | - | **1** |
| `contains intrusion` | - | 1 | - | - | **1** |
| `contains key` | - | 1 | - | - | **1** |
| `contains mal` | - | 1 | - | - | **1** |
| `contains mining` | - | 1 | - | - | **1** |
| `contains password` | - | 1 | - | - | **1** |
| `contains program` | - | 1 | - | - | **1** |
| `contains secret` | - | 1 | - | - | **1** |
| `contains service principal` | - | 1 | - | - | **1** |
| `contains travel` | - | 1 | - | - | **1** |
| `contains worm` | - | 1 | - | - | **1** |
| `startswith VH LAB` | - | 1 | - | - | **1** |
| `startswith VH TEST` | - | 1 | - | - | **1** |
| `has Infoblox - IQ for TD Insight` | - | 1 | - | - | **1** |
| `contains (MDIoT)` | - | 1 | - | - | **1** |
| `!has not blocked within` | - | 1 | - | - | **1** |
| `!startswith Malanta feed:` | - | 1 | - | - | **1** |
| `has Malanta` | - | 1 | - | - | **1** |
| `startswith Malanta` | - | 1 | - | - | **1** |
| `contains Critical` | - | 1 | - | - | **1** |
| `contains IPS` | - | 1 | - | - | **1** |
| `contains adopted` | - | 1 | - | - | **1** |
| `contains data connector` | - | 1 | - | - | **1** |
| `contains log shipping` | - | 1 | - | - | **1** |
| `startswith UniFi Site Manager` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

