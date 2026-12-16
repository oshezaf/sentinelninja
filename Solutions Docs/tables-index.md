# Microsoft Sentinel Tables Index

Tables in Microsoft Sentinel store the security data ingested by data connectors and referenced by content items such as analytics rules and hunting queries. Each table represents a specific data type (such as sign-in logs, network traffic, or security events) and follows a defined schema with columns for relevant attributes.

**Browse:** [🏠](README.md) · [Solutions](solutions-index.md) · [Connectors](connectors-index.md) · [Methods](methods-index.md) · **Tables** · [Content](content/content-index.md) · [Parsers](parsers/parsers-index.md) · [ASIM Parsers](asim/asim-index.md) · [ASIM Products](asim/asim-products-index.md) · [Logic Apps](logic-apps/logic-apps-index.md) · [📊](statistics.md)

---

**2572 tables** documented (1321 ingested by connectors, 291 referenced by content only). See [📊 Statistics](statistics.md) for detailed breakdowns.

The **Discovered Via** column shows how each table was identified. When a table appears in multiple sources, the highest-priority source is shown:

1. **Connector** — the table is ingested by a data connector
2. **Content** — the table is referenced by content items (analytics rules, hunting queries, workbooks, or playbooks)
3. **Docs** — the table appears in Microsoft documentation (Azure Monitor, Defender XDR, Sentinel, or feature support references)
4. **Schema** — the table was identified from schema definitions (DCR files, Azure Monitor docs, or KQL validation)

---

Browse tables alphabetically:

**Jump to:** [A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) | [H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) | [O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) | [V](#v) | [W](#w) | [X](#x) | [Z](#z)

> ➕ **Additional Info:** This item has extra documentation, setup guides, or troubleshooting resources.

> 📖 **Schema:** Column schema information is available for this table.

> 🔶 **CLv1:** This table uses the legacy Custom Log V1 schema format with type-suffixed column names (e.g. `_s`, `_d`, `_b`, `_t`, `_g`). Note: identification is based on column name suffixes which are also permitted in CLv2, so this classification may not always be accurate.

## A

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [AACAudit](tables/aacaudit.md) 📖 | Docs | - | - | - |
| [AACHttpRequest](tables/aachttprequest.md) 📖 | Docs | - | - | - |
| [AADAgentRiskEvents](tables/aadagentriskevents.md) 📖 | Docs | - | - | - |
| [AADB2CRequestLogs](tables/aadb2crequestlogs.md) 📖 | Docs | - | - | - |
| [AADCustomSecurityAttributeAuditLogs](tables/aadcustomsecurityattributeauditlogs.md) 📖 | Docs | - | - | - |
| [AADDomainServicesAccountLogon](tables/aaddomainservicesaccountlogon.md) 📖 | Docs | - | - | - |
| [AADDomainServicesAccountManagement](tables/aaddomainservicesaccountmanagement.md) 📖 | Docs | - | - | - |
| [AADDomainServicesDirectoryServiceAccess](tables/aaddomainservicesdirectoryserviceaccess.md) 📖 | Docs | - | - | - |
| [AADDomainServicesDNSAuditsDynamicUpdates](tables/aaddomainservicesdnsauditsdynamicupdates.md) 📖 | Docs | - | - | - |
| [AADDomainServicesDNSAuditsGeneral](tables/aaddomainservicesdnsauditsgeneral.md) 📖 | Docs | - | - | - |
| [AADDomainServicesLogonLogoff](tables/aaddomainserviceslogonlogoff.md) 📖 | Docs | - | - | - |
| [AADDomainServicesPolicyChange](tables/aaddomainservicespolicychange.md) 📖 | Docs | - | - | - |
| [AADDomainServicesPrivilegeUse](tables/aaddomainservicesprivilegeuse.md) 📖 | Docs | - | - | - |
| [AADDomainServicesSystemSecurity](tables/aaddomainservicessystemsecurity.md) 📖 | Docs | - | - | - |
| [AADGraphActivityLogs](tables/aadgraphactivitylogs.md) 📖 | Docs | - | - | - |
| [AADManagedIdentitySignInLogs](tables/aadmanagedidentitysigninlogs.md) 📖 | Connector | [4](tables/aadmanagedidentitysigninlogs.md) | [1](tables/aadmanagedidentitysigninlogs.md) | Analytics, Workbooks (2) |
| [AADNonInteractiveUserSignInLogs](tables/aadnoninteractiveusersigninlogs.md) 📖 | Connector | [16](tables/aadnoninteractiveusersigninlogs.md) | [1](tables/aadnoninteractiveusersigninlogs.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [AADProvisioningLogs](tables/aadprovisioninglogs.md) 📖 | Connector | [1](tables/aadprovisioninglogs.md) | [1](tables/aadprovisioninglogs.md) | Workbooks |
| [AADRiskyAgents](tables/aadriskyagents.md) 📖 | Docs | - | - | - |
| [AADRiskyServicePrincipals](tables/aadriskyserviceprincipals.md) 📖 | Connector | [1](tables/aadriskyserviceprincipals.md) | [1](tables/aadriskyserviceprincipals.md) | Workbooks |
| [AADRiskyUsers](tables/aadriskyusers.md) 📖 | Connector | [1](tables/aadriskyusers.md) | [1](tables/aadriskyusers.md) | Workbooks |
| [AADServicePrincipalRiskEvents](tables/aadserviceprincipalriskevents.md) 📖 | Connector | [1](tables/aadserviceprincipalriskevents.md) | [1](tables/aadserviceprincipalriskevents.md) | Workbooks |
| [AADServicePrincipalSignInLogs](tables/aadserviceprincipalsigninlogs.md) 📖 | Connector | [7](tables/aadserviceprincipalsigninlogs.md) | [1](tables/aadserviceprincipalsigninlogs.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [AADSignInEventsBeta](tables/aadsignineventsbeta.md) 📖 | Content | [1](tables/aadsignineventsbeta.md) | - | Hunting |
| [AADSpnSignInEventsBeta](tables/aadspnsignineventsbeta.md) 📖 | Docs | - | - | - |
| [AADUserInfo_CL](tables/aaduserinfo-cl.md) 📖 | Schema | - | - | - |
| [AADUserRiskEvents](tables/aaduserriskevents.md) 📖 | Connector | [7](tables/aaduserriskevents.md) | [1](tables/aaduserriskevents.md) | Hunting, Workbooks (2) |
| [ABAPAuditLog](tables/abapauditlog.md) 📖 | Connector | [6](tables/abapauditlog.md) | [6](tables/abapauditlog.md) | - |
| [ABAPAuditLog_CL](tables/abapauditlog-cl.md) ➕ 🔶 | Connector | [1](tables/abapauditlog-cl.md) | [1](tables/abapauditlog-cl.md) | - |
| [ABAPAuthorizationDetails](tables/abapauthorizationdetails.md) 📖 | Connector | [1](tables/abapauthorizationdetails.md) | [1](tables/abapauthorizationdetails.md) | - |
| [ABAPAuthorizationDetails_CL](tables/abapauthorizationdetails-cl.md) 🔶 | Connector | [1](tables/abapauthorizationdetails-cl.md) | [1](tables/abapauthorizationdetails-cl.md) | - |
| [ABAPChangeDocsLog](tables/abapchangedocslog.md) 📖 | Connector | [1](tables/abapchangedocslog.md) | [1](tables/abapchangedocslog.md) | - |
| [ABAPChangeDocsLog_CL](tables/abapchangedocslog-cl.md) ➕ 🔶 | Connector | [1](tables/abapchangedocslog-cl.md) | [1](tables/abapchangedocslog-cl.md) | - |
| [ABAPTableDataLog](tables/abaptabledatalog.md) 📖 | Docs | - | - | - |
| [ABAPUserDetails](tables/abapuserdetails.md) 📖 | Connector | [1](tables/abapuserdetails.md) | [1](tables/abapuserdetails.md) | - |
| [ABAPUserDetails_CL](tables/abapuserdetails-cl.md) 🔶 | Connector | [1](tables/abapuserdetails-cl.md) | [1](tables/abapuserdetails-cl.md) | - |
| [ABNORMAL_CASES_CL](tables/abnormal-cases-cl.md) 📖 | Connector | [1](tables/abnormal-cases-cl.md) | [1](tables/abnormal-cases-cl.md) | - |
| [ABNORMAL_SECURITY_ABUSE_MAILBOX_CL](tables/abnormal-security-abuse-mailbox-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-security-abuse-mailbox-cl.md) | [1](tables/abnormal-security-abuse-mailbox-cl.md) | Analytics, Hunting, Workbooks |
| [ABNORMAL_SECURITY_ATO_CASE_CL](tables/abnormal-security-ato-case-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-security-ato-case-cl.md) | [1](tables/abnormal-security-ato-case-cl.md) | Analytics, Workbooks |
| [ABNORMAL_SECURITY_AUDIT_LOG_CL](tables/abnormal-security-audit-log-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-security-audit-log-cl.md) | [1](tables/abnormal-security-audit-log-cl.md) | - |
| [ABNORMAL_SECURITY_CASE_CL](tables/abnormal-security-case-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-security-case-cl.md) | [1](tables/abnormal-security-case-cl.md) | - |
| [ABNORMAL_SECURITY_LOGS_CL](tables/abnormal-security-logs-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-security-logs-cl.md) | [1](tables/abnormal-security-logs-cl.md) | - |
| [ABNORMAL_SECURITY_POSTURE_CHANGE_CL](tables/abnormal-security-posture-change-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-security-posture-change-cl.md) | [1](tables/abnormal-security-posture-change-cl.md) | - |
| [ABNORMAL_SECURITY_REMEDIATION_CL](tables/abnormal-security-remediation-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-security-remediation-cl.md) | [1](tables/abnormal-security-remediation-cl.md) | - |
| [ABNORMAL_SECURITY_THREAT_LOG_CL](tables/abnormal-security-threat-log-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-security-threat-log-cl.md) | [1](tables/abnormal-security-threat-log-cl.md) | Analytics, Hunting, Workbooks |
| [ABNORMAL_SECURITY_VENDOR_CASE_CL](tables/abnormal-security-vendor-case-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-security-vendor-case-cl.md) | [1](tables/abnormal-security-vendor-case-cl.md) | Analytics, Hunting, Workbooks |
| [ABNORMAL_THREAT_MESSAGES_CL](tables/abnormal-threat-messages-cl.md) 📖 🔶 | Connector | [1](tables/abnormal-threat-messages-cl.md) | [1](tables/abnormal-threat-messages-cl.md) | - |
| [ABSBotRequests](tables/absbotrequests.md) 📖 | Docs | - | - | - |
| [ACICollaborationAudit](tables/acicollaborationaudit.md) 📖 | Docs | - | - | - |
| [ACLTransactionLogs](tables/acltransactionlogs.md) 📖 | Docs | - | - | - |
| [ACLUserDefinedLogs](tables/acluserdefinedlogs.md) 📖 | Docs | - | - | - |
| [ACRConnectedClientList](tables/acrconnectedclientlist.md) 📖 | Docs | - | - | - |
| [ACREntraAuthenticationAuditLog](tables/acrentraauthenticationauditlog.md) 📖 | Docs | - | - | - |
| [ACSAdvancedMessagingOperations](tables/acsadvancedmessagingoperations.md) 📖 | Docs | - | - | - |
| [ACSAuthIncomingOperations](tables/acsauthincomingoperations.md) 📖 | Docs | - | - | - |
| [ACSBillingUsage](tables/acsbillingusage.md) 📖 | Docs | - | - | - |
| [ACSCallAutomationIncomingOperations](tables/acscallautomationincomingoperations.md) 📖 | Docs | - | - | - |
| [ACSCallAutomationMediaSummary](tables/acscallautomationmediasummary.md) 📖 | Docs | - | - | - |
| [ACSCallAutomationStreamingUsage](tables/acscallautomationstreamingusage.md) 📖 | Docs | - | - | - |
| [ACSCallClientMediaStatsTimeSeries](tables/acscallclientmediastatstimeseries.md) 📖 | Docs | - | - | - |
| [ACSCallClientOperations](tables/acscallclientoperations.md) 📖 | Docs | - | - | - |
| [ACSCallClientServiceRequestAndOutcome](tables/acscallclientservicerequestandoutcome.md) 📖 | Docs | - | - | - |
| [ACSCallClosedCaptionsSummary](tables/acscallclosedcaptionssummary.md) 📖 | Docs | - | - | - |
| [ACSCallDiagnostics](tables/acscalldiagnostics.md) 📖 | Docs | - | - | - |
| [ACSCallDiagnosticsUpdates](tables/acscalldiagnosticsupdates.md) 📖 | Docs | - | - | - |
| [ACSCallingMetrics](tables/acscallingmetrics.md) 📖 | Docs | - | - | - |
| [ACSCallRecordingIncomingOperations](tables/acscallrecordingincomingoperations.md) 📖 | Docs | - | - | - |
| [ACSCallRecordingSummary](tables/acscallrecordingsummary.md) 📖 | Docs | - | - | - |
| [ACSCallSummary](tables/acscallsummary.md) 📖 | Docs | - | - | - |
| [ACSCallSummaryUpdates](tables/acscallsummaryupdates.md) 📖 | Docs | - | - | - |
| [ACSCallSurvey](tables/acscallsurvey.md) 📖 | Docs | - | - | - |
| [ACSChatIncomingOperations](tables/acschatincomingoperations.md) 📖 | Docs | - | - | - |
| [ACSEmailSendMailOperational](tables/acsemailsendmailoperational.md) 📖 | Docs | - | - | - |
| [ACSEmailStatusUpdateOperational](tables/acsemailstatusupdateoperational.md) 📖 | Docs | - | - | - |
| [ACSEmailUserEngagementOperational](tables/acsemailuserengagementoperational.md) 📖 | Docs | - | - | - |
| [ACSJobRouterIncomingOperations](tables/acsjobrouterincomingoperations.md) 📖 | Docs | - | - | - |
| [ACSOptOutManagementOperations](tables/acsoptoutmanagementoperations.md) 📖 | Docs | - | - | - |
| [ACSRoomsIncomingOperations](tables/acsroomsincomingoperations.md) 📖 | Docs | - | - | - |
| [ACSSMSIncomingOperations](tables/acssmsincomingoperations.md) 📖 | Docs | - | - | - |
| [ADAssessmentRecommendation](tables/adassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [AddonAzureBackupAlerts](tables/addonazurebackupalerts.md) 📖 | Docs | - | - | - |
| [AddonAzureBackupJobs](tables/addonazurebackupjobs.md) 📖 | Docs | - | - | - |
| [AddonAzureBackupPolicy](tables/addonazurebackuppolicy.md) 📖 | Docs | - | - | - |
| [AddonAzureBackupProtectedInstance](tables/addonazurebackupprotectedinstance.md) 📖 | Docs | - | - | - |
| [AddonAzureBackupStorage](tables/addonazurebackupstorage.md) 📖 | Docs | - | - | - |
| [ADFActivityRun](tables/adfactivityrun.md) 📖 | Docs | - | - | - |
| [ADFAirflowSchedulerLogs](tables/adfairflowschedulerlogs.md) 📖 | Docs | - | - | - |
| [ADFAirflowTaskLogs](tables/adfairflowtasklogs.md) 📖 | Docs | - | - | - |
| [ADFAirflowWebLogs](tables/adfairflowweblogs.md) 📖 | Docs | - | - | - |
| [ADFAirflowWorkerLogs](tables/adfairflowworkerlogs.md) 📖 | Docs | - | - | - |
| [ADFPipelineRun](tables/adfpipelinerun.md) 📖 | Docs | - | - | - |
| [ADFSandboxActivityRun](tables/adfsandboxactivityrun.md) 📖 | Docs | - | - | - |
| [ADFSandboxPipelineRun](tables/adfsandboxpipelinerun.md) 📖 | Docs | - | - | - |
| [ADFSSignInLogs](tables/adfssigninlogs.md) 📖 | Connector | [2](tables/adfssigninlogs.md) | [1](tables/adfssigninlogs.md) | Analytics, Workbooks, custom_detection |
| [ADFSSISIntegrationRuntimeLogs](tables/adfssisintegrationruntimelogs.md) 📖 | Docs | - | - | - |
| [ADFSSISPackageEventMessageContext](tables/adfssispackageeventmessagecontext.md) 📖 | Docs | - | - | - |
| [ADFSSISPackageEventMessages](tables/adfssispackageeventmessages.md) 📖 | Docs | - | - | - |
| [ADFSSISPackageExecutableStatistics](tables/adfssispackageexecutablestatistics.md) 📖 | Docs | - | - | - |
| [ADFSSISPackageExecutionComponentPhases](tables/adfssispackageexecutioncomponentphases.md) 📖 | Docs | - | - | - |
| [ADFSSISPackageExecutionDataStatistics](tables/adfssispackageexecutiondatastatistics.md) 📖 | Docs | - | - | - |
| [ADFTriggerRun](tables/adftriggerrun.md) 📖 | Docs | - | - | - |
| [ADOAuditLogs_CL](tables/adoauditlogs-cl.md) 📖 | Connector | [1](tables/adoauditlogs-cl.md) | [1](tables/adoauditlogs-cl.md) | Analytics, Hunting |
| [ADReplicationResult](tables/adreplicationresult.md) 📖 | Docs | - | - | - |
| [ADSecurityAssessmentRecommendation](tables/adsecurityassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [ADTDataHistoryOperation](tables/adtdatahistoryoperation.md) 📖 | Docs | - | - | - |
| [ADTDigitalTwinsOperation](tables/adtdigitaltwinsoperation.md) 📖 | Docs | - | - | - |
| [ADTEventRoutesOperation](tables/adteventroutesoperation.md) 📖 | Docs | - | - | - |
| [ADTModelsOperation](tables/adtmodelsoperation.md) 📖 | Docs | - | - | - |
| [ADTQueryOperation](tables/adtqueryoperation.md) 📖 | Docs | - | - | - |
| [ADXCommand](tables/adxcommand.md) 📖 | Docs | - | - | - |
| [ADXDataOperation](tables/adxdataoperation.md) 📖 | Docs | - | - | - |
| [ADXIngestionBatching](tables/adxingestionbatching.md) 📖 | Docs | - | - | - |
| [ADXJournal](tables/adxjournal.md) 📖 | Docs | - | - | - |
| [ADXQuery](tables/adxquery.md) 📖 | Docs | - | - | - |
| [ADXTableDetails](tables/adxtabledetails.md) 📖 | Content | - | - | Workbooks |
| [ADXTableUsageStatistics](tables/adxtableusagestatistics.md) 📖 | Docs | - | - | - |
| [AegDataPlaneRequests](tables/aegdataplanerequests.md) 📖 | Docs | - | - | - |
| [AegDeliveryFailureLogs](tables/aegdeliveryfailurelogs.md) 📖 | Docs | - | - | - |
| [AegPublishFailureLogs](tables/aegpublishfailurelogs.md) 📖 | Docs | - | - | - |
| [AEWAssignmentBlobLogs](tables/aewassignmentbloblogs.md) 📖 | Docs | - | - | - |
| [AEWAuditLogs](tables/aewauditlogs.md) 📖 | Docs | - | - | - |
| [AEWComputePipelinesLogs](tables/aewcomputepipelineslogs.md) 📖 | Docs | - | - | - |
| [AEWExperimentAssignmentSummary](tables/aewexperimentassignmentsummary.md) 📖 | Docs | - | - | - |
| [AEWExperimentScorecardMetricPairs](tables/aewexperimentscorecardmetricpairs.md) 📖 | Docs | - | - | - |
| [AEWExperimentScorecards](tables/aewexperimentscorecards.md) 📖 | Docs | - | - | - |
| [AFSAuditLogs](tables/afsauditlogs.md) 📖 | Docs | - | - | - |
| [agari_apdpolicy_log_CL](tables/agari-apdpolicy-log-cl.md) 📖 🔶 | Connector | [1](tables/agari-apdpolicy-log-cl.md) | [1](tables/agari-apdpolicy-log-cl.md) | - |
| [agari_apdtc_log_CL](tables/agari-apdtc-log-cl.md) 📖 🔶 | Connector | [1](tables/agari-apdtc-log-cl.md) | [1](tables/agari-apdtc-log-cl.md) | - |
| [agari_bpalerts_log_CL](tables/agari-bpalerts-log-cl.md) 📖 | Connector | [1](tables/agari-bpalerts-log-cl.md) | [1](tables/agari-bpalerts-log-cl.md) | - |
| [AgariAPDPolicyLog_CL](tables/agariapdpolicylog-cl.md) 📖 | Connector | [1](tables/agariapdpolicylog-cl.md) | [1](tables/agariapdpolicylog-cl.md) | - |
| [AgariAPDTCLog_CL](tables/agariapdtclog-cl.md) 📖 | Connector | [1](tables/agariapdtclog-cl.md) | [1](tables/agariapdtclog-cl.md) | - |
| [AgariBPAlertsLog_CL](tables/agaribpalertslog-cl.md) 📖 | Connector | [1](tables/agaribpalertslog-cl.md) | [1](tables/agaribpalertslog-cl.md) | - |
| [AgariBPThreatFeedSubs_CL](tables/agaribpthreatfeedsubs-cl.md) 📖 | Connector | [1](tables/agaribpthreatfeedsubs-cl.md) | [1](tables/agaribpthreatfeedsubs-cl.md) | - |
| [AGCAccessLogs](tables/agcaccesslogs.md) 📖 | Docs | - | - | - |
| [AGCFirewallLogs](tables/agcfirewalllogs.md) 📖 | Docs | - | - | - |
| [AgentFabricFlowLogs](tables/agentfabricflowlogs.md) 📖 | Docs | - | - | - |
| [AgentsInfo](tables/agentsinfo.md) 📖 | Content | - | - | Hunting |
| [AggregatedSecurityAlert](tables/aggregatedsecurityalert.md) 📖 | Docs | - | - | - |
| [AgriFoodApplicationAuditLogs](tables/agrifoodapplicationauditlogs.md) 📖 | Docs | - | - | - |
| [AgriFoodFarmManagementLogs](tables/agrifoodfarmmanagementlogs.md) 📖 | Docs | - | - | - |
| [AgriFoodFarmOperationLogs](tables/agrifoodfarmoperationlogs.md) 📖 | Docs | - | - | - |
| [AgriFoodInsightLogs](tables/agrifoodinsightlogs.md) 📖 | Docs | - | - | - |
| [AgriFoodJobProcessedLogs](tables/agrifoodjobprocessedlogs.md) 📖 | Docs | - | - | - |
| [AgriFoodModelInferenceLogs](tables/agrifoodmodelinferencelogs.md) 📖 | Docs | - | - | - |
| [AgriFoodProviderAuthLogs](tables/agrifoodproviderauthlogs.md) 📖 | Docs | - | - | - |
| [AgriFoodSatelliteLogs](tables/agrifoodsatellitelogs.md) 📖 | Docs | - | - | - |
| [AgriFoodSensorManagementLogs](tables/agrifoodsensormanagementlogs.md) 📖 | Docs | - | - | - |
| [AgriFoodWeatherLogs](tables/agrifoodweatherlogs.md) 📖 | Docs | - | - | - |
| [AGSGrafanaAlertAuthFailure](tables/agsgrafanaalertauthfailure.md) 📖 | Docs | - | - | - |
| [AGSGrafanaLoginEvents](tables/agsgrafanaloginevents.md) 📖 | Docs | - | - | - |
| [AGSGrafanaUsageInsightsEvents](tables/agsgrafanausageinsightsevents.md) 📖 | Docs | - | - | - |
| [AGSUpdateEvents](tables/agsupdateevents.md) 📖 | Docs | - | - | - |
| [AGWAccessLogs](tables/agwaccesslogs.md) 📖 | Content | [1](tables/agwaccesslogs.md) | - | Analytics, custom_detection |
| [AGWFirewallLogs](tables/agwfirewalllogs.md) 📖 | Content | [1](tables/agwfirewalllogs.md) | - | Analytics, custom_detection |
| [AGWPerformanceLogs](tables/agwperformancelogs.md) 📖 | Docs | - | - | - |
| [AHCIDiagnosticLogs](tables/ahcidiagnosticlogs.md) 📖 | Docs | - | - | - |
| [AHDSDeidAuditLogs](tables/ahdsdeidauditlogs.md) 📖 | Docs | - | - | - |
| [AHDSDicomAuditLogs](tables/ahdsdicomauditlogs.md) 📖 | Docs | - | - | - |
| [AHDSDicomDiagnosticLogs](tables/ahdsdicomdiagnosticlogs.md) 📖 | Docs | - | - | - |
| [AHDSMedTechDiagnosticLogs](tables/ahdsmedtechdiagnosticlogs.md) 📖 | Docs | - | - | - |
| [AirflowDagProcessingLogs](tables/airflowdagprocessinglogs.md) 📖 | Docs | - | - | - |
| [AirlockDigitalExecutionHistories](tables/airlockdigitalexecutionhistories.md) | Docs | - | - | - |
| [AirlockDigitalExecutionHistories_CL](tables/airlockdigitalexecutionhistories-cl.md) 📖 | Connector | [1](tables/airlockdigitalexecutionhistories-cl.md) | [4](tables/airlockdigitalexecutionhistories-cl.md) | - |
| [AirlockDigitalFileActivitySummary](tables/airlockdigitalfileactivitysummary.md) | Docs | - | - | - |
| [AirlockDigitalFileActivitySummary_CL](tables/airlockdigitalfileactivitysummary-cl.md) 📖 | Connector | [1](tables/airlockdigitalfileactivitysummary-cl.md) | [1](tables/airlockdigitalfileactivitysummary-cl.md) | - |
| [AirlockDigitalPolicyChanges_CL](tables/airlockdigitalpolicychanges-cl.md) 📖 | Connector | [1](tables/airlockdigitalpolicychanges-cl.md) | [1](tables/airlockdigitalpolicychanges-cl.md) | - |
| [AirlockDigitalServerActivities](tables/airlockdigitalserveractivities.md) | Docs | - | - | - |
| [AirlockDigitalServerActivities_CL](tables/airlockdigitalserveractivities-cl.md) 📖 | Connector | [1](tables/airlockdigitalserveractivities-cl.md) | [4](tables/airlockdigitalserveractivities-cl.md) | - |
| [AIShield_CL](tables/aishield-cl.md) 📖 | Connector | [1](tables/aishield-cl.md) | [1](tables/aishield-cl.md) | Analytics, Workbooks |
| [AkamaiDataStreamWebLog_CL](tables/akamaidatastreamweblog-cl.md) 📖 | Connector | [1](tables/akamaidatastreamweblog-cl.md) | [1](tables/akamaidatastreamweblog-cl.md) | - |
| [AkamaiSIEMEvent_CL](tables/akamaisiemevent-cl.md) 📖 | Connector | [1](tables/akamaisiemevent-cl.md) | [1](tables/akamaisiemevent-cl.md) | - |
| [AKSAudit](tables/aksaudit.md) 📖 | Docs | - | - | - |
| [AKSAuditAdmin](tables/aksauditadmin.md) 📖 | Docs | - | - | - |
| [AKSControlPlane](tables/akscontrolplane.md) 📖 | Docs | - | - | - |
| [ALBHealthEvent](tables/albhealthevent.md) 📖 | Docs | - | - | - |
| [Alert](tables/alert.md) 📖 | Docs | - | - | - |
| [AlertEvidence](tables/alertevidence.md) 📖 | Content | [14](tables/alertevidence.md) | - | Analytics, Hunting, Workbooks (2), custom_detection |
| [AlertHistory](tables/alerthistory.md) 📖 | Docs | - | - | - |
| [AlertInfo](tables/alertinfo.md) 📖 | Content | [13](tables/alertinfo.md) | - | Analytics, Hunting, Workbooks (2), custom_detection |
| [Alerts_data_CL](tables/alerts-data-cl.md) 📖 | Schema | - | - | - |
| [alertscompromisedcredentialdata_CL](tables/alertscompromisedcredentialdata-cl.md) 📖 🔶 | Connector | [1](tables/alertscompromisedcredentialdata-cl.md) | [1](tables/alertscompromisedcredentialdata-cl.md) | Workbooks |
| [alertsctepdata_CL](tables/alertsctepdata-cl.md) 📖 🔶 | Connector | [1](tables/alertsctepdata-cl.md) | [1](tables/alertsctepdata-cl.md) | Workbooks |
| [alertsdlpdata_CL](tables/alertsdlpdata-cl.md) 📖 🔶 | Connector | [1](tables/alertsdlpdata-cl.md) | [1](tables/alertsdlpdata-cl.md) | Workbooks |
| [alertsmalsitedata_CL](tables/alertsmalsitedata-cl.md) 📖 🔶 | Connector | [1](tables/alertsmalsitedata-cl.md) | [1](tables/alertsmalsitedata-cl.md) | Workbooks |
| [alertsmalwaredata_CL](tables/alertsmalwaredata-cl.md) 📖 🔶 | Connector | [1](tables/alertsmalwaredata-cl.md) | [1](tables/alertsmalwaredata-cl.md) | Workbooks |
| [alertspolicydata_CL](tables/alertspolicydata-cl.md) 📖 🔶 | Connector | [1](tables/alertspolicydata-cl.md) | [1](tables/alertspolicydata-cl.md) | Workbooks |
| [alertsquarantinedata_CL](tables/alertsquarantinedata-cl.md) 📖 🔶 | Connector | [1](tables/alertsquarantinedata-cl.md) | [1](tables/alertsquarantinedata-cl.md) | Workbooks |
| [alertsremediationdata_CL](tables/alertsremediationdata-cl.md) 📖 🔶 | Connector | [1](tables/alertsremediationdata-cl.md) | [1](tables/alertsremediationdata-cl.md) | Workbooks |
| [alertssecurityassessmentdata_CL](tables/alertssecurityassessmentdata-cl.md) 📖 🔶 | Connector | [1](tables/alertssecurityassessmentdata-cl.md) | [1](tables/alertssecurityassessmentdata-cl.md) | Workbooks |
| [alertsubadata_CL](tables/alertsubadata-cl.md) 📖 🔶 | Connector | [1](tables/alertsubadata-cl.md) | [1](tables/alertsubadata-cl.md) | Workbooks |
| [AlibabaCloudAPIGatewayLogs](tables/alibabacloudapigatewaylogs.md) | Connector | [1](tables/alibabacloudapigatewaylogs.md) | [1](tables/alibabacloudapigatewaylogs.md) | - |
| [AlibabaCloudVPCFlowLogs](tables/alibabacloudvpcflowlogs.md) | Connector | [1](tables/alibabacloudvpcflowlogs.md) | [1](tables/alibabacloudvpcflowlogs.md) | - |
| [AlibabaCloudWAFLogs](tables/alibabacloudwaflogs.md) | Connector | [1](tables/alibabacloudwaflogs.md) | [1](tables/alibabacloudwaflogs.md) | - |
| [AliCloud_CL](tables/alicloud-cl.md) 📖 | Connector | [1](tables/alicloud-cl.md) | [1](tables/alicloud-cl.md) | Workbooks |
| [AliCloudActionTrailLogs_CL](tables/alicloudactiontraillogs-cl.md) 📖 | Connector | [1](tables/alicloudactiontraillogs-cl.md) | [1](tables/alicloudactiontraillogs-cl.md) | - |
| [AlsidForADLog_CL](tables/alsidforadlog-cl.md) 📖 | Connector | [1](tables/alsidforadlog-cl.md) | [1](tables/alsidforadlog-cl.md) | - |
| [AMAHealth](tables/amahealth.md) 📖 | Docs | - | - | - |
| [AmlComputeClusterEvent](tables/amlcomputeclusterevent.md) 📖 | Docs | - | - | - |
| [AmlComputeClusterNodeEvent](tables/amlcomputeclusternodeevent.md) 📖 | Docs | - | - | - |
| [AmlComputeCpuGpuUtilization](tables/amlcomputecpugpuutilization.md) 📖 | Docs | - | - | - |
| [AmlComputeInstanceEvent](tables/amlcomputeinstanceevent.md) 📖 | Docs | - | - | - |
| [AmlComputeJobEvent](tables/amlcomputejobevent.md) 📖 | Docs | - | - | - |
| [AmlDataLabelEvent](tables/amldatalabelevent.md) 📖 | Docs | - | - | - |
| [AmlDataSetEvent](tables/amldatasetevent.md) 📖 | Docs | - | - | - |
| [AmlDataStoreEvent](tables/amldatastoreevent.md) 📖 | Docs | - | - | - |
| [AmlDeploymentEvent](tables/amldeploymentevent.md) 📖 | Docs | - | - | - |
| [AmlEnvironmentEvent](tables/amlenvironmentevent.md) 📖 | Docs | - | - | - |
| [AmlInferencingEvent](tables/amlinferencingevent.md) 📖 | Docs | - | - | - |
| [AMLManagedNetworkEvent](tables/amlmanagednetworkevent.md) 📖 | Docs | - | - | - |
| [AmlModelsEvent](tables/amlmodelsevent.md) 📖 | Docs | - | - | - |
| [AmlOnlineEndpointConsoleLog](tables/amlonlineendpointconsolelog.md) 📖 | Docs | - | - | - |
| [AmlOnlineEndpointEventLog](tables/amlonlineendpointeventlog.md) 📖 | Docs | - | - | - |
| [AmlOnlineEndpointTrafficLog](tables/amlonlineendpointtrafficlog.md) 📖 | Docs | - | - | - |
| [AmlPipelineEvent](tables/amlpipelineevent.md) 📖 | Docs | - | - | - |
| [AmlRegistryReadEventsLog](tables/amlregistryreadeventslog.md) 📖 | Docs | - | - | - |
| [AmlRegistryWriteEventsLog](tables/amlregistrywriteeventslog.md) 📖 | Docs | - | - | - |
| [AmlRunEvent](tables/amlrunevent.md) 📖 | Docs | - | - | - |
| [AmlRunStatusChangedEvent](tables/amlrunstatuschangedevent.md) 📖 | Docs | - | - | - |
| [AMSKeyDeliveryRequests](tables/amskeydeliveryrequests.md) 📖 | Docs | - | - | - |
| [AMSLiveEventOperations](tables/amsliveeventoperations.md) 📖 | Docs | - | - | - |
| [AMSMediaAccountHealth](tables/amsmediaaccounthealth.md) 📖 | Docs | - | - | - |
| [AMSStreamingEndpointRequests](tables/amsstreamingendpointrequests.md) 📖 | Docs | - | - | - |
| [AMWMetricsUsageDetails](tables/amwmetricsusagedetails.md) 📖 | Docs | - | - | - |
| [ANFTopClientReadIOPS](tables/anftopclientreadiops.md) 📖 | Docs | - | - | - |
| [ANFTopClientWriteIOPS](tables/anftopclientwriteiops.md) 📖 | Docs | - | - | - |
| [ANFTopFileReadIOPS](tables/anftopfilereadiops.md) 📖 | Docs | - | - | - |
| [ANFTopFileWriteIOPS](tables/anftopfilewriteiops.md) 📖 | Docs | - | - | - |
| [Anomalies](tables/anomalies.md) 📖 | Content | [9](tables/anomalies.md) | - | Analytics, Hunting, Workbooks (2), custom_detection |
| [Anvilogic_Alerts_CL](tables/anvilogic-alerts-cl.md) 📖 | Connector | [1](tables/anvilogic-alerts-cl.md) | [1](tables/anvilogic-alerts-cl.md) | Analytics |
| [AOIDatabaseQuery](tables/aoidatabasequery.md) 📖 | Docs | - | - | - |
| [AOIDigestion](tables/aoidigestion.md) 📖 | Docs | - | - | - |
| [AOIStorage](tables/aoistorage.md) 📖 | Docs | - | - | - |
| [ApacheHTTPServer_CL](tables/apachehttpserver-cl.md) 📖 | Connector | [2](tables/apachehttpserver-cl.md) | [2](tables/apachehttpserver-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [apifirewall_log_1_CL](tables/apifirewall-log-1-cl.md) 📖 🔶 | Connector | [1](tables/apifirewall-log-1-cl.md) | [1](tables/apifirewall-log-1-cl.md) | Analytics, Workbooks |
| [ApigeeX_CL](tables/apigeex-cl.md) 📖 🔶 | Connector | [1](tables/apigeex-cl.md) | [1](tables/apigeex-cl.md) | - |
| [ApigeeXV2_CL](tables/apigeexv2-cl.md) 📖 | Schema | - | - | - |
| [ApiManagementGatewayLlmLog](tables/apimanagementgatewayllmlog.md) 📖 | Docs | - | - | - |
| [ApiManagementGatewayLogs](tables/apimanagementgatewaylogs.md) 📖 | Content | [1](tables/apimanagementgatewaylogs.md) | - | Analytics |
| [ApiManagementGatewayMCPLog](tables/apimanagementgatewaymcplog.md) 📖 | Docs | - | - | - |
| [ApiManagementWebSocketConnectionLogs](tables/apimanagementwebsocketconnectionlogs.md) 📖 | Docs | - | - | - |
| [APIMDevPortalAuditDiagnosticLog](tables/apimdevportalauditdiagnosticlog.md) 📖 | Docs | - | - | - |
| [AppAvailabilityResults](tables/appavailabilityresults.md) 📖 | Docs | - | - | - |
| [AppBrowserTimings](tables/appbrowsertimings.md) 📖 | Docs | - | - | - |
| [AppCenterError](tables/appcentererror.md) 📖 | Docs | - | - | - |
| [AppDependencies](tables/appdependencies.md) 📖 | Docs | - | - | - |
| [AppEnvSessionConsoleLogs](tables/appenvsessionconsolelogs.md) 📖 | Docs | - | - | - |
| [AppEnvSessionLifecycleLogs](tables/appenvsessionlifecyclelogs.md) 📖 | Docs | - | - | - |
| [AppEnvSessionPoolEventLogs](tables/appenvsessionpooleventlogs.md) 📖 | Docs | - | - | - |
| [AppEnvSpringAppConsoleLogs](tables/appenvspringappconsolelogs.md) 📖 | Docs | - | - | - |
| [AppEvents](tables/appevents.md) 📖 | Docs | - | - | - |
| [AppExceptions](tables/appexceptions.md) 📖 | Docs | - | - | - |
| [AppGenAIContent](tables/appgenaicontent.md) 📖 | Docs | - | - | - |
| [ApplicationInsights](tables/applicationinsights.md) 📖 | Docs | - | - | - |
| [AppMetrics](tables/appmetrics.md) 📖 | Docs | - | - | - |
| [AppPageViews](tables/apppageviews.md) 📖 | Docs | - | - | - |
| [AppPerformanceCounters](tables/appperformancecounters.md) 📖 | Docs | - | - | - |
| [AppPlatformBuildLogs](tables/appplatformbuildlogs.md) 📖 | Docs | - | - | - |
| [AppPlatformContainerEventLogs](tables/appplatformcontainereventlogs.md) 📖 | Docs | - | - | - |
| [AppPlatformIngressLogs](tables/appplatformingresslogs.md) 📖 | Docs | - | - | - |
| [AppPlatformLogsforSpring](tables/appplatformlogsforspring.md) 📖 | Docs | - | - | - |
| [AppPlatformSystemLogs](tables/appplatformsystemlogs.md) 📖 | Docs | - | - | - |
| [AppRequests](tables/apprequests.md) 📖 | Content | [1](tables/apprequests.md) | - | Workbooks |
| [AppServiceAntivirusScanAuditLogs](tables/appserviceantivirusscanauditlogs.md) 📖 | Content | [1](tables/appserviceantivirusscanauditlogs.md) | - | Analytics |
| [AppServiceAppLogs](tables/appserviceapplogs.md) 📖 | Content | - | - | Workbooks |
| [AppServiceAuditLogs](tables/appserviceauditlogs.md) 📖 | Content | - | - | Workbooks |
| [AppServiceAuthenticationLogs](tables/appserviceauthenticationlogs.md) 📖 | Docs | - | - | - |
| [AppServiceConsoleLogs](tables/appserviceconsolelogs.md) 📖 | Content | - | - | Workbooks |
| [AppServiceEnvironmentPlatformLogs](tables/appserviceenvironmentplatformlogs.md) 📖 | Docs | - | - | - |
| [AppServiceFileAuditLogs](tables/appservicefileauditlogs.md) 📖 | Docs | - | - | - |
| [AppServiceHTTPLogs](tables/appservicehttplogs.md) 📖 | Content | [2](tables/appservicehttplogs.md) | - | Analytics, Workbooks, custom_detection |
| [AppServiceIPSecAuditLogs](tables/appserviceipsecauditlogs.md) 📖 | Content | - | - | Workbooks |
| [AppServicePlatformLogs](tables/appserviceplatformlogs.md) 📖 | Content | - | - | Workbooks |
| [AppServiceServerlessSecurityPluginData](tables/appserviceserverlesssecurityplugindata.md) 📖 | Docs | - | - | - |
| [AppSystemEvents](tables/appsystemevents.md) 📖 | Docs | - | - | - |
| [AppTraces](tables/apptraces.md) 📖 | Docs | - | - | - |
| [ArcK8sAudit](tables/arck8saudit.md) 📖 | Docs | - | - | - |
| [ArcK8sAuditAdmin](tables/arck8sauditadmin.md) 📖 | Docs | - | - | - |
| [ArcK8sControlPlane](tables/arck8scontrolplane.md) 📖 | Docs | - | - | - |
| [ARGOS_CL](tables/argos-cl.md) 📖 🔶 | Connector | [1](tables/argos-cl.md) | [1](tables/argos-cl.md) | Analytics, Workbooks |
| [argsentdc_CL](tables/argsentdc-cl.md) 📖 | Connector | [1](tables/argsentdc-cl.md) | [1](tables/argsentdc-cl.md) | Analytics, Workbooks |
| [Armis_Activities_CL](tables/armis-activities-cl.md) 📖 | Connector | [1](tables/armis-activities-cl.md) | [2](tables/armis-activities-cl.md) | - |
| [Armis_Alerts_CL](tables/armis-alerts-cl.md) 📖 | Connector | [1](tables/armis-alerts-cl.md) | [2](tables/armis-alerts-cl.md) | - |
| [Armis_Devices_CL](tables/armis-devices-cl.md) 📖 | Connector | [1](tables/armis-devices-cl.md) | [1](tables/armis-devices-cl.md) | - |
| [ArmisAuditLog_CL](tables/armisauditlog-cl.md) 📖 | Connector | [1](tables/armisauditlog-cl.md) | [1](tables/armisauditlog-cl.md) | - |
| [Armorblox_CL](tables/armorblox-cl.md) 📖 🔶 | Connector | [1](tables/armorblox-cl.md) | [1](tables/armorblox-cl.md) | Analytics, Workbooks |
| [ASCAuditLogs](tables/ascauditlogs.md) 📖 | Docs | - | - | - |
| [ASCDeviceEvents](tables/ascdeviceevents.md) 📖 | Docs | - | - | - |
| [ASimAgentEventLogs](tables/asimagenteventlogs.md) 📖 | Connector | [2](tables/asimagenteventlogs.md) | [2](tables/asimagenteventlogs.md) | - |
| [ASimAlertEventLogs](tables/asimalerteventlogs.md) 📖 | Connector | [1](tables/asimalerteventlogs.md) | [1](tables/asimalerteventlogs.md) | Analytics |
| [ASimAssetEntityLogs](tables/asimassetentitylogs.md) 📖 | Connector | [1](tables/asimassetentitylogs.md) | [1](tables/asimassetentitylogs.md) | - |
| [ASimAuditEventLogs](tables/asimauditeventlogs.md) 📖 | Connector | [6](tables/asimauditeventlogs.md) | [4](tables/asimauditeventlogs.md) | Analytics, custom_detection |
| [ASimAuthenticationEventLogs](tables/asimauthenticationeventlogs.md) 📖 | Connector | [4](tables/asimauthenticationeventlogs.md) | [3](tables/asimauthenticationeventlogs.md) | Workbooks |
| [ASimAuthenticationEventLogs_CL](tables/asimauthenticationeventlogs-cl.md) 📖 | Connector | [1](tables/asimauthenticationeventlogs-cl.md) | [1](tables/asimauthenticationeventlogs-cl.md) | - |
| [ASimDhcpEventLogs](tables/asimdhcpeventlogs.md) 📖 | Connector | [1](tables/asimdhcpeventlogs.md) | [1](tables/asimdhcpeventlogs.md) | - |
| [ASimDnsActivityLogs](tables/asimdnsactivitylogs.md) 📖 ➕ | Connector | [7](tables/asimdnsactivitylogs.md) | [4](tables/asimdnsactivitylogs.md) | Workbooks (2) |
| [ASimEmailEventLogs](tables/asimemaileventlogs.md) 📖 | Docs | - | - | - |
| [ASimFileEventLogs](tables/asimfileeventlogs.md) 📖 | Connector | [4](tables/asimfileeventlogs.md) | [3](tables/asimfileeventlogs.md) | Workbooks |
| [ASimFileEventLogs_CL](tables/asimfileeventlogs-cl.md) 📖 | Connector | [1](tables/asimfileeventlogs-cl.md) | [1](tables/asimfileeventlogs-cl.md) | - |
| [ASimNetworkSessionLogs](tables/asimnetworksessionlogs.md) 📖 | Connector | [9](tables/asimnetworksessionlogs.md) | [6](tables/asimnetworksessionlogs.md) | Hunting, Workbooks (2) |
| [ASimProcessEventLogs](tables/asimprocesseventlogs.md) 📖 | Connector | [4](tables/asimprocesseventlogs.md) | [3](tables/asimprocesseventlogs.md) | Workbooks |
| [ASimProcessEventLogs_CL](tables/asimprocesseventlogs-cl.md) 📖 | Connector | [1](tables/asimprocesseventlogs-cl.md) | [1](tables/asimprocesseventlogs-cl.md) | - |
| [ASimRegistryEventLogs](tables/asimregistryeventlogs.md) 📖 | Connector | [3](tables/asimregistryeventlogs.md) | [3](tables/asimregistryeventlogs.md) | - |
| [ASimRegistryEventLogs_CL](tables/asimregistryeventlogs-cl.md) 📖 | Connector | [1](tables/asimregistryeventlogs-cl.md) | [1](tables/asimregistryeventlogs-cl.md) | - |
| [ASimUserManagementActivityLogs](tables/asimusermanagementactivitylogs.md) 📖 | Connector | [2](tables/asimusermanagementactivitylogs.md) | [2](tables/asimusermanagementactivitylogs.md) | - |
| [ASimUserManagementLogs_CL](tables/asimusermanagementlogs-cl.md) 📖 | Connector | [1](tables/asimusermanagementlogs-cl.md) | [1](tables/asimusermanagementlogs-cl.md) | - |
| [ASimWebSessionLogs](tables/asimwebsessionlogs.md) 📖 | Connector | [6](tables/asimwebsessionlogs.md) | [3](tables/asimwebsessionlogs.md) | Workbooks (2) |
| [ASRJobs](tables/asrjobs.md) 📖 | Docs | - | - | - |
| [ASRReplicatedItems](tables/asrreplicateditems.md) 📖 | Docs | - | - | - |
| [ASRv2HealthEvents](tables/asrv2healthevents.md) 📖 | Docs | - | - | - |
| [ASRv2JobEvents](tables/asrv2jobevents.md) 📖 | Docs | - | - | - |
| [ASRv2ProtectedItems](tables/asrv2protecteditems.md) 📖 | Docs | - | - | - |
| [ASRv2ReplicationExtensions](tables/asrv2replicationextensions.md) 📖 | Docs | - | - | - |
| [ASRv2ReplicationPolicies](tables/asrv2replicationpolicies.md) 📖 | Docs | - | - | - |
| [ASRv2ReplicationVaults](tables/asrv2replicationvaults.md) 📖 | Docs | - | - | - |
| [ATCExpressRouteCircuitIpfix](tables/atcexpressroutecircuitipfix.md) 📖 | Docs | - | - | - |
| [ATCMicrosoftPeeringMetadata](tables/atcmicrosoftpeeringmetadata.md) 📖 | Docs | - | - | - |
| [ATCPrivatePeeringMetadata](tables/atcprivatepeeringmetadata.md) 📖 | Docs | - | - | - |
| [atlassian_beacon_alerts_CL](tables/atlassian-beacon-alerts-cl.md) 📖 🔶 | Connector | [1](tables/atlassian-beacon-alerts-cl.md) | [1](tables/atlassian-beacon-alerts-cl.md) | Analytics, Playbooks |
| [AtlassianAuditEvents](tables/atlassianauditevents.md) | Docs | - | - | - |
| [AtlassianAuditEvents_CL](tables/atlassianauditevents-cl.md) 📖 | Connector | [1](tables/atlassianauditevents-cl.md) | [1](tables/atlassianauditevents-cl.md) | - |
| [AtlassianConfluenceNativePoller_CL](tables/atlassianconfluencenativepoller-cl.md) | Connector | [1](tables/atlassianconfluencenativepoller-cl.md) | [1](tables/atlassianconfluencenativepoller-cl.md) | - |
| [Audit_CL](tables/audit-cl.md) 📖 | Connector | [1](tables/audit-cl.md) | [1](tables/audit-cl.md) | Analytics, Workbooks |
| [AuditLogs](tables/auditlogs.md) 📖 | Connector | [23](tables/auditlogs.md) | [1](tables/auditlogs.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Audits_Data_CL](tables/audits-data-cl.md) 📖 🔶 | Connector | [1](tables/audits-data-cl.md) | [1](tables/audits-data-cl.md) | Workbooks |
| [Auth0AM_CL](tables/auth0am-cl.md) 📖 🔶 | Connector | [1](tables/auth0am-cl.md) | [1](tables/auth0am-cl.md) | - |
| [Auth0Logs_CL](tables/auth0logs-cl.md) 📖 | Connector | [1](tables/auth0logs-cl.md) | [1](tables/auth0logs-cl.md) | Workbooks |
| [Authomize_v2_CL](tables/authomize-v2-cl.md) 📖 🔶 | Connector | [1](tables/authomize-v2-cl.md) | [1](tables/authomize-v2-cl.md) | Analytics, Hunting, Workbooks |
| [AutoConnectASC_CL](tables/autoconnectasc-cl.md) | Content | [1](tables/autoconnectasc-cl.md) | - | Playbooks |
| [AutoscaleEvaluationsLog](tables/autoscaleevaluationslog.md) 📖 | Docs | - | - | - |
| [AutoscaleScaleActionsLog](tables/autoscalescaleactionslog.md) 📖 | Docs | - | - | - |
| [AVNMConnectivityConfigurationChange](tables/avnmconnectivityconfigurationchange.md) 📖 | Docs | - | - | - |
| [AVNMIPAMPoolAllocationChange](tables/avnmipampoolallocationchange.md) 📖 | Docs | - | - | - |
| [AVNMNetworkGroupMembershipChange](tables/avnmnetworkgroupmembershipchange.md) 📖 | Docs | - | - | - |
| [AVNMRuleCollectionChange](tables/avnmrulecollectionchange.md) 📖 | Docs | - | - | - |
| [AVSEsxiFirewallSyslog](tables/avsesxifirewallsyslog.md) 📖 | Docs | - | - | - |
| [AVSEsxiSyslog](tables/avsesxisyslog.md) 📖 | Docs | - | - | - |
| [AVSNsxEdgeSyslog](tables/avsnsxedgesyslog.md) 📖 | Docs | - | - | - |
| [AVSNsxManagerSyslog](tables/avsnsxmanagersyslog.md) 📖 | Docs | - | - | - |
| [AVSSyslog](tables/avssyslog.md) 📖 | Docs | - | - | - |
| [AVSVcSyslog](tables/avsvcsyslog.md) 📖 | Docs | - | - | - |
| [Awareness_Performance_Details_CL](tables/awareness-performance-details-cl.md) 📖 | Connector | [1](tables/awareness-performance-details-cl.md) | [1](tables/awareness-performance-details-cl.md) | Workbooks |
| [Awareness_SafeScore_Details_CL](tables/awareness-safescore-details-cl.md) 📖 | Connector | [1](tables/awareness-safescore-details-cl.md) | [1](tables/awareness-safescore-details-cl.md) | Workbooks |
| [Awareness_User_Data_CL](tables/awareness-user-data-cl.md) 📖 | Connector | [1](tables/awareness-user-data-cl.md) | [1](tables/awareness-user-data-cl.md) | Workbooks |
| [Awareness_Watchlist_Details_CL](tables/awareness-watchlist-details-cl.md) 📖 | Connector | [1](tables/awareness-watchlist-details-cl.md) | [1](tables/awareness-watchlist-details-cl.md) | Workbooks |
| [AWSALBAccessLogs](tables/awsalbaccesslogs.md) 📖 | Connector | [1](tables/awsalbaccesslogs.md) | [1](tables/awsalbaccesslogs.md) | - |
| [AWSALBAccessLogs_CL](tables/awsalbaccesslogs-cl.md) 📖 | Schema | - | - | - |
| [AwsBucketAPILogs_CL](tables/awsbucketapilogs-cl.md) | Content | [1](tables/awsbucketapilogs-cl.md) | - | Hunting |
| [AWSCloudFront_AccessLog_CL](tables/awscloudfront-accesslog-cl.md) | Connector | [1](tables/awscloudfront-accesslog-cl.md) | [1](tables/awscloudfront-accesslog-cl.md) | - |
| [AWSCloudTrail](tables/awscloudtrail.md) 📖 | Connector | [16](tables/awscloudtrail.md) | [2](tables/awscloudtrail.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [AWSCloudWatch](tables/awscloudwatch.md) 📖 | Connector | [1](tables/awscloudwatch.md) | [1](tables/awscloudwatch.md) | Workbooks |
| [AWSConfig_CL](tables/awsconfig-cl.md) 📖 | Schema | - | - | - |
| [AWSEKSLogs](tables/awsekslogs.md) 📖 | Docs | - | - | - |
| [AWSEKSLogs_CL](tables/awsekslogs-cl.md) 📖 | Connector | [1](tables/awsekslogs-cl.md) | [1](tables/awsekslogs-cl.md) | - |
| [AWSELBFlowLogs](tables/awselbflowlogs.md) 📖 | Docs | - | - | - |
| [AWSELBFlowLogs_CL](tables/awselbflowlogs-cl.md) 📖 | Schema | - | - | - |
| [AWSGLBFlowLogsStream](tables/awsglbflowlogsstream.md) | Connector | [1](tables/awsglbflowlogsstream.md) | [1](tables/awsglbflowlogsstream.md) | - |
| [AWSGuardDuty](tables/awsguardduty.md) 📖 | Connector | [3](tables/awsguardduty.md) | [1](tables/awsguardduty.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [AWSNetworkFirewall_AlertLog_CL](tables/awsnetworkfirewall-alertlog-cl.md) 📖 | Schema | - | - | - |
| [AWSNetworkFirewall_FlowLog_CL](tables/awsnetworkfirewall-flowlog-cl.md) 📖 | Schema | - | - | - |
| [AWSNetworkFirewall_TlsLog_CL](tables/awsnetworkfirewall-tlslog-cl.md) 📖 | Schema | - | - | - |
| [AWSNetworkFirewallAlert](tables/awsnetworkfirewallalert.md) 📖 | Connector | [1](tables/awsnetworkfirewallalert.md) | [1](tables/awsnetworkfirewallalert.md) | - |
| [AWSNetworkFirewallFlow](tables/awsnetworkfirewallflow.md) 📖 | Connector | [1](tables/awsnetworkfirewallflow.md) | [1](tables/awsnetworkfirewallflow.md) | - |
| [AWSNetworkFirewallTls](tables/awsnetworkfirewalltls.md) 📖 | Connector | [1](tables/awsnetworkfirewalltls.md) | [1](tables/awsnetworkfirewalltls.md) | - |
| [AWSNLBAccessLogs](tables/awsnlbaccesslogs.md) 📖 | Connector | [1](tables/awsnlbaccesslogs.md) | [1](tables/awsnlbaccesslogs.md) | - |
| [AWSNLBAccessLogs_CL](tables/awsnlbaccesslogs-cl.md) 📖 | Schema | - | - | - |
| [AWSNLBFlowLogsStream](tables/awsnlbflowlogsstream.md) | Connector | [1](tables/awsnlbflowlogsstream.md) | [1](tables/awsnlbflowlogsstream.md) | - |
| [AWSRoute53Resolver](tables/awsroute53resolver.md) 📖 | Connector | [1](tables/awsroute53resolver.md) | [1](tables/awsroute53resolver.md) | - |
| [AWSS3ServerAccess](tables/awss3serveraccess.md) 📖 | Connector | [1](tables/awss3serveraccess.md) | [1](tables/awss3serveraccess.md) | - |
| [AWSSecurityHubFindings](tables/awssecurityhubfindings.md) 📖 | Connector | [1](tables/awssecurityhubfindings.md) | [1](tables/awssecurityhubfindings.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [AWSVPCFlow](tables/awsvpcflow.md) 📖 | Connector | [6](tables/awsvpcflow.md) | [2](tables/awsvpcflow.md) | Workbooks (2) |
| [AWSWAF](tables/awswaf.md) 📖 | Connector | [1](tables/awswaf.md) | [1](tables/awswaf.md) | - |
| [AZFWApplicationRule](tables/azfwapplicationrule.md) 📖 | Connector | [3](tables/azfwapplicationrule.md) | [1](tables/azfwapplicationrule.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [AZFWApplicationRuleAggregation](tables/azfwapplicationruleaggregation.md) 📖 | Docs | - | - | - |
| [AZFWDnsFlowTrace](tables/azfwdnsflowtrace.md) 📖 | Docs | - | - | - |
| [AZFWDnsQuery](tables/azfwdnsquery.md) 📖 | Connector | [2](tables/azfwdnsquery.md) | [1](tables/azfwdnsquery.md) | Analytics, Workbooks (2) |
| [AZFWFatFlow](tables/azfwfatflow.md) 📖 | Connector | [1](tables/azfwfatflow.md) | [1](tables/azfwfatflow.md) | - |
| [AZFWFlowTrace](tables/azfwflowtrace.md) 📖 | Connector | [1](tables/azfwflowtrace.md) | [1](tables/azfwflowtrace.md) | Analytics, custom_detection |
| [AZFWIdpsSignature](tables/azfwidpssignature.md) 📖 | Connector | [1](tables/azfwidpssignature.md) | [1](tables/azfwidpssignature.md) | Analytics, Workbooks (2), custom_detection |
| [AZFWInternalFqdnResolutionFailure](tables/azfwinternalfqdnresolutionfailure.md) 📖 | Connector | [1](tables/azfwinternalfqdnresolutionfailure.md) | [1](tables/azfwinternalfqdnresolutionfailure.md) | - |
| [AZFWNatRule](tables/azfwnatrule.md) 📖 | Connector | [1](tables/azfwnatrule.md) | [1](tables/azfwnatrule.md) | Workbooks (2) |
| [AZFWNatRuleAggregation](tables/azfwnatruleaggregation.md) 📖 | Docs | - | - | - |
| [AZFWNetworkRule](tables/azfwnetworkrule.md) 📖 | Connector | [3](tables/azfwnetworkrule.md) | [1](tables/azfwnetworkrule.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [AZFWNetworkRuleAggregation](tables/azfwnetworkruleaggregation.md) 📖 | Docs | - | - | - |
| [AZFWThreatIntel](tables/azfwthreatintel.md) 📖 | Connector | [1](tables/azfwthreatintel.md) | [1](tables/azfwthreatintel.md) | Analytics, Workbooks (2), custom_detection |
| [AZKVAuditLogs](tables/azkvauditlogs.md) 📖 | Docs | - | - | - |
| [AZKVPolicyEvaluationDetailsLogs](tables/azkvpolicyevaluationdetailslogs.md) 📖 | Docs | - | - | - |
| [AZMSApplicationMetricLogs](tables/azmsapplicationmetriclogs.md) 📖 | Docs | - | - | - |
| [AZMSArchiveLogs](tables/azmsarchivelogs.md) 📖 | Docs | - | - | - |
| [AZMSAutoscaleLogs](tables/azmsautoscalelogs.md) 📖 | Docs | - | - | - |
| [AZMSCustomerManagedKeyUserLogs](tables/azmscustomermanagedkeyuserlogs.md) 📖 | Docs | - | - | - |
| [AZMSDiagnosticErrorLogs](tables/azmsdiagnosticerrorlogs.md) 📖 | Docs | - | - | - |
| [AZMSHybridConnectionsEvents](tables/azmshybridconnectionsevents.md) 📖 | Docs | - | - | - |
| [AZMSKafkaCoordinatorLogs](tables/azmskafkacoordinatorlogs.md) 📖 | Docs | - | - | - |
| [AZMSKafkaUserErrorLogs](tables/azmskafkausererrorlogs.md) 📖 | Docs | - | - | - |
| [AZMSOperationalLogs](tables/azmsoperationallogs.md) 📖 | Docs | - | - | - |
| [AZMSRunTimeAuditLogs](tables/azmsruntimeauditlogs.md) 📖 | Docs | - | - | - |
| [AZMSVnetConnectionEvents](tables/azmsvnetconnectionevents.md) 📖 | Docs | - | - | - |
| [AzureActivity](tables/azureactivity.md) 📖 | Connector | [21](tables/azureactivity.md) | [1](tables/azureactivity.md) | Analytics, Hunting, Playbooks, Workbooks (2), custom_detection |
| [AzureAssessmentRecommendation](tables/azureassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [AzureAttestationDiagnostics](tables/azureattestationdiagnostics.md) 📖 | Docs | - | - | - |
| [AzureBackupOperations](tables/azurebackupoperations.md) 📖 | Docs | - | - | - |
| [AzureDevOpsAuditing](tables/azuredevopsauditing.md) 📖 | Content | [2](tables/azuredevopsauditing.md) | - | Analytics, Hunting, Workbooks, custom_detection |
| [AzureDevOpsAuditing_CL](tables/azuredevopsauditing-cl.md) | Content | [1](tables/azuredevopsauditing-cl.md) | - | Workbooks (2) |
| [AzureDiagnostics](tables/azurediagnostics.md) 📖 🔶 | Connector | [38](tables/azurediagnostics.md) | [14](tables/azurediagnostics.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [AzureLoadTestingOperation](tables/azureloadtestingoperation.md) 📖 | Docs | - | - | - |
| [AzureMetrics](tables/azuremetrics.md) 📖 | Connector | [2](tables/azuremetrics.md) | [1](tables/azuremetrics.md) | Workbooks (2) |
| [AzureMetricsV2](tables/azuremetricsv2.md) 📖 | Docs | - | - | - |
| [AzureMonitorPipelineLogErrors](tables/azuremonitorpipelinelogerrors.md) 📖 | Docs | - | - | - |
| [AzureNetworkAnalytics_CL](tables/azurenetworkanalytics-cl.md) 📖 ➕ 🔶 | Content | [5](tables/azurenetworkanalytics-cl.md) | - | Analytics, Hunting, Workbooks, custom_detection |
| [AzureSQLAutomaticTuning](tables/azuresqlautomatictuning.md) 📖 | Docs | - | - | - |
| [AzureSQLBlocks](tables/azuresqlblocks.md) 📖 | Docs | - | - | - |
| [AzureSQLDatabaseWaitStatistics](tables/azuresqldatabasewaitstatistics.md) 📖 | Docs | - | - | - |
| [AzureSQLDeadlocks](tables/azuresqldeadlocks.md) 📖 | Docs | - | - | - |
| [AzureSQLErrors](tables/azuresqlerrors.md) 📖 | Docs | - | - | - |
| [AzureSQLQueryStoreRuntimeStatistics](tables/azuresqlquerystoreruntimestatistics.md) 📖 | Docs | - | - | - |
| [AzureSQLQueryStoreWaitStatistics](tables/azuresqlquerystorewaitstatistics.md) 📖 | Docs | - | - | - |
| [AzureSQLResourceUsageStats](tables/azuresqlresourceusagestats.md) 📖 | Docs | - | - | - |
| [AzureSQLTimeouts](tables/azuresqltimeouts.md) 📖 | Docs | - | - | - |

## B

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [Barracuda_CL](tables/barracuda-cl.md) 🔶 | Connector | [1](tables/barracuda-cl.md) | [1](tables/barracuda-cl.md) | - |
| [barracuda_CL](tables/barracuda-cl.md) 📖 🔶 | Connector | [1](tables/barracuda-cl.md) | [1](tables/barracuda-cl.md) | - |
| [BehaviorAnalytics](tables/behavioranalytics.md) 📖 | Content | [16](tables/behavioranalytics.md) | - | Analytics, Hunting, Workbooks (2) |
| [BehaviorEntities](tables/behaviorentities.md) 📖 | Docs | - | - | - |
| [BehaviorInfo](tables/behaviorinfo.md) 📖 | Content | [1](tables/behaviorinfo.md) | - | custom_detection |
| [beSECURE_Audit_CL](tables/besecure-audit-cl.md) 📖 🔶 | Connector | [1](tables/besecure-audit-cl.md) | [1](tables/besecure-audit-cl.md) | - |
| [beSECURE_ScanEvent_CL](tables/besecure-scanevent-cl.md) 📖 🔶 | Connector | [1](tables/besecure-scanevent-cl.md) | [1](tables/besecure-scanevent-cl.md) | - |
| [beSECURE_ScanResults_CL](tables/besecure-scanresults-cl.md) 📖 🔶 | Connector | [1](tables/besecure-scanresults-cl.md) | [1](tables/besecure-scanresults-cl.md) | - |
| [BetterMTDAppLog_CL](tables/bettermtdapplog-cl.md) 📖 🔶 | Connector | [1](tables/bettermtdapplog-cl.md) | [1](tables/bettermtdapplog-cl.md) | Workbooks |
| [BetterMTDDeviceLog_CL](tables/bettermtddevicelog-cl.md) 📖 | Connector | [1](tables/bettermtddevicelog-cl.md) | [1](tables/bettermtddevicelog-cl.md) | Workbooks |
| [BetterMTDIncidentLog_CL](tables/bettermtdincidentlog-cl.md) 📖 | Connector | [1](tables/bettermtdincidentlog-cl.md) | [1](tables/bettermtdincidentlog-cl.md) | Workbooks |
| [BetterMTDNetflowLog_CL](tables/bettermtdnetflowlog-cl.md) 📖 🔶 | Connector | [1](tables/bettermtdnetflowlog-cl.md) | [1](tables/bettermtdnetflowlog-cl.md) | Workbooks |
| [BeyondTrustPM_ActivityAudits_CL](tables/beyondtrustpm-activityaudits-cl.md) 📖 | Connector | [1](tables/beyondtrustpm-activityaudits-cl.md) | [1](tables/beyondtrustpm-activityaudits-cl.md) | Workbooks |
| [BeyondTrustPM_ClientEvents_CL](tables/beyondtrustpm-clientevents-cl.md) 📖 | Connector | [1](tables/beyondtrustpm-clientevents-cl.md) | [1](tables/beyondtrustpm-clientevents-cl.md) | Workbooks |
| [BHEAttackPathsData_CL](tables/bheattackpathsdata-cl.md) 📖 | Connector | [1](tables/bheattackpathsdata-cl.md) | [1](tables/bheattackpathsdata-cl.md) | Analytics, Workbooks |
| [BHEAttackPathsTimelineData_CL](tables/bheattackpathstimelinedata-cl.md) 📖 | Connector | [1](tables/bheattackpathstimelinedata-cl.md) | [1](tables/bheattackpathstimelinedata-cl.md) | Workbooks |
| [BHEAuditLogsData_CL](tables/bheauditlogsdata-cl.md) 📖 | Connector | [1](tables/bheauditlogsdata-cl.md) | [1](tables/bheauditlogsdata-cl.md) | Workbooks |
| [BHEFindingTrendsData_CL](tables/bhefindingtrendsdata-cl.md) 📖 | Connector | [1](tables/bhefindingtrendsdata-cl.md) | [1](tables/bhefindingtrendsdata-cl.md) | Workbooks |
| [BHEPostureHistoryData_CL](tables/bheposturehistorydata-cl.md) 📖 | Connector | [1](tables/bheposturehistorydata-cl.md) | [1](tables/bheposturehistorydata-cl.md) | Workbooks |
| [BHEPostureStatsData_CL](tables/bheposturestatsdata-cl.md) 📖 | Schema | - | - | - |
| [BHETierZeroAssetsData_CL](tables/bhetierzeroassetsdata-cl.md) 📖 | Connector | [1](tables/bhetierzeroassetsdata-cl.md) | [1](tables/bhetierzeroassetsdata-cl.md) | Workbooks |
| [BigIDDSPMCaseClassifiers_CL](tables/bigiddspmcaseclassifiers-cl.md) 📖 | Connector | [1](tables/bigiddspmcaseclassifiers-cl.md) | [1](tables/bigiddspmcaseclassifiers-cl.md) | Workbooks |
| [BigIDDSPMCases_CL](tables/bigiddspmcases-cl.md) 📖 | Connector | [1](tables/bigiddspmcases-cl.md) | [1](tables/bigiddspmcases-cl.md) | Workbooks |
| [BigIDDSPMCatalog_CL](tables/bigiddspmcatalog-cl.md) | Docs | - | - | - |
| [BigIDDSPMEvidence_CL](tables/bigiddspmevidence-cl.md) 📖 | Connector | [1](tables/bigiddspmevidence-cl.md) | [1](tables/bigiddspmevidence-cl.md) | Workbooks |
| [BitglassLogs_CL](tables/bitglasslogs-cl.md) 📖 🔶 | Connector | [1](tables/bitglasslogs-cl.md) | [1](tables/bitglasslogs-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [BitSightAlerts_CL](tables/bitsightalerts-cl.md) 📖 | Connector | [1](tables/bitsightalerts-cl.md) | [1](tables/bitsightalerts-cl.md) | Analytics |
| [BitsightAlerts_data_CL](tables/bitsightalerts-data-cl.md) 📖 | Connector | [1](tables/bitsightalerts-data-cl.md) | [1](tables/bitsightalerts-data-cl.md) | Analytics |
| [BitSightBreaches_CL](tables/bitsightbreaches-cl.md) 📖 | Connector | [1](tables/bitsightbreaches-cl.md) | [1](tables/bitsightbreaches-cl.md) | Analytics |
| [BitsightBreaches_data_CL](tables/bitsightbreaches-data-cl.md) 📖 | Connector | [1](tables/bitsightbreaches-data-cl.md) | [1](tables/bitsightbreaches-data-cl.md) | Analytics |
| [BitsightCompany_details_CL](tables/bitsightcompany-details-cl.md) 📖 | Connector | [1](tables/bitsightcompany-details-cl.md) | [1](tables/bitsightcompany-details-cl.md) | Workbooks |
| [BitsightCompany_rating_details_CL](tables/bitsightcompany-rating-details-cl.md) 📖 | Connector | [1](tables/bitsightcompany-rating-details-cl.md) | [1](tables/bitsightcompany-rating-details-cl.md) | - |
| [BitSightCompanyDetails_CL](tables/bitsightcompanydetails-cl.md) 📖 | Connector | [1](tables/bitsightcompanydetails-cl.md) | [1](tables/bitsightcompanydetails-cl.md) | Analytics, Workbooks |
| [BitSightCompanyRatingDetails_CL](tables/bitsightcompanyratingdetails-cl.md) 📖 | Connector | [1](tables/bitsightcompanyratingdetails-cl.md) | [1](tables/bitsightcompanyratingdetails-cl.md) | - |
| [BitsightDiligence_historical_statistics_CL](tables/bitsightdiligence-historical-statistics-cl.md) 📖 | Connector | [1](tables/bitsightdiligence-historical-statistics-cl.md) | [1](tables/bitsightdiligence-historical-statistics-cl.md) | Workbooks |
| [BitsightDiligence_statistics_CL](tables/bitsightdiligence-statistics-cl.md) 📖 | Connector | [1](tables/bitsightdiligence-statistics-cl.md) | [1](tables/bitsightdiligence-statistics-cl.md) | - |
| [BitSightDiligenceHistoricalStatistics_CL](tables/bitsightdiligencehistoricalstatistics-cl.md) 📖 | Connector | [1](tables/bitsightdiligencehistoricalstatistics-cl.md) | [1](tables/bitsightdiligencehistoricalstatistics-cl.md) | Workbooks |
| [BitSightDiligenceStatistics_CL](tables/bitsightdiligencestatistics-cl.md) 📖 | Connector | [1](tables/bitsightdiligencestatistics-cl.md) | [1](tables/bitsightdiligencestatistics-cl.md) | - |
| [BitSightFindings_CL](tables/bitsightfindings-cl.md) 📖 | Connector | [1](tables/bitsightfindings-cl.md) | [1](tables/bitsightfindings-cl.md) | Analytics, Workbooks |
| [BitsightFindings_data_CL](tables/bitsightfindings-data-cl.md) 📖 | Connector | [1](tables/bitsightfindings-data-cl.md) | [1](tables/bitsightfindings-data-cl.md) | Analytics, Workbooks |
| [BitsightFindings_summary_CL](tables/bitsightfindings-summary-cl.md) 📖 | Connector | [1](tables/bitsightfindings-summary-cl.md) | [1](tables/bitsightfindings-summary-cl.md) | Workbooks |
| [BitSightFindingsSummary_CL](tables/bitsightfindingssummary-cl.md) 📖 | Connector | [1](tables/bitsightfindingssummary-cl.md) | [1](tables/bitsightfindingssummary-cl.md) | Workbooks |
| [BitsightGraph_data_CL](tables/bitsightgraph-data-cl.md) 📖 | Connector | [1](tables/bitsightgraph-data-cl.md) | [1](tables/bitsightgraph-data-cl.md) | Analytics, Workbooks |
| [BitsightIndustrial_statistics_CL](tables/bitsightindustrial-statistics-cl.md) 📖 | Connector | [1](tables/bitsightindustrial-statistics-cl.md) | [1](tables/bitsightindustrial-statistics-cl.md) | - |
| [BitsightIndustrialStatistics_CL](tables/bitsightindustrialstatistics-cl.md) 📖 | Connector | [1](tables/bitsightindustrialstatistics-cl.md) | [1](tables/bitsightindustrialstatistics-cl.md) | - |
| [BitsightObservation_statistics_CL](tables/bitsightobservation-statistics-cl.md) 📖 | Connector | [1](tables/bitsightobservation-statistics-cl.md) | [1](tables/bitsightobservation-statistics-cl.md) | - |
| [BitSightObservationStatistics_CL](tables/bitsightobservationstatistics-cl.md) 📖 | Connector | [1](tables/bitsightobservationstatistics-cl.md) | [1](tables/bitsightobservationstatistics-cl.md) | - |
| [BitsightPortfolio_Companies_CL](tables/bitsightportfolio-companies-cl.md) 📖 | Schema | - | - | - |
| [BitsightVulnerabilitiesFindingsSummary_CL](tables/bitsightvulnerabilitiesfindingssummary-cl.md) 📖 | Connector | [1](tables/bitsightvulnerabilitiesfindingssummary-cl.md) | [1](tables/bitsightvulnerabilitiesfindingssummary-cl.md) | Workbooks |
| [BitwardenEventLogs_CL](tables/bitwardeneventlogs-cl.md) 📖 | Connector | [1](tables/bitwardeneventlogs-cl.md) | [1](tables/bitwardeneventlogs-cl.md) | Workbooks |
| [BitwardenGroups_CL](tables/bitwardengroups-cl.md) 📖 | Connector | [1](tables/bitwardengroups-cl.md) | [1](tables/bitwardengroups-cl.md) | Workbooks |
| [BitwardenMembers_CL](tables/bitwardenmembers-cl.md) 📖 | Connector | [1](tables/bitwardenmembers-cl.md) | [1](tables/bitwardenmembers-cl.md) | Workbooks |
| [blacklens_CL](tables/blacklens-cl.md) 📖 | Connector | [1](tables/blacklens-cl.md) | [1](tables/blacklens-cl.md) | Analytics |
| [BlockchainApplicationLog](tables/blockchainapplicationlog.md) 📖 | Docs | - | - | - |
| [BlockchainProxyLog](tables/blockchainproxylog.md) 📖 | Docs | - | - | - |
| [BloodHoundLogs_CL](tables/bloodhoundlogs-cl.md) 📖 | Schema | - | - | - |
| [BoxEvents_CL](tables/boxevents-cl.md) 📖 🔶 | Connector | [1](tables/boxevents-cl.md) | [1](tables/boxevents-cl.md) | Analytics, Hunting, Workbooks |
| [BoxEventsV2_CL](tables/boxeventsv2-cl.md) 📖 | Connector | [1](tables/boxeventsv2-cl.md) | [2](tables/boxeventsv2-cl.md) | Analytics, Hunting, Workbooks |
| [BSMmacOS_CL](tables/bsmmacos-cl.md) 📖 | Schema | - | - | - |
| [BV_ClaudeCompliance_ComplianceActivities_CL](tables/bv-claudecompliance-complianceactivities-cl.md) 📖 | Connector | [1](tables/bv-claudecompliance-complianceactivities-cl.md) | [1](tables/bv-claudecompliance-complianceactivities-cl.md) | - |

## C

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [CallActivityEvents](tables/callactivityevents.md) 📖 | Docs | - | - | - |
| [CampaignInfo](tables/campaigninfo.md) 📖 | Docs | - | - | - |
| [CanaryTokens_CL](tables/canarytokens-cl.md) | Content | [1](tables/canarytokens-cl.md) | - | Playbooks |
| [CarbonBlack_Alerts_CL](tables/carbonblack-alerts-cl.md) 📖 | Connector | [5](tables/carbonblack-alerts-cl.md) | [1](tables/carbonblack-alerts-cl.md) | Workbooks (2) |
| [CarbonBlack_Watchlist_CL](tables/carbonblack-watchlist-cl.md) 📖 | Connector | [1](tables/carbonblack-watchlist-cl.md) | [1](tables/carbonblack-watchlist-cl.md) | - |
| [CarbonBlackAuditLogs_CL](tables/carbonblackauditlogs-cl.md) 📖 🔶 | Connector | [1](tables/carbonblackauditlogs-cl.md) | [1](tables/carbonblackauditlogs-cl.md) | - |
| [CarbonBlackEvents_CL](tables/carbonblackevents-cl.md) 📖 🔶 | Connector | [1](tables/carbonblackevents-cl.md) | [1](tables/carbonblackevents-cl.md) | Analytics, Workbooks (2), custom_detection |
| [CarbonBlackNotifications_CL](tables/carbonblacknotifications-cl.md) 📖 🔶 | Connector | [1](tables/carbonblacknotifications-cl.md) | [1](tables/carbonblacknotifications-cl.md) | Analytics, custom_detection |
| [CassandraAudit](tables/cassandraaudit.md) 📖 | Docs | - | - | - |
| [CassandraLogs](tables/cassandralogs.md) 📖 | Docs | - | - | - |
| [CatoNetworksEvents_CL](tables/catonetworksevents-cl.md) 📖 | Connector | [1](tables/catonetworksevents-cl.md) | [1](tables/catonetworksevents-cl.md) | - |
| [CayosoftThreatAlerts_CL](tables/cayosoftthreatalerts-cl.md) 📖 | Connector | [1](tables/cayosoftthreatalerts-cl.md) | [1](tables/cayosoftthreatalerts-cl.md) | Analytics, Workbooks |
| [CBS_BreachedCredentials_AzureV2_CL](tables/cbs-breachedcredentials-azurev2-cl.md) 📖 | Connector | [1](tables/cbs-breachedcredentials-azurev2-cl.md) | [1](tables/cbs-breachedcredentials-azurev2-cl.md) | - |
| [CBS_BreachedCredentials_CL](tables/cbs-breachedcredentials-cl.md) 📖 | Schema | - | - | - |
| [CBS_CompromisedCards_AzureV2_CL](tables/cbs-compromisedcards-azurev2-cl.md) 📖 | Connector | [1](tables/cbs-compromisedcards-azurev2-cl.md) | [1](tables/cbs-compromisedcards-azurev2-cl.md) | - |
| [CBS_CompromisedCards_CL](tables/cbs-compromisedcards-cl.md) 📖 | Schema | - | - | - |
| [CBS_DomainInfringement_AzureV2_CL](tables/cbs-domaininfringement-azurev2-cl.md) 📖 | Connector | [1](tables/cbs-domaininfringement-azurev2-cl.md) | [1](tables/cbs-domaininfringement-azurev2-cl.md) | - |
| [CBS_DomainInfringement_CL](tables/cbs-domaininfringement-cl.md) 📖 | Schema | - | - | - |
| [CBS_Log_CL](tables/cbs-log-cl.md) 📖 | Schema | - | - | - |
| [CBS_MalwareLogs_AzureV2_CL](tables/cbs-malwarelogs-azurev2-cl.md) 📖 | Connector | [1](tables/cbs-malwarelogs-azurev2-cl.md) | [1](tables/cbs-malwarelogs-azurev2-cl.md) | - |
| [CBS_MalwareLogs_CL](tables/cbs-malwarelogs-cl.md) 📖 | Schema | - | - | - |
| [CBS_SubdomainInfringement_AzureV2_CL](tables/cbs-subdomaininfringement-azurev2-cl.md) 📖 | Connector | [1](tables/cbs-subdomaininfringement-azurev2-cl.md) | [1](tables/cbs-subdomaininfringement-azurev2-cl.md) | - |
| [CBS_SubdomainInfringement_CL](tables/cbs-subdomaininfringement-cl.md) 📖 | Schema | - | - | - |
| [CBSLog_Azure_1_CL](tables/cbslog-azure-1-cl.md) 📖 🔶 | Connector | [1](tables/cbslog-azure-1-cl.md) | [1](tables/cbslog-azure-1-cl.md) | Analytics |
| [CBSLog_AzureV2_CL](tables/cbslog-azurev2-cl.md) 📖 | Connector | [1](tables/cbslog-azurev2-cl.md) | [1](tables/cbslog-azurev2-cl.md) | Analytics |
| [CCFApplicationLogs](tables/ccfapplicationlogs.md) 📖 | Docs | - | - | - |
| [CDBCassandraRequests](tables/cdbcassandrarequests.md) 📖 | Docs | - | - | - |
| [CDBControlPlaneRequests](tables/cdbcontrolplanerequests.md) 📖 | Docs | - | - | - |
| [CDBDataPlaneRequests](tables/cdbdataplanerequests.md) 📖 | Docs | - | - | - |
| [CDBDataPlaneRequests15M](tables/cdbdataplanerequests15m.md) 📖 | Docs | - | - | - |
| [CDBDataPlaneRequests5M](tables/cdbdataplanerequests5m.md) 📖 | Docs | - | - | - |
| [CDBGremlinRequests](tables/cdbgremlinrequests.md) 📖 | Docs | - | - | - |
| [CDBMongoRequests](tables/cdbmongorequests.md) 📖 | Docs | - | - | - |
| [CDBPartitionKeyRUConsumption](tables/cdbpartitionkeyruconsumption.md) 📖 | Docs | - | - | - |
| [CDBPartitionKeyStatistics](tables/cdbpartitionkeystatistics.md) 📖 | Docs | - | - | - |
| [CDBQueryRuntimeStatistics](tables/cdbqueryruntimestatistics.md) 📖 | Docs | - | - | - |
| [CDBTableApiRequests](tables/cdbtableapirequests.md) 📖 | Docs | - | - | - |
| [Censys_Certificate_IOC_CL](tables/censys-certificate-ioc-cl.md) 📖 🔶 | Content | [1](tables/censys-certificate-ioc-cl.md) | - | Workbooks |
| [Censys_Host_History_Data_CL](tables/censys-host-history-data-cl.md) 📖 🔶 | Content | [1](tables/censys-host-history-data-cl.md) | - | Workbooks |
| [Censys_Host_IOC_CL](tables/censys-host-ioc-cl.md) 📖 🔶 | Content | [1](tables/censys-host-ioc-cl.md) | - | Workbooks |
| [Censys_Host_Services_CL](tables/censys-host-services-cl.md) 📖 🔶 | Content | [1](tables/censys-host-services-cl.md) | - | Workbooks |
| [Censys_Web_Property_Endpoint_CL](tables/censys-web-property-endpoint-cl.md) 📖 🔶 | Content | [1](tables/censys-web-property-endpoint-cl.md) | - | Workbooks |
| [Censys_Web_Property_IOC_CL](tables/censys-web-property-ioc-cl.md) 📖 🔶 | Content | [1](tables/censys-web-property-ioc-cl.md) | - | Workbooks |
| [Censys_Web_Property_Threat_CL](tables/censys-web-property-threat-cl.md) 📖 🔶 | Content | [1](tables/censys-web-property-threat-cl.md) | - | Workbooks |
| [Censys_Web_Property_Vuln_CL](tables/censys-web-property-vuln-cl.md) 📖 🔶 | Content | [1](tables/censys-web-property-vuln-cl.md) | - | Workbooks |
| [CensysCert_CL](tables/censyscert-cl.md) 📖 | Schema | - | - | - |
| [CensysCertificate_CL](tables/censyscertificate-cl.md) 📖 🔶 | Content | [1](tables/censyscertificate-cl.md) | - | Playbooks |
| [CensysCertificateAlert_CL](tables/censyscertificatealert-cl.md) 📖 🔶 | Content | [1](tables/censyscertificatealert-cl.md) | - | Playbooks |
| [CensysHost_CL](tables/censyshost-cl.md) 📖 🔶 | Content | [1](tables/censyshost-cl.md) | - | Playbooks |
| [CensysHostAlert_CL](tables/censyshostalert-cl.md) 📖 🔶 | Content | [1](tables/censyshostalert-cl.md) | - | Playbooks |
| [CensysRelatedInfrastructure_CL](tables/censysrelatedinfrastructure-cl.md) 📖 🔶 | Content | [1](tables/censysrelatedinfrastructure-cl.md) | - | Playbooks, Workbooks |
| [CensysRescanHost_CL](tables/censysrescanhost-cl.md) 📖 🔶 | Content | [1](tables/censysrescanhost-cl.md) | - | Playbooks |
| [CensysRescanHostAlert_CL](tables/censysrescanhostalert-cl.md) 📖 🔶 | Content | [1](tables/censysrescanhostalert-cl.md) | - | Playbooks |
| [CensysRescanWebProperty_CL](tables/censysrescanwebproperty-cl.md) 📖 🔶 | Content | [1](tables/censysrescanwebproperty-cl.md) | - | Playbooks |
| [CensysRescanWebPropertyAlert_CL](tables/censysrescanwebpropertyalert-cl.md) 📖 🔶 | Content | [1](tables/censysrescanwebpropertyalert-cl.md) | - | Playbooks |
| [CensysRiskEvents_CL](tables/censysriskevents-cl.md) 📖 | Connector | [1](tables/censysriskevents-cl.md) | [1](tables/censysriskevents-cl.md) | Analytics, Workbooks |
| [CensysWebProperty_CL](tables/censyswebproperty-cl.md) 🔶 | Content | [1](tables/censyswebproperty-cl.md) | - | Playbooks |
| [Censyswebproperty_CL](tables/censyswebproperty-cl.md) 📖 | Schema | - | - | - |
| [CensysWebPropertyAlert_CL](tables/censyswebpropertyalert-cl.md) 📖 🔶 | Content | [1](tables/censyswebpropertyalert-cl.md) | - | Playbooks |
| [ChaosStudioExperimentEventLogs](tables/chaosstudioexperimenteventlogs.md) 📖 | Docs | - | - | - |
| [CheckPointEmailSecAntiPhishingExceptions_CL](tables/checkpointemailsecantiphishingexceptions-cl.md) 📖 | Connector | [1](tables/checkpointemailsecantiphishingexceptions-cl.md) | [1](tables/checkpointemailsecantiphishingexceptions-cl.md) | - |
| [CheckPointEmailSecurityAuditLogs_CL](tables/checkpointemailsecurityauditlogs-cl.md) 📖 | Connector | [1](tables/checkpointemailsecurityauditlogs-cl.md) | [1](tables/checkpointemailsecurityauditlogs-cl.md) | - |
| [CheckPointEmailSecurityEvents_CL](tables/checkpointemailsecurityevents-cl.md) 📖 | Connector | [1](tables/checkpointemailsecurityevents-cl.md) | [1](tables/checkpointemailsecurityevents-cl.md) | - |
| [CheckPointEmailSecuritySpamExceptions_CL](tables/checkpointemailsecurityspamexceptions-cl.md) 📖 | Connector | [1](tables/checkpointemailsecurityspamexceptions-cl.md) | [1](tables/checkpointemailsecurityspamexceptions-cl.md) | - |
| [CheckpointHEC_CL](tables/checkpointhec-cl.md) 📖 | Connector | [1](tables/checkpointhec-cl.md) | [1](tables/checkpointhec-cl.md) | Analytics, Hunting |
| [CIEventsAudit](tables/cieventsaudit.md) 📖 | Docs | - | - | - |
| [CIEventsOperational](tables/cieventsoperational.md) 📖 | Docs | - | - | - |
| [Cisco_Umbrella_audit_CL](tables/cisco-umbrella-audit-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-audit-cl.md) | [2](tables/cisco-umbrella-audit-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_cloudfirewall_CL](tables/cisco-umbrella-cloudfirewall-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-cloudfirewall-cl.md) | [2](tables/cisco-umbrella-cloudfirewall-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_dlp_CL](tables/cisco-umbrella-dlp-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-dlp-cl.md) | [2](tables/cisco-umbrella-dlp-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_dns_CL](tables/cisco-umbrella-dns-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-dns-cl.md) | [2](tables/cisco-umbrella-dns-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_fileevent_CL](tables/cisco-umbrella-fileevent-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-fileevent-cl.md) | [2](tables/cisco-umbrella-fileevent-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_firewall_CL](tables/cisco-umbrella-firewall-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-firewall-cl.md) | [2](tables/cisco-umbrella-firewall-cl.md) | - |
| [Cisco_Umbrella_intrusion_CL](tables/cisco-umbrella-intrusion-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-intrusion-cl.md) | [2](tables/cisco-umbrella-intrusion-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_ip_CL](tables/cisco-umbrella-ip-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-ip-cl.md) | [2](tables/cisco-umbrella-ip-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_proxy_CL](tables/cisco-umbrella-proxy-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-proxy-cl.md) | [2](tables/cisco-umbrella-proxy-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_ravpnlogs_CL](tables/cisco-umbrella-ravpnlogs-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-ravpnlogs-cl.md) | [2](tables/cisco-umbrella-ravpnlogs-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_ztaflow_CL](tables/cisco-umbrella-ztaflow-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-ztaflow-cl.md) | [2](tables/cisco-umbrella-ztaflow-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Cisco_Umbrella_ztna_CL](tables/cisco-umbrella-ztna-cl.md) 📖 🔶 | Connector | [1](tables/cisco-umbrella-ztna-cl.md) | [2](tables/cisco-umbrella-ztna-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoDuo_CL](tables/ciscoduo-cl.md) 📖 🔶 | Connector | [2](tables/ciscoduo-cl.md) | [1](tables/ciscoduo-cl.md) | Analytics, custom_detection |
| [CiscoETD_CL](tables/ciscoetd-cl.md) 📖 🔶 | Connector | [1](tables/ciscoetd-cl.md) | [1](tables/ciscoetd-cl.md) | - |
| [CiscoETDv2_CL](tables/ciscoetdv2-cl.md) | Connector | [1](tables/ciscoetdv2-cl.md) | [1](tables/ciscoetdv2-cl.md) | Workbooks |
| [CiscoMerakiAirMarshalEvents_CL](tables/ciscomerakiairmarshalevents-cl.md) 📖 | Connector | [1](tables/ciscomerakiairmarshalevents-cl.md) | [1](tables/ciscomerakiairmarshalevents-cl.md) | - |
| [CiscoMerakiFileScannedEvents_CL](tables/ciscomerakifilescannedevents-cl.md) 📖 | Connector | [1](tables/ciscomerakifilescannedevents-cl.md) | [1](tables/ciscomerakifilescannedevents-cl.md) | - |
| [CiscoMerakiNativePoller_CL](tables/ciscomerakinativepoller-cl.md) 📖 | Connector | [1](tables/ciscomerakinativepoller-cl.md) | [2](tables/ciscomerakinativepoller-cl.md) | Workbooks (2) |
| [CiscoMerakiNetworkClients_CL](tables/ciscomerakinetworkclients-cl.md) 📖 | Connector | [1](tables/ciscomerakinetworkclients-cl.md) | [1](tables/ciscomerakinetworkclients-cl.md) | - |
| [CiscoMerakiOrganizationNetworks_CL](tables/ciscomerakiorganizationnetworks-cl.md) 📖 | Connector | [1](tables/ciscomerakiorganizationnetworks-cl.md) | [1](tables/ciscomerakiorganizationnetworks-cl.md) | - |
| [CiscoMerakiOrganizations_CL](tables/ciscomerakiorganizations-cl.md) 📖 | Connector | [1](tables/ciscomerakiorganizations-cl.md) | [1](tables/ciscomerakiorganizations-cl.md) | - |
| [CiscoSDWANNetflow_CL](tables/ciscosdwannetflow-cl.md) 📖 🔶 | Connector | [1](tables/ciscosdwannetflow-cl.md) | [1](tables/ciscosdwannetflow-cl.md) | Analytics, Workbooks |
| [CiscoSecureEndpoint_CL](tables/ciscosecureendpoint-cl.md) 📖 🔶 | Connector | [1](tables/ciscosecureendpoint-cl.md) | [1](tables/ciscosecureendpoint-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoSecureEndpointAuditLogsV2_CL](tables/ciscosecureendpointauditlogsv2-cl.md) 📖 | Connector | [1](tables/ciscosecureendpointauditlogsv2-cl.md) | [1](tables/ciscosecureendpointauditlogsv2-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoSecureEndpointEventsV2_CL](tables/ciscosecureendpointeventsv2-cl.md) 📖 | Connector | [1](tables/ciscosecureendpointeventsv2-cl.md) | [1](tables/ciscosecureendpointeventsv2-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaAdminAudit_CL](tables/ciscoumbrellaadminaudit-cl.md) 📖 | Connector | [1](tables/ciscoumbrellaadminaudit-cl.md) | [3](tables/ciscoumbrellaadminaudit-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaCloudFirewall_CL](tables/ciscoumbrellacloudfirewall-cl.md) 📖 | Connector | [1](tables/ciscoumbrellacloudfirewall-cl.md) | [3](tables/ciscoumbrellacloudfirewall-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaDLP_CL](tables/ciscoumbrelladlp-cl.md) 📖 | Connector | [1](tables/ciscoumbrelladlp-cl.md) | [3](tables/ciscoumbrelladlp-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaDNS_CL](tables/ciscoumbrelladns-cl.md) 📖 | Connector | [1](tables/ciscoumbrelladns-cl.md) | [3](tables/ciscoumbrelladns-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaFileEvent_CL](tables/ciscoumbrellafileevent-cl.md) 📖 | Connector | [1](tables/ciscoumbrellafileevent-cl.md) | [3](tables/ciscoumbrellafileevent-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaIPS_CL](tables/ciscoumbrellaips-cl.md) 📖 | Connector | [1](tables/ciscoumbrellaips-cl.md) | [3](tables/ciscoumbrellaips-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaRemoteAccessVPN_CL](tables/ciscoumbrellaremoteaccessvpn-cl.md) 📖 | Connector | [1](tables/ciscoumbrellaremoteaccessvpn-cl.md) | [3](tables/ciscoumbrellaremoteaccessvpn-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaWebTraffic_CL](tables/ciscoumbrellawebtraffic-cl.md) 📖 | Connector | [1](tables/ciscoumbrellawebtraffic-cl.md) | [3](tables/ciscoumbrellawebtraffic-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaZeroTrustAccess_CL](tables/ciscoumbrellazerotrustaccess-cl.md) 📖 | Connector | [1](tables/ciscoumbrellazerotrustaccess-cl.md) | [3](tables/ciscoumbrellazerotrustaccess-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CiscoUmbrellaZeroTrustAccessFlow_CL](tables/ciscoumbrellazerotrustaccessflow-cl.md) 📖 | Connector | [1](tables/ciscoumbrellazerotrustaccessflow-cl.md) | [3](tables/ciscoumbrellazerotrustaccessflow-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CitrixAnalytics_CVAD_Events_V1_CL](tables/citrixanalytics-cvad-events-v1-cl.md) 📖 | Connector | [1](tables/citrixanalytics-cvad-events-v1-cl.md) | [1](tables/citrixanalytics-cvad-events-v1-cl.md) | Workbooks |
| [CitrixAnalytics_indicatorEventDetails_CL](tables/citrixanalytics-indicatoreventdetails-cl.md) 📖 🔶 | Connector | [1](tables/citrixanalytics-indicatoreventdetails-cl.md) | [1](tables/citrixanalytics-indicatoreventdetails-cl.md) | Workbooks |
| [CitrixAnalytics_indicatorEventDetails_V1_CL](tables/citrixanalytics-indicatoreventdetails-v1-cl.md) 📖 | Connector | [1](tables/citrixanalytics-indicatoreventdetails-v1-cl.md) | [1](tables/citrixanalytics-indicatoreventdetails-v1-cl.md) | Workbooks |
| [CitrixAnalytics_indicatorSummary_CL](tables/citrixanalytics-indicatorsummary-cl.md) 📖 🔶 | Connector | [1](tables/citrixanalytics-indicatorsummary-cl.md) | [1](tables/citrixanalytics-indicatorsummary-cl.md) | Workbooks |
| [CitrixAnalytics_indicatorSummary_V1_CL](tables/citrixanalytics-indicatorsummary-v1-cl.md) 📖 | Connector | [1](tables/citrixanalytics-indicatorsummary-v1-cl.md) | [1](tables/citrixanalytics-indicatorsummary-v1-cl.md) | Workbooks |
| [CitrixAnalytics_riskScoreChange_CL](tables/citrixanalytics-riskscorechange-cl.md) 📖 🔶 | Connector | [1](tables/citrixanalytics-riskscorechange-cl.md) | [1](tables/citrixanalytics-riskscorechange-cl.md) | Workbooks |
| [CitrixAnalytics_riskScoreChange_V1_CL](tables/citrixanalytics-riskscorechange-v1-cl.md) 📖 | Connector | [1](tables/citrixanalytics-riskscorechange-v1-cl.md) | [1](tables/citrixanalytics-riskscorechange-v1-cl.md) | Workbooks |
| [CitrixAnalytics_SPA_Events_V1_CL](tables/citrixanalytics-spa-events-v1-cl.md) 📖 | Connector | [1](tables/citrixanalytics-spa-events-v1-cl.md) | [1](tables/citrixanalytics-spa-events-v1-cl.md) | Workbooks |
| [CitrixAnalytics_userProfile_CL](tables/citrixanalytics-userprofile-cl.md) 📖 🔶 | Connector | [1](tables/citrixanalytics-userprofile-cl.md) | [1](tables/citrixanalytics-userprofile-cl.md) | Workbooks |
| [CitrixAnalytics_userProfile_V1_CL](tables/citrixanalytics-userprofile-v1-cl.md) 📖 | Connector | [1](tables/citrixanalytics-userprofile-v1-cl.md) | [1](tables/citrixanalytics-userprofile-v1-cl.md) | Workbooks |
| [CitrixDaaSConfigOps_CL](tables/citrixdaasconfigops-cl.md) 📖 | Connector | [1](tables/citrixdaasconfigops-cl.md) | [1](tables/citrixdaasconfigops-cl.md) | - |
| [CitrixDaaSSessions_CL](tables/citrixdaassessions-cl.md) 📖 | Connector | [1](tables/citrixdaassessions-cl.md) | [1](tables/citrixdaassessions-cl.md) | - |
| [Cloud_Integrated_CL](tables/cloud-integrated-cl.md) 📖 | Connector | [1](tables/cloud-integrated-cl.md) | [1](tables/cloud-integrated-cl.md) | Workbooks |
| [CloudAppEvents](tables/cloudappevents.md) 📖 | Connector | [8](tables/cloudappevents.md) | [1](tables/cloudappevents.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CloudAuditEvents](tables/cloudauditevents.md) 📖 | Content | [1](tables/cloudauditevents.md) | - | Hunting, Workbooks |
| [CloudDnsEvents](tables/clouddnsevents.md) 📖 | Docs | - | - | - |
| [Cloudflare_CL](tables/cloudflare-cl.md) 📖 🔶 | Connector | [2](tables/cloudflare-cl.md) | [1](tables/cloudflare-cl.md) | Analytics, Hunting, Workbooks |
| [CloudflareV2_CL](tables/cloudflarev2-cl.md) 📖 | Connector | [2](tables/cloudflarev2-cl.md) | [1](tables/cloudflarev2-cl.md) | Analytics, Hunting, Workbooks |
| [CloudGuard_SecurityEvents_CL](tables/cloudguard-securityevents-cl.md) 📖 | Connector | [1](tables/cloudguard-securityevents-cl.md) | [1](tables/cloudguard-securityevents-cl.md) | - |
| [CloudHsmHardwareOperationAuditLogs](tables/cloudhsmhardwareoperationauditlogs.md) 📖 | Docs | - | - | - |
| [CloudHsmServiceOperationAuditLogs](tables/cloudhsmserviceoperationauditlogs.md) 📖 | Docs | - | - | - |
| [CloudKeyVaultEvents](tables/cloudkeyvaultevents.md) 📖 | Docs | - | - | - |
| [CloudPolicyEnforcementEvents](tables/cloudpolicyenforcementevents.md) 📖 | Docs | - | - | - |
| [CloudProcessEvents](tables/cloudprocessevents.md) 📖 | Content | [1](tables/cloudprocessevents.md) | - | Hunting, Workbooks |
| [CloudStorageAggregatedEvents](tables/cloudstorageaggregatedevents.md) 📖 | Content | [1](tables/cloudstorageaggregatedevents.md) | - | Hunting, Workbooks |
| [Cofense_Triage_failed_indicators_CL](tables/cofense-triage-failed-indicators-cl.md) 📖 🔶 | Connector | [1](tables/cofense-triage-failed-indicators-cl.md) | [1](tables/cofense-triage-failed-indicators-cl.md) | - |
| [CognniIncidents_CL](tables/cognniincidents-cl.md) 📖 🔶 | Connector | [1](tables/cognniincidents-cl.md) | [1](tables/cognniincidents-cl.md) | Analytics, Workbooks |
| [Cohesity_CL](tables/cohesity-cl.md) 📖 | Connector | [1](tables/cohesity-cl.md) | [1](tables/cohesity-cl.md) | - |
| [CommonSecurityLog](tables/commonsecuritylog.md) 📖 ➕ | Connector | [92](tables/commonsecuritylog.md) | [116](tables/commonsecuritylog.md) | Analytics (2), Hunting, Playbooks, Workbooks (2), custom_detection |
| [Communication_Data_CL](tables/communication-data-cl.md) 📖 🔶 | Content | [1](tables/communication-data-cl.md) | - | Workbooks |
| [CommunicationComplianceActivity](tables/communicationcomplianceactivity.md) 📖 | Docs | - | - | - |
| [CommvaultAlerts_CL](tables/commvaultalerts-cl.md) 📖 | Connector | [1](tables/commvaultalerts-cl.md) | [1](tables/commvaultalerts-cl.md) | - |
| [CommvaultAlertsCCF_CL](tables/commvaultalertsccf-cl.md) 📖 | Connector | [1](tables/commvaultalertsccf-cl.md) | [1](tables/commvaultalertsccf-cl.md) | Analytics |
| [ComputerGroup](tables/computergroup.md) 📖 | Docs | - | - | - |
| [ConfidentialWatchlist](tables/confidentialwatchlist.md) 📖 | Docs | - | - | - |
| [ConfigurationChange](tables/configurationchange.md) 📖 | Content | [3](tables/configurationchange.md) | - | Workbooks (2) |
| [ConfigurationData](tables/configurationdata.md) 📖 | Content | [2](tables/configurationdata.md) | - | Workbooks (2) |
| [Confluence_Audit_CL](tables/confluence-audit-cl.md) 📖 | Connector | [1](tables/confluence-audit-cl.md) | [1](tables/confluence-audit-cl.md) | - |
| [Confluence_Audit_v2_CL](tables/confluence-audit-v2-cl.md) 📖 | Schema | - | - | - |
| [ConfluenceAuditLogs](tables/confluenceauditlogs.md) | Docs | - | - | - |
| [ConfluenceAuditLogs_CL](tables/confluenceauditlogs-cl.md) 📖 | Connector | [1](tables/confluenceauditlogs-cl.md) | [1](tables/confluenceauditlogs-cl.md) | - |
| [ContainerAppConsoleLogs](tables/containerappconsolelogs.md) 📖 | Docs | - | - | - |
| [ContainerAppHTTPLogs](tables/containerapphttplogs.md) 📖 | Docs | - | - | - |
| [ContainerAppSystemLogs](tables/containerappsystemlogs.md) 📖 | Docs | - | - | - |
| [ContainerEvent](tables/containerevent.md) 📖 | Docs | - | - | - |
| [ContainerImageInventory](tables/containerimageinventory.md) 📖 | Docs | - | - | - |
| [ContainerInstanceLog](tables/containerinstancelog.md) 📖 | Docs | - | - | - |
| [ContainerInventory](tables/containerinventory.md) 📖 | Connector | [1](tables/containerinventory.md) | [1](tables/containerinventory.md) | - |
| [ContainerLog](tables/containerlog.md) 📖 | Docs | - | - | - |
| [ContainerLogV2](tables/containerlogv2.md) 📖 | Docs | - | - | - |
| [ContainerNetworkLogs](tables/containernetworklogs.md) 📖 | Docs | - | - | - |
| [ContainerNodeInventory](tables/containernodeinventory.md) 📖 | Docs | - | - | - |
| [ContainerRegistryLoginEvents](tables/containerregistryloginevents.md) 📖 | Content | - | - | Workbooks |
| [ContainerRegistryRepositoryEvents](tables/containerregistryrepositoryevents.md) 📖 | Content | - | - | Workbooks |
| [ContainerServiceLog](tables/containerservicelog.md) 📖 | Docs | - | - | - |
| [ContraForceEvents_CL](tables/contraforceevents-cl.md) 📖 | Connector | [1](tables/contraforceevents-cl.md) | [1](tables/contraforceevents-cl.md) | Analytics |
| [ContrastADR_CL](tables/contrastadr-cl.md) 📖 🔶 | Connector | [1](tables/contrastadr-cl.md) | [1](tables/contrastadr-cl.md) | - |
| [ContrastADRAttackEvents_CL](tables/contrastadrattackevents-cl.md) 📖 | Connector | [1](tables/contrastadrattackevents-cl.md) | [1](tables/contrastadrattackevents-cl.md) | Analytics, Workbooks |
| [ContrastADRIncident_CL](tables/contrastadrincident-cl.md) 🔶 | Connector | [1](tables/contrastadrincident-cl.md) | [1](tables/contrastadrincident-cl.md) | - |
| [ContrastADRIncidents_CL](tables/contrastadrincidents-cl.md) 📖 | Connector | [1](tables/contrastadrincidents-cl.md) | [1](tables/contrastadrincidents-cl.md) | Analytics |
| [CopilotActivity](tables/copilotactivity.md) 📖 | Connector | [2](tables/copilotactivity.md) | [1](tables/copilotactivity.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [CoreAzureBackup](tables/coreazurebackup.md) 📖 | Content | [1](tables/coreazurebackup.md) | - | Analytics, custom_detection |
| [Corelight_CL](tables/corelight-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_anomaly_CL](tables/corelight-v2-anomaly-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_asset_classification_CL](tables/corelight-v2-asset-classification-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_bacnet_CL](tables/corelight-v2-bacnet-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_capture_loss_CL](tables/corelight-v2-capture-loss-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_cip_CL](tables/corelight-v2-cip-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_conn_agg_CL](tables/corelight-v2-conn-agg-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_conn_CL](tables/corelight-v2-conn-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_conn_long_CL](tables/corelight-v2-conn-long-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_conn_red_CL](tables/corelight-v2-conn-red-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_corelight_burst_CL](tables/corelight-v2-corelight-burst-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_corelight_metrics_disk_CL](tables/corelight-v2-corelight-metrics-disk-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_corelight_metrics_iface_CL](tables/corelight-v2-corelight-metrics-iface-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_corelight_metrics_memory_CL](tables/corelight-v2-corelight-metrics-memory-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_corelight_metrics_system_CL](tables/corelight-v2-corelight-metrics-system-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_corelight_metrics_zeek_doctor_CL](tables/corelight-v2-corelight-metrics-zeek-doctor-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_corelight_overall_capture_loss_CL](tables/corelight-v2-corelight-overall-capture-loss-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_corelight_profiling_CL](tables/corelight-v2-corelight-profiling-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_datared_CL](tables/corelight-v2-datared-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_dce_rpc_CL](tables/corelight-v2-dce-rpc-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_dga_CL](tables/corelight-v2-dga-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_dhcp_CL](tables/corelight-v2-dhcp-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_dnp3_CL](tables/corelight-v2-dnp3-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_dns_agg_CL](tables/corelight-v2-dns-agg-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_dns_CL](tables/corelight-v2-dns-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_dns_red_CL](tables/corelight-v2-dns-red-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_dpd_CL](tables/corelight-v2-dpd-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_encrypted_dns_CL](tables/corelight-v2-encrypted-dns-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_enip_CL](tables/corelight-v2-enip-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_enip_debug_CL](tables/corelight-v2-enip-debug-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_enip_list_identity_CL](tables/corelight-v2-enip-list-identity-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_etc_viz_CL](tables/corelight-v2-etc-viz-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_files_agg_CL](tables/corelight-v2-files-agg-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_files_CL](tables/corelight-v2-files-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_files_red_CL](tables/corelight-v2-files-red-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_first_seen_CL](tables/corelight-v2-first-seen-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_ftp_CL](tables/corelight-v2-ftp-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_generic_dns_tunnels_CL](tables/corelight-v2-generic-dns-tunnels-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_generic_icmp_tunnels_CL](tables/corelight-v2-generic-icmp-tunnels-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_http2_CL](tables/corelight-v2-http2-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_http_agg_CL](tables/corelight-v2-http-agg-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_http_CL](tables/corelight-v2-http-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_http_red_CL](tables/corelight-v2-http-red-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_icmp_specific_tunnels_CL](tables/corelight-v2-icmp-specific-tunnels-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_intel_CL](tables/corelight-v2-intel-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_ipsec_CL](tables/corelight-v2-ipsec-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_irc_CL](tables/corelight-v2-irc-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_iso_cotp_CL](tables/corelight-v2-iso-cotp-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_kerberos_CL](tables/corelight-v2-kerberos-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_known_certs_CL](tables/corelight-v2-known-certs-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_known_devices_CL](tables/corelight-v2-known-devices-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_known_domains_CL](tables/corelight-v2-known-domains-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_known_hosts_CL](tables/corelight-v2-known-hosts-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_known_names_CL](tables/corelight-v2-known-names-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_known_remotes_CL](tables/corelight-v2-known-remotes-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_known_services_CL](tables/corelight-v2-known-services-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_known_users_CL](tables/corelight-v2-known-users-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_local_subnets_CL](tables/corelight-v2-local-subnets-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_local_subnets_dj_CL](tables/corelight-v2-local-subnets-dj-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_local_subnets_graphs_CL](tables/corelight-v2-local-subnets-graphs-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_log4shell_CL](tables/corelight-v2-log4shell-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_modbus_CL](tables/corelight-v2-modbus-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_mqtt_connect_CL](tables/corelight-v2-mqtt-connect-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_mqtt_publish_CL](tables/corelight-v2-mqtt-publish-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_mqtt_subscribe_CL](tables/corelight-v2-mqtt-subscribe-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_mysql_CL](tables/corelight-v2-mysql-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_notice_CL](tables/corelight-v2-notice-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_ntlm_CL](tables/corelight-v2-ntlm-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_ntp_CL](tables/corelight-v2-ntp-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_ocsp_CL](tables/corelight-v2-ocsp-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_openflow_CL](tables/corelight-v2-openflow-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_packet_filter_CL](tables/corelight-v2-packet-filter-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_pe_CL](tables/corelight-v2-pe-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_profinet_CL](tables/corelight-v2-profinet-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_profinet_dce_rpc_CL](tables/corelight-v2-profinet-dce-rpc-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_profinet_debug_CL](tables/corelight-v2-profinet-debug-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_radius_CL](tables/corelight-v2-radius-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_rdp_CL](tables/corelight-v2-rdp-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_reporter_CL](tables/corelight-v2-reporter-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_rfb_CL](tables/corelight-v2-rfb-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_s7comm_CL](tables/corelight-v2-s7comm-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_signatures_CL](tables/corelight-v2-signatures-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_sip_CL](tables/corelight-v2-sip-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_smartpcap_CL](tables/corelight-v2-smartpcap-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_smartpcap_stats_CL](tables/corelight-v2-smartpcap-stats-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_smb_files_CL](tables/corelight-v2-smb-files-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_smb_mapping_CL](tables/corelight-v2-smb-mapping-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_smtp_CL](tables/corelight-v2-smtp-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_smtp_links_CL](tables/corelight-v2-smtp-links-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_snmp_CL](tables/corelight-v2-snmp-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_socks_CL](tables/corelight-v2-socks-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_software_CL](tables/corelight-v2-software-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_specific_dns_tunnels_CL](tables/corelight-v2-specific-dns-tunnels-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_ssh_CL](tables/corelight-v2-ssh-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_ssl_agg_CL](tables/corelight-v2-ssl-agg-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_ssl_CL](tables/corelight-v2-ssl-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_ssl_red_CL](tables/corelight-v2-ssl-red-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_stats_CL](tables/corelight-v2-stats-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_stepping_CL](tables/corelight-v2-stepping-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_stun_CL](tables/corelight-v2-stun-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_stun_nat_CL](tables/corelight-v2-stun-nat-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_suricata_corelight_CL](tables/corelight-v2-suricata-corelight-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_suricata_eve_CL](tables/corelight-v2-suricata-eve-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_suricata_stats_CL](tables/corelight-v2-suricata-stats-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_suricata_zeek_stats_CL](tables/corelight-v2-suricata-zeek-stats-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_syslog_CL](tables/corelight-v2-syslog-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_tds_CL](tables/corelight-v2-tds-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_tds_rpc_CL](tables/corelight-v2-tds-rpc-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_tds_sql_batch_CL](tables/corelight-v2-tds-sql-batch-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_traceroute_CL](tables/corelight-v2-traceroute-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_tunnel_CL](tables/corelight-v2-tunnel-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_unknown_smartpcap_CL](tables/corelight-v2-unknown-smartpcap-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_util_stats_CL](tables/corelight-v2-util-stats-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_vpn_CL](tables/corelight-v2-vpn-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_weird_agg_CL](tables/corelight-v2-weird-agg-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_weird_CL](tables/corelight-v2-weird-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_weird_red_CL](tables/corelight-v2-weird-red-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_weird_stats_CL](tables/corelight-v2-weird-stats-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_wireguard_CL](tables/corelight-v2-wireguard-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_x509_CL](tables/corelight-v2-x509-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_x509_red_CL](tables/corelight-v2-x509-red-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v2_zeek_doctor_CL](tables/corelight-v2-zeek-doctor-cl.md) 📖 | Schema | - | - | - |
| [Corelight_v3_amqp_CL](tables/corelight-v3-amqp-cl.md) 📖 | Connector | [1](tables/corelight-v3-amqp-cl.md) | [1](tables/corelight-v3-amqp-cl.md) | - |
| [Corelight_v3_analyzer_CL](tables/corelight-v3-analyzer-cl.md) 📖 | Connector | [1](tables/corelight-v3-analyzer-cl.md) | [1](tables/corelight-v3-analyzer-cl.md) | - |
| [Corelight_v3_anomaly_CL](tables/corelight-v3-anomaly-cl.md) 📖 | Connector | [1](tables/corelight-v3-anomaly-cl.md) | [1](tables/corelight-v3-anomaly-cl.md) | Workbooks |
| [Corelight_v3_asset_classification_CL](tables/corelight-v3-asset-classification-cl.md) 📖 | Connector | [1](tables/corelight-v3-asset-classification-cl.md) | [1](tables/corelight-v3-asset-classification-cl.md) | Workbooks |
| [Corelight_v3_bacnet_CL](tables/corelight-v3-bacnet-cl.md) 📖 | Connector | [1](tables/corelight-v3-bacnet-cl.md) | [1](tables/corelight-v3-bacnet-cl.md) | Workbooks |
| [Corelight_v3_bacnet_device_control_CL](tables/corelight-v3-bacnet-device-control-cl.md) 📖 | Connector | [1](tables/corelight-v3-bacnet-device-control-cl.md) | [1](tables/corelight-v3-bacnet-device-control-cl.md) | - |
| [Corelight_v3_bacnet_discovery_CL](tables/corelight-v3-bacnet-discovery-cl.md) 📖 | Connector | [1](tables/corelight-v3-bacnet-discovery-cl.md) | [1](tables/corelight-v3-bacnet-discovery-cl.md) | - |
| [Corelight_v3_bacnet_property_CL](tables/corelight-v3-bacnet-property-cl.md) 📖 | Connector | [1](tables/corelight-v3-bacnet-property-cl.md) | [1](tables/corelight-v3-bacnet-property-cl.md) | - |
| [Corelight_v3_broker_CL](tables/corelight-v3-broker-cl.md) 📖 | Connector | [1](tables/corelight-v3-broker-cl.md) | [1](tables/corelight-v3-broker-cl.md) | - |
| [Corelight_v3_bsap_ip_header_CL](tables/corelight-v3-bsap-ip-header-cl.md) 📖 | Connector | [1](tables/corelight-v3-bsap-ip-header-cl.md) | [1](tables/corelight-v3-bsap-ip-header-cl.md) | - |
| [Corelight_v3_bsap_ip_rdb_CL](tables/corelight-v3-bsap-ip-rdb-cl.md) 📖 | Connector | [1](tables/corelight-v3-bsap-ip-rdb-cl.md) | [1](tables/corelight-v3-bsap-ip-rdb-cl.md) | - |
| [Corelight_v3_bsap_ip_unknown_CL](tables/corelight-v3-bsap-ip-unknown-cl.md) 📖 | Connector | [1](tables/corelight-v3-bsap-ip-unknown-cl.md) | [1](tables/corelight-v3-bsap-ip-unknown-cl.md) | - |
| [Corelight_v3_bsap_serial_header_CL](tables/corelight-v3-bsap-serial-header-cl.md) 📖 | Connector | [1](tables/corelight-v3-bsap-serial-header-cl.md) | [1](tables/corelight-v3-bsap-serial-header-cl.md) | - |
| [Corelight_v3_bsap_serial_rdb_CL](tables/corelight-v3-bsap-serial-rdb-cl.md) 📖 | Connector | [1](tables/corelight-v3-bsap-serial-rdb-cl.md) | [1](tables/corelight-v3-bsap-serial-rdb-cl.md) | - |
| [Corelight_v3_bsap_serial_rdb_ext_CL](tables/corelight-v3-bsap-serial-rdb-ext-cl.md) 📖 | Connector | [1](tables/corelight-v3-bsap-serial-rdb-ext-cl.md) | [1](tables/corelight-v3-bsap-serial-rdb-ext-cl.md) | - |
| [Corelight_v3_bsap_serial_unknown_CL](tables/corelight-v3-bsap-serial-unknown-cl.md) 📖 | Connector | [1](tables/corelight-v3-bsap-serial-unknown-cl.md) | [1](tables/corelight-v3-bsap-serial-unknown-cl.md) | - |
| [Corelight_v3_capture_loss_CL](tables/corelight-v3-capture-loss-cl.md) 📖 | Connector | [1](tables/corelight-v3-capture-loss-cl.md) | [1](tables/corelight-v3-capture-loss-cl.md) | Workbooks |
| [Corelight_v3_cip_CL](tables/corelight-v3-cip-cl.md) 📖 | Connector | [1](tables/corelight-v3-cip-cl.md) | [1](tables/corelight-v3-cip-cl.md) | Workbooks |
| [Corelight_v3_cip_identity_CL](tables/corelight-v3-cip-identity-cl.md) 📖 | Connector | [1](tables/corelight-v3-cip-identity-cl.md) | [1](tables/corelight-v3-cip-identity-cl.md) | - |
| [Corelight_v3_cip_io_CL](tables/corelight-v3-cip-io-cl.md) 📖 | Connector | [1](tables/corelight-v3-cip-io-cl.md) | [1](tables/corelight-v3-cip-io-cl.md) | - |
| [Corelight_v3_cluster_CL](tables/corelight-v3-cluster-cl.md) 📖 | Connector | [1](tables/corelight-v3-cluster-cl.md) | [1](tables/corelight-v3-cluster-cl.md) | - |
| [Corelight_v3_config_CL](tables/corelight-v3-config-cl.md) 📖 | Connector | [1](tables/corelight-v3-config-cl.md) | [1](tables/corelight-v3-config-cl.md) | - |
| [Corelight_v3_conn_agg_CL](tables/corelight-v3-conn-agg-cl.md) 📖 | Connector | [1](tables/corelight-v3-conn-agg-cl.md) | [1](tables/corelight-v3-conn-agg-cl.md) | Analytics, Workbooks |
| [Corelight_v3_conn_CL](tables/corelight-v3-conn-cl.md) 📖 | Connector | [1](tables/corelight-v3-conn-cl.md) | [1](tables/corelight-v3-conn-cl.md) | Analytics, Hunting, Workbooks |
| [Corelight_v3_conn_long_CL](tables/corelight-v3-conn-long-cl.md) 📖 | Connector | [1](tables/corelight-v3-conn-long-cl.md) | [1](tables/corelight-v3-conn-long-cl.md) | Analytics, Hunting, Workbooks |
| [Corelight_v3_conn_red_CL](tables/corelight-v3-conn-red-cl.md) 📖 | Connector | [1](tables/corelight-v3-conn-red-cl.md) | [1](tables/corelight-v3-conn-red-cl.md) | Analytics, Hunting, Workbooks |
| [Corelight_v3_corelight_ad_admin_shares_CL](tables/corelight-v3-corelight-ad-admin-shares-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-admin-shares-cl.md) | [1](tables/corelight-v3-corelight-ad-admin-shares-cl.md) | - |
| [Corelight_v3_corelight_ad_ew_servers_services_CL](tables/corelight-v3-corelight-ad-ew-servers-services-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-ew-servers-services-cl.md) | [1](tables/corelight-v3-corelight-ad-ew-servers-services-cl.md) | - |
| [Corelight_v3_corelight_ad_exe_files_CL](tables/corelight-v3-corelight-ad-exe-files-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-exe-files-cl.md) | [1](tables/corelight-v3-corelight-ad-exe-files-cl.md) | - |
| [Corelight_v3_corelight_ad_ftp_connections_CL](tables/corelight-v3-corelight-ad-ftp-connections-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-ftp-connections-cl.md) | [1](tables/corelight-v3-corelight-ad-ftp-connections-cl.md) | - |
| [Corelight_v3_corelight_ad_http_user_agents_CL](tables/corelight-v3-corelight-ad-http-user-agents-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-http-user-agents-cl.md) | [1](tables/corelight-v3-corelight-ad-http-user-agents-cl.md) | - |
| [Corelight_v3_corelight_ad_ns_servers_services_CL](tables/corelight-v3-corelight-ad-ns-servers-services-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-ns-servers-services-cl.md) | [1](tables/corelight-v3-corelight-ad-ns-servers-services-cl.md) | - |
| [Corelight_v3_corelight_ad_ntlm_auth_CL](tables/corelight-v3-corelight-ad-ntlm-auth-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-ntlm-auth-cl.md) | [1](tables/corelight-v3-corelight-ad-ntlm-auth-cl.md) | - |
| [Corelight_v3_corelight_ad_rdp_CL](tables/corelight-v3-corelight-ad-rdp-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-rdp-cl.md) | [1](tables/corelight-v3-corelight-ad-rdp-cl.md) | - |
| [Corelight_v3_corelight_ad_ssh_clients_CL](tables/corelight-v3-corelight-ad-ssh-clients-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-ssh-clients-cl.md) | [1](tables/corelight-v3-corelight-ad-ssh-clients-cl.md) | - |
| [Corelight_v3_corelight_ad_ssh_connections_CL](tables/corelight-v3-corelight-ad-ssh-connections-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ad-ssh-connections-cl.md) | [1](tables/corelight-v3-corelight-ad-ssh-connections-cl.md) | - |
| [Corelight_v3_corelight_burst_CL](tables/corelight-v3-corelight-burst-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-burst-cl.md) | [1](tables/corelight-v3-corelight-burst-cl.md) | Workbooks |
| [Corelight_v3_corelight_license_capacity_CL](tables/corelight-v3-corelight-license-capacity-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-license-capacity-cl.md) | [1](tables/corelight-v3-corelight-license-capacity-cl.md) | - |
| [Corelight_v3_corelight_metrics_bro_CL](tables/corelight-v3-corelight-metrics-bro-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-metrics-bro-cl.md) | [1](tables/corelight-v3-corelight-metrics-bro-cl.md) | - |
| [Corelight_v3_corelight_metrics_cpu_CL](tables/corelight-v3-corelight-metrics-cpu-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-metrics-cpu-cl.md) | [1](tables/corelight-v3-corelight-metrics-cpu-cl.md) | - |
| [Corelight_v3_corelight_metrics_disk_CL](tables/corelight-v3-corelight-metrics-disk-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-metrics-disk-cl.md) | [1](tables/corelight-v3-corelight-metrics-disk-cl.md) | Workbooks |
| [Corelight_v3_corelight_metrics_iface_CL](tables/corelight-v3-corelight-metrics-iface-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-metrics-iface-cl.md) | [1](tables/corelight-v3-corelight-metrics-iface-cl.md) | Workbooks |
| [Corelight_v3_corelight_metrics_memory_CL](tables/corelight-v3-corelight-metrics-memory-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-metrics-memory-cl.md) | [1](tables/corelight-v3-corelight-metrics-memory-cl.md) | Workbooks |
| [Corelight_v3_corelight_metrics_smartpcap_CL](tables/corelight-v3-corelight-metrics-smartpcap-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-metrics-smartpcap-cl.md) | [1](tables/corelight-v3-corelight-metrics-smartpcap-cl.md) | - |
| [Corelight_v3_corelight_metrics_system_CL](tables/corelight-v3-corelight-metrics-system-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-metrics-system-cl.md) | [1](tables/corelight-v3-corelight-metrics-system-cl.md) | Workbooks |
| [Corelight_v3_corelight_metrics_utilization_CL](tables/corelight-v3-corelight-metrics-utilization-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-metrics-utilization-cl.md) | [1](tables/corelight-v3-corelight-metrics-utilization-cl.md) | - |
| [Corelight_v3_corelight_metrics_zeek_doctor_CL](tables/corelight-v3-corelight-metrics-zeek-doctor-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-metrics-zeek-doctor-cl.md) | [1](tables/corelight-v3-corelight-metrics-zeek-doctor-cl.md) | Workbooks |
| [Corelight_v3_corelight_ml_metrics_CL](tables/corelight-v3-corelight-ml-metrics-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-ml-metrics-cl.md) | [1](tables/corelight-v3-corelight-ml-metrics-cl.md) | - |
| [Corelight_v3_corelight_overall_capture_loss_CL](tables/corelight-v3-corelight-overall-capture-loss-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-overall-capture-loss-cl.md) | [1](tables/corelight-v3-corelight-overall-capture-loss-cl.md) | Workbooks |
| [Corelight_v3_corelight_pipeline_test_CL](tables/corelight-v3-corelight-pipeline-test-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-pipeline-test-cl.md) | [1](tables/corelight-v3-corelight-pipeline-test-cl.md) | - |
| [Corelight_v3_corelight_profiling_CL](tables/corelight-v3-corelight-profiling-cl.md) 📖 | Connector | [1](tables/corelight-v3-corelight-profiling-cl.md) | [1](tables/corelight-v3-corelight-profiling-cl.md) | Workbooks |
| [Corelight_v3_cotp_CL](tables/corelight-v3-cotp-cl.md) 📖 | Connector | [1](tables/corelight-v3-cotp-cl.md) | [1](tables/corelight-v3-cotp-cl.md) | - |
| [Corelight_v3_datared_CL](tables/corelight-v3-datared-cl.md) 📖 | Connector | [1](tables/corelight-v3-datared-cl.md) | [1](tables/corelight-v3-datared-cl.md) | Workbooks |
| [Corelight_v3_dce_rpc_activity_CL](tables/corelight-v3-dce-rpc-activity-cl.md) 📖 | Connector | [1](tables/corelight-v3-dce-rpc-activity-cl.md) | [1](tables/corelight-v3-dce-rpc-activity-cl.md) | - |
| [Corelight_v3_dce_rpc_CL](tables/corelight-v3-dce-rpc-cl.md) 📖 | Connector | [1](tables/corelight-v3-dce-rpc-cl.md) | [1](tables/corelight-v3-dce-rpc-cl.md) | Workbooks |
| [Corelight_v3_dga_CL](tables/corelight-v3-dga-cl.md) 📖 | Connector | [1](tables/corelight-v3-dga-cl.md) | [1](tables/corelight-v3-dga-cl.md) | Workbooks |
| [Corelight_v3_dhcp_CL](tables/corelight-v3-dhcp-cl.md) 📖 | Connector | [1](tables/corelight-v3-dhcp-cl.md) | [1](tables/corelight-v3-dhcp-cl.md) | Workbooks |
| [Corelight_v3_dnp3_CL](tables/corelight-v3-dnp3-cl.md) 📖 | Connector | [1](tables/corelight-v3-dnp3-cl.md) | [1](tables/corelight-v3-dnp3-cl.md) | Workbooks |
| [Corelight_v3_dnp3_control_CL](tables/corelight-v3-dnp3-control-cl.md) 📖 | Connector | [1](tables/corelight-v3-dnp3-control-cl.md) | [1](tables/corelight-v3-dnp3-control-cl.md) | - |
| [Corelight_v3_dnp3_objects_CL](tables/corelight-v3-dnp3-objects-cl.md) 📖 | Connector | [1](tables/corelight-v3-dnp3-objects-cl.md) | [1](tables/corelight-v3-dnp3-objects-cl.md) | - |
| [Corelight_v3_dns_agg_CL](tables/corelight-v3-dns-agg-cl.md) 📖 | Connector | [1](tables/corelight-v3-dns-agg-cl.md) | [1](tables/corelight-v3-dns-agg-cl.md) | Analytics, Workbooks |
| [Corelight_v3_dns_CL](tables/corelight-v3-dns-cl.md) 📖 | Connector | [1](tables/corelight-v3-dns-cl.md) | [1](tables/corelight-v3-dns-cl.md) | Analytics, Hunting, Workbooks |
| [Corelight_v3_dns_red_CL](tables/corelight-v3-dns-red-cl.md) 📖 | Connector | [1](tables/corelight-v3-dns-red-cl.md) | [1](tables/corelight-v3-dns-red-cl.md) | Analytics, Hunting, Workbooks |
| [Corelight_v3_dpd_CL](tables/corelight-v3-dpd-cl.md) 📖 | Connector | [1](tables/corelight-v3-dpd-cl.md) | [1](tables/corelight-v3-dpd-cl.md) | Workbooks |
| [Corelight_v3_ecat_aoe_info_CL](tables/corelight-v3-ecat-aoe-info-cl.md) 📖 | Connector | [1](tables/corelight-v3-ecat-aoe-info-cl.md) | [1](tables/corelight-v3-ecat-aoe-info-cl.md) | - |
| [Corelight_v3_ecat_arp_info_CL](tables/corelight-v3-ecat-arp-info-cl.md) 📖 | Connector | [1](tables/corelight-v3-ecat-arp-info-cl.md) | [1](tables/corelight-v3-ecat-arp-info-cl.md) | - |
| [Corelight_v3_ecat_coe_info_CL](tables/corelight-v3-ecat-coe-info-cl.md) 📖 | Connector | [1](tables/corelight-v3-ecat-coe-info-cl.md) | [1](tables/corelight-v3-ecat-coe-info-cl.md) | - |
| [Corelight_v3_ecat_dev_info_CL](tables/corelight-v3-ecat-dev-info-cl.md) 📖 | Connector | [1](tables/corelight-v3-ecat-dev-info-cl.md) | [1](tables/corelight-v3-ecat-dev-info-cl.md) | - |
| [Corelight_v3_ecat_foe_info_CL](tables/corelight-v3-ecat-foe-info-cl.md) 📖 | Connector | [1](tables/corelight-v3-ecat-foe-info-cl.md) | [1](tables/corelight-v3-ecat-foe-info-cl.md) | - |
| [Corelight_v3_ecat_log_address_CL](tables/corelight-v3-ecat-log-address-cl.md) 📖 | Connector | [1](tables/corelight-v3-ecat-log-address-cl.md) | [1](tables/corelight-v3-ecat-log-address-cl.md) | - |
| [Corelight_v3_ecat_registers_CL](tables/corelight-v3-ecat-registers-cl.md) 📖 | Connector | [1](tables/corelight-v3-ecat-registers-cl.md) | [1](tables/corelight-v3-ecat-registers-cl.md) | - |
| [Corelight_v3_ecat_soe_info_CL](tables/corelight-v3-ecat-soe-info-cl.md) 📖 | Connector | [1](tables/corelight-v3-ecat-soe-info-cl.md) | [1](tables/corelight-v3-ecat-soe-info-cl.md) | - |
| [Corelight_v3_encrypted_dns_CL](tables/corelight-v3-encrypted-dns-cl.md) 📖 | Connector | [1](tables/corelight-v3-encrypted-dns-cl.md) | [1](tables/corelight-v3-encrypted-dns-cl.md) | Workbooks |
| [Corelight_v3_enip_CL](tables/corelight-v3-enip-cl.md) 📖 | Connector | [1](tables/corelight-v3-enip-cl.md) | [1](tables/corelight-v3-enip-cl.md) | Workbooks |
| [Corelight_v3_enip_debug_CL](tables/corelight-v3-enip-debug-cl.md) 📖 | Connector | [1](tables/corelight-v3-enip-debug-cl.md) | [1](tables/corelight-v3-enip-debug-cl.md) | Workbooks |
| [Corelight_v3_enip_list_identity_CL](tables/corelight-v3-enip-list-identity-cl.md) 📖 | Connector | [1](tables/corelight-v3-enip-list-identity-cl.md) | [1](tables/corelight-v3-enip-list-identity-cl.md) | Workbooks |
| [Corelight_v3_etc_viz_CL](tables/corelight-v3-etc-viz-cl.md) 📖 | Connector | [1](tables/corelight-v3-etc-viz-cl.md) | [1](tables/corelight-v3-etc-viz-cl.md) | Workbooks |
| [Corelight_v3_files_agg_CL](tables/corelight-v3-files-agg-cl.md) 📖 | Connector | [1](tables/corelight-v3-files-agg-cl.md) | [1](tables/corelight-v3-files-agg-cl.md) | Workbooks |
| [Corelight_v3_files_CL](tables/corelight-v3-files-cl.md) 📖 | Connector | [1](tables/corelight-v3-files-cl.md) | [1](tables/corelight-v3-files-cl.md) | Hunting, Workbooks |
| [Corelight_v3_files_red_CL](tables/corelight-v3-files-red-cl.md) 📖 | Connector | [1](tables/corelight-v3-files-red-cl.md) | [1](tables/corelight-v3-files-red-cl.md) | Hunting, Workbooks |
| [Corelight_v3_first_seen_CL](tables/corelight-v3-first-seen-cl.md) 📖 | Connector | [1](tables/corelight-v3-first-seen-cl.md) | [1](tables/corelight-v3-first-seen-cl.md) | - |
| [Corelight_v3_ftp_CL](tables/corelight-v3-ftp-cl.md) 📖 | Connector | [1](tables/corelight-v3-ftp-cl.md) | [1](tables/corelight-v3-ftp-cl.md) | Workbooks |
| [Corelight_v3_gena_CL](tables/corelight-v3-gena-cl.md) 📖 | Connector | [1](tables/corelight-v3-gena-cl.md) | [1](tables/corelight-v3-gena-cl.md) | - |
| [Corelight_v3_generic_dns_tunnels_CL](tables/corelight-v3-generic-dns-tunnels-cl.md) 📖 | Connector | [1](tables/corelight-v3-generic-dns-tunnels-cl.md) | [1](tables/corelight-v3-generic-dns-tunnels-cl.md) | Workbooks |
| [Corelight_v3_generic_icmp_tunnels_CL](tables/corelight-v3-generic-icmp-tunnels-cl.md) 📖 | Connector | [1](tables/corelight-v3-generic-icmp-tunnels-cl.md) | [1](tables/corelight-v3-generic-icmp-tunnels-cl.md) | Workbooks |
| [Corelight_v3_genisys_CL](tables/corelight-v3-genisys-cl.md) 📖 | Connector | [1](tables/corelight-v3-genisys-cl.md) | [1](tables/corelight-v3-genisys-cl.md) | - |
| [Corelight_v3_gssapi_CL](tables/corelight-v3-gssapi-cl.md) 📖 | Connector | [1](tables/corelight-v3-gssapi-cl.md) | [1](tables/corelight-v3-gssapi-cl.md) | - |
| [Corelight_v3_http2_CL](tables/corelight-v3-http2-cl.md) 📖 | Connector | [1](tables/corelight-v3-http2-cl.md) | [1](tables/corelight-v3-http2-cl.md) | Analytics, Hunting, Workbooks |
| [Corelight_v3_http_agg_CL](tables/corelight-v3-http-agg-cl.md) 📖 | Connector | [1](tables/corelight-v3-http-agg-cl.md) | [1](tables/corelight-v3-http-agg-cl.md) | Analytics, Workbooks |
| [Corelight_v3_http_CL](tables/corelight-v3-http-cl.md) 📖 | Connector | [1](tables/corelight-v3-http-cl.md) | [1](tables/corelight-v3-http-cl.md) | Analytics, Hunting, Workbooks |
| [Corelight_v3_http_red_CL](tables/corelight-v3-http-red-cl.md) 📖 | Connector | [1](tables/corelight-v3-http-red-cl.md) | [1](tables/corelight-v3-http-red-cl.md) | Analytics, Hunting, Workbooks |
| [Corelight_v3_icmp_specific_tunnels_CL](tables/corelight-v3-icmp-specific-tunnels-cl.md) 📖 | Connector | [1](tables/corelight-v3-icmp-specific-tunnels-cl.md) | [1](tables/corelight-v3-icmp-specific-tunnels-cl.md) | Workbooks |
| [Corelight_v3_intel_CL](tables/corelight-v3-intel-cl.md) 📖 | Connector | [1](tables/corelight-v3-intel-cl.md) | [1](tables/corelight-v3-intel-cl.md) | Workbooks |
| [Corelight_v3_ipsec_CL](tables/corelight-v3-ipsec-cl.md) 📖 | Connector | [1](tables/corelight-v3-ipsec-cl.md) | [1](tables/corelight-v3-ipsec-cl.md) | Workbooks |
| [Corelight_v3_irc_CL](tables/corelight-v3-irc-cl.md) 📖 | Connector | [1](tables/corelight-v3-irc-cl.md) | [1](tables/corelight-v3-irc-cl.md) | Workbooks |
| [Corelight_v3_iso_cotp_CL](tables/corelight-v3-iso-cotp-cl.md) 📖 | Connector | [1](tables/corelight-v3-iso-cotp-cl.md) | [1](tables/corelight-v3-iso-cotp-cl.md) | Workbooks |
| [Corelight_v3_kerberos_CL](tables/corelight-v3-kerberos-cl.md) 📖 | Connector | [1](tables/corelight-v3-kerberos-cl.md) | [1](tables/corelight-v3-kerberos-cl.md) | Workbooks |
| [Corelight_v3_known_certs_CL](tables/corelight-v3-known-certs-cl.md) 📖 | Connector | [1](tables/corelight-v3-known-certs-cl.md) | [1](tables/corelight-v3-known-certs-cl.md) | Workbooks |
| [Corelight_v3_known_devices_CL](tables/corelight-v3-known-devices-cl.md) 📖 | Connector | [1](tables/corelight-v3-known-devices-cl.md) | [1](tables/corelight-v3-known-devices-cl.md) | Workbooks |
| [Corelight_v3_known_domains_CL](tables/corelight-v3-known-domains-cl.md) 📖 | Connector | [1](tables/corelight-v3-known-domains-cl.md) | [1](tables/corelight-v3-known-domains-cl.md) | Workbooks |
| [Corelight_v3_known_hosts_CL](tables/corelight-v3-known-hosts-cl.md) 📖 | Connector | [1](tables/corelight-v3-known-hosts-cl.md) | [1](tables/corelight-v3-known-hosts-cl.md) | Workbooks |
| [Corelight_v3_known_names_CL](tables/corelight-v3-known-names-cl.md) 📖 | Connector | [1](tables/corelight-v3-known-names-cl.md) | [1](tables/corelight-v3-known-names-cl.md) | Workbooks |
| [Corelight_v3_known_remotes_CL](tables/corelight-v3-known-remotes-cl.md) 📖 | Connector | [1](tables/corelight-v3-known-remotes-cl.md) | [1](tables/corelight-v3-known-remotes-cl.md) | Workbooks |
| [Corelight_v3_known_services_CL](tables/corelight-v3-known-services-cl.md) 📖 | Connector | [1](tables/corelight-v3-known-services-cl.md) | [1](tables/corelight-v3-known-services-cl.md) | Workbooks |
| [Corelight_v3_known_users_CL](tables/corelight-v3-known-users-cl.md) 📖 | Connector | [1](tables/corelight-v3-known-users-cl.md) | [1](tables/corelight-v3-known-users-cl.md) | Workbooks |
| [Corelight_v3_ldap_CL](tables/corelight-v3-ldap-cl.md) 📖 | Connector | [1](tables/corelight-v3-ldap-cl.md) | [1](tables/corelight-v3-ldap-cl.md) | - |
| [Corelight_v3_ldap_search_CL](tables/corelight-v3-ldap-search-cl.md) 📖 | Connector | [1](tables/corelight-v3-ldap-search-cl.md) | [1](tables/corelight-v3-ldap-search-cl.md) | - |
| [Corelight_v3_loaded_scripts_CL](tables/corelight-v3-loaded-scripts-cl.md) 📖 | Connector | [1](tables/corelight-v3-loaded-scripts-cl.md) | [1](tables/corelight-v3-loaded-scripts-cl.md) | - |
| [Corelight_v3_local_subnets_CL](tables/corelight-v3-local-subnets-cl.md) 📖 | Connector | [1](tables/corelight-v3-local-subnets-cl.md) | [1](tables/corelight-v3-local-subnets-cl.md) | Workbooks |
| [Corelight_v3_local_subnets_dj_CL](tables/corelight-v3-local-subnets-dj-cl.md) 📖 | Connector | [1](tables/corelight-v3-local-subnets-dj-cl.md) | [1](tables/corelight-v3-local-subnets-dj-cl.md) | Workbooks |
| [Corelight_v3_local_subnets_graphs_CL](tables/corelight-v3-local-subnets-graphs-cl.md) 📖 | Connector | [1](tables/corelight-v3-local-subnets-graphs-cl.md) | [1](tables/corelight-v3-local-subnets-graphs-cl.md) | Workbooks |
| [Corelight_v3_local_subnets_neighbor_CL](tables/corelight-v3-local-subnets-neighbor-cl.md) 📖 | Connector | [1](tables/corelight-v3-local-subnets-neighbor-cl.md) | [1](tables/corelight-v3-local-subnets-neighbor-cl.md) | - |
| [Corelight_v3_log4shell_CL](tables/corelight-v3-log4shell-cl.md) 📖 | Connector | [1](tables/corelight-v3-log4shell-cl.md) | [1](tables/corelight-v3-log4shell-cl.md) | Workbooks |
| [Corelight_v3_logschema_CL](tables/corelight-v3-logschema-cl.md) 📖 | Connector | [1](tables/corelight-v3-logschema-cl.md) | [1](tables/corelight-v3-logschema-cl.md) | - |
| [Corelight_v3_ml_results_CL](tables/corelight-v3-ml-results-cl.md) 📖 | Connector | [1](tables/corelight-v3-ml-results-cl.md) | [1](tables/corelight-v3-ml-results-cl.md) | Workbooks |
| [Corelight_v3_modbus_CL](tables/corelight-v3-modbus-cl.md) 📖 | Connector | [1](tables/corelight-v3-modbus-cl.md) | [1](tables/corelight-v3-modbus-cl.md) | Workbooks |
| [Corelight_v3_modbus_detailed_CL](tables/corelight-v3-modbus-detailed-cl.md) 📖 | Connector | [1](tables/corelight-v3-modbus-detailed-cl.md) | [1](tables/corelight-v3-modbus-detailed-cl.md) | - |
| [Corelight_v3_modbus_mask_write_register_CL](tables/corelight-v3-modbus-mask-write-register-cl.md) 📖 | Connector | [1](tables/corelight-v3-modbus-mask-write-register-cl.md) | [1](tables/corelight-v3-modbus-mask-write-register-cl.md) | - |
| [Corelight_v3_modbus_read_device_identificatio_CL](tables/corelight-v3-modbus-read-device-identificatio-cl.md) 📖 | Connector | [1](tables/corelight-v3-modbus-read-device-identificatio-cl.md) | [1](tables/corelight-v3-modbus-read-device-identificatio-cl.md) | - |
| [Corelight_v3_modbus_read_write_multiple_regis_CL](tables/corelight-v3-modbus-read-write-multiple-regis-cl.md) 📖 | Connector | [1](tables/corelight-v3-modbus-read-write-multiple-regis-cl.md) | [1](tables/corelight-v3-modbus-read-write-multiple-regis-cl.md) | - |
| [Corelight_v3_mqtt_connect_CL](tables/corelight-v3-mqtt-connect-cl.md) 📖 | Connector | [1](tables/corelight-v3-mqtt-connect-cl.md) | [1](tables/corelight-v3-mqtt-connect-cl.md) | Workbooks |
| [Corelight_v3_mqtt_publish_CL](tables/corelight-v3-mqtt-publish-cl.md) 📖 | Connector | [1](tables/corelight-v3-mqtt-publish-cl.md) | [1](tables/corelight-v3-mqtt-publish-cl.md) | Workbooks |
| [Corelight_v3_mqtt_subscribe_CL](tables/corelight-v3-mqtt-subscribe-cl.md) 📖 | Connector | [1](tables/corelight-v3-mqtt-subscribe-cl.md) | [1](tables/corelight-v3-mqtt-subscribe-cl.md) | Workbooks |
| [Corelight_v3_mysql_CL](tables/corelight-v3-mysql-cl.md) 📖 | Connector | [1](tables/corelight-v3-mysql-cl.md) | [1](tables/corelight-v3-mysql-cl.md) | Workbooks |
| [Corelight_v3_net_perf_CL](tables/corelight-v3-net-perf-cl.md) 📖 | Connector | [1](tables/corelight-v3-net-perf-cl.md) | [1](tables/corelight-v3-net-perf-cl.md) | Workbooks |
| [Corelight_v3_netcontrol_CL](tables/corelight-v3-netcontrol-cl.md) 📖 | Connector | [1](tables/corelight-v3-netcontrol-cl.md) | [1](tables/corelight-v3-netcontrol-cl.md) | - |
| [Corelight_v3_netcontrol_drop_CL](tables/corelight-v3-netcontrol-drop-cl.md) 📖 | Connector | [1](tables/corelight-v3-netcontrol-drop-cl.md) | [1](tables/corelight-v3-netcontrol-drop-cl.md) | - |
| [Corelight_v3_netcontrol_shunt_CL](tables/corelight-v3-netcontrol-shunt-cl.md) 📖 | Connector | [1](tables/corelight-v3-netcontrol-shunt-cl.md) | [1](tables/corelight-v3-netcontrol-shunt-cl.md) | - |
| [Corelight_v3_notice_alarm_CL](tables/corelight-v3-notice-alarm-cl.md) 📖 | Connector | [1](tables/corelight-v3-notice-alarm-cl.md) | [1](tables/corelight-v3-notice-alarm-cl.md) | - |
| [Corelight_v3_notice_CL](tables/corelight-v3-notice-cl.md) 📖 | Connector | [1](tables/corelight-v3-notice-cl.md) | [1](tables/corelight-v3-notice-cl.md) | Workbooks |
| [Corelight_v3_ntlm_CL](tables/corelight-v3-ntlm-cl.md) 📖 | Connector | [1](tables/corelight-v3-ntlm-cl.md) | [1](tables/corelight-v3-ntlm-cl.md) | Workbooks |
| [Corelight_v3_ntp_CL](tables/corelight-v3-ntp-cl.md) 📖 | Connector | [1](tables/corelight-v3-ntp-cl.md) | [1](tables/corelight-v3-ntp-cl.md) | Workbooks |
| [Corelight_v3_ocsp_CL](tables/corelight-v3-ocsp-cl.md) 📖 | Connector | [1](tables/corelight-v3-ocsp-cl.md) | [1](tables/corelight-v3-ocsp-cl.md) | Workbooks |
| [Corelight_v3_opcua_bef_attr_operand_bpaths_CL](tables/corelight-v3-opcua-bef-attr-operand-bpaths-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-bef-attr-operand-bpaths-cl.md) | [1](tables/corelight-v3-opcua-bef-attr-operand-bpaths-cl.md) | - |
| [Corelight_v3_opcua_bef_smpl_attr_bpaths_CL](tables/corelight-v3-opcua-bef-smpl-attr-bpaths-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-bef-smpl-attr-bpaths-cl.md) | [1](tables/corelight-v3-opcua-bef-smpl-attr-bpaths-cl.md) | - |
| [Corelight_v3_opcua_bef_where_clause_CL](tables/corelight-v3-opcua-bef-where-clause-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-bef-where-clause-cl.md) | [1](tables/corelight-v3-opcua-bef-where-clause-cl.md) | - |
| [Corelight_v3_opcua_bef_where_clause_elements_CL](tables/corelight-v3-opcua-bef-where-clause-elements-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-bef-where-clause-elements-cl.md) | [1](tables/corelight-v3-opcua-bef-where-clause-elements-cl.md) | - |
| [Corelight_v3_opcua_binary_activate_session_CL](tables/corelight-v3-opcua-binary-activate-session-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-activate-session-cl.md) | [1](tables/corelight-v3-opcua-binary-activate-session-cl.md) | - |
| [Corelight_v3_opcua_binary_activate_session_cl_CL](tables/corelight-v3-opcua-binary-activate-session-cl-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-activate-session-cl-cl.md) | [1](tables/corelight-v3-opcua-binary-activate-session-cl-cl.md) | - |
| [Corelight_v3_opcua_binary_activate_session_lo_CL](tables/corelight-v3-opcua-binary-activate-session-lo-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-activate-session-lo-cl.md) | [1](tables/corelight-v3-opcua-binary-activate-session-lo-cl.md) | - |
| [Corelight_v3_opcua_binary_aggregate_filter_CL](tables/corelight-v3-opcua-binary-aggregate-filter-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-aggregate-filter-cl.md) | [1](tables/corelight-v3-opcua-binary-aggregate-filter-cl.md) | - |
| [Corelight_v3_opcua_binary_browse_CL](tables/corelight-v3-opcua-binary-browse-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-browse-cl.md) | [1](tables/corelight-v3-opcua-binary-browse-cl.md) | - |
| [Corelight_v3_opcua_binary_browse_description_CL](tables/corelight-v3-opcua-binary-browse-description-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-browse-description-cl.md) | [1](tables/corelight-v3-opcua-binary-browse-description-cl.md) | - |
| [Corelight_v3_opcua_binary_browse_request_cont_CL](tables/corelight-v3-opcua-binary-browse-request-cont-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-browse-request-cont-cl.md) | [1](tables/corelight-v3-opcua-binary-browse-request-cont-cl.md) | - |
| [Corelight_v3_opcua_binary_browse_response_ref_CL](tables/corelight-v3-opcua-binary-browse-response-ref-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-browse-response-ref-cl.md) | [1](tables/corelight-v3-opcua-binary-browse-response-ref-cl.md) | - |
| [Corelight_v3_opcua_binary_browse_result_CL](tables/corelight-v3-opcua-binary-browse-result-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-browse-result-cl.md) | [1](tables/corelight-v3-opcua-binary-browse-result-cl.md) | - |
| [Corelight_v3_opcua_binary_CL](tables/corelight-v3-opcua-binary-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-cl.md) | [1](tables/corelight-v3-opcua-binary-cl.md) | - |
| [Corelight_v3_opcua_binary_close_session_CL](tables/corelight-v3-opcua-binary-close-session-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-close-session-cl.md) | [1](tables/corelight-v3-opcua-binary-close-session-cl.md) | - |
| [Corelight_v3_opcua_binary_cm_create_item_CL](tables/corelight-v3-opcua-binary-cm-create-item-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-cm-create-item-cl.md) | [1](tables/corelight-v3-opcua-binary-cm-create-item-cl.md) | - |
| [Corelight_v3_opcua_binary_cm_items_CL](tables/corelight-v3-opcua-binary-cm-items-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-cm-items-cl.md) | [1](tables/corelight-v3-opcua-binary-cm-items-cl.md) | - |
| [Corelight_v3_opcua_binary_create_session_CL](tables/corelight-v3-opcua-binary-create-session-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-create-session-cl.md) | [1](tables/corelight-v3-opcua-binary-create-session-cl.md) | - |
| [Corelight_v3_opcua_binary_create_session_disc_CL](tables/corelight-v3-opcua-binary-create-session-disc-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-create-session-disc-cl.md) | [1](tables/corelight-v3-opcua-binary-create-session-disc-cl.md) | - |
| [Corelight_v3_opcua_binary_create_session_endp_CL](tables/corelight-v3-opcua-binary-create-session-endp-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-create-session-endp-cl.md) | [1](tables/corelight-v3-opcua-binary-create-session-endp-cl.md) | - |
| [Corelight_v3_opcua_binary_create_session_user_CL](tables/corelight-v3-opcua-binary-create-session-user-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-create-session-user-cl.md) | [1](tables/corelight-v3-opcua-binary-create-session-user-cl.md) | - |
| [Corelight_v3_opcua_binary_create_subscription_CL](tables/corelight-v3-opcua-binary-create-subscription-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-create-subscription-cl.md) | [1](tables/corelight-v3-opcua-binary-create-subscription-cl.md) | - |
| [Corelight_v3_opcua_binary_data_change_filter_CL](tables/corelight-v3-opcua-binary-data-change-filter-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-data-change-filter-cl.md) | [1](tables/corelight-v3-opcua-binary-data-change-filter-cl.md) | - |
| [Corelight_v3_opcua_binary_diag_info_detail_CL](tables/corelight-v3-opcua-binary-diag-info-detail-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-diag-info-detail-cl.md) | [1](tables/corelight-v3-opcua-binary-diag-info-detail-cl.md) | - |
| [Corelight_v3_opcua_binary_event_filter_attrib_CL](tables/corelight-v3-opcua-binary-event-filter-attrib-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-event-filter-attrib-cl.md) | [1](tables/corelight-v3-opcua-binary-event-filter-attrib-cl.md) | - |
| [Corelight_v3_opcua_binary_event_filter_CL](tables/corelight-v3-opcua-binary-event-filter-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-event-filter-cl.md) | [1](tables/corelight-v3-opcua-binary-event-filter-cl.md) | - |
| [Corelight_v3_opcua_binary_event_filter_elemen_CL](tables/corelight-v3-opcua-binary-event-filter-elemen-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-event-filter-elemen-cl.md) | [1](tables/corelight-v3-opcua-binary-event-filter-elemen-cl.md) | - |
| [Corelight_v3_opcua_binary_event_filter_litera_CL](tables/corelight-v3-opcua-binary-event-filter-litera-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-event-filter-litera-cl.md) | [1](tables/corelight-v3-opcua-binary-event-filter-litera-cl.md) | - |
| [Corelight_v3_opcua_binary_event_filter_select_CL](tables/corelight-v3-opcua-binary-event-filter-select-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-event-filter-select-cl.md) | [1](tables/corelight-v3-opcua-binary-event-filter-select-cl.md) | - |
| [Corelight_v3_opcua_binary_event_filter_simple_CL](tables/corelight-v3-opcua-binary-event-filter-simple-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-event-filter-simple-cl.md) | [1](tables/corelight-v3-opcua-binary-event-filter-simple-cl.md) | - |
| [Corelight_v3_opcua_binary_get_endpoints_CL](tables/corelight-v3-opcua-binary-get-endpoints-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-get-endpoints-cl.md) | [1](tables/corelight-v3-opcua-binary-get-endpoints-cl.md) | - |
| [Corelight_v3_opcua_binary_get_endpoints_descr_CL](tables/corelight-v3-opcua-binary-get-endpoints-descr-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-get-endpoints-descr-cl.md) | [1](tables/corelight-v3-opcua-binary-get-endpoints-descr-cl.md) | - |
| [Corelight_v3_opcua_binary_get_endpoints_disco_CL](tables/corelight-v3-opcua-binary-get-endpoints-disco-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-get-endpoints-disco-cl.md) | [1](tables/corelight-v3-opcua-binary-get-endpoints-disco-cl.md) | - |
| [Corelight_v3_opcua_binary_get_endpoints_local_CL](tables/corelight-v3-opcua-binary-get-endpoints-local-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-get-endpoints-local-cl.md) | [1](tables/corelight-v3-opcua-binary-get-endpoints-local-cl.md) | - |
| [Corelight_v3_opcua_binary_get_endpoints_profi_CL](tables/corelight-v3-opcua-binary-get-endpoints-profi-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-get-endpoints-profi-cl.md) | [1](tables/corelight-v3-opcua-binary-get-endpoints-profi-cl.md) | - |
| [Corelight_v3_opcua_binary_get_endpoints_user_CL](tables/corelight-v3-opcua-binary-get-endpoints-user-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-get-endpoints-user-cl.md) | [1](tables/corelight-v3-opcua-binary-get-endpoints-user-cl.md) | - |
| [Corelight_v3_opcua_binary_opensecure_channel_CL](tables/corelight-v3-opcua-binary-opensecure-channel-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-opensecure-channel-cl.md) | [1](tables/corelight-v3-opcua-binary-opensecure-channel-cl.md) | - |
| [Corelight_v3_opcua_binary_read_CL](tables/corelight-v3-opcua-binary-read-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-read-cl.md) | [1](tables/corelight-v3-opcua-binary-read-cl.md) | - |
| [Corelight_v3_opcua_binary_read_nodes_to_read_CL](tables/corelight-v3-opcua-binary-read-nodes-to-read-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-read-nodes-to-read-cl.md) | [1](tables/corelight-v3-opcua-binary-read-nodes-to-read-cl.md) | - |
| [Corelight_v3_opcua_binary_read_results_CL](tables/corelight-v3-opcua-binary-read-results-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-read-results-cl.md) | [1](tables/corelight-v3-opcua-binary-read-results-cl.md) | - |
| [Corelight_v3_opcua_binary_status_code_detail_CL](tables/corelight-v3-opcua-binary-status-code-detail-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-status-code-detail-cl.md) | [1](tables/corelight-v3-opcua-binary-status-code-detail-cl.md) | - |
| [Corelight_v3_opcua_binary_variant_array_dims_CL](tables/corelight-v3-opcua-binary-variant-array-dims-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-variant-array-dims-cl.md) | [1](tables/corelight-v3-opcua-binary-variant-array-dims-cl.md) | - |
| [Corelight_v3_opcua_binary_variant_data_CL](tables/corelight-v3-opcua-binary-variant-data-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-variant-data-cl.md) | [1](tables/corelight-v3-opcua-binary-variant-data-cl.md) | - |
| [Corelight_v3_opcua_binary_variant_data_value_CL](tables/corelight-v3-opcua-binary-variant-data-value-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-variant-data-value-cl.md) | [1](tables/corelight-v3-opcua-binary-variant-data-value-cl.md) | - |
| [Corelight_v3_opcua_binary_variant_extension_o_CL](tables/corelight-v3-opcua-binary-variant-extension-o-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-variant-extension-o-cl.md) | [1](tables/corelight-v3-opcua-binary-variant-extension-o-cl.md) | - |
| [Corelight_v3_opcua_binary_variant_metadata_CL](tables/corelight-v3-opcua-binary-variant-metadata-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-variant-metadata-cl.md) | [1](tables/corelight-v3-opcua-binary-variant-metadata-cl.md) | - |
| [Corelight_v3_opcua_binary_write_CL](tables/corelight-v3-opcua-binary-write-cl.md) 📖 | Connector | [1](tables/corelight-v3-opcua-binary-write-cl.md) | [1](tables/corelight-v3-opcua-binary-write-cl.md) | - |
| [Corelight_v3_openflow_CL](tables/corelight-v3-openflow-cl.md) 📖 | Connector | [1](tables/corelight-v3-openflow-cl.md) | [1](tables/corelight-v3-openflow-cl.md) | Workbooks |
| [Corelight_v3_packet_filter_CL](tables/corelight-v3-packet-filter-cl.md) 📖 | Connector | [1](tables/corelight-v3-packet-filter-cl.md) | [1](tables/corelight-v3-packet-filter-cl.md) | Workbooks |
| [Corelight_v3_pe_CL](tables/corelight-v3-pe-cl.md) 📖 | Connector | [1](tables/corelight-v3-pe-cl.md) | [1](tables/corelight-v3-pe-cl.md) | Workbooks |
| [Corelight_v3_postgresql_CL](tables/corelight-v3-postgresql-cl.md) 📖 | Connector | [1](tables/corelight-v3-postgresql-cl.md) | [1](tables/corelight-v3-postgresql-cl.md) | - |
| [Corelight_v3_print_CL](tables/corelight-v3-print-cl.md) 📖 | Connector | [1](tables/corelight-v3-print-cl.md) | [1](tables/corelight-v3-print-cl.md) | - |
| [Corelight_v3_profinet_CL](tables/corelight-v3-profinet-cl.md) 📖 | Connector | [1](tables/corelight-v3-profinet-cl.md) | [1](tables/corelight-v3-profinet-cl.md) | Workbooks |
| [Corelight_v3_profinet_dce_rpc_CL](tables/corelight-v3-profinet-dce-rpc-cl.md) 📖 | Connector | [1](tables/corelight-v3-profinet-dce-rpc-cl.md) | [1](tables/corelight-v3-profinet-dce-rpc-cl.md) | Workbooks |
| [Corelight_v3_profinet_debug_CL](tables/corelight-v3-profinet-debug-cl.md) 📖 | Connector | [1](tables/corelight-v3-profinet-debug-cl.md) | [1](tables/corelight-v3-profinet-debug-cl.md) | Workbooks |
| [Corelight_v3_quic_CL](tables/corelight-v3-quic-cl.md) 📖 | Connector | [1](tables/corelight-v3-quic-cl.md) | [1](tables/corelight-v3-quic-cl.md) | - |
| [Corelight_v3_radius_CL](tables/corelight-v3-radius-cl.md) 📖 | Connector | [1](tables/corelight-v3-radius-cl.md) | [1](tables/corelight-v3-radius-cl.md) | Workbooks |
| [Corelight_v3_rdp_CL](tables/corelight-v3-rdp-cl.md) 📖 | Connector | [1](tables/corelight-v3-rdp-cl.md) | [1](tables/corelight-v3-rdp-cl.md) | Workbooks |
| [Corelight_v3_redis_CL](tables/corelight-v3-redis-cl.md) 📖 | Connector | [1](tables/corelight-v3-redis-cl.md) | [1](tables/corelight-v3-redis-cl.md) | - |
| [Corelight_v3_reporter_CL](tables/corelight-v3-reporter-cl.md) 📖 | Connector | [1](tables/corelight-v3-reporter-cl.md) | [1](tables/corelight-v3-reporter-cl.md) | Workbooks |
| [Corelight_v3_rfb_CL](tables/corelight-v3-rfb-cl.md) 📖 | Connector | [1](tables/corelight-v3-rfb-cl.md) | [1](tables/corelight-v3-rfb-cl.md) | Workbooks |
| [Corelight_v3_s7comm_CL](tables/corelight-v3-s7comm-cl.md) 📖 | Connector | [1](tables/corelight-v3-s7comm-cl.md) | [1](tables/corelight-v3-s7comm-cl.md) | Workbooks |
| [Corelight_v3_s7comm_known_devices_CL](tables/corelight-v3-s7comm-known-devices-cl.md) 📖 | Connector | [1](tables/corelight-v3-s7comm-known-devices-cl.md) | [1](tables/corelight-v3-s7comm-known-devices-cl.md) | - |
| [Corelight_v3_s7comm_plus_CL](tables/corelight-v3-s7comm-plus-cl.md) 📖 | Connector | [1](tables/corelight-v3-s7comm-plus-cl.md) | [1](tables/corelight-v3-s7comm-plus-cl.md) | - |
| [Corelight_v3_s7comm_read_szl_CL](tables/corelight-v3-s7comm-read-szl-cl.md) 📖 | Connector | [1](tables/corelight-v3-s7comm-read-szl-cl.md) | [1](tables/corelight-v3-s7comm-read-szl-cl.md) | - |
| [Corelight_v3_s7comm_upload_download_CL](tables/corelight-v3-s7comm-upload-download-cl.md) 📖 | Connector | [1](tables/corelight-v3-s7comm-upload-download-cl.md) | [1](tables/corelight-v3-s7comm-upload-download-cl.md) | - |
| [Corelight_v3_signatures_CL](tables/corelight-v3-signatures-cl.md) 📖 | Connector | [1](tables/corelight-v3-signatures-cl.md) | [1](tables/corelight-v3-signatures-cl.md) | Workbooks |
| [Corelight_v3_sip_CL](tables/corelight-v3-sip-cl.md) 📖 | Connector | [1](tables/corelight-v3-sip-cl.md) | [1](tables/corelight-v3-sip-cl.md) | Workbooks |
| [Corelight_v3_smartpcap_CL](tables/corelight-v3-smartpcap-cl.md) 📖 | Connector | [1](tables/corelight-v3-smartpcap-cl.md) | [1](tables/corelight-v3-smartpcap-cl.md) | Workbooks |
| [Corelight_v3_smartpcap_stats_CL](tables/corelight-v3-smartpcap-stats-cl.md) 📖 | Connector | [1](tables/corelight-v3-smartpcap-stats-cl.md) | [1](tables/corelight-v3-smartpcap-stats-cl.md) | Workbooks |
| [Corelight_v3_smb_activity_CL](tables/corelight-v3-smb-activity-cl.md) 📖 | Connector | [1](tables/corelight-v3-smb-activity-cl.md) | [1](tables/corelight-v3-smb-activity-cl.md) | - |
| [Corelight_v3_smb_details_CL](tables/corelight-v3-smb-details-cl.md) 📖 | Connector | [1](tables/corelight-v3-smb-details-cl.md) | [1](tables/corelight-v3-smb-details-cl.md) | - |
| [Corelight_v3_smb_files_CL](tables/corelight-v3-smb-files-cl.md) 📖 | Connector | [1](tables/corelight-v3-smb-files-cl.md) | [1](tables/corelight-v3-smb-files-cl.md) | Workbooks |
| [Corelight_v3_smb_mapping_CL](tables/corelight-v3-smb-mapping-cl.md) 📖 | Connector | [1](tables/corelight-v3-smb-mapping-cl.md) | [1](tables/corelight-v3-smb-mapping-cl.md) | Hunting, Workbooks |
| [Corelight_v3_smb_sessions_CL](tables/corelight-v3-smb-sessions-cl.md) 📖 | Connector | [1](tables/corelight-v3-smb-sessions-cl.md) | [1](tables/corelight-v3-smb-sessions-cl.md) | - |
| [Corelight_v3_smtp_CL](tables/corelight-v3-smtp-cl.md) 📖 | Connector | [1](tables/corelight-v3-smtp-cl.md) | [1](tables/corelight-v3-smtp-cl.md) | Analytics, Hunting, Workbooks |
| [Corelight_v3_smtp_links_CL](tables/corelight-v3-smtp-links-cl.md) 📖 | Connector | [1](tables/corelight-v3-smtp-links-cl.md) | [1](tables/corelight-v3-smtp-links-cl.md) | Workbooks |
| [Corelight_v3_snmp_CL](tables/corelight-v3-snmp-cl.md) 📖 | Connector | [1](tables/corelight-v3-snmp-cl.md) | [1](tables/corelight-v3-snmp-cl.md) | Workbooks |
| [Corelight_v3_socks_CL](tables/corelight-v3-socks-cl.md) 📖 | Connector | [1](tables/corelight-v3-socks-cl.md) | [1](tables/corelight-v3-socks-cl.md) | Workbooks |
| [Corelight_v3_software_CL](tables/corelight-v3-software-cl.md) 📖 | Connector | [1](tables/corelight-v3-software-cl.md) | [1](tables/corelight-v3-software-cl.md) | Workbooks |
| [Corelight_v3_specific_dns_tunnels_CL](tables/corelight-v3-specific-dns-tunnels-cl.md) 📖 | Connector | [1](tables/corelight-v3-specific-dns-tunnels-cl.md) | [1](tables/corelight-v3-specific-dns-tunnels-cl.md) | Workbooks |
| [Corelight_v3_ssdp_CL](tables/corelight-v3-ssdp-cl.md) 📖 | Connector | [1](tables/corelight-v3-ssdp-cl.md) | [1](tables/corelight-v3-ssdp-cl.md) | - |
| [Corelight_v3_ssh_CL](tables/corelight-v3-ssh-cl.md) 📖 | Connector | [1](tables/corelight-v3-ssh-cl.md) | [1](tables/corelight-v3-ssh-cl.md) | Workbooks |
| [Corelight_v3_ssl_agg_CL](tables/corelight-v3-ssl-agg-cl.md) 📖 | Connector | [1](tables/corelight-v3-ssl-agg-cl.md) | [1](tables/corelight-v3-ssl-agg-cl.md) | Workbooks |
| [Corelight_v3_ssl_CL](tables/corelight-v3-ssl-cl.md) 📖 | Connector | [1](tables/corelight-v3-ssl-cl.md) | [1](tables/corelight-v3-ssl-cl.md) | Workbooks |
| [Corelight_v3_ssl_red_CL](tables/corelight-v3-ssl-red-cl.md) 📖 | Connector | [1](tables/corelight-v3-ssl-red-cl.md) | [1](tables/corelight-v3-ssl-red-cl.md) | Workbooks |
| [Corelight_v3_stats_CL](tables/corelight-v3-stats-cl.md) 📖 | Connector | [1](tables/corelight-v3-stats-cl.md) | [1](tables/corelight-v3-stats-cl.md) | Workbooks |
| [Corelight_v3_stepping_CL](tables/corelight-v3-stepping-cl.md) 📖 | Connector | [1](tables/corelight-v3-stepping-cl.md) | [1](tables/corelight-v3-stepping-cl.md) | Workbooks |
| [Corelight_v3_stun_CL](tables/corelight-v3-stun-cl.md) 📖 | Connector | [1](tables/corelight-v3-stun-cl.md) | [1](tables/corelight-v3-stun-cl.md) | Workbooks |
| [Corelight_v3_stun_nat_CL](tables/corelight-v3-stun-nat-cl.md) 📖 | Connector | [1](tables/corelight-v3-stun-nat-cl.md) | [1](tables/corelight-v3-stun-nat-cl.md) | Workbooks |
| [Corelight_v3_suricata_corelight_CL](tables/corelight-v3-suricata-corelight-cl.md) 📖 | Connector | [1](tables/corelight-v3-suricata-corelight-cl.md) | [1](tables/corelight-v3-suricata-corelight-cl.md) | Workbooks |
| [Corelight_v3_suricata_eve_CL](tables/corelight-v3-suricata-eve-cl.md) 📖 | Connector | [1](tables/corelight-v3-suricata-eve-cl.md) | [1](tables/corelight-v3-suricata-eve-cl.md) | Workbooks |
| [Corelight_v3_suricata_stats_CL](tables/corelight-v3-suricata-stats-cl.md) 📖 | Connector | [1](tables/corelight-v3-suricata-stats-cl.md) | [1](tables/corelight-v3-suricata-stats-cl.md) | Workbooks |
| [Corelight_v3_suricata_zeek_stats_CL](tables/corelight-v3-suricata-zeek-stats-cl.md) 📖 | Connector | [1](tables/corelight-v3-suricata-zeek-stats-cl.md) | [1](tables/corelight-v3-suricata-zeek-stats-cl.md) | Workbooks |
| [Corelight_v3_syslog_CL](tables/corelight-v3-syslog-cl.md) 📖 | Connector | [1](tables/corelight-v3-syslog-cl.md) | [1](tables/corelight-v3-syslog-cl.md) | Workbooks |
| [Corelight_v3_tds_CL](tables/corelight-v3-tds-cl.md) 📖 | Connector | [1](tables/corelight-v3-tds-cl.md) | [1](tables/corelight-v3-tds-cl.md) | Workbooks |
| [Corelight_v3_tds_rpc_CL](tables/corelight-v3-tds-rpc-cl.md) 📖 | Connector | [1](tables/corelight-v3-tds-rpc-cl.md) | [1](tables/corelight-v3-tds-rpc-cl.md) | Workbooks |
| [Corelight_v3_tds_sql_batch_CL](tables/corelight-v3-tds-sql-batch-cl.md) 📖 | Connector | [1](tables/corelight-v3-tds-sql-batch-cl.md) | [1](tables/corelight-v3-tds-sql-batch-cl.md) | Workbooks |
| [Corelight_v3_telemetry_CL](tables/corelight-v3-telemetry-cl.md) 📖 | Connector | [1](tables/corelight-v3-telemetry-cl.md) | [1](tables/corelight-v3-telemetry-cl.md) | - |
| [Corelight_v3_telnet_CL](tables/corelight-v3-telnet-cl.md) 📖 | Connector | [1](tables/corelight-v3-telnet-cl.md) | [1](tables/corelight-v3-telnet-cl.md) | - |
| [Corelight_v3_traceroute_CL](tables/corelight-v3-traceroute-cl.md) 📖 | Connector | [1](tables/corelight-v3-traceroute-cl.md) | [1](tables/corelight-v3-traceroute-cl.md) | Workbooks |
| [Corelight_v3_tunnel_CL](tables/corelight-v3-tunnel-cl.md) 📖 | Connector | [1](tables/corelight-v3-tunnel-cl.md) | [1](tables/corelight-v3-tunnel-cl.md) | Workbooks |
| [Corelight_v3_unknown_protocols_CL](tables/corelight-v3-unknown-protocols-cl.md) 📖 | Connector | [1](tables/corelight-v3-unknown-protocols-cl.md) | [1](tables/corelight-v3-unknown-protocols-cl.md) | - |
| [Corelight_v3_unknown_smartpcap_CL](tables/corelight-v3-unknown-smartpcap-cl.md) 📖 | Connector | [1](tables/corelight-v3-unknown-smartpcap-cl.md) | [1](tables/corelight-v3-unknown-smartpcap-cl.md) | Workbooks |
| [Corelight_v3_util_stats_CL](tables/corelight-v3-util-stats-cl.md) 📖 | Connector | [1](tables/corelight-v3-util-stats-cl.md) | [1](tables/corelight-v3-util-stats-cl.md) | Workbooks |
| [Corelight_v3_vpn_CL](tables/corelight-v3-vpn-cl.md) 📖 | Connector | [1](tables/corelight-v3-vpn-cl.md) | [1](tables/corelight-v3-vpn-cl.md) | Workbooks |
| [Corelight_v3_websocket_CL](tables/corelight-v3-websocket-cl.md) 📖 | Connector | [1](tables/corelight-v3-websocket-cl.md) | [1](tables/corelight-v3-websocket-cl.md) | - |
| [Corelight_v3_weird_agg_CL](tables/corelight-v3-weird-agg-cl.md) 📖 | Connector | [1](tables/corelight-v3-weird-agg-cl.md) | [1](tables/corelight-v3-weird-agg-cl.md) | - |
| [Corelight_v3_weird_CL](tables/corelight-v3-weird-cl.md) 📖 | Connector | [1](tables/corelight-v3-weird-cl.md) | [1](tables/corelight-v3-weird-cl.md) | Workbooks |
| [Corelight_v3_weird_red_CL](tables/corelight-v3-weird-red-cl.md) 📖 | Connector | [1](tables/corelight-v3-weird-red-cl.md) | [1](tables/corelight-v3-weird-red-cl.md) | Workbooks |
| [Corelight_v3_weird_stats_CL](tables/corelight-v3-weird-stats-cl.md) 📖 | Connector | [1](tables/corelight-v3-weird-stats-cl.md) | [1](tables/corelight-v3-weird-stats-cl.md) | Workbooks |
| [Corelight_v3_wireguard_CL](tables/corelight-v3-wireguard-cl.md) 📖 | Connector | [1](tables/corelight-v3-wireguard-cl.md) | [1](tables/corelight-v3-wireguard-cl.md) | Workbooks |
| [Corelight_v3_x509_CL](tables/corelight-v3-x509-cl.md) 📖 | Connector | [1](tables/corelight-v3-x509-cl.md) | [1](tables/corelight-v3-x509-cl.md) | Workbooks |
| [Corelight_v3_x509_red_CL](tables/corelight-v3-x509-red-cl.md) 📖 | Connector | [1](tables/corelight-v3-x509-red-cl.md) | [1](tables/corelight-v3-x509-red-cl.md) | Workbooks |
| [Corelight_v3_yara_corelight_CL](tables/corelight-v3-yara-corelight-cl.md) 📖 | Connector | [1](tables/corelight-v3-yara-corelight-cl.md) | [1](tables/corelight-v3-yara-corelight-cl.md) | Workbooks |
| [Corelight_v3_yara_error_corelight_CL](tables/corelight-v3-yara-error-corelight-cl.md) 📖 | Connector | [1](tables/corelight-v3-yara-error-corelight-cl.md) | [1](tables/corelight-v3-yara-error-corelight-cl.md) | - |
| [Corelight_v3_zeek_doctor_CL](tables/corelight-v3-zeek-doctor-cl.md) 📖 | Connector | [1](tables/corelight-v3-zeek-doctor-cl.md) | [1](tables/corelight-v3-zeek-doctor-cl.md) | Workbooks |
| [CortexXDR_Incidents_CL](tables/cortexxdr-incidents-cl.md) 📖 🔶 | Content | [1](tables/cortexxdr-incidents-cl.md) | - | Analytics |
| [CortexXpanseAlerts_CL](tables/cortexxpansealerts-cl.md) 📖 | Connector | [1](tables/cortexxpansealerts-cl.md) | [1](tables/cortexxpansealerts-cl.md) | - |
| [CriblAccess_CL](tables/criblaccess-cl.md) 📖 🔶 | Connector | [1](tables/criblaccess-cl.md) | [1](tables/criblaccess-cl.md) | Workbooks |
| [CriblAudit_CL](tables/criblaudit-cl.md) 📖 🔶 | Connector | [1](tables/criblaudit-cl.md) | [1](tables/criblaudit-cl.md) | Workbooks |
| [CriblInternal_CL](tables/criblinternal-cl.md) 📖 🔶 | Connector | [1](tables/criblinternal-cl.md) | [1](tables/criblinternal-cl.md) | Workbooks |
| [CriblUIAccess_CL](tables/cribluiaccess-cl.md) 📖 🔶 | Connector | [1](tables/cribluiaccess-cl.md) | [1](tables/cribluiaccess-cl.md) | Workbooks |
| [CrowdStrike_Additional_Events_CL](tables/crowdstrike-additional-events-cl.md) 📖 | Connector | [1](tables/crowdstrike-additional-events-cl.md) | [2](tables/crowdstrike-additional-events-cl.md) | - |
| [Crowdstrike_Alerts_CL](tables/crowdstrike-alerts-cl.md) | Content | [1](tables/crowdstrike-alerts-cl.md) | - | Playbooks |
| [CrowdStrike_Audit_Events_CL](tables/crowdstrike-audit-events-cl.md) 📖 | Connector | [1](tables/crowdstrike-audit-events-cl.md) | [1](tables/crowdstrike-audit-events-cl.md) | - |
| [CrowdStrike_Auth_Events_CL](tables/crowdstrike-auth-events-cl.md) 📖 | Connector | [1](tables/crowdstrike-auth-events-cl.md) | [1](tables/crowdstrike-auth-events-cl.md) | - |
| [CrowdStrike_DNS_Events_CL](tables/crowdstrike-dns-events-cl.md) 📖 | Connector | [1](tables/crowdstrike-dns-events-cl.md) | [1](tables/crowdstrike-dns-events-cl.md) | - |
| [CrowdStrike_File_Events_CL](tables/crowdstrike-file-events-cl.md) 📖 | Connector | [1](tables/crowdstrike-file-events-cl.md) | [1](tables/crowdstrike-file-events-cl.md) | - |
| [CrowdStrike_Network_Events_CL](tables/crowdstrike-network-events-cl.md) 📖 | Connector | [1](tables/crowdstrike-network-events-cl.md) | [1](tables/crowdstrike-network-events-cl.md) | - |
| [CrowdStrike_Process_Events_CL](tables/crowdstrike-process-events-cl.md) 📖 | Connector | [1](tables/crowdstrike-process-events-cl.md) | [1](tables/crowdstrike-process-events-cl.md) | - |
| [CrowdStrike_Registry_Events_CL](tables/crowdstrike-registry-events-cl.md) 📖 | Connector | [1](tables/crowdstrike-registry-events-cl.md) | [1](tables/crowdstrike-registry-events-cl.md) | - |
| [CrowdStrike_Secondary_Data_CL](tables/crowdstrike-secondary-data-cl.md) 📖 | Connector | [1](tables/crowdstrike-secondary-data-cl.md) | [2](tables/crowdstrike-secondary-data-cl.md) | - |
| [CrowdStrike_User_Events_CL](tables/crowdstrike-user-events-cl.md) 📖 | Connector | [1](tables/crowdstrike-user-events-cl.md) | [1](tables/crowdstrike-user-events-cl.md) | - |
| [CrowdStrikeAlerts](tables/crowdstrikealerts.md) 📖 | Docs | - | - | - |
| [CrowdStrikeAlertsV2_CL](tables/crowdstrikealertsv2-cl.md) 📖 | Connector | [1](tables/crowdstrikealertsv2-cl.md) | [1](tables/crowdstrikealertsv2-cl.md) | - |
| [CrowdStrikeAuditEvents](tables/crowdstrikeauditevents.md) 📖 | Docs | - | - | - |
| [CrowdStrikeCases](tables/crowdstrikecases.md) 📖 | Docs | - | - | - |
| [CrowdStrikeCasesV2_CL](tables/crowdstrikecasesv2-cl.md) 📖 | Connector | [1](tables/crowdstrikecasesv2-cl.md) | [1](tables/crowdstrikecasesv2-cl.md) | - |
| [CrowdStrikeDetections](tables/crowdstrikedetections.md) 📖 | Docs | - | - | - |
| [CrowdStrikeDetectionsV2_CL](tables/crowdstrikedetectionsv2-cl.md) 📖 | Connector | [1](tables/crowdstrikedetectionsv2-cl.md) | [1](tables/crowdstrikedetectionsv2-cl.md) | - |
| [CrowdStrikeHosts](tables/crowdstrikehosts.md) 📖 | Docs | - | - | - |
| [CrowdStrikeHostsV2_CL](tables/crowdstrikehostsv2-cl.md) 📖 | Connector | [1](tables/crowdstrikehostsv2-cl.md) | [1](tables/crowdstrikehostsv2-cl.md) | - |
| [CrowdStrikeIncidents](tables/crowdstrikeincidents.md) 📖 | Docs | - | - | - |
| [CrowdstrikeReplicatorLogs_CL](tables/crowdstrikereplicatorlogs-cl.md) 📖 | Schema | - | - | - |
| [CrowdStrikeVulnerabilities](tables/crowdstrikevulnerabilities.md) 📖 | Docs | - | - | - |
| [CrowdStrikeVulnerabilitiesV2_CL](tables/crowdstrikevulnerabilitiesv2-cl.md) 📖 | Connector | [1](tables/crowdstrikevulnerabilitiesv2-cl.md) | [1](tables/crowdstrikevulnerabilitiesv2-cl.md) | - |
| [CSEEvents_CL](tables/cseevents-cl.md) 📖 | Connector | [1](tables/cseevents-cl.md) | [1](tables/cseevents-cl.md) | Analytics, Hunting, Workbooks |
| [CyberArk_AuditEvents_CL](tables/cyberark-auditevents-cl.md) 📖 | Connector | [1](tables/cyberark-auditevents-cl.md) | [2](tables/cyberark-auditevents-cl.md) | Analytics, custom_detection |
| [CyberArkEPM_CL](tables/cyberarkepm-cl.md) 📖 | Schema | - | - | - |
| [CyberArkEPM_Events_CL](tables/cyberarkepm-events-cl.md) 📖 | Connector | [1](tables/cyberarkepm-events-cl.md) | [2](tables/cyberarkepm-events-cl.md) | Analytics, Hunting, Workbooks |
| [CybereinforceCTE_CL](tables/cybereinforcecte-cl.md) 📖 | Connector | [1](tables/cybereinforcecte-cl.md) | [1](tables/cybereinforcecte-cl.md) | Analytics, Workbooks |
| [CyberpionActionItems_CL](tables/cyberpionactionitems-cl.md) 📖 🔶 | Connector | [1](tables/cyberpionactionitems-cl.md) | [2](tables/cyberpionactionitems-cl.md) | Analytics, Workbooks |
| [CyberSixgill_Alerts_CL](tables/cybersixgill-alerts-cl.md) 📖 | Connector | [1](tables/cybersixgill-alerts-cl.md) | [1](tables/cybersixgill-alerts-cl.md) | - |
| [CyberSixgillAlertsV2_CL](tables/cybersixgillalertsv2-cl.md) 📖 | Connector | [1](tables/cybersixgillalertsv2-cl.md) | [1](tables/cybersixgillalertsv2-cl.md) | - |
| [CybleVisionAlerts_CL](tables/cyblevisionalerts-cl.md) 📖 | Connector | [1](tables/cyblevisionalerts-cl.md) | [1](tables/cyblevisionalerts-cl.md) | Analytics, Workbooks |
| [CyeraAssets_CL](tables/cyeraassets-cl.md) | Connector | [1](tables/cyeraassets-cl.md) | [1](tables/cyeraassets-cl.md) | - |
| [CyeraAssets_MS_CL](tables/cyeraassets-ms-cl.md) | Connector | [1](tables/cyeraassets-ms-cl.md) | [1](tables/cyeraassets-ms-cl.md) | - |
| [CyeraClassifications_CL](tables/cyeraclassifications-cl.md) | Connector | [1](tables/cyeraclassifications-cl.md) | [1](tables/cyeraclassifications-cl.md) | - |
| [CyeraIdentities_CL](tables/cyeraidentities-cl.md) | Connector | [1](tables/cyeraidentities-cl.md) | [1](tables/cyeraidentities-cl.md) | - |
| [CyeraIssues_CL](tables/cyeraissues-cl.md) | Connector | [1](tables/cyeraissues-cl.md) | [1](tables/cyeraissues-cl.md) | - |
| [CyfirmaASCertificatesAlerts_CL](tables/cyfirmaascertificatesalerts-cl.md) 📖 | Connector | [1](tables/cyfirmaascertificatesalerts-cl.md) | [1](tables/cyfirmaascertificatesalerts-cl.md) | Analytics |
| [CyfirmaASCloudWeaknessAlerts_CL](tables/cyfirmaascloudweaknessalerts-cl.md) 📖 | Connector | [1](tables/cyfirmaascloudweaknessalerts-cl.md) | [1](tables/cyfirmaascloudweaknessalerts-cl.md) | Analytics |
| [CyfirmaASConfigurationAlerts_CL](tables/cyfirmaasconfigurationalerts-cl.md) 📖 | Connector | [1](tables/cyfirmaasconfigurationalerts-cl.md) | [1](tables/cyfirmaasconfigurationalerts-cl.md) | Analytics |
| [CyfirmaASDomainIPReputationAlerts_CL](tables/cyfirmaasdomainipreputationalerts-cl.md) 📖 | Connector | [1](tables/cyfirmaasdomainipreputationalerts-cl.md) | [1](tables/cyfirmaasdomainipreputationalerts-cl.md) | Analytics |
| [CyfirmaASDomainIPVulnerabilityAlerts_CL](tables/cyfirmaasdomainipvulnerabilityalerts-cl.md) 📖 | Connector | [1](tables/cyfirmaasdomainipvulnerabilityalerts-cl.md) | [1](tables/cyfirmaasdomainipvulnerabilityalerts-cl.md) | Analytics |
| [CyfirmaASOpenPortsAlerts_CL](tables/cyfirmaasopenportsalerts-cl.md) 📖 | Connector | [1](tables/cyfirmaasopenportsalerts-cl.md) | [1](tables/cyfirmaasopenportsalerts-cl.md) | Analytics |
| [CyfirmaBIDomainITAssetAlerts_CL](tables/cyfirmabidomainitassetalerts-cl.md) 📖 | Connector | [1](tables/cyfirmabidomainitassetalerts-cl.md) | [1](tables/cyfirmabidomainitassetalerts-cl.md) | Analytics |
| [CyfirmaBIExecutivePeopleAlerts_CL](tables/cyfirmabiexecutivepeoplealerts-cl.md) 📖 | Connector | [1](tables/cyfirmabiexecutivepeoplealerts-cl.md) | [1](tables/cyfirmabiexecutivepeoplealerts-cl.md) | Analytics |
| [CyfirmaBIMaliciousMobileAppsAlerts_CL](tables/cyfirmabimaliciousmobileappsalerts-cl.md) 📖 | Connector | [1](tables/cyfirmabimaliciousmobileappsalerts-cl.md) | [1](tables/cyfirmabimaliciousmobileappsalerts-cl.md) | Analytics |
| [CyfirmaBIProductSolutionAlerts_CL](tables/cyfirmabiproductsolutionalerts-cl.md) 📖 | Connector | [1](tables/cyfirmabiproductsolutionalerts-cl.md) | [1](tables/cyfirmabiproductsolutionalerts-cl.md) | Analytics |
| [CyfirmaBISocialHandlersAlerts_CL](tables/cyfirmabisocialhandlersalerts-cl.md) 📖 | Connector | [1](tables/cyfirmabisocialhandlersalerts-cl.md) | [1](tables/cyfirmabisocialhandlersalerts-cl.md) | Analytics |
| [CyfirmaCampaigns_CL](tables/cyfirmacampaigns-cl.md) 📖 | Connector | [1](tables/cyfirmacampaigns-cl.md) | [1](tables/cyfirmacampaigns-cl.md) | - |
| [CyfirmaCompromisedAccounts_CL](tables/cyfirmacompromisedaccounts-cl.md) 📖 | Connector | [1](tables/cyfirmacompromisedaccounts-cl.md) | [1](tables/cyfirmacompromisedaccounts-cl.md) | Analytics |
| [CyfirmaDBWMDarkWebAlerts_CL](tables/cyfirmadbwmdarkwebalerts-cl.md) 📖 | Connector | [1](tables/cyfirmadbwmdarkwebalerts-cl.md) | [1](tables/cyfirmadbwmdarkwebalerts-cl.md) | Analytics |
| [CyfirmaDBWMPhishingAlerts_CL](tables/cyfirmadbwmphishingalerts-cl.md) 📖 | Connector | [1](tables/cyfirmadbwmphishingalerts-cl.md) | [1](tables/cyfirmadbwmphishingalerts-cl.md) | Analytics |
| [CyfirmaDBWMRansomwareAlerts_CL](tables/cyfirmadbwmransomwarealerts-cl.md) 📖 | Connector | [1](tables/cyfirmadbwmransomwarealerts-cl.md) | [1](tables/cyfirmadbwmransomwarealerts-cl.md) | Analytics |
| [CyfirmaIndicators_CL](tables/cyfirmaindicators-cl.md) 📖 | Connector | [1](tables/cyfirmaindicators-cl.md) | [1](tables/cyfirmaindicators-cl.md) | Analytics |
| [CyfirmaMalware_CL](tables/cyfirmamalware-cl.md) 📖 | Connector | [1](tables/cyfirmamalware-cl.md) | [1](tables/cyfirmamalware-cl.md) | - |
| [CyfirmaSPEConfidentialFilesAlerts_CL](tables/cyfirmaspeconfidentialfilesalerts-cl.md) 📖 | Connector | [1](tables/cyfirmaspeconfidentialfilesalerts-cl.md) | [1](tables/cyfirmaspeconfidentialfilesalerts-cl.md) | Analytics |
| [CyfirmaSPEPIIAndCIIAlerts_CL](tables/cyfirmaspepiiandciialerts-cl.md) 📖 | Connector | [1](tables/cyfirmaspepiiandciialerts-cl.md) | [1](tables/cyfirmaspepiiandciialerts-cl.md) | Analytics |
| [CyfirmaSPESocialThreatAlerts_CL](tables/cyfirmaspesocialthreatalerts-cl.md) 📖 | Connector | [1](tables/cyfirmaspesocialthreatalerts-cl.md) | [1](tables/cyfirmaspesocialthreatalerts-cl.md) | Analytics |
| [CyfirmaSPESourceCodeAlerts_CL](tables/cyfirmaspesourcecodealerts-cl.md) 📖 | Connector | [1](tables/cyfirmaspesourcecodealerts-cl.md) | [1](tables/cyfirmaspesourcecodealerts-cl.md) | Analytics |
| [CyfirmaThreatActors_CL](tables/cyfirmathreatactors-cl.md) 📖 | Connector | [1](tables/cyfirmathreatactors-cl.md) | [1](tables/cyfirmathreatactors-cl.md) | - |
| [CyfirmaVulnerabilities_CL](tables/cyfirmavulnerabilities-cl.md) 📖 | Connector | [1](tables/cyfirmavulnerabilities-cl.md) | [1](tables/cyfirmavulnerabilities-cl.md) | Analytics |
| [CyjaxAdHocEnrichment_CL](tables/cyjaxadhocenrichment-cl.md) 📖 🔶 | Content | [1](tables/cyjaxadhocenrichment-cl.md) | - | Playbooks, Workbooks |
| [CyjaxDataBreaches_CL](tables/cyjaxdatabreaches-cl.md) 📖 🔶 | Content | [1](tables/cyjaxdatabreaches-cl.md) | - | Playbooks, Workbooks |
| [CyjaxDomainMonitor_CL](tables/cyjaxdomainmonitor-cl.md) 📖 🔶 | Content | [1](tables/cyjaxdomainmonitor-cl.md) | - | Playbooks, Workbooks |
| [Cymru_Scout_Account_Usage_Data_CL](tables/cymru-scout-account-usage-data-cl.md) 📖 | Connector | [1](tables/cymru-scout-account-usage-data-cl.md) | [1](tables/cymru-scout-account-usage-data-cl.md) | Workbooks |
| [Cymru_Scout_Domain_Data_CL](tables/cymru-scout-domain-data-cl.md) 📖 | Connector | [1](tables/cymru-scout-domain-data-cl.md) | [1](tables/cymru-scout-domain-data-cl.md) | Workbooks |
| [Cymru_Scout_IP_Data_Communications_CL](tables/cymru-scout-ip-data-communications-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-communications-cl.md) | [1](tables/cymru-scout-ip-data-communications-cl.md) | - |
| [Cymru_Scout_IP_Data_Details_CL](tables/cymru-scout-ip-data-details-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-details-cl.md) | [1](tables/cymru-scout-ip-data-details-cl.md) | Workbooks |
| [Cymru_Scout_IP_Data_Fingerprints_CL](tables/cymru-scout-ip-data-fingerprints-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-fingerprints-cl.md) | [1](tables/cymru-scout-ip-data-fingerprints-cl.md) | - |
| [Cymru_Scout_IP_Data_Foundation_CL](tables/cymru-scout-ip-data-foundation-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-foundation-cl.md) | [1](tables/cymru-scout-ip-data-foundation-cl.md) | Workbooks |
| [Cymru_Scout_IP_Data_OpenPorts_CL](tables/cymru-scout-ip-data-openports-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-openports-cl.md) | [1](tables/cymru-scout-ip-data-openports-cl.md) | - |
| [Cymru_Scout_IP_Data_PDNS_CL](tables/cymru-scout-ip-data-pdns-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-pdns-cl.md) | [1](tables/cymru-scout-ip-data-pdns-cl.md) | - |
| [Cymru_Scout_IP_Data_Summary_Certs_CL](tables/cymru-scout-ip-data-summary-certs-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-summary-certs-cl.md) | [1](tables/cymru-scout-ip-data-summary-certs-cl.md) | Workbooks |
| [Cymru_Scout_IP_Data_Summary_Details_CL](tables/cymru-scout-ip-data-summary-details-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-summary-details-cl.md) | [1](tables/cymru-scout-ip-data-summary-details-cl.md) | Workbooks |
| [Cymru_Scout_IP_Data_Summary_Fingerprints_CL](tables/cymru-scout-ip-data-summary-fingerprints-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-summary-fingerprints-cl.md) | [1](tables/cymru-scout-ip-data-summary-fingerprints-cl.md) | Workbooks |
| [Cymru_Scout_IP_Data_Summary_OpenPorts_CL](tables/cymru-scout-ip-data-summary-openports-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-summary-openports-cl.md) | [1](tables/cymru-scout-ip-data-summary-openports-cl.md) | Workbooks |
| [Cymru_Scout_IP_Data_Summary_PDNS_CL](tables/cymru-scout-ip-data-summary-pdns-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-summary-pdns-cl.md) | [1](tables/cymru-scout-ip-data-summary-pdns-cl.md) | Workbooks |
| [Cymru_Scout_IP_Data_x509_CL](tables/cymru-scout-ip-data-x509-cl.md) 📖 | Connector | [1](tables/cymru-scout-ip-data-x509-cl.md) | [1](tables/cymru-scout-ip-data-x509-cl.md) | - |
| [CynerioEvent_CL](tables/cynerioevent-cl.md) 📖 🔶 | Connector | [1](tables/cynerioevent-cl.md) | [1](tables/cynerioevent-cl.md) | Analytics, Workbooks |
| [CyoloActivity_CL](tables/cyoloactivity-cl.md) 📖 | Connector | [1](tables/cyoloactivity-cl.md) | [1](tables/cyoloactivity-cl.md) | - |
| [CyoloAudit_CL](tables/cyoloaudit-cl.md) 📖 | Connector | [1](tables/cyoloaudit-cl.md) | [1](tables/cyoloaudit-cl.md) | - |
| [Cyren_Indicators_CL](tables/cyren-indicators-cl.md) 📖 🔶 | Connector | [1](tables/cyren-indicators-cl.md) | [1](tables/cyren-indicators-cl.md) | Analytics, Workbooks |

## D

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [D3SOARIncidents_CL](tables/d3soarincidents-cl.md) 📖 | Connector | [1](tables/d3soarincidents-cl.md) | [1](tables/d3soarincidents-cl.md) | Analytics |
| [darktrace_model_alerts_CL](tables/darktrace-model-alerts-cl.md) 📖 🔶 | Connector | [1](tables/darktrace-model-alerts-cl.md) | [1](tables/darktrace-model-alerts-cl.md) | Analytics, Workbooks |
| [DarktraceASM_CL](tables/darktraceasm-cl.md) 📖 | Connector | [1](tables/darktraceasm-cl.md) | [1](tables/darktraceasm-cl.md) | Workbooks |
| [DarktraceEMAIL_CL](tables/darktraceemail-cl.md) 📖 | Connector | [1](tables/darktraceemail-cl.md) | [1](tables/darktraceemail-cl.md) | Workbooks |
| [DarktraceIncidents_CL](tables/darktraceincidents-cl.md) 📖 | Connector | [1](tables/darktraceincidents-cl.md) | [1](tables/darktraceincidents-cl.md) | Analytics, Workbooks |
| [DarktraceModelAlerts_CL](tables/darktracemodelalerts-cl.md) 📖 | Connector | [1](tables/darktracemodelalerts-cl.md) | [1](tables/darktracemodelalerts-cl.md) | Analytics, Workbooks |
| [DarktraceResponseActions_CL](tables/darktraceresponseactions-cl.md) 📖 | Connector | [1](tables/darktraceresponseactions-cl.md) | [1](tables/darktraceresponseactions-cl.md) | Workbooks |
| [DarktraceSystemStatusAlerts_CL](tables/darktracesystemstatusalerts-cl.md) 📖 | Connector | [1](tables/darktracesystemstatusalerts-cl.md) | [1](tables/darktracesystemstatusalerts-cl.md) | Workbooks |
| [databahn_alerts_CL](tables/databahn-alerts-cl.md) 📖 | Connector | [1](tables/databahn-alerts-cl.md) | [1](tables/databahn-alerts-cl.md) | - |
| [databahn_audit_logs_CL](tables/databahn-audit-logs-cl.md) 📖 | Connector | [1](tables/databahn-audit-logs-cl.md) | [1](tables/databahn-audit-logs-cl.md) | - |
| [databahn_device_inventory_CL](tables/databahn-device-inventory-cl.md) 📖 | Connector | [1](tables/databahn-device-inventory-cl.md) | [1](tables/databahn-device-inventory-cl.md) | - |
| [DatabricksAccounts](tables/databricksaccounts.md) 📖 | Docs | - | - | - |
| [DatabricksApps](tables/databricksapps.md) 📖 | Docs | - | - | - |
| [DatabricksAudit_CL](tables/databricksaudit-cl.md) 📖 | Connector | [1](tables/databricksaudit-cl.md) | [1](tables/databricksaudit-cl.md) | Analytics, Hunting |
| [DatabricksBrickStoreHttpGateway](tables/databricksbrickstorehttpgateway.md) 📖 | Docs | - | - | - |
| [DatabricksBudgetPolicyCentral](tables/databricksbudgetpolicycentral.md) 📖 | Docs | - | - | - |
| [DatabricksCapsule8Dataplane](tables/databrickscapsule8dataplane.md) 📖 | Docs | - | - | - |
| [DatabricksClamAVScan](tables/databricksclamavscan.md) 📖 | Docs | - | - | - |
| [DatabricksCloudStorageMetadata](tables/databrickscloudstoragemetadata.md) 📖 | Docs | - | - | - |
| [DatabricksClusterLibraries](tables/databricksclusterlibraries.md) 📖 | Docs | - | - | - |
| [DatabricksClusterPolicies](tables/databricksclusterpolicies.md) 📖 | Docs | - | - | - |
| [DatabricksClusters](tables/databricksclusters.md) 📖 | Docs | - | - | - |
| [DatabricksDashboards](tables/databricksdashboards.md) 📖 | Docs | - | - | - |
| [DatabricksDatabricksSQL](tables/databricksdatabrickssql.md) 📖 | Docs | - | - | - |
| [DatabricksDataMonitoring](tables/databricksdatamonitoring.md) 📖 | Docs | - | - | - |
| [DatabricksDataRooms](tables/databricksdatarooms.md) 📖 | Docs | - | - | - |
| [DatabricksDBFS](tables/databricksdbfs.md) 📖 | Docs | - | - | - |
| [DatabricksDeltaPipelines](tables/databricksdeltapipelines.md) 📖 | Docs | - | - | - |
| [DatabricksFeatureStore](tables/databricksfeaturestore.md) 📖 | Docs | - | - | - |
| [DatabricksFiles](tables/databricksfiles.md) 📖 | Docs | - | - | - |
| [DatabricksFilesystem](tables/databricksfilesystem.md) 📖 | Docs | - | - | - |
| [DatabricksGenie](tables/databricksgenie.md) 📖 | Docs | - | - | - |
| [DatabricksGitCredentials](tables/databricksgitcredentials.md) 📖 | Docs | - | - | - |
| [DatabricksGlobalInitScripts](tables/databricksglobalinitscripts.md) 📖 | Docs | - | - | - |
| [DatabricksGroups](tables/databricksgroups.md) 📖 | Docs | - | - | - |
| [DatabricksIAMRole](tables/databricksiamrole.md) 📖 | Docs | - | - | - |
| [DatabricksIngestion](tables/databricksingestion.md) 📖 | Docs | - | - | - |
| [DatabricksInstancePools](tables/databricksinstancepools.md) 📖 | Docs | - | - | - |
| [DatabricksJobs](tables/databricksjobs.md) 📖 | Docs | - | - | - |
| [DatabricksLakeviewConfig](tables/databrickslakeviewconfig.md) 📖 | Docs | - | - | - |
| [DatabricksLineageTracking](tables/databrickslineagetracking.md) 📖 | Docs | - | - | - |
| [DatabricksMarketplaceConsumer](tables/databricksmarketplaceconsumer.md) 📖 | Docs | - | - | - |
| [DatabricksMarketplaceProvider](tables/databricksmarketplaceprovider.md) 📖 | Docs | - | - | - |
| [DatabricksMLflowAcledArtifact](tables/databricksmlflowacledartifact.md) 📖 | Docs | - | - | - |
| [DatabricksMLflowExperiment](tables/databricksmlflowexperiment.md) 📖 | Docs | - | - | - |
| [DatabricksModelRegistry](tables/databricksmodelregistry.md) 📖 | Docs | - | - | - |
| [DatabricksNotebook](tables/databricksnotebook.md) 📖 | Docs | - | - | - |
| [DatabricksOnlineTables](tables/databricksonlinetables.md) 📖 | Docs | - | - | - |
| [DatabricksPartnerHub](tables/databrickspartnerhub.md) 📖 | Docs | - | - | - |
| [DatabricksPredictiveOptimization](tables/databrickspredictiveoptimization.md) 📖 | Docs | - | - | - |
| [DatabricksRBAC](tables/databricksrbac.md) 📖 | Docs | - | - | - |
| [DatabricksRemoteHistoryService](tables/databricksremotehistoryservice.md) 📖 | Docs | - | - | - |
| [DatabricksRepos](tables/databricksrepos.md) 📖 | Docs | - | - | - |
| [DatabricksRFA](tables/databricksrfa.md) 📖 | Docs | - | - | - |
| [DatabricksSecrets](tables/databrickssecrets.md) 📖 | Docs | - | - | - |
| [DatabricksServerlessRealTimeInference](tables/databricksserverlessrealtimeinference.md) 📖 | Docs | - | - | - |
| [DatabricksSQL](tables/databrickssql.md) 📖 | Docs | - | - | - |
| [DatabricksSQLPermissions](tables/databrickssqlpermissions.md) 📖 | Docs | - | - | - |
| [DatabricksSSH](tables/databricksssh.md) 📖 | Docs | - | - | - |
| [DatabricksTables](tables/databrickstables.md) 📖 | Docs | - | - | - |
| [DatabricksUnityCatalog](tables/databricksunitycatalog.md) 📖 | Docs | - | - | - |
| [DatabricksVectorSearch](tables/databricksvectorsearch.md) 📖 | Docs | - | - | - |
| [DatabricksWebhookNotifications](tables/databrickswebhooknotifications.md) 📖 | Docs | - | - | - |
| [DatabricksWebTerminal](tables/databrickswebterminal.md) 📖 | Docs | - | - | - |
| [DatabricksWorkspace](tables/databricksworkspace.md) 📖 | Docs | - | - | - |
| [DatabricksWorkspaceFiles](tables/databricksworkspacefiles.md) 📖 | Docs | - | - | - |
| [Datadog_Events_CL](tables/datadog-events-cl.md) | Content | [1](tables/datadog-events-cl.md) | - | Playbooks |
| [DatadogAuditLogs_CL](tables/datadogauditlogs-cl.md) 📖 | Connector | [1](tables/datadogauditlogs-cl.md) | [1](tables/datadogauditlogs-cl.md) | - |
| [DatadogLogs_CL](tables/datadoglogs-cl.md) 📖 | Connector | [1](tables/datadoglogs-cl.md) | [1](tables/datadoglogs-cl.md) | - |
| [DatadogSecurityLogs_CL](tables/datadogsecuritylogs-cl.md) 📖 | Connector | [1](tables/datadogsecuritylogs-cl.md) | [1](tables/datadogsecuritylogs-cl.md) | - |
| [DataminrPulse_Alerts_CL](tables/dataminrpulse-alerts-cl.md) 📖 | Connector | [1](tables/dataminrpulse-alerts-cl.md) | [1](tables/dataminrpulse-alerts-cl.md) | Analytics, Workbooks |
| [DataminrPulse_Alerts_vuln_prod_CL](tables/dataminrpulse-alerts-vuln-prod-cl.md) 📖 | Schema | - | - | - |
| [DataminrPulse_Alerts_vuln_prod_relAlert_CL](tables/dataminrpulse-alerts-vuln-prod-relalert-cl.md) 📖 | Schema | - | - | - |
| [DataminrPulse_relAlerts_CL](tables/dataminrpulse-relalerts-cl.md) 📖 | Schema | - | - | - |
| [DataSecurityBehaviors](tables/datasecuritybehaviors.md) 📖 | Docs | - | - | - |
| [DataSecurityEvents](tables/datasecurityevents.md) 📖 | Docs | - | - | - |
| [DataSetOutput](tables/datasetoutput.md) 📖 | Docs | - | - | - |
| [DataSetRuns](tables/datasetruns.md) 📖 | Docs | - | - | - |
| [DataTransferOperations](tables/datatransferoperations.md) 📖 | Docs | - | - | - |
| [DataverseActivity](tables/dataverseactivity.md) 📖 ➕ | Connector | [1](tables/dataverseactivity.md) | [1](tables/dataverseactivity.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [datawizaserveraccess_CL](tables/datawizaserveraccess-cl.md) 📖 🔶 | Connector | [1](tables/datawizaserveraccess-cl.md) | [1](tables/datawizaserveraccess-cl.md) | Analytics, Workbooks |
| [DCRLogErrors](tables/dcrlogerrors.md) 📖 | Docs | - | - | - |
| [DCRLogTroubleshooting](tables/dcrlogtroubleshooting.md) 📖 | Docs | - | - | - |
| [Defender_AnalyticsData_CL](tables/defender-analyticsdata-cl.md) 📖 | Connector | [1](tables/defender-analyticsdata-cl.md) | [2](tables/defender-analyticsdata-cl.md) | - |
| [Defender_AttackSimulation_CL](tables/defender-attacksimulation-cl.md) 📖 | Connector | [1](tables/defender-attacksimulation-cl.md) | [2](tables/defender-attacksimulation-cl.md) | - |
| [Defender_CloudApps_CL](tables/defender-cloudapps-cl.md) 📖 | Connector | [1](tables/defender-cloudapps-cl.md) | [2](tables/defender-cloudapps-cl.md) | - |
| [Defender_Configuration_CL](tables/defender-configuration-cl.md) 📖 | Connector | [1](tables/defender-configuration-cl.md) | [2](tables/defender-configuration-cl.md) | - |
| [Defender_EndpointManagement_CL](tables/defender-endpointmanagement-cl.md) 📖 | Connector | [1](tables/defender-endpointmanagement-cl.md) | [2](tables/defender-endpointmanagement-cl.md) | - |
| [Defender_ExposureManagement_CL](tables/defender-exposuremanagement-cl.md) 📖 | Connector | [1](tables/defender-exposuremanagement-cl.md) | [2](tables/defender-exposuremanagement-cl.md) | - |
| [Defender_Identity_CL](tables/defender-identity-cl.md) 📖 | Connector | [1](tables/defender-identity-cl.md) | [2](tables/defender-identity-cl.md) | - |
| [Defender_Operations_CL](tables/defender-operations-cl.md) 📖 | Connector | [1](tables/defender-operations-cl.md) | [2](tables/defender-operations-cl.md) | - |
| [Defender_PortalServices_CL](tables/defender-portalservices-cl.md) 📖 | Connector | [1](tables/defender-portalservices-cl.md) | [2](tables/defender-portalservices-cl.md) | - |
| [Defender_SecureScore_CL](tables/defender-securescore-cl.md) 📖 | Connector | [1](tables/defender-securescore-cl.md) | [2](tables/defender-securescore-cl.md) | - |
| [Defender_VulnerabilityManagement_CL](tables/defender-vulnerabilitymanagement-cl.md) 📖 | Connector | [1](tables/defender-vulnerabilitymanagement-cl.md) | [2](tables/defender-vulnerabilitymanagement-cl.md) | - |
| [DefenderIoTRawEvent](tables/defenderiotrawevent.md) 📖 | Docs | - | - | - |
| [DelineaAuditEvents_CL](tables/delineaauditevents-cl.md) 📖 | Connector | [1](tables/delineaauditevents-cl.md) | [1](tables/delineaauditevents-cl.md) | Analytics, Hunting, Workbooks |
| [DetectionAlerts_CL](tables/detectionalerts-cl.md) 📖 | Connector | [1](tables/detectionalerts-cl.md) | [1](tables/detectionalerts-cl.md) | Analytics |
| [Detections_Data_CCF_CL](tables/detections-data-ccf-cl.md) 📖 | Connector | [1](tables/detections-data-ccf-cl.md) | [1](tables/detections-data-ccf-cl.md) | Analytics, Workbooks |
| [Detections_Data_CL](tables/detections-data-cl.md) 📖 | Connector | [1](tables/detections-data-cl.md) | [1](tables/detections-data-cl.md) | Analytics, Workbooks |
| [DevCenterAgentHealthLogs](tables/devcenteragenthealthlogs.md) 📖 | Docs | - | - | - |
| [DevCenterBillingEventLogs](tables/devcenterbillingeventlogs.md) 📖 | Docs | - | - | - |
| [DevCenterConnectionLogs](tables/devcenterconnectionlogs.md) 📖 | Docs | - | - | - |
| [DevCenterDiagnosticLogs](tables/devcenterdiagnosticlogs.md) 📖 | Docs | - | - | - |
| [DevCenterResourceOperationLogs](tables/devcenterresourceoperationlogs.md) 📖 | Docs | - | - | - |
| [DeviceAppCrash](tables/deviceappcrash.md) 📖 | Docs | - | - | - |
| [DeviceAppLaunch](tables/deviceapplaunch.md) 📖 | Docs | - | - | - |
| [DeviceBaselineComplianceAssessment](tables/devicebaselinecomplianceassessment.md) 📖 | Content | [1](tables/devicebaselinecomplianceassessment.md) | - | Hunting |
| [DeviceBaselineComplianceAssessmentKB](tables/devicebaselinecomplianceassessmentkb.md) 📖 | Docs | - | - | - |
| [DeviceBaselineComplianceProfiles](tables/devicebaselinecomplianceprofiles.md) 📖 | Docs | - | - | - |
| [DeviceBehaviorEntities](tables/devicebehaviorentities.md) 📖 | Docs | - | - | - |
| [DeviceBehaviorInfo](tables/devicebehaviorinfo.md) 📖 | Docs | - | - | - |
| [DeviceCalendar](tables/devicecalendar.md) 📖 | Docs | - | - | - |
| [DeviceCleanup](tables/devicecleanup.md) 📖 | Docs | - | - | - |
| [DeviceConnectSession](tables/deviceconnectsession.md) 📖 | Docs | - | - | - |
| [DeviceCustomFileEvents](tables/devicecustomfileevents.md) 📖 | Docs | - | - | - |
| [DeviceCustomImageLoadEvents](tables/devicecustomimageloadevents.md) 📖 | Docs | - | - | - |
| [DeviceCustomNetworkEvents](tables/devicecustomnetworkevents.md) 📖 | Docs | - | - | - |
| [DeviceCustomProcessEvents](tables/devicecustomprocessevents.md) 📖 | Docs | - | - | - |
| [DeviceCustomRegistryEvents](tables/devicecustomregistryevents.md) 📖 | Docs | - | - | - |
| [DeviceCustomScriptEvents](tables/devicecustomscriptevents.md) 📖 | Docs | - | - | - |
| [DeviceEtw](tables/deviceetw.md) 📖 | Docs | - | - | - |
| [DeviceEvents](tables/deviceevents.md) 📖 | Connector | [11](tables/deviceevents.md) | [1](tables/deviceevents.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [DeviceFileCertificateInfo](tables/devicefilecertificateinfo.md) 📖 | Connector | [2](tables/devicefilecertificateinfo.md) | [1](tables/devicefilecertificateinfo.md) | Hunting, Workbooks (2) |
| [DeviceFileEvents](tables/devicefileevents.md) 📖 | Connector | [20](tables/devicefileevents.md) | [1](tables/devicefileevents.md) | Analytics, Hunting, Playbooks, Workbooks (2), custom_detection |
| [DeviceHardwareHealth](tables/devicehardwarehealth.md) 📖 | Docs | - | - | - |
| [DeviceHealth](tables/devicehealth.md) 📖 | Docs | - | - | - |
| [DeviceHeartbeat](tables/deviceheartbeat.md) 📖 | Docs | - | - | - |
| [DeviceImageLoadEvents](tables/deviceimageloadevents.md) 📖 | Connector | [4](tables/deviceimageloadevents.md) | [1](tables/deviceimageloadevents.md) | Analytics, Hunting, Workbooks (2) |
| [DeviceInfo](tables/deviceinfo.md) 📖 | Connector | [7](tables/deviceinfo.md) | [1](tables/deviceinfo.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [DeviceLogonEvents](tables/devicelogonevents.md) 📖 | Connector | [5](tables/devicelogonevents.md) | [1](tables/devicelogonevents.md) | Analytics, Hunting, Workbooks (2) |
| [DeviceNetworkEvents](tables/devicenetworkevents.md) 📖 | Connector | [16](tables/devicenetworkevents.md) | [1](tables/devicenetworkevents.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [DeviceNetworkInfo](tables/devicenetworkinfo.md) 📖 | Connector | [4](tables/devicenetworkinfo.md) | [1](tables/devicenetworkinfo.md) | Analytics, Hunting, Workbooks (2) |
| [DeviceProcessEvents](tables/deviceprocessevents.md) 📖 | Connector | [16](tables/deviceprocessevents.md) | [1](tables/deviceprocessevents.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [DeviceRegistryEvents](tables/deviceregistryevents.md) 📖 | Connector | [5](tables/deviceregistryevents.md) | [1](tables/deviceregistryevents.md) | Analytics, Hunting, Workbooks (2) |
| [DeviceSkypeHeartbeat](tables/deviceskypeheartbeat.md) 📖 | Docs | - | - | - |
| [DeviceSkypeSignIn](tables/deviceskypesignin.md) 📖 | Docs | - | - | - |
| [DeviceTvmBrowserExtensions](tables/devicetvmbrowserextensions.md) 📖 | Docs | - | - | - |
| [DeviceTvmBrowserExtensionsKB](tables/devicetvmbrowserextensionskb.md) 📖 | Docs | - | - | - |
| [DeviceTvmCertificateInfo](tables/devicetvmcertificateinfo.md) 📖 | Docs | - | - | - |
| [DeviceTvmHardwareFirmware](tables/devicetvmhardwarefirmware.md) 📖 | Docs | - | - | - |
| [DeviceTvmInfoGathering](tables/devicetvminfogathering.md) 📖 | Content | - | - | Hunting |
| [DeviceTvmInfoGatheringKB](tables/devicetvminfogatheringkb.md) 📖 | Docs | - | - | - |
| [DeviceTvmSecureConfigurationAssessment](tables/devicetvmsecureconfigurationassessment.md) 📖 | Content | [3](tables/devicetvmsecureconfigurationassessment.md) | - | Hunting, Workbooks (2) |
| [DeviceTvmSecureConfigurationAssessmentKB](tables/devicetvmsecureconfigurationassessmentkb.md) 📖 | Docs | - | - | - |
| [DeviceTvmSoftwareEvidenceBeta](tables/devicetvmsoftwareevidencebeta.md) 📖 | Docs | - | - | - |
| [DeviceTvmSoftwareInventory](tables/devicetvmsoftwareinventory.md) 📖 | Content | [1](tables/devicetvmsoftwareinventory.md) | - | Hunting |
| [DeviceTvmSoftwareVulnerabilities](tables/devicetvmsoftwarevulnerabilities.md) 📖 | Content | [1](tables/devicetvmsoftwarevulnerabilities.md) | - | Analytics, Hunting |
| [DeviceTvmSoftwareVulnerabilitiesKB](tables/devicetvmsoftwarevulnerabilitieskb.md) 📖 | Content | [1](tables/devicetvmsoftwarevulnerabilitieskb.md) | - | Hunting |
| [DevOpsOperationsAudit](tables/devopsoperationsaudit.md) 📖 | Docs | - | - | - |
| [DHAppReliability](tables/dhappreliability.md) 📖 | Docs | - | - | - |
| [DHDriverReliability](tables/dhdriverreliability.md) 📖 | Docs | - | - | - |
| [DHLogonFailures](tables/dhlogonfailures.md) 📖 | Docs | - | - | - |
| [DHLogonMetrics](tables/dhlogonmetrics.md) 📖 | Docs | - | - | - |
| [DHOSCrashData](tables/dhoscrashdata.md) 📖 | Docs | - | - | - |
| [DHOSReliability](tables/dhosreliability.md) 📖 | Docs | - | - | - |
| [DHWipAppLearning](tables/dhwipapplearning.md) 📖 | Docs | - | - | - |
| [DigitalShadows_CL](tables/digitalshadows-cl.md) 📖 | Schema | - | - | - |
| [DigitalShadows_V2_CL](tables/digitalshadows-v2-cl.md) 📖 | Connector | [1](tables/digitalshadows-v2-cl.md) | [1](tables/digitalshadows-v2-cl.md) | Analytics, Workbooks |
| [DiscoveryBookshelfAuditLogs](tables/discoverybookshelfauditlogs.md) 📖 | Docs | - | - | - |
| [DiscoverySupercomputerAuditLogs](tables/discoverysupercomputerauditlogs.md) 📖 | Docs | - | - | - |
| [DiscoveryWorkspaceAuditLogs](tables/discoveryworkspaceauditlogs.md) 📖 | Docs | - | - | - |
| [DisruptionAndResponseEvents](tables/disruptionandresponseevents.md) 📖 | Docs | - | - | - |
| [DNS_Summarized_Logs_ip_CL](tables/dns-summarized-logs-ip-cl.md) 📖 🔶 | Content | [1](tables/dns-summarized-logs-ip-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks (2), custom_detection |
| [DNS_Summarized_Logs_ipV1_CL](tables/dns-summarized-logs-ipv1-cl.md) 📖 🔶 | Content | [1](tables/dns-summarized-logs-ipv1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks (2), custom_detection |
| [DNS_Summarized_Logs_sourceInfo_CL](tables/dns-summarized-logs-sourceinfo-cl.md) 📖 🔶 | Content | [1](tables/dns-summarized-logs-sourceinfo-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks (2), custom_detection |
| [DNS_Summarized_Logs_sourceInfoV1_CL](tables/dns-summarized-logs-sourceinfov1-cl.md) 📖 🔶 | Content | [1](tables/dns-summarized-logs-sourceinfov1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks (2), custom_detection |
| [DnsAuditEvents](tables/dnsauditevents.md) 📖 | Docs | - | - | - |
| [DnsEvents](tables/dnsevents.md) 📖 | Connector | [16](tables/dnsevents.md) | [1](tables/dnsevents.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [DnsInventory](tables/dnsinventory.md) 📖 | Connector | [1](tables/dnsinventory.md) | [1](tables/dnsinventory.md) | Workbooks |
| [DNSQueryLogs](tables/dnsquerylogs.md) 📖 | Docs | - | - | - |
| [Domain_Data_CL](tables/domain-data-cl.md) 📖 🔶 | Content | [1](tables/domain-data-cl.md) | - | Workbooks |
| [DomainToolsDomainEnrichment_CL](tables/domaintoolsdomainenrichment-cl.md) 📖 | Schema | - | - | - |
| [DomainToolsThreatIntelDomains_CL](tables/domaintoolsthreatinteldomains-cl.md) 📖 | Connector | [1](tables/domaintoolsthreatinteldomains-cl.md) | [1](tables/domaintoolsthreatinteldomains-cl.md) | Analytics, Workbooks |
| [DoppelTable_CL](tables/doppeltable-cl.md) 📖 | Connector | [1](tables/doppeltable-cl.md) | [1](tables/doppeltable-cl.md) | Workbooks |
| [dossier_atp_CL](tables/dossier-atp-cl.md) 📖 | Content | [1](tables/dossier-atp-cl.md) | - | Workbooks |
| [dossier_atp_threat_CL](tables/dossier-atp-threat-cl.md) 📖 | Content | [1](tables/dossier-atp-threat-cl.md) | - | Workbooks |
| [dossier_dns_CL](tables/dossier-dns-cl.md) 📖 | Content | [1](tables/dossier-dns-cl.md) | - | Workbooks |
| [dossier_geo_CL](tables/dossier-geo-cl.md) 📖 | Content | [1](tables/dossier-geo-cl.md) | - | Workbooks |
| [dossier_infoblox_web_cat_CL](tables/dossier-infoblox-web-cat-cl.md) 📖 | Content | [1](tables/dossier-infoblox-web-cat-cl.md) | - | Workbooks |
| [dossier_inforank_CL](tables/dossier-inforank-cl.md) 📖 | Content | [1](tables/dossier-inforank-cl.md) | - | Workbooks |
| [dossier_malware_analysis_v3_CL](tables/dossier-malware-analysis-v3-cl.md) 📖 | Content | [1](tables/dossier-malware-analysis-v3-cl.md) | - | Workbooks |
| [dossier_nameserver_CL](tables/dossier-nameserver-cl.md) 📖 | Content | [1](tables/dossier-nameserver-cl.md) | - | Workbooks |
| [dossier_nameserver_matches_CL](tables/dossier-nameserver-matches-cl.md) 📖 | Content | [1](tables/dossier-nameserver-matches-cl.md) | - | Workbooks |
| [dossier_ptr_CL](tables/dossier-ptr-cl.md) 📖 | Content | [1](tables/dossier-ptr-cl.md) | - | Workbooks |
| [dossier_rpz_feeds_CL](tables/dossier-rpz-feeds-cl.md) 📖 | Content | [1](tables/dossier-rpz-feeds-cl.md) | - | Workbooks |
| [dossier_rpz_feeds_records_CL](tables/dossier-rpz-feeds-records-cl.md) 📖 | Content | [1](tables/dossier-rpz-feeds-records-cl.md) | - | Workbooks |
| [dossier_threat_actor_CL](tables/dossier-threat-actor-cl.md) 📖 | Content | [1](tables/dossier-threat-actor-cl.md) | - | Workbooks |
| [dossier_tld_risk_CL](tables/dossier-tld-risk-cl.md) 📖 | Content | [1](tables/dossier-tld-risk-cl.md) | - | Workbooks |
| [dossier_whitelist_CL](tables/dossier-whitelist-cl.md) 📖 | Content | [1](tables/dossier-whitelist-cl.md) | - | Workbooks |
| [dossier_whois_CL](tables/dossier-whois-cl.md) 📖 | Content | [1](tables/dossier-whois-cl.md) | - | Workbooks |
| [DragonCopilot](tables/dragoncopilot.md) 📖 | Connector | [1](tables/dragoncopilot.md) | [1](tables/dragoncopilot.md) | - |
| [DragosAlerts_CL](tables/dragosalerts-cl.md) 📖 | Connector | [1](tables/dragosalerts-cl.md) | [1](tables/dragosalerts-cl.md) | Workbooks |
| [DruvaInsyncEvents_CL](tables/druvainsyncevents-cl.md) | Connector | [1](tables/druvainsyncevents-cl.md) | [1](tables/druvainsyncevents-cl.md) | - |
| [DruvaPlatformEvents_CL](tables/druvaplatformevents-cl.md) | Connector | [1](tables/druvaplatformevents-cl.md) | [1](tables/druvaplatformevents-cl.md) | - |
| [DruvaSecurityEvents_CL](tables/druvasecurityevents-cl.md) | Connector | [1](tables/druvasecurityevents-cl.md) | [1](tables/druvasecurityevents-cl.md) | - |
| [DSMAzureBlobStorageLogs](tables/dsmazureblobstoragelogs.md) 📖 | Content | - | - | Workbooks |
| [DSMDataClassificationLogs](tables/dsmdataclassificationlogs.md) 📖 | Content | - | - | Workbooks |
| [DSMDataLabelingLogs](tables/dsmdatalabelinglogs.md) 📖 | Content | - | - | Workbooks |
| [DuoActivity_CL](tables/duoactivity-cl.md) 📖 | Connector | [1](tables/duoactivity-cl.md) | [1](tables/duoactivity-cl.md) | Analytics, Hunting, Workbooks |
| [DuoAuthentication_CL](tables/duoauthentication-cl.md) 📖 | Connector | [1](tables/duoauthentication-cl.md) | [1](tables/duoauthentication-cl.md) | Analytics, Hunting, Workbooks |
| [DuoSecurityAdministration_CL](tables/duosecurityadministration-cl.md) 📖 | Schema | - | - | - |
| [DuoSecurityAdministrator_CL](tables/duosecurityadministrator-cl.md) | Content | - | - | Workbooks |
| [DuoSecurityAuthentication_CL](tables/duosecurityauthentication-cl.md) 📖 🔶 | Content | [1](tables/duosecurityauthentication-cl.md) | - | Analytics, Workbooks |
| [DuoSecurityOfflineEnrollment_CL](tables/duosecurityofflineenrollment-cl.md) 📖 | Schema | - | - | - |
| [DuoSecurityTelephony_CL](tables/duosecuritytelephony-cl.md) 📖 🔶 | Content | - | - | Workbooks |
| [DuoSecurityTrustMonitor_CL](tables/duosecuritytrustmonitor-cl.md) 📖 🔶 | Content | [1](tables/duosecuritytrustmonitor-cl.md) | - | Analytics |
| [DuoTelephony_CL](tables/duotelephony-cl.md) 📖 | Connector | [1](tables/duotelephony-cl.md) | [1](tables/duotelephony-cl.md) | Workbooks |
| [DurableTaskSchedulerLogs](tables/durabletaskschedulerlogs.md) 📖 | Docs | - | - | - |
| [DynamicEventCollection](tables/dynamiceventcollection.md) 📖 | Docs | - | - | - |
| [Dynamics365Activity](tables/dynamics365activity.md) 📖 | Connector | [5](tables/dynamics365activity.md) | [1](tables/dynamics365activity.md) | Workbooks (2) |
| [DynamicSummary](tables/dynamicsummary.md) 📖 | Docs | - | - | - |
| [DynatraceAttacks_CL](tables/dynatraceattacks-cl.md) | Connector | [1](tables/dynatraceattacks-cl.md) | [1](tables/dynatraceattacks-cl.md) | Analytics, Workbooks |
| [DynatraceAttacksV2_CL](tables/dynatraceattacksv2-cl.md) 📖 | Connector | [1](tables/dynatraceattacksv2-cl.md) | [2](tables/dynatraceattacksv2-cl.md) | Analytics, Workbooks |
| [DynatraceAttacksV3_CL](tables/dynatraceattacksv3-cl.md) 📖 | Connector | [1](tables/dynatraceattacksv3-cl.md) | [2](tables/dynatraceattacksv3-cl.md) | Analytics, Workbooks |
| [DynatraceAuditLogs_CL](tables/dynatraceauditlogs-cl.md) | Connector | [1](tables/dynatraceauditlogs-cl.md) | [1](tables/dynatraceauditlogs-cl.md) | Workbooks |
| [DynatraceAuditLogsV2_CL](tables/dynatraceauditlogsv2-cl.md) 📖 | Connector | [1](tables/dynatraceauditlogsv2-cl.md) | [2](tables/dynatraceauditlogsv2-cl.md) | Workbooks |
| [DynatraceAuditLogsV3_CL](tables/dynatraceauditlogsv3-cl.md) 📖 | Connector | [1](tables/dynatraceauditlogsv3-cl.md) | [2](tables/dynatraceauditlogsv3-cl.md) | Workbooks |
| [DynatraceProblems_CL](tables/dynatraceproblems-cl.md) | Connector | [1](tables/dynatraceproblems-cl.md) | [1](tables/dynatraceproblems-cl.md) | Analytics, Workbooks |
| [DynatraceProblemsV2_CL](tables/dynatraceproblemsv2-cl.md) 📖 | Connector | [1](tables/dynatraceproblemsv2-cl.md) | [2](tables/dynatraceproblemsv2-cl.md) | Analytics, Workbooks |
| [DynatraceProblemsV3_CL](tables/dynatraceproblemsv3-cl.md) 📖 | Connector | [1](tables/dynatraceproblemsv3-cl.md) | [2](tables/dynatraceproblemsv3-cl.md) | Analytics, Workbooks |
| [DynatraceSecurityProblems_CL](tables/dynatracesecurityproblems-cl.md) | Connector | [1](tables/dynatracesecurityproblems-cl.md) | [1](tables/dynatracesecurityproblems-cl.md) | Analytics, Workbooks |
| [DynatraceSecurityProblemsV2_CL](tables/dynatracesecurityproblemsv2-cl.md) 📖 | Connector | [1](tables/dynatracesecurityproblemsv2-cl.md) | [2](tables/dynatracesecurityproblemsv2-cl.md) | Analytics, Workbooks |
| [DynatraceSecurityProblemsV3_CL](tables/dynatracesecurityproblemsv3-cl.md) 📖 | Connector | [1](tables/dynatracesecurityproblemsv3-cl.md) | [2](tables/dynatracesecurityproblemsv3-cl.md) | Analytics, Workbooks |
| [DynatraceSecurityProblemsV3Raw_CL](tables/dynatracesecurityproblemsv3raw-cl.md) 📖 | Connector | [1](tables/dynatracesecurityproblemsv3raw-cl.md) | [1](tables/dynatracesecurityproblemsv3raw-cl.md) | Analytics |

## E

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [EdgeActionConsoleLog](tables/edgeactionconsolelog.md) 📖 | Docs | - | - | - |
| [EdgeActionServiceLog](tables/edgeactionservicelog.md) 📖 | Docs | - | - | - |
| [EdgeSecurityEvents](tables/edgesecurityevents.md) 📖 | Docs | - | - | - |
| [EGNFailedHttpDataPlaneOperations](tables/egnfailedhttpdataplaneoperations.md) 📖 | Docs | - | - | - |
| [EGNFailedMqttConnections](tables/egnfailedmqttconnections.md) 📖 | Docs | - | - | - |
| [EGNFailedMqttPublishedMessages](tables/egnfailedmqttpublishedmessages.md) 📖 | Docs | - | - | - |
| [EGNFailedMqttSubscriptions](tables/egnfailedmqttsubscriptions.md) 📖 | Docs | - | - | - |
| [EGNMqttDisconnections](tables/egnmqttdisconnections.md) 📖 | Docs | - | - | - |
| [EGNSuccessfulHttpDataPlaneOperations](tables/egnsuccessfulhttpdataplaneoperations.md) 📖 | Docs | - | - | - |
| [EGNSuccessfulMqttConnections](tables/egnsuccessfulmqttconnections.md) 📖 | Docs | - | - | - |
| [EgressDefend_CL](tables/egressdefend-cl.md) 📖 🔶 | Connector | [3](tables/egressdefend-cl.md) | [3](tables/egressdefend-cl.md) | Analytics, Hunting, Workbooks |
| [EgressDefend_v4_CL](tables/egressdefend-v4-cl.md) 📖 🔶 | Connector | [1](tables/egressdefend-v4-cl.md) | [1](tables/egressdefend-v4-cl.md) | Analytics, Hunting, Workbooks |
| [EgressEvents_CL](tables/egressevents-cl.md) | Connector | [1](tables/egressevents-cl.md) | [1](tables/egressevents-cl.md) | Workbooks |
| [ElasticAgentLogs_CL](tables/elasticagentlogs-cl.md) | Connector | [1](tables/elasticagentlogs-cl.md) | [1](tables/elasticagentlogs-cl.md) | - |
| [ElasticAgentLogsV2_CL](tables/elasticagentlogsv2-cl.md) 📖 | Connector | [1](tables/elasticagentlogsv2-cl.md) | [1](tables/elasticagentlogsv2-cl.md) | - |
| [EmailAttachmentInfo](tables/emailattachmentinfo.md) 📖 | Connector | [4](tables/emailattachmentinfo.md) | [1](tables/emailattachmentinfo.md) | Analytics, Hunting, Workbooks (2) |
| [EmailEvents](tables/emailevents.md) 📖 | Connector | [14](tables/emailevents.md) | [1](tables/emailevents.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [EmailPostDeliveryEvents](tables/emailpostdeliveryevents.md) 📖 | Connector | [2](tables/emailpostdeliveryevents.md) | [1](tables/emailpostdeliveryevents.md) | Hunting, Workbooks (2) |
| [EmailUrlInfo](tables/emailurlinfo.md) 📖 | Connector | [9](tables/emailurlinfo.md) | [1](tables/emailurlinfo.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [emiocintel_CL](tables/emiocintel-cl.md) | Connector | [1](tables/emiocintel-cl.md) | [1](tables/emiocintel-cl.md) | - |
| [EnrichedMicrosoft365AuditLogs](tables/enrichedmicrosoft365auditlogs.md) 📖 | Content | [1](tables/enrichedmicrosoft365auditlogs.md) | - | Workbooks (2) |
| [Entities_Data_CCF_CL](tables/entities-data-ccf-cl.md) 📖 | Connector | [1](tables/entities-data-ccf-cl.md) | [1](tables/entities-data-ccf-cl.md) | Workbooks |
| [Entities_Data_CL](tables/entities-data-cl.md) 📖 | Connector | [1](tables/entities-data-cl.md) | [1](tables/entities-data-cl.md) | Analytics, Workbooks |
| [Entity_Scoring_Data_CL](tables/entity-scoring-data-cl.md) 📖 | Connector | [1](tables/entity-scoring-data-cl.md) | [1](tables/entity-scoring-data-cl.md) | Workbooks |
| [EntraIdSignInEvents](tables/entraidsigninevents.md) 📖 | Content | [1](tables/entraidsigninevents.md) | - | Hunting |
| [EntraIdSpnSignInEvents](tables/entraidspnsigninevents.md) 📖 | Content | - | - | Hunting |
| [ErmesBrowserSecurityEvents_CL](tables/ermesbrowsersecurityevents-cl.md) | Connector | [1](tables/ermesbrowsersecurityevents-cl.md) | [1](tables/ermesbrowsersecurityevents-cl.md) | - |
| [eset_CL](tables/eset-cl.md) 📖 🔶 | Connector | [1](tables/eset-cl.md) | [1](tables/eset-cl.md) | Analytics, Workbooks |
| [ESETInspect_CL](tables/esetinspect-cl.md) 📖 🔶 | Connector | [1](tables/esetinspect-cl.md) | [1](tables/esetinspect-cl.md) | - |
| [ESETInspectV2_CL](tables/esetinspectv2-cl.md) 📖 | Connector | [1](tables/esetinspectv2-cl.md) | [1](tables/esetinspectv2-cl.md) | - |
| [ESIAPIExchangeOnlineConfig_CL](tables/esiapiexchangeonlineconfig-cl.md) 📖 🔶 | Connector | [1](tables/esiapiexchangeonlineconfig-cl.md) | [1](tables/esiapiexchangeonlineconfig-cl.md) | Workbooks |
| [ESIAPIExchangeOnPremisesConfig_CL](tables/esiapiexchangeonpremisesconfig-cl.md) 📖 🔶 | Connector | [2](tables/esiapiexchangeonpremisesconfig-cl.md) | [1](tables/esiapiexchangeonpremisesconfig-cl.md) | Workbooks |
| [ESIExchangeConfig_CL](tables/esiexchangeconfig-cl.md) 📖 🔶 | Connector | [2](tables/esiexchangeconfig-cl.md) | [1](tables/esiexchangeconfig-cl.md) | Workbooks |
| [ESIExchangeOnlineConfig_CL](tables/esiexchangeonlineconfig-cl.md) 📖 🔶 | Connector | [1](tables/esiexchangeonlineconfig-cl.md) | [1](tables/esiexchangeonlineconfig-cl.md) | Workbooks |
| [ETWEvent](tables/etwevent.md) 📖 | Docs | - | - | - |
| [Event](tables/event.md) 📖 | Connector | [21](tables/event.md) | [4](tables/event.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [eventsapplicationdata_CL](tables/eventsapplicationdata-cl.md) 📖 🔶 | Connector | [1](tables/eventsapplicationdata-cl.md) | [1](tables/eventsapplicationdata-cl.md) | Workbooks |
| [eventsauditdata_CL](tables/eventsauditdata-cl.md) 📖 🔶 | Connector | [1](tables/eventsauditdata-cl.md) | [1](tables/eventsauditdata-cl.md) | - |
| [eventsconnectiondata_CL](tables/eventsconnectiondata-cl.md) 📖 🔶 | Connector | [1](tables/eventsconnectiondata-cl.md) | [1](tables/eventsconnectiondata-cl.md) | - |
| [eventsincidentdata_CL](tables/eventsincidentdata-cl.md) 📖 🔶 | Connector | [1](tables/eventsincidentdata-cl.md) | [1](tables/eventsincidentdata-cl.md) | - |
| [eventsnetworkdata_CL](tables/eventsnetworkdata-cl.md) 📖 🔶 | Connector | [1](tables/eventsnetworkdata-cl.md) | [1](tables/eventsnetworkdata-cl.md) | - |
| [eventspagedata_CL](tables/eventspagedata-cl.md) 📖 🔶 | Connector | [1](tables/eventspagedata-cl.md) | [1](tables/eventspagedata-cl.md) | - |
| [ExchangeAssessmentRecommendation](tables/exchangeassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [ExchangeHttpProxy_CL](tables/exchangehttpproxy-cl.md) 📖 🔶 | Connector | [1](tables/exchangehttpproxy-cl.md) | [2](tables/exchangehttpproxy-cl.md) | - |
| [ExchangeOnlineAssessmentRecommendation](tables/exchangeonlineassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [ExchangeOnlineMessageTracking_CL](tables/exchangeonlinemessagetracking-cl.md) 📖 🔶 | Connector | [1](tables/exchangeonlinemessagetracking-cl.md) | [1](tables/exchangeonlinemessagetracking-cl.md) | - |
| [ExposureGraphEdges](tables/exposuregraphedges.md) 📖 | Docs | - | - | - |
| [ExposureGraphNodes](tables/exposuregraphnodes.md) 📖 | Docs | - | - | - |
| [ExtraHop_Detections_CL](tables/extrahop-detections-cl.md) 📖 | Connector | [1](tables/extrahop-detections-cl.md) | [1](tables/extrahop-detections-cl.md) | Analytics, Workbooks |

## F

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [F5Telemetry_ASM_CL](tables/f5telemetry-asm-cl.md) 📖 🔶 | Connector | [1](tables/f5telemetry-asm-cl.md) | [1](tables/f5telemetry-asm-cl.md) | Workbooks |
| [F5Telemetry_AVR_CL](tables/f5telemetry-avr-cl.md) | Content | [1](tables/f5telemetry-avr-cl.md) | - | Workbooks |
| [F5Telemetry_LTM_CL](tables/f5telemetry-ltm-cl.md) 📖 🔶 | Connector | [1](tables/f5telemetry-ltm-cl.md) | [1](tables/f5telemetry-ltm-cl.md) | Workbooks |
| [F5Telemetry_system_CL](tables/f5telemetry-system-cl.md) 📖 🔶 | Connector | [1](tables/f5telemetry-system-cl.md) | [1](tables/f5telemetry-system-cl.md) | Workbooks |
| [Failed_Indicators_CL](tables/failed-indicators-cl.md) 📖 | Schema | - | - | - |
| [Failed_Range_To_Ingest_CL](tables/failed-range-to-ingest-cl.md) 📖 | Schema | - | - | - |
| [FailedIngestion](tables/failedingestion.md) 📖 | Docs | - | - | - |
| [FCRisks_CL](tables/fcrisks-cl.md) 📖 | Connector | [1](tables/fcrisks-cl.md) | [1](tables/fcrisks-cl.md) | - |
| [feedly_indicators_CL](tables/feedly-indicators-cl.md) 📖 | Schema | - | - | - |
| [FieldEffectAROAlerts_CL](tables/fieldeffectaroalerts-cl.md) 📖 | Connector | [1](tables/fieldeffectaroalerts-cl.md) | [1](tables/fieldeffectaroalerts-cl.md) | Analytics |
| [FileMaliciousContentInfo](tables/filemaliciouscontentinfo.md) 📖 | Content | [2](tables/filemaliciouscontentinfo.md) | - | Hunting, Workbooks (2) |
| [FilewallExchange_CL](tables/filewallexchange-cl.md) 📖 | Connector | [1](tables/filewallexchange-cl.md) | [1](tables/filewallexchange-cl.md) | Analytics, Hunting, Workbooks |
| [FilewallFile_CL](tables/filewallfile-cl.md) 📖 | Connector | [1](tables/filewallfile-cl.md) | [1](tables/filewallfile-cl.md) | Analytics, Workbooks |
| [FinanceOperationsActivity_CL](tables/financeoperationsactivity-cl.md) 📖 | Connector | [1](tables/financeoperationsactivity-cl.md) | [1](tables/financeoperationsactivity-cl.md) | Analytics, custom_detection |
| [Fingerprints_Data_CL](tables/fingerprints-data-cl.md) 📖 🔶 | Content | [1](tables/fingerprints-data-cl.md) | - | Workbooks |
| [Firework_CL](tables/firework-cl.md) 📖 | Schema | - | - | - |
| [FireworkV2_CL](tables/fireworkv2-cl.md) 📖 | Connector | [1](tables/fireworkv2-cl.md) | [1](tables/fireworkv2-cl.md) | Analytics, Workbooks |
| [fluentbit_CL](tables/fluentbit-cl.md) 📖 🔶 | Connector | [1](tables/fluentbit-cl.md) | [1](tables/fluentbit-cl.md) | Analytics, Hunting, Workbooks |
| [FncEventsDetections_CL](tables/fnceventsdetections-cl.md) 📖 | Schema | - | - | - |
| [FncEventsObservation_CL](tables/fnceventsobservation-cl.md) 📖 | Schema | - | - | - |
| [FncEventsSuricata_CL](tables/fnceventssuricata-cl.md) 📖 | Schema | - | - | - |
| [ForcepointDLPEvents_CL](tables/forcepointdlpevents-cl.md) 📖 🔶 | Connector | [1](tables/forcepointdlpevents-cl.md) | [1](tables/forcepointdlpevents-cl.md) | Workbooks |
| [ForescoutComplianceStatus_CL](tables/forescoutcompliancestatus-cl.md) 📖 | Connector | [1](tables/forescoutcompliancestatus-cl.md) | [2](tables/forescoutcompliancestatus-cl.md) | Workbooks |
| [ForescoutHostProperties_CL](tables/forescouthostproperties-cl.md) 📖 | Connector | [1](tables/forescouthostproperties-cl.md) | [2](tables/forescouthostproperties-cl.md) | Analytics, Workbooks |
| [ForescoutOtAlert_CL](tables/forescoutotalert-cl.md) 📖 | Connector | [1](tables/forescoutotalert-cl.md) | [1](tables/forescoutotalert-cl.md) | Workbooks |
| [ForescoutOtAsset_CL](tables/forescoutotasset-cl.md) 📖 | Connector | [1](tables/forescoutotasset-cl.md) | [1](tables/forescoutotasset-cl.md) | Workbooks |
| [ForescoutPolicyStatus_CL](tables/forescoutpolicystatus-cl.md) 📖 | Connector | [1](tables/forescoutpolicystatus-cl.md) | [2](tables/forescoutpolicystatus-cl.md) | Workbooks |
| [FortinetFortiNdrCloudRaw_CL](tables/fortinetfortindrcloudraw-cl.md) 📖 | Connector | [1](tables/fortinetfortindrcloudraw-cl.md) | [1](tables/fortinetfortindrcloudraw-cl.md) | Analytics, Workbooks |
| [FortyTwoCrunchAPIProtectionV2](tables/fortytwocrunchapiprotectionv2.md) | Docs | - | - | - |
| [FortyTwoCrunchAPIProtectionV2_CL](tables/fortytwocrunchapiprotectionv2-cl.md) 📖 | Connector | [1](tables/fortytwocrunchapiprotectionv2-cl.md) | [1](tables/fortytwocrunchapiprotectionv2-cl.md) | Analytics, Workbooks |
| [FrendsAuditLogs_CL](tables/frendsauditlogs-cl.md) 📖 | Schema | - | - | - |
| [FunctionAppLogs](tables/functionapplogs.md) 📖 | Docs | - | - | - |

## G

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [GambitPoliciesIssues_CL](tables/gambitpoliciesissues-cl.md) 📖 | Connector | [1](tables/gambitpoliciesissues-cl.md) | [1](tables/gambitpoliciesissues-cl.md) | Analytics |
| [Garrison_ULTRARemoteLogs_CL](tables/garrison-ultraremotelogs-cl.md) 📖 | Connector | [1](tables/garrison-ultraremotelogs-cl.md) | [1](tables/garrison-ultraremotelogs-cl.md) | - |
| [GCAssets_CL](tables/gcassets-cl.md) | Content | [1](tables/gcassets-cl.md) | - | Playbooks |
| [GCIncidents_CL](tables/gcincidents-cl.md) | Content | [1](tables/gcincidents-cl.md) | - | Playbooks |
| [GCP_CDNV2_CL](tables/gcp-cdnv2-cl.md) 📖 | Schema | - | - | - |
| [GCP_CLOUDIDSV2_CL](tables/gcp-cloudidsv2-cl.md) 📖 | Schema | - | - | - |
| [GCP_DNS_CL](tables/gcp-dns-cl.md) 📖 🔶 | Connector | [1](tables/gcp-dns-cl.md) | [1](tables/gcp-dns-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [GCP_IAM_CL](tables/gcp-iam-cl.md) 📖 🔶 | Connector | [6](tables/gcp-iam-cl.md) | [1](tables/gcp-iam-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [GCP_MONITORING_CL](tables/gcp-monitoring-cl.md) 📖 🔶 | Connector | [1](tables/gcp-monitoring-cl.md) | [1](tables/gcp-monitoring-cl.md) | - |
| [GCP_MONITORINGV2_CL](tables/gcp-monitoringv2-cl.md) 📖 | Schema | - | - | - |
| [GCPApigee](tables/gcpapigee.md) 📖 | Connector | [1](tables/gcpapigee.md) | [1](tables/gcpapigee.md) | - |
| [GCPAuditLogs](tables/gcpauditlogs.md) 📖 | Connector | [2](tables/gcpauditlogs.md) | [2](tables/gcpauditlogs.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GCPCDN](tables/gcpcdn.md) 📖 | Connector | [1](tables/gcpcdn.md) | [1](tables/gcpcdn.md) | - |
| [GCPCloudRun](tables/gcpcloudrun.md) 📖 | Connector | [1](tables/gcpcloudrun.md) | [1](tables/gcpcloudrun.md) | - |
| [GCPCloudSQL](tables/gcpcloudsql.md) 📖 | Connector | [1](tables/gcpcloudsql.md) | [1](tables/gcpcloudsql.md) | - |
| [GCPComputeEngine](tables/gcpcomputeengine.md) 📖 | Connector | [1](tables/gcpcomputeengine.md) | [1](tables/gcpcomputeengine.md) | - |
| [GCPDNS](tables/gcpdns.md) 📖 | Connector | [1](tables/gcpdns.md) | [1](tables/gcpdns.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [GCPFirewallLogs](tables/gcpfirewalllogs.md) 📖 | Connector | [1](tables/gcpfirewalllogs.md) | [1](tables/gcpfirewalllogs.md) | - |
| [GCPIAM](tables/gcpiam.md) 📖 | Connector | [1](tables/gcpiam.md) | [1](tables/gcpiam.md) | Analytics, Hunting, custom_detection |
| [GCPIDS](tables/gcpids.md) 📖 | Connector | [1](tables/gcpids.md) | [1](tables/gcpids.md) | - |
| [GCPLoadBalancer](tables/gcploadbalancer.md) 📖 | Docs | - | - | - |
| [GCPLoadBalancerLogs_CL](tables/gcploadbalancerlogs-cl.md) | Connector | [1](tables/gcploadbalancerlogs-cl.md) | [1](tables/gcploadbalancerlogs-cl.md) | - |
| [GCPMonitoring](tables/gcpmonitoring.md) 📖 | Connector | [1](tables/gcpmonitoring.md) | [1](tables/gcpmonitoring.md) | - |
| [GCPNAT](tables/gcpnat.md) 📖 | Connector | [1](tables/gcpnat.md) | [1](tables/gcpnat.md) | - |
| [GCPNATAudit](tables/gcpnataudit.md) 📖 | Connector | [1](tables/gcpnataudit.md) | [1](tables/gcpnataudit.md) | - |
| [GCPResourceManager](tables/gcpresourcemanager.md) 📖 | Connector | [1](tables/gcpresourcemanager.md) | [1](tables/gcpresourcemanager.md) | - |
| [GCPVPCFlow](tables/gcpvpcflow.md) 📖 | Connector | [1](tables/gcpvpcflow.md) | [1](tables/gcpvpcflow.md) | - |
| [Gigamon_CL](tables/gigamon-cl.md) 📖 | Schema | - | - | - |
| [GigamonV2_CL](tables/gigamonv2-cl.md) 📖 | Connector | [1](tables/gigamonv2-cl.md) | [1](tables/gigamonv2-cl.md) | Workbooks |
| [GitHub_CL](tables/github-cl.md) | Content | [2](tables/github-cl.md) | - | Analytics, Hunting, Workbooks, custom_detection |
| [GitHubAdvancedSecurityAlerts_CL](tables/githubadvancedsecurityalerts-cl.md) 📖 🔶 | Connector | [1](tables/githubadvancedsecurityalerts-cl.md) | [1](tables/githubadvancedsecurityalerts-cl.md) | Workbooks |
| [GitHubAuditLogPolling_CL](tables/githubauditlogpolling-cl.md) | Connector | [3](tables/githubauditlogpolling-cl.md) | [1](tables/githubauditlogpolling-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [GitHubAuditLogsV2_CL](tables/githubauditlogsv2-cl.md) 📖 | Connector | [1](tables/githubauditlogsv2-cl.md) | [2](tables/githubauditlogsv2-cl.md) | Analytics, Hunting, custom_detection |
| [GitHubAuditLogsV3_CL](tables/githubauditlogsv3-cl.md) 📖 | Connector | [1](tables/githubauditlogsv3-cl.md) | [2](tables/githubauditlogsv3-cl.md) | Analytics, Hunting, custom_detection |
| [GitHubRepoLogs_CL](tables/githubrepologs-cl.md) | Content | [2](tables/githubrepologs-cl.md) | - | Analytics, Hunting |
| [githubscanaudit_CL](tables/githubscanaudit-cl.md) 📖 | Connector | [1](tables/githubscanaudit-cl.md) | [2](tables/githubscanaudit-cl.md) | Workbooks |
| [GKEAPIServer](tables/gkeapiserver.md) 📖 | Connector | [1](tables/gkeapiserver.md) | [1](tables/gkeapiserver.md) | - |
| [GKEApplication](tables/gkeapplication.md) 📖 | Connector | [1](tables/gkeapplication.md) | [1](tables/gkeapplication.md) | - |
| [GKEAudit](tables/gkeaudit.md) 📖 | Connector | [1](tables/gkeaudit.md) | [1](tables/gkeaudit.md) | - |
| [GKEControllerManager](tables/gkecontrollermanager.md) 📖 | Connector | [1](tables/gkecontrollermanager.md) | [1](tables/gkecontrollermanager.md) | - |
| [GKEHPADecision](tables/gkehpadecision.md) 📖 | Connector | [1](tables/gkehpadecision.md) | [1](tables/gkehpadecision.md) | - |
| [GKEScheduler](tables/gkescheduler.md) 📖 | Connector | [1](tables/gkescheduler.md) | [1](tables/gkescheduler.md) | - |
| [GoogleCloudSCC](tables/googlecloudscc.md) 📖 | Connector | [1](tables/googlecloudscc.md) | [1](tables/googlecloudscc.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [GoogleWorkspaceReports](tables/googleworkspacereports.md) 📖 | Connector | [1](tables/googleworkspacereports.md) | [2](tables/googleworkspacereports.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GoogleWorkspaceReports_CL](tables/googleworkspacereports-cl.md) 🔶 | Connector | [1](tables/googleworkspacereports-cl.md) | [1](tables/googleworkspacereports-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GraphAPIAuditEvents](tables/graphapiauditevents.md) 📖 | Docs | - | - | - |
| [GraphNotificationsActivityLogs](tables/graphnotificationsactivitylogs.md) 📖 | Docs | - | - | - |
| [GreyNoiseIPCommunity_CL](tables/greynoiseipcommunity-cl.md) | Content | [1](tables/greynoiseipcommunity-cl.md) | - | Playbooks |
| [GreyNoiseIPContext_CL](tables/greynoiseipcontext-cl.md) | Content | [1](tables/greynoiseipcontext-cl.md) | - | Playbooks |
| [GreyNoiseIPRIOT_CL](tables/greynoiseipriot-cl.md) | Content | [1](tables/greynoiseipriot-cl.md) | - | Playbooks |
| [GTI_FileScan_CL](tables/gti-filescan-cl.md) 📖 | Content | [1](tables/gti-filescan-cl.md) | - | Workbooks |
| [GTI_URLScan_CL](tables/gti-urlscan-cl.md) 📖 | Content | [1](tables/gti-urlscan-cl.md) | - | Workbooks |
| [GTI_Vulnerabilities_CL](tables/gti-vulnerabilities-cl.md) 📖 | Connector | [1](tables/gti-vulnerabilities-cl.md) | [1](tables/gti-vulnerabilities-cl.md) | Analytics, Workbooks |
| [Guardian_CL](tables/guardian-cl.md) 📖 🔶 | Content | [1](tables/guardian-cl.md) | - | Analytics |
| [GuardicoreAgents_CL](tables/guardicoreagents-cl.md) 📖 | Connector | [1](tables/guardicoreagents-cl.md) | [1](tables/guardicoreagents-cl.md) | Workbooks |
| [GuardicoreApplications_CL](tables/guardicoreapplications-cl.md) 📖 | Connector | [1](tables/guardicoreapplications-cl.md) | [1](tables/guardicoreapplications-cl.md) | Workbooks |
| [GuardicoreAssets_CL](tables/guardicoreassets-cl.md) 📖 | Connector | [1](tables/guardicoreassets-cl.md) | [1](tables/guardicoreassets-cl.md) | Workbooks |
| [GuardicoreEnrichingConnections_CL](tables/guardicoreenrichingconnections-cl.md) 📖 | Content | [1](tables/guardicoreenrichingconnections-cl.md) | - | Workbooks |
| [GuardicorePolicyRules_CL](tables/guardicorepolicyrules-cl.md) 📖 | Connector | [1](tables/guardicorepolicyrules-cl.md) | [1](tables/guardicorepolicyrules-cl.md) | Workbooks |
| [GuardicoreProcessedIncidents_CL](tables/guardicoreprocessedincidents-cl.md) 📖 | Content | [1](tables/guardicoreprocessedincidents-cl.md) | - | Workbooks |
| [GWorkspace_ReportsAPI_access_transparency_CL](tables/gworkspace-reportsapi-access-transparency-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-access-transparency-cl.md) | [1](tables/gworkspace-reportsapi-access-transparency-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_admin_CL](tables/gworkspace-reportsapi-admin-cl.md) 📖 🔶 | Connector | [1](tables/gworkspace-reportsapi-admin-cl.md) | [1](tables/gworkspace-reportsapi-admin-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_calendar_CL](tables/gworkspace-reportsapi-calendar-cl.md) 📖 🔶 | Connector | [1](tables/gworkspace-reportsapi-calendar-cl.md) | [1](tables/gworkspace-reportsapi-calendar-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_chat_CL](tables/gworkspace-reportsapi-chat-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-chat-cl.md) | [1](tables/gworkspace-reportsapi-chat-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_chrome_CL](tables/gworkspace-reportsapi-chrome-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-chrome-cl.md) | [1](tables/gworkspace-reportsapi-chrome-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_context_aware_access_CL](tables/gworkspace-reportsapi-context-aware-access-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-context-aware-access-cl.md) | [1](tables/gworkspace-reportsapi-context-aware-access-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_data_studio_CL](tables/gworkspace-reportsapi-data-studio-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-data-studio-cl.md) | [1](tables/gworkspace-reportsapi-data-studio-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_drive_CL](tables/gworkspace-reportsapi-drive-cl.md) 📖 🔶 | Connector | [1](tables/gworkspace-reportsapi-drive-cl.md) | [1](tables/gworkspace-reportsapi-drive-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_gcp_CL](tables/gworkspace-reportsapi-gcp-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-gcp-cl.md) | [1](tables/gworkspace-reportsapi-gcp-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_gplus_CL](tables/gworkspace-reportsapi-gplus-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-gplus-cl.md) | [1](tables/gworkspace-reportsapi-gplus-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_groups_CL](tables/gworkspace-reportsapi-groups-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-groups-cl.md) | [1](tables/gworkspace-reportsapi-groups-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_groups_enterprise_CL](tables/gworkspace-reportsapi-groups-enterprise-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-groups-enterprise-cl.md) | [1](tables/gworkspace-reportsapi-groups-enterprise-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_jamboard_CL](tables/gworkspace-reportsapi-jamboard-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-jamboard-cl.md) | [1](tables/gworkspace-reportsapi-jamboard-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_keep_CL](tables/gworkspace-reportsapi-keep-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-keep-cl.md) | [1](tables/gworkspace-reportsapi-keep-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_login_CL](tables/gworkspace-reportsapi-login-cl.md) 📖 🔶 | Connector | [1](tables/gworkspace-reportsapi-login-cl.md) | [1](tables/gworkspace-reportsapi-login-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_meet_CL](tables/gworkspace-reportsapi-meet-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-meet-cl.md) | [1](tables/gworkspace-reportsapi-meet-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_mobile_CL](tables/gworkspace-reportsapi-mobile-cl.md) 📖 🔶 | Connector | [1](tables/gworkspace-reportsapi-mobile-cl.md) | [1](tables/gworkspace-reportsapi-mobile-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_rules_CL](tables/gworkspace-reportsapi-rules-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-rules-cl.md) | [1](tables/gworkspace-reportsapi-rules-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_saml_CL](tables/gworkspace-reportsapi-saml-cl.md) 🔶 | Connector | [1](tables/gworkspace-reportsapi-saml-cl.md) | [1](tables/gworkspace-reportsapi-saml-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_token_CL](tables/gworkspace-reportsapi-token-cl.md) 📖 🔶 | Connector | [1](tables/gworkspace-reportsapi-token-cl.md) | [1](tables/gworkspace-reportsapi-token-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GWorkspace_ReportsAPI_user_accounts_CL](tables/gworkspace-reportsapi-user-accounts-cl.md) 📖 🔶 | Connector | [1](tables/gworkspace-reportsapi-user-accounts-cl.md) | [1](tables/gworkspace-reportsapi-user-accounts-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [GzSecurityEvents_CL](tables/gzsecurityevents-cl.md) 📖 | Connector | [1](tables/gzsecurityevents-cl.md) | [1](tables/gzsecurityevents-cl.md) | - |

## H

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [HackerViewLog_Azure_1_CL](tables/hackerviewlog-azure-1-cl.md) 📖 🔶 | Connector | [1](tables/hackerviewlog-azure-1-cl.md) | [1](tables/hackerviewlog-azure-1-cl.md) | Analytics |
| [HackerViewLog_AzureV2_CL](tables/hackerviewlog-azurev2-cl.md) 📖 | Connector | [1](tables/hackerviewlog-azurev2-cl.md) | [1](tables/hackerviewlog-azurev2-cl.md) | Analytics |
| [HalcyonAlertUpdatesV2_CL](tables/halcyonalertupdatesv2-cl.md) 📖 | Connector | [1](tables/halcyonalertupdatesv2-cl.md) | [1](tables/halcyonalertupdatesv2-cl.md) | - |
| [HalcyonEvents_CL](tables/halcyonevents-cl.md) 📖 | Connector | [1](tables/halcyonevents-cl.md) | [1](tables/halcyonevents-cl.md) | - |
| [HalcyonEventsV2_CL](tables/halcyoneventsv2-cl.md) 📖 | Connector | [1](tables/halcyoneventsv2-cl.md) | [1](tables/halcyoneventsv2-cl.md) | - |
| [HDInsightAmbariClusterAlerts](tables/hdinsightambariclusteralerts.md) 📖 | Docs | - | - | - |
| [HDInsightAmbariSystemMetrics](tables/hdinsightambarisystemmetrics.md) 📖 | Docs | - | - | - |
| [HDInsightGatewayAuditLogs](tables/hdinsightgatewayauditlogs.md) 📖 | Docs | - | - | - |
| [HDInsightHadoopAndYarnLogs](tables/hdinsighthadoopandyarnlogs.md) 📖 | Docs | - | - | - |
| [HDInsightHadoopAndYarnMetrics](tables/hdinsighthadoopandyarnmetrics.md) 📖 | Docs | - | - | - |
| [HDInsightHBaseLogs](tables/hdinsighthbaselogs.md) 📖 | Docs | - | - | - |
| [HDInsightHBaseMetrics](tables/hdinsighthbasemetrics.md) 📖 | Docs | - | - | - |
| [HDInsightHiveAndLLAPLogs](tables/hdinsighthiveandllaplogs.md) 📖 | Docs | - | - | - |
| [HDInsightHiveAndLLAPMetrics](tables/hdinsighthiveandllapmetrics.md) 📖 | Docs | - | - | - |
| [HDInsightHiveQueryAppStats](tables/hdinsighthivequeryappstats.md) 📖 | Docs | - | - | - |
| [HDInsightHiveTezAppStats](tables/hdinsighthivetezappstats.md) 📖 | Docs | - | - | - |
| [HDInsightJupyterNotebookEvents](tables/hdinsightjupyternotebookevents.md) 📖 | Docs | - | - | - |
| [HDInsightKafkaLogs](tables/hdinsightkafkalogs.md) 📖 | Docs | - | - | - |
| [HDInsightKafkaMetrics](tables/hdinsightkafkametrics.md) 📖 | Docs | - | - | - |
| [HDInsightKafkaServerLog](tables/hdinsightkafkaserverlog.md) 📖 | Docs | - | - | - |
| [HDInsightOozieLogs](tables/hdinsightoozielogs.md) 📖 | Docs | - | - | - |
| [HDInsightRangerAuditLogs](tables/hdinsightrangerauditlogs.md) 📖 | Docs | - | - | - |
| [HDInsightSecurityLogs](tables/hdinsightsecuritylogs.md) 📖 | Docs | - | - | - |
| [HDInsightSparkApplicationEvents](tables/hdinsightsparkapplicationevents.md) 📖 | Docs | - | - | - |
| [HDInsightSparkBlockManagerEvents](tables/hdinsightsparkblockmanagerevents.md) 📖 | Docs | - | - | - |
| [HDInsightSparkEnvironmentEvents](tables/hdinsightsparkenvironmentevents.md) 📖 | Docs | - | - | - |
| [HDInsightSparkExecutorEvents](tables/hdinsightsparkexecutorevents.md) 📖 | Docs | - | - | - |
| [HDInsightSparkExtraEvents](tables/hdinsightsparkextraevents.md) 📖 | Docs | - | - | - |
| [HDInsightSparkJobEvents](tables/hdinsightsparkjobevents.md) 📖 | Docs | - | - | - |
| [HDInsightSparkLogs](tables/hdinsightsparklogs.md) 📖 | Docs | - | - | - |
| [HDInsightSparkSQLExecutionEvents](tables/hdinsightsparksqlexecutionevents.md) 📖 | Docs | - | - | - |
| [HDInsightSparkStageEvents](tables/hdinsightsparkstageevents.md) 📖 | Docs | - | - | - |
| [HDInsightSparkStageTaskAccumulables](tables/hdinsightsparkstagetaskaccumulables.md) 📖 | Docs | - | - | - |
| [HDInsightSparkTaskEvents](tables/hdinsightsparktaskevents.md) 📖 | Docs | - | - | - |
| [HDInsightStormLogs](tables/hdinsightstormlogs.md) 📖 | Docs | - | - | - |
| [HDInsightStormMetrics](tables/hdinsightstormmetrics.md) 📖 | Docs | - | - | - |
| [HDInsightStormTopologyMetrics](tables/hdinsightstormtopologymetrics.md) 📖 | Docs | - | - | - |
| [Health_Data_CL](tables/health-data-cl.md) 📖 | Connector | [1](tables/health-data-cl.md) | [1](tables/health-data-cl.md) | Workbooks |
| [HealthStateChangeEvent](tables/healthstatechangeevent.md) 📖 | Docs | - | - | - |
| [Heartbeat](tables/heartbeat.md) 📖 | Connector | [12](tables/heartbeat.md) | [1](tables/heartbeat.md) | Analytics, Workbooks (2), custom_detection |
| [HorizonDBAutovacuumStats](tables/horizondbautovacuumstats.md) 📖 | Docs | - | - | - |
| [HorizonDBPgStatActivitySessions](tables/horizondbpgstatactivitysessions.md) 📖 | Docs | - | - | - |
| [HorizonDBQueryStoreQueryText](tables/horizondbquerystorequerytext.md) 📖 | Docs | - | - | - |
| [HorizonDBQueryStoreRuntimeStats](tables/horizondbquerystoreruntimestats.md) 📖 | Docs | - | - | - |
| [HorizonDBQueryStoreWaitsStats](tables/horizondbquerystorewaitsstats.md) 📖 | Docs | - | - | - |
| [HorizonDBServerLogs](tables/horizondbserverlogs.md) 📖 | Docs | - | - | - |
| [HorizonDBTransactionsStats](tables/horizondbtransactionsstats.md) 📖 | Docs | - | - | - |
| [Host_Name_Info_CL](tables/host-name-info-cl.md) 📖 🔶 | Content | [1](tables/host-name-info-cl.md) | - | Workbooks |
| [http_proxy_oab_CL](tables/http-proxy-oab-cl.md) 📖 🔶 | Content | [1](tables/http-proxy-oab-cl.md) | - | Analytics |
| [HubspotAuditLogs_CL](tables/hubspotauditlogs-cl.md) | Connector | [1](tables/hubspotauditlogs-cl.md) | [1](tables/hubspotauditlogs-cl.md) | - |
| [HubspotSecurityActivity_CL](tables/hubspotsecurityactivity-cl.md) | Connector | [1](tables/hubspotsecurityactivity-cl.md) | [1](tables/hubspotsecurityactivity-cl.md) | - |
| [HuntingBookmark](tables/huntingbookmark.md) 📖 | Content | [1](tables/huntingbookmark.md) | - | Workbooks |
| [HYASProtectDnsSecurityLogs_CL](tables/hyasprotectdnssecuritylogs-cl.md) 📖 🔶 | Connector | [1](tables/hyasprotectdnssecuritylogs-cl.md) | [1](tables/hyasprotectdnssecuritylogs-cl.md) | - |

## I

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [Identity_Data_CL](tables/identity-data-cl.md) 📖 🔶 | Content | [1](tables/identity-data-cl.md) | - | Workbooks |
| [IdentityAccountInfo](tables/identityaccountinfo.md) 📖 | Content | - | - | Workbooks |
| [IdentityDirectoryEvents](tables/identitydirectoryevents.md) 📖 | Connector | [3](tables/identitydirectoryevents.md) | [1](tables/identitydirectoryevents.md) | Hunting, Workbooks (2) |
| [IdentityEvents](tables/identityevents.md) 📖 | Docs | - | - | - |
| [IdentityInfo](tables/identityinfo.md) 📖 | Content | [20](tables/identityinfo.md) | - | Analytics, Hunting, Workbooks (2), custom_detection |
| [IdentityLogonEvents](tables/identitylogonevents.md) 📖 | Connector | [2](tables/identitylogonevents.md) | [1](tables/identitylogonevents.md) | Analytics, Hunting, Workbooks (2) |
| [IdentityQueryEvents](tables/identityqueryevents.md) 📖 | Connector | [1](tables/identityqueryevents.md) | [1](tables/identityqueryevents.md) | Hunting, Workbooks (2) |
| [Illumio_Auditable_Events_CL](tables/illumio-auditable-events-cl.md) 📖 | Connector | [1](tables/illumio-auditable-events-cl.md) | [1](tables/illumio-auditable-events-cl.md) | Analytics, Workbooks |
| [Illumio_Flow_Events_CL](tables/illumio-flow-events-cl.md) 📖 | Connector | [1](tables/illumio-flow-events-cl.md) | [1](tables/illumio-flow-events-cl.md) | Workbooks |
| [Illumio_Workloads_Summarized_API_CL](tables/illumio-workloads-summarized-api-cl.md) 📖 | Content | [1](tables/illumio-workloads-summarized-api-cl.md) | - | Workbooks |
| [IllumioFlowEventsV2_CL](tables/illumiofloweventsv2-cl.md) 📖 | Connector | [1](tables/illumiofloweventsv2-cl.md) | [1](tables/illumiofloweventsv2-cl.md) | - |
| [IllumioInsights_CL](tables/illumioinsights-cl.md) | Docs | - | - | - |
| [IllumioInsightsGraph](tables/illumioinsightsgraph.md) | Docs | - | - | - |
| [IllumioInsightsGraph_CL](tables/illumioinsightsgraph-cl.md) 📖 | Connector | [1](tables/illumioinsightsgraph-cl.md) | [1](tables/illumioinsightsgraph-cl.md) | - |
| [IllumioInsightsSummary_CL](tables/illumioinsightssummary-cl.md) 📖 | Connector | [1](tables/illumioinsightssummary-cl.md) | [1](tables/illumioinsightssummary-cl.md) | - |
| [IlumioInsights](tables/ilumioinsights.md) 📖 | Connector | [1](tables/ilumioinsights.md) | [1](tables/ilumioinsights.md) | - |
| [ImpervaWAFCloud_CL](tables/impervawafcloud-cl.md) 📖 🔶 | Connector | [1](tables/impervawafcloud-cl.md) | [1](tables/impervawafcloud-cl.md) | Analytics, Hunting, Workbooks |
| [ImpervaWAFCloudV2_CL](tables/impervawafcloudv2-cl.md) 📖 | Connector | [1](tables/impervawafcloudv2-cl.md) | [2](tables/impervawafcloudv2-cl.md) | Analytics, Hunting, Workbooks |
| [ImpervaWAFCloudV2Logs](tables/impervawafcloudv2logs.md) | Connector | [1](tables/impervawafcloudv2logs.md) | [1](tables/impervawafcloudv2logs.md) | - |
| [Incident_Enrich_Data_CL](tables/incident-enrich-data-cl.md) 📖 🔶 | Content | [1](tables/incident-enrich-data-cl.md) | - | Workbooks |
| [IncidentFileActions_CL](tables/incidentfileactions-cl.md) | Content | - | - | Playbooks |
| [IncidentProcessActions_CL](tables/incidentprocessactions-cl.md) | Content | - | - | Playbooks |
| [Infoblox_Config_Insight_Details_CL](tables/infoblox-config-insight-details-cl.md) 📖 🔶 | Content | [1](tables/infoblox-config-insight-details-cl.md) | - | Workbooks |
| [Infoblox_Config_Insights_CL](tables/infoblox-config-insights-cl.md) 📖 🔶 | Content | [1](tables/infoblox-config-insights-cl.md) | - | Workbooks |
| [Infoblox_Failed_Indicators_CL](tables/infoblox-failed-indicators-cl.md) 📖 | Schema | - | - | - |
| [InfobloxInsight_CL](tables/infobloxinsight-cl.md) 📖 | Connector | [2](tables/infobloxinsight-cl.md) | [3](tables/infobloxinsight-cl.md) | Analytics, Playbooks, Workbooks |
| [InfobloxInsightAssets_CL](tables/infobloxinsightassets-cl.md) 📖 | Content | [2](tables/infobloxinsightassets-cl.md) | - | Playbooks, Workbooks |
| [InfobloxInsightComments_CL](tables/infobloxinsightcomments-cl.md) | Content | [1](tables/infobloxinsightcomments-cl.md) | - | Playbooks, Workbooks |
| [InfobloxInsightEvents_CL](tables/infobloxinsightevents-cl.md) 📖 | Content | [2](tables/infobloxinsightevents-cl.md) | - | Playbooks, Workbooks |
| [InfobloxInsightIndicators_CL](tables/infobloxinsightindicators-cl.md) 📖 | Content | [2](tables/infobloxinsightindicators-cl.md) | - | Playbooks, Workbooks |
| [InformationProtectionLogs_CL](tables/informationprotectionlogs-cl.md) 📖 🔶 | Content | [5](tables/informationprotectionlogs-cl.md) | - | Analytics, Hunting, Workbooks (2), custom_detection |
| [InfoSecAnalytics_CL](tables/infosecanalytics-cl.md) 📖 🔶 | Connector | [1](tables/infosecanalytics-cl.md) | [1](tables/infosecanalytics-cl.md) | Workbooks |
| [InsightsMetrics](tables/insightsmetrics.md) 📖 | Content | [2](tables/insightsmetrics.md) | - | Workbooks (2) |
| [IntegrationTable_CL](tables/integrationtable-cl.md) 📖 | Connector | [1](tables/integrationtable-cl.md) | [1](tables/integrationtable-cl.md) | - |
| [IntegrationTableIncidents_CL](tables/integrationtableincidents-cl.md) 📖 | Connector | [1](tables/integrationtableincidents-cl.md) | [1](tables/integrationtableincidents-cl.md) | - |
| [IntegrationTableIncidentsV2_CL](tables/integrationtableincidentsv2-cl.md) 📖 | Connector | [1](tables/integrationtableincidentsv2-cl.md) | [1](tables/integrationtableincidentsv2-cl.md) | - |
| [IntegrationTableV2_CL](tables/integrationtablev2-cl.md) 📖 | Connector | [1](tables/integrationtablev2-cl.md) | [1](tables/integrationtablev2-cl.md) | - |
| [IntuneAuditLogs](tables/intuneauditlogs.md) 📖 | Content | [1](tables/intuneauditlogs.md) | - | Workbooks (2) |
| [IntuneDeviceComplianceOrg](tables/intunedevicecomplianceorg.md) 📖 | Content | - | - | Workbooks |
| [IntuneDevices](tables/intunedevices.md) 📖 | Content | [2](tables/intunedevices.md) | - | Analytics, Workbooks (2) |
| [IntuneOperationalLogs](tables/intuneoperationallogs.md) 📖 | Content | [1](tables/intuneoperationallogs.md) | - | Workbooks (2) |
| [iocsent_CL](tables/iocsent-cl.md) | Connector | [1](tables/iocsent-cl.md) | [1](tables/iocsent-cl.md) | - |
| [IP_Space_Info_CL](tables/ip-space-info-cl.md) 📖 🔶 | Content | [1](tables/ip-space-info-cl.md) | - | Workbooks |
| [Ipinfo_Abuse_CL](tables/ipinfo-abuse-cl.md) 📖 | Connector | [1](tables/ipinfo-abuse-cl.md) | [1](tables/ipinfo-abuse-cl.md) | - |
| [Ipinfo_ASN_CL](tables/ipinfo-asn-cl.md) 📖 | Connector | [1](tables/ipinfo-asn-cl.md) | [1](tables/ipinfo-asn-cl.md) | - |
| [Ipinfo_Carrier_CL](tables/ipinfo-carrier-cl.md) 📖 | Connector | [1](tables/ipinfo-carrier-cl.md) | [1](tables/ipinfo-carrier-cl.md) | - |
| [Ipinfo_Company_CL](tables/ipinfo-company-cl.md) 📖 | Connector | [1](tables/ipinfo-company-cl.md) | [1](tables/ipinfo-company-cl.md) | - |
| [Ipinfo_CORE_CL](tables/ipinfo-core-cl.md) 📖 | Connector | [1](tables/ipinfo-core-cl.md) | [1](tables/ipinfo-core-cl.md) | - |
| [Ipinfo_Country_CL](tables/ipinfo-country-cl.md) 📖 | Connector | [1](tables/ipinfo-country-cl.md) | [1](tables/ipinfo-country-cl.md) | - |
| [Ipinfo_Domain_CL](tables/ipinfo-domain-cl.md) 📖 | Connector | [1](tables/ipinfo-domain-cl.md) | [1](tables/ipinfo-domain-cl.md) | - |
| [Ipinfo_Location_CL](tables/ipinfo-location-cl.md) 📖 | Connector | [1](tables/ipinfo-location-cl.md) | [1](tables/ipinfo-location-cl.md) | - |
| [Ipinfo_Location_extended_CL](tables/ipinfo-location-extended-cl.md) 📖 | Connector | [1](tables/ipinfo-location-extended-cl.md) | [1](tables/ipinfo-location-extended-cl.md) | - |
| [Ipinfo_PLUS_CL](tables/ipinfo-plus-cl.md) 📖 | Connector | [1](tables/ipinfo-plus-cl.md) | [1](tables/ipinfo-plus-cl.md) | - |
| [Ipinfo_Privacy_CL](tables/ipinfo-privacy-cl.md) 📖 | Connector | [1](tables/ipinfo-privacy-cl.md) | [1](tables/ipinfo-privacy-cl.md) | - |
| [Ipinfo_Privacy_extended_CL](tables/ipinfo-privacy-extended-cl.md) 📖 | Connector | [1](tables/ipinfo-privacy-extended-cl.md) | [1](tables/ipinfo-privacy-extended-cl.md) | - |
| [Ipinfo_RESIDENTIAL_PROXY_CL](tables/ipinfo-residential-proxy-cl.md) 📖 | Connector | [1](tables/ipinfo-residential-proxy-cl.md) | [1](tables/ipinfo-residential-proxy-cl.md) | - |
| [Ipinfo_RIRWHOIS_CL](tables/ipinfo-rirwhois-cl.md) 📖 | Connector | [1](tables/ipinfo-rirwhois-cl.md) | [1](tables/ipinfo-rirwhois-cl.md) | - |
| [Ipinfo_RWHOIS_CL](tables/ipinfo-rwhois-cl.md) 📖 | Connector | [1](tables/ipinfo-rwhois-cl.md) | [1](tables/ipinfo-rwhois-cl.md) | - |
| [Ipinfo_WHOIS_ASN_CL](tables/ipinfo-whois-asn-cl.md) 📖 | Connector | [1](tables/ipinfo-whois-asn-cl.md) | [1](tables/ipinfo-whois-asn-cl.md) | - |
| [Ipinfo_WHOIS_MNT_CL](tables/ipinfo-whois-mnt-cl.md) 📖 | Connector | [1](tables/ipinfo-whois-mnt-cl.md) | [1](tables/ipinfo-whois-mnt-cl.md) | - |
| [Ipinfo_WHOIS_NET_CL](tables/ipinfo-whois-net-cl.md) 📖 | Connector | [1](tables/ipinfo-whois-net-cl.md) | [1](tables/ipinfo-whois-net-cl.md) | - |
| [Ipinfo_WHOIS_ORG_CL](tables/ipinfo-whois-org-cl.md) 📖 | Connector | [1](tables/ipinfo-whois-org-cl.md) | [1](tables/ipinfo-whois-org-cl.md) | - |
| [Ipinfo_WHOIS_POC_CL](tables/ipinfo-whois-poc-cl.md) 📖 | Connector | [1](tables/ipinfo-whois-poc-cl.md) | [1](tables/ipinfo-whois-poc-cl.md) | - |
| [Island_Admin_CL](tables/island-admin-cl.md) | Connector | [1](tables/island-admin-cl.md) | [1](tables/island-admin-cl.md) | Workbooks |
| [Island_AdminEvents_V2_CL](tables/island-adminevents-v2-cl.md) | Connector | [1](tables/island-adminevents-v2-cl.md) | [1](tables/island-adminevents-v2-cl.md) | - |
| [Island_SystemEvents_V2_CL](tables/island-systemevents-v2-cl.md) | Connector | [1](tables/island-systemevents-v2-cl.md) | [1](tables/island-systemevents-v2-cl.md) | - |
| [Island_User_CL](tables/island-user-cl.md) | Connector | [1](tables/island-user-cl.md) | [1](tables/island-user-cl.md) | Workbooks |
| [Island_UserEvents_V2_CL](tables/island-userevents-v2-cl.md) | Connector | [1](tables/island-userevents-v2-cl.md) | [1](tables/island-userevents-v2-cl.md) | - |

## J

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [jamfprotect_CL](tables/jamfprotect-cl.md) 📖 🔶 | Content | [1](tables/jamfprotect-cl.md) | - | Analytics |
| [jamfprotectalerts_CL](tables/jamfprotectalerts-cl.md) 📖 | Connector | [1](tables/jamfprotectalerts-cl.md) | [1](tables/jamfprotectalerts-cl.md) | Analytics, Workbooks |
| [jamfprotecttelemetryv1_CL](tables/jamfprotecttelemetryv1-cl.md) 📖 | Schema | - | - | - |
| [jamfprotecttelemetryv2_CL](tables/jamfprotecttelemetryv2-cl.md) 📖 | Connector | [1](tables/jamfprotecttelemetryv2-cl.md) | [1](tables/jamfprotecttelemetryv2-cl.md) | Workbooks |
| [jamfprotectunifiedlogs_CL](tables/jamfprotectunifiedlogs-cl.md) 📖 | Connector | [1](tables/jamfprotectunifiedlogs-cl.md) | [1](tables/jamfprotectunifiedlogs-cl.md) | Analytics, Workbooks |
| [JBossEvent_CL](tables/jbossevent-cl.md) | Connector | [1](tables/jbossevent-cl.md) | [1](tables/jbossevent-cl.md) | - |
| [JBossLogs_CL](tables/jbosslogs-cl.md) | Connector | [1](tables/jbosslogs-cl.md) | [1](tables/jbosslogs-cl.md) | - |
| [Jira_Audit_CL](tables/jira-audit-cl.md) 📖 🔶 | Connector | [1](tables/jira-audit-cl.md) | [1](tables/jira-audit-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [Jira_Audit_v2_CL](tables/jira-audit-v2-cl.md) 📖 | Connector | [1](tables/jira-audit-v2-cl.md) | [2](tables/jira-audit-v2-cl.md) | Analytics, Hunting, Workbooks, custom_detection |
| [JuniperIDP_CL](tables/juniperidp-cl.md) | Connector | [2](tables/juniperidp-cl.md) | [2](tables/juniperidp-cl.md) | - |

## K

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [KeeperSecurityEventNewLogs_CL](tables/keepersecurityeventnewlogs-cl.md) 📖 | Connector | [1](tables/keepersecurityeventnewlogs-cl.md) | [1](tables/keepersecurityeventnewlogs-cl.md) | Analytics, Workbooks |
| [KELA_BrandControl_Incidents_CL](tables/kela-brandcontrol-incidents-cl.md) 📖 | Connector | [1](tables/kela-brandcontrol-incidents-cl.md) | [1](tables/kela-brandcontrol-incidents-cl.md) | Analytics |
| [KELA_IdentityGuard_Incidents_CL](tables/kela-identityguard-incidents-cl.md) 📖 | Connector | [1](tables/kela-identityguard-incidents-cl.md) | [1](tables/kela-identityguard-incidents-cl.md) | Analytics |
| [KELA_Monitor_Incidents_CL](tables/kela-monitor-incidents-cl.md) 📖 | Connector | [1](tables/kela-monitor-incidents-cl.md) | [1](tables/kela-monitor-incidents-cl.md) | Analytics |
| [KeyVaults](tables/keyvaults.md) 📖 | Content | [1](tables/keyvaults.md) | - | Workbooks (2) |
| [KnowBe4Defend_CL](tables/knowbe4defend-cl.md) 📖 🔶 | Connector | [3](tables/knowbe4defend-cl.md) | [3](tables/knowbe4defend-cl.md) | Analytics, Hunting, Workbooks |
| [KubeEvents](tables/kubeevents.md) 📖 | Connector | [1](tables/kubeevents.md) | [1](tables/kubeevents.md) | - |
| [KubeEvents_CL](tables/kubeevents-cl.md) | Content | [1](tables/kubeevents-cl.md) | - | Workbooks (2) |
| [KubeHealth](tables/kubehealth.md) 📖 | Docs | - | - | - |
| [KubeMonAgentEvents](tables/kubemonagentevents.md) 📖 | Docs | - | - | - |
| [KubeNodeInventory](tables/kubenodeinventory.md) 📖 | Docs | - | - | - |
| [KubePodInventory](tables/kubepodinventory.md) 📖 | Docs | - | - | - |
| [KubePVInventory](tables/kubepvinventory.md) 📖 | Docs | - | - | - |
| [KubeServices](tables/kubeservices.md) 📖 | Docs | - | - | - |

## L

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [LAJobLogs](tables/lajoblogs.md) 📖 | Docs | - | - | - |
| [LAQueryLogs](tables/laquerylogs.md) 📖 | Content | [3](tables/laquerylogs.md) | - | Analytics, Hunting, Workbooks (2) |
| [LastPassNativePoller_CL](tables/lastpassnativepoller-cl.md) 📖 🔶 | Connector | [1](tables/lastpassnativepoller-cl.md) | [1](tables/lastpassnativepoller-cl.md) | Analytics, Hunting, Workbooks |
| [LASummaryLogs](tables/lasummarylogs.md) 📖 | Content | - | - | Workbooks |
| [LedgerTransactionLogs](tables/ledgertransactionlogs.md) 📖 | Docs | - | - | - |
| [LedgerUserDefinedLogs](tables/ledgeruserdefinedlogs.md) 📖 | Docs | - | - | - |
| [LIATrackingEvents](tables/liatrackingevents.md) 📖 | Docs | - | - | - |
| [LightningAttackPathLinks_CL](tables/lightningattackpathlinks-cl.md) 📖 | Connector | [1](tables/lightningattackpathlinks-cl.md) | [1](tables/lightningattackpathlinks-cl.md) | - |
| [LightningAttackPathLinksV2_CL](tables/lightningattackpathlinksv2-cl.md) 📖 | Connector | [1](tables/lightningattackpathlinksv2-cl.md) | [1](tables/lightningattackpathlinksv2-cl.md) | - |
| [LightningAttackPaths_CL](tables/lightningattackpaths-cl.md) 📖 | Connector | [1](tables/lightningattackpaths-cl.md) | [1](tables/lightningattackpaths-cl.md) | - |
| [LightningAttackPathsV2_CL](tables/lightningattackpathsv2-cl.md) 📖 | Connector | [1](tables/lightningattackpathsv2-cl.md) | [1](tables/lightningattackpathsv2-cl.md) | - |
| [LightningIndicatorExecutions_CL](tables/lightningindicatorexecutions-cl.md) 📖 | Connector | [1](tables/lightningindicatorexecutions-cl.md) | [1](tables/lightningindicatorexecutions-cl.md) | - |
| [LightningIndicatorExecutionsV2_CL](tables/lightningindicatorexecutionsv2-cl.md) 📖 | Connector | [1](tables/lightningindicatorexecutionsv2-cl.md) | [1](tables/lightningindicatorexecutionsv2-cl.md) | - |
| [LightningIOEResults_CL](tables/lightningioeresults-cl.md) 📖 | Connector | [1](tables/lightningioeresults-cl.md) | [1](tables/lightningioeresults-cl.md) | - |
| [LightningIOEResultsV2_CL](tables/lightningioeresultsv2-cl.md) 📖 | Connector | [1](tables/lightningioeresultsv2-cl.md) | [1](tables/lightningioeresultsv2-cl.md) | - |
| [LightningIOEsMetadata_CL](tables/lightningioesmetadata-cl.md) 📖 | Connector | [1](tables/lightningioesmetadata-cl.md) | [1](tables/lightningioesmetadata-cl.md) | - |
| [LightningIOEsMetadataV2_CL](tables/lightningioesmetadatav2-cl.md) 📖 | Connector | [1](tables/lightningioesmetadatav2-cl.md) | [1](tables/lightningioesmetadatav2-cl.md) | - |
| [LightningTier0Attackers_CL](tables/lightningtier0attackers-cl.md) 📖 | Connector | [1](tables/lightningtier0attackers-cl.md) | [1](tables/lightningtier0attackers-cl.md) | - |
| [LightningTier0AttackersV2_CL](tables/lightningtier0attackersv2-cl.md) 📖 | Connector | [1](tables/lightningtier0attackersv2-cl.md) | [1](tables/lightningtier0attackersv2-cl.md) | - |
| [LightningTier0Nodes_CL](tables/lightningtier0nodes-cl.md) 📖 | Connector | [1](tables/lightningtier0nodes-cl.md) | [1](tables/lightningtier0nodes-cl.md) | - |
| [LightningTier0NodesV2_CL](tables/lightningtier0nodesv2-cl.md) 📖 | Connector | [1](tables/lightningtier0nodesv2-cl.md) | [1](tables/lightningtier0nodesv2-cl.md) | - |
| [LinuxAudit_CL](tables/linuxaudit-cl.md) 📖 | Schema | - | - | - |
| [LinuxAuditLog](tables/linuxauditlog.md) 📖 | Docs | - | - | - |
| [Lockdown_Data_CCF_CL](tables/lockdown-data-ccf-cl.md) 📖 | Connector | [1](tables/lockdown-data-ccf-cl.md) | [1](tables/lockdown-data-ccf-cl.md) | Workbooks |
| [Lockdown_Data_CL](tables/lockdown-data-cl.md) 📖 | Connector | [1](tables/lockdown-data-cl.md) | [1](tables/lockdown-data-cl.md) | Workbooks |
| [LogicAppWorkflowRuntime](tables/logicappworkflowruntime.md) 📖 | Docs | - | - | - |
| [Lookout_CL](tables/lookout-cl.md) 📖 🔶 | Connector | [1](tables/lookout-cl.md) | [1](tables/lookout-cl.md) | Analytics |
| [LookoutCloudSecurity_CL](tables/lookoutcloudsecurity-cl.md) 📖 🔶 | Connector | [1](tables/lookoutcloudsecurity-cl.md) | [1](tables/lookoutcloudsecurity-cl.md) | - |
| [LookoutMtdV2_CL](tables/lookoutmtdv2-cl.md) 📖 | Connector | [1](tables/lookoutmtdv2-cl.md) | [1](tables/lookoutmtdv2-cl.md) | Analytics, Hunting, Workbooks |
| [LumuEvents_CL](tables/lumuevents-cl.md) 📖 | Connector | [1](tables/lumuevents-cl.md) | [1](tables/lumuevents-cl.md) | - |

## M

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [M365AuditGeneral_CL](tables/m365auditgeneral-cl.md) 📖 | Connector | [1](tables/m365auditgeneral-cl.md) | [2](tables/m365auditgeneral-cl.md) | - |
| [M365SecureScore_CL](tables/m365securescore-cl.md) | Content | [1](tables/m365securescore-cl.md) | - | Playbooks, Workbooks (2) |
| [M365SecureScoreControls_CL](tables/m365securescorecontrols-cl.md) | Content | [1](tables/m365securescorecontrols-cl.md) | - | Playbooks, Workbooks (2) |
| [MAApplication](tables/maapplication.md) 📖 | Docs | - | - | - |
| [MAApplicationHealth](tables/maapplicationhealth.md) 📖 | Docs | - | - | - |
| [MAApplicationHealthAlternativeVersions](tables/maapplicationhealthalternativeversions.md) 📖 | Docs | - | - | - |
| [MAApplicationHealthIssues](tables/maapplicationhealthissues.md) 📖 | Docs | - | - | - |
| [MAApplicationInstance](tables/maapplicationinstance.md) 📖 | Docs | - | - | - |
| [MAApplicationInstanceReadiness](tables/maapplicationinstancereadiness.md) 📖 | Docs | - | - | - |
| [MAApplicationReadiness](tables/maapplicationreadiness.md) 📖 | Docs | - | - | - |
| [MADeploymentPlan](tables/madeploymentplan.md) 📖 | Docs | - | - | - |
| [MADevice](tables/madevice.md) 📖 | Docs | - | - | - |
| [MADeviceNotEnrolled](tables/madevicenotenrolled.md) 📖 | Docs | - | - | - |
| [MADeviceNRT](tables/madevicenrt.md) 📖 | Docs | - | - | - |
| [MADeviceReadiness](tables/madevicereadiness.md) 📖 | Docs | - | - | - |
| [MADriverInstanceReadiness](tables/madriverinstancereadiness.md) 📖 | Docs | - | - | - |
| [MADriverReadiness](tables/madriverreadiness.md) 📖 | Docs | - | - | - |
| [MailGuard365_Threats_CL](tables/mailguard365-threats-cl.md) 📖 | Schema | - | - | - |
| [maillog_CL](tables/maillog-cl.md) 🔶 | Connector | [1](tables/maillog-cl.md) | [1](tables/maillog-cl.md) | Analytics, Hunting, Workbooks |
| [MailRiskEmails_CL](tables/mailriskemails-cl.md) 📖 | Schema | - | - | - |
| [MailRiskEventEmails_CL](tables/mailriskeventemails-cl.md) 📖 | Connector | [1](tables/mailriskeventemails-cl.md) | [1](tables/mailriskeventemails-cl.md) | - |
| [MalantaPlaybookAudit_CL](tables/malantaplaybookaudit-cl.md) 📖 | Content | [1](tables/malantaplaybookaudit-cl.md) | - | Analytics, Workbooks |
| [Malware_Data_CL](tables/malware-data-cl.md) 📖 | Connector | [1](tables/malware-data-cl.md) | [1](tables/malware-data-cl.md) | - |
| [Malware_data_CL](tables/malware-data-cl.md) 📖 | Schema | - | - | - |
| [MAOfficeAddin](tables/maofficeaddin.md) 📖 | Docs | - | - | - |
| [MAOfficeAddinHealthEventNRT](tables/maofficeaddinhealtheventnrt.md) 📖 | Docs | - | - | - |
| [MAOfficeAddinInstance](tables/maofficeaddininstance.md) 📖 | Docs | - | - | - |
| [MAOfficeAddinReadiness](tables/maofficeaddinreadiness.md) 📖 | Docs | - | - | - |
| [MAOfficeAppInstance](tables/maofficeappinstance.md) 📖 | Docs | - | - | - |
| [MAOfficeAppReadiness](tables/maofficeappreadiness.md) 📖 | Docs | - | - | - |
| [MAOfficeBuildInfo](tables/maofficebuildinfo.md) 📖 | Docs | - | - | - |
| [MAOfficeCurrencyAssessment](tables/maofficecurrencyassessment.md) 📖 | Docs | - | - | - |
| [MAOfficeSuiteInstance](tables/maofficesuiteinstance.md) 📖 | Docs | - | - | - |
| [MAProposedPilotDevices](tables/maproposedpilotdevices.md) 📖 | Docs | - | - | - |
| [MarkLogicAudit_CL](tables/marklogicaudit-cl.md) 📖 | Connector | [2](tables/marklogicaudit-cl.md) | [2](tables/marklogicaudit-cl.md) | - |
| [MAWindowsBuildInfo](tables/mawindowsbuildinfo.md) 📖 | Docs | - | - | - |
| [MAWindowsCurrencyAssessment](tables/mawindowscurrencyassessment.md) 📖 | Docs | - | - | - |
| [MAWindowsCurrencyAssessmentDailyCounts](tables/mawindowscurrencyassessmentdailycounts.md) 📖 | Docs | - | - | - |
| [MAWindowsDeploymentStatus](tables/mawindowsdeploymentstatus.md) 📖 | Docs | - | - | - |
| [McasShadowItReporting](tables/mcasshadowitreporting.md) 📖 | Connector | [1](tables/mcasshadowitreporting.md) | [1](tables/mcasshadowitreporting.md) | Workbooks (2) |
| [MCCEventLogs](tables/mcceventlogs.md) 📖 | Docs | - | - | - |
| [MCVPAuditLogs](tables/mcvpauditlogs.md) 📖 | Docs | - | - | - |
| [MCVPOperationLogs](tables/mcvpoperationlogs.md) 📖 | Docs | - | - | - |
| [MDBALogTable_CL](tables/mdbalogtable-cl.md) 📖 | Connector | [1](tables/mdbalogtable-cl.md) | [1](tables/mdbalogtable-cl.md) | - |
| [MDCDetectionDNSEvents](tables/mdcdetectiondnsevents.md) 📖 | Docs | - | - | - |
| [MDCDetectionFimEvents](tables/mdcdetectionfimevents.md) 📖 | Docs | - | - | - |
| [MDCDetectionGatingValidationEvents](tables/mdcdetectiongatingvalidationevents.md) 📖 | Docs | - | - | - |
| [MDCDetectionK8SApiEvents](tables/mdcdetectionk8sapievents.md) 📖 | Docs | - | - | - |
| [MDCDetectionProcessV2Events](tables/mdcdetectionprocessv2events.md) 📖 | Docs | - | - | - |
| [MDCFileIntegrityMonitoringEvents](tables/mdcfileintegritymonitoringevents.md) 📖 | Docs | - | - | - |
| [MDfEExposureScore_CL](tables/mdfeexposurescore-cl.md) | Content | [1](tables/mdfeexposurescore-cl.md) | - | Playbooks, Workbooks (2) |
| [MDfERecommendations_CL](tables/mdferecommendations-cl.md) | Content | [1](tables/mdferecommendations-cl.md) | - | Playbooks, Workbooks (2) |
| [MDfESecureScore_CL](tables/mdfesecurescore-cl.md) | Content | [1](tables/mdfesecurescore-cl.md) | - | Playbooks, Workbooks (2) |
| [MDfEVulnerabilitiesList_CL](tables/mdfevulnerabilitieslist-cl.md) | Content | [1](tables/mdfevulnerabilitieslist-cl.md) | - | Playbooks, Workbooks (2) |
| [MDPResourceLog](tables/mdpresourcelog.md) 📖 | Docs | - | - | - |
| [MenloAudit_CL](tables/menloaudit-cl.md) 📖 | Connector | [1](tables/menloaudit-cl.md) | [1](tables/menloaudit-cl.md) | - |
| [MenloBandwidth_CL](tables/menlobandwidth-cl.md) 📖 | Connector | [1](tables/menlobandwidth-cl.md) | [1](tables/menlobandwidth-cl.md) | - |
| [MenloWeb_CL](tables/menloweb-cl.md) 📖 | Connector | [1](tables/menloweb-cl.md) | [1](tables/menloweb-cl.md) | - |
| [meraki_CL](tables/meraki-cl.md) 📖 | Connector | [2](tables/meraki-cl.md) | [3](tables/meraki-cl.md) | Workbooks (2) |
| [MerakiConfigurationChanges_CL](tables/merakiconfigurationchanges-cl.md) | Content | [1](tables/merakiconfigurationchanges-cl.md) | - | Playbooks, Workbooks |
| [MerakiSecurityEvents_CL](tables/merakisecurityevents-cl.md) | Content | [1](tables/merakisecurityevents-cl.md) | - | Playbooks, Workbooks |
| [MeshControlPlane](tables/meshcontrolplane.md) 📖 | Docs | - | - | - |
| [meshStackEventLogs_CL](tables/meshstackeventlogs-cl.md) | Connector | [1](tables/meshstackeventlogs-cl.md) | [1](tables/meshstackeventlogs-cl.md) | - |
| [message_CL](tables/message-cl.md) 🔶 | Connector | [1](tables/message-cl.md) | [1](tables/message-cl.md) | Analytics, Hunting, Workbooks |
| [MessageContents](tables/messagecontents.md) 📖 | Docs | - | - | - |
| [MessageEvents](tables/messageevents.md) 📖 | Content | [2](tables/messageevents.md) | - | Hunting, Workbooks (2) |
| [MessagePostDeliveryEvents](tables/messagepostdeliveryevents.md) 📖 | Content | [2](tables/messagepostdeliveryevents.md) | - | Hunting, Workbooks (2) |
| [MessageTrackingLog_CL](tables/messagetrackinglog-cl.md) 📖 🔶 | Connector | [1](tables/messagetrackinglog-cl.md) | [2](tables/messagetrackinglog-cl.md) | - |
| [MessageUrlInfo](tables/messageurlinfo.md) 📖 | Content | [2](tables/messageurlinfo.md) | - | Hunting, Workbooks (2) |
| [MG365ThreatData_CL](tables/mg365threatdata-cl.md) 📖 | Connector | [1](tables/mg365threatdata-cl.md) | [1](tables/mg365threatdata-cl.md) | Hunting, Workbooks |
| [MicrosoftAzureBastionAuditLogs](tables/microsoftazurebastionauditlogs.md) 📖 | Content | - | - | Workbooks |
| [MicrosoftDataShareReceivedSnapshotLog](tables/microsoftdatasharereceivedsnapshotlog.md) 📖 | Docs | - | - | - |
| [MicrosoftDataShareSentSnapshotLog](tables/microsoftdatasharesentsnapshotlog.md) 📖 | Docs | - | - | - |
| [MicrosoftDataShareShareLog](tables/microsoftdatasharesharelog.md) 📖 | Docs | - | - | - |
| [MicrosoftGraphActivityLogs](tables/microsoftgraphactivitylogs.md) 📖 | Content | - | - | Workbooks |
| [MicrosoftGraphPolicyLogs](tables/microsoftgraphpolicylogs.md) 📖 | Docs | - | - | - |
| [MicrosoftHealthcareApisAuditLogs](tables/microsofthealthcareapisauditlogs.md) 📖 | Docs | - | - | - |
| [MicrosoftPurviewInformationProtection](tables/microsoftpurviewinformationprotection.md) 📖 | Connector | [7](tables/microsoftpurviewinformationprotection.md) | [1](tables/microsoftpurviewinformationprotection.md) | Workbooks (2) |
| [MicrosoftServicePrincipalSignInLogs](tables/microsoftserviceprincipalsigninlogs.md) 📖 | Docs | - | - | - |
| [MimecastAudit_CL](tables/mimecastaudit-cl.md) 📖 🔶 | Content | [1](tables/mimecastaudit-cl.md) | - | Analytics, Workbooks |
| [MimecastDLP_CL](tables/mimecastdlp-cl.md) 📖 🔶 | Connector | [1](tables/mimecastdlp-cl.md) | [1](tables/mimecastdlp-cl.md) | Analytics, Workbooks |
| [MimecastEvents_CL](tables/mimecastevents-cl.md) 📖 | Connector | [2](tables/mimecastevents-cl.md) | [1](tables/mimecastevents-cl.md) | Analytics, Workbooks |
| [MimecastHumanRisk_Attacks_CL](tables/mimecasthumanrisk-attacks-cl.md) 📖 | Connector | [1](tables/mimecasthumanrisk-attacks-cl.md) | [1](tables/mimecasthumanrisk-attacks-cl.md) | Workbooks |
| [MimecastHumanRisk_Behaviors_CL](tables/mimecasthumanrisk-behaviors-cl.md) 📖 | Connector | [1](tables/mimecasthumanrisk-behaviors-cl.md) | [1](tables/mimecasthumanrisk-behaviors-cl.md) | Workbooks |
| [MimecastHumanRisk_Individuals_CL](tables/mimecasthumanrisk-individuals-cl.md) 📖 | Connector | [1](tables/mimecasthumanrisk-individuals-cl.md) | [1](tables/mimecasthumanrisk-individuals-cl.md) | Workbooks |
| [MimecastHumanRisk_Organization_CL](tables/mimecasthumanrisk-organization-cl.md) 📖 | Connector | [1](tables/mimecasthumanrisk-organization-cl.md) | [1](tables/mimecasthumanrisk-organization-cl.md) | Workbooks |
| [MimecastSIEM_CL](tables/mimecastsiem-cl.md) 📖 🔶 | Connector | [1](tables/mimecastsiem-cl.md) | [1](tables/mimecastsiem-cl.md) | Analytics, Workbooks |
| [MimecastTTPAttachment_CL](tables/mimecastttpattachment-cl.md) 📖 🔶 | Content | [1](tables/mimecastttpattachment-cl.md) | - | Analytics, Workbooks |
| [MimecastTTPImpersonation_CL](tables/mimecastttpimpersonation-cl.md) 📖 🔶 | Content | [1](tables/mimecastttpimpersonation-cl.md) | - | Analytics, Workbooks |
| [MimecastTTPUrl_CL](tables/mimecastttpurl-cl.md) 📖 🔶 | Content | [1](tables/mimecastttpurl-cl.md) | - | Analytics, Workbooks |
| [MiroAIInteractionLogs_CL](tables/miroaiinteractionlogs-cl.md) 📖 | Connector | [1](tables/miroaiinteractionlogs-cl.md) | [1](tables/miroaiinteractionlogs-cl.md) | - |
| [MiroAuditLogs_CL](tables/miroauditlogs-cl.md) 📖 | Connector | [1](tables/miroauditlogs-cl.md) | [1](tables/miroauditlogs-cl.md) | - |
| [MiroContentLogs_CL](tables/mirocontentlogs-cl.md) 📖 | Connector | [1](tables/mirocontentlogs-cl.md) | [1](tables/mirocontentlogs-cl.md) | - |
| [MNFDeviceUpdates](tables/mnfdeviceupdates.md) 📖 | Docs | - | - | - |
| [MNFSystemSessionHistoryUpdates](tables/mnfsystemsessionhistoryupdates.md) 📖 | Docs | - | - | - |
| [MNFSystemStateMessageUpdates](tables/mnfsystemstatemessageupdates.md) 📖 | Docs | - | - | - |
| [MongoDBAudit_CL](tables/mongodbaudit-cl.md) 📖 | Connector | [2](tables/mongodbaudit-cl.md) | [2](tables/mongodbaudit-cl.md) | - |
| [MorphisecAlerts_CL](tables/morphisecalerts-cl.md) 📖 | Connector | [1](tables/morphisecalerts-cl.md) | [1](tables/morphisecalerts-cl.md) | Analytics |
| [MPCAuditLogs](tables/mpcauditlogs.md) 📖 | Docs | - | - | - |
| [MPCIngestionLogs](tables/mpcingestionlogs.md) 📖 | Docs | - | - | - |
| [MuleSoft_Cloudhub_CL](tables/mulesoft-cloudhub-cl.md) 📖 🔶 | Connector | [1](tables/mulesoft-cloudhub-cl.md) | [1](tables/mulesoft-cloudhub-cl.md) | - |
| [MuleSoftAuditLogs_CL](tables/mulesoftauditlogs-cl.md) | Content | [1](tables/mulesoftauditlogs-cl.md) | - | Playbooks |
| [MulesoftCloudhubAlerts_CL](tables/mulesoftcloudhubalerts-cl.md) 📖 | Connector | [1](tables/mulesoftcloudhubalerts-cl.md) | [1](tables/mulesoftcloudhubalerts-cl.md) | - |
| [MuleSoftCloudhubLogs_CL](tables/mulesoftcloudhublogs-cl.md) 📖 | Connector | [1](tables/mulesoftcloudhublogs-cl.md) | [1](tables/mulesoftcloudhublogs-cl.md) | - |
| [MySqlAuditLogs](tables/mysqlauditlogs.md) 📖 | Docs | - | - | - |
| [MySqlSlowLogs](tables/mysqlslowlogs.md) 📖 | Docs | - | - | - |

## N

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [NCBMBreakGlassAuditLogs](tables/ncbmbreakglassauditlogs.md) 📖 | Docs | - | - | - |
| [NCBMSecurityDefenderLogs](tables/ncbmsecuritydefenderlogs.md) 📖 | Docs | - | - | - |
| [NCBMSecurityLogs](tables/ncbmsecuritylogs.md) 📖 | Docs | - | - | - |
| [NCBMSystemLogs](tables/ncbmsystemlogs.md) 📖 | Docs | - | - | - |
| [NCCIDRACLogs](tables/nccidraclogs.md) 📖 | Docs | - | - | - |
| [NCCKubernetesAPIAuditLogs](tables/ncckubernetesapiauditlogs.md) 📖 | Docs | - | - | - |
| [NCCKubernetesLogs](tables/ncckuberneteslogs.md) 📖 | Docs | - | - | - |
| [NCCPlatformOperationsLogs](tables/nccplatformoperationslogs.md) 📖 | Docs | - | - | - |
| [NCCVMOrchestrationLogs](tables/nccvmorchestrationlogs.md) 📖 | Docs | - | - | - |
| [NCMClusterOperationsLogs](tables/ncmclusteroperationslogs.md) 📖 | Docs | - | - | - |
| [NCProtectUAL_CL](tables/ncprotectual-cl.md) 📖 🔶 | Connector | [1](tables/ncprotectual-cl.md) | [1](tables/ncprotectual-cl.md) | Workbooks |
| [NCSStorageAlerts](tables/ncsstoragealerts.md) 📖 | Docs | - | - | - |
| [NCSStorageAudits](tables/ncsstorageaudits.md) 📖 | Docs | - | - | - |
| [NCSStorageLogs](tables/ncsstoragelogs.md) 📖 | Docs | - | - | - |
| [net_assets_CL](tables/net-assets-cl.md) 📖 🔶 | Connector | [1](tables/net-assets-cl.md) | [2](tables/net-assets-cl.md) | - |
| [NetBackupAlerts_CL](tables/netbackupalerts-cl.md) 📖 🔶 | Content | [1](tables/netbackupalerts-cl.md) | - | Analytics |
| [Netclean_Incidents_CL](tables/netclean-incidents-cl.md) 📖 🔶 | Connector | [1](tables/netclean-incidents-cl.md) | [1](tables/netclean-incidents-cl.md) | Analytics, Workbooks |
| [NetcraftAdvertResult_CL](tables/netcraftadvertresult-cl.md) 📖 | Connector | [1](tables/netcraftadvertresult-cl.md) | [1](tables/netcraftadvertresult-cl.md) | Analytics, Hunting, Workbooks |
| [NetcraftAppResult_CL](tables/netcraftappresult-cl.md) 📖 | Connector | [1](tables/netcraftappresult-cl.md) | [1](tables/netcraftappresult-cl.md) | Analytics, Hunting, Workbooks |
| [NetcraftDdwIntelligence_CL](tables/netcraftddwintelligence-cl.md) 📖 | Connector | [1](tables/netcraftddwintelligence-cl.md) | [1](tables/netcraftddwintelligence-cl.md) | Analytics, Hunting, Workbooks |
| [NetcraftDomainDetection_CL](tables/netcraftdomaindetection-cl.md) 📖 | Connector | [1](tables/netcraftdomaindetection-cl.md) | [1](tables/netcraftdomaindetection-cl.md) | Analytics, Hunting, Workbooks |
| [NetcraftSearchTask_CL](tables/netcraftsearchtask-cl.md) 📖 | Connector | [1](tables/netcraftsearchtask-cl.md) | [1](tables/netcraftsearchtask-cl.md) | - |
| [NetcraftSocialResult_CL](tables/netcraftsocialresult-cl.md) 📖 | Connector | [1](tables/netcraftsocialresult-cl.md) | [1](tables/netcraftsocialresult-cl.md) | Analytics, Hunting, Workbooks |
| [NetcraftTakedown_CL](tables/netcrafttakedown-cl.md) 📖 | Connector | [1](tables/netcrafttakedown-cl.md) | [1](tables/netcrafttakedown-cl.md) | Analytics, Hunting, Workbooks |
| [netflow_CL](tables/netflow-cl.md) | Content | - | - | Workbooks |
| [Netskope_Alerts_CL](tables/netskope-alerts-cl.md) 📖 🔶 | Content | [2](tables/netskope-alerts-cl.md) | - | Workbooks |
| [Netskope_CL](tables/netskope-cl.md) 📖 🔶 | Connector | [1](tables/netskope-cl.md) | [1](tables/netskope-cl.md) | Workbooks |
| [Netskope_Events_CL](tables/netskope-events-cl.md) 📖 🔶 | Content | [2](tables/netskope-events-cl.md) | - | Workbooks |
| [Netskope_WebTX_CL](tables/netskope-webtx-cl.md) 📖 🔶 | Content | [2](tables/netskope-webtx-cl.md) | - | Workbooks |
| [Netskope_WebTx_metrics_CL](tables/netskope-webtx-metrics-cl.md) 📖 🔶 | Connector | [1](tables/netskope-webtx-metrics-cl.md) | [1](tables/netskope-webtx-metrics-cl.md) | - |
| [NetskopeAISecOps_CL](tables/netskopeaisecops-cl.md) 📖 | Connector | [1](tables/netskopeaisecops-cl.md) | [1](tables/netskopeaisecops-cl.md) | - |
| [NetskopeAlertEvents_CL](tables/netskopealertevents-cl.md) 📖 | Connector | [1](tables/netskopealertevents-cl.md) | [1](tables/netskopealertevents-cl.md) | Analytics, Workbooks |
| [NetskopeAlerts_CL](tables/netskopealerts-cl.md) 📖 | Connector | [1](tables/netskopealerts-cl.md) | [1](tables/netskopealerts-cl.md) | Analytics, Workbooks |
| [NetskopeClientStatus_CL](tables/netskopeclientstatus-cl.md) 📖 | Connector | [1](tables/netskopeclientstatus-cl.md) | [1](tables/netskopeclientstatus-cl.md) | Analytics, Workbooks |
| [NetskopeEventsApplication_CL](tables/netskopeeventsapplication-cl.md) 📖 | Connector | [1](tables/netskopeeventsapplication-cl.md) | [1](tables/netskopeeventsapplication-cl.md) | Workbooks |
| [NetskopeEventsAudit_CL](tables/netskopeeventsaudit-cl.md) 📖 | Connector | [1](tables/netskopeeventsaudit-cl.md) | [1](tables/netskopeeventsaudit-cl.md) | - |
| [NetskopeEventsConnection_CL](tables/netskopeeventsconnection-cl.md) 📖 | Connector | [1](tables/netskopeeventsconnection-cl.md) | [1](tables/netskopeeventsconnection-cl.md) | - |
| [NetskopeEventsDLP_CL](tables/netskopeeventsdlp-cl.md) 📖 | Connector | [1](tables/netskopeeventsdlp-cl.md) | [1](tables/netskopeeventsdlp-cl.md) | - |
| [NetskopeEventsEndpoint_CL](tables/netskopeeventsendpoint-cl.md) 📖 | Connector | [1](tables/netskopeeventsendpoint-cl.md) | [1](tables/netskopeeventsendpoint-cl.md) | - |
| [NetskopeEventsInfrastructure_CL](tables/netskopeeventsinfrastructure-cl.md) 📖 | Connector | [1](tables/netskopeeventsinfrastructure-cl.md) | [1](tables/netskopeeventsinfrastructure-cl.md) | - |
| [NetskopeEventsNetwork_CL](tables/netskopeeventsnetwork-cl.md) 📖 | Connector | [1](tables/netskopeeventsnetwork-cl.md) | [1](tables/netskopeeventsnetwork-cl.md) | - |
| [NetskopeEventsPage_CL](tables/netskopeeventspage-cl.md) 📖 | Connector | [1](tables/netskopeeventspage-cl.md) | [1](tables/netskopeeventspage-cl.md) | - |
| [NetskopeWebTransactions_CL](tables/netskopewebtransactions-cl.md) 📖 | Connector | [2](tables/netskopewebtransactions-cl.md) | [1](tables/netskopewebtransactions-cl.md) | Analytics, Workbooks |
| [NetskopeWebtxData_CL](tables/netskopewebtxdata-cl.md) 📖 🔶 | Connector | [1](tables/netskopewebtxdata-cl.md) | [1](tables/netskopewebtxdata-cl.md) | Workbooks |
| [NetskopeWebtxErrors_CL](tables/netskopewebtxerrors-cl.md) 📖 🔶 | Connector | [1](tables/netskopewebtxerrors-cl.md) | [1](tables/netskopewebtxerrors-cl.md) | Analytics |
| [NetworkAccessAlerts](tables/networkaccessalerts.md) 📖 | Content | - | - | Workbooks |
| [NetworkAccessConnectionEvents](tables/networkaccessconnectionevents.md) 📖 | Content | - | - | Workbooks |
| [NetworkAccessGenerativeAIInsights](tables/networkaccessgenerativeaiinsights.md) 📖 | Content | [1](tables/networkaccessgenerativeaiinsights.md) | - | Workbooks (2) |
| [NetworkAccessTraffic](tables/networkaccesstraffic.md) 📖 | Connector | [2](tables/networkaccesstraffic.md) | [1](tables/networkaccesstraffic.md) | Analytics, Workbooks (2), custom_detection |
| [NetworkCustomAnalytics_CL](tables/networkcustomanalytics-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_country_CL](tables/networkcustomanalytics-country-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-country-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_countryV1_CL](tables/networkcustomanalytics-countryv1-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-countryv1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_ip_CL](tables/networkcustomanalytics-ip-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-ip-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_ipV1_CL](tables/networkcustomanalytics-ipv1-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-ipv1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_protocol_CL](tables/networkcustomanalytics-protocol-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-protocol-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_protocolV1_CL](tables/networkcustomanalytics-protocolv1-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-protocolv1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_rule_CL](tables/networkcustomanalytics-rule-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-rule-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_ruleV1_CL](tables/networkcustomanalytics-rulev1-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-rulev1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_source_port_CL](tables/networkcustomanalytics-source-port-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-source-port-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_source_portV1_CL](tables/networkcustomanalytics-source-portv1-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-source-portv1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_sourceInfo_CL](tables/networkcustomanalytics-sourceinfo-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-sourceinfo-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_sourceInfoV1_CL](tables/networkcustomanalytics-sourceinfov1-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-sourceinfov1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_threat_CL](tables/networkcustomanalytics-threat-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-threat-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_threat_ioc_CL](tables/networkcustomanalytics-threat-ioc-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-threat-ioc-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_threat_iocV1_CL](tables/networkcustomanalytics-threat-iocv1-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-threat-iocv1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalytics_threatV1_CL](tables/networkcustomanalytics-threatv1-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalytics-threatv1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkCustomAnalyticsV1_CL](tables/networkcustomanalyticsv1-cl.md) 📖 🔶 | Content | [1](tables/networkcustomanalyticsv1-cl.md) | - | Analytics, Hunting, Playbooks, Workbooks |
| [NetworkMonitoring](tables/networkmonitoring.md) 📖 | Docs | - | - | - |
| [NetworkSessions](tables/networksessions.md) 📖 | Docs | - | - | - |
| [NetworkSummary_Country_CL](tables/networksummary-country-cl.md) | Content | [1](tables/networksummary-country-cl.md) | - | Workbooks |
| [NetworkSummary_IP_CL](tables/networksummary-ip-cl.md) | Content | [1](tables/networksummary-ip-cl.md) | - | Workbooks |
| [NetworkSummary_Protocol_CL](tables/networksummary-protocol-cl.md) 📖 | Content | [1](tables/networksummary-protocol-cl.md) | - | Analytics, Hunting, Workbooks |
| [NetworkSummary_Result_CL](tables/networksummary-result-cl.md) | Content | [1](tables/networksummary-result-cl.md) | - | Workbooks |
| [NetworkSummary_Rule_CL](tables/networksummary-rule-cl.md) | Content | [1](tables/networksummary-rule-cl.md) | - | Workbooks |
| [NetworkSummary_Source_Port_CL](tables/networksummary-source-port-cl.md) | Content | [1](tables/networksummary-source-port-cl.md) | - | Workbooks |
| [NetworkSummary_SourceInfo_CL](tables/networksummary-sourceinfo-cl.md) | Content | [1](tables/networksummary-sourceinfo-cl.md) | - | Workbooks |
| [NetworkSummary_Threat_CL](tables/networksummary-threat-cl.md) | Content | [1](tables/networksummary-threat-cl.md) | - | Workbooks |
| [NetworkSummary_Threat_IOC_CL](tables/networksummary-threat-ioc-cl.md) | Content | [1](tables/networksummary-threat-ioc-cl.md) | - | Workbooks |
| [NexposeInsightVMCloud_assets_CL](tables/nexposeinsightvmcloud-assets-cl.md) 📖 🔶 | Connector | [1](tables/nexposeinsightvmcloud-assets-cl.md) | [1](tables/nexposeinsightvmcloud-assets-cl.md) | - |
| [NexposeInsightVMCloud_vulnerabilities_CL](tables/nexposeinsightvmcloud-vulnerabilities-cl.md) 📖 🔶 | Connector | [1](tables/nexposeinsightvmcloud-vulnerabilities-cl.md) | [1](tables/nexposeinsightvmcloud-vulnerabilities-cl.md) | - |
| [NGINX_CL](tables/nginx-cl.md) 📖 | Connector | [2](tables/nginx-cl.md) | [2](tables/nginx-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [NginxUpstreamUpdateLogs](tables/nginxupstreamupdatelogs.md) 📖 | Docs | - | - | - |
| [NGXOperationLogs](tables/ngxoperationlogs.md) 📖 | Docs | - | - | - |
| [NGXSecurityLogs](tables/ngxsecuritylogs.md) 📖 | Docs | - | - | - |
| [NonameAPISecurityAlert_CL](tables/nonameapisecurityalert-cl.md) 📖 🔶 | Connector | [1](tables/nonameapisecurityalert-cl.md) | [1](tables/nonameapisecurityalert-cl.md) | - |
| [NordPassEventLogs_CL](tables/nordpasseventlogs-cl.md) 📖 | Connector | [1](tables/nordpasseventlogs-cl.md) | [1](tables/nordpasseventlogs-cl.md) | Analytics |
| [NordStellar_CL](tables/nordstellar-cl.md) 📖 | Connector | [1](tables/nordstellar-cl.md) | [1](tables/nordstellar-cl.md) | - |
| [NSPAccessLogs](tables/nspaccesslogs.md) 📖 | Docs | - | - | - |
| [NTAInsights](tables/ntainsights.md) 📖 | Docs | - | - | - |
| [NTAIpDetails](tables/ntaipdetails.md) 📖 | Docs | - | - | - |
| [NTANetAnalytics](tables/ntanetanalytics.md) 📖 ➕ | Content | - | - | Workbooks |
| [NTANspRuleRecommendation](tables/ntansprulerecommendation.md) 📖 | Docs | - | - | - |
| [NTARuleRecommendation](tables/ntarulerecommendation.md) 📖 | Docs | - | - | - |
| [NTATopologyDetails](tables/ntatopologydetails.md) 📖 | Docs | - | - | - |
| [NWConnectionMonitorDestinationListenerResult](tables/nwconnectionmonitordestinationlistenerresult.md) 📖 | Docs | - | - | - |
| [NWConnectionMonitorDNSResult](tables/nwconnectionmonitordnsresult.md) 📖 | Docs | - | - | - |
| [NWConnectionMonitorPathResult](tables/nwconnectionmonitorpathresult.md) 📖 | Docs | - | - | - |
| [NWConnectionMonitorTestResult](tables/nwconnectionmonitortestresult.md) 📖 | Docs | - | - | - |
| [NWPacketCaptureDnsQuery](tables/nwpacketcapturednsquery.md) 📖 | Docs | - | - | - |
| [NWPacketCaptureHttpTransaction](tables/nwpacketcapturehttptransaction.md) 📖 | Docs | - | - | - |
| [NWPacketCaptureNetworkSession](tables/nwpacketcapturenetworksession.md) 📖 | Docs | - | - | - |
| [NWPacketCaptureTlsSession](tables/nwpacketcapturetlssession.md) 📖 | Docs | - | - | - |
| [NXLog_DNS_Server_CL](tables/nxlog-dns-server-cl.md) 📖 | Schema | - | - | - |
| [NXLogFIM_CL](tables/nxlogfim-cl.md) 📖 | Schema | - | - | - |

## O

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [O365API_CL](tables/o365api-cl.md) | Content | [1](tables/o365api-cl.md) | - | Playbooks |
| [OAuthAppInfo](tables/oauthappinfo.md) 📖 | Docs | - | - | - |
| [ObsidianActivity_CL](tables/obsidianactivity-cl.md) 📖 | Connector | [1](tables/obsidianactivity-cl.md) | [1](tables/obsidianactivity-cl.md) | - |
| [ObsidianThreat_CL](tables/obsidianthreat-cl.md) 📖 | Connector | [1](tables/obsidianthreat-cl.md) | [1](tables/obsidianthreat-cl.md) | - |
| [OCI_Logs_CL](tables/oci-logs-cl.md) 📖 🔶 | Connector | [1](tables/oci-logs-cl.md) | [1](tables/oci-logs-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [OCI_LogsV2_CL](tables/oci-logsv2-cl.md) 📖 🔶 | Connector | [1](tables/oci-logsv2-cl.md) | [1](tables/oci-logsv2-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [ODSPFiles](tables/odspfiles.md) 📖 | Docs | - | - | - |
| [OEPAirFlowTask](tables/oepairflowtask.md) 📖 | Docs | - | - | - |
| [OEPAuditLogs](tables/oepauditlogs.md) 📖 | Docs | - | - | - |
| [OEPDataplaneLogs](tables/oepdataplanelogs.md) 📖 | Docs | - | - | - |
| [OEPElasticOperator](tables/oepelasticoperator.md) 📖 | Docs | - | - | - |
| [OEPElasticsearch](tables/oepelasticsearch.md) 📖 | Docs | - | - | - |
| [OEWAuditLogs](tables/oewauditlogs.md) 📖 | Docs | - | - | - |
| [OEWExperimentAssignmentSummary](tables/oewexperimentassignmentsummary.md) 📖 | Docs | - | - | - |
| [OEWExperimentScorecardMetricPairs](tables/oewexperimentscorecardmetricpairs.md) 📖 | Docs | - | - | - |
| [OEWExperimentScorecards](tables/oewexperimentscorecards.md) 📖 | Docs | - | - | - |
| [OfficeActivity](tables/officeactivity.md) 📖 | Connector | [27](tables/officeactivity.md) | [1](tables/officeactivity.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Okta_CL](tables/okta-cl.md) 📖 🔶 | Connector | [1](tables/okta-cl.md) | [1](tables/okta-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Okta_Events_CL](tables/okta-events-cl.md) | Content | [1](tables/okta-events-cl.md) | - | Playbooks |
| [OktaNativePoller_CL](tables/oktanativepoller-cl.md) | Connector | [1](tables/oktanativepoller-cl.md) | [1](tables/oktanativepoller-cl.md) | - |
| [OktaSystemLogs](tables/oktasystemlogs.md) 📖 | Docs | - | - | - |
| [OktaV2_CL](tables/oktav2-cl.md) 📖 | Connector | [1](tables/oktav2-cl.md) | [1](tables/oktav2-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [OLPSupplyChainEntityOperations](tables/olpsupplychainentityoperations.md) 📖 | Docs | - | - | - |
| [OLPSupplyChainEvents](tables/olpsupplychainevents.md) 📖 | Docs | - | - | - |
| [Onapsis_Defend_CL](tables/onapsis-defend-cl.md) 📖 | Connector | [1](tables/onapsis-defend-cl.md) | [2](tables/onapsis-defend-cl.md) | - |
| [OneActivities_CL](tables/oneactivities-cl.md) | Connector | [1](tables/oneactivities-cl.md) | [2](tables/oneactivities-cl.md) | - |
| [OneAgents_CL](tables/oneagents-cl.md) | Connector | [1](tables/oneagents-cl.md) | [2](tables/oneagents-cl.md) | - |
| [OneAlerts_CL](tables/onealerts-cl.md) | Connector | [1](tables/onealerts-cl.md) | [1](tables/onealerts-cl.md) | - |
| [OneAlertsV2_CL](tables/onealertsv2-cl.md) | Connector | [1](tables/onealertsv2-cl.md) | [1](tables/onealertsv2-cl.md) | - |
| [OneGroups_CL](tables/onegroups-cl.md) | Connector | [1](tables/onegroups-cl.md) | [2](tables/onegroups-cl.md) | - |
| [OneLogin_CL](tables/onelogin-cl.md) 📖 🔶 | Connector | [1](tables/onelogin-cl.md) | [1](tables/onelogin-cl.md) | - |
| [OneLoginEventsV2_CL](tables/onelogineventsv2-cl.md) 📖 | Connector | [1](tables/onelogineventsv2-cl.md) | [2](tables/onelogineventsv2-cl.md) | - |
| [OneLoginUsersV2_CL](tables/oneloginusersv2-cl.md) 📖 | Connector | [1](tables/oneloginusersv2-cl.md) | [2](tables/oneloginusersv2-cl.md) | - |
| [OnePasswordEventLogs_CL](tables/onepasswordeventlogs-cl.md) 📖 | Connector | [1](tables/onepasswordeventlogs-cl.md) | [2](tables/onepasswordeventlogs-cl.md) | Analytics, Workbooks |
| [OneThreats_CL](tables/onethreats-cl.md) | Connector | [1](tables/onethreats-cl.md) | [2](tables/onethreats-cl.md) | - |
| [OneTrustMetadataV3_CL](tables/onetrustmetadatav3-cl.md) 📖 | Connector | [1](tables/onetrustmetadatav3-cl.md) | [1](tables/onetrustmetadatav3-cl.md) | - |
| [Open_Ports_Data_CL](tables/open-ports-data-cl.md) 📖 🔶 | Content | [1](tables/open-ports-data-cl.md) | - | Workbooks |
| [OpenAIAuditLogs](tables/openaiauditlogs.md) | Docs | - | - | - |
| [OpenAIAuditLogs_CL](tables/openaiauditlogs-cl.md) 📖 | Connector | [1](tables/openaiauditlogs-cl.md) | [1](tables/openaiauditlogs-cl.md) | - |
| [Operation](tables/operation.md) 📖 | Content | [7](tables/operation.md) | - | Analytics, Hunting, Workbooks (2) |
| [OracleCloudDatabase](tables/oracleclouddatabase.md) 📖 | Docs | - | - | - |
| [OracleWebLogicServer_CL](tables/oracleweblogicserver-cl.md) 📖 | Connector | [2](tables/oracleweblogicserver-cl.md) | [2](tables/oracleweblogicserver-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [OrcaAlerts_CL](tables/orcaalerts-cl.md) 📖 | Connector | [1](tables/orcaalerts-cl.md) | [2](tables/orcaalerts-cl.md) | Workbooks |
| [OTelEvents](tables/otelevents.md) 📖 | Docs | - | - | - |
| [OTelLogs](tables/otellogs.md) 📖 | Docs | - | - | - |
| [OTelResources](tables/otelresources.md) 📖 | Docs | - | - | - |
| [OTelSpans](tables/otelspans.md) 📖 | Docs | - | - | - |
| [OTelTraces](tables/oteltraces.md) 📖 | Docs | - | - | - |
| [OTelTracesAgent](tables/oteltracesagent.md) 📖 | Docs | - | - | - |

## P

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [PaloAltoCortexXDR_Alerts_CL](tables/paloaltocortexxdr-alerts-cl.md) 📖 | Connector | [1](tables/paloaltocortexxdr-alerts-cl.md) | [1](tables/paloaltocortexxdr-alerts-cl.md) | - |
| [PaloAltoCortexXDR_Audit_Agent_CL](tables/paloaltocortexxdr-audit-agent-cl.md) 📖 | Connector | [1](tables/paloaltocortexxdr-audit-agent-cl.md) | [1](tables/paloaltocortexxdr-audit-agent-cl.md) | - |
| [PaloAltoCortexXDR_Audit_Management_CL](tables/paloaltocortexxdr-audit-management-cl.md) 📖 | Connector | [1](tables/paloaltocortexxdr-audit-management-cl.md) | [1](tables/paloaltocortexxdr-audit-management-cl.md) | - |
| [PaloAltoCortexXDR_Endpoints_CL](tables/paloaltocortexxdr-endpoints-cl.md) 📖 | Connector | [1](tables/paloaltocortexxdr-endpoints-cl.md) | [1](tables/paloaltocortexxdr-endpoints-cl.md) | - |
| [PaloAltoCortexXDR_Incidents_CL](tables/paloaltocortexxdr-incidents-cl.md) 📖 | Connector | [1](tables/paloaltocortexxdr-incidents-cl.md) | [1](tables/paloaltocortexxdr-incidents-cl.md) | Analytics |
| [PaloAltoPrismaCloudAlert_CL](tables/paloaltoprismacloudalert-cl.md) 📖 🔶 | Connector | [1](tables/paloaltoprismacloudalert-cl.md) | [1](tables/paloaltoprismacloudalert-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [PaloAltoPrismaCloudAlertV2_CL](tables/paloaltoprismacloudalertv2-cl.md) 📖 | Connector | [1](tables/paloaltoprismacloudalertv2-cl.md) | [1](tables/paloaltoprismacloudalertv2-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [PaloAltoPrismaCloudAudit_CL](tables/paloaltoprismacloudaudit-cl.md) 📖 🔶 | Connector | [1](tables/paloaltoprismacloudaudit-cl.md) | [1](tables/paloaltoprismacloudaudit-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [PaloAltoPrismaCloudAuditV2_CL](tables/paloaltoprismacloudauditv2-cl.md) 📖 | Connector | [1](tables/paloaltoprismacloudauditv2-cl.md) | [1](tables/paloaltoprismacloudauditv2-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [PanoraysCompanyFindingPOC_CL](tables/panorayscompanyfindingpoc-cl.md) 📖 | Connector | [1](tables/panorayscompanyfindingpoc-cl.md) | [2](tables/panorayscompanyfindingpoc-cl.md) | - |
| [PartnerRiskEvents](tables/partnerriskevents.md) 📖 | Connector | [1](tables/partnerriskevents.md) | [1](tables/partnerriskevents.md) | - |
| [Pathlock_TDnR_CL](tables/pathlock-tdnr-cl.md) 📖 | Connector | [1](tables/pathlock-tdnr-cl.md) | [2](tables/pathlock-tdnr-cl.md) | Analytics |
| [PaymentHsmHardwareOperationAuditLogs](tables/paymenthsmhardwareoperationauditlogs.md) 📖 | Docs | - | - | - |
| [PDNS_Data_CL](tables/pdns-data-cl.md) 📖 🔶 | Content | [1](tables/pdns-data-cl.md) | - | Workbooks |
| [PDNSBlockData_CL](tables/pdnsblockdata-cl.md) 🔶 | Connector | [1](tables/pdnsblockdata-cl.md) | [1](tables/pdnsblockdata-cl.md) | - |
| [Perf](tables/perf.md) 📖 | Content | [3](tables/perf.md) | - | Workbooks |
| [PerfInsightsFindings](tables/perfinsightsfindings.md) 📖 | Docs | - | - | - |
| [PerfInsightsImpactedResources](tables/perfinsightsimpactedresources.md) 📖 | Docs | - | - | - |
| [PerfInsightsRun](tables/perfinsightsrun.md) 📖 | Docs | - | - | - |
| [Perimeter81_CL](tables/perimeter81-cl.md) 📖 🔶 | Connector | [1](tables/perimeter81-cl.md) | [1](tables/perimeter81-cl.md) | Workbooks |
| [Perimeter81ActivityLogsV2_CL](tables/perimeter81activitylogsv2-cl.md) 📖 | Connector | [1](tables/perimeter81activitylogsv2-cl.md) | [1](tables/perimeter81activitylogsv2-cl.md) | - |
| [PFTitleAuditLogs](tables/pftitleauditlogs.md) 📖 | Docs | - | - | - |
| [PGSQLAutovacuumStats](tables/pgsqlautovacuumstats.md) 📖 | Docs | - | - | - |
| [PGSQLDbTransactionsStats](tables/pgsqldbtransactionsstats.md) 📖 | Docs | - | - | - |
| [PGSQLPgBouncer](tables/pgsqlpgbouncer.md) 📖 | Docs | - | - | - |
| [PGSQLPgStatActivitySessions](tables/pgsqlpgstatactivitysessions.md) 📖 | Docs | - | - | - |
| [PGSQLQueryStoreQueryText](tables/pgsqlquerystorequerytext.md) 📖 | Docs | - | - | - |
| [PGSQLQueryStoreRuntime](tables/pgsqlquerystoreruntime.md) 📖 | Docs | - | - | - |
| [PGSQLQueryStoreWaits](tables/pgsqlquerystorewaits.md) 📖 | Docs | - | - | - |
| [PGSQLServerLogs](tables/pgsqlserverlogs.md) 📖 | Docs | - | - | - |
| [Phosphorus_CL](tables/phosphorus-cl.md) | Connector | [1](tables/phosphorus-cl.md) | [1](tables/phosphorus-cl.md) | - |
| [PingOne_AuditActivitiesV2_CL](tables/pingone-auditactivitiesv2-cl.md) | Connector | [1](tables/pingone-auditactivitiesv2-cl.md) | [1](tables/pingone-auditactivitiesv2-cl.md) | - |
| [PolySwarmSandbox_CL](tables/polyswarmsandbox-cl.md) 📖 | Content | [1](tables/polyswarmsandbox-cl.md) | - | Analytics, Workbooks |
| [PostgreSQL_CL](tables/postgresql-cl.md) 📖 | Connector | [2](tables/postgresql-cl.md) | [2](tables/postgresql-cl.md) | - |
| [PowerAppsActivity](tables/powerappsactivity.md) 📖 | Docs | - | - | - |
| [PowerAutomateActivity](tables/powerautomateactivity.md) 📖 ➕ | Connector | [1](tables/powerautomateactivity.md) | [1](tables/powerautomateactivity.md) | Analytics, custom_detection |
| [PowerBIActivity](tables/powerbiactivity.md) 📖 | Connector | [1](tables/powerbiactivity.md) | [1](tables/powerbiactivity.md) | Workbooks (2) |
| [PowerBIDatasetsTenant](tables/powerbidatasetstenant.md) 📖 | Docs | - | - | - |
| [PowerBIDatasetsWorkspace](tables/powerbidatasetsworkspace.md) 📖 | Docs | - | - | - |
| [PowerPlatformAdminActivity](tables/powerplatformadminactivity.md) 📖 ➕ | Connector | [1](tables/powerplatformadminactivity.md) | [1](tables/powerplatformadminactivity.md) | Analytics, Hunting, custom_detection |
| [PowerPlatformConnectorActivity](tables/powerplatformconnectoractivity.md) 📖 | Docs | - | - | - |
| [PowerPlatformDlpActivity](tables/powerplatformdlpactivity.md) 📖 | Docs | - | - | - |
| [PQCEngine_CL](tables/pqcengine-cl.md) 📖 | Connector | [1](tables/pqcengine-cl.md) | [1](tables/pqcengine-cl.md) | Analytics, Workbooks |
| [PQCProxy_CL](tables/pqcproxy-cl.md) 📖 | Connector | [1](tables/pqcproxy-cl.md) | [1](tables/pqcproxy-cl.md) | Analytics, Workbooks |
| [PQCVPNOverlay_CL](tables/pqcvpnoverlay-cl.md) 📖 | Connector | [1](tables/pqcvpnoverlay-cl.md) | [1](tables/pqcvpnoverlay-cl.md) | Analytics, Workbooks |
| [PQReadiness_CL](tables/pqreadiness-cl.md) 📖 | Connector | [2](tables/pqreadiness-cl.md) | [2](tables/pqreadiness-cl.md) | Analytics, Workbooks |
| [prancer_CL](tables/prancer-cl.md) 📖 🔶 | Connector | [1](tables/prancer-cl.md) | [1](tables/prancer-cl.md) | Analytics, Hunting, Workbooks |
| [PreAuthenticationDiscoveryLogs](tables/preauthenticationdiscoverylogs.md) 📖 | Docs | - | - | - |
| [Prisma_CL](tables/prisma-cl.md) | Content | [1](tables/prisma-cl.md) | - | Playbooks |
| [PrismaCloudCompute_CL](tables/prismacloudcompute-cl.md) 🔶 | Connector | [1](tables/prismacloudcompute-cl.md) | [2](tables/prismacloudcompute-cl.md) | - |
| [PrivaraUnmaskIndicators_CL](tables/privaraunmaskindicators-cl.md) 📖 | Connector | [1](tables/privaraunmaskindicators-cl.md) | [1](tables/privaraunmaskindicators-cl.md) | Analytics, Hunting, Workbooks |
| [PrivaraUnmaskJobs_CL](tables/privaraunmaskjobs-cl.md) 📖 | Connector | [1](tables/privaraunmaskjobs-cl.md) | [1](tables/privaraunmaskjobs-cl.md) | Hunting, Workbooks |
| [PRODAFTUstaCompromisedCards_CL](tables/prodaftustacompromisedcards-cl.md) 📖 | Connector | [1](tables/prodaftustacompromisedcards-cl.md) | [1](tables/prodaftustacompromisedcards-cl.md) | Analytics, Hunting, Workbooks |
| [PRODAFTUstaCompromisedCredentials_CL](tables/prodaftustacompromisedcredentials-cl.md) 📖 | Connector | [1](tables/prodaftustacompromisedcredentials-cl.md) | [1](tables/prodaftustacompromisedcredentials-cl.md) | Analytics, Hunting, Workbooks |
| [ProjectActivity](tables/projectactivity.md) 📖 | Connector | [1](tables/projectactivity.md) | [1](tables/projectactivity.md) | - |
| [ProofpointPOD_maillog_CL](tables/proofpointpod-maillog-cl.md) 📖 🔶 | Connector | [1](tables/proofpointpod-maillog-cl.md) | [1](tables/proofpointpod-maillog-cl.md) | Analytics, Hunting, Workbooks |
| [ProofpointPOD_message_CL](tables/proofpointpod-message-cl.md) 📖 🔶 | Connector | [1](tables/proofpointpod-message-cl.md) | [1](tables/proofpointpod-message-cl.md) | Analytics, Hunting, Workbooks |
| [ProofpointPODMailLog_CL](tables/proofpointpodmaillog-cl.md) 📖 | Connector | [1](tables/proofpointpodmaillog-cl.md) | [2](tables/proofpointpodmaillog-cl.md) | Analytics, Hunting, Workbooks |
| [ProofpointPODMessage_CL](tables/proofpointpodmessage-cl.md) 📖 | Connector | [1](tables/proofpointpodmessage-cl.md) | [2](tables/proofpointpodmessage-cl.md) | Analytics, Hunting, Workbooks |
| [ProofPointTAPClicksBlocked_CL](tables/proofpointtapclicksblocked-cl.md) 📖 🔶 | Connector | [1](tables/proofpointtapclicksblocked-cl.md) | [1](tables/proofpointtapclicksblocked-cl.md) | Workbooks |
| [ProofPointTAPClicksBlockedV2_CL](tables/proofpointtapclicksblockedv2-cl.md) 📖 | Connector | [1](tables/proofpointtapclicksblockedv2-cl.md) | [1](tables/proofpointtapclicksblockedv2-cl.md) | Workbooks |
| [ProofPointTAPClicksPermitted_CL](tables/proofpointtapclickspermitted-cl.md) 📖 🔶 | Connector | [1](tables/proofpointtapclickspermitted-cl.md) | [1](tables/proofpointtapclickspermitted-cl.md) | Workbooks |
| [ProofPointTAPClicksPermittedV2_CL](tables/proofpointtapclickspermittedv2-cl.md) 📖 | Connector | [1](tables/proofpointtapclickspermittedv2-cl.md) | [1](tables/proofpointtapclickspermittedv2-cl.md) | Analytics, Workbooks |
| [ProofPointTAPMessagesBlocked_CL](tables/proofpointtapmessagesblocked-cl.md) 📖 🔶 | Connector | [1](tables/proofpointtapmessagesblocked-cl.md) | [1](tables/proofpointtapmessagesblocked-cl.md) | Workbooks |
| [ProofPointTAPMessagesBlockedV2_CL](tables/proofpointtapmessagesblockedv2-cl.md) 📖 | Connector | [1](tables/proofpointtapmessagesblockedv2-cl.md) | [1](tables/proofpointtapmessagesblockedv2-cl.md) | Workbooks |
| [ProofPointTAPMessagesDelivered_CL](tables/proofpointtapmessagesdelivered-cl.md) 📖 🔶 | Connector | [1](tables/proofpointtapmessagesdelivered-cl.md) | [1](tables/proofpointtapmessagesdelivered-cl.md) | Workbooks |
| [ProofPointTAPMessagesDeliveredV2_CL](tables/proofpointtapmessagesdeliveredv2-cl.md) 📖 | Connector | [1](tables/proofpointtapmessagesdeliveredv2-cl.md) | [1](tables/proofpointtapmessagesdeliveredv2-cl.md) | Analytics, Workbooks |
| [ProtectionStatus](tables/protectionstatus.md) 📖 | Content | [2](tables/protectionstatus.md) | - | Workbooks |
| [Proto_By_IP_Data_CL](tables/proto-by-ip-data-cl.md) 📖 🔶 | Content | [1](tables/proto-by-ip-data-cl.md) | - | Workbooks |
| [PulumiAuditLogs_CL](tables/pulumiauditlogs-cl.md) 📖 🔶 | Connector | [1](tables/pulumiauditlogs-cl.md) | [1](tables/pulumiauditlogs-cl.md) | Analytics |
| [PurviewDataSensitivityLogs](tables/purviewdatasensitivitylogs.md) 📖 | Connector | [3](tables/purviewdatasensitivitylogs.md) | [1](tables/purviewdatasensitivitylogs.md) | Analytics, Workbooks (2), custom_detection |
| [PurviewScanStatusLogs](tables/purviewscanstatuslogs.md) 📖 | Docs | - | - | - |
| [PurviewSecurityLogs](tables/purviewsecuritylogs.md) 📖 | Docs | - | - | - |

## Q

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [QscoutAppEvents_CL](tables/qscoutappevents-cl.md) 📖 | Connector | [1](tables/qscoutappevents-cl.md) | [1](tables/qscoutappevents-cl.md) | Analytics, Workbooks |
| [QualysHostDetection_CL](tables/qualyshostdetection-cl.md) 📖 🔶 | Connector | [1](tables/qualyshostdetection-cl.md) | [1](tables/qualyshostdetection-cl.md) | Analytics, Workbooks (2), custom_detection |
| [QualysHostDetectionV2_CL](tables/qualyshostdetectionv2-cl.md) 📖 🔶 | Connector | [1](tables/qualyshostdetectionv2-cl.md) | [1](tables/qualyshostdetectionv2-cl.md) | Analytics, Workbooks (2), custom_detection |
| [QualysHostDetectionV3_CL](tables/qualyshostdetectionv3-cl.md) 📖 | Connector | [5](tables/qualyshostdetectionv3-cl.md) | [1](tables/qualyshostdetectionv3-cl.md) | Analytics, Workbooks (2), custom_detection |
| [QualysKB_CL](tables/qualyskb-cl.md) 📖 🔶 | Connector | [1](tables/qualyskb-cl.md) | [1](tables/qualyskb-cl.md) | - |
| [QualysKnowledgeBase](tables/qualysknowledgebase.md) 📖 | Connector | [1](tables/qualysknowledgebase.md) | [2](tables/qualysknowledgebase.md) | - |
| [QuantumProviderAccountDeviceOperationLogs](tables/quantumprovideraccountdeviceoperationlogs.md) 📖 | Docs | - | - | - |
| [QuantumProviderAccountJobAuditLogs](tables/quantumprovideraccountjobauditlogs.md) 📖 | Docs | - | - | - |
| [QuantumProviderAccountMessageAuditLogs](tables/quantumprovideraccountmessageauditlogs.md) 📖 | Docs | - | - | - |
| [QuantumProviderAccountQueueAuditLogs](tables/quantumprovideraccountqueueauditlogs.md) 📖 | Docs | - | - | - |
| [QuantumProviderAccountTargetAuditLogs](tables/quantumprovideraccounttargetauditlogs.md) 📖 | Docs | - | - | - |
| [QuantumWorkspaceJobAuditLogs](tables/quantumworkspacejobauditlogs.md) 📖 | Docs | - | - | - |

## R

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [Rapid7InsightVMCloudAssets](tables/rapid7insightvmcloudassets.md) 📖 | Connector | [1](tables/rapid7insightvmcloudassets.md) | [1](tables/rapid7insightvmcloudassets.md) | - |
| [Rapid7InsightVMCloudVulnerabilities](tables/rapid7insightvmcloudvulnerabilities.md) 📖 | Connector | [1](tables/rapid7insightvmcloudvulnerabilities.md) | [1](tables/rapid7insightvmcloudvulnerabilities.md) | - |
| [RecordedFutureClassicAlerts_V2_CL](tables/recordedfutureclassicalerts-v2-cl.md) 📖 | Connector | [1](tables/recordedfutureclassicalerts-v2-cl.md) | [1](tables/recordedfutureclassicalerts-v2-cl.md) | Analytics, Playbooks |
| [RecordedFutureIdentity_PlaybookAlertResults_CL](tables/recordedfutureidentity-playbookalertresults-cl.md) 📖 | Schema | - | - | - |
| [RecordedFuturePlaybookAlerts_CL](tables/recordedfutureplaybookalerts-cl.md) 📖 | Schema | - | - | - |
| [RecordedFuturePlaybookAlerts_V2_CL](tables/recordedfutureplaybookalerts-v2-cl.md) 📖 | Connector | [1](tables/recordedfutureplaybookalerts-v2-cl.md) | [1](tables/recordedfutureplaybookalerts-v2-cl.md) | Analytics |
| [RecordedFuturePortalAlerts_CL](tables/recordedfutureportalalerts-cl.md) 📖 | Schema | - | - | - |
| [RecordedFutureSandboxResults_CL](tables/recordedfuturesandboxresults-cl.md) 📖 | Schema | - | - | - |
| [RecordedFutureSandboxResults_V2_CL](tables/recordedfuturesandboxresults-v2-cl.md) 📖 | Connector | [1](tables/recordedfuturesandboxresults-v2-cl.md) | [1](tables/recordedfuturesandboxresults-v2-cl.md) | Analytics |
| [RecordedFutureThreatMap_V2_CL](tables/recordedfuturethreatmap-v2-cl.md) 📖 | Connector | [1](tables/recordedfuturethreatmap-v2-cl.md) | [1](tables/recordedfuturethreatmap-v2-cl.md) | Workbooks |
| [RecordedFutureThreatMapMalware_V2_CL](tables/recordedfuturethreatmapmalware-v2-cl.md) 📖 | Connector | [1](tables/recordedfuturethreatmapmalware-v2-cl.md) | [1](tables/recordedfuturethreatmapmalware-v2-cl.md) | Workbooks |
| [RedCanaryDetections_CL](tables/redcanarydetections-cl.md) 📖 🔶 | Connector | [1](tables/redcanarydetections-cl.md) | [1](tables/redcanarydetections-cl.md) | Analytics |
| [REDConnectionEvents](tables/redconnectionevents.md) 📖 | Docs | - | - | - |
| [RedRaysAbapFindings_CL](tables/redraysabapfindings-cl.md) 📖 | Connector | [1](tables/redraysabapfindings-cl.md) | [1](tables/redraysabapfindings-cl.md) | Analytics, Workbooks |
| [RedRaysCloudFindings_CL](tables/redrayscloudfindings-cl.md) 📖 | Connector | [1](tables/redrayscloudfindings-cl.md) | [1](tables/redrayscloudfindings-cl.md) | Analytics, Workbooks |
| [RedRaysExportHealth_CL](tables/redraysexporthealth-cl.md) 📖 | Connector | [1](tables/redraysexporthealth-cl.md) | [1](tables/redraysexporthealth-cl.md) | Workbooks |
| [RedRaysPasswordFindings_CL](tables/redrayspasswordfindings-cl.md) 📖 | Connector | [1](tables/redrayspasswordfindings-cl.md) | [1](tables/redrayspasswordfindings-cl.md) | Analytics, Workbooks |
| [RedRaysProfileChecks_CL](tables/redraysprofilechecks-cl.md) 📖 | Connector | [1](tables/redraysprofilechecks-cl.md) | [1](tables/redraysprofilechecks-cl.md) | Analytics, Workbooks |
| [RedRaysScanRuns_CL](tables/redraysscanruns-cl.md) 📖 | Connector | [1](tables/redraysscanruns-cl.md) | [1](tables/redraysscanruns-cl.md) | Workbooks |
| [RedRaysSoDFindings_CL](tables/redrayssodfindings-cl.md) 📖 | Connector | [1](tables/redrayssodfindings-cl.md) | [1](tables/redrayssodfindings-cl.md) | Analytics, Workbooks |
| [RedRaysVulnerabilities_CL](tables/redraysvulnerabilities-cl.md) 📖 | Connector | [1](tables/redraysvulnerabilities-cl.md) | [1](tables/redraysvulnerabilities-cl.md) | Analytics, Workbooks |
| [RedSiftApiActivity_CL](tables/redsiftapiactivity-cl.md) 📖 | Connector | [1](tables/redsiftapiactivity-cl.md) | [1](tables/redsiftapiactivity-cl.md) | - |
| [RedSiftAuth_CL](tables/redsiftauth-cl.md) 📖 | Connector | [1](tables/redsiftauth-cl.md) | [1](tables/redsiftauth-cl.md) | Analytics |
| [RedSiftEmailForensics_CL](tables/redsiftemailforensics-cl.md) 📖 | Connector | [1](tables/redsiftemailforensics-cl.md) | [1](tables/redsiftemailforensics-cl.md) | Analytics |
| [RedSiftSavedViewAlert_CL](tables/redsiftsavedviewalert-cl.md) 📖 | Connector | [1](tables/redsiftsavedviewalert-cl.md) | [1](tables/redsiftsavedviewalert-cl.md) | - |
| [RedSiftSourceFail_CL](tables/redsiftsourcefail-cl.md) 📖 | Connector | [1](tables/redsiftsourcefail-cl.md) | [1](tables/redsiftsourcefail-cl.md) | - |
| [RelevanceSystemAlerts_CL](tables/relevancesystemalerts-cl.md) 📖 | Connector | [1](tables/relevancesystemalerts-cl.md) | [1](tables/relevancesystemalerts-cl.md) | Analytics |
| [RemoteNetworkHealthLogs](tables/remotenetworkhealthlogs.md) 📖 | Docs | - | - | - |
| [Report_links_data_CL](tables/report-links-data-cl.md) 📖 🔶 | Connector | [1](tables/report-links-data-cl.md) | [1](tables/report-links-data-cl.md) | - |
| [ResourceManagementPublicAccessLogs](tables/resourcemanagementpublicaccesslogs.md) 📖 | Docs | - | - | - |
| [RetinaNetworkFlowLogs](tables/retinanetworkflowlogs.md) 📖 | Docs | - | - | - |
| [RFI_CredentialDumps_V2_CL](tables/rfi-credentialdumps-v2-cl.md) | Connector | [1](tables/rfi-credentialdumps-v2-cl.md) | [1](tables/rfi-credentialdumps-v2-cl.md) | Playbooks |
| [RFI_MalwareLogs_V2_CL](tables/rfi-malwarelogs-v2-cl.md) | Connector | [1](tables/rfi-malwarelogs-v2-cl.md) | [1](tables/rfi-malwarelogs-v2-cl.md) | Playbooks |
| [RFI_PlaybookAlertResults_V2_CL](tables/rfi-playbookalertresults-v2-cl.md) 📖 | Connector | [1](tables/rfi-playbookalertresults-v2-cl.md) | [1](tables/rfi-playbookalertresults-v2-cl.md) | Analytics |
| [RFI_UsersLookupResults_V2_CL](tables/rfi-userslookupresults-v2-cl.md) | Connector | [1](tables/rfi-userslookupresults-v2-cl.md) | [1](tables/rfi-userslookupresults-v2-cl.md) | - |
| [RLTiCloudQuotas_CL](tables/rlticloudquotas-cl.md) | Content | [1](tables/rlticloudquotas-cl.md) | - | Playbooks, Workbooks |
| [RSAIDPlus_AdminLogs_CL](tables/rsaidplus-adminlogs-cl.md) 📖 | Connector | [1](tables/rsaidplus-adminlogs-cl.md) | [1](tables/rsaidplus-adminlogs-cl.md) | Analytics |
| [Rubrik_Anomaly_Data_CL](tables/rubrik-anomaly-data-cl.md) 📖 🔶 | Connector | [1](tables/rubrik-anomaly-data-cl.md) | [2](tables/rubrik-anomaly-data-cl.md) | Analytics |
| [Rubrik_Events_Data_CL](tables/rubrik-events-data-cl.md) 📖 🔶 | Connector | [1](tables/rubrik-events-data-cl.md) | [2](tables/rubrik-events-data-cl.md) | Analytics |
| [Rubrik_Ransomware_Data_CL](tables/rubrik-ransomware-data-cl.md) 📖 🔶 | Connector | [1](tables/rubrik-ransomware-data-cl.md) | [2](tables/rubrik-ransomware-data-cl.md) | - |
| [Rubrik_ThreatHunt_Data_CL](tables/rubrik-threathunt-data-cl.md) 📖 🔶 | Connector | [1](tables/rubrik-threathunt-data-cl.md) | [2](tables/rubrik-threathunt-data-cl.md) | - |
| [Rubrik_Violation_Data_CL](tables/rubrik-violation-data-cl.md) 📖 🔶 | Connector | [1](tables/rubrik-violation-data-cl.md) | [1](tables/rubrik-violation-data-cl.md) | Analytics |
| [RubrikProtectionStatus_CL](tables/rubrikprotectionstatus-cl.md) | Docs | - | - | - |

## S

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [SailPointIDN_Events_CL](tables/sailpointidn-events-cl.md) 📖 🔶 | Connector | [1](tables/sailpointidn-events-cl.md) | [1](tables/sailpointidn-events-cl.md) | - |
| [SailPointIDN_Triggers_CL](tables/sailpointidn-triggers-cl.md) 📖 🔶 | Connector | [1](tables/sailpointidn-triggers-cl.md) | [1](tables/sailpointidn-triggers-cl.md) | Analytics |
| [SailPointISC_Events_CL](tables/sailpointisc-events-cl.md) 📖 | Connector | [1](tables/sailpointisc-events-cl.md) | [1](tables/sailpointisc-events-cl.md) | Analytics |
| [SalemAlerts_CL](tables/salemalerts-cl.md) | Content | [1](tables/salemalerts-cl.md) | - | Workbooks |
| [SalesforceAuditTrail](tables/salesforceaudittrail.md) 📖 | Docs | - | - | - |
| [SalesforceAuditTrailV2_CL](tables/salesforceaudittrailv2-cl.md) 📖 | Connector | [1](tables/salesforceaudittrailv2-cl.md) | [1](tables/salesforceaudittrailv2-cl.md) | - |
| [SalesforceLoginHistory](tables/salesforceloginhistory.md) 📖 | Docs | - | - | - |
| [SalesforceLoginHistoryV2_CL](tables/salesforceloginhistoryv2-cl.md) 📖 | Connector | [1](tables/salesforceloginhistoryv2-cl.md) | [1](tables/salesforceloginhistoryv2-cl.md) | - |
| [SalesforceMarketingCloudAuditEvents](tables/salesforcemarketingcloudauditevents.md) | Docs | - | - | - |
| [SalesforceMarketingCloudAuditEvents_CL](tables/salesforcemarketingcloudauditevents-cl.md) 📖 | Connector | [1](tables/salesforcemarketingcloudauditevents-cl.md) | [1](tables/salesforcemarketingcloudauditevents-cl.md) | - |
| [SalesforceMarketingCloudSecurityEvents_CL](tables/salesforcemarketingcloudsecurityevents-cl.md) 📖 | Connector | [1](tables/salesforcemarketingcloudsecurityevents-cl.md) | [1](tables/salesforcemarketingcloudsecurityevents-cl.md) | - |
| [SalesForceRealTimeEventMonitoring_CL](tables/salesforcerealtimeeventmonitoring-cl.md) 📖 | Connector | [1](tables/salesforcerealtimeeventmonitoring-cl.md) | [1](tables/salesforcerealtimeeventmonitoring-cl.md) | - |
| [SalesforceServiceCloud_CL](tables/salesforceservicecloud-cl.md) 📖 🔶 | Connector | [1](tables/salesforceservicecloud-cl.md) | [1](tables/salesforceservicecloud-cl.md) | Analytics, Workbooks (2), custom_detection |
| [SalesforceServiceCloudV2_CL](tables/salesforceservicecloudv2-cl.md) 📖 | Connector | [1](tables/salesforceservicecloudv2-cl.md) | [1](tables/salesforceservicecloudv2-cl.md) | Analytics, Workbooks (2), custom_detection |
| [SalesforceServiceCloudV3_CL](tables/salesforceservicecloudv3-cl.md) 📖 | Connector | [1](tables/salesforceservicecloudv3-cl.md) | [2](tables/salesforceservicecloudv3-cl.md) | Analytics, Workbooks (2), custom_detection |
| [Samsung_Knox_Application_CL](tables/samsung-knox-application-cl.md) 📖 | Connector | [1](tables/samsung-knox-application-cl.md) | [1](tables/samsung-knox-application-cl.md) | Analytics, Workbooks |
| [Samsung_Knox_Audit_CL](tables/samsung-knox-audit-cl.md) 📖 | Connector | [1](tables/samsung-knox-audit-cl.md) | [1](tables/samsung-knox-audit-cl.md) | Analytics, Workbooks |
| [Samsung_Knox_Network_CL](tables/samsung-knox-network-cl.md) 📖 | Connector | [1](tables/samsung-knox-network-cl.md) | [1](tables/samsung-knox-network-cl.md) | Workbooks |
| [Samsung_Knox_Process_CL](tables/samsung-knox-process-cl.md) 📖 | Connector | [1](tables/samsung-knox-process-cl.md) | [1](tables/samsung-knox-process-cl.md) | Analytics, Workbooks |
| [Samsung_Knox_System_CL](tables/samsung-knox-system-cl.md) 📖 | Connector | [1](tables/samsung-knox-system-cl.md) | [1](tables/samsung-knox-system-cl.md) | Analytics, Workbooks |
| [Samsung_Knox_User_CL](tables/samsung-knox-user-cl.md) 📖 | Connector | [1](tables/samsung-knox-user-cl.md) | [1](tables/samsung-knox-user-cl.md) | Analytics, Workbooks |
| [SAPBTPAuditLog_CL](tables/sapbtpauditlog-cl.md) 📖 | Connector | [1](tables/sapbtpauditlog-cl.md) | [1](tables/sapbtpauditlog-cl.md) | Analytics, Workbooks (2), custom_detection |
| [SAPBTPAVL_CL](tables/sapbtpavl-cl.md) 📖 | Connector | [1](tables/sapbtpavl-cl.md) | [1](tables/sapbtpavl-cl.md) | Analytics, Workbooks (2), custom_detection |
| [SAPETDAlerts_CL](tables/sapetdalerts-cl.md) 📖 | Connector | [1](tables/sapetdalerts-cl.md) | [1](tables/sapetdalerts-cl.md) | Analytics |
| [SAPETDInvestigations_CL](tables/sapetdinvestigations-cl.md) 📖 | Connector | [1](tables/sapetdinvestigations-cl.md) | [1](tables/sapetdinvestigations-cl.md) | Analytics |
| [SAPLogServ_CL](tables/saplogserv-cl.md) 📖 | Connector | [1](tables/saplogserv-cl.md) | [1](tables/saplogserv-cl.md) | Workbooks |
| [SCCMAssessmentRecommendation](tables/sccmassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [SCGPoolExecutionLog](tables/scgpoolexecutionlog.md) 📖 | Docs | - | - | - |
| [SCGPoolRequestLog](tables/scgpoolrequestlog.md) 📖 | Docs | - | - | - |
| [SCOMAssessmentRecommendation](tables/scomassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [secRMM_CL](tables/secrmm-cl.md) 📖 🔶 | Connector | [1](tables/secrmm-cl.md) | [2](tables/secrmm-cl.md) | Analytics, Workbooks |
| [SecureScoreControls](tables/securescorecontrols.md) 📖 | Docs | - | - | - |
| [SecureScores](tables/securescores.md) 📖 | Content | [1](tables/securescores.md) | - | Workbooks (2) |
| [SecurityAlert](tables/securityalert.md) 📖 ➕ | Content | [56](tables/securityalert.md) | - | Analytics, Hunting, Playbooks, Workbooks (2), custom_detection |
| [SecurityAttackPathData](tables/securityattackpathdata.md) 📖 | Docs | - | - | - |
| [SecurityBaseline](tables/securitybaseline.md) 📖 | Content | [5](tables/securitybaseline.md) | - | Workbooks (2) |
| [SecurityBaselineSummary](tables/securitybaselinesummary.md) 📖 | Content | [1](tables/securitybaselinesummary.md) | - | Workbooks |
| [SecurityBridge_CL](tables/securitybridge-cl.md) 📖 | Connector | [1](tables/securitybridge-cl.md) | [1](tables/securitybridge-cl.md) | - |
| [SecurityBridgeLogs_CL](tables/securitybridgelogs-cl.md) 📖 | Connector | [2](tables/securitybridgelogs-cl.md) | [2](tables/securitybridgelogs-cl.md) | - |
| [SecurityCaseEvent](tables/securitycaseevent.md) 📖 | Docs | - | - | - |
| [SecurityDetection](tables/securitydetection.md) 📖 | Docs | - | - | - |
| [SecurityEvent](tables/securityevent.md) 📖 | Connector | [36](tables/securityevent.md) | [7](tables/securityevent.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SecurityIncident](tables/securityincident.md) 📖 | Content | [40](tables/securityincident.md) | - | Analytics, Hunting, Playbooks, Workbooks (2) |
| [SecurityIoTRawEvent](tables/securityiotrawevent.md) 📖 | Docs | - | - | - |
| [SecurityNestedRecommendation](tables/securitynestedrecommendation.md) 📖 | Content | [4](tables/securitynestedrecommendation.md) | - | Analytics, Workbooks (2), custom_detection |
| [SecurityRecommendation](tables/securityrecommendation.md) 📖 | Content | [5](tables/securityrecommendation.md) | - | Analytics, Hunting, Workbooks (2), custom_detection |
| [SecurityRegulatoryCompliance](tables/securityregulatorycompliance.md) 📖 | Content | [4](tables/securityregulatorycompliance.md) | - | Analytics, Workbooks (2), custom_detection |
| [SecurityScorecardFactor_CL](tables/securityscorecardfactor-cl.md) 📖 🔶 | Connector | [1](tables/securityscorecardfactor-cl.md) | [1](tables/securityscorecardfactor-cl.md) | Workbooks |
| [SecurityScorecardFactorHistory_CL](tables/securityscorecardfactorhistory-cl.md) 📖 | Connector | [1](tables/securityscorecardfactorhistory-cl.md) | [1](tables/securityscorecardfactorhistory-cl.md) | Workbooks |
| [SecurityScorecardIssues_CL](tables/securityscorecardissues-cl.md) 📖 🔶 | Connector | [1](tables/securityscorecardissues-cl.md) | [1](tables/securityscorecardissues-cl.md) | Workbooks |
| [SecurityScorecardIssuesHistory_CL](tables/securityscorecardissueshistory-cl.md) 📖 | Connector | [1](tables/securityscorecardissueshistory-cl.md) | [1](tables/securityscorecardissueshistory-cl.md) | Workbooks |
| [SecurityScorecardRatings_CL](tables/securityscorecardratings-cl.md) 📖 🔶 | Connector | [1](tables/securityscorecardratings-cl.md) | [1](tables/securityscorecardratings-cl.md) | Workbooks |
| [SecurityScorecardRatingsHistory_CL](tables/securityscorecardratingshistory-cl.md) 📖 | Connector | [1](tables/securityscorecardratingshistory-cl.md) | [1](tables/securityscorecardratingshistory-cl.md) | Workbooks |
| [Seg_Cg_CL](tables/seg-cg-cl.md) 📖 | Connector | [1](tables/seg-cg-cl.md) | [1](tables/seg-cg-cl.md) | Analytics, Workbooks |
| [Seg_Dlp_CL](tables/seg-dlp-cl.md) 📖 | Connector | [1](tables/seg-dlp-cl.md) | [1](tables/seg-dlp-cl.md) | Analytics, Workbooks |
| [SenservaPro_CL](tables/senservapro-cl.md) 📖 🔶 | Connector | [1](tables/senservapro-cl.md) | [1](tables/senservapro-cl.md) | Analytics, Hunting, Workbooks |
| [SentinelAlibabaCloudAPIGatewayLogs](tables/sentinelalibabacloudapigatewaylogs.md) 📖 | Docs | - | - | - |
| [SentinelAlibabaCloudVPCFlowLogs](tables/sentinelalibabacloudvpcflowlogs.md) 📖 | Docs | - | - | - |
| [SentinelAlibabaCloudWAFLogs](tables/sentinelalibabacloudwaflogs.md) 📖 | Docs | - | - | - |
| [SentinelAudit](tables/sentinelaudit.md) 📖 | Content | [1](tables/sentinelaudit.md) | - | Workbooks (2) |
| [SentinelBehaviorEntities](tables/sentinelbehaviorentities.md) 📖 | Content | [1](tables/sentinelbehaviorentities.md) | - | Workbooks (2) |
| [SentinelBehaviorInfo](tables/sentinelbehaviorinfo.md) 📖 | Content | [2](tables/sentinelbehaviorinfo.md) | - | Workbooks (2) |
| [SentinelHealth](tables/sentinelhealth.md) 📖 | Content | [4](tables/sentinelhealth.md) | - | Analytics, Workbooks (2) |
| [SentinelImpervaWAFCloudV2Logs](tables/sentinelimpervawafcloudv2logs.md) 📖 | Connector | [1](tables/sentinelimpervawafcloudv2logs.md) | [1](tables/sentinelimpervawafcloudv2logs.md) | Analytics, Hunting, Workbooks |
| [SentinelOne_CL](tables/sentinelone-cl.md) 📖 🔶 | Connector | [1](tables/sentinelone-cl.md) | [1](tables/sentinelone-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SentinelOneActivities_CL](tables/sentineloneactivities-cl.md) 📖 | Connector | [1](tables/sentineloneactivities-cl.md) | [1](tables/sentineloneactivities-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SentinelOneAgents_CL](tables/sentineloneagents-cl.md) 📖 | Connector | [1](tables/sentineloneagents-cl.md) | [1](tables/sentineloneagents-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SentinelOneAlerts_CL](tables/sentinelonealerts-cl.md) 📖 | Connector | [1](tables/sentinelonealerts-cl.md) | [1](tables/sentinelonealerts-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SentinelOneAlertsV2_CL](tables/sentinelonealertsv2-cl.md) 📖 | Connector | [1](tables/sentinelonealertsv2-cl.md) | [1](tables/sentinelonealertsv2-cl.md) | Analytics, Hunting, Workbooks (2) |
| [SentinelOneGroups_CL](tables/sentinelonegroups-cl.md) 📖 | Connector | [1](tables/sentinelonegroups-cl.md) | [1](tables/sentinelonegroups-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SentinelOneThreats_CL](tables/sentinelonethreats-cl.md) 📖 | Connector | [1](tables/sentinelonethreats-cl.md) | [1](tables/sentinelonethreats-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SeraphicWebSecurity_CL](tables/seraphicwebsecurity-cl.md) | Connector | [1](tables/seraphicwebsecurity-cl.md) | [1](tables/seraphicwebsecurity-cl.md) | - |
| [Service_Name_Info_CL](tables/service-name-info-cl.md) 📖 🔶 | Content | [1](tables/service-name-info-cl.md) | - | Workbooks |
| [ServiceFabricOperationalEvent](tables/servicefabricoperationalevent.md) 📖 | Docs | - | - | - |
| [ServiceFabricReliableActorEvent](tables/servicefabricreliableactorevent.md) 📖 | Docs | - | - | - |
| [ServiceFabricReliableServiceEvent](tables/servicefabricreliableserviceevent.md) 📖 | Docs | - | - | - |
| [ServiceNowAlmAsset](tables/servicenowalmasset.md) | Docs | - | - | - |
| [ServiceNowAlmAsset_CL](tables/servicenowalmasset-cl.md) 📖 | Connector | [1](tables/servicenowalmasset-cl.md) | [1](tables/servicenowalmasset-cl.md) | - |
| [ServiceNowCmdbCi](tables/servicenowcmdbci.md) | Docs | - | - | - |
| [ServiceNowCmdbCi_CL](tables/servicenowcmdbci-cl.md) 📖 | Connector | [1](tables/servicenowcmdbci-cl.md) | [1](tables/servicenowcmdbci-cl.md) | - |
| [ServiceNowCmdbCiComputer](tables/servicenowcmdbcicomputer.md) | Docs | - | - | - |
| [ServiceNowCmdbCiComputer_CL](tables/servicenowcmdbcicomputer-cl.md) 📖 | Connector | [1](tables/servicenowcmdbcicomputer-cl.md) | [1](tables/servicenowcmdbcicomputer-cl.md) | - |
| [ServiceNowCmdbCiServer](tables/servicenowcmdbciserver.md) | Docs | - | - | - |
| [ServiceNowCmdbCiServer_CL](tables/servicenowcmdbciserver-cl.md) 📖 | Connector | [1](tables/servicenowcmdbciserver-cl.md) | [1](tables/servicenowcmdbciserver-cl.md) | - |
| [ServiceNowCmdbRelCi](tables/servicenowcmdbrelci.md) | Docs | - | - | - |
| [ServiceNowCmdbRelCi_CL](tables/servicenowcmdbrelci-cl.md) 📖 | Connector | [1](tables/servicenowcmdbrelci-cl.md) | [1](tables/servicenowcmdbrelci-cl.md) | - |
| [Sevco_Devices_CL](tables/sevco-devices-cl.md) 📖 🔶 | Connector | [1](tables/sevco-devices-cl.md) | [1](tables/sevco-devices-cl.md) | - |
| [SfBAssessmentRecommendation](tables/sfbassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [SfBOnlineAssessmentRecommendation](tables/sfbonlineassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [ShadowByteAriaForums_CL](tables/shadowbyteariaforums-cl.md) | Content | [1](tables/shadowbyteariaforums-cl.md) | - | Playbooks |
| [SharePointOnlineAssessmentRecommendation](tables/sharepointonlineassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [SignalRServiceDiagnosticLogs](tables/signalrservicediagnosticlogs.md) 📖 | Docs | - | - | - |
| [SigninLogs](tables/signinlogs.md) 📖 | Connector | [41](tables/signinlogs.md) | [1](tables/signinlogs.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SIGNL4_CL](tables/signl4-cl.md) 🔶 | Connector | [1](tables/signl4-cl.md) | [1](tables/signl4-cl.md) | - |
| [SINECSecurityGuard_CL](tables/sinecsecurityguard-cl.md) 📖 | Connector | [1](tables/sinecsecurityguard-cl.md) | [1](tables/sinecsecurityguard-cl.md) | Analytics |
| [SlackAudit_CL](tables/slackaudit-cl.md) 📖 🔶 | Connector | [1](tables/slackaudit-cl.md) | [1](tables/slackaudit-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SlackAuditNativePoller_CL](tables/slackauditnativepoller-cl.md) 🔶 | Connector | [1](tables/slackauditnativepoller-cl.md) | [2](tables/slackauditnativepoller-cl.md) | Analytics, Hunting, Workbooks (2) |
| [SlackAuditV2_CL](tables/slackauditv2-cl.md) 📖 | Connector | [1](tables/slackauditv2-cl.md) | [2](tables/slackauditv2-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SlashNext_CL](tables/slashnext-cl.md) | Content | [1](tables/slashnext-cl.md) | - | Playbooks |
| [SLP_Feeds_CL](tables/slp-feeds-cl.md) 📖 | Connector | [1](tables/slp-feeds-cl.md) | [1](tables/slp-feeds-cl.md) | - |
| [Snowflake_CL](tables/snowflake-cl.md) 📖 🔶 | Connector | [1](tables/snowflake-cl.md) | [1](tables/snowflake-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeLoad_CL](tables/snowflakeload-cl.md) 📖 | Content | [1](tables/snowflakeload-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeLoadV2_CL](tables/snowflakeloadv2-cl.md) 📖 | Content | [1](tables/snowflakeloadv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeLoadV3_CL](tables/snowflakeloadv3-cl.md) 📖 | Connector | [1](tables/snowflakeloadv3-cl.md) | [1](tables/snowflakeloadv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeLogin_CL](tables/snowflakelogin-cl.md) 📖 | Content | [1](tables/snowflakelogin-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeLoginV2_CL](tables/snowflakeloginv2-cl.md) 📖 | Content | [1](tables/snowflakeloginv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeLoginV3_CL](tables/snowflakeloginv3-cl.md) 📖 | Connector | [1](tables/snowflakeloginv3-cl.md) | [1](tables/snowflakeloginv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeMaterializedView_CL](tables/snowflakematerializedview-cl.md) 📖 | Content | [1](tables/snowflakematerializedview-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeMaterializedViewV2_CL](tables/snowflakematerializedviewv2-cl.md) 📖 | Content | [1](tables/snowflakematerializedviewv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeMaterializedViewV3_CL](tables/snowflakematerializedviewv3-cl.md) 📖 | Connector | [1](tables/snowflakematerializedviewv3-cl.md) | [1](tables/snowflakematerializedviewv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeQuery_CL](tables/snowflakequery-cl.md) 📖 | Content | [1](tables/snowflakequery-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeQueryV2_CL](tables/snowflakequeryv2-cl.md) 📖 | Content | [1](tables/snowflakequeryv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeQueryV3_CL](tables/snowflakequeryv3-cl.md) 📖 | Connector | [1](tables/snowflakequeryv3-cl.md) | [1](tables/snowflakequeryv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeRoleGrant_CL](tables/snowflakerolegrant-cl.md) 📖 | Content | [1](tables/snowflakerolegrant-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeRoleGrantV2_CL](tables/snowflakerolegrantv2-cl.md) 📖 | Content | [1](tables/snowflakerolegrantv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeRoleGrantV3_CL](tables/snowflakerolegrantv3-cl.md) 📖 | Connector | [1](tables/snowflakerolegrantv3-cl.md) | [1](tables/snowflakerolegrantv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeRoles_CL](tables/snowflakeroles-cl.md) 📖 | Content | [1](tables/snowflakeroles-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeRolesV2_CL](tables/snowflakerolesv2-cl.md) 📖 | Content | [1](tables/snowflakerolesv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeRolesV3_CL](tables/snowflakerolesv3-cl.md) 📖 | Connector | [1](tables/snowflakerolesv3-cl.md) | [1](tables/snowflakerolesv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeTables_CL](tables/snowflaketables-cl.md) 📖 | Content | [1](tables/snowflaketables-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeTableStorageMetrics_CL](tables/snowflaketablestoragemetrics-cl.md) 📖 | Content | [1](tables/snowflaketablestoragemetrics-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeTableStorageMetricsV2_CL](tables/snowflaketablestoragemetricsv2-cl.md) 📖 | Content | [1](tables/snowflaketablestoragemetricsv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeTableStorageMetricsV3_CL](tables/snowflaketablestoragemetricsv3-cl.md) 📖 | Connector | [1](tables/snowflaketablestoragemetricsv3-cl.md) | [1](tables/snowflaketablestoragemetricsv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeTablesV2_CL](tables/snowflaketablesv2-cl.md) 📖 | Content | [1](tables/snowflaketablesv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeTablesV3_CL](tables/snowflaketablesv3-cl.md) 📖 | Connector | [1](tables/snowflaketablesv3-cl.md) | [1](tables/snowflaketablesv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeUserGrant_CL](tables/snowflakeusergrant-cl.md) 📖 | Content | [1](tables/snowflakeusergrant-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeUserGrantV2_CL](tables/snowflakeusergrantv2-cl.md) 📖 | Content | [1](tables/snowflakeusergrantv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeUserGrantV3_CL](tables/snowflakeusergrantv3-cl.md) 📖 | Connector | [1](tables/snowflakeusergrantv3-cl.md) | [1](tables/snowflakeusergrantv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SnowflakeUsers_CL](tables/snowflakeusers-cl.md) 📖 | Content | [1](tables/snowflakeusers-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeUsersV2_CL](tables/snowflakeusersv2-cl.md) 📖 | Content | [1](tables/snowflakeusersv2-cl.md) | - | Analytics, Hunting, Workbooks |
| [SnowflakeUsersV3_CL](tables/snowflakeusersv3-cl.md) 📖 | Connector | [1](tables/snowflakeusersv3-cl.md) | [1](tables/snowflakeusersv3-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [SOCPrimeAuditLogs_CL](tables/socprimeauditlogs-cl.md) 📖 | Connector | [1](tables/socprimeauditlogs-cl.md) | [1](tables/socprimeauditlogs-cl.md) | Analytics |
| [SOCRadar_Alarms_CL](tables/socradar-alarms-cl.md) 📖 | Content | [1](tables/socradar-alarms-cl.md) | - | Analytics, Hunting, Workbooks |
| [SOCRadarAuditLog_CL](tables/socradarauditlog-cl.md) 📖 | Content | [1](tables/socradarauditlog-cl.md) | - | Hunting, Workbooks |
| [Sonrai_Tickets_CL](tables/sonrai-tickets-cl.md) 📖 🔶 | Docs | - | - | - |
| [SophosCloudOptix_CL](tables/sophoscloudoptix-cl.md) 📖 🔶 | Connector | [1](tables/sophoscloudoptix-cl.md) | [1](tables/sophoscloudoptix-cl.md) | - |
| [SophosEP_CL](tables/sophosep-cl.md) 📖 🔶 | Connector | [1](tables/sophosep-cl.md) | [1](tables/sophosep-cl.md) | - |
| [SophosEPAlerts_CL](tables/sophosepalerts-cl.md) 📖 | Connector | [1](tables/sophosepalerts-cl.md) | [1](tables/sophosepalerts-cl.md) | - |
| [SophosEPEvents_CL](tables/sophosepevents-cl.md) 📖 | Connector | [1](tables/sophosepevents-cl.md) | [1](tables/sophosepevents-cl.md) | - |
| [SPAssessmentRecommendation](tables/spassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [Speculus_Indicators_CL](tables/speculus-indicators-cl.md) 📖 | Connector | [1](tables/speculus-indicators-cl.md) | [1](tables/speculus-indicators-cl.md) | Analytics |
| [SpyCloud_ConditionalAccessLogsV2_CL](tables/spycloud-conditionalaccesslogsv2-cl.md) 📖 | Connector | [1](tables/spycloud-conditionalaccesslogsv2-cl.md) | [1](tables/spycloud-conditionalaccesslogsv2-cl.md) | - |
| [Spycloud_MDE_LogsV2_CL](tables/spycloud-mde-logsv2-cl.md) 📖 | Connector | [1](tables/spycloud-mde-logsv2-cl.md) | [1](tables/spycloud-mde-logsv2-cl.md) | - |
| [SpyCloudBreachCatalogV2_CL](tables/spycloudbreachcatalogv2-cl.md) 📖 | Connector | [1](tables/spycloudbreachcatalogv2-cl.md) | [1](tables/spycloudbreachcatalogv2-cl.md) | - |
| [SpyCloudBreachDataWatchlist_CL](tables/spycloudbreachdatawatchlist-cl.md) 📖 🔶 | Content | [1](tables/spycloudbreachdatawatchlist-cl.md) | - | Analytics |
| [SpyCloudBreachWatchlistV2_CL](tables/spycloudbreachwatchlistv2-cl.md) 📖 | Connector | [1](tables/spycloudbreachwatchlistv2-cl.md) | [1](tables/spycloudbreachwatchlistv2-cl.md) | Analytics |
| [SpyCloudCompassV2_CL](tables/spycloudcompassv2-cl.md) 📖 | Connector | [1](tables/spycloudcompassv2-cl.md) | [1](tables/spycloudcompassv2-cl.md) | - |
| [SQLAssessmentRecommendation](tables/sqlassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [SqlAtpStatus](tables/sqlatpstatus.md) 📖 | Docs | - | - | - |
| [SQLSecurityAuditEvents](tables/sqlsecurityauditevents.md) 📖 | Docs | - | - | - |
| [SqlVulnerabilityAssessmentResult](tables/sqlvulnerabilityassessmentresult.md) 📖 | Docs | - | - | - |
| [SqlVulnerabilityAssessmentScanStatus](tables/sqlvulnerabilityassessmentscanstatus.md) 📖 | Docs | - | - | - |
| [SquidProxy_CL](tables/squidproxy-cl.md) 📖 🔶 | Connector | [2](tables/squidproxy-cl.md) | [2](tables/squidproxy-cl.md) | - |
| [StealthTalkAnomalousAuth_CL](tables/stealthtalkanomalousauth-cl.md) 📖 | Connector | [1](tables/stealthtalkanomalousauth-cl.md) | [1](tables/stealthtalkanomalousauth-cl.md) | Analytics, Hunting, Workbooks |
| [StorageBlobLogs](tables/storagebloblogs.md) 📖 | Connector | [6](tables/storagebloblogs.md) | [1](tables/storagebloblogs.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [StorageCacheOperationEvents](tables/storagecacheoperationevents.md) 📖 | Docs | - | - | - |
| [StorageCacheUpgradeEvents](tables/storagecacheupgradeevents.md) 📖 | Docs | - | - | - |
| [StorageCacheWarningEvents](tables/storagecachewarningevents.md) 📖 | Docs | - | - | - |
| [StorageFileLogs](tables/storagefilelogs.md) 📖 | Connector | [3](tables/storagefilelogs.md) | [1](tables/storagefilelogs.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [StorageMalwareScanningResults](tables/storagemalwarescanningresults.md) 📖 | Docs | - | - | - |
| [StorageMoverAuditLogs](tables/storagemoverauditlogs.md) 📖 | Docs | - | - | - |
| [StorageMoverCopyLogsFailed](tables/storagemovercopylogsfailed.md) 📖 | Docs | - | - | - |
| [StorageMoverCopyLogsTransferred](tables/storagemovercopylogstransferred.md) 📖 | Docs | - | - | - |
| [StorageMoverJobRunLogs](tables/storagemoverjobrunlogs.md) 📖 | Docs | - | - | - |
| [StorageQueueLogs](tables/storagequeuelogs.md) 📖 | Connector | [1](tables/storagequeuelogs.md) | [1](tables/storagequeuelogs.md) | - |
| [StorageTableLogs](tables/storagetablelogs.md) 📖 | Connector | [2](tables/storagetablelogs.md) | [1](tables/storagetablelogs.md) | Workbooks (2) |
| [StratoSecure_ApiInventory_CL](tables/stratosecure-apiinventory-cl.md) 📖 | Connector | [1](tables/stratosecure-apiinventory-cl.md) | [1](tables/stratosecure-apiinventory-cl.md) | Analytics, Workbooks |
| [StratoSecure_Exception_CL](tables/stratosecure-exception-cl.md) 📖 | Connector | [1](tables/stratosecure-exception-cl.md) | [1](tables/stratosecure-exception-cl.md) | - |
| [StratoSecure_Findings_CL](tables/stratosecure-findings-cl.md) 📖 | Connector | [1](tables/stratosecure-findings-cl.md) | [1](tables/stratosecure-findings-cl.md) | Analytics, Workbooks |
| [StratoSecure_PlaybookRuns_CL](tables/stratosecure-playbookruns-cl.md) | Content | [1](tables/stratosecure-playbookruns-cl.md) | - | Playbooks |
| [StratoSecure_Remediation_CL](tables/stratosecure-remediation-cl.md) 📖 | Connector | [1](tables/stratosecure-remediation-cl.md) | [1](tables/stratosecure-remediation-cl.md) | - |
| [StratoSecure_ScanSummary_CL](tables/stratosecure-scansummary-cl.md) 📖 | Connector | [1](tables/stratosecure-scansummary-cl.md) | [1](tables/stratosecure-scansummary-cl.md) | - |
| [StriderShieldEmailAddresses_CL](tables/stridershieldemailaddresses-cl.md) | Connector | [1](tables/stridershieldemailaddresses-cl.md) | [1](tables/stridershieldemailaddresses-cl.md) | - |
| [StriderShieldEmailDomains_CL](tables/stridershieldemaildomains-cl.md) | Connector | [1](tables/stridershieldemaildomains-cl.md) | [1](tables/stridershieldemaildomains-cl.md) | - |
| [StriderShieldRiskSignals_CL](tables/stridershieldrisksignals-cl.md) | Connector | [1](tables/stridershieldrisksignals-cl.md) | [1](tables/stridershieldrisksignals-cl.md) | - |
| [StriderShieldRiskSignalsDefinitions_CL](tables/stridershieldrisksignalsdefinitions-cl.md) | Connector | [1](tables/stridershieldrisksignalsdefinitions-cl.md) | [1](tables/stridershieldrisksignalsdefinitions-cl.md) | - |
| [StriderShieldTerms_CL](tables/stridershieldterms-cl.md) | Connector | [1](tables/stridershieldterms-cl.md) | [1](tables/stridershieldterms-cl.md) | - |
| [StyxViewAlerts_CL](tables/styxviewalerts-cl.md) 📖 | Connector | [1](tables/styxviewalerts-cl.md) | [1](tables/styxviewalerts-cl.md) | - |
| [SucceededIngestion](tables/succeededingestion.md) 📖 | Docs | - | - | - |
| [Summary_Details_CL](tables/summary-details-cl.md) 📖 🔶 | Content | [1](tables/summary-details-cl.md) | - | Workbooks |
| [Summary_Details_Top_Certs_Data_CL](tables/summary-details-top-certs-data-cl.md) 📖 🔶 | Content | [1](tables/summary-details-top-certs-data-cl.md) | - | Workbooks |
| [Summary_Details_Top_Fingerprints_Data_CL](tables/summary-details-top-fingerprints-data-cl.md) 📖 🔶 | Content | [1](tables/summary-details-top-fingerprints-data-cl.md) | - | Workbooks |
| [Summary_Details_Top_Open_Ports_Data_CL](tables/summary-details-top-open-ports-data-cl.md) 📖 🔶 | Content | [1](tables/summary-details-top-open-ports-data-cl.md) | - | Workbooks |
| [Summary_Details_Top_Pdns_Data_CL](tables/summary-details-top-pdns-data-cl.md) 📖 🔶 | Content | [1](tables/summary-details-top-pdns-data-cl.md) | - | Workbooks |
| [SVMPoolExecutionLog](tables/svmpoolexecutionlog.md) 📖 | Docs | - | - | - |
| [SVMPoolRequestLog](tables/svmpoolrequestlog.md) 📖 | Docs | - | - | - |
| [SymantecICDx_CL](tables/symantecicdx-cl.md) 📖 🔶 | Connector | [1](tables/symantecicdx-cl.md) | [1](tables/symantecicdx-cl.md) | - |
| [SynapseBigDataPoolApplicationsEnded](tables/synapsebigdatapoolapplicationsended.md) 📖 | Docs | - | - | - |
| [SynapseBuiltinSqlPoolRequestsEnded](tables/synapsebuiltinsqlpoolrequestsended.md) 📖 | Docs | - | - | - |
| [SynapseDXCommand](tables/synapsedxcommand.md) 📖 | Docs | - | - | - |
| [SynapseDXFailedIngestion](tables/synapsedxfailedingestion.md) 📖 | Docs | - | - | - |
| [SynapseDXIngestionBatching](tables/synapsedxingestionbatching.md) 📖 | Docs | - | - | - |
| [SynapseDXQuery](tables/synapsedxquery.md) 📖 | Docs | - | - | - |
| [SynapseDXSucceededIngestion](tables/synapsedxsucceededingestion.md) 📖 | Docs | - | - | - |
| [SynapseDXTableDetails](tables/synapsedxtabledetails.md) 📖 | Docs | - | - | - |
| [SynapseDXTableUsageStatistics](tables/synapsedxtableusagestatistics.md) 📖 | Docs | - | - | - |
| [SynapseGatewayApiRequests](tables/synapsegatewayapirequests.md) 📖 | Docs | - | - | - |
| [SynapseIntegrationActivityRuns](tables/synapseintegrationactivityruns.md) 📖 | Docs | - | - | - |
| [SynapseIntegrationPipelineRuns](tables/synapseintegrationpipelineruns.md) 📖 | Docs | - | - | - |
| [SynapseIntegrationTriggerRuns](tables/synapseintegrationtriggerruns.md) 📖 | Docs | - | - | - |
| [SynapseLinkEvent](tables/synapselinkevent.md) 📖 | Docs | - | - | - |
| [SynapseRbacOperations](tables/synapserbacoperations.md) 📖 | Docs | - | - | - |
| [SynapseScopePoolScopeJobsEnded](tables/synapsescopepoolscopejobsended.md) 📖 | Docs | - | - | - |
| [SynapseScopePoolScopeJobsStateChange](tables/synapsescopepoolscopejobsstatechange.md) 📖 | Docs | - | - | - |
| [SynapseSqlPoolDmsWorkers](tables/synapsesqlpooldmsworkers.md) 📖 | Docs | - | - | - |
| [SynapseSqlPoolExecRequests](tables/synapsesqlpoolexecrequests.md) 📖 | Docs | - | - | - |
| [SynapseSqlPoolRequestSteps](tables/synapsesqlpoolrequeststeps.md) 📖 | Docs | - | - | - |
| [SynapseSqlPoolSqlRequests](tables/synapsesqlpoolsqlrequests.md) 📖 | Docs | - | - | - |
| [SynapseSqlPoolWaits](tables/synapsesqlpoolwaits.md) 📖 | Docs | - | - | - |
| [Syslog](tables/syslog.md) 📖 | Connector | [58](tables/syslog.md) | [38](tables/syslog.md) | Analytics, Hunting, Workbooks (2), custom_detection |

## T

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [TacitRed_Findings_CL](tables/tacitred-findings-cl.md) 📖 🔶 | Connector | [1](tables/tacitred-findings-cl.md) | [1](tables/tacitred-findings-cl.md) | Analytics, Workbooks |
| [Tailscale_Audit_CL](tables/tailscale-audit-cl.md) 📖 | Connector | [1](tables/tailscale-audit-cl.md) | [2](tables/tailscale-audit-cl.md) | Analytics, Hunting, Workbooks |
| [Tailscale_Devices_CL](tables/tailscale-devices-cl.md) 📖 | Connector | [1](tables/tailscale-devices-cl.md) | [2](tables/tailscale-devices-cl.md) | Analytics, Hunting, Workbooks |
| [Tailscale_Dns_CL](tables/tailscale-dns-cl.md) 📖 | Connector | [1](tables/tailscale-dns-cl.md) | [2](tables/tailscale-dns-cl.md) | Workbooks |
| [Tailscale_Keys_CL](tables/tailscale-keys-cl.md) 📖 | Connector | [1](tables/tailscale-keys-cl.md) | [2](tables/tailscale-keys-cl.md) | Hunting, Workbooks |
| [Tailscale_Network_CL](tables/tailscale-network-cl.md) 📖 | Connector | [1](tables/tailscale-network-cl.md) | [1](tables/tailscale-network-cl.md) | Analytics, Hunting, Workbooks |
| [Tailscale_PostureIntegrations_CL](tables/tailscale-postureintegrations-cl.md) 📖 | Connector | [1](tables/tailscale-postureintegrations-cl.md) | [1](tables/tailscale-postureintegrations-cl.md) | Hunting, Workbooks |
| [Tailscale_Settings_CL](tables/tailscale-settings-cl.md) 📖 | Connector | [1](tables/tailscale-settings-cl.md) | [2](tables/tailscale-settings-cl.md) | Workbooks |
| [Tailscale_Users_CL](tables/tailscale-users-cl.md) 📖 | Connector | [1](tables/tailscale-users-cl.md) | [2](tables/tailscale-users-cl.md) | Analytics, Hunting, Workbooks |
| [Tailscale_Webhooks_CL](tables/tailscale-webhooks-cl.md) 📖 | Connector | [1](tables/tailscale-webhooks-cl.md) | [2](tables/tailscale-webhooks-cl.md) | - |
| [TajAppsAndroidC2_CL](tables/tajappsandroidc2-cl.md) 📖 | Connector | [1](tables/tajappsandroidc2-cl.md) | [1](tables/tajappsandroidc2-cl.md) | Analytics, Hunting, Workbooks |
| [TajAppsAndroidC2Historical_CL](tables/tajappsandroidc2historical-cl.md) 📖 | Connector | [1](tables/tajappsandroidc2historical-cl.md) | [1](tables/tajappsandroidc2historical-cl.md) | Hunting, Workbooks |
| [Talon_CL](tables/talon-cl.md) 📖 🔶 | Connector | [1](tables/talon-cl.md) | [1](tables/talon-cl.md) | Workbooks |
| [TaniumComplyCompliance_CL](tables/taniumcomplycompliance-cl.md) 📖 🔶 | Connector | [1](tables/taniumcomplycompliance-cl.md) | [1](tables/taniumcomplycompliance-cl.md) | Workbooks |
| [TaniumComplyVulnerabilities_CL](tables/taniumcomplyvulnerabilities-cl.md) 📖 🔶 | Connector | [1](tables/taniumcomplyvulnerabilities-cl.md) | [1](tables/taniumcomplyvulnerabilities-cl.md) | Workbooks |
| [TaniumDefenderHealth_CL](tables/taniumdefenderhealth-cl.md) 📖 🔶 | Connector | [1](tables/taniumdefenderhealth-cl.md) | [1](tables/taniumdefenderhealth-cl.md) | Workbooks |
| [TaniumDiscoverUnmanagedAssets_CL](tables/taniumdiscoverunmanagedassets-cl.md) 📖 🔶 | Connector | [1](tables/taniumdiscoverunmanagedassets-cl.md) | [1](tables/taniumdiscoverunmanagedassets-cl.md) | Workbooks |
| [TaniumHighUptime_CL](tables/taniumhighuptime-cl.md) 📖 🔶 | Connector | [1](tables/taniumhighuptime-cl.md) | [1](tables/taniumhighuptime-cl.md) | Workbooks |
| [TaniumMainAsset_CL](tables/taniummainasset-cl.md) 📖 | Schema | - | - | - |
| [TaniumPatchCoverageStatus_CL](tables/taniumpatchcoveragestatus-cl.md) 📖 🔶 | Connector | [1](tables/taniumpatchcoveragestatus-cl.md) | [1](tables/taniumpatchcoveragestatus-cl.md) | Workbooks |
| [TaniumPatchListApplicability_CL](tables/taniumpatchlistapplicability-cl.md) 📖 🔶 | Connector | [1](tables/taniumpatchlistapplicability-cl.md) | [1](tables/taniumpatchlistapplicability-cl.md) | Workbooks |
| [TaniumPatchListCompliance_CL](tables/taniumpatchlistcompliance-cl.md) 📖 🔶 | Connector | [1](tables/taniumpatchlistcompliance-cl.md) | [1](tables/taniumpatchlistcompliance-cl.md) | Workbooks |
| [TaniumSCCMClientHealth_CL](tables/taniumsccmclienthealth-cl.md) 📖 🔶 | Connector | [1](tables/taniumsccmclienthealth-cl.md) | [1](tables/taniumsccmclienthealth-cl.md) | Workbooks |
| [TaniumThreatResponse_CL](tables/taniumthreatresponse-cl.md) 📖 🔶 | Connector | [1](tables/taniumthreatresponse-cl.md) | [1](tables/taniumthreatresponse-cl.md) | Analytics, Workbooks |
| [Tenable_ad_CL](tables/tenable-ad-cl.md) 📖 | Connector | [3](tables/tenable-ad-cl.md) | [3](tables/tenable-ad-cl.md) | Analytics, Workbooks |
| [Tenable_IE_CL](tables/tenable-ie-cl.md) 📖 | Connector | [3](tables/tenable-ie-cl.md) | [3](tables/tenable-ie-cl.md) | Analytics, Workbooks |
| [Tenable_IO_Assets_CL](tables/tenable-io-assets-cl.md) 📖 🔶 | Connector | [1](tables/tenable-io-assets-cl.md) | [1](tables/tenable-io-assets-cl.md) | Playbooks |
| [Tenable_IO_Vuln_CL](tables/tenable-io-vuln-cl.md) 📖 🔶 | Connector | [1](tables/tenable-io-vuln-cl.md) | [1](tables/tenable-io-vuln-cl.md) | Playbooks |
| [Tenable_VM_Asset_CL](tables/tenable-vm-asset-cl.md) 📖 | Connector | [1](tables/tenable-vm-asset-cl.md) | [1](tables/tenable-vm-asset-cl.md) | Playbooks |
| [Tenable_VM_Compliance_CL](tables/tenable-vm-compliance-cl.md) 📖 | Connector | [1](tables/tenable-vm-compliance-cl.md) | [1](tables/tenable-vm-compliance-cl.md) | - |
| [Tenable_VM_Vuln_CL](tables/tenable-vm-vuln-cl.md) 📖 | Connector | [1](tables/tenable-vm-vuln-cl.md) | [1](tables/tenable-vm-vuln-cl.md) | Playbooks |
| [Tenable_WAS_Asset_CL](tables/tenable-was-asset-cl.md) 📖 | Connector | [1](tables/tenable-was-asset-cl.md) | [1](tables/tenable-was-asset-cl.md) | - |
| [Tenable_WAS_Vuln_CL](tables/tenable-was-vuln-cl.md) 📖 | Connector | [1](tables/tenable-was-vuln-cl.md) | [1](tables/tenable-was-vuln-cl.md) | - |
| [TheHive_CL](tables/thehive-cl.md) 📖 🔶 | Connector | [1](tables/thehive-cl.md) | [1](tables/thehive-cl.md) | - |
| [TheHiveData](tables/thehivedata.md) | Docs | - | - | - |
| [TheHiveData_CL](tables/thehivedata-cl.md) 📖 | Connector | [1](tables/thehivedata-cl.md) | [1](tables/thehivedata-cl.md) | - |
| [TheomAlerts_CL](tables/theomalerts-cl.md) 📖 🔶 | Connector | [1](tables/theomalerts-cl.md) | [1](tables/theomalerts-cl.md) | Analytics |
| [TheomAlertsV2_CL](tables/theomalertsv2-cl.md) 📖 | Connector | [1](tables/theomalertsv2-cl.md) | [1](tables/theomalertsv2-cl.md) | - |
| [Thinkst_Canary_CL](tables/thinkst-canary-cl.md) | Content | [1](tables/thinkst-canary-cl.md) | - | Playbooks |
| [ThinkstCanaryIncidents_CL](tables/thinkstcanaryincidents-cl.md) 📖 | Connector | [1](tables/thinkstcanaryincidents-cl.md) | [1](tables/thinkstcanaryincidents-cl.md) | Analytics |
| [ThreatIntelExportOperation](tables/threatintelexportoperation.md) 📖 | Connector | [1](tables/threatintelexportoperation.md) | [1](tables/threatintelexportoperation.md) | - |
| [ThreatIntelIndicators](tables/threatintelindicators.md) 📖 | Connector | [34](tables/threatintelindicators.md) | [21](tables/threatintelindicators.md) | Analytics, Hunting, Playbooks, Workbooks (2), custom_detection |
| [ThreatIntelligenceIndicator](tables/threatintelligenceindicator.md) 📖 | Connector | [22](tables/threatintelligenceindicator.md) | [4](tables/threatintelligenceindicator.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [ThreatIntelObjects](tables/threatintelobjects.md) 📖 | Connector | [14](tables/threatintelobjects.md) | [16](tables/threatintelobjects.md) | Analytics, Hunting, Workbooks |
| [tide_lookup_data_CL](tables/tide-lookup-data-cl.md) 📖 🔶 | Content | [1](tables/tide-lookup-data-cl.md) | - | Playbooks, Workbooks |
| [Tomcat_CL](tables/tomcat-cl.md) 📖 | Connector | [2](tables/tomcat-cl.md) | [2](tables/tomcat-cl.md) | Analytics, Hunting, Workbooks |
| [Top_Asns_By_IP_Data_CL](tables/top-asns-by-ip-data-cl.md) 📖 🔶 | Content | [1](tables/top-asns-by-ip-data-cl.md) | - | Workbooks |
| [Top_Country_Codes_By_IP_Data_CL](tables/top-country-codes-by-ip-data-cl.md) 📖 🔶 | Content | [1](tables/top-country-codes-by-ip-data-cl.md) | - | Workbooks |
| [Top_Services_By_IP_Data_CL](tables/top-services-by-ip-data-cl.md) 📖 🔶 | Content | [1](tables/top-services-by-ip-data-cl.md) | - | Workbooks |
| [Top_Tags_By_IP_Data_CL](tables/top-tags-by-ip-data-cl.md) 📖 🔶 | Content | [1](tables/top-tags-by-ip-data-cl.md) | - | Workbooks |
| [TOUserAudits](tables/touseraudits.md) 📖 | Docs | - | - | - |
| [TOUserDiagnostics](tables/touserdiagnostics.md) 📖 | Docs | - | - | - |
| [TransmitSecurityActivity_CL](tables/transmitsecurityactivity-cl.md) 🔶 | Connector | [1](tables/transmitsecurityactivity-cl.md) | [1](tables/transmitsecurityactivity-cl.md) | - |
| [TransmitSecurityActivity_V2_CL](tables/transmitsecurityactivity-v2-cl.md) 📖 | Connector | [1](tables/transmitsecurityactivity-v2-cl.md) | [1](tables/transmitsecurityactivity-v2-cl.md) | - |
| [TransmitSecurityAdminActivity_CL](tables/transmitsecurityadminactivity-cl.md) 📖 | Schema | - | - | - |
| [TransmitSecurityUserActivity_CL](tables/transmitsecurityuseractivity-cl.md) 📖 | Schema | - | - | - |
| [TrellixEvents_CL](tables/trellixevents-cl.md) 📖 | Connector | [1](tables/trellixevents-cl.md) | [1](tables/trellixevents-cl.md) | - |
| [TrendAI_XDR_OAT_V2_CL](tables/trendai-xdr-oat-v2-cl.md) 📖 🔶 | Connector | [1](tables/trendai-xdr-oat-v2-cl.md) | [1](tables/trendai-xdr-oat-v2-cl.md) | - |
| [TrendAI_XDR_WORKBENCH_V2_CL](tables/trendai-xdr-workbench-v2-cl.md) 📖 🔶 | Connector | [1](tables/trendai-xdr-workbench-v2-cl.md) | [1](tables/trendai-xdr-workbench-v2-cl.md) | Analytics, Workbooks |
| [TrendMicro_XDR_Health_Check_CL](tables/trendmicro-xdr-health-check-cl.md) 📖 | Content | - | - | Workbooks |
| [TrendMicro_XDR_OAT_CL](tables/trendmicro-xdr-oat-cl.md) 📖 🔶 | Connector | [1](tables/trendmicro-xdr-oat-cl.md) | [1](tables/trendmicro-xdr-oat-cl.md) | Workbooks |
| [TrendMicro_XDR_OAT_Health_Check_CL](tables/trendmicro-xdr-oat-health-check-cl.md) | Content | - | - | Workbooks |
| [TrendMicro_XDR_RCA_Result_CL](tables/trendmicro-xdr-rca-result-cl.md) 📖 🔶 | Connector | [1](tables/trendmicro-xdr-rca-result-cl.md) | [1](tables/trendmicro-xdr-rca-result-cl.md) | - |
| [TrendMicro_XDR_RCA_Task_CL](tables/trendmicro-xdr-rca-task-cl.md) 📖 🔶 | Connector | [1](tables/trendmicro-xdr-rca-task-cl.md) | [1](tables/trendmicro-xdr-rca-task-cl.md) | - |
| [TrendMicro_XDR_WORKBENCH_CL](tables/trendmicro-xdr-workbench-cl.md) 📖 🔶 | Connector | [1](tables/trendmicro-xdr-workbench-cl.md) | [1](tables/trendmicro-xdr-workbench-cl.md) | Analytics, Workbooks (2), custom_detection |
| [TrendMicroCAS_CL](tables/trendmicrocas-cl.md) 📖 🔶 | Connector | [1](tables/trendmicrocas-cl.md) | [1](tables/trendmicrocas-cl.md) | custom_detection |
| [TrendMicroCASV2_CL](tables/trendmicrocasv2-cl.md) 📖 | Connector | [1](tables/trendmicrocasv2-cl.md) | [1](tables/trendmicrocasv2-cl.md) | custom_detection |
| [Tropico_Alerts_CL](tables/tropico-alerts-cl.md) 📖 | Connector | [1](tables/tropico-alerts-cl.md) | [1](tables/tropico-alerts-cl.md) | - |
| [Tropico_Events_CL](tables/tropico-events-cl.md) 📖 | Connector | [1](tables/tropico-events-cl.md) | [1](tables/tropico-events-cl.md) | - |
| [Tropico_Incidents_CL](tables/tropico-incidents-cl.md) 📖 | Connector | [1](tables/tropico-incidents-cl.md) | [1](tables/tropico-incidents-cl.md) | - |
| [TSIIngress](tables/tsiingress.md) 📖 | Docs | - | - | - |
| [Ttp_Attachment_CL](tables/ttp-attachment-cl.md) 📖 | Connector | [1](tables/ttp-attachment-cl.md) | [1](tables/ttp-attachment-cl.md) | Analytics, Workbooks |
| [Ttp_Impersonation_CL](tables/ttp-impersonation-cl.md) 📖 | Connector | [1](tables/ttp-impersonation-cl.md) | [1](tables/ttp-impersonation-cl.md) | Analytics, Workbooks |
| [Ttp_Url_CL](tables/ttp-url-cl.md) 📖 | Connector | [1](tables/ttp-url-cl.md) | [1](tables/ttp-url-cl.md) | Analytics, Workbooks |

## U

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [UAApp](tables/uaapp.md) 📖 | Docs | - | - | - |
| [UAComputer](tables/uacomputer.md) 📖 | Docs | - | - | - |
| [UAComputerRank](tables/uacomputerrank.md) 📖 | Docs | - | - | - |
| [UADriver](tables/uadriver.md) 📖 | Docs | - | - | - |
| [UADriverProblemCodes](tables/uadriverproblemcodes.md) 📖 | Docs | - | - | - |
| [UAFeedback](tables/uafeedback.md) 📖 | Docs | - | - | - |
| [UAIESiteDiscovery](tables/uaiesitediscovery.md) 📖 | Docs | - | - | - |
| [UAOfficeAddIn](tables/uaofficeaddin.md) 📖 | Docs | - | - | - |
| [UAProposedActionPlan](tables/uaproposedactionplan.md) 📖 | Docs | - | - | - |
| [UASysReqIssue](tables/uasysreqissue.md) 📖 | Docs | - | - | - |
| [UAUpgradedComputer](tables/uaupgradedcomputer.md) 📖 | Docs | - | - | - |
| [Ubiquiti_CL](tables/ubiquiti-cl.md) | Connector | [2](tables/ubiquiti-cl.md) | [2](tables/ubiquiti-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [UCClient](tables/ucclient.md) 📖 | Docs | - | - | - |
| [UCClientReadinessStatus](tables/ucclientreadinessstatus.md) 📖 | Docs | - | - | - |
| [UCClientUpdateStatus](tables/ucclientupdatestatus.md) 📖 | Docs | - | - | - |
| [UCDeviceAlert](tables/ucdevicealert.md) 📖 | Docs | - | - | - |
| [UCDOAggregatedStatus](tables/ucdoaggregatedstatus.md) 📖 | Docs | - | - | - |
| [UCDOStatus](tables/ucdostatus.md) 📖 | Docs | - | - | - |
| [UCServiceUpdateStatus](tables/ucserviceupdatestatus.md) 📖 | Docs | - | - | - |
| [UCUpdateAlert](tables/ucupdatealert.md) 📖 | Docs | - | - | - |
| [Unifi_SiteManager_Devices_CL](tables/unifi-sitemanager-devices-cl.md) 📖 | Connector | [1](tables/unifi-sitemanager-devices-cl.md) | [1](tables/unifi-sitemanager-devices-cl.md) | Analytics, Hunting, Workbooks |
| [Unifi_SiteManager_Hosts_CL](tables/unifi-sitemanager-hosts-cl.md) 📖 | Connector | [1](tables/unifi-sitemanager-hosts-cl.md) | [1](tables/unifi-sitemanager-hosts-cl.md) | Analytics, Hunting, Workbooks |
| [Unifi_SiteManager_ISPMetrics_CL](tables/unifi-sitemanager-ispmetrics-cl.md) 📖 | Connector | [1](tables/unifi-sitemanager-ispmetrics-cl.md) | [1](tables/unifi-sitemanager-ispmetrics-cl.md) | Analytics, Hunting, Workbooks |
| [Unifi_SiteManager_Sites_CL](tables/unifi-sitemanager-sites-cl.md) 📖 | Connector | [1](tables/unifi-sitemanager-sites-cl.md) | [1](tables/unifi-sitemanager-sites-cl.md) | Analytics, Hunting, Workbooks |
| [UniqkeyEvents_CL](tables/uniqkeyevents-cl.md) 📖 | Connector | [1](tables/uniqkeyevents-cl.md) | [1](tables/uniqkeyevents-cl.md) | Analytics, Workbooks |
| [Update](tables/update.md) 📖 | Content | [2](tables/update.md) | - | Workbooks (2) |
| [UpdateRunProgress](tables/updaterunprogress.md) 📖 | Docs | - | - | - |
| [UpdateSummary](tables/updatesummary.md) 📖 | Content | [1](tables/updatesummary.md) | - | Workbooks |
| [UpwindCatalogAssets_CL](tables/upwindcatalogassets-cl.md) 📖 | Connector | [1](tables/upwindcatalogassets-cl.md) | [1](tables/upwindcatalogassets-cl.md) | - |
| [UpwindLogsAssets_CL](tables/upwindlogsassets-cl.md) 📖 | Schema | - | - | - |
| [UrlClickEvents](tables/urlclickevents.md) 📖 | Connector | [7](tables/urlclickevents.md) | [1](tables/urlclickevents.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [Usage](tables/usage.md) 📖 | Content | [9](tables/usage.md) | - | Analytics, Hunting, Playbooks, Workbooks (2), custom_detection |
| [UserAccessAnalytics](tables/useraccessanalytics.md) 📖 | Content | - | - | Workbooks |
| [UserPeerAnalytics](tables/userpeeranalytics.md) 📖 | Content | - | - | Workbooks |
| [Users_CL](tables/users-cl.md) | Content | - | - | Playbooks |
| [UtimacoESKMKmipServerLogs_CL](tables/utimacoeskmkmipserverlogs-cl.md) 📖 | Connector | [1](tables/utimacoeskmkmipserverlogs-cl.md) | [1](tables/utimacoeskmkmipserverlogs-cl.md) | Analytics, Hunting, Workbooks |

## V

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [Vaikora_AgentSignals_CL](tables/vaikora-agentsignals-cl.md) 📖 🔶 | Connector | [2](tables/vaikora-agentsignals-cl.md) | [1](tables/vaikora-agentsignals-cl.md) | Analytics, Playbooks, Workbooks |
| [Vaikora_SecurityAlerts_CL](tables/vaikora-securityalerts-cl.md) 📖 | Schema | - | - | - |
| [VaikoraO365_Quarantine_CL](tables/vaikorao365-quarantine-cl.md) 📖 🔶 | Content | [1](tables/vaikorao365-quarantine-cl.md) | - | Analytics, Workbooks |
| [ValenceAlert_CL](tables/valencealert-cl.md) 📖 🔶 | Docs | - | - | - |
| [ValenceAlerts_CL](tables/valencealerts-cl.md) 📖 | Connector | [1](tables/valencealerts-cl.md) | [1](tables/valencealerts-cl.md) | Analytics, Workbooks |
| [ValenceAuditLogs_CL](tables/valenceauditlogs-cl.md) 📖 | Connector | [1](tables/valenceauditlogs-cl.md) | [1](tables/valenceauditlogs-cl.md) | - |
| [ValimailEnforceEvents_CL](tables/valimailenforceevents-cl.md) 📖 | Connector | [1](tables/valimailenforceevents-cl.md) | [1](tables/valimailenforceevents-cl.md) | Analytics, Hunting |
| [VaronisAlerts_CL](tables/varonisalerts-cl.md) 📖 🔶 | Connector | [1](tables/varonisalerts-cl.md) | [1](tables/varonisalerts-cl.md) | - |
| [VaronisAlertsV2_CL](tables/varonisalertsv2-cl.md) 📖 🔶 | Connector | [1](tables/varonisalertsv2-cl.md) | [1](tables/varonisalertsv2-cl.md) | Analytics, Workbooks |
| [VaronisResources_CL](tables/varonisresources-cl.md) 📖 | Connector | [1](tables/varonisresources-cl.md) | [1](tables/varonisresources-cl.md) | - |
| [vcenter_CL](tables/vcenter-cl.md) 📖 | Connector | [2](tables/vcenter-cl.md) | [2](tables/vcenter-cl.md) | Analytics, Workbooks (2), custom_detection |
| [VCoreMongoRequests](tables/vcoremongorequests.md) 📖 | Docs | - | - | - |
| [vectra_beacon_CL](tables/vectra-beacon-cl.md) 📖 | Connector | [1](tables/vectra-beacon-cl.md) | [1](tables/vectra-beacon-cl.md) | - |
| [vectra_dcerpc_CL](tables/vectra-dcerpc-cl.md) 📖 | Connector | [1](tables/vectra-dcerpc-cl.md) | [1](tables/vectra-dcerpc-cl.md) | - |
| [vectra_dhcp_CL](tables/vectra-dhcp-cl.md) 📖 | Connector | [1](tables/vectra-dhcp-cl.md) | [1](tables/vectra-dhcp-cl.md) | - |
| [vectra_dns_CL](tables/vectra-dns-cl.md) 📖 | Connector | [1](tables/vectra-dns-cl.md) | [1](tables/vectra-dns-cl.md) | - |
| [vectra_http_CL](tables/vectra-http-cl.md) 📖 | Connector | [1](tables/vectra-http-cl.md) | [1](tables/vectra-http-cl.md) | - |
| [vectra_isession_CL](tables/vectra-isession-cl.md) 📖 | Connector | [1](tables/vectra-isession-cl.md) | [1](tables/vectra-isession-cl.md) | - |
| [vectra_kerberos_CL](tables/vectra-kerberos-cl.md) 📖 | Connector | [1](tables/vectra-kerberos-cl.md) | [1](tables/vectra-kerberos-cl.md) | - |
| [vectra_ldap_CL](tables/vectra-ldap-cl.md) 📖 | Connector | [1](tables/vectra-ldap-cl.md) | [1](tables/vectra-ldap-cl.md) | - |
| [vectra_match_CL](tables/vectra-match-cl.md) 📖 | Schema | - | - | - |
| [vectra_ntlm_CL](tables/vectra-ntlm-cl.md) 📖 | Connector | [1](tables/vectra-ntlm-cl.md) | [1](tables/vectra-ntlm-cl.md) | - |
| [vectra_radius_CL](tables/vectra-radius-cl.md) 📖 | Connector | [1](tables/vectra-radius-cl.md) | [1](tables/vectra-radius-cl.md) | - |
| [vectra_rdp_CL](tables/vectra-rdp-cl.md) 📖 | Connector | [1](tables/vectra-rdp-cl.md) | [1](tables/vectra-rdp-cl.md) | - |
| [vectra_smbfiles_CL](tables/vectra-smbfiles-cl.md) 📖 | Connector | [1](tables/vectra-smbfiles-cl.md) | [1](tables/vectra-smbfiles-cl.md) | - |
| [vectra_smbmapping_CL](tables/vectra-smbmapping-cl.md) 📖 | Connector | [1](tables/vectra-smbmapping-cl.md) | [1](tables/vectra-smbmapping-cl.md) | - |
| [vectra_smtp_CL](tables/vectra-smtp-cl.md) 📖 | Connector | [1](tables/vectra-smtp-cl.md) | [1](tables/vectra-smtp-cl.md) | - |
| [vectra_ssh_CL](tables/vectra-ssh-cl.md) 📖 | Connector | [1](tables/vectra-ssh-cl.md) | [1](tables/vectra-ssh-cl.md) | - |
| [vectra_ssl_CL](tables/vectra-ssl-cl.md) 📖 | Connector | [1](tables/vectra-ssl-cl.md) | [1](tables/vectra-ssl-cl.md) | - |
| [vectra_x509_CL](tables/vectra-x509-cl.md) 📖 | Connector | [1](tables/vectra-x509-cl.md) | [1](tables/vectra-x509-cl.md) | - |
| [VectraStream_CL](tables/vectrastream-cl.md) 📖 🔶 | Connector | [2](tables/vectrastream-cl.md) | [2](tables/vectrastream-cl.md) | - |
| [VeeamAuthorizationEvents_CL](tables/veeamauthorizationevents-cl.md) 📖 | Connector | [1](tables/veeamauthorizationevents-cl.md) | [1](tables/veeamauthorizationevents-cl.md) | Workbooks |
| [VeeamCovewareFindings_CL](tables/veeamcovewarefindings-cl.md) 📖 | Connector | [1](tables/veeamcovewarefindings-cl.md) | [1](tables/veeamcovewarefindings-cl.md) | Workbooks |
| [VeeamMalwareEvents_CL](tables/veeammalwareevents-cl.md) 📖 | Connector | [1](tables/veeammalwareevents-cl.md) | [1](tables/veeammalwareevents-cl.md) | Analytics, Workbooks |
| [VeeamOneTriggeredAlarms_CL](tables/veeamonetriggeredalarms-cl.md) 📖 | Connector | [1](tables/veeamonetriggeredalarms-cl.md) | [1](tables/veeamonetriggeredalarms-cl.md) | Analytics, Workbooks |
| [VeeamSecurityComplianceAnalyzer_CL](tables/veeamsecuritycomplianceanalyzer-cl.md) 📖 | Connector | [1](tables/veeamsecuritycomplianceanalyzer-cl.md) | [1](tables/veeamsecuritycomplianceanalyzer-cl.md) | Analytics, Workbooks |
| [VeeamSessions_CL](tables/veeamsessions-cl.md) 📖 | Connector | [1](tables/veeamsessions-cl.md) | [1](tables/veeamsessions-cl.md) | Analytics |
| [VersasecCmsErrorLogs_CL](tables/versaseccmserrorlogs-cl.md) 📖 | Connector | [1](tables/versaseccmserrorlogs-cl.md) | [1](tables/versaseccmserrorlogs-cl.md) | - |
| [VersasecCmsSysLogs_CL](tables/versaseccmssyslogs-cl.md) 📖 | Connector | [1](tables/versaseccmssyslogs-cl.md) | [1](tables/versaseccmssyslogs-cl.md) | - |
| [VIAudit](tables/viaudit.md) 📖 | Docs | - | - | - |
| [VIIndexing](tables/viindexing.md) 📖 | Docs | - | - | - |
| [VisaThreatIntelligenceIOC_CL](tables/visathreatintelligenceioc-cl.md) 📖 | Connector | [1](tables/visathreatintelligenceioc-cl.md) | [1](tables/visathreatintelligenceioc-cl.md) | Analytics, Workbooks |
| [VisionEvidence_CL](tables/visionevidence-cl.md) | Content | [1](tables/visionevidence-cl.md) | - | Workbooks |
| [VMBoundPort](tables/vmboundport.md) 📖 | Docs | - | - | - |
| [VMComputer](tables/vmcomputer.md) 📖 | Content | [1](tables/vmcomputer.md) | - | Workbooks (2) |
| [VMConnection](tables/vmconnection.md) 📖 | Content | [10](tables/vmconnection.md) | - | Analytics, Hunting, Workbooks (2), custom_detection |
| [VMProcess](tables/vmprocess.md) 📖 | Content | [1](tables/vmprocess.md) | - | Workbooks (2) |
| [vmray_emails_CL](tables/vmray-emails-cl.md) 📖 | Schema | - | - | - |
| [VMRaySubmissions_CL](tables/vmraysubmissions-cl.md) 📖 | Schema | - | - | - |
| [VMware_CWS_DLPLogs_CL](tables/vmware-cws-dlplogs-cl.md) 📖 | Connector | [1](tables/vmware-cws-dlplogs-cl.md) | [1](tables/vmware-cws-dlplogs-cl.md) | Analytics |
| [VMware_CWS_Health_CL](tables/vmware-cws-health-cl.md) 📖 | Connector | [1](tables/vmware-cws-health-cl.md) | [1](tables/vmware-cws-health-cl.md) | Workbooks |
| [VMware_CWS_Weblogs_CL](tables/vmware-cws-weblogs-cl.md) 📖 | Connector | [1](tables/vmware-cws-weblogs-cl.md) | [1](tables/vmware-cws-weblogs-cl.md) | Analytics, Workbooks |
| [VMware_SDWAN_EFSAPI_Health_CL](tables/vmware-sdwan-efsapi-health-cl.md) 📖 | Schema | - | - | - |
| [VMware_SDWAN_FirewallLogs_CL](tables/vmware-sdwan-firewalllogs-cl.md) 📖 | Content | [1](tables/vmware-sdwan-firewalllogs-cl.md) | - | Analytics |
| [VMware_VECO_EventLogs_CL](tables/vmware-veco-eventlogs-cl.md) 📖 | Connector | [1](tables/vmware-veco-eventlogs-cl.md) | [1](tables/vmware-veco-eventlogs-cl.md) | Analytics, Workbooks |
| [VMware_VECO_SearchAPI_Health_CL](tables/vmware-veco-searchapi-health-cl.md) 📖 | Schema | - | - | - |
| [VMwareWorkspaceOneDeviceApps](tables/vmwareworkspaceonedeviceapps.md) | Docs | - | - | - |
| [VMwareWorkspaceOneDeviceApps_CL](tables/vmwareworkspaceonedeviceapps-cl.md) 📖 | Connector | [1](tables/vmwareworkspaceonedeviceapps-cl.md) | [1](tables/vmwareworkspaceonedeviceapps-cl.md) | - |
| [VMwareWorkspaceOneDevices](tables/vmwareworkspaceonedevices.md) | Docs | - | - | - |
| [VMwareWorkspaceOneDevices_CL](tables/vmwareworkspaceonedevices-cl.md) 📖 | Connector | [1](tables/vmwareworkspaceonedevices-cl.md) | [1](tables/vmwareworkspaceonedevices-cl.md) | - |
| [VTDomainReport_CL](tables/vtdomainreport-cl.md) | Content | [1](tables/vtdomainreport-cl.md) | - | Playbooks |
| [VTFileReport_CL](tables/vtfilereport-cl.md) | Content | [1](tables/vtfilereport-cl.md) | - | Playbooks |
| [VTIPReport_CL](tables/vtipreport-cl.md) | Content | [1](tables/vtipreport-cl.md) | - | Playbooks |
| [VTURLReport_CL](tables/vturlreport-cl.md) | Content | [2](tables/vturlreport-cl.md) | - | Playbooks |
| [Vulns_AssetID_List_CL](tables/vulns-assetid-list-cl.md) | Content | [1](tables/vulns-assetid-list-cl.md) | - | Playbooks |

## W

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [W3CIISLog](tables/w3ciislog.md) 📖 | Connector | [9](tables/w3ciislog.md) | [2](tables/w3ciislog.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [WaaSDeploymentStatus](tables/waasdeploymentstatus.md) 📖 | Docs | - | - | - |
| [WaaSInsiderStatus](tables/waasinsiderstatus.md) 📖 | Docs | - | - | - |
| [WaaSUpdateStatus](tables/waasupdatestatus.md) 📖 | Docs | - | - | - |
| [Watchlist](tables/watchlist.md) 📖 | Content | [5](tables/watchlist.md) | - | Analytics, Hunting, Workbooks (2), custom_detection |
| [WDAVStatus](tables/wdavstatus.md) 📖 | Docs | - | - | - |
| [WDAVThreat](tables/wdavthreat.md) 📖 | Docs | - | - | - |
| [web_assets_CL](tables/web-assets-cl.md) 📖 🔶 | Connector | [1](tables/web-assets-cl.md) | [2](tables/web-assets-cl.md) | - |
| [WebPubSubConnectivity](tables/webpubsubconnectivity.md) 📖 | Docs | - | - | - |
| [WebPubSubHttpRequest](tables/webpubsubhttprequest.md) 📖 | Docs | - | - | - |
| [WebPubSubMessaging](tables/webpubsubmessaging.md) 📖 | Docs | - | - | - |
| [WebSession_Summarized_DstIP_CL](tables/websession-summarized-dstip-cl.md) 📖 🔶 | Content | [1](tables/websession-summarized-dstip-cl.md) | - | Analytics, Playbooks, Workbooks, custom_detection |
| [WebSession_Summarized_DstIPV1_CL](tables/websession-summarized-dstipv1-cl.md) 📖 🔶 | Content | [1](tables/websession-summarized-dstipv1-cl.md) | - | Analytics, Playbooks, Workbooks, custom_detection |
| [WebSession_Summarized_SrcInfo_CL](tables/websession-summarized-srcinfo-cl.md) 📖 🔶 | Content | [1](tables/websession-summarized-srcinfo-cl.md) | - | Analytics, Playbooks, Workbooks, custom_detection |
| [WebSession_Summarized_SrcInfoV1_CL](tables/websession-summarized-srcinfov1-cl.md) 📖 🔶 | Content | [1](tables/websession-summarized-srcinfov1-cl.md) | - | Analytics, Playbooks, Workbooks, custom_detection |
| [WebSession_Summarized_SrcIP_CL](tables/websession-summarized-srcip-cl.md) 📖 🔶 | Content | [1](tables/websession-summarized-srcip-cl.md) | - | Analytics, Playbooks, Workbooks, custom_detection |
| [WebSession_Summarized_SrcIPV1_CL](tables/websession-summarized-srcipv1-cl.md) 📖 🔶 | Content | [1](tables/websession-summarized-srcipv1-cl.md) | - | Analytics, Playbooks, Workbooks, custom_detection |
| [WebSession_Summarized_ThreatInfo_CL](tables/websession-summarized-threatinfo-cl.md) 📖 🔶 | Content | [1](tables/websession-summarized-threatinfo-cl.md) | - | Analytics, Playbooks, Workbooks, custom_detection |
| [WebSession_Summarized_ThreatInfoV1_CL](tables/websession-summarized-threatinfov1-cl.md) 📖 🔶 | Content | [1](tables/websession-summarized-threatinfov1-cl.md) | - | Analytics, Playbooks, Workbooks, custom_detection |
| [WhisperASNReputation_CL](tables/whisperasnreputation-cl.md) 📖 | Content | [1](tables/whisperasnreputation-cl.md) | - | Analytics, Hunting, Workbooks |
| [WhisperHistory_CL](tables/whisperhistory-cl.md) 📖 | Content | [1](tables/whisperhistory-cl.md) | - | Analytics, Workbooks |
| [WhisperInfraContext_CL](tables/whisperinfracontext-cl.md) 📖 | Content | [1](tables/whisperinfracontext-cl.md) | - | Analytics, Hunting, Workbooks |
| [WhisperThreatIntel_CL](tables/whisperthreatintel-cl.md) 📖 | Content | [1](tables/whisperthreatintel-cl.md) | - | Analytics, Hunting, Workbooks |
| [Whois_Data_CL](tables/whois-data-cl.md) 📖 🔶 | Content | [1](tables/whois-data-cl.md) | - | Workbooks |
| [WhoisFreaksNRD_CL](tables/whoisfreaksnrd-cl.md) 📖 | Connector | [1](tables/whoisfreaksnrd-cl.md) | [1](tables/whoisfreaksnrd-cl.md) | Analytics |
| [WhoisFreaksNRDNoWhois_CL](tables/whoisfreaksnrdnowhois-cl.md) 📖 | Connector | [1](tables/whoisfreaksnrdnowhois-cl.md) | [1](tables/whoisfreaksnrdnowhois-cl.md) | Analytics |
| [WhoisFreaksThreat_CL](tables/whoisfreaksthreat-cl.md) 📖 | Connector | [1](tables/whoisfreaksthreat-cl.md) | [1](tables/whoisfreaksthreat-cl.md) | Analytics |
| [WhoisXMLNRD_CL](tables/whoisxmlnrd-cl.md) 📖 | Connector | [1](tables/whoisxmlnrd-cl.md) | [1](tables/whoisxmlnrd-cl.md) | Analytics, Hunting |
| [WhoisXMLThreatDomains_CL](tables/whoisxmlthreatdomains-cl.md) 📖 | Connector | [1](tables/whoisxmlthreatdomains-cl.md) | [1](tables/whoisxmlthreatdomains-cl.md) | Analytics |
| [WhoisXMLTyposquatting_CL](tables/whoisxmltyposquatting-cl.md) 📖 | Connector | [1](tables/whoisxmltyposquatting-cl.md) | [1](tables/whoisxmltyposquatting-cl.md) | Analytics, Hunting |
| [Windows365AuditLogs](tables/windows365auditlogs.md) 📖 | Docs | - | - | - |
| [Windows365CheckpointLogs](tables/windows365checkpointlogs.md) 📖 | Docs | - | - | - |
| [Windows365ConnectionErrorLogs](tables/windows365connectionerrorlogs.md) 📖 | Docs | - | - | - |
| [Windows365ConnectionLogs](tables/windows365connectionlogs.md) 📖 | Docs | - | - | - |
| [Windows365NetworkLogs](tables/windows365networklogs.md) 📖 | Docs | - | - | - |
| [WindowsClientAssessmentRecommendation](tables/windowsclientassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [WindowsEvent](tables/windowsevent.md) 📖 | Connector | [11](tables/windowsevent.md) | [2](tables/windowsevent.md) | Analytics, Hunting, Workbooks, custom_detection |
| [WindowsFirewall](tables/windowsfirewall.md) 📖 | Connector | [7](tables/windowsfirewall.md) | [1](tables/windowsfirewall.md) | Analytics, Workbooks (2) |
| [WindowsServerAssessmentRecommendation](tables/windowsserverassessmentrecommendation.md) 📖 | Docs | - | - | - |
| [WireData](tables/wiredata.md) 📖 | Content | [3](tables/wiredata.md) | - | Hunting, Workbooks |
| [WizAuditLogs_CL](tables/wizauditlogs-cl.md) 📖 🔶 | Connector | [1](tables/wizauditlogs-cl.md) | [1](tables/wizauditlogs-cl.md) | - |
| [WizAuditLogsV2_CL](tables/wizauditlogsv2-cl.md) 📖 🔶 | Connector | [1](tables/wizauditlogsv2-cl.md) | [1](tables/wizauditlogsv2-cl.md) | - |
| [WizAuditLogsV3_CL](tables/wizauditlogsv3-cl.md) | Connector | [1](tables/wizauditlogsv3-cl.md) | [1](tables/wizauditlogsv3-cl.md) | Workbooks |
| [WizAuditlogsV3_CL](tables/wizauditlogsv3-cl.md) 📖 | Schema | - | - | - |
| [WizDetectionsV3_CL](tables/wizdetectionsv3-cl.md) 📖 | Connector | [1](tables/wizdetectionsv3-cl.md) | [1](tables/wizdetectionsv3-cl.md) | Workbooks |
| [WizIssues_CL](tables/wizissues-cl.md) 📖 🔶 | Connector | [1](tables/wizissues-cl.md) | [1](tables/wizissues-cl.md) | - |
| [WizIssuesV2_CL](tables/wizissuesv2-cl.md) 📖 🔶 | Connector | [1](tables/wizissuesv2-cl.md) | [1](tables/wizissuesv2-cl.md) | - |
| [WizIssuesV3_CL](tables/wizissuesv3-cl.md) 📖 | Connector | [1](tables/wizissuesv3-cl.md) | [1](tables/wizissuesv3-cl.md) | Workbooks |
| [WizVulnerabilities_CL](tables/wizvulnerabilities-cl.md) 📖 🔶 | Connector | [1](tables/wizvulnerabilities-cl.md) | [1](tables/wizvulnerabilities-cl.md) | - |
| [WizVulnerabilitiesV2_CL](tables/wizvulnerabilitiesv2-cl.md) 📖 🔶 | Connector | [1](tables/wizvulnerabilitiesv2-cl.md) | [1](tables/wizvulnerabilitiesv2-cl.md) | - |
| [WorkloadDiagnosticLogs](tables/workloaddiagnosticlogs.md) 📖 | Docs | - | - | - |
| [WorkloadMonitoringPerf](tables/workloadmonitoringperf.md) 📖 | Docs | - | - | - |
| [Workplace_Facebook_CL](tables/workplace-facebook-cl.md) 📖 | Connector | [1](tables/workplace-facebook-cl.md) | [1](tables/workplace-facebook-cl.md) | - |
| [WOUserAudits](tables/wouseraudits.md) 📖 | Docs | - | - | - |
| [WOUserDiagnostics](tables/wouserdiagnostics.md) 📖 | Docs | - | - | - |
| [WsSecurityEvents_CL](tables/wssecurityevents-cl.md) 📖 | Connector | [2](tables/wssecurityevents-cl.md) | [2](tables/wssecurityevents-cl.md) | Workbooks |
| [WUDOAggregatedStatus](tables/wudoaggregatedstatus.md) 📖 | Docs | - | - | - |
| [WUDOStatus](tables/wudostatus.md) 📖 | Docs | - | - | - |
| [WVDAgentHealthStatus](tables/wvdagenthealthstatus.md) 📖 | Docs | - | - | - |
| [WVDAutoscaleEvaluationPooled](tables/wvdautoscaleevaluationpooled.md) 📖 | Docs | - | - | - |
| [WVDCheckpoints](tables/wvdcheckpoints.md) 📖 | Docs | - | - | - |
| [WVDConnectionGraphicsDataPreview](tables/wvdconnectiongraphicsdatapreview.md) 📖 | Docs | - | - | - |
| [WVDConnectionNetworkData](tables/wvdconnectionnetworkdata.md) 📖 | Docs | - | - | - |
| [WVDConnections](tables/wvdconnections.md) 📖 | Docs | - | - | - |
| [WVDErrors](tables/wvderrors.md) 📖 | Docs | - | - | - |
| [WVDFeeds](tables/wvdfeeds.md) 📖 | Docs | - | - | - |
| [WVDHostRegistrations](tables/wvdhostregistrations.md) 📖 | Docs | - | - | - |
| [WVDManagement](tables/wvdmanagement.md) 📖 | Docs | - | - | - |
| [WVDMultiLinkAdd](tables/wvdmultilinkadd.md) 📖 | Docs | - | - | - |
| [WVDSessionHostManagement](tables/wvdsessionhostmanagement.md) 📖 | Docs | - | - | - |

## X

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [X509_Data_CL](tables/x509-data-cl.md) 📖 🔶 | Content | [1](tables/x509-data-cl.md) | - | Workbooks |
| [XbowAssessments_CL](tables/xbowassessments-cl.md) 📖 | Connector | [1](tables/xbowassessments-cl.md) | [1](tables/xbowassessments-cl.md) | - |
| [XbowAssets_CL](tables/xbowassets-cl.md) 📖 | Connector | [1](tables/xbowassets-cl.md) | [1](tables/xbowassets-cl.md) | Analytics |
| [XbowFindings_CL](tables/xbowfindings-cl.md) 📖 | Connector | [1](tables/xbowfindings-cl.md) | [1](tables/xbowfindings-cl.md) | Analytics |
| [XposedOrNotBreachCatalog_CL](tables/xposedornotbreachcatalog-cl.md) 📖 | Connector | [1](tables/xposedornotbreachcatalog-cl.md) | [1](tables/xposedornotbreachcatalog-cl.md) | Analytics, Workbooks |
| [XposedOrNotExposures_CL](tables/xposedornotexposures-cl.md) 📖 | Connector | [1](tables/xposedornotexposures-cl.md) | [1](tables/xposedornotexposures-cl.md) | Analytics |

## Z

| Table | Discovered Via | Solutions | Connectors | Content |
|-------|:---------------|:---------:|:----------:|:--------|
| [ZeroFox_CTI_advanced_dark_web_CL](tables/zerofox-cti-advanced-dark-web-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-advanced-dark-web-cl.md) | [1](tables/zerofox-cti-advanced-dark-web-cl.md) | - |
| [ZeroFox_CTI_botnet_CL](tables/zerofox-cti-botnet-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-botnet-cl.md) | [1](tables/zerofox-cti-botnet-cl.md) | - |
| [ZeroFox_CTI_breaches_CL](tables/zerofox-cti-breaches-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-breaches-cl.md) | [1](tables/zerofox-cti-breaches-cl.md) | - |
| [ZeroFox_CTI_C2_CL](tables/zerofox-cti-c2-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-c2-cl.md) | [1](tables/zerofox-cti-c2-cl.md) | - |
| [ZeroFox_CTI_compromised_credentials_CL](tables/zerofox-cti-compromised-credentials-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-compromised-credentials-cl.md) | [1](tables/zerofox-cti-compromised-credentials-cl.md) | - |
| [ZeroFox_CTI_credit_cards_CL](tables/zerofox-cti-credit-cards-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-credit-cards-cl.md) | [1](tables/zerofox-cti-credit-cards-cl.md) | - |
| [ZeroFox_CTI_dark_web_CL](tables/zerofox-cti-dark-web-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-dark-web-cl.md) | [1](tables/zerofox-cti-dark-web-cl.md) | - |
| [ZeroFox_CTI_discord_CL](tables/zerofox-cti-discord-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-discord-cl.md) | [1](tables/zerofox-cti-discord-cl.md) | - |
| [ZeroFox_CTI_disruption_CL](tables/zerofox-cti-disruption-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-disruption-cl.md) | [1](tables/zerofox-cti-disruption-cl.md) | - |
| [ZeroFox_CTI_email_addresses_CL](tables/zerofox-cti-email-addresses-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-email-addresses-cl.md) | [1](tables/zerofox-cti-email-addresses-cl.md) | - |
| [ZeroFox_CTI_exploits_CL](tables/zerofox-cti-exploits-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-exploits-cl.md) | [1](tables/zerofox-cti-exploits-cl.md) | - |
| [ZeroFox_CTI_irc_CL](tables/zerofox-cti-irc-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-irc-cl.md) | [1](tables/zerofox-cti-irc-cl.md) | - |
| [ZeroFox_CTI_malware_CL](tables/zerofox-cti-malware-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-malware-cl.md) | [1](tables/zerofox-cti-malware-cl.md) | - |
| [ZeroFox_CTI_national_ids_CL](tables/zerofox-cti-national-ids-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-national-ids-cl.md) | [1](tables/zerofox-cti-national-ids-cl.md) | - |
| [ZeroFox_CTI_phishing_CL](tables/zerofox-cti-phishing-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-phishing-cl.md) | [1](tables/zerofox-cti-phishing-cl.md) | - |
| [ZeroFox_CTI_phone_numbers_CL](tables/zerofox-cti-phone-numbers-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-phone-numbers-cl.md) | [1](tables/zerofox-cti-phone-numbers-cl.md) | - |
| [ZeroFox_CTI_ransomware_CL](tables/zerofox-cti-ransomware-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-ransomware-cl.md) | [1](tables/zerofox-cti-ransomware-cl.md) | - |
| [ZeroFox_CTI_telegram_CL](tables/zerofox-cti-telegram-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-telegram-cl.md) | [1](tables/zerofox-cti-telegram-cl.md) | - |
| [ZeroFox_CTI_threat_actors_CL](tables/zerofox-cti-threat-actors-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-threat-actors-cl.md) | [1](tables/zerofox-cti-threat-actors-cl.md) | - |
| [ZeroFox_CTI_vulnerabilities_CL](tables/zerofox-cti-vulnerabilities-cl.md) 📖 🔶 | Connector | [1](tables/zerofox-cti-vulnerabilities-cl.md) | [1](tables/zerofox-cti-vulnerabilities-cl.md) | - |
| [ZeroFoxAdvancedDarkWeb_CL](tables/zerofoxadvanceddarkweb-cl.md) | Connector | [1](tables/zerofoxadvanceddarkweb-cl.md) | [1](tables/zerofoxadvanceddarkweb-cl.md) | - |
| [ZeroFoxAlertPoller_CL](tables/zerofoxalertpoller-cl.md) 📖 🔶 | Connector | [2](tables/zerofoxalertpoller-cl.md) | [2](tables/zerofoxalertpoller-cl.md) | Analytics |
| [ZeroFoxBotnet_CL](tables/zerofoxbotnet-cl.md) | Connector | [1](tables/zerofoxbotnet-cl.md) | [1](tables/zerofoxbotnet-cl.md) | - |
| [ZeroFoxBotnetCC_CL](tables/zerofoxbotnetcc-cl.md) | Connector | [1](tables/zerofoxbotnetcc-cl.md) | [1](tables/zerofoxbotnetcc-cl.md) | - |
| [ZeroFoxBreaches_CL](tables/zerofoxbreaches-cl.md) | Connector | [1](tables/zerofoxbreaches-cl.md) | [1](tables/zerofoxbreaches-cl.md) | - |
| [ZeroFoxCompromisedCredentials_CL](tables/zerofoxcompromisedcredentials-cl.md) | Connector | [1](tables/zerofoxcompromisedcredentials-cl.md) | [1](tables/zerofoxcompromisedcredentials-cl.md) | - |
| [ZeroFoxCreditCards_CL](tables/zerofoxcreditcards-cl.md) | Connector | [1](tables/zerofoxcreditcards-cl.md) | [1](tables/zerofoxcreditcards-cl.md) | - |
| [ZeroFoxDarkWeb_CL](tables/zerofoxdarkweb-cl.md) | Connector | [1](tables/zerofoxdarkweb-cl.md) | [1](tables/zerofoxdarkweb-cl.md) | - |
| [ZeroFoxDiscord_CL](tables/zerofoxdiscord-cl.md) | Connector | [1](tables/zerofoxdiscord-cl.md) | [1](tables/zerofoxdiscord-cl.md) | - |
| [ZeroFoxDisruption_CL](tables/zerofoxdisruption-cl.md) | Connector | [1](tables/zerofoxdisruption-cl.md) | [1](tables/zerofoxdisruption-cl.md) | - |
| [ZeroFoxEmailAddresses_CL](tables/zerofoxemailaddresses-cl.md) | Connector | [1](tables/zerofoxemailaddresses-cl.md) | [1](tables/zerofoxemailaddresses-cl.md) | - |
| [ZeroFoxExploits_CL](tables/zerofoxexploits-cl.md) | Connector | [1](tables/zerofoxexploits-cl.md) | [1](tables/zerofoxexploits-cl.md) | - |
| [ZeroFoxIndicators_CL](tables/zerofoxindicators-cl.md) | Connector | [1](tables/zerofoxindicators-cl.md) | [1](tables/zerofoxindicators-cl.md) | - |
| [ZeroFoxKeyIncidents_CL](tables/zerofoxkeyincidents-cl.md) | Connector | [1](tables/zerofoxkeyincidents-cl.md) | [1](tables/zerofoxkeyincidents-cl.md) | - |
| [ZeroFoxNationalIds_CL](tables/zerofoxnationalids-cl.md) | Connector | [1](tables/zerofoxnationalids-cl.md) | [1](tables/zerofoxnationalids-cl.md) | - |
| [ZeroFoxPhysicalThreats_CL](tables/zerofoxphysicalthreats-cl.md) | Connector | [1](tables/zerofoxphysicalthreats-cl.md) | [1](tables/zerofoxphysicalthreats-cl.md) | - |
| [ZeroFoxTelegram_CL](tables/zerofoxtelegram-cl.md) | Connector | [1](tables/zerofoxtelegram-cl.md) | [1](tables/zerofoxtelegram-cl.md) | - |
| [ZeroFoxVulnerabilities_CL](tables/zerofoxvulnerabilities-cl.md) | Connector | [1](tables/zerofoxvulnerabilities-cl.md) | [1](tables/zerofoxvulnerabilities-cl.md) | - |
| [ZimperiumIncidentLog_CL](tables/zimperiumincidentlog-cl.md) 📖 | Connector | [1](tables/zimperiumincidentlog-cl.md) | [1](tables/zimperiumincidentlog-cl.md) | - |
| [ZimperiumIncidentMitigationLog_CL](tables/zimperiumincidentmitigationlog-cl.md) 📖 | Connector | [1](tables/zimperiumincidentmitigationlog-cl.md) | [1](tables/zimperiumincidentmitigationlog-cl.md) | - |
| [ZimperiumMitigationLog_CL](tables/zimperiummitigationlog-cl.md) 📖 🔶 | Connector | [1](tables/zimperiummitigationlog-cl.md) | [1](tables/zimperiummitigationlog-cl.md) | - |
| [ZimperiumMitigationLogV2_CL](tables/zimperiummitigationlogv2-cl.md) 📖 | Connector | [1](tables/zimperiummitigationlogv2-cl.md) | [1](tables/zimperiummitigationlogv2-cl.md) | - |
| [ZimperiumThreatLog_CL](tables/zimperiumthreatlog-cl.md) 📖 🔶 | Connector | [1](tables/zimperiumthreatlog-cl.md) | [1](tables/zimperiumthreatlog-cl.md) | Workbooks |
| [ZimperiumThreatLogV2_CL](tables/zimperiumthreatlogv2-cl.md) 📖 | Connector | [1](tables/zimperiumthreatlogv2-cl.md) | [1](tables/zimperiumthreatlogv2-cl.md) | Workbooks |
| [ZNAccessOrchestratorAudit_CL](tables/znaccessorchestratoraudit-cl.md) 📖 | Schema | - | - | - |
| [ZNAccessOrchestratorAuditNativePoller_CL](tables/znaccessorchestratorauditnativepoller-cl.md) 📖 | Schema | - | - | - |
| [ZNAudit_CL](tables/znaudit-cl.md) | Connector | [1](tables/znaudit-cl.md) | [1](tables/znaudit-cl.md) | Analytics, Hunting, Workbooks |
| [ZNIdentityActivity_CL](tables/znidentityactivity-cl.md) | Connector | [1](tables/znidentityactivity-cl.md) | [1](tables/znidentityactivity-cl.md) | - |
| [ZNNetworkActivity_CL](tables/znnetworkactivity-cl.md) | Connector | [1](tables/znnetworkactivity-cl.md) | [1](tables/znnetworkactivity-cl.md) | - |
| [ZNRPCActivity_CL](tables/znrpcactivity-cl.md) | Connector | [1](tables/znrpcactivity-cl.md) | [1](tables/znrpcactivity-cl.md) | - |
| [ZNSegmentAudit_CL](tables/znsegmentaudit-cl.md) 📖 | Schema | - | - | - |
| [ZNSegmentAuditNativePoller_CL](tables/znsegmentauditnativepoller-cl.md) | Connector | [1](tables/znsegmentauditnativepoller-cl.md) | [2](tables/znsegmentauditnativepoller-cl.md) | Analytics, Hunting, Workbooks |
| [Zoom_CL](tables/zoom-cl.md) 📖 | Connector | [1](tables/zoom-cl.md) | [1](tables/zoom-cl.md) | Workbooks |
| [ZoomV2_CL](tables/zoomv2-cl.md) 📖 | Connector | [1](tables/zoomv2-cl.md) | [1](tables/zoomv2-cl.md) | Workbooks |
| [ZPA_CL](tables/zpa-cl.md) 📖 | Connector | [2](tables/zpa-cl.md) | [2](tables/zpa-cl.md) | Analytics, Hunting, Workbooks (2), custom_detection |
| [ZTSGraph](tables/ztsgraph.md) 📖 | Docs | - | - | - |
| [ZTSJobStatus](tables/ztsjobstatus.md) 📖 | Docs | - | - | - |
| [ZTSMetadata](tables/ztsmetadata.md) 📖 | Docs | - | - | - |
| [ZTSRequest](tables/ztsrequest.md) 📖 | Docs | - | - | - |

---

**Browse:** [🏠](README.md) · [Solutions](solutions-index.md) · [Connectors](connectors-index.md) · [Methods](methods-index.md) · **Tables** · [Content](content/content-index.md) · [Parsers](parsers/parsers-index.md) · [ASIM Parsers](asim/asim-index.md) · [ASIM Products](asim/asim-products-index.md) · [Logic Apps](logic-apps/logic-apps-index.md) · [📊](statistics.md)

