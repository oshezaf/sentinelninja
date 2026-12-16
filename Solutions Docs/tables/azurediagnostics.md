# AzureDiagnostics

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for AzureDiagnostics table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Various |
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azurediagnostics) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (169 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azurediagnostics)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _ResourceId | String | A unique identifier for the resource that the record is associated with |
| action_id_s | String |  |
| action_name_s | String |  |
| action_s | String |  |
| ActivityId_g | Guid |  |
| AdditionalFields |  |  |
| AdHocOrScheduledJob_s | String |  |
| application_name_s | String |  |
| audit_schema_version_d | Double |  |
| avg_cpu_percent_s | String |  |
| avg_mean_time_s | String |  |
| backendHostname_s | String |  |
| Caller_s | String |  |
| callerId_s | String |  |
| CallerIPAddress | String |  |
| calls_s | String |  |
| Category | String |  |
| client_ip_s | String |  |
| clientInfo_s | String |  |
| clientIP_s | String |  |
| clientIpAddress_s | String |  |
| clientPort_d | Double |  |
| code_s | String |  |
| collectionName_s | String |  |
| conditions_destinationIP_s | String |  |
| conditions_destinationPortRange_s | String |  |
| conditions_None_s | String |  |
| conditions_protocols_s | String |  |
| conditions_sourceIP_s | String |  |
| conditions_sourcePortRange_s | String |  |
| CorrelationId | String |  |
| count_executions_d | Double |  |
| cpu_time_d | Double |  |
| database_name_s | String |  |
| database_principal_name_s | String |  |
| DatabaseName_s | String |  |
| db_id_s | String |  |
| direction_s | String |  |
| dop_d | Double |  |
| duration_d | Double |  |
| duration_milliseconds_d | Double |  |
| DurationMs | BigInt |  |
| ElasticPoolName_s | String |  |
| endTime_t | DateTime |  |
| Environment_s | String |  |
| error_code_s | String |  |
| error_message_s | String |  |
| errorLevel_s | String |  |
| event_class_s | String |  |
| event_s | String |  |
| event_subclass_s | String |  |
| event_time_t | DateTime |  |
| EventName_s | String |  |
| execution_type_d | Double |  |
| executionInfo_endTime_t | DateTime |  |
| executionInfo_exitCode_d | Double |  |
| executionInfo_startTime_t | DateTime |  |
| host_s | String |  |
| httpMethod_s | String |  |
| httpStatus_d | Double |  |
| httpStatusCode_d | Double |  |
| httpStatusCode_s | String |  |
| httpVersion_s | String |  |
| id_s | String |  |
| identity_claim_appid_g | Guid |  |
| identity_claim_ipaddr_s | String |  |
| instanceId_s | String |  |
| interval_end_time_d | Double |  |
| interval_start_time_d | Double |  |
| ip_s | String |  |
| is_column_permission_s | String |  |
| isAccessPolicyMatch_b | Bool |  |
| JobDurationInSecs_s | String |  |
| JobFailureCode_s | String |  |
| JobId_g | Guid |  |
| jobId_s | String |  |
| JobOperation_s | String |  |
| JobOperationSubType_s | String |  |
| JobStartDateTime_s | String |  |
| JobStatus_s | String |  |
| JobUniqueId_g | Guid |  |
| Level | String |  |
| log_bytes_used_d | Double |  |
| logical_io_reads_d | Double |  |
| logical_io_writes_d | Double |  |
| LogicalServerName_s | String |  |
| macAddress_s | String |  |
| matchedConnections_d | Double |  |
| max_cpu_time_d | Double |  |
| max_dop_d | Double |  |
| max_duration_d | Double |  |
| max_log_bytes_used_d | Double |  |
| max_logical_io_reads_d | Double |  |
| max_logical_io_writes_d | Double |  |
| max_num_physical_io_reads_d | Double |  |
| max_physical_io_reads_d | Double |  |
| max_query_max_used_memory_d | Double |  |
| max_rowcount_d | Double |  |
| max_time_s | String |  |
| mean_time_s | String |  |
| Message | String |  |
| min_time_s | String |  |
| msg_s | String |  |
| num_physical_io_reads_d | Double |  |
| object_id_d | Double |  |
| object_name_s | String |  |
| OperationName | String |  |
| OperationVersion | String |  |
| partitionKey_s | String |  |
| physical_io_reads_d | Double |  |
| plan_id_d | Double |  |
| policy_s | String |  |
| policyMode_s | String |  |
| primaryIPv4Address_s | String |  |
| priority_d | Double |  |
| properties_enabledForDeployment_b | Bool |  |
| properties_enabledForDiskEncryption_b | Bool |  |
| properties_enabledForTemplateDeployment_b | Bool |  |
| properties_s | String |  |
| properties_sku_Family_s | String |  |
| properties_sku_Name_s | String |  |
| properties_tenantId_g | Guid |  |
| query_hash_s | String |  |
| query_id_d | Double |  |
| query_max_used_memory_d | Double |  |
| query_plan_hash_s | String |  |
| query_time_d | Double |  |
| querytext_s | String |  |
| receivedBytes_d | Double |  |
| Region_s | String |  |
| requestCharge_s | String |  |
| requestQuery_s | String |  |
| requestResourceId_s | String |  |
| requestResourceType_s | String |  |
| requestUri_s | String |  |
| reserved_storage_mb_s | String |  |
| Resource | String |  |
| resource_actionName_s | String |  |
| resource_location_s | String |  |
| resource_originRunId_s | String |  |
| resource_resourceGroupName_s | String |  |
| resource_runId_s | String |  |
| resource_subscriptionId_g | Guid |  |
| resource_triggerName_s | String |  |
| resource_workflowId_g | Guid |  |
| resource_workflowName_s | String |  |
| ResourceGroup | String |  |
| ResourceProvider | String |  |
| ResourceType | String |  |
| response_rows_d | Double |  |
| resultCode_s | String |  |
| ResultDescription | String |  |
| resultDescription_ChildJobs_s | String |  |
| resultDescription_ErrorJobs_s | String |  |
| resultMessage_s | String |  |
| ResultSignature | String |  |
| ResultType | String |  |
| rootCauseAnalysis_s | String |  |
| routingRuleName_s | String |  |
| rowcount_d | Double |  |
| ruleName_s | String |  |
| RunbookName_s | String |  |
| RunOn_s | String |  |
| schema_name_s | String |  |
| sentBytes_d | Double |  |
| sequence_group_id_g | Guid |  |
| sequence_number_d | Double |  |
| server_principal_sid_s | String |  |
| session_id_d | Double |  |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [AzureDiagnostics Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azurediagnostics)

## Solutions (39)

This table is used by the following solutions:

- [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md)
- [Azure Batch Account](../solutions/azure-batch-account.md)
- [Azure Cognitive Search](../solutions/azure-cognitive-search.md)
- [Azure DDoS Protection](../solutions/azure-ddos-protection.md)
- [Azure Data Lake Storage Gen1](../solutions/azure-data-lake-storage-gen1.md)
- [Azure Event Hubs](../solutions/azure-event-hubs.md)
- [Azure Firewall](../solutions/azure-firewall.md)
- [Azure Key Vault](../solutions/azure-key-vault.md)
- [Azure Logic Apps](../solutions/azure-logic-apps.md)
- [Azure Network Security Groups](../solutions/azure-network-security-groups.md)
- [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md)
- [Azure Service Bus](../solutions/azure-service-bus.md)
- [Azure Stream Analytics](../solutions/azure-stream-analytics.md)
- [Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md)
- [Azure kubernetes Service](../solutions/azure-kubernetes-service.md)
- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [Cloud Service Threat Protection Essentials](../solutions/cloud-service-threat-protection-essentials.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md)
- [DPDP Compliance](../solutions/dpdp-compliance.md)
- [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md)
- [Elliot by Vision](../solutions/elliot-by-vision.md)
- [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md)
- [HIPAA Compliance](../solutions/hipaa-compliance.md)
- [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md)
- [Legacy IOC based Threat Protection](../solutions/legacy-ioc-based-threat-protection.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [PCI DSS Compliance](../solutions/pci-dss-compliance.md)
- [SOC Handbook](../solutions/soc-handbook.md)
- [SentinelSOARessentials](../solutions/sentinelsoaressentials.md)
- [Standalone Content](../solutions/standalone-content.md)
- [Threat Intelligence](../solutions/threat-intelligence.md)
- [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md)
- [ThreatAnalysis&Response](../solutions/threatanalysis&response.md)
- [Web Shells Threat Protection](../solutions/web-shells-threat-protection.md)
- [Whisper](../solutions/whisper.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)
- [Zinc Open Source](../solutions/zinc-open-source.md)

## Connectors (14)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Azure Batch Account](../connectors/azurebatchaccount-ccp.md) | `ResourceProvider == "MICROSOFT.BATCH"` |
| [Azure Cognitive Search](../connectors/azurecognitivesearch-ccp.md) | `ResourceProvider == "MICROSOFT.SEARCH"` |
| [Azure Data Lake Storage Gen1](../connectors/azuredatalakestoragegen1-ccp.md) | `ResourceProvider == "MICROSOFT.DATALAKESTORE"` |
| [Azure Event Hub](../connectors/azureeventhub-ccp.md) | `ResourceProvider == "MICROSOFT.EVENTHUB"` |
| [Azure Firewall](../connectors/azurefirewall.md) | `ResourceType == "AZUREFIREWALLS"` |
| [Azure Key Vault](../connectors/azurekeyvault.md) | `ResourceProvider == "MICROSOFT.KEYVAULT"` |
| [Azure Kubernetes Service (AKS)](../connectors/azurekubernetes.md) | `Category in "cluster-autoscaler,guard,kube-apiserver,kube-audit,kube-audit-admin,kube-controller-manager,kube-scheduler"` |
| [Azure Logic Apps](../connectors/azurelogicapps-ccp.md) | `ResourceProvider == "MICROSOFT.LOGIC"` |
| [Network Security Groups](../connectors/azurensg.md) | `Category in "NetworkSecurityGroupEvent,NetworkSecurityGroupRuleCounter"` |
| [Azure Service Bus](../connectors/azureservicebus-ccp.md) | `ResourceProvider == "MICROSOFT.SERVICEBUS"` |
| [Azure SQL Databases](../connectors/azuresql.md) | `Category in "AutomaticTuning,Basic,Blocks,DatabaseWaitStatistics,Deadlocks,DevOpsOperationsAudit,Errors,InstanceAndAppAdvanced,QueryStoreWaitStatistics,SQLInsights,SQLSecurityAuditEvents,Timeouts,WorkloadManagement"`<br>`Category contains "SQLSecurityAuditEvents"`<br>`ResourceProvider == "MICROSOFT.SQL"`<br>`ResourceType == "SERVERS/DATABASES"` |
| [Azure Stream Analytics](../connectors/azurestreamanalytics-ccp.md) | `ResourceProvider == "MICROSOFT.STREAMANALYTICS"` |
| [Azure DDoS Protection](../connectors/ddos.md) | `Category == "DDoSMitigationReports"`<br>`ResourceType == "PUBLICIPADDRESSES"` |
| [Azure Web Application Firewall (WAF)](../connectors/waf.md) | `ResourceType in "APPLICATIONGATEWAYS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS"`<br>`action_s == "Blocked"` |

---

## Content Items Using This Table (166)

### Analytic Rules (43)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Azure WAF matching for Log4j vuln(CVE-2021-44228)](../content/apache-log4j-vulnerability-detection-azure-waf-matching-for-log4j-vuln-cve-2021-44228-2de8abd6-a613-450e-95ed-08e503369fb3-2f37c37a.md) | `Category in "ApplicationGatewayFirewallLog,FrontdoorWebApplicationFirewallLog"`<br>`ResourceProvider == "MICROSOFT.NETWORK"` |
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-6e575295-a7e6-464c-8192-3e1d8fd6a990-c6cdb809.md) | `Category in "AzureFirewallApplicationRule,AzureFirewallNetworkRule"`<br>`ResourceType == "AZUREFIREWALLS"` |
| [User agent search for log4j exploitation attempt](../content/apache-log4j-vulnerability-detection-user-agent-search-for-log4j-exploitation-attempt-29283b22-a1c0-4d16-b0a9-3460b655a46a-d67cde36.md) |  |

**In solution [Azure DDoS Protection](../solutions/azure-ddos-protection.md):** `Category == "DDoSMitigationFlowLogs"`<br>`ResourceType == "PUBLICIPADDRESSES"`

| Analytic Rule |
|:-------------|
| [DDoS Attack IP Addresses - PPS Threshold](../content/azure-ddos-protection-ddos-attack-ip-addresses-pps-threshold-6e76fd9d-8104-41eb-bad3-26054a3ad5f0-19898f82.md) |
| [DDoS Attack IP Addresses - Percent Threshold](../content/azure-ddos-protection-ddos-attack-ip-addresses-percent-threshold-402a42ad-f31c-48d1-8f80-0200846b7f25-45798bda.md) |

**In solution [Azure Firewall](../solutions/azure-firewall.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Abnormal Deny Rate for Source IP](../content/azure-firewall-abnormal-deny-rate-for-source-ip-d36bb1e3-5abc-4037-ad9a-24ba3469819e-bcaa208f.md) |  |
| [Abnormal Port to Protocol](../content/azure-firewall-abnormal-port-to-protocol-826f930c-2f25-4508-8e75-a95b809a4e15-f673b591.md) |  |
| [Multiple Sources Affected by the Same TI Destination](../content/azure-firewall-multiple-sources-affected-by-the-same-ti-destination-4644baf7-3464-45dd-bd9d-e07687e25f81-c5003c22.md) |  |
| [Port Scan](../content/azure-firewall-port-scan-b2c5907b-1040-4692-9802-9946031017e8-a6887f4e.md) |  |
| [Port Sweep](../content/azure-firewall-port-sweep-720335f4-ee8c-4270-9424-d0859222168c-d77c9cf0.md) |  |
| [Several deny actions registered](../content/azure-firewall-several-deny-actions-registered-f8dad4e9-3f19-4d70-ab7f-8f19ccd43a3e-e192f460.md) |  |

**In solution [Azure Key Vault](../solutions/azure-key-vault.md):** `ResourceType == "VAULTS"`

| Analytic Rule |
|:-------------|
| [Azure Key Vault access TimeSeries anomaly](../content/azure-key-vault-azure-key-vault-access-timeseries-anomaly-0914adab-90b5-47a3-a79f-7cdcac843aa7-3cd8ede1.md) |
| [Mass secret retrieval from Azure Key Vault](../content/azure-key-vault-mass-secret-retrieval-from-azure-key-vault-24f8c234-d1ff-40ec-8b73-96b17a3a9c1c-f69dcdc4.md) |
| [NRT Sensitive Azure Key Vault operations](../content/azure-key-vault-nrt-sensitive-azure-key-vault-operations-884ead54-cb3f-4676-a1eb-b26532d6cbfd-6787446f.md) |
| [Sensitive Azure Key Vault operations](../content/azure-key-vault-sensitive-azure-key-vault-operations-d6491be0-ab2d-439d-95d6-ad8ea39277c5-6dc5e1cc.md) |

**In solution [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md):** `Category == "SQLSecurityAuditEvents"`

| Analytic Rule |
|:-------------|
| [Affected rows stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-affected-rows-stateful-anomaly-on-database-2a632013-379d-4993-956f-615063d31e10-11212897.md) |
| [Credential errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-credential-errors-stateful-anomaly-on-database-daa32afa-b5b6-427d-93e9-e32f3f359dd7-ce884545.md) |
| [Drop attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-drop-attempts-stateful-anomaly-on-database-237c3855-138c-4588-a68f-b870abd3bfc9-7ce4340f.md) |
| [Execution attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-execution-attempts-stateful-anomaly-on-database-3367fd5e-44b3-4746-a9a5-dc15c8202490-1b031009.md) |
| [Firewall errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-firewall-errors-stateful-anomaly-on-database-20f87813-3de0-4a9f-a8c0-6aaa3187be08-b973d4ce.md) |
| [Firewall rule manipulation attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-firewall-rule-manipulation-attempts-stateful-anomaly-on-databas-05030ca6-ef66-42ca-b672-2e84d4aaf5d7-c6bd8fb4.md) |
| [OLE object manipulation attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-ole-object-manipulation-attempts-stateful-anomaly-on-database-dabd7284-004b-4237-b5ee-a22acab19eb2-08386257.md) |
| [Outgoing connection attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-outgoing-connection-attempts-stateful-anomaly-on-database-c105513d-e398-4a02-bd91-54b9b2d6fa7d-be32ef2f.md) |
| [Response rows stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-response-rows-stateful-anomaly-on-database-9851c360-5fd5-4bae-a117-b66d8476bf5e-50984d5e.md) |
| [Syntax errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-syntax-errors-stateful-anomaly-on-database-c815008d-f4d1-4645-b13b-8b4bc188d5de-75deac2f.md) |

**In solution [Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md):** `Category == "FrontDoorWebApplicationFirewallLog"`<br>`action_s in "AnomalyScoring,Block"`<br>`policyMode_s == "Prevention"`<br>`ruleName_s contains "949110"`

| Analytic Rule |
|:-------------|
| [AFD WAF - Code Injection](../content/azure-web-application-firewall-waf-afd-waf-code-injection-ded8168e-c806-4772-af30-10576e0a7529-19ad7bff.md) |
| [AFD WAF - Path Traversal Attack](../content/azure-web-application-firewall-waf-afd-waf-path-traversal-attack-a4d99328-e4e6-493d-b0d5-57e6f9ddae77-2344821e.md) |
| [Front Door Premium WAF - SQLi Detection](../content/azure-web-application-firewall-waf-front-door-premium-waf-sqli-detection-16da3a2a-af29-48a0-8606-d467c180fe18-3acd0e4e.md) |
| [Front Door Premium WAF - XSS Detection](../content/azure-web-application-firewall-waf-front-door-premium-waf-xss-detection-b7643904-5081-4920-917e-a559ddc3448f-f46a8943.md) |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - key-shaped secret written to your logs](../content/dugganusa-threat-intelligence-dugganusa-key-shaped-secret-written-to-your-logs-67dbf549-159a-45b8-bbec-ab719f890544-819a4759.md) |  |

**In solution [Threat Intelligence](../solutions/threat-intelligence.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map IP Entity to Azure SQL Security Audit Events](../content/threat-intelligence-ti-map-ip-entity-to-azure-sql-security-audit-events-d0aa8969-1bbe-4da3-9e76-09e5f67c9d85-cbef7484.md) | `Category == "SQLSecurityAuditEvents"`<br>`ResourceProvider == "MICROSOFT.SQL"` |
| [TI map IP entity to Azure Key Vault logs](../content/threat-intelligence-ti-map-ip-entity-to-azure-key-vault-logs-57c7e832-64eb-411f-8928-4133f01f4a25-7c3f7a41.md) | `ResourceType == "VAULTS"` |
| [TI map IP entity to AzureFirewall](../content/threat-intelligence-ti-map-ip-entity-to-azurefirewall-0b904747-1336-4363-8d84-df2710bfe5e7-30fad35b.md) |  |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [TI Map IP Entity to Azure SQL Security Audit Events](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-sql-security-audit-events-239d987e-ee1b-4c49-b146-e88d682930a4-fb7a1cf3.md) | `Category == "SQLSecurityAuditEvents"`<br>`ResourceProvider == "MICROSOFT.SQL"` |
| [TI Map IP entity to Azure Key Vault logs](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-key-vault-logs-7c8051a7-3d29-4c0d-a340-893423f7b0a5-07189841.md) | `ResourceType == "VAULTS"` |
| [TI Map IP entity to AzureFirewall](../content/threat-intelligence-new-ti-map-ip-entity-to-azurefirewall-4992d2f3-d6c0-4271-adac-b23532ba4492-70beb1df.md) |  |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [[Deprecated] - Zinc Actor IOCs domains hashes IPs and useragent - October 2022](../content/zinc-open-source-[deprecated]-zinc-actor-iocs-domains-hashes-ips-and-useragent-october-2022-95543d6d-f00d-4193-a63f-4edeefb7ec36-8da482ab.md) |  |

**Standalone Content:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Application Gateway WAF - SQLi Detection](../content/standalone-content-application-gateway-waf-sqli-detection-68c0b6bb-6bd9-4ef4-9011-08998c8ef90f-165d539a.md) | `Category == "ApplicationGatewayFirewallLog"`<br>`action_s in "Blocked,Matched"` |
| [Application Gateway WAF - XSS Detection](../content/standalone-content-application-gateway-waf-xss-detection-d2bc08fa-030a-4eea-931a-762d27c6a042-fddb41a1.md) | `Category == "ApplicationGatewayFirewallLog"`<br>`action_s in "Blocked,Matched"` |
| [Known Forest Blizzard group domains - July 2019](../content/standalone-content-known-forest-blizzard-group-domains-july-2019-074ce265-f684-41cd-af07-613c5f3e6d0d-a6ae8c57.md) |  |
| [Malformed user agent](../content/standalone-content-malformed-user-agent-a357535e-f722-4afe-b375-cff362b2b376-cf52b023.md) |  |
| [Mercury - Domain, Hash and IP IOCs - August 2022](../content/standalone-content-mercury-domain,-hash-and-ip-iocs-august-2022-ae10c588-7ff7-486c-9920-ab8b0bdb6ede-8b4a9fab.md) |  |
| [Star Blizzard C2 Domains August 2022](../content/standalone-content-star-blizzard-c2-domains-august-2022-2149d9bb-8298-444c-8f99-f7bf0274dd05-bf017854.md) |  |

### Defender Custom Detections (33)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Azure WAF matching for Log4j vuln(CVE-2021-44228)](../content/apache-log4j-vulnerability-detection-azure-waf-matching-for-log4j-vuln-cve-2021-44228-xdr-2de8abd6-a613-450e-95ed-08e503369fb3-fcf853d8.md) | `Category in "ApplicationGatewayFirewallLog,FrontdoorWebApplicationFirewallLog"`<br>`ResourceProvider == "MICROSOFT.NETWORK"` |
| [Log4j vulnerability exploit aka Log4Shell IP IOC](../content/apache-log4j-vulnerability-detection-log4j-vulnerability-exploit-aka-log4shell-ip-ioc-xdr-6e575295-a7e6-464c-8192-3e1d8fd6a990-b5d666e2.md) | `Category in "AzureFirewallApplicationRule,AzureFirewallNetworkRule"`<br>`ResourceType == "AZUREFIREWALLS"` |
| [User agent search for log4j exploitation attempt](../content/apache-log4j-vulnerability-detection-user-agent-search-for-log4j-exploitation-attempt-xdr-29283b22-a1c0-4d16-b0a9-3460b655a46a-a9a3f5ff.md) |  |

**In solution [Azure DDoS Protection](../solutions/azure-ddos-protection.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [DDoS Attack IP Addresses - PPS Threshold](../content/azure-ddos-protection-ddos-attack-ip-addresses-pps-threshold-xdr-6e76fd9d-8104-41eb-bad3-26054a3ad5f0-8d7c967a.md) | `Category == "DDoSMitigationFlowLogs"`<br>`ResourceType == "PUBLICIPADDRESSES"` |
| [DDoS Attack IP Addresses - Percent Threshold](../content/azure-ddos-protection-ddos-attack-ip-addresses-percent-threshold-xdr-402a42ad-f31c-48d1-8f80-0200846b7f25-903a9f03.md) |  |

**In solution [Azure Firewall](../solutions/azure-firewall.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Abnormal Deny Rate for Source IP](../content/azure-firewall-abnormal-deny-rate-for-source-ip-xdr-d36bb1e3-5abc-4037-ad9a-24ba3469819e-8be57d1a.md) |  |
| [Abnormal Port to Protocol](../content/azure-firewall-abnormal-port-to-protocol-xdr-826f930c-2f25-4508-8e75-a95b809a4e15-9a056689.md) |  |
| [Multiple Sources Affected by the Same TI Destination](../content/azure-firewall-multiple-sources-affected-by-the-same-ti-destination-xdr-4644baf7-3464-45dd-bd9d-e07687e25f81-15c64fd1.md) |  |
| [Port Scan](../content/azure-firewall-port-scan-xdr-b2c5907b-1040-4692-9802-9946031017e8-6c7e6bc7.md) |  |
| [Port Sweep](../content/azure-firewall-port-sweep-xdr-720335f4-ee8c-4270-9424-d0859222168c-877f211b.md) |  |
| [Several deny actions registered](../content/azure-firewall-several-deny-actions-registered-xdr-f8dad4e9-3f19-4d70-ab7f-8f19ccd43a3e-ab8fe09b.md) |  |

**In solution [Azure Key Vault](../solutions/azure-key-vault.md):** `ResourceType == "VAULTS"`

| Content Item |
|:-------------|
| [Azure Key Vault access TimeSeries anomaly](../content/azure-key-vault-azure-key-vault-access-timeseries-anomaly-xdr-0914adab-90b5-47a3-a79f-7cdcac843aa7-23bd8f0a.md) |
| [Mass secret retrieval from Azure Key Vault](../content/azure-key-vault-mass-secret-retrieval-from-azure-key-vault-xdr-24f8c234-d1ff-40ec-8b73-96b17a3a9c1c-811a8cd7.md) |
| [NRT Sensitive Azure Key Vault operations](../content/azure-key-vault-nrt-sensitive-azure-key-vault-operations-xdr-884ead54-cb3f-4676-a1eb-b26532d6cbfd-d2a5d8d6.md) |
| [Sensitive Azure Key Vault operations](../content/azure-key-vault-sensitive-azure-key-vault-operations-xdr-d6491be0-ab2d-439d-95d6-ad8ea39277c5-c2f6529e.md) |

**In solution [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md):** `Category == "SQLSecurityAuditEvents"`

| Content Item |
|:-------------|
| [Affected rows stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-affected-rows-stateful-anomaly-on-database-xdr-2a632013-379d-4993-956f-615063d31e10-fa503721.md) |
| [Credential errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-credential-errors-stateful-anomaly-on-database-xdr-daa32afa-b5b6-427d-93e9-e32f3f359dd7-4ceabae5.md) |
| [Drop attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-drop-attempts-stateful-anomaly-on-database-xdr-237c3855-138c-4588-a68f-b870abd3bfc9-a7f18b0f.md) |
| [Execution attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-execution-attempts-stateful-anomaly-on-database-xdr-3367fd5e-44b3-4746-a9a5-dc15c8202490-5bc3e825.md) |
| [Firewall errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-firewall-errors-stateful-anomaly-on-database-xdr-20f87813-3de0-4a9f-a8c0-6aaa3187be08-d6fa2b27.md) |
| [Firewall rule manipulation attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-firewall-rule-manipulation-attempts-stateful-anomaly-on-dat-xdr-05030ca6-ef66-42ca-b672-2e84d4aaf5d7-ce4878e3.md) |
| [OLE object manipulation attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-ole-object-manipulation-attempts-stateful-anomaly-on-databa-xdr-dabd7284-004b-4237-b5ee-a22acab19eb2-b2a46c2f.md) |
| [Outgoing connection attempts stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-outgoing-connection-attempts-stateful-anomaly-on-database-xdr-c105513d-e398-4a02-bd91-54b9b2d6fa7d-400a4272.md) |
| [Response rows stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-response-rows-stateful-anomaly-on-database-xdr-9851c360-5fd5-4bae-a117-b66d8476bf5e-908929a0.md) |
| [Syntax errors stateful anomaly on database](../content/azure-sql-database-solution-for-sentinel-syntax-errors-stateful-anomaly-on-database-xdr-c815008d-f4d1-4645-b13b-8b4bc188d5de-3ec9d848.md) |

**In solution [Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md):** `Category == "FrontDoorWebApplicationFirewallLog"`

| Content Item |
|:-------------|
| [AFD WAF - Code Injection](../content/azure-web-application-firewall-waf-afd-waf-code-injection-xdr-ded8168e-c806-4772-af30-10576e0a7529-6cfe05b2.md) |
| [AFD WAF - Path Traversal Attack](../content/azure-web-application-firewall-waf-afd-waf-path-traversal-attack-xdr-a4d99328-e4e6-493d-b0d5-57e6f9ddae77-56d6c0b6.md) |
| [Front Door Premium WAF - SQLi Detection](../content/azure-web-application-firewall-waf-front-door-premium-waf-sqli-detection-xdr-16da3a2a-af29-48a0-8606-d467c180fe18-58391f46.md) |
| [Front Door Premium WAF - XSS Detection](../content/azure-web-application-firewall-waf-front-door-premium-waf-xss-detection-xdr-b7643904-5081-4920-917e-a559ddc3448f-c6acf62a.md) |

**In solution [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [TI Map IP Entity to Azure SQL Security Audit Events](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-sql-security-audit-events-xdr-239d987e-ee1b-4c49-b146-e88d682930a4-9dc658bc.md) | `Category == "SQLSecurityAuditEvents"`<br>`ResourceProvider == "MICROSOFT.SQL"` |
| [TI Map IP entity to Azure Key Vault logs](../content/threat-intelligence-new-ti-map-ip-entity-to-azure-key-vault-logs-xdr-7c8051a7-3d29-4c0d-a340-893423f7b0a5-6c37c983.md) | `ResourceType == "VAULTS"` |
| [TI Map IP entity to AzureFirewall](../content/threat-intelligence-new-ti-map-ip-entity-to-azurefirewall-xdr-4992d2f3-d6c0-4271-adac-b23532ba4492-c8ac32fc.md) |  |

**In solution [Zinc Open Source](../solutions/zinc-open-source.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [[Deprecated] - Zinc Actor IOCs domains hashes IPs and useragent - October 2022](../content/zinc-open-source-[deprecated]-zinc-actor-iocs-domains-hashes-ips-and-useragent-october-2022-xdr-95543d6d-f00d-4193-a63f-4edeefb7ec36-12104365.md) |  |

### Hunting Queries (25)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):** `Category in "ApplicationGatewayAccessLog,ApplicationGatewayFirewallLog,FrontdoorAccessLog,FrontdoorWebApplicationFirewallLog"`

| Hunting Query |
|:-------------|
| [Azure WAF Log4j CVE-2021-44228 hunting](../content/apache-log4j-vulnerability-detection-azure-waf-log4j-cve-2021-44228-hunting-1d4d383e-0ca6-4d3a-a861-8f37aeef18cb-dcfb1bb2.md) |

**In solution [Azure Firewall](../solutions/azure-firewall.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [First Time Source IP to Destination](../content/azure-firewall-first-time-source-ip-to-destination-f055e82b-5ef6-4395-bc9e-99f7e451343a-b6cf8086.md) |  |
| [First Time Source IP to Destination Using Port](../content/azure-firewall-first-time-source-ip-to-destination-using-port-932fe71a-7a8c-4f35-bf88-321ab68ff562-850b4356.md) |  |
| [Source IP Abnormally Connects to Multiple Destinations](../content/azure-firewall-source-ip-abnormally-connects-to-multiple-destinations-d006f4f8-86bb-4c9d-9826-837762ddad6b-ec41bab6.md) |  |
| [Uncommon Port for Organization](../content/azure-firewall-uncommon-port-for-organization-8812a547-13e6-4d0c-b38d-476fb7351c52-f68ddc3e.md) |  |
| [Uncommon Port to IP](../content/azure-firewall-uncommon-port-to-ip-3d93fa57-53e5-4d5e-96d4-ad734a8df3a4-582e485f.md) |  |

**In solution [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Affected rows stateful anomaly on database - hunting query](../content/azure-sql-database-solution-for-sentinel-affected-rows-stateful-anomaly-on-database-hunting-query-9670ac84-e035-47f5-8eb5-9d863a8a7893-66ffcc6c.md) | `Category == "SQLSecurityAuditEvents"` |
| [Anomalous Query Execution Time](../content/azure-sql-database-solution-for-sentinel-anomalous-query-execution-time-724c7010-0afe-4d46-95ab-32f6737e658b-6f211c62.md) | `Category == "SQLSecurityAuditEvents"` |
| [Anomalous Query Execution Time](../content/azure-sql-database-solution-for-sentinel-anomalous-query-execution-time-af55d5b0-6b4a-4874-8299-9d845bf7c1fd-21c7b493.md) | `Category == "SQLSecurityAuditEvents"` |
| [Boolean Blind SQL Injection](../content/azure-sql-database-solution-for-sentinel-boolean-blind-sql-injection-4cda0673-37f9-4765-af1f-556de2295cd7-513f1aae.md) | `Category == "SQLSecurityAuditEvents"` |
| [Prevalence Based SQL Query Size Anomaly](../content/azure-sql-database-solution-for-sentinel-prevalence-based-sql-query-size-anomaly-2a21303e-be48-404f-a6f6-883a6acfe5ad-c554d854.md) | `Category == "SQLSecurityAuditEvents"` |
| [Response rows stateful anomaly on database - hunting query](../content/azure-sql-database-solution-for-sentinel-response-rows-stateful-anomaly-on-database-hunting-query-137tyi7c-7225-434b-8bfc-fea28v95ebd8-78e08eb9.md) | `Category == "SQLSecurityAuditEvents"` |
| [Suspicious SQL Stored Procedures](../content/azure-sql-database-solution-for-sentinel-suspicious-sql-stored-procedures-db5b0a77-1b1d-4a31-8ebb-c508ebc3bb38-4ec8f8ae.md) | `Category == "SQLSecurityAuditEvents"` |
| [Time Based SQL Query Size Anomaly](../content/azure-sql-database-solution-for-sentinel-time-based-sql-query-size-anomaly-e0944dec-3c92-4b2d-8e81-a950afeaba69-50b245a5.md) | `Category == "SQLSecurityAuditEvents"` |

**In solution [Azure kubernetes Service](../solutions/azure-kubernetes-service.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Azure RBAC AKS created role details](../content/azure-kubernetes-service-azure-rbac-aks-created-role-details-765dce51-689a-44b5-9b38-c9ae9441c7fc-9390272f.md) | `Category == "kube-audit"` |
| [Determine users with cluster admin role](../content/azure-kubernetes-service-determine-users-with-cluster-admin-role-c3ac03d5-dbf2-49ab-a2de-83396a20a5fb-006175f6.md) | `Category == "kube-audit"`<br>`Resource == "ClusterRoleBinding"` |

**In solution [Cloud Service Threat Protection Essentials](../solutions/cloud-service-threat-protection-essentials.md):** `ResourceType == "VAULTS"`<br>`ResultType == "Success"`

| Hunting Query |
|:-------------|
| [Azure Key Vault Access Policy Manipulation](../content/cloud-service-threat-protection-essentials-azure-key-vault-access-policy-manipulation-8eff7055-9138-4edc-b8f0-48ea27e23c3c-8858b5d6.md) |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSA - key-shaped secrets already in your logs (30-day sweep)](../content/dugganusa-threat-intelligence-dugganusa-key-shaped-secrets-already-in-your-logs-30-day-sweep-9eb2060f-fcd7-4e1e-b779-07a69e7a458c-0dd6ba9f.md) |  |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Kubernetes daemonset or cronjob by non-automation identity](../content/hybrid-attack-cloud-&-identity-kubernetes-daemonset-or-cronjob-by-non-automation-identity-2d38986b-3068-4f43-9841-b4f82268c14f-1ffde728.md) | `Category has "kube-audit"` |
| [Kubernetes first-seen control-plane writer](../content/hybrid-attack-cloud-&-identity-kubernetes-first-seen-control-plane-writer-b03e4fca-d3ba-4b87-ae4f-99111fe43e3a-c4d20961.md) | `Category == "kube-audit"` |
| [Kubernetes secret enumeration followed by pod exec](../content/hybrid-attack-cloud-&-identity-kubernetes-secret-enumeration-followed-by-pod-exec-7f48f9be-5912-48df-9ba5-d380ec1484f2-9b8c9f98.md) | `Category has "kube-audit"` |

**In solution [Legacy IOC based Threat Protection](../solutions/legacy-ioc-based-threat-protection.md):** `Category == "AzureFirewallNetworkRule"`

| Hunting Query |
|:-------------|
| [Connection from external IP to OMI related Ports](../content/legacy-ioc-based-threat-protection-connection-from-external-ip-to-omi-related-ports-767b8f6d-8029-4c92-afe1-282167d9d49a-0ad0779a.md) |

**In solution [Web Shells Threat Protection](../solutions/web-shells-threat-protection.md):** `Category in "ApplicationGatewayAccessLog,ApplicationGatewayFirewallLog,FrontdoorAccessLog,FrontdoorWebApplicationFirewallLog"`

| Hunting Query |
|:-------------|
| [Possible Webshell usage attempt related to SpringShell(CVE-2022-22965)](../content/web-shells-threat-protection-possible-webshell-usage-attempt-related-to-springshell-cve-2022-22965-6911d1df-4204-43b2-a64c-3cb102551ddd-8605b97e.md) |

**Standalone Content:** `Category == "NetworkSecurityGroupEvent"`<br>`conditions_destinationPortRange_s in "0-65535,137,137-137,138,138-138,139,139-139,1521,1521-1521,161,161-161,20,20-20,21,21-21,22,22-22,2483,2483-2483,25,25-25,27017,27017-27017,3020,3020-3020,3306,3306-3306,3389,3389-3389,389,389-389,445,445-445,53,53-53,5432,5432-5432"`<br>`conditions_sourceIP_s in "0.0.0.0/0,0.0.0.0/0,0.0.0.0/0"`<br>`conditions_sourcePortRange_s == "0-65535"`<br>`direction_s == "In"`

| Hunting Query |
|:-------------|
| [Check critical ports opened to the entire internet](../content/standalone-content-check-critical-ports-opened-to-the-entire-internet-66d494c0-233c-438a-9b1b-5fe839790d38-7cf5a163.md) |

**GitHub Only:** `Category in "ApplicationGatewayAccessLog,ApplicationGatewayFirewallLog,FrontdoorAccessLog,FrontdoorWebApplicationFirewallLog"`

| Hunting Query |
|:-------------|
| [Possible SpringShell Exploitation Attempt (CVE-2022-22965)](../content/github-only-possible-springshell-exploitation-attempt-cve-2022-22965-1bb4a007-7d1d-4506-ada9-222604f54ec6-5008368c.md) |

### Workbooks (45)

**In solution [Apache Log4j Vulnerability Detection](../solutions/apache-log4j-vulnerability-detection.md):** `Category in "ApplicationGatewayAccessLog,ApplicationGatewayFirewallLog,FrontdoorAccessLog,FrontdoorWebApplicationFirewallLog"`

| Workbook |
|:-------------|
| [Log4jPostCompromiseHunting](../content/apache-log4j-vulnerability-detection-log4jpostcompromisehunting-8811d292.md) |

**In solution [Azure DDoS Protection](../solutions/azure-ddos-protection.md):** `Category in "DDoSMitigationFlowLogs,DDoSMitigationReports,DDoSProtectionNotifications"`<br>`Message == "Packet was forwarded to service"`<br>`Message startswith "Protocol violation"`<br>`Resource in ",{Resource:label}"`

| Workbook |
|:-------------|
| [AzDDoSStandardWorkbook](../content/azure-ddos-protection-azddosstandardworkbook-5256dfab.md) |

**In solution [Azure Firewall](../solutions/azure-firewall.md):** `Category in "AzureFirewallApplicationRule,AzureFirewallDnsProxy,AzureFirewallNetworkRule"`<br>`Resource in ",{Resource:label}"`<br>`ResourceType == "AZUREFIREWALLS"`<br>`msg_s !has ". Rule Collection:"`<br>`msg_s !has ". Url"`<br>`msg_s !has "DNAT"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Policy:"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "Rule Collection:"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Type="`<br>`msg_s !has "Url"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Rule Collection:"`<br>`msg_s has ". Url"`<br>`msg_s has "DNAT"`<br>`msg_s has "Policy:"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Rule Collection:"`<br>`msg_s has "Type="`<br>`msg_s has "Url"`<br>`msg_s has "Web Category:"`

| Workbook |
|:-------------|
| [AzureFirewallWorkbook](../content/azure-firewall-azurefirewallworkbook-b4bb528f.md) |

**In solution [Azure Key Vault](../solutions/azure-key-vault.md):** `Category == "AuditEvent"`<br>`ResourceType == "VAULTS"`

| Workbook |
|:-------------|
| [AzureKeyVaultWorkbook](../content/azure-key-vault-azurekeyvaultworkbook-72b1692d.md) |

**In solution [Azure SQL Database solution for sentinel](../solutions/azure-sql-database-solution-for-sentinel.md):** `Category == "SQLSecurityAuditEvents"`<br>`ResourceType == "SERVERS/DATABASES"`

| Workbook |
|:-------------|
| [Workbook-AzureSQLSecurity](../content/azure-sql-database-solution-for-sentinel-workbook-azuresqlsecurity-2448278c.md) |

**In solution [Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [WebApplicationFirewallFirewallEvents](../content/azure-web-application-firewall-waf-webapplicationfirewallfirewallevents-fffe3907.md) | `Message == "*"`<br>`Message has "SQL Injection"`<br>`Message has "attack"`<br>`ResourceType == "APPLICATIONGATEWAYS"`<br>`action_s in "Blocked,Detected"`<br>`instanceId_s has "role"` |
| [WebApplicationFirewallGatewayAccessEvents](../content/azure-web-application-firewall-waf-webapplicationfirewallgatewayaccessevents-3b2791d0.md) | `ResourceType == "APPLICATIONGATEWAYS"` |
| [WebApplicationFirewallOverview](../content/azure-web-application-firewall-waf-webapplicationfirewalloverview-724b5122.md) | `ResourceType == "APPLICATIONGATEWAYS"` |
| [WebApplicationFirewallWAFTypeEvents](../content/azure-web-application-firewall-waf-webapplicationfirewallwaftypeevents-bc7c447b.md) | `Message has "attack"` |

**In solution [Azure kubernetes Service](../solutions/azure-kubernetes-service.md):** `Category == "kube-audit"`<br>`Resource in "clusterrolebindings,events,pods,secrets"`

| Workbook |
|:-------------|
| [AksSecurity](../content/azure-kubernetes-service-akssecurity-51e44b54.md) |

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `Category in "All,AzureFirewallNetworkRule,NetworkSecurityGroupRuleCounter"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType == "AZUREFIREWALLS"`<br>`msg_s !has ". Rule Collection:"`<br>`msg_s !has "DNAT"`<br>`msg_s !has "Policy:"`<br>`msg_s !has "Rule Collection:"`<br>`msg_s !has "Type="`<br>`msg_s has ". Rule Collection:"`<br>`msg_s has "DNAT"`<br>`msg_s has "Policy:"`<br>`msg_s has "Rule Collection:"`<br>`msg_s has "Type="`

| Workbook |
|:-------------|
| [AzureSecurityBenchmark](../content/azuresecuritybenchmark-azuresecuritybenchmark-d011d364.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `Category in "NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"`

| Workbook |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `Category == "AzureFirewallApplicationRule"`

| Workbook |
|:-------------|
| [CybersecurityMaturityModelCertification_CMMCV2](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmcv2-34fb58b0.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `Category == "SQLSecurityAuditEvents"`<br>`ResourceType == "SERVERS/DATABASES"`

| Workbook |
|:-------------|
| [DPDPCompliance](../content/dpdp-compliance-dpdpcompliance-18571e87.md) |

**In solution [DugganUSA Threat Intelligence](../solutions/dugganusa-threat-intelligence.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [DugganUSAThreatIntelligence](../content/dugganusa-threat-intelligence-dugganusathreatintelligence-9990ae2d.md) |  |

**In solution [Elliot by Vision](../solutions/elliot-by-vision.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ElliotByVision](../content/elliot-by-vision-elliotbyvision-086de240.md) |  |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `Category == "SQLSecurityAuditEvents"`<br>`ResourceType == "SERVERS/DATABASES"`

| Workbook |
|:-------------|
| [GDPRComplianceAndDataSecurity](../content/gdpr-compliance-&-data-security-gdprcomplianceanddatasecurity-a0958a9a.md) |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):** `Category == "AzureFirewallNetworkRule"`<br>`Category == "SQLSecurityAuditEvents"`

| Workbook |
|:-------------|
| [HIPAACompliance](../content/hipaa-compliance-hipaacompliance-3850f8c8.md) |

**In solution [Hybrid Attack - Cloud & Identity](../solutions/hybrid-attack-cloud-&-identity.md):** `Category == "kube-audit"`<br>`Category has "kube-audit"`

| Workbook |
|:-------------|
| [HybridAttack-Cloud&Identity](../content/hybrid-attack-cloud-&-identity-hybridattack-cloud&identity-847f4a4f.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `Category in "AzureFirewallApplicationRule,AzureFirewallNetworkRule,EntitlementManagement,FrontdoorWebApplicationFirewallLog,GatewayDiagnosticLog,GroupManagement,IKEDiagnosticLog,NetworkSecurityGroupEvent,RouteDiagnosticLog,TunnelDiagnosticLog,UserManagement,WebApplicationFirewallLogs,kube-audit"`<br>`Category contains "SQL"`<br>`Resource == "SOC-NS-AG-WAFV2"`<br>`ResourceProvider in "MICROSOFT.CONTAINERSERVICE,MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES,SERVERS/DATABASES"`<br>`msg_s !has ". Url"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Url"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Web Category:"`

| Workbook |
|:-------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `Category in "NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"`

| Workbook |
|:-------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |

**In solution [PCI DSS Compliance](../solutions/pci-dss-compliance.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PCIDSSCompliance](../content/pci-dss-compliance-pcidsscompliance-b201eb3d.md) |  |

**In solution [SentinelSOARessentials](../solutions/sentinelsoaressentials.md):** `ResourceProvider == "MICROSOFT.LOGIC"`

| Workbook |
|:-------------|
| [AutomationHealth](../content/sentinelsoaressentials-automationhealth-09dce6f5.md) |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):** `ResourceType == "PUBLICIPADDRESSES"`

| Workbook |
|:-------------|
| [DynamicThreatModeling&Response](../content/threatanalysis&response-dynamicthreatmodeling&response-54123c47.md) |

**In solution [Whisper](../solutions/whisper.md):** `ResourceProvider == "MICROSOFT.LOGIC"`

| Workbook |
|:-------------|
| [IncidentEnrichmentAudit](../content/whisper-incidentenrichmentaudit-aefa8bb1.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `Category in "ApplicationGatewayFirewallLog,AzureFirewallApplicationRule,AzureFirewallDnsProxy,AzureFirewallNetworkRule,DDoSMitigationReports,FrontdoorWebApplicationFirewallLog,NetworkSecurityGroupEvent,WebApplicationFirewallLogs,kube-audit"`<br>`Category contains "SQL"`<br>`Resource == "SOC-NS-AG-WAFV2"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"`<br>`msg_s !has ". Url"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Url"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Url"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Url"`<br>`msg_s has "Web Category:"`

| Workbook |
|:-------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Automation health](../content/github-only-automation-health-833b97f7.md) | `ResourceProvider == "MICROSOFT.LOGIC"` |
| [Azure DDoS Protection Workbook](../content/github-only-azure-ddos-protection-workbook-29ac0ecb.md) | `Category in "DDoSMitigationFlowLogs,DDoSMitigationReports,DDoSProtectionNotifications"`<br>`Message == "Packet was forwarded to service"`<br>`Message startswith "Protocol violation"`<br>`Resource in ",{Resource:label}"` |
| [Azure Firewall](../content/github-only-azure-firewall-bc5a67e8.md) | `Category in "AzureFirewallApplicationRule,AzureFirewallDnsProxy,AzureFirewallNetworkRule"`<br>`Resource in ",{Resource:label}"`<br>`ResourceType == "AZUREFIREWALLS"`<br>`msg_s !has ". Rule Collection:"`<br>`msg_s !has ". Url"`<br>`msg_s !has "DNAT"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Policy:"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "Rule Collection:"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Type="`<br>`msg_s !has "Url"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Rule Collection:"`<br>`msg_s has ". Url"`<br>`msg_s has "DNAT"`<br>`msg_s has "Policy:"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Rule Collection:"`<br>`msg_s has "Type="`<br>`msg_s has "Url"`<br>`msg_s has "Web Category:"` |
| [Azure Key Vault Security](../content/github-only-azure-key-vault-security-eec4c183.md) | `Category == "AuditEvent"`<br>`ResourceType == "VAULTS"` |
| [Azure Kubernetes Service (AKS) Security](../content/github-only-azure-kubernetes-service-aks-security-2d24da9b.md) | `Category == "kube-audit"`<br>`Resource in "clusterrolebindings,events,pods,secrets"` |
| [Azure Log Coverage](../content/github-only-azure-log-coverage-8fd54311.md) |  |
| [Azure OpenAI Monitoring Workbook](../content/github-only-azure-openai-monitoring-workbook-82a8cd6f.md) | `Category == "RequestResponse"`<br>`Resource contains "GPT3"`<br>`ResourceProvider in "MICROSOFT.COGNITIVESERVICES,MICROSOFT.LOGIC"` |
| [AzureFirewall](../content/github-only-azurefirewall-cc14a54b.md) | `Category in "AzureFirewallApplicationRule,AzureFirewallNetworkRule"`<br>`ResourceType == "AZUREFIREWALLS"` |
| [Data collection health monitoring](../content/github-only-data-collection-health-monitoring-e5a2d0d4.md) |  |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) | `Category in "Device,NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "Device"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"` |
| [Microsoft Sentinel Cost](../content/github-only-microsoft-sentinel-cost-c3ced90c.md) |  |
| [Microsoft Sentinel Cost (EUR)](../content/github-only-microsoft-sentinel-cost-eur-7be7d5fc.md) |  |
| [Microsoft Sentinel Cost (GBP)](../content/github-only-microsoft-sentinel-cost-gbp-5d8d420c.md) |  |
| [Microsoft Web Application Firewall (WAF) - Azure WAF](../content/github-only-microsoft-web-application-firewall-waf-azure-waf-a5c5f3c6.md) | `Message contains "attack"` |
| [Microsoft Web Application Firewall (WAF) - firewall events](../content/github-only-microsoft-web-application-firewall-waf-firewall-events-3d78c7af.md) | `Message == "*"`<br>`Message contains "SQL Injection"`<br>`Message contains "attack"`<br>`ResourceType == "APPLICATIONGATEWAYS"`<br>`action_s in "Blocked,Detected"`<br>`instanceId_s contains "role"` |
| [Microsoft Web Application Firewall (WAF) - overview](../content/github-only-microsoft-web-application-firewall-waf-overview-5fae21cc.md) | `ResourceType == "APPLICATIONGATEWAYS"` |
| [Playbooks health monitoring (preview)](../content/github-only-playbooks-health-monitoring-preview-1e558675.md) | `Resource == "Microsoft.EmptyWorkflow"`<br>`ResourceProvider == "MICROSOFT.LOGIC"` |
| [User Map information](../content/github-only-user-map-information-34f6bdcc.md) | `Category in "ApplicationGatewayFirewallLog,FrontdoorWebApplicationFirewallLog"`<br>`ResourceProvider == "MICROSOFT.NETWORK"`<br>`ResourceType == "FRONTDOORS"` |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) | `Category in "Device,NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "Device"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"` |

### Defender Workbooks (20)

**In solution [Azure DDoS Protection](../solutions/azure-ddos-protection.md):** `Category in "DDoSMitigationFlowLogs,DDoSMitigationReports,DDoSProtectionNotifications"`<br>`Message == "Packet was forwarded to service"`<br>`Message startswith "Protocol violation"`<br>`Resource in ",{Resource:label}"`

| Content Item |
|:-------------|
| [Azure DDoS Protection Workbook](../content/azure-ddos-protection-azure-ddos-protection-workbook-84ac055c-4250-51b1-b4f6-1bb654d1add0-f8d186a9.md) |

**In solution [Azure Firewall](../solutions/azure-firewall.md):** `Category in "AzureFirewallApplicationRule,AzureFirewallDnsProxy,AzureFirewallNetworkRule"`<br>`Resource in ",{Resource:label}"`<br>`ResourceType == "AZUREFIREWALLS"`<br>`msg_s !has ". Rule Collection:"`<br>`msg_s !has ". Url"`<br>`msg_s !has "DNAT"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Policy:"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "Rule Collection:"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Type="`<br>`msg_s !has "Url"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Rule Collection:"`<br>`msg_s has ". Url"`<br>`msg_s has "DNAT"`<br>`msg_s has "Policy:"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Rule Collection:"`<br>`msg_s has "Type="`<br>`msg_s has "Url"`<br>`msg_s has "Web Category:"`

| Content Item |
|:-------------|
| [Azure Firewall](../content/azure-firewall-azure-firewall-edd695e8-570e-5cff-b78f-41250efbe9f7-a4751fdc.md) |

**In solution [Azure Key Vault](../solutions/azure-key-vault.md):** `Category == "AuditEvent"`<br>`ResourceType == "VAULTS"`

| Content Item |
|:-------------|
| [Azure Key Vault Security](../content/azure-key-vault-azure-key-vault-security-ee5fd11b-dc37-50a1-a63d-5a9428fc20f0-31d125e6.md) |

**In solution [Azure Web Application Firewall (WAF)](../solutions/azure-web-application-firewall-waf.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Web Application Firewall (WAF) - Azure WAF](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-azure-waf-a374c3f4-babb-5520-8832-366fe8bd6071-3ef66539.md) | `Message has "attack"` |
| [Microsoft Web Application Firewall (WAF) - firewall events](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-firewall-events-da2b058d-fac5-5924-9e7f-da781ce9aa5b-60ee3825.md) | `Message == "*"`<br>`Message has "SQL Injection"`<br>`Message has "attack"`<br>`ResourceType == "APPLICATIONGATEWAYS"`<br>`action_s in "Blocked,Detected"`<br>`instanceId_s has "role"` |
| [Microsoft Web Application Firewall (WAF) - gateway access events](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-gateway-access-events-8d7aabc2-f97c-5cfe-bd53-4f9478e1b4e8-05947172.md) | `ResourceType == "APPLICATIONGATEWAYS"` |
| [Microsoft Web Application Firewall (WAF) - overview](../content/azure-web-application-firewall-waf-microsoft-web-application-firewall-waf-overview-b6b63aa4-e7c8-557a-b87a-2566588ed8cf-f67d59fa.md) | `ResourceType == "APPLICATIONGATEWAYS"` |

**In solution [Azure kubernetes Service](../solutions/azure-kubernetes-service.md):** `Category == "kube-audit"`<br>`Resource in "clusterrolebindings,events,pods,secrets"`

| Content Item |
|:-------------|
| [Azure Kubernetes Service (AKS) Security](../content/azure-kubernetes-service-azure-kubernetes-service-aks-security-4aff05e1-468f-510c-b59c-bf92d239534b-998377bb.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `Category in "NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"`

| Content Item |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |

**In solution [CybersecurityMaturityModelCertification(CMMC)2.0](../solutions/cybersecuritymaturitymodelcertification-cmmc-2.0.md):** `Category == "AzureFirewallApplicationRule"`

| Content Item |
|:-------------|
| [CybersecurityMaturityModelCertification(CMMC)2.0](../content/cybersecuritymaturitymodelcertification-cmmc-2.0-cybersecuritymaturitymodelcertification-cmmc-2.0-cd18b57e-635e-523a-ab1c-694a6263cc2c-732a5339.md) |

**In solution [DPDP Compliance](../solutions/dpdp-compliance.md):** `Category == "SQLSecurityAuditEvents"`<br>`ResourceType == "SERVERS/DATABASES"`

| Content Item |
|:-------------|
| [Digital Personal Data Protection (DPDP) Compliance (Preview)](../content/dpdp-compliance-digital-personal-data-protection-dpdp-compliance-preview-0cdcebee-a4a4-5aa2-b643-48c9265b188c-80160709.md) |

**In solution [GDPR Compliance & Data Security](../solutions/gdpr-compliance-&-data-security.md):** `Category == "SQLSecurityAuditEvents"`<br>`ResourceType == "SERVERS/DATABASES"`

| Content Item |
|:-------------|
| [GDPR Compliance And Data Security (Preview)](../content/gdpr-compliance-&-data-security-gdpr-compliance-and-data-security-preview-53a95c87-7e3d-59d4-94a9-3c4376cb707e-c8728fbc.md) |

**In solution [HIPAA Compliance](../solutions/hipaa-compliance.md):** `Category == "AzureFirewallNetworkRule"`<br>`Category == "SQLSecurityAuditEvents"`

| Content Item |
|:-------------|
| [HIPAA Compliance Workbook (Preview)](../content/hipaa-compliance-hipaa-compliance-workbook-preview-30cac020-0a57-5d5b-abeb-282bc1b66a9d-2108bec2.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `Category in "AzureFirewallApplicationRule,AzureFirewallNetworkRule,EntitlementManagement,FrontdoorWebApplicationFirewallLog,GatewayDiagnosticLog,GroupManagement,IKEDiagnosticLog,NetworkSecurityGroupEvent,RouteDiagnosticLog,TunnelDiagnosticLog,UserManagement,WebApplicationFirewallLogs,kube-audit"`<br>`Category contains "SQL"`<br>`Resource == "SOC-NS-AG-WAFV2"`<br>`ResourceProvider in "MICROSOFT.CONTAINERSERVICE,MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES,SERVERS/DATABASES"`<br>`msg_s !has ". Url"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Url"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Web Category:"`

| Content Item |
|:-------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `Category in "NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"`

| Content Item |
|:-------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |

**In solution [PCI DSS Compliance](../solutions/pci-dss-compliance.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [PCI DSS Compliance](../content/pci-dss-compliance-pci-dss-compliance-741b5044-a5e9-5460-b64c-697e2d9be3b0-bdc175fa.md) |  |

**In solution [SOC Handbook](../solutions/soc-handbook.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Sentinel Cost](../content/soc-handbook-microsoft-sentinel-cost-dafd4964-dd34-5c98-880a-5181d81f39b5-faae680a.md) |  |

**In solution [SentinelSOARessentials](../solutions/sentinelsoaressentials.md):** `ResourceProvider == "MICROSOFT.LOGIC"`

| Content Item |
|:-------------|
| [Automation health](../content/sentinelsoaressentials-automation-health-08ca7ffc-dcee-5754-9257-0f267d99ff02-7b24e03a.md) |

**In solution [ThreatAnalysis&Response](../solutions/threatanalysis&response.md):** `ResourceType == "PUBLICIPADDRESSES"`

| Content Item |
|:-------------|
| [Dynamic Threat Modeling Response](../content/threatanalysis&response-dynamic-threat-modeling-response-10651302-bb47-53a9-a6d8-ad6134d83582-5ac6388b.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `Category in "ApplicationGatewayFirewallLog,AzureFirewallApplicationRule,AzureFirewallDnsProxy,AzureFirewallNetworkRule,DDoSMitigationReports,FrontdoorWebApplicationFirewallLog,NetworkSecurityGroupEvent,WebApplicationFirewallLogs,kube-audit"`<br>`Category contains "SQL"`<br>`Resource == "SOC-NS-AG-WAFV2"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"`<br>`msg_s !has ". Url"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Url"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Url"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Url"`<br>`msg_s has "Web Category:"`

| Content Item |
|:-------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |

## Parsers Using This Table (2)

### Other Parsers (2)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [AzureFirewallApplicationRule](../parsers/azurefirewallapplicationrule.md) | *(Legacy)* |  |
| [AzureFirewallNetworkRule](../parsers/azurefirewallnetworkrule.md) | *(Legacy)* | `Category == "AzureFirewallNetworkRule"` |

## Selection Criteria Summary (52 criteria, 140 total references)

References by type: 14 connectors, 125 content items, 0 ASIM parsers, 1 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Category == "SQLSecurityAuditEvents"` | - | 28 | - | - | **28** |
| `ResourceType == "VAULTS"` | - | 11 | - | - | **11** |
| `ResourceProvider == "MICROSOFT.LOGIC"` | 1 | 4 | - | - | **5** |
| `Category == "SQLSecurityAuditEvents"`<br>`ResourceType == "SERVERS/DATABASES"` | - | 5 | - | - | **5** |
| `ResourceType == "APPLICATIONGATEWAYS"` | - | 5 | - | - | **5** |
| `Category == "FrontDoorWebApplicationFirewallLog"`<br>`action_s in "AnomalyScoring,Block"`<br>`policyMode_s == "Prevention"`<br>`ruleName_s contains "949110"` | - | 4 | - | - | **4** |
| `Category == "FrontDoorWebApplicationFirewallLog"` | - | 4 | - | - | **4** |
| `Category in "ApplicationGatewayAccessLog,ApplicationGatewayFirewallLog,FrontdoorAccessLog,FrontdoorWebApplicationFirewallLog"` | - | 4 | - | - | **4** |
| `Category in "NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"` | - | 4 | - | - | **4** |
| `Category in "AzureFirewallApplicationRule,AzureFirewallNetworkRule"`<br>`ResourceType == "AZUREFIREWALLS"` | - | 3 | - | - | **3** |
| `Category == "DDoSMitigationFlowLogs"`<br>`ResourceType == "PUBLICIPADDRESSES"` | - | 3 | - | - | **3** |
| `Category == "SQLSecurityAuditEvents"`<br>`ResourceProvider == "MICROSOFT.SQL"` | - | 3 | - | - | **3** |
| `Category in "DDoSMitigationFlowLogs,DDoSMitigationReports,DDoSProtectionNotifications"`<br>`Message == "Packet was forwarded to service"`<br>`Message startswith "Protocol violation"`<br>`Resource in ",{Resource:label}"` | - | 3 | - | - | **3** |
| `Category in "AzureFirewallApplicationRule,AzureFirewallDnsProxy,AzureFirewallNetworkRule"`<br>`Resource in ",{Resource:label}"`<br>`ResourceType == "AZUREFIREWALLS"`<br>`msg_s !has ". Rule Collection:"`<br>`msg_s !has ". Url"`<br>`msg_s !has "DNAT"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Policy:"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "Rule Collection:"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Type="`<br>`msg_s !has "Url"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Rule Collection:"`<br>`msg_s has ". Url"`<br>`msg_s has "DNAT"`<br>`msg_s has "Policy:"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Rule Collection:"`<br>`msg_s has "Type="`<br>`msg_s has "Url"`<br>`msg_s has "Web Category:"` | - | 3 | - | - | **3** |
| `Category == "AuditEvent"`<br>`ResourceType == "VAULTS"` | - | 3 | - | - | **3** |
| `Category == "kube-audit"`<br>`Resource in "clusterrolebindings,events,pods,secrets"` | - | 3 | - | - | **3** |
| `Category in "ApplicationGatewayFirewallLog,FrontdoorWebApplicationFirewallLog"`<br>`ResourceProvider == "MICROSOFT.NETWORK"` | - | 2 | - | - | **2** |
| `Category == "ApplicationGatewayFirewallLog"`<br>`action_s in "Blocked,Matched"` | - | 2 | - | - | **2** |
| `Category == "kube-audit"` | - | 2 | - | - | **2** |
| `Category has "kube-audit"` | - | 2 | - | - | **2** |
| `Category == "AzureFirewallNetworkRule"` | - | 1 | - | 1 | **2** |
| `Message == "*"`<br>`Message has "SQL Injection"`<br>`Message has "attack"`<br>`ResourceType == "APPLICATIONGATEWAYS"`<br>`action_s in "Blocked,Detected"`<br>`instanceId_s has "role"` | - | 2 | - | - | **2** |
| `Message has "attack"` | - | 2 | - | - | **2** |
| `Category == "AzureFirewallApplicationRule"` | - | 2 | - | - | **2** |
| `Category == "AzureFirewallNetworkRule"`<br>`Category == "SQLSecurityAuditEvents"` | - | 2 | - | - | **2** |
| `Category in "AzureFirewallApplicationRule,AzureFirewallNetworkRule,EntitlementManagement,FrontdoorWebApplicationFirewallLog,GatewayDiagnosticLog,GroupManagement,IKEDiagnosticLog,NetworkSecurityGroupEvent,RouteDiagnosticLog,TunnelDiagnosticLog,UserManagement,WebApplicationFirewallLogs,kube-audit"`<br>`Category contains "SQL"`<br>`Resource == "SOC-NS-AG-WAFV2"`<br>`ResourceProvider in "MICROSOFT.CONTAINERSERVICE,MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES,SERVERS/DATABASES"`<br>`msg_s !has ". Url"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Url"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Web Category:"` | - | 2 | - | - | **2** |
| `ResourceType == "PUBLICIPADDRESSES"` | - | 2 | - | - | **2** |
| `Category in "ApplicationGatewayFirewallLog,AzureFirewallApplicationRule,AzureFirewallDnsProxy,AzureFirewallNetworkRule,DDoSMitigationReports,FrontdoorWebApplicationFirewallLog,NetworkSecurityGroupEvent,WebApplicationFirewallLogs,kube-audit"`<br>`Category contains "SQL"`<br>`Resource == "SOC-NS-AG-WAFV2"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"`<br>`msg_s !has ". Url"`<br>`msg_s !has "No rule matched"`<br>`msg_s !has "Reason:"`<br>`msg_s !has "Rule Collection"`<br>`msg_s !has "TLS extension was missing"`<br>`msg_s !has "Url"`<br>`msg_s !has "Web Category:"`<br>`msg_s has ". No rule matched"`<br>`msg_s has ". Url"`<br>`msg_s has "Reason:"`<br>`msg_s has "Rule Collection Group"`<br>`msg_s has "Url"`<br>`msg_s has "Web Category:"` | - | 2 | - | - | **2** |
| `Category in "Device,NetworkSecurityGroupEvent,kube-audit"`<br>`Category contains "Device"`<br>`Category contains "SQL"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType in "APPLICATIONGATEWAYS,AZUREFIREWALLS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS,PROFILES,PUBLICIPADDRESSES"` | - | 2 | - | - | **2** |
| `Category in "AutomaticTuning,Basic,Blocks,DatabaseWaitStatistics,Deadlocks,DevOpsOperationsAudit,Errors,InstanceAndAppAdvanced,QueryStoreWaitStatistics,SQLInsights,SQLSecurityAuditEvents,Timeouts,WorkloadManagement"`<br>`Category contains "SQLSecurityAuditEvents"`<br>`ResourceProvider == "MICROSOFT.SQL"`<br>`ResourceType == "SERVERS/DATABASES"` | 1 | - | - | - | **1** |
| `Category in "cluster-autoscaler,guard,kube-apiserver,kube-audit,kube-audit-admin,kube-controller-manager,kube-scheduler"` | 1 | - | - | - | **1** |
| `ResourceProvider == "MICROSOFT.KEYVAULT"` | 1 | - | - | - | **1** |
| `ResourceProvider == "MICROSOFT.EVENTHUB"` | 1 | - | - | - | **1** |
| `ResourceProvider == "MICROSOFT.SEARCH"` | 1 | - | - | - | **1** |
| `ResourceType == "AZUREFIREWALLS"` | 1 | - | - | - | **1** |
| `Category in "NetworkSecurityGroupEvent,NetworkSecurityGroupRuleCounter"` | 1 | - | - | - | **1** |
| `ResourceProvider == "MICROSOFT.SERVICEBUS"` | 1 | - | - | - | **1** |
| `Category == "DDoSMitigationReports"`<br>`ResourceType == "PUBLICIPADDRESSES"` | 1 | - | - | - | **1** |
| `ResourceProvider == "MICROSOFT.BATCH"` | 1 | - | - | - | **1** |
| `ResourceProvider == "MICROSOFT.DATALAKESTORE"` | 1 | - | - | - | **1** |
| `ResourceType in "APPLICATIONGATEWAYS,CDNWEBAPPLICATIONFIREWALLPOLICIES,FRONTDOORS"`<br>`action_s == "Blocked"` | 1 | - | - | - | **1** |
| `ResourceProvider == "MICROSOFT.STREAMANALYTICS"` | 1 | - | - | - | **1** |
| `Category == "kube-audit"`<br>`Resource == "ClusterRoleBinding"` | - | 1 | - | - | **1** |
| `ResourceType == "VAULTS"`<br>`ResultType == "Success"` | - | 1 | - | - | **1** |
| `Category == "NetworkSecurityGroupEvent"`<br>`conditions_destinationPortRange_s in "0-65535,137,137-137,138,138-138,139,139-139,1521,1521-1521,161,161-161,20,20-20,21,21-21,22,22-22,2483,2483-2483,25,25-25,27017,27017-27017,3020,3020-3020,3306,3306-3306,3389,3389-3389,389,389-389,445,445-445,53,53-53,5432,5432-5432"`<br>`conditions_sourceIP_s in "0.0.0.0/0,0.0.0.0/0,0.0.0.0/0"`<br>`conditions_sourcePortRange_s == "0-65535"`<br>`direction_s == "In"` | - | 1 | - | - | **1** |
| `Category in "All,AzureFirewallNetworkRule,NetworkSecurityGroupRuleCounter"`<br>`ResourceProvider == "MICROSOFT.KEYVAULT"`<br>`ResourceType == "AZUREFIREWALLS"`<br>`msg_s !has ". Rule Collection:"`<br>`msg_s !has "DNAT"`<br>`msg_s !has "Policy:"`<br>`msg_s !has "Rule Collection:"`<br>`msg_s !has "Type="`<br>`msg_s has ". Rule Collection:"`<br>`msg_s has "DNAT"`<br>`msg_s has "Policy:"`<br>`msg_s has "Rule Collection:"`<br>`msg_s has "Type="` | - | 1 | - | - | **1** |
| `Category == "kube-audit"`<br>`Category has "kube-audit"` | - | 1 | - | - | **1** |
| `Category == "RequestResponse"`<br>`Resource contains "GPT3"`<br>`ResourceProvider in "MICROSOFT.COGNITIVESERVICES,MICROSOFT.LOGIC"` | - | 1 | - | - | **1** |
| `Resource == "Microsoft.EmptyWorkflow"`<br>`ResourceProvider == "MICROSOFT.LOGIC"` | - | 1 | - | - | **1** |
| `Category in "ApplicationGatewayFirewallLog,FrontdoorWebApplicationFirewallLog"`<br>`ResourceProvider == "MICROSOFT.NETWORK"`<br>`ResourceType == "FRONTDOORS"` | - | 1 | - | - | **1** |
| `Message == "*"`<br>`Message contains "SQL Injection"`<br>`Message contains "attack"`<br>`ResourceType == "APPLICATIONGATEWAYS"`<br>`action_s in "Blocked,Detected"`<br>`instanceId_s contains "role"` | - | 1 | - | - | **1** |
| `Message contains "attack"` | - | 1 | - | - | **1** |
| **Total** | **14** | **125** | **0** | **1** | **140** |

### Category

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `SQLSecurityAuditEvents` | 1 | 38 | - | - | **39** |
| `kube-audit` | 1 | 17 | - | - | **18** |
| `AzureFirewallNetworkRule` | - | 14 | - | 1 | **15** |
| `NetworkSecurityGroupEvent` | 1 | 11 | - | - | **12** |
| `AzureFirewallApplicationRule` | - | 12 | - | - | **12** |
| `ApplicationGatewayFirewallLog` | - | 11 | - | - | **11** |
| `FrontdoorWebApplicationFirewallLog` | - | 11 | - | - | **11** |
| `contains SQL` | - | 10 | - | - | **10** |
| `FrontDoorWebApplicationFirewallLog` | - | 8 | - | - | **8** |
| `DDoSMitigationReports` | 1 | 5 | - | - | **6** |
| `DDoSMitigationFlowLogs` | - | 6 | - | - | **6** |
| `AzureFirewallDnsProxy` | - | 5 | - | - | **5** |
| `ApplicationGatewayAccessLog` | - | 4 | - | - | **4** |
| `FrontdoorAccessLog` | - | 4 | - | - | **4** |
| `WebApplicationFirewallLogs` | - | 4 | - | - | **4** |
| `has kube-audit` | - | 3 | - | - | **3** |
| `DDoSProtectionNotifications` | - | 3 | - | - | **3** |
| `AuditEvent` | - | 3 | - | - | **3** |
| `NetworkSecurityGroupRuleCounter` | 1 | 1 | - | - | **2** |
| `EntitlementManagement` | - | 2 | - | - | **2** |
| `GatewayDiagnosticLog` | - | 2 | - | - | **2** |
| `GroupManagement` | - | 2 | - | - | **2** |
| `IKEDiagnosticLog` | - | 2 | - | - | **2** |
| `RouteDiagnosticLog` | - | 2 | - | - | **2** |
| `TunnelDiagnosticLog` | - | 2 | - | - | **2** |
| `UserManagement` | - | 2 | - | - | **2** |
| `Device` | - | 2 | - | - | **2** |
| `contains Device` | - | 2 | - | - | **2** |
| `AutomaticTuning` | 1 | - | - | - | **1** |
| `Basic` | 1 | - | - | - | **1** |
| `Blocks` | 1 | - | - | - | **1** |
| `DatabaseWaitStatistics` | 1 | - | - | - | **1** |
| `Deadlocks` | 1 | - | - | - | **1** |
| `DevOpsOperationsAudit` | 1 | - | - | - | **1** |
| `Errors` | 1 | - | - | - | **1** |
| `InstanceAndAppAdvanced` | 1 | - | - | - | **1** |
| `QueryStoreWaitStatistics` | 1 | - | - | - | **1** |
| `SQLInsights` | 1 | - | - | - | **1** |
| `Timeouts` | 1 | - | - | - | **1** |
| `WorkloadManagement` | 1 | - | - | - | **1** |
| `contains SQLSecurityAuditEvents` | 1 | - | - | - | **1** |
| `cluster-autoscaler` | 1 | - | - | - | **1** |
| `guard` | 1 | - | - | - | **1** |
| `kube-apiserver` | 1 | - | - | - | **1** |
| `kube-audit-admin` | 1 | - | - | - | **1** |
| `kube-controller-manager` | 1 | - | - | - | **1** |
| `kube-scheduler` | 1 | - | - | - | **1** |
| `All` | - | 1 | - | - | **1** |
| `RequestResponse` | - | 1 | - | - | **1** |

### Message

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has attack` | - | 4 | - | - | **4** |
| `Packet was forwarded to service` | - | 3 | - | - | **3** |
| `startswith Protocol violation` | - | 3 | - | - | **3** |
| `*` | - | 3 | - | - | **3** |
| `has SQL Injection` | - | 2 | - | - | **2** |
| `contains attack` | - | 2 | - | - | **2** |
| `contains SQL Injection` | - | 1 | - | - | **1** |

### Resource

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `{Resource:label}` | - | 6 | - | - | **6** |
| `SOC-NS-AG-WAFV2` | - | 4 | - | - | **4** |
| `clusterrolebindings` | - | 3 | - | - | **3** |
| `events` | - | 3 | - | - | **3** |
| `pods` | - | 3 | - | - | **3** |
| `secrets` | - | 3 | - | - | **3** |
| `ClusterRoleBinding` | - | 1 | - | - | **1** |
| `contains GPT3` | - | 1 | - | - | **1** |
| `Microsoft.EmptyWorkflow` | - | 1 | - | - | **1** |

### ResourceProvider

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `MICROSOFT.KEYVAULT` | 1 | 11 | - | - | **12** |
| `MICROSOFT.LOGIC` | 1 | 6 | - | - | **7** |
| `MICROSOFT.SQL` | 1 | 3 | - | - | **4** |
| `MICROSOFT.NETWORK` | - | 3 | - | - | **3** |
| `MICROSOFT.CONTAINERSERVICE` | - | 2 | - | - | **2** |
| `MICROSOFT.EVENTHUB` | 1 | - | - | - | **1** |
| `MICROSOFT.SEARCH` | 1 | - | - | - | **1** |
| `MICROSOFT.SERVICEBUS` | 1 | - | - | - | **1** |
| `MICROSOFT.BATCH` | 1 | - | - | - | **1** |
| `MICROSOFT.DATALAKESTORE` | 1 | - | - | - | **1** |
| `MICROSOFT.STREAMANALYTICS` | 1 | - | - | - | **1** |
| `MICROSOFT.COGNITIVESERVICES` | - | 1 | - | - | **1** |

### ResourceType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `APPLICATIONGATEWAYS` | 1 | 18 | - | - | **19** |
| `AZUREFIREWALLS` | 1 | 17 | - | - | **18** |
| `PUBLICIPADDRESSES` | 1 | 15 | - | - | **16** |
| `VAULTS` | - | 15 | - | - | **15** |
| `FRONTDOORS` | 1 | 11 | - | - | **12** |
| `CDNWEBAPPLICATIONFIREWALLPOLICIES` | 1 | 10 | - | - | **11** |
| `PROFILES` | - | 10 | - | - | **10** |
| `SERVERS/DATABASES` | 1 | 7 | - | - | **8** |

### ResultType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Success` | - | 1 | - | - | **1** |

### action_s

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Blocked` | 1 | 5 | - | - | **6** |
| `AnomalyScoring` | - | 4 | - | - | **4** |
| `Block` | - | 4 | - | - | **4** |
| `Detected` | - | 3 | - | - | **3** |
| `Matched` | - | 2 | - | - | **2** |

### conditions_destinationPortRange_s

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `0-65535` | - | 1 | - | - | **1** |
| `137` | - | 1 | - | - | **1** |
| `137-137` | - | 1 | - | - | **1** |
| `138` | - | 1 | - | - | **1** |
| `138-138` | - | 1 | - | - | **1** |
| `139` | - | 1 | - | - | **1** |
| `139-139` | - | 1 | - | - | **1** |
| `1521` | - | 1 | - | - | **1** |
| `1521-1521` | - | 1 | - | - | **1** |
| `161` | - | 1 | - | - | **1** |
| `161-161` | - | 1 | - | - | **1** |
| `20` | - | 1 | - | - | **1** |
| `20-20` | - | 1 | - | - | **1** |
| `21` | - | 1 | - | - | **1** |
| `21-21` | - | 1 | - | - | **1** |
| `22` | - | 1 | - | - | **1** |
| `22-22` | - | 1 | - | - | **1** |
| `2483` | - | 1 | - | - | **1** |
| `2483-2483` | - | 1 | - | - | **1** |
| `25` | - | 1 | - | - | **1** |
| `25-25` | - | 1 | - | - | **1** |
| `27017` | - | 1 | - | - | **1** |
| `27017-27017` | - | 1 | - | - | **1** |
| `3020` | - | 1 | - | - | **1** |
| `3020-3020` | - | 1 | - | - | **1** |
| `3306` | - | 1 | - | - | **1** |
| `3306-3306` | - | 1 | - | - | **1** |
| `3389` | - | 1 | - | - | **1** |
| `3389-3389` | - | 1 | - | - | **1** |
| `389` | - | 1 | - | - | **1** |
| `389-389` | - | 1 | - | - | **1** |
| `445` | - | 1 | - | - | **1** |
| `445-445` | - | 1 | - | - | **1** |
| `53` | - | 1 | - | - | **1** |
| `53-53` | - | 1 | - | - | **1** |
| `5432` | - | 1 | - | - | **1** |
| `5432-5432` | - | 1 | - | - | **1** |

### conditions_sourceIP_s

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `0.0.0.0/0` | - | 3 | - | - | **3** |

### conditions_sourcePortRange_s

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `0-65535` | - | 1 | - | - | **1** |

### direction_s

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `In` | - | 1 | - | - | **1** |

### instanceId_s

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `has role` | - | 2 | - | - | **2** |
| `contains role` | - | 1 | - | - | **1** |

### msg_s

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!has . Url` | - | 7 | - | - | **7** |
| `!has No rule matched` | - | 7 | - | - | **7** |
| `!has Reason:` | - | 7 | - | - | **7** |
| `!has Rule Collection` | - | 7 | - | - | **7** |
| `!has TLS extension was missing` | - | 7 | - | - | **7** |
| `!has Web Category:` | - | 7 | - | - | **7** |
| `has . No rule matched` | - | 7 | - | - | **7** |
| `has . Url` | - | 7 | - | - | **7** |
| `has Reason:` | - | 7 | - | - | **7** |
| `has Rule Collection Group` | - | 7 | - | - | **7** |
| `has Web Category:` | - | 7 | - | - | **7** |
| `!has Url` | - | 5 | - | - | **5** |
| `has Url` | - | 5 | - | - | **5** |
| `!has . Rule Collection:` | - | 4 | - | - | **4** |
| `!has DNAT` | - | 4 | - | - | **4** |
| `!has Policy:` | - | 4 | - | - | **4** |
| `!has Rule Collection:` | - | 4 | - | - | **4** |
| `!has Type=` | - | 4 | - | - | **4** |
| `has . Rule Collection:` | - | 4 | - | - | **4** |
| `has DNAT` | - | 4 | - | - | **4** |
| `has Policy:` | - | 4 | - | - | **4** |
| `has Rule Collection:` | - | 4 | - | - | **4** |
| `has Type=` | - | 4 | - | - | **4** |

### policyMode_s

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Prevention` | - | 4 | - | - | **4** |

### ruleName_s

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains 949110` | - | 4 | - | - | **4** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

