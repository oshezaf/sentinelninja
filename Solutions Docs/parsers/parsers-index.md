# Parsers Index

This page lists all non-ASIM parsers available in Microsoft Sentinel.

Parsers are KQL functions that transform and normalize log data for easier querying.

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · **Parsers** · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

---

**774 parsers** (36 legacy, 711 solution, 27 discovered). See [📊 Statistics](../statistics.md) for detailed breakdowns.

*Legacy parsers are located in the top-level `/Parsers` folder. Solution parsers are included within specific solution packages.*

> ⚠️ Discovered parsers were found in solution folders but are not listed in the Solution JSON file. They may be legacy items, under development, or excluded from the official solution package.

---

**Jump to:** [A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) | [H](#h) | [I](#i) | [J](#j) | [L](#l) | [M](#m) | [N](#n) | [O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) | [V](#v) | [W](#w) | [X](#x) | [Z](#z)

> **Source:** 📦 Solution | 📂 Legacy

## A

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [AADUserInfo](aaduserinfo.md) | 📂 *Legacy* | AADUserInfo_CL |
| [AbnormalSecurityAbuseMailbox](abnormalsecurityabusemailbox.md) | 📦 [AbnormalSecurity](../solutions/abnormalsecurity.md) | ABNORMAL_SECURITY_ABUSE_MAILBOX_CL |
| [AbnormalSecurityAtoCases](abnormalsecurityatocases.md) | 📦 [AbnormalSecurity](../solutions/abnormalsecurity.md) | ABNORMAL_SECURITY_ATO_CASE_CL |
| [AbnormalSecurityThreatLog](abnormalsecuritythreatlog.md) | 📦 [AbnormalSecurity](../solutions/abnormalsecurity.md) | ABNORMAL_SECURITY_THREAT_LOG_CL |
| [AbnormalSecurityVendorCases](abnormalsecurityvendorcases.md) | 📦 [AbnormalSecurity](../solutions/abnormalsecurity.md) | ABNORMAL_SECURITY_VENDOR_CASE_CL |
| [ADOAuditLogs](adoauditlogs.md) | 📦 [AzureDevOpsAuditing](../solutions/azuredevopsauditing.md) | ADOAuditLogs_CL, AzureDevOpsAuditing |
| [afad_parser](afad-parser.md) | 📦 [Tenable App](../solutions/tenable-app.md) | Tenable_IE_CL |
| [afad_parser](afad-parser.md) ⚠️ | 📦 [TenableAD](../solutions/tenablead.md) | Tenable_ad_CL |
| [afad_parser](afad-parser.md) ⚠️ | 📦 [TenableAD](../solutions/tenablead.md) | Tenable_ad_CL |
| [afad_parser.kql](afad-parser.kql.md) ⚠️ | 📦 [Alsid For AD](../solutions/alsid-for-ad.md) | AlsidForADLog_CL |
| [AIShield](aishield.md) | 📦 [AIShield AI Security Monitoring](../solutions/aishield-ai-security-monitoring.md) | AIShield_CL |
| [AkamaiSIEMEvent](akamaisiemevent.md) | 📦 [Akamai Security Events](../solutions/akamai-security-events.md) | CommonSecurityLog |
| [Alerts_advisory](alerts-advisory.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_assets](alerts-assets.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_bit_bucket](alerts-bit-bucket.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_cloud_storage](alerts-cloud-storage.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_compromised_endpoints_cookies](alerts-compromised-endpoints-cookies.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_compromised_files](alerts-compromised-files.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_cyber_crime_forums](alerts-cyber-crime-forums.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_darkweb_data_breaches](alerts-darkweb-data-breaches.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_darkweb_marketplaces](alerts-darkweb-marketplaces.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_darkweb_ransomware](alerts-darkweb-ransomware.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_defacement_content](alerts-defacement-content.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_defacement_keyword](alerts-defacement-keyword.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_defacement_url](alerts-defacement-url.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_discord](alerts-discord.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_docker](alerts-docker.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_domain_expiry](alerts-domain-expiry.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_domain_watchlist](alerts-domain-watchlist.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_flash_report](alerts-flash-report.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_github](alerts-github.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_hacktivism](alerts-hacktivism.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_i2p](alerts-i2p.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_iocs](alerts-iocs.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_ip_risk_score](alerts-ip-risk-score.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_leaked_credentials](alerts-leaked-credentials.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_malicious_ads](alerts-malicious-ads.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_mobile_apps](alerts-mobile-apps.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_new_vulnerability](alerts-new-vulnerability.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_news_feed](alerts-news-feed.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_osint](alerts-osint.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_ot_ics](alerts-ot-ics.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_pastebin](alerts-pastebin.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_phishing](alerts-phishing.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_physical_threats](alerts-physical-threats.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_postman](alerts-postman.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_product_vulnerability](alerts-product-vulnerability.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_ransomware_updates](alerts-ransomware-updates.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_social_media_monitoring](alerts-social-media-monitoring.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_ssl_expiry](alerts-ssl-expiry.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_stealer_logs](alerts-stealer-logs.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_subdomains](alerts-subdomains.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_suspicious_domains](alerts-suspicious-domains.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_telegram_mentions](alerts-telegram-mentions.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_tor_links](alerts-tor-links.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_vulnerability](alerts-vulnerability.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [Alerts_web_applications](alerts-web-applications.md) | 📦 [Cyble Vision](../solutions/cyble-vision.md) | CybleVisionAlerts_CL |
| [AlertsCompromisedCredential](alertscompromisedcredential.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertscompromisedcredentialdata_CL |
| [AlertsCtep](alertsctep.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertsctepdata_CL |
| [AlertsDLP](alertsdlp.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertsdlpdata_CL |
| [AlertsMalsite](alertsmalsite.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertsmalsitedata_CL |
| [AlertsMalware](alertsmalware.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertsmalwaredata_CL |
| [AlertsPolicy](alertspolicy.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertspolicydata_CL |
| [AlertsQuarantine](alertsquarantine.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertsquarantinedata_CL |
| [AlertsRemediation](alertsremediation.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertsremediationdata_CL |
| [AlertsSecurityAssessment](alertssecurityassessment.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertssecurityassessmentdata_CL |
| [AlertsUba](alertsuba.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | alertsubadata_CL |
| [AliCloud](alicloud.md) | 📦 [Alibaba Cloud](../solutions/alibaba-cloud.md) | AliCloud_CL |
| [ApacheHTTPServer](apachehttpserver.md) | 📦 [ApacheHTTPServer](../solutions/apachehttpserver.md) | ApacheHTTPServer_CL |
| [ApigeeX](apigeex.md) | 📦 [Google Apigee](../solutions/google-apigee.md) | ApigeeX_CL, GoogleApigeeXV2_CL |
| [ApigeeXv2](apigeexv2.md) | 📦 [Google Apigee](../solutions/google-apigee.md) | ApigeeXV2_CL |
| [ArmisActivities](armisactivities.md) | 📦 [Armis](../solutions/armis.md) | Armis_Activities_CL |
| [ArmisAlerts](armisalerts.md) | 📦 [Armis](../solutions/armis.md) | Armis_Alerts_CL |
| [ArmisAuditLogs](armisauditlogs.md) | 📦 [Armis](../solutions/armis.md) | ArmisAuditLog_CL |
| [ArmisDevice](armisdevice.md) | 📦 [Armis](../solutions/armis.md) | Armis_Devices_CL |
| [ArubaClearPass](arubaclearpass.md) | 📦 [Aruba ClearPass](../solutions/aruba-clearpass.md) | CommonSecurityLog |
| [ASimAuditEventAirlockDigital](asimauditeventairlockdigital.md) | 📦 [AirlockDigital](../solutions/airlockdigital.md) | AirlockDigitalServerActivities_CL |
| [ASimAuditEventAirlockDigitalPolicyChange](asimauditeventairlockdigitalpolicychange.md) | 📦 [AirlockDigital](../solutions/airlockdigital.md) | AirlockDigitalPolicyChanges_CL |
| [ASimAuditEventDelineaPlatform](asimauditeventdelineaplatform.md) | 📦 [Delinea Platform](../solutions/delinea-platform.md) | DelineaAuditEvents_CL |
| [ASimNetworkSessionTailscale](asimnetworksessiontailscale.md) | 📦 [Tailscale (CCF)](../solutions/tailscale-ccf.md) | Tailscale_Network_CL |
| [ASimProcessEventAirlockDigital](asimprocesseventairlockdigital.md) | 📦 [AirlockDigital](../solutions/airlockdigital.md) | AirlockDigitalExecutionHistories_CL |
| [AssignedIPAddress](assignedipaddress.md) | 📦 [MicrosoftDefenderForEndpoint](../solutions/microsoftdefenderforendpoint.md) | DeviceNetworkInfo |
| [Auth0](auth0.md) | 📦 [Auth0](../solutions/auth0.md) | Auth0AM_CL, Auth0_CL |
| [Auth0AM](auth0am.md) | 📦 [Auth0](../solutions/auth0.md) | Auth0AM_CL, Auth0Logs_CL |
| [AwarenessPerformanceDetails](awarenessperformancedetails.md) | 📦 [Mimecast](../solutions/mimecast.md) | Awareness_Performance_Details_CL |
| [AwarenessSafeScore](awarenesssafescore.md) | 📦 [Mimecast](../solutions/mimecast.md) | Awareness_SafeScore_Details_CL |
| [AwarenessUserData](awarenessuserdata.md) | 📦 [Mimecast](../solutions/mimecast.md) | Awareness_User_Data_CL |
| [AwarenessWatchlist](awarenesswatchlist.md) | 📦 [Mimecast](../solutions/mimecast.md) | Awareness_Watchlist_Details_CL |
| [AWSALBAccessLogsData](awsalbaccesslogsdata.md) | 📦 [AWS ELB](../solutions/aws-elb.md) | AWSALBAccessLogs, AWSALBAccessLogs_CL |
| [AWSELBFlowLogsData](awselbflowlogsdata.md) | 📦 [AWS ELB](../solutions/aws-elb.md) | AWSELBFlowLogs, AWSELBFlowLogs_CL |
| [AWSNLBAccessLogsData](awsnlbaccesslogsdata.md) | 📦 [AWS ELB](../solutions/aws-elb.md) | AWSNLBAccessLogs, AWSNLBAccessLogs_CL |
| [AzureFirewallApplicationRule](azurefirewallapplicationrule.md) | 📂 *Legacy* | AzureDiagnostics |
| [AzureFirewallDnsProxy](azurefirewalldnsproxy.md) | 📂 *Legacy* | ? |
| [AzureFirewallNetworkRule](azurefirewallnetworkrule.md) | 📂 *Legacy* | AzureDiagnostics |

## B

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [BarracudaWAFAccessLogs](barracudawafaccesslogs.md) | 📦 [Barracuda WAF](../solutions/barracuda-waf.md) | BarracudaWAFAccessLogs_CL |
| [BarracudaWAFAuditLogs](barracudawafauditlogs.md) | 📦 [Barracuda WAF](../solutions/barracuda-waf.md) | BarracudaWAFAuditLogs_CL |
| [BarracudaWAFNetworkFirewallLogs](barracudawafnetworkfirewalllogs.md) | 📦 [Barracuda WAF](../solutions/barracuda-waf.md) | BarracudaWAFNetworkFirewallLogs_CL |
| [BarracudaWAFSystemLogs](barracudawafsystemlogs.md) | 📦 [Barracuda WAF](../solutions/barracuda-waf.md) | BarracudaWAFSystemLogs_CL |
| [BarracudaWAFWebFirewallLogs](barracudawafwebfirewalllogs.md) | 📦 [Barracuda WAF](../solutions/barracuda-waf.md) | BarracudaWAFWebFirewallLogs_CL |
| [BigIDDSPMCases](bigiddspmcases.md) | 📦 [BigID](../solutions/bigid.md) | BigIDDSPMCaseClassifiers_CL, BigIDDSPMCases_CL |
| [Bitglass](bitglass.md) | 📦 [Bitglass](../solutions/bitglass.md) | BitglassLogs_CL |
| [BitSightAlerts](bitsightalerts.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightAlerts_CL, BitsightAlerts_data_CL |
| [BitSightBreaches](bitsightbreaches.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightBreaches_CL, BitsightBreaches_data_CL |
| [BitSightCompanyDetails](bitsightcompanydetails.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightCompanyDetails_CL, BitsightCompany_details_CL |
| [BitSightCompanyRatingDetails](bitsightcompanyratingdetails.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightCompanyRatingDetails_CL |
| [BitSightCompanyRatings](bitsightcompanyratings.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightCompanyRatingDetails_CL, BitsightCompany_rating_details_CL |
| [BitSightDiligenceHistoricalStatistics](bitsightdiligencehistoricalstatistics.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightDiligenceHistoricalStatistics_CL, BitsightDiligence_historical_statistics_CL |
| [BitSightDiligenceStatistics](bitsightdiligencestatistics.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightDiligenceStatistics_CL, BitsightDiligence_statistics_CL |
| [BitSightFindingsData](bitsightfindingsdata.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightFindings_CL, BitsightFindings_data_CL |
| [BitSightFindingsSummary](bitsightfindingssummary.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightFindingsSummary_CL, BitsightFindings_summary_CL, ... |
| [BitSightGraphData](bitsightgraphdata.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightCompanyDetails_CL, BitsightGraph_data_CL |
| [BitSightIndustrialStatistics](bitsightindustrialstatistics.md) | 📦 [BitSight](../solutions/bitsight.md) | BitsightIndustrialStatistics_CL, BitsightIndustrial_statistics_CL |
| [BitSightObservationStatistics](bitsightobservationstatistics.md) | 📦 [BitSight](../solutions/bitsight.md) | BitSightObservationStatistics_CL, BitsightObservation_statistics_CL |
| [BitSightVulnerabilitiesFindingsSummary](bitsightvulnerabilitiesfindingssummary.md) | 📦 [BitSight](../solutions/bitsight.md) | BitsightVulnerabilitiesFindingsSummary_CL |
| [BitwardenEventLogs](bitwardeneventlogs.md) | 📦 [Bitwarden](../solutions/bitwarden.md) | BitwardenEventLogs_CL, BitwardenGroups_CL, ... |
| [BoxEvents](boxevents.md) | 📦 [Box](../solutions/box.md) | BoxEventsV2_CL, BoxEvents_CL |

## C

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [CassandraAuditLog](cassandraauditlog.md) | 📂 *Legacy* | CassandraAuditLog_CL |
| [CBS_BreachedCredentials](cbs-breachedcredentials.md) | 📦 [CTM360](../solutions/ctm360.md) | CBS_BreachedCredentials_AzureV2_CL, CBS_BreachedCredentials_CL |
| [CBS_CompromisedCards](cbs-compromisedcards.md) | 📦 [CTM360](../solutions/ctm360.md) | CBS_CompromisedCards_AzureV2_CL, CBS_CompromisedCards_CL |
| [CBS_DomainInfringement](cbs-domaininfringement.md) | 📦 [CTM360](../solutions/ctm360.md) | CBS_DomainInfringement_AzureV2_CL, CBS_DomainInfringement_CL |
| [CBS_MalwareLogs](cbs-malwarelogs.md) | 📦 [CTM360](../solutions/ctm360.md) | CBS_MalwareLogs_AzureV2_CL, CBS_MalwareLogs_CL |
| [CBS_SubdomainInfringement](cbs-subdomaininfringement.md) | 📦 [CTM360](../solutions/ctm360.md) | CBS_SubdomainInfringement_AzureV2_CL, CBS_SubdomainInfringement_CL |
| [CBSLog](cbslog.md) | 📦 [CTM360](../solutions/ctm360.md) | CBSLog_AzureV2_CL, CBSLog_Azure_1_CL |
| [CensysRiskEvents](censysriskevents.md) | 📦 [Censys Supplier Risk](../solutions/censys-supplier-risk.md) | CensysRiskEvents_CL |
| [CensysRisks](censysrisks.md) | 📦 [Censys Supplier Risk](../solutions/censys-supplier-risk.md) | ? |
| [CGFWFirewallActivity](cgfwfirewallactivity.md) | 📦 [Barracuda CloudGen Firewall](../solutions/barracuda-cloudgen-firewall.md) | Syslog |
| [CheckPointEmailSecAntiPhishingExceptions](checkpointemailsecantiphishingexceptions.md) | 📦 [Checkpoint Email Security](../solutions/checkpoint-email-security.md) | CheckPointEmailSecAntiPhishingExceptions_CL |
| [CheckPointEmailSecuritySpamExceptions](checkpointemailsecurityspamexceptions.md) | 📦 [Checkpoint Email Security](../solutions/checkpoint-email-security.md) | CheckPointEmailSecuritySpamExceptions_CL |
| [Cisco_Umbrella](cisco-umbrella.md) | 📦 [CiscoUmbrella](../solutions/ciscoumbrella.md) | CiscoUmbrellaAdminAudit_CL, CiscoUmbrellaCloudFirewall_CL, ... |
| [CiscoACIEvent](ciscoacievent.md) | 📦 [Cisco ACI](../solutions/cisco-aci.md) | Syslog |
| [CiscoDuo](ciscoduo.md) | 📦 [CiscoDuoSecurity](../solutions/ciscoduosecurity.md) | CiscoDuo_CL |
| [CiscoISEEvent](ciscoiseevent.md) | 📦 [Cisco ISE](../solutions/cisco-ise.md) | Syslog |
| [CiscoMeraki](ciscomeraki.md) | 📦 [CiscoMeraki](../solutions/ciscomeraki.md) | CiscoMerakiNativePoller_CL, Syslog, ... |
| [CiscoSDWANNetflow](ciscosdwannetflow.md) ⚠️ | 📦 [Cisco SD-WAN](../solutions/cisco-sd-wan.md) | CiscoSDWANNetflow_CL |
| [CiscoSecureEndpoint](ciscosecureendpoint.md) | 📦 [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md) | CiscoSecureEndpointAuditLogsV2_CL, CiscoSecureEndpointEventsV2_CL, ... |
| [CiscoSEGEvent](ciscosegevent.md) | 📦 [CiscoSEG](../solutions/ciscoseg.md) | CommonSecurityLog |
| [CiscoSyslogFW6LogSummary](ciscosyslogfw6logsummary.md) ⚠️ | 📦 [Cisco SD-WAN](../solutions/cisco-sd-wan.md) | Syslog |
| [CiscoSyslogUTD](ciscosyslogutd.md) ⚠️ | 📦 [Cisco SD-WAN](../solutions/cisco-sd-wan.md) | Syslog |
| [CiscoUCS](ciscoucs.md) | 📦 [Cisco UCS](../solutions/cisco-ucs.md) | Syslog |
| [CiscoWSAEvent](ciscowsaevent.md) | 📦 [CiscoWSA](../solutions/ciscowsa.md) | Syslog |
| [CitrixADCEvent](citrixadcevent.md) | 📦 [Citrix ADC](../solutions/citrix-adc.md) | Syslog |
| [CitrixADCEventOld](citrixadceventold.md) ⚠️ | 📦 [Citrix ADC](../solutions/citrix-adc.md) | CommonSecurityLog |
| [ClarotyEvent](clarotyevent.md) | 📦 [Claroty](../solutions/claroty.md) | CommonSecurityLog |
| [Cloudflare](cloudflare.md) | 📦 [Cloudflare](../solutions/cloudflare.md) | CloudflareV2_CL, Cloudflare_CL |
| [Cloudflare](cloudflare.md) | 📦 [Cloudflare CCF](../solutions/cloudflare-ccf.md) | CloudflareV2_CL, Cloudflare_CL |
| [ConfluenceAudit](confluenceaudit.md) | 📦 [AtlassianConfluenceAudit](../solutions/atlassianconfluenceaudit.md) | Confluence_Audit_CL |
| [ContrastADR](contrastadr.md) | 📦 [ContrastADR](../solutions/contrastadr.md) | ContrastADRAttackEvents_CL |
| [ContrastADR_Incident](contrastadr-incident.md) | 📦 [ContrastADR](../solutions/contrastadr.md) | ContrastADRIncidents_CL |
| [Corelight](corelight.md) | 📦 [Corelight](../solutions/corelight.md) | ? |
| [corelight_amqp](corelight-amqp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_amqp_CL |
| [corelight_analyzer](corelight-analyzer.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_analyzer_CL |
| [corelight_anomaly](corelight-anomaly.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_anomaly_CL |
| [corelight_asset_classification](corelight-asset-classification.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_asset_classification_CL |
| [corelight_bacnet](corelight-bacnet.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bacnet_CL |
| [corelight_bacnet_device_control](corelight-bacnet-device-control.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bacnet_device_control_CL |
| [corelight_bacnet_discovery](corelight-bacnet-discovery.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bacnet_discovery_CL |
| [corelight_bacnet_property](corelight-bacnet-property.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bacnet_property_CL |
| [corelight_broker](corelight-broker.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_broker_CL |
| [corelight_bsap_ip_header](corelight-bsap-ip-header.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bsap_ip_header_CL |
| [corelight_bsap_ip_rdb](corelight-bsap-ip-rdb.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bsap_ip_rdb_CL |
| [corelight_bsap_ip_unknown](corelight-bsap-ip-unknown.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bsap_ip_unknown_CL |
| [corelight_bsap_serial_header](corelight-bsap-serial-header.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bsap_serial_header_CL |
| [corelight_bsap_serial_rdb](corelight-bsap-serial-rdb.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bsap_serial_rdb_CL |
| [corelight_bsap_serial_rdb_ext](corelight-bsap-serial-rdb-ext.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bsap_serial_rdb_ext_CL |
| [corelight_bsap_serial_unknown](corelight-bsap-serial-unknown.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_bsap_serial_unknown_CL |
| [corelight_capture_loss](corelight-capture-loss.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_capture_loss_CL |
| [corelight_cip](corelight-cip.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_cip_CL |
| [corelight_cip_identity](corelight-cip-identity.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_cip_identity_CL |
| [corelight_cip_io](corelight-cip-io.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_cip_io_CL |
| [corelight_cluster](corelight-cluster.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_cluster_CL |
| [corelight_config](corelight-config.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_config_CL |
| [corelight_conn](corelight-conn.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_conn_CL, Corelight_v3_conn_long_CL, ... |
| [corelight_conn_agg](corelight-conn-agg.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_conn_agg_CL |
| [corelight_conn_long](corelight-conn-long.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_conn_long_CL |
| [corelight_conn_red](corelight-conn-red.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_conn_red_CL |
| [corelight_corelight_ad_admin_shares](corelight-corelight-ad-admin-shares.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_admin_shares_CL |
| [corelight_corelight_ad_ew_servers_services](corelight-corelight-ad-ew-servers-services.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_ew_servers_services_CL |
| [corelight_corelight_ad_exe_files](corelight-corelight-ad-exe-files.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_exe_files_CL |
| [corelight_corelight_ad_ftp_connections](corelight-corelight-ad-ftp-connections.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_ftp_connections_CL |
| [corelight_corelight_ad_http_user_agents](corelight-corelight-ad-http-user-agents.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_http_user_agents_CL |
| [corelight_corelight_ad_ns_servers_services](corelight-corelight-ad-ns-servers-services.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_ns_servers_services_CL |
| [corelight_corelight_ad_ntlm_auth](corelight-corelight-ad-ntlm-auth.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_ntlm_auth_CL |
| [corelight_corelight_ad_rdp](corelight-corelight-ad-rdp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_rdp_CL |
| [corelight_corelight_ad_ssh_clients](corelight-corelight-ad-ssh-clients.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_ssh_clients_CL |
| [corelight_corelight_ad_ssh_connections](corelight-corelight-ad-ssh-connections.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_ad_ssh_connections_CL |
| [corelight_corelight_burst](corelight-corelight-burst.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_burst_CL |
| [corelight_corelight_license_capacity](corelight-corelight-license-capacity.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_license_capacity_CL |
| [corelight_corelight_metrics_disk](corelight-corelight-metrics-disk.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_metrics_disk_CL |
| [corelight_corelight_metrics_iface](corelight-corelight-metrics-iface.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_metrics_iface_CL |
| [corelight_corelight_metrics_memory](corelight-corelight-metrics-memory.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_metrics_memory_CL |
| [corelight_corelight_metrics_system](corelight-corelight-metrics-system.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_metrics_system_CL |
| [corelight_corelight_metrics_zeek_doctor](corelight-corelight-metrics-zeek-doctor.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_metrics_zeek_doctor_CL |
| [corelight_corelight_overall_capture_loss](corelight-corelight-overall-capture-loss.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_overall_capture_loss_CL |
| [corelight_corelight_pipeline_test](corelight-corelight-pipeline-test.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_pipeline_test_CL |
| [corelight_corelight_profiling](corelight-corelight-profiling.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_corelight_profiling_CL |
| [corelight_datared](corelight-datared.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_datared_CL |
| [corelight_dce_rpc](corelight-dce-rpc.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dce_rpc_CL |
| [corelight_dga](corelight-dga.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dga_CL |
| [corelight_dhcp](corelight-dhcp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dhcp_CL |
| [corelight_dnp3](corelight-dnp3.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dnp3_CL |
| [corelight_dnp3_control](corelight-dnp3-control.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dnp3_control_CL |
| [corelight_dnp3_objects](corelight-dnp3-objects.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dnp3_objects_CL |
| [corelight_dns](corelight-dns.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dns_CL, Corelight_v3_dns_red_CL |
| [corelight_dns_agg](corelight-dns-agg.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dns_agg_CL |
| [corelight_dns_red](corelight-dns-red.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dns_red_CL |
| [corelight_dpd](corelight-dpd.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_dpd_CL |
| [corelight_ecat_aoe_info](corelight-ecat-aoe-info.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ecat_aoe_info_CL |
| [corelight_ecat_arp_info](corelight-ecat-arp-info.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ecat_arp_info_CL |
| [corelight_ecat_coe_info](corelight-ecat-coe-info.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ecat_coe_info_CL |
| [corelight_ecat_dev_info](corelight-ecat-dev-info.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ecat_dev_info_CL |
| [corelight_ecat_foe_info](corelight-ecat-foe-info.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ecat_foe_info_CL |
| [corelight_ecat_log_address](corelight-ecat-log-address.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ecat_log_address_CL |
| [corelight_ecat_registers](corelight-ecat-registers.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ecat_registers_CL |
| [corelight_ecat_soe_info](corelight-ecat-soe-info.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ecat_soe_info_CL |
| [corelight_encrypted_dns](corelight-encrypted-dns.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_encrypted_dns_CL |
| [corelight_enip](corelight-enip.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_enip_CL |
| [corelight_enip_debug](corelight-enip-debug.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_enip_debug_CL |
| [corelight_enip_list_identity](corelight-enip-list-identity.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_enip_list_identity_CL |
| [corelight_etc_viz](corelight-etc-viz.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_etc_viz_CL |
| [corelight_files](corelight-files.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_files_CL, Corelight_v3_files_red_CL |
| [corelight_files_agg](corelight-files-agg.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_files_agg_CL |
| [corelight_files_red](corelight-files-red.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_files_red_CL |
| [corelight_first_seen](corelight-first-seen.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_first_seen_CL |
| [corelight_ftp](corelight-ftp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ftp_CL |
| [corelight_gena](corelight-gena.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_gena_CL |
| [corelight_generic_dns_tunnels](corelight-generic-dns-tunnels.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_generic_dns_tunnels_CL |
| [corelight_generic_icmp_tunnels](corelight-generic-icmp-tunnels.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_generic_icmp_tunnels_CL |
| [corelight_genisys](corelight-genisys.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_genisys_CL |
| [corelight_http](corelight-http.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_http2_CL, Corelight_v3_http_CL, ... |
| [corelight_http2](corelight-http2.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_http2_CL |
| [corelight_http_agg](corelight-http-agg.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_http_agg_CL |
| [corelight_http_red](corelight-http-red.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_http_red_CL |
| [corelight_icmp_specific_tunnels](corelight-icmp-specific-tunnels.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_icmp_specific_tunnels_CL |
| [corelight_intel](corelight-intel.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_intel_CL |
| [corelight_ipsec](corelight-ipsec.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ipsec_CL |
| [corelight_irc](corelight-irc.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_irc_CL |
| [corelight_iso_cotp](corelight-iso-cotp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_iso_cotp_CL |
| [corelight_kerberos](corelight-kerberos.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_kerberos_CL |
| [corelight_known_certs](corelight-known-certs.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_known_certs_CL |
| [corelight_known_devices](corelight-known-devices.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_known_devices_CL |
| [corelight_known_domains](corelight-known-domains.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_known_domains_CL |
| [corelight_known_hosts](corelight-known-hosts.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_known_hosts_CL |
| [corelight_known_names](corelight-known-names.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_known_names_CL |
| [corelight_known_remotes](corelight-known-remotes.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_known_remotes_CL |
| [corelight_known_services](corelight-known-services.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_known_services_CL |
| [corelight_known_users](corelight-known-users.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_known_users_CL |
| [corelight_ldap](corelight-ldap.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ldap_CL |
| [corelight_ldap_search](corelight-ldap-search.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ldap_search_CL |
| [corelight_loaded_scripts](corelight-loaded-scripts.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_loaded_scripts_CL |
| [corelight_local_subnets](corelight-local-subnets.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_local_subnets_CL |
| [corelight_local_subnets_dj](corelight-local-subnets-dj.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_local_subnets_dj_CL |
| [corelight_local_subnets_graphs](corelight-local-subnets-graphs.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_local_subnets_graphs_CL |
| [corelight_local_subnets_neighbor](corelight-local-subnets-neighbor.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_local_subnets_neighbor_CL |
| [corelight_log4shell](corelight-log4shell.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_log4shell_CL |
| [corelight_logschema](corelight-logschema.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_logschema_CL |
| [corelight_ml_results](corelight-ml-results.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ml_results_CL |
| [corelight_modbus](corelight-modbus.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_modbus_CL |
| [corelight_modbus_detailed](corelight-modbus-detailed.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_modbus_detailed_CL |
| [corelight_modbus_mask_write_register](corelight-modbus-mask-write-register.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_modbus_mask_write_register_CL |
| [corelight_modbus_read_device_identification](corelight-modbus-read-device-identification.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_modbus_read_device_identificatio_CL |
| [corelight_modbus_read_write_multiple_registers](corelight-modbus-read-write-multiple-registers.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_modbus_read_write_multiple_regis_CL |
| [corelight_mqtt_connect](corelight-mqtt-connect.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_mqtt_connect_CL |
| [corelight_mqtt_publish](corelight-mqtt-publish.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_mqtt_publish_CL |
| [corelight_mqtt_subscribe](corelight-mqtt-subscribe.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_mqtt_subscribe_CL |
| [corelight_mysql](corelight-mysql.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_mysql_CL |
| [corelight_net_perf](corelight-net-perf.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_net_perf_CL |
| [corelight_netcontrol](corelight-netcontrol.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_netcontrol_CL |
| [corelight_netcontrol_drop](corelight-netcontrol-drop.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_netcontrol_drop_CL |
| [corelight_netcontrol_shunt](corelight-netcontrol-shunt.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_netcontrol_shunt_CL |
| [corelight_notice](corelight-notice.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_notice_CL |
| [corelight_notice_alarm](corelight-notice-alarm.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_notice_alarm_CL |
| [corelight_ntlm](corelight-ntlm.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ntlm_CL |
| [corelight_ntp](corelight-ntp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ntp_CL |
| [corelight_ocsp](corelight-ocsp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ocsp_CL |
| [corelight_opcua_binary](corelight-opcua-binary.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_CL |
| [corelight_opcua_binary_activate_session](corelight-opcua-binary-activate-session.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_activate_session_CL |
| [corelight_opcua_binary_activate_session_client_software_cert](corelight-opcua-binary-activate-session-client-software-cert.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_activate_session_cl_CL |
| [corelight_opcua_binary_activate_session_locale_id](corelight-opcua-binary-activate-session-locale-id.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_activate_session_lo_CL |
| [corelight_opcua_binary_aggregate_filter](corelight-opcua-binary-aggregate-filter.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_aggregate_filter_CL |
| [corelight_opcua_binary_browse](corelight-opcua-binary-browse.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_browse_CL |
| [corelight_opcua_binary_browse_description](corelight-opcua-binary-browse-description.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_browse_description_CL |
| [corelight_opcua_binary_browse_request_continuation_point](corelight-opcua-binary-browse-request-continuation-point.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_browse_request_cont_CL |
| [corelight_opcua_binary_browse_response_references](corelight-opcua-binary-browse-response-references.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_browse_response_ref_CL |
| [corelight_opcua_binary_browse_result](corelight-opcua-binary-browse-result.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_browse_result_CL |
| [corelight_opcua_binary_close_session](corelight-opcua-binary-close-session.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_close_session_CL |
| [corelight_opcua_binary_create_monitored_items](corelight-opcua-binary-create-monitored-items.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_cm_items_CL |
| [corelight_opcua_binary_create_monitored_items_create_item](corelight-opcua-binary-create-monitored-items-create-item.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_cm_create_item_CL |
| [corelight_opcua_binary_create_session](corelight-opcua-binary-create-session.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_create_session_CL |
| [corelight_opcua_binary_create_session_discovery](corelight-opcua-binary-create-session-discovery.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_create_session_disc_CL |
| [corelight_opcua_binary_create_session_endpoints](corelight-opcua-binary-create-session-endpoints.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_create_session_endp_CL |
| [corelight_opcua_binary_create_session_user_token](corelight-opcua-binary-create-session-user-token.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_create_session_user_CL |
| [corelight_opcua_binary_create_subscription](corelight-opcua-binary-create-subscription.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_create_subscription_CL |
| [corelight_opcua_binary_data_change_filter](corelight-opcua-binary-data-change-filter.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_data_change_filter_CL |
| [corelight_opcua_binary_diag_info_detail](corelight-opcua-binary-diag-info-detail.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_diag_info_detail_CL |
| [corelight_opcua_binary_event_filter](corelight-opcua-binary-event-filter.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_event_filter_CL |
| [corelight_opcua_binary_event_filter_attribute_operand](corelight-opcua-binary-event-filter-attribute-operand.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_event_filter_attrib_CL |
| [corelight_opcua_binary_event_filter_attribute_operand_browse_paths](corelight-opcua-binary-event-filter-attribute-operand-browse-paths.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_bef_attr_operand_bpaths_CL |
| [corelight_opcua_binary_event_filter_element_operand](corelight-opcua-binary-event-filter-element-operand.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_event_filter_elemen_CL |
| [corelight_opcua_binary_event_filter_literal_operand](corelight-opcua-binary-event-filter-literal-operand.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_event_filter_litera_CL |
| [corelight_opcua_binary_event_filter_select_clause](corelight-opcua-binary-event-filter-select-clause.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_event_filter_select_CL |
| [corelight_opcua_binary_event_filter_simple_attribute_operand](corelight-opcua-binary-event-filter-simple-attribute-operand.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_event_filter_simple_CL |
| [corelight_opcua_binary_event_filter_simple_attribute_operand_browse_paths](corelight-opcua-binary-event-filter-simple-attribute-operand-browse-paths.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_bef_smpl_attr_bpaths_CL |
| [corelight_opcua_binary_event_filter_where_clause](corelight-opcua-binary-event-filter-where-clause.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_bef_where_clause_CL |
| [corelight_opcua_binary_event_filter_where_clause_elements](corelight-opcua-binary-event-filter-where-clause-elements.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_bef_where_clause_elements_CL |
| [corelight_opcua_binary_get_endpoints](corelight-opcua-binary-get-endpoints.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_get_endpoints_CL |
| [corelight_opcua_binary_get_endpoints_description](corelight-opcua-binary-get-endpoints-description.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_get_endpoints_descr_CL |
| [corelight_opcua_binary_get_endpoints_discovery](corelight-opcua-binary-get-endpoints-discovery.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_get_endpoints_disco_CL |
| [corelight_opcua_binary_get_endpoints_locale_id](corelight-opcua-binary-get-endpoints-locale-id.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_get_endpoints_local_CL |
| [corelight_opcua_binary_get_endpoints_profile_uri](corelight-opcua-binary-get-endpoints-profile-uri.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_get_endpoints_profi_CL |
| [corelight_opcua_binary_get_endpoints_user_token](corelight-opcua-binary-get-endpoints-user-token.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_get_endpoints_user_CL |
| [corelight_opcua_binary_opensecure_channel](corelight-opcua-binary-opensecure-channel.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_opensecure_channel_CL |
| [corelight_opcua_binary_read](corelight-opcua-binary-read.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_read_CL |
| [corelight_opcua_binary_read_nodes_to_read](corelight-opcua-binary-read-nodes-to-read.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_read_nodes_to_read_CL |
| [corelight_opcua_binary_read_results](corelight-opcua-binary-read-results.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_read_results_CL |
| [corelight_opcua_binary_status_code_detail](corelight-opcua-binary-status-code-detail.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_status_code_detail_CL |
| [corelight_opcua_binary_variant_array_dims](corelight-opcua-binary-variant-array-dims.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_variant_array_dims_CL |
| [corelight_opcua_binary_variant_data](corelight-opcua-binary-variant-data.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_variant_data_CL |
| [corelight_opcua_binary_variant_data_value](corelight-opcua-binary-variant-data-value.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_variant_data_value_CL |
| [corelight_opcua_binary_variant_extension_object](corelight-opcua-binary-variant-extension-object.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_variant_extension_o_CL |
| [corelight_opcua_binary_variant_metadata](corelight-opcua-binary-variant-metadata.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_opcua_binary_variant_metadata_CL |
| [corelight_openflow](corelight-openflow.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_openflow_CL |
| [corelight_packet_filter](corelight-packet-filter.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_packet_filter_CL |
| [corelight_pe](corelight-pe.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_pe_CL |
| [corelight_print](corelight-print.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_print_CL |
| [corelight_profinet](corelight-profinet.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_profinet_CL |
| [corelight_profinet_dce_rpc](corelight-profinet-dce-rpc.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_profinet_dce_rpc_CL |
| [corelight_profinet_debug](corelight-profinet-debug.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_profinet_debug_CL |
| [corelight_quic](corelight-quic.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_quic_CL |
| [corelight_radius](corelight-radius.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_radius_CL |
| [corelight_rdp](corelight-rdp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_rdp_CL |
| [corelight_reporter](corelight-reporter.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_reporter_CL |
| [corelight_rfb](corelight-rfb.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_rfb_CL |
| [corelight_s7comm](corelight-s7comm.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_s7comm_CL |
| [corelight_s7comm_plus](corelight-s7comm-plus.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_s7comm_plus_CL |
| [corelight_s7comm_read_szl](corelight-s7comm-read-szl.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_s7comm_read_szl_CL |
| [corelight_s7comm_upload_download](corelight-s7comm-upload-download.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_s7comm_upload_download_CL |
| [corelight_signatures](corelight-signatures.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_signatures_CL |
| [corelight_sip](corelight-sip.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_sip_CL |
| [corelight_smartpcap](corelight-smartpcap.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_smartpcap_CL |
| [corelight_smartpcap_stats](corelight-smartpcap-stats.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_smartpcap_stats_CL |
| [corelight_smb_files](corelight-smb-files.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_smb_files_CL |
| [corelight_smb_mapping](corelight-smb-mapping.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_smb_mapping_CL |
| [corelight_smtp](corelight-smtp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_smtp_CL |
| [corelight_smtp_links](corelight-smtp-links.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_smtp_links_CL |
| [corelight_snmp](corelight-snmp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_snmp_CL |
| [corelight_socks](corelight-socks.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_socks_CL |
| [corelight_software](corelight-software.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_software_CL |
| [corelight_specific_dns_tunnels](corelight-specific-dns-tunnels.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_specific_dns_tunnels_CL |
| [corelight_ssdp](corelight-ssdp.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ssdp_CL |
| [corelight_ssh](corelight-ssh.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ssh_CL |
| [corelight_ssl](corelight-ssl.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ssl_CL, Corelight_v3_ssl_red_CL |
| [corelight_ssl_agg](corelight-ssl-agg.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ssl_agg_CL |
| [corelight_ssl_red](corelight-ssl-red.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_ssl_red_CL |
| [corelight_stats](corelight-stats.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_stats_CL |
| [corelight_stepping](corelight-stepping.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_stepping_CL |
| [corelight_stun](corelight-stun.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_stun_CL |
| [corelight_stun_nat](corelight-stun-nat.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_stun_nat_CL |
| [corelight_suri_aggregations](corelight-suri-aggregations.md) | 📦 [Corelight](../solutions/corelight.md) | ? |
| [corelight_suricata_corelight](corelight-suricata-corelight.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_suricata_corelight_CL |
| [corelight_suricata_eve](corelight-suricata-eve.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_suricata_eve_CL |
| [corelight_suricata_stats](corelight-suricata-stats.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_suricata_stats_CL |
| [corelight_suricata_zeek_stats](corelight-suricata-zeek-stats.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_suricata_zeek_stats_CL |
| [corelight_syslog](corelight-syslog.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_syslog_CL |
| [corelight_tds](corelight-tds.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_tds_CL |
| [corelight_tds_rpc](corelight-tds-rpc.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_tds_rpc_CL |
| [corelight_tds_sql_batch](corelight-tds-sql-batch.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_tds_sql_batch_CL |
| [corelight_telnet](corelight-telnet.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_telnet_CL |
| [corelight_traceroute](corelight-traceroute.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_traceroute_CL |
| [corelight_tunnel](corelight-tunnel.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_tunnel_CL |
| [corelight_unknown_smartpcap](corelight-unknown-smartpcap.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_unknown_smartpcap_CL |
| [corelight_util_stats](corelight-util-stats.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_util_stats_CL |
| [corelight_vpn](corelight-vpn.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_vpn_CL |
| [corelight_websocket](corelight-websocket.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_websocket_CL |
| [corelight_weird](corelight-weird.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_weird_CL |
| [corelight_weird_agg](corelight-weird-agg.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_weird_agg_CL |
| [corelight_weird_red](corelight-weird-red.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_weird_red_CL |
| [corelight_weird_stats](corelight-weird-stats.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_weird_stats_CL |
| [corelight_wireguard](corelight-wireguard.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_wireguard_CL |
| [corelight_x509](corelight-x509.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_x509_CL, Corelight_v3_x509_red_CL |
| [corelight_x509_red](corelight-x509-red.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_x509_red_CL |
| [corelight_yara_corelight](corelight-yara-corelight.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_yara_corelight_CL |
| [corelight_zeek_doctor](corelight-zeek-doctor.md) | 📦 [Corelight](../solutions/corelight.md) | Corelight_v3_zeek_doctor_CL |
| [CPEMAlerts](cpemalerts.md) | 📦 [Check Point Cyberint Alerts](../solutions/check-point-cyberint-alerts.md) | argsentdc_CL |
| [CriblAccess](criblaccess.md) | 📦 [Cribl](../solutions/cribl.md) | CriblAccess_CL |
| [CriblAudit](criblaudit.md) | 📦 [Cribl](../solutions/cribl.md) | CriblAudit_CL |
| [CriblInternal](criblinternal.md) | 📦 [Cribl](../solutions/cribl.md) | CriblInternal_CL |
| [CriblUIAccess](cribluiaccess.md) | 📦 [Cribl](../solutions/cribl.md) | CriblUIAccess_CL |
| [CrowdStrike](crowdstrike.md) | 📦 [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | CrowdStrikeAlerts, CrowdStrikeAlertsV2_CL, ... |
| [CrowdStrikeFalconEventStream](crowdstrikefalconeventstream.md) | 📦 [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | CommonSecurityLog |
| [CrowdStrikeReplicator](crowdstrikereplicator.md) | 📦 [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | CrowdStrikeReplicatorV2, CrowdstrikeReplicatorLogs_CL |
| [CrowdStrikeReplicator](crowdstrikereplicator.md) ⚠️ | 📦 [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | CrowdStrikeReplicatorV2, CrowdstrikeReplicatorLogs_CL |
| [CrowdStrikeReplicatorV2](crowdstrikereplicatorv2.md) | 📦 [CrowdStrike Falcon Endpoint Protection](../solutions/crowdstrike-falcon-endpoint-protection.md) | ASimAuditEventLogs, ASimAuthenticationEventLogs, ... |
| [CSEEvents](cseevents.md) | 📦 [SonicWall Cloud Secure Edge](../solutions/sonicwall-cloud-secure-edge.md) | CSEEvents_CL |
| [CyberArkEPM](cyberarkepm.md) | 📦 [CyberArkEPM](../solutions/cyberarkepm.md) | CyberArkEPM_Events_CL |
| [CybleThreatIntel](cyblethreatintel.md) | 📂 *Legacy* | ThreatIntelIndicators |
| [CyjaxCorrelate](cyjaxcorrelate.md) | 📦 [Cyjax](../solutions/cyjax.md) | ThreatIntelIndicators |
| [CyjaxThreatIndicator](cyjaxthreatindicator.md) | 📦 [Cyjax](../solutions/cyjax.md) | ThreatIntelIndicators |
| [CylancePROTECT](cylanceprotect.md) | 📦 [Blackberry CylancePROTECT](../solutions/blackberry-cylanceprotect.md) | Syslog, syslog |
| [CylancePROTECT-old](cylanceprotect-old.md) ⚠️ | 📦 [Blackberry CylancePROTECT](../solutions/blackberry-cylanceprotect.md) | Syslog |
| [CylusOneAlerts](cylusonealerts.md) | 📦 [Cylus](../solutions/cylus.md) | CommonSecurityLog |
| [CymruScoutAccountUsage](cymruscoutaccountusage.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Cymru_Scout_Account_Usage_Data_CL |
| [CymruScoutCommunicationsData](cymruscoutcommunicationsdata.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Communication_Data_CL |
| [CymruScoutCorrelate](cymruscoutcorrelate.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | ThreatIntelligenceIndicator |
| [CymruScoutDomain](cymruscoutdomain.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Cymru_Scout_Domain_Data_CL |
| [CymruScoutDomainData](cymruscoutdomaindata.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Domain_Data_CL |
| [CymruScoutFingerprintsData](cymruscoutfingerprintsdata.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Fingerprints_Data_CL |
| [CymruScoutIdentity](cymruscoutidentity.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Identity_Data_CL |
| [CymruScoutIP](cymruscoutip.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Cymru_Scout_IP_Data_Details_CL, Cymru_Scout_IP_Data_Foundation_CL, ... |
| [CymruScoutOpenPortsData](cymruscoutopenportsdata.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Open_Ports_Data_CL |
| [CymruScoutPdnsData](cymruscoutpdnsdata.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | PDNS_Data_CL |
| [CymruScoutProtoByIP](cymruscoutprotobyip.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Proto_By_IP_Data_CL |
| [CymruScoutSummary](cymruscoutsummary.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Summary_Details_CL |
| [CymruScoutSummaryTopCerts](cymruscoutsummarytopcerts.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Summary_Details_Top_Certs_Data_CL |
| [CymruScoutSummaryTopFingerprints](cymruscoutsummarytopfingerprints.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Summary_Details_Top_Fingerprints_Data_CL |
| [CymruScoutSummaryTopOpenPorts](cymruscoutsummarytopopenports.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Summary_Details_Top_Open_Ports_Data_CL |
| [CymruScoutSummaryTopPdns](cymruscoutsummarytoppdns.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Summary_Details_Top_Pdns_Data_CL |
| [CymruScoutTopAsnsByIP](cymruscouttopasnsbyip.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Top_Asns_By_IP_Data_CL |
| [CymruScoutTopCountryCodesByIP](cymruscouttopcountrycodesbyip.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Top_Country_Codes_By_IP_Data_CL |
| [CymruScoutTopServicesByIP](cymruscouttopservicesbyip.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Top_Services_By_IP_Data_CL |
| [CymruScoutTopTagsByIP](cymruscouttoptagsbyip.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Top_Tags_By_IP_Data_CL |
| [CymruScoutWhois](cymruscoutwhois.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | Whois_Data_CL |
| [CymruScoutX509Data](cymruscoutx509data.md) | 📦 [Team Cymru Scout](../solutions/team-cymru-scout.md) | X509_Data_CL |
| [CynerioEvent_Authentication](cynerioevent-authentication.md) ⚠️ | 📦 [Cynerio](../solutions/cynerio.md) | CynerioEvent_CL |
| [CynerioEvent_NetworkSession](cynerioevent-networksession.md) ⚠️ | 📦 [Cynerio](../solutions/cynerio.md) | CynerioEvent_CL |

## D

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [DataminrPulseAlerts](dataminrpulsealerts.md) | 📦 [Dataminr Pulse](../solutions/dataminr-pulse.md) | DataminrPulse_Alerts_CL, watchlist |
| [DataminrPulseCyberAlerts](dataminrpulsecyberalerts.md) | 📦 [Dataminr Pulse](../solutions/dataminr-pulse.md) | DataminrPulse_Alerts_CL, watchlist |
| [DataverseSharePointSites](dataversesharepointsites.md) | 📦 [Microsoft Business Applications](../solutions/microsoft-business-applications.md) | ? |
| [DefendAuditData](defendauditdata.md) ⚠️ | 📦 [Egress Defend](../solutions/egress-defend.md) | EgressDefend_CL |
| [DefendAuditData](defendauditdata.md) | 📦 [KnowBe4 Defend](../solutions/knowbe4-defend.md) | KnowBe4Defend_CL |
| [DefendAuditData_v4](defendauditdata-v4.md) | 📦 [Egress Defend](../solutions/egress-defend.md) | EgressDefend_CL, EgressDefend_v4_CL |
| [Devicefromip](devicefromip.md) | 📦 [MicrosoftDefenderForEndpoint](../solutions/microsoftdefenderforendpoint.md) | DeviceNetworkInfo |
| [DigitalGuardianDLPEvent](digitalguardiandlpevent.md) | 📦 [Digital Guardian Data Loss Prevention](../solutions/digital-guardian-data-loss-prevention.md) | Syslog |
| [DNSEssentialsCustomParser](dnsessentialscustomparser.md) | 📦 [DNS Essentials](../solutions/dns-essentials.md) | DNS_Summarized_Logs_ipV1_CL, DNS_Summarized_Logs_ip_CL, ... |
| [DomainToolsDNSActivity](domaintoolsdnsactivity.md) | 📦 [DomainTools](../solutions/domaintools.md) | DomainToolsDomainEnrichment_CL |
| [DomainToolsThreatIntelDomains](domaintoolsthreatinteldomains.md) | 📦 [DomainTools CCF](../solutions/domaintools-ccf.md) | DomainToolsThreatIntelDomains_CL |
| [DragosNotificationsToSentinel](dragosnotificationstosentinel.md) | 📦 [Dragos](../solutions/dragos.md) | SecurityAlert |
| [DragosPullNotificationsToSentinel](dragospullnotificationstosentinel.md) | 📦 [Dragos](../solutions/dragos.md) | DragosAlerts_CL, SecurityAlert |
| [DragosPushNotificationsToSentinel](dragospushnotificationstosentinel.md) | 📦 [Dragos](../solutions/dragos.md) | CommonSecurityLog |
| [DragosSeverityToSentinelSeverity](dragosseveritytosentinelseverity.md) | 📦 [Dragos](../solutions/dragos.md) | ? |
| [dsp_parser](dsp-parser.md) | 📦 [Semperis Directory Services Protector](../solutions/semperis-directory-services-protector.md) | SecurityEvent |
| [DSTIMCorrelatedLogs](dstimcorrelatedlogs.md) | 📂 *Legacy* | DSTIMAccess_CL, DSTIMClassification_CL, ... |
| [DuoSecurityAdministrator](duosecurityadministrator.md) | 📂 *Legacy* | DuoSecurityAdministrator_CL |
| [DuoSecurityAuthentication](duosecurityauthentication.md) | 📂 *Legacy* | DuoSecurityAuthentication_CL |
| [DuoSecurityOfflineEnrollment](duosecurityofflineenrollment.md) | 📂 *Legacy* | DuoSecurityOfflineEnrollment_CL |
| [DuoSecurityTelephony](duosecuritytelephony.md) | 📂 *Legacy* | DuoSecurityTelephony_CL |
| [DuoSecurityTrustMonitor](duosecuritytrustmonitor.md) | 📂 *Legacy* | DuoSecurityTrustMonitor_CL |
| [DynatraceAttacks](dynatraceattacks.md) | 📦 [Dynatrace](../solutions/dynatrace.md) | DynatraceAttacksV2_CL, DynatraceAttacksV3_CL, ... |
| [DynatraceAuditLogs](dynatraceauditlogs.md) | 📦 [Dynatrace](../solutions/dynatrace.md) | DynatraceAuditLogsV2_CL, DynatraceAuditLogsV3_CL, ... |
| [DynatraceProblems](dynatraceproblems.md) | 📦 [Dynatrace](../solutions/dynatrace.md) | DynatraceProblemsV2_CL, DynatraceProblemsV3_CL, ... |
| [DynatraceSecurityProblems](dynatracesecurityproblems.md) | 📦 [Dynatrace](../solutions/dynatrace.md) | DynatraceSecurityProblemsV2_CL, DynatraceSecurityProblemsV3_CL, ... |

## E

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [ElasticAgentEvent](elasticagentevent.md) | 📦 [ElasticAgent](../solutions/elasticagent.md) | ElasticAgentLogs_CL |
| [ESETPROTECT](esetprotect.md) | 📦 [ESETPROTECT](../solutions/esetprotect.md) | Syslog |
| [ESETProtectPlatform](esetprotectplatform.md) | 📦 [ESET Protect Platform](../solutions/eset-protect-platform.md) | IntegrationTableV2_CL, IntegrationTable_CL |
| [EventIncident](eventincident.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | eventsincidentdata_CL |
| [EventsApplication](eventsapplication.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | eventsapplicationdata_CL |
| [EventsAudit](eventsaudit.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | eventsauditdata_CL |
| [EventsConnection](eventsconnection.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | eventsconnectiondata_CL |
| [EventsNetwork](eventsnetwork.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | eventsnetworkdata_CL |
| [EventsPage](eventspage.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | eventspagedata_CL |
| [ExabeamEvent](exabeamevent.md) | 📦 [Exabeam Advanced Analytics](../solutions/exabeam-advanced-analytics.md) | Syslog |
| [ExchangeAdminAuditLogs](exchangeadminauditlogs.md) | 📦 [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) | Event |
| [ExchangeConfiguration](exchangeconfiguration.md) | 📦 [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) | ? |
| [ExchangeConfiguration](exchangeconfiguration.md) | 📦 [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) | ? |
| [ExchangeEnvironmentList](exchangeenvironmentlist.md) | 📦 [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) | ? |
| [ExchangeEnvironmentList](exchangeenvironmentlist.md) | 📦 [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) | ? |
| [ExtraHopDetections](extrahopdetections.md) | 📦 [ExtraHop](../solutions/extrahop.md) | ExtraHop_Detections_CL |

## F

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [FieldEffect](fieldeffect.md) | 📦 [FieldEffectMDR](../solutions/fieldeffectmdr.md) | FieldEffectAROAlerts_CL |
| [FilewallM365EmailAttachmentEvent](filewallm365emailattachmentevent.md) | 📦 [Filewall for Microsoft 365](../solutions/filewall-for-microsoft-365.md) | ? |
| [FilewallM365ExchangeEvent](filewallm365exchangeevent.md) | 📦 [Filewall for Microsoft 365](../solutions/filewall-for-microsoft-365.md) | FilewallExchange_CL |
| [FilewallM365FileEvent](filewallm365fileevent.md) | 📦 [Filewall for Microsoft 365](../solutions/filewall-for-microsoft-365.md) | FilewallFile_CL |
| [FireEyeNXEvent](fireeyenxevent.md) | 📦 [FireEye Network Security](../solutions/fireeye-network-security.md) | CommonSecurityLog |
| [ForescoutEvent](forescoutevent.md) | 📦 [Forescout (Legacy)](../solutions/forescout-legacy.md) | Syslog |
| [ForgeRockParser](forgerockparser.md) | 📦 [ForgeRock Common Audit for CEF](../solutions/forgerock-common-audit-for-cef.md) | CommonSecurityLog |
| [Fortinet_FortiNDR_Cloud](fortinet-fortindr-cloud.md) | 📦 [Fortinet FortiNDR Cloud](../solutions/fortinet-fortindr-cloud.md) | FortinetFortiNdrCloudRaw_CL |
| [Fortiweb](fortiweb.md) | 📦 [Fortinet FortiWeb Cloud WAF-as-a-Service connector for Microsoft Sentinel](../solutions/fortinet-fortiweb-cloud-waf-as-a-service-connector-for-microsoft-sentinel.md) | CommonSecurityLog |
| [FortyTwoCrunchAPIProtection](fortytwocrunchapiprotection.md) | 📦 [42Crunch API Protection](../solutions/42crunch-api-protection.md) | FortyTwoCrunchAPIProtectionV2_CL, apifirewall_log_1_CL |

## G

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [GambitPoliciesIssues](gambitpoliciesissues.md) | 📦 [GambitSecurity](../solutions/gambitsecurity.md) | GambitPoliciesIssues_CL |
| [GCP_IAM](gcp-iam.md) | 📦 [GoogleCloudPlatformIAM](../solutions/googlecloudplatformiam.md) | GCPIAM, GCP_IAM_CL |
| [GCP_MONITOR](gcp-monitor.md) | 📦 [Google Cloud Platform Cloud Monitoring](../solutions/google-cloud-platform-cloud-monitoring.md) | GCP_MONITORINGV2_CL, GCP_MONITORING_CL |
| [GCPCloudDNS](gcpclouddns.md) | 📦 [GoogleCloudPlatformDNS](../solutions/googlecloudplatformdns.md) | GCPDNS, GCP_DNS_CL |
| [get_spycloud_compass_data](get-spycloud-compass-data.md) | 📦 [SpyCloud Enterprise Protection CCF](../solutions/spycloud-enterprise-protection-ccf.md) | SpyCloudCompassV2_CL |
| [get_Spycloud_enriched_data](get-spycloud-enriched-data.md) | 📦 [SpyCloud Enterprise Protection CCF](../solutions/spycloud-enterprise-protection-ccf.md) | SpyCloudBreachCatalogV2_CL |
| [GetClassificationList](getclassificationlist.md) | 📂 *Legacy* | ? |
| [getForgeRockUsers](getforgerockusers.md) ⚠️ | 📦 [ForgeRock Common Audit for CEF](../solutions/forgerock-common-audit-for-cef.md) | CommonSecurityLog |
| [GitHubAudit](githubaudit.md) | 📂 *Legacy* | GitHub_CL |
| [GitHubAuditData](githubauditdata.md) | 📦 [GitHub](../solutions/github.md) | GitHubAuditLogPolling_CL, GitHubAuditLogsV2_CL, ... |
| [GitHubCodeScanningData](githubcodescanningdata.md) | 📦 [GitHub](../solutions/github.md) | ? |
| [GitHubDependabotData](githubdependabotdata.md) | 📦 [GitHub](../solutions/github.md) | ? |
| [GitHubRepo](githubrepo.md) | 📂 *Legacy* | GitHubRepoLogs_CL |
| [githubscanaudit](githubscanaudit.md) | 📦 [GitHub](../solutions/github.md) | GitHubAdvancedSecurityAlerts_CL, githubscanaudit_CL |
| [GitHubSecretScanningData](githubsecretscanningdata.md) | 📦 [GitHub](../solutions/github.md) | ? |
| [GitLabAccess](gitlabaccess.md) | 📦 [GitLab](../solutions/gitlab.md) | Syslog |
| [GitLabApp](gitlabapp.md) | 📦 [GitLab](../solutions/gitlab.md) | Syslog |
| [GitLabAudit](gitlabaudit.md) | 📦 [GitLab](../solutions/gitlab.md) | Syslog |
| [GoogleSecOpsDetectionAlerts](googlesecopsdetectionalerts.md) | 📦 [GoogleSecOps](../solutions/googlesecops.md) | DetectionAlerts_CL |
| [GTIRelevanceSystemAlerts](gtirelevancesystemalerts.md) | 📦 [Google Threat Intelligence](../solutions/google-threat-intelligence.md) | RelevanceSystemAlerts_CL |
| [GTIVulnerabilities](gtivulnerabilities.md) | 📦 [Google Threat Intelligence](../solutions/google-threat-intelligence.md) | GTI_Vulnerabilities_CL |
| [Guardian](guardian.md) | 📦 [AIShield AI Security Monitoring](../solutions/aishield-ai-security-monitoring.md) | Guardian_CL |
| [GWorkspaceActivityReports](gworkspaceactivityreports.md) | 📦 [GoogleWorkspaceReports](../solutions/googleworkspacereports.md) | GWorkspace_ReportsAPI_access_transparency_CL, GWorkspace_ReportsAPI_admin_CL, ... |

## H

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [HackerViewLog](hackerviewlog.md) | 📦 [CTM360](../solutions/ctm360.md) | HackerViewLog_AzureV2_CL, HackerViewLog_Azure_1_CL |
| [Halcyon_Alerts](halcyon-alerts.md) | 📦 [Halcyon](../solutions/halcyon.md) | HalcyonAlertUpdatesV2_CL |
| [Halcyon_OCSF_ApplicationLifecycle](halcyon-ocsf-applicationlifecycle.md) | 📦 [Halcyon](../solutions/halcyon.md) | HalcyonEventsV2_CL |
| [Halcyon_OCSF_Authentication](halcyon-ocsf-authentication.md) | 📦 [Halcyon](../solutions/halcyon.md) | HalcyonEventsV2_CL |
| [Halcyon_OCSF_DnsActivity](halcyon-ocsf-dnsactivity.md) | 📦 [Halcyon](../solutions/halcyon.md) | HalcyonEventsV2_CL |
| [Halcyon_OCSF_FileActivity](halcyon-ocsf-fileactivity.md) | 📦 [Halcyon](../solutions/halcyon.md) | HalcyonEventsV2_CL |
| [Halcyon_OCSF_KernelActivity](halcyon-ocsf-kernelactivity.md) | 📦 [Halcyon](../solutions/halcyon.md) | HalcyonEventsV2_CL |
| [Halcyon_OCSF_NetworkActivity](halcyon-ocsf-networkactivity.md) | 📦 [Halcyon](../solutions/halcyon.md) | HalcyonEventsV2_CL |
| [Halcyon_OCSF_ProcessActivity](halcyon-ocsf-processactivity.md) | 📦 [Halcyon](../solutions/halcyon.md) | HalcyonEventsV2_CL |
| [HoneyForgeEvent](honeyforgeevent.md) ⚠️ | 📦 [HoneyForge](../solutions/honeyforge.md) | CommonSecurityLog |
| [HYASProtectDNSActivity](hyasprotectdnsactivity.md) | 📦 [HYAS Protect](../solutions/hyas-protect.md) | HYASProtectDnsSecurityLogs_CL |

## I

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [ibossUrlEvent](ibossurlevent.md) | 📦 [iboss](../solutions/iboss.md) | CommonSecurityLog |
| [IllumioCoreEvent](illumiocoreevent.md) | 📦 [Illumio Core](../solutions/illumio-core.md) | CommonSecurityLog |
| [IllumioSyslogAuditEvents](illumiosyslogauditevents.md) | 📦 [IllumioSaaS](../solutions/illumiosaas.md) | Syslog |
| [IllumioSyslogNetworkTrafficEvents](illumiosyslognetworktrafficevents.md) | 📦 [IllumioSaaS](../solutions/illumiosaas.md) | IllumioFlowEventsV2_CL, Syslog |
| [ImpervaWAFCloud](impervawafcloud.md) | 📦 [ImpervaCloudWAF](../solutions/impervacloudwaf.md) | ImpervaWAFCloudV2_CL, ImpervaWAFCloud_CL, ... |
| [Infoblox](infoblox.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | ? |
| [Infoblox_allotherdhcpdTypes](infoblox-allotherdhcpdtypes.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_allotherdnsTypes](infoblox-allotherdnstypes.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_allotherlogTypes](infoblox-allotherlogtypes.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcp_consolidated](infoblox-dhcp-consolidated.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | ? |
| [Infoblox_dhcpack](infoblox-dhcpack.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpadded](infoblox-dhcpadded.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpbindupdate](infoblox-dhcpbindupdate.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpdiscover](infoblox-dhcpdiscover.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpexpire](infoblox-dhcpexpire.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpinform](infoblox-dhcpinform.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpoffer](infoblox-dhcpoffer.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpoption](infoblox-dhcpoption.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpother](infoblox-dhcpother.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcprelease](infoblox-dhcprelease.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpremoved](infoblox-dhcpremoved.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcprequest](infoblox-dhcprequest.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dhcpsession](infoblox-dhcpsession.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dns_consolidated](infoblox-dns-consolidated.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | ? |
| [Infoblox_dnsclient](infoblox-dnsclient.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dnsgss](infoblox-dnsgss.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [Infoblox_dnszone](infoblox-dnszone.md) | 📦 [Infoblox NIOS](../solutions/infoblox-nios.md) | Syslog |
| [InfobloxCDC](infobloxcdc.md) | 📦 [Infoblox Cloud Data Connector](../solutions/infoblox-cloud-data-connector.md) | CommonSecurityLog |
| [InfobloxCDC_SOCInsights](infobloxcdc-socinsights.md) | 📦 [Infoblox](../solutions/infoblox.md) | CommonSecurityLog |
| [InfobloxCDC_SOCInsights](infobloxcdc-socinsights.md) | 📦 [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md) | CommonSecurityLog |
| [InfobloxInsight](infobloxinsight.md) | 📦 [Infoblox](../solutions/infoblox.md) | InfobloxInsight_CL |
| [InfobloxInsight](infobloxinsight.md) | 📦 [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md) | InfobloxInsight_CL |
| [InfobloxInsightAssets](infobloxinsightassets.md) | 📦 [Infoblox](../solutions/infoblox.md) | InfobloxInsightAssets_CL |
| [InfobloxInsightAssets](infobloxinsightassets.md) | 📦 [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md) | InfobloxInsightAssets_CL |
| [InfobloxInsightComments](infobloxinsightcomments.md) | 📦 [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md) | InfobloxInsightComments_CL |
| [InfobloxInsightEvents](infobloxinsightevents.md) | 📦 [Infoblox](../solutions/infoblox.md) | InfobloxInsightEvents_CL |
| [InfobloxInsightEvents](infobloxinsightevents.md) | 📦 [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md) | InfobloxInsightEvents_CL |
| [InfobloxInsightIndicators](infobloxinsightindicators.md) | 📦 [Infoblox](../solutions/infoblox.md) | InfobloxInsightIndicators_CL |
| [InfobloxInsightIndicators](infobloxinsightindicators.md) | 📦 [Infoblox SOC Insights](../solutions/infoblox-soc-insights.md) | InfobloxInsightIndicators_CL |
| [InfobloxNIOS](infobloxnios.md) | 📂 *Legacy* | Syslog |
| [InsightVMAssets](insightvmassets.md) | 📦 [Rapid7InsightVM](../solutions/rapid7insightvm.md) | NexposeInsightVMCloud_assets_CL, Rapid7InsightVMCloudAssets |
| [InsightVMVulnerabilities](insightvmvulnerabilities.md) | 📦 [Rapid7InsightVM](../solutions/rapid7insightvm.md) | NexposeInsightVMCloud_vulnerabilities_CL, Rapid7InsightVMCloudVulnerabilities |
| [ISCBind](iscbind.md) | 📦 [ISC Bind](../solutions/isc-bind.md) | Syslog |
| [IvantiUEMEvent](ivantiuemevent.md) | 📦 [Ivanti Unified Endpoint Management](../solutions/ivanti-unified-endpoint-management.md) | Syslog |

## J

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [JamfProtectAlerts](jamfprotectalerts.md) | 📦 [Jamf Protect](../solutions/jamf-protect.md) | jamfprotectalerts_CL |
| [JamfProtectNetworkTraffic](jamfprotectnetworktraffic.md) | 📦 [Jamf Protect](../solutions/jamf-protect.md) | jamfprotect_CL |
| [JamfProtectTelemetry](jamfprotecttelemetry.md) | 📦 [Jamf Protect](../solutions/jamf-protect.md) | jamfprotecttelemetryv2_CL |
| [JamfProtectThreatEvents](jamfprotectthreatevents.md) | 📦 [Jamf Protect](../solutions/jamf-protect.md) | jamfprotect_CL |
| [JamfProtectUnifiedLogs](jamfprotectunifiedlogs.md) | 📦 [Jamf Protect](../solutions/jamf-protect.md) | jamfprotectunifiedlogs_CL |
| [JBossEvent](jbossevent.md) | 📦 [JBoss](../solutions/jboss.md) | JBossLogs_CL |
| [JiraAudit](jiraaudit.md) | 📦 [AtlassianJiraAudit](../solutions/atlassianjiraaudit.md) | Jira_Audit_CL, Jira_Audit_v2_CL |
| [JuniperIDP](juniperidp.md) | 📦 [JuniperIDP](../solutions/juniperidp.md) | JuniperIDP_CL |
| [JuniperSRX](junipersrx.md) | 📦 [Juniper SRX](../solutions/juniper-srx.md) | Syslog |

## L

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [LookoutCSActivities](lookoutcsactivities.md) | 📦 [Lookout Cloud Security Platform for Microsoft Sentinel](../solutions/lookout-cloud-security-platform-for-microsoft-sentinel.md) | LookoutCloudSecurity_CL |
| [LookoutCSAnomalies](lookoutcsanomalies.md) | 📦 [Lookout Cloud Security Platform for Microsoft Sentinel](../solutions/lookout-cloud-security-platform-for-microsoft-sentinel.md) | LookoutCloudSecurity_CL |
| [LookoutCSViolations](lookoutcsviolations.md) | 📦 [Lookout Cloud Security Platform for Microsoft Sentinel](../solutions/lookout-cloud-security-platform-for-microsoft-sentinel.md) | LookoutCloudSecurity_CL |
| [LookoutEvents](lookoutevents.md) | 📦 [Lookout](../solutions/lookout.md) | LookoutMtdV2_CL |

## M

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [MalantaClusterEdges](malantaclusteredges.md) | 📦 [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) | MalantaPlaybookAudit_CL |
| [MalantaClusterMembership](malantaclustermembership.md) | 📦 [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) | ThreatIntelObjects |
| [MalantaClusters](malantaclusters.md) | 📦 [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) | ? |
| [MalantaEnrichment](malantaenrichment.md) | 📦 [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) | MalantaPlaybookAudit_CL |
| [MalantaIndicators](malantaindicators.md) | 📦 [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) | ThreatIntelIndicators |
| [MalantaMatches](malantamatches.md) | 📦 [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) | DeviceNetworkEvents, EmailUrlInfo |
| [MalantaMTTP](malantamttp.md) | 📦 [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) | MalantaPlaybookAudit_CL |
| [MalantaResponseDecision](malantaresponsedecision.md) | 📦 [Malanta Pre-Attack Intelligence & Prevention](../solutions/malanta-pre-attack-intelligence-&-prevention.md) | MalantaPlaybookAudit_CL, SecurityAlert |
| [MapNetflowUsername](mapnetflowusername.md) ⚠️ | 📦 [Cisco SD-WAN](../solutions/cisco-sd-wan.md) | ? |
| [MarkLogicAudit](marklogicaudit.md) | 📦 [MarkLogicAudit](../solutions/marklogicaudit.md) | MarkLogicAudit_CL |
| [McAfeeCommonSecurityLog](mcafeecommonsecuritylog.md) | 📂 *Legacy* | CommonSecurityLog |
| [McAfeeEPOEvent](mcafeeepoevent.md) | 📦 [McAfee ePolicy Orchestrator](../solutions/mcafee-epolicy-orchestrator.md) | Syslog |
| [McAfeeNSPEvent](mcafeenspevent.md) | 📦 [McAfee Network Security Platform](../solutions/mcafee-network-security-platform.md) | Syslog |
| [MCASActivity](mcasactivity.md) | 📂 *Legacy* | MCASActivity_CL |
| [MerakiConfigurationChanges](merakiconfigurationchanges.md) | 📂 *Legacy* | MerakiConfigurationChanges_CL |
| [MerakiSecurityEvents](merakisecurityevents.md) | 📂 *Legacy* | MerakiSecurityEvents_CL |
| [MESCheckOnlineVIP](mescheckonlinevip.md) | 📦 [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) | ? |
| [MESCheckVIP](mescheckvip.md) | 📦 [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) | ? |
| [MESCompareDataMRA](mescomparedatamra.md) | 📦 [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) | ESIAPIExchangeOnPremisesConfig_CL, ESIAPIExchangeOnlineConfig_CL, ... |
| [MESCompareDataOnPMRA](mescomparedataonpmra.md) | 📦 [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) | ESIAPIExchangeOnPremisesConfig_CL, ESIAPIExchangeOnlineConfig_CL, ... |
| [MESOfficeActivityLogs](mesofficeactivitylogs.md) | 📦 [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) | OfficeActivity |
| [MimecastAudit](mimecastaudit.md) | 📦 [Mimecast](../solutions/mimecast.md) | Audit_CL |
| [MimecastAudit](mimecastaudit.md) | 📦 [MimecastEvents-CCF](../solutions/mimecastevents-ccf.md) | MimecastEvents_CL |
| [MimecastCG](mimecastcg.md) | 📦 [Mimecast](../solutions/mimecast.md) | Seg_Cg_CL |
| [MimecastCG](mimecastcg.md) | 📦 [MimecastEvents-CCF](../solutions/mimecastevents-ccf.md) | MimecastEvents_CL |
| [MimecastCloudIntegrated](mimecastcloudintegrated.md) | 📦 [Mimecast](../solutions/mimecast.md) | Cloud_Integrated_CL |
| [MimecastDLP](mimecastdlp.md) | 📦 [Mimecast](../solutions/mimecast.md) | Seg_Dlp_CL |
| [MimecastDLP](mimecastdlp.md) | 📦 [MimecastEvents-CCF](../solutions/mimecastevents-ccf.md) | MimecastEvents_CL |
| [MimecastEvents](mimecastevents.md) | 📦 [MimecastEvents-CCF](../solutions/mimecastevents-ccf.md) | MimecastEvents_CL |
| [MimecastHumanRiskAttacks](mimecasthumanriskattacks.md) | 📦 [Mimecast](../solutions/mimecast.md) | MimecastHumanRisk_Attacks_CL |
| [MimecastHumanRiskBehaviors](mimecasthumanriskbehaviors.md) | 📦 [Mimecast](../solutions/mimecast.md) | MimecastHumanRisk_Behaviors_CL |
| [MimecastHumanRiskIndividuals](mimecasthumanriskindividuals.md) | 📦 [Mimecast](../solutions/mimecast.md) | MimecastHumanRisk_Individuals_CL |
| [MimecastHumanRiskOrganization](mimecasthumanriskorganization.md) | 📦 [Mimecast](../solutions/mimecast.md) | MimecastHumanRisk_Organization_CL |
| [MimecastTTPAttachment](mimecastttpattachment.md) | 📦 [Mimecast](../solutions/mimecast.md) | Ttp_Attachment_CL |
| [MimecastTTPAttachment](mimecastttpattachment.md) | 📦 [MimecastEvents-CCF](../solutions/mimecastevents-ccf.md) | MimecastEvents_CL |
| [MimecastTTPImpersonation](mimecastttpimpersonation.md) | 📦 [Mimecast](../solutions/mimecast.md) | Ttp_Impersonation_CL |
| [MimecastTTPImpersonation](mimecastttpimpersonation.md) | 📦 [MimecastEvents-CCF](../solutions/mimecastevents-ccf.md) | MimecastEvents_CL |
| [MimecastTTPUrl](mimecastttpurl.md) | 📦 [Mimecast](../solutions/mimecast.md) | Ttp_Url_CL |
| [MimecastTTPUrl](mimecastttpurl.md) | 📦 [MimecastEvents-CCF](../solutions/mimecastevents-ccf.md) | MimecastEvents_CL |
| [MongoDBAudit](mongodbaudit.md) | 📦 [MongoDBAudit](../solutions/mongodbaudit.md) | MongoDBAudit_CL |
| [Morphisec](morphisec.md) | 📦 [Morphisec](../solutions/morphisec.md) | MorphisecAlerts_CL |
| [MSBizAppsNetworkAddresses](msbizappsnetworkaddresses.md) | 📦 [Microsoft Business Applications](../solutions/microsoft-business-applications.md) | ? |
| [MSBizAppsOrgSettings](msbizappsorgsettings.md) | 📦 [Microsoft Business Applications](../solutions/microsoft-business-applications.md) | ? |
| [MSBizAppsTerminatedEmployees](msbizappsterminatedemployees.md) | 📦 [Microsoft Business Applications](../solutions/microsoft-business-applications.md) | ? |
| [MSBizAppsVIPUsers](msbizappsvipusers.md) | 📦 [Microsoft Business Applications](../solutions/microsoft-business-applications.md) | ? |
| [MuleSoftCloudhub](mulesoftcloudhub.md) | 📦 [Mulesoft](../solutions/mulesoft.md) | Alerts_CL, MuleSoftCloudhubLogs_CL, ... |

## N

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [NetcraftAdvertResult_Latest](netcraftadvertresult-latest.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftAdvertResult_CL |
| [NetcraftAdvertResult_Unique](netcraftadvertresult-unique.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftAdvertResult_CL |
| [NetcraftAppResult_Latest](netcraftappresult-latest.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftAppResult_CL |
| [NetcraftAppResult_Unique](netcraftappresult-unique.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftAppResult_CL |
| [NetcraftDdwIntelligence_Latest](netcraftddwintelligence-latest.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftDdwIntelligence_CL |
| [NetcraftDdwIntelligence_Unique](netcraftddwintelligence-unique.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftDdwIntelligence_CL |
| [NetcraftDomainDetection_Latest](netcraftdomaindetection-latest.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftDomainDetection_CL |
| [NetcraftDomainDetection_Unique](netcraftdomaindetection-unique.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftDomainDetection_CL |
| [NetcraftSearchTask_Latest](netcraftsearchtask-latest.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftSearchTask_CL |
| [NetcraftSearchTask_Unique](netcraftsearchtask-unique.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftSearchTask_CL |
| [NetcraftSocialResult_Latest](netcraftsocialresult-latest.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftSocialResult_CL |
| [NetcraftSocialResult_Unique](netcraftsocialresult-unique.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftSocialResult_CL |
| [NetcraftTakedown_Latest](netcrafttakedown-latest.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftTakedown_CL |
| [NetcraftTakedown_Unique](netcrafttakedown-unique.md) | 📦 [NetcraftIntegrationGateway](../solutions/netcraftintegrationgateway.md) | NetcraftTakedown_CL |
| [Netskope](netskope.md) ⚠️ | 📦 [Netskope](../solutions/netskope.md) | Netskope_CL |
| [NetskopeAISecOpsEvents](netskopeaisecopsevents.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeAISecOps_CL |
| [NetskopeAlertEvents](netskopealertevents.md) | 📦 [NetskopeAlertEvents](../solutions/netskopealertevents.md) | NetskopeAlertEvents_CL |
| [NetskopeAlerts](netskopealerts.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeAlerts_CL |
| [NetskopeCCFWebTransactions](netskopeccfwebtransactions.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeWebTransactions_CL |
| [NetskopeCEAlerts](netskopecealerts.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | Netskope_Alerts_CL |
| [NetskopeCEEventsApplication](netskopeceeventsapplication.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | Netskope_Events_CL |
| [NetskopeCEWebTransactions](netskopecewebtransactions.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | Netskope_WebTX_CL |
| [NetskopeClientStatus](netskopeclientstatus.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeClientStatus_CL |
| [NetskopeEventsApplication](netskopeeventsapplication.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeEventsApplication_CL |
| [NetskopeEventsAudit](netskopeeventsaudit.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeEventsAudit_CL |
| [NetskopeEventsConnection](netskopeeventsconnection.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeEventsConnection_CL |
| [NetskopeEventsDLP](netskopeeventsdlp.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeEventsDLP_CL |
| [NetskopeEventsEndpoint](netskopeeventsendpoint.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeEventsEndpoint_CL |
| [NetskopeEventsInfrastructure](netskopeeventsinfrastructure.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeEventsInfrastructure_CL |
| [NetskopeEventsNetwork](netskopeeventsnetwork.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeEventsNetwork_CL |
| [NetskopeEventsPage](netskopeeventspage.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeEventsPage_CL |
| [NetskopeWebTransactions](netskopewebtransactions.md) | 📦 [Netskopev2](../solutions/netskopev2.md) | NetskopeWebtxData_CL |
| [NetskopeWebtx](netskopewebtx.md) | 📦 [NetskopeWebTx](../solutions/netskopewebtx.md) | NetskopeWebTransactions_CL |
| [NetworkSessionEssentialsCustomParser](networksessionessentialscustomparser.md) | 📦 [Network Session Essentials](../solutions/network-session-essentials.md) | NetworkCustomAnalyticsV1_CL, NetworkCustomAnalytics_CL, ... |
| [NetwrixAuditor](netwrixauditor.md) | 📦 [Netwrix Auditor](../solutions/netwrix-auditor.md) | CommonSecurityLog |
| [NGINXHTTPServer](nginxhttpserver.md) | 📦 [NGINX HTTP Server](../solutions/nginx-http-server.md) | NGINX_CL |
| [NordPassActivities](nordpassactivities.md) | 📦 [NordPass](../solutions/nordpass.md) | NordPassEventLogs_CL |
| [NozomiNetworksEvents](nozominetworksevents.md) | 📦 [NozomiNetworks](../solutions/nozominetworks.md) | CommonSecurityLog |

## O

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [OCILogs](ocilogs.md) | 📦 [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md) | OCI_LogsV2_CL, OCI_Logs_CL |
| [OktaSSO](oktasso.md) | 📦 [Okta Single Sign-On](../solutions/okta-single-sign-on.md) | OktaV2_CL, Okta_CL |
| [OnapsisLookup](onapsislookup.md) | 📦 [Onapsis Platform](../solutions/onapsis-platform.md) | ? |
| [OneIdentity_Safeguard](oneidentity-safeguard.md) ⚠️ | 📦 [OneIdentity](../solutions/oneidentity.md) | CommonSecurityLog |
| [OneLogin](onelogin.md) | 📦 [OneLoginIAM](../solutions/oneloginiam.md) | OneLoginEventsV2_CL, OneLoginUsersV2_CL, ... |
| [OneLoginEvents](oneloginevents.md) | 📂 *Legacy* | oneLogin_CL |
| [OpenVpnEvent](openvpnevent.md) | 📦 [OpenVPN](../solutions/openvpn.md) | Syslog |
| [OracleDatabaseAuditEvent](oracledatabaseauditevent.md) | 📦 [OracleDatabaseAudit](../solutions/oracledatabaseaudit.md) | Syslog |
| [OracleWebLogicServerEvent](oracleweblogicserverevent.md) | 📦 [OracleWebLogicServer](../solutions/oracleweblogicserver.md) | OracleWebLogicServer_CL |
| [OSSECEvent](ossecevent.md) | 📦 [OSSEC](../solutions/ossec.md) | CommonSecurityLog |

## P

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [PaloAltoCDLEvent](paloaltocdlevent.md) | 📦 [PaloAltoCDL](../solutions/paloaltocdl.md) | CommonSecurityLog |
| [PaloAltoCortexXDR_Incidents](paloaltocortexxdr-incidents.md) | 📦 [Palo Alto Cortex XDR](../solutions/palo-alto-cortex-xdr.md) | CortexXDR_Incidents_CL, PaloAltoCortexXDR_Incidents_CL |
| [PaloAltoPrismaCloud](paloaltoprismacloud.md) | 📦 [PaloAltoPrismaCloud](../solutions/paloaltoprismacloud.md) | PaloAltoPrismaCloudAlertV2_CL, PaloAltoPrismaCloudAlert_CL, ... |
| [pfsensefilterlog](pfsensefilterlog.md) | 📂 *Legacy* | CommonSecurityLog |
| [pfsensenginx](pfsensenginx.md) | 📂 *Legacy* | CommonSecurityLog |
| [PingFederateEvent](pingfederateevent.md) | 📦 [PingFederate](../solutions/pingfederate.md) | CommonSecurityLog |
| [PostgreSQLEvent](postgresqlevent.md) | 📦 [PostgreSQL](../solutions/postgresql.md) | PostgreSQL_CL |
| [PRODAFTUstaCompromisedCards](prodaftustacompromisedcards.md) | 📦 [PRODAFT USTA - Payment Card Fraud Intelligence](../solutions/prodaft-usta-payment-card-fraud-intelligence.md) | PRODAFTUstaCompromisedCards_CL |
| [PRODAFTUstaCompromisedCredentials](prodaftustacompromisedcredentials.md) | 📦 [PRODAFT USTA - Account Takeover Prevention](../solutions/prodaft-usta-account-takeover-prevention.md) | PRODAFTUstaCompromisedCredentials_CL |
| [ProofpointPOD](proofpointpod.md) | 📦 [Proofpoint On demand(POD) Email Security](../solutions/proofpoint-on-demand-pod-email-security.md) | ProofpointPODMailLog_CL, ProofpointPODMessage_CL, ... |
| [ProofpointTAPEvent](proofpointtapevent.md) | 📦 [ProofPointTap](../solutions/proofpointtap.md) | ProofPointTAPClicksBlockedV2_CL, ProofPointTAPClicksBlocked_CL, ... |
| [PulseConnectSecure](pulseconnectsecure.md) | 📦 [Pulse Connect Secure](../solutions/pulse-connect-secure.md) | Syslog |
| [PureStorageFlashArrayParserV1](purestorageflasharrayparserv1.md) | 📦 [Pure Storage](../solutions/pure-storage.md) | Syslog |
| [PureStorageFlashBladeParserV1](purestorageflashbladeparserv1.md) | 📦 [Pure Storage](../solutions/pure-storage.md) | Syslog |

## Q

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [QualysHostDetection](qualyshostdetection.md) | 📦 [QualysVM](../solutions/qualysvm.md) | QualysHostDetectionV2_CL, QualysHostDetectionV3_CL, ... |
| [QualysKB](qualyskb.md) | 📦 [Qualys VM Knowledgebase](../solutions/qualys-vm-knowledgebase.md) | QualysKB_CL, QualysKnowledgeBase |

## R

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [RadiflowEvent](radiflowevent.md) | 📦 [Radiflow](../solutions/radiflow.md) | CommonSecurityLog |
| [RSASecurIDAMEvent](rsasecuridamevent.md) | 📦 [RSA SecurID](../solutions/rsa-securid.md) | Syslog |

## S

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [SalesforceAuditLogs](salesforceauditlogs.md) | 📦 [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | SalesforceAuditTrail, SalesforceAuditTrailV2_CL, ... |
| [SalesforceServiceCloud](salesforceservicecloud.md) | 📦 [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) | SalesforceServiceCloudV2_CL, SalesforceServiceCloudV3_CL, ... |
| [SecurityScorecardFactor](securityscorecardfactor.md) | 📦 [SecurityScorecard Cybersecurity Ratings](../solutions/securityscorecard-cybersecurity-ratings.md) | SecurityScorecardFactorHistory_CL, SecurityScorecardFactor_CL |
| [SecurityScorecardIssue](securityscorecardissue.md) | 📦 [SecurityScorecard Cybersecurity Ratings](../solutions/securityscorecard-cybersecurity-ratings.md) | SecurityScorecardIssuesHistory_CL, SecurityScorecardIssues_CL |
| [SecurityScorecardRatings](securityscorecardratings.md) | 📦 [SecurityScorecard Cybersecurity Ratings](../solutions/securityscorecard-cybersecurity-ratings.md) | SecurityScorecardRatingsHistory_CL, SecurityScorecardRatings_CL |
| [SentinelOne](sentinelone.md) | 📦 [SentinelOne](../solutions/sentinelone.md) | SentinelOneActivities_CL, SentinelOneAgents_CL, ... |
| [SlackAudit](slackaudit.md) | 📦 [SlackAudit](../solutions/slackaudit.md) | SlackAuditNativePoller_CL, SlackAuditV2_CL, ... |
| [Snowflake](snowflake.md) | 📦 [Snowflake](../solutions/snowflake.md) | SnowflakeLoadV2_CL, SnowflakeLoadV3_CL, ... |
| [SophosEPEvent](sophosepevent.md) | 📦 [Sophos Endpoint Protection](../solutions/sophos-endpoint-protection.md) | ? |
| [SophosXGFirewall](sophosxgfirewall.md) | 📦 [Sophos XG Firewall](../solutions/sophos-xg-firewall.md) | Syslog |
| [SQLServer_Parser](sqlserver-parser.md) | 📂 *Legacy* | Event |
| [SquidProxy](squidproxy.md) | 📦 [SquidProxy](../solutions/squidproxy.md) | SquidProxy_CL |
| [StealthBits StealthDefend Parser](stealthbits-stealthdefend-parser.md) | 📂 *Legacy* | CommonSecurityLog |
| [StealthwatchEvent](stealthwatchevent.md) | 📦 [Cisco Secure Cloud Analytics](../solutions/cisco-secure-cloud-analytics.md) | Syslog |
| [SymantecDLP](symantecdlp.md) | 📦 [Broadcom SymantecDLP](../solutions/broadcom-symantecdlp.md) | CommonSecurityLog |
| [SymantecEndpointProtection](symantecendpointprotection.md) | 📦 [Symantec Endpoint Protection](../solutions/symantec-endpoint-protection.md) | Syslog |
| [SymantecProxySG](symantecproxysg.md) | 📂 *Legacy* | Syslog |
| [SymantecProxySG](symantecproxysg.md) | 📦 [SymantecProxySG](../solutions/symantecproxysg.md) | Syslog |
| [SymantecVIP](symantecvip.md) | 📦 [Symantec VIP](../solutions/symantec-vip.md) | Syslog |
| [SyslogEventTypeData](syslogeventtypedata.md) | 📂 *Legacy* | Syslog |
| [SyslogExecve](syslogexecve.md) | 📂 *Legacy* | Syslog |
| [SyslogSyscall](syslogsyscall.md) | 📂 *Legacy* | Syslog |
| [SyslogUserErr](syslogusererr.md) | 📂 *Legacy* | Syslog |
| [Sysmon-AllVersions_Parser](sysmon-allversions-parser.md) | 📂 *Legacy* | Event |
| [Sysmon-v10.42-Parser](sysmon-v10.42-parser.md) | 📂 *Legacy* | Event |
| [Sysmon-v11.0](sysmon-v11.0.md) | 📂 *Legacy* | Event |
| [Sysmon-v12.0](sysmon-v12.0.md) | 📂 *Legacy* | Event |
| [Sysmon-v9.10-Parser](sysmon-v9.10-parser.md) | 📂 *Legacy* | Event |

## T

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [TajAppsAndroidC2](tajappsandroidc2.md) | 📦 [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) | TajAppsAndroidC2_CL |
| [TajAppsAndroidC2Delivery](tajappsandroidc2delivery.md) | 📦 [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) | TajAppsAndroidC2_CL, ThreatIntelIndicators |
| [TajAppsAndroidC2Historical](tajappsandroidc2historical.md) | 📦 [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) | TajAppsAndroidC2Historical_CL |
| [TajAppsAndroidC2Indicators](tajappsandroidc2indicators.md) | 📦 [TAJ APPS Android C2 Feed](../solutions/taj-apps-android-c2-feed.md) | TajAppsAndroidC2_CL, ThreatIntelIndicators |
| [TenableIOAssets](tenableioassets.md) ⚠️ | 📦 [TenableIO](../solutions/tenableio.md) | Tenable_IO_Assets_CL |
| [TenableIOVulnerabilities](tenableiovulnerabilities.md) ⚠️ | 📦 [TenableIO](../solutions/tenableio.md) | Tenable_IO_Vuln_CL |
| [TenableVMAssets](tenablevmassets.md) | 📦 [Tenable App](../solutions/tenable-app.md) | Tenable_VM_Asset_CL |
| [TenableVMVulnerabilities](tenablevmvulnerabilities.md) | 📦 [Tenable App](../solutions/tenable-app.md) | Tenable_VM_Vuln_CL |
| [TheHive](thehive.md) ⚠️ | 📦 [TheHive](../solutions/thehive.md) | TheHive_CL |
| [ThreatIntelIndicatorsv2](threatintelindicatorsv2.md) | 📦 [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md) | ThreatIntelIndicators |
| [TMApexOneEvent](tmapexoneevent.md) | 📦 [Trend Micro Apex One](../solutions/trend-micro-apex-one.md) | CommonSecurityLog |
| [TomcatEvent](tomcatevent.md) | 📦 [Tomcat](../solutions/tomcat.md) | Tomcat_CL |
| [TrellixEvents](trellixevents.md) | 📦 [Trellix](../solutions/trellix.md) | TrellixEvents_CL |
| [TrendAIOAT_Complete](trendaioat-complete.md) | 📦 [TrendAI Vision One(CCF)](../solutions/trendai-vision-one-ccf.md) | TrendAI_XDR_OAT_V2_CL, TrendMicro_XDR_OAT_CL |
| [TrendAIWorkbench_Complete](trendaiworkbench-complete.md) | 📦 [TrendAI Vision One(CCF)](../solutions/trendai-vision-one-ccf.md) | TrendAI_XDR_WORKBENCH_V2_CL, TrendMicro_XDR_WORKBENCH_CL |
| [TrendMicroCAS](trendmicrocas.md) | 📦 [Trend Micro Cloud App Security](../solutions/trend-micro-cloud-app-security.md) | ? |
| [TrendMicroDeepSecurity](trendmicrodeepsecurity.md) | 📦 [Trend Micro Deep Security](../solutions/trend-micro-deep-security.md) | CommonSecurityLog |
| [TrendMicroTippingPoint](trendmicrotippingpoint.md) | 📦 [Trend Micro TippingPoint](../solutions/trend-micro-tippingpoint.md) | CommonSecurityLog |

## U

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [UbiquitiAuditEvent](ubiquitiauditevent.md) | 📦 [Ubiquiti UniFi](../solutions/ubiquiti-unifi.md) | Ubiquiti_CL |
| [Unified_ApigeeX](unified-apigeex.md) | 📦 [Google Apigee](../solutions/google-apigee.md) | ApigeeXV2_CL, ApigeeX_CL |

## V

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [vCenter](vcenter.md) | 📦 [VMware vCenter](../solutions/vmware-vcenter.md) | vcenter_CL |
| [vectra_beacon](vectra-beacon.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_beacon_CL |
| [vectra_dcerpc](vectra-dcerpc.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_dcerpc_CL |
| [vectra_dhcp](vectra-dhcp.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_dhcp_CL |
| [vectra_dns](vectra-dns.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_dns_CL |
| [vectra_http](vectra-http.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_http_CL |
| [vectra_isession](vectra-isession.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_isession_CL |
| [vectra_kerberos](vectra-kerberos.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_kerberos_CL |
| [vectra_ldap](vectra-ldap.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_ldap_CL |
| [vectra_match](vectra-match.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_match_CL |
| [vectra_ntlm](vectra-ntlm.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_ntlm_CL |
| [vectra_radius](vectra-radius.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_radius_CL |
| [vectra_rdp](vectra-rdp.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_rdp_CL |
| [vectra_smbfiles](vectra-smbfiles.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_smbfiles_CL |
| [vectra_smbmapping](vectra-smbmapping.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_smbmapping_CL |
| [vectra_smtp](vectra-smtp.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_smtp_CL |
| [vectra_ssh](vectra-ssh.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_ssh_CL |
| [vectra_ssl](vectra-ssl.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_ssl_CL |
| [vectra_stream](vectra-stream.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | ? |
| [vectra_x509](vectra-x509.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | vectra_x509_CL |
| [VectraAudits](vectraaudits.md) ⚠️ | 📦 [Vectra XDR](../solutions/vectra-xdr.md) | Audits_Data_CL |
| [VectraDetections](vectradetections.md) ⚠️ | 📦 [Vectra XDR](../solutions/vectra-xdr.md) | Detections_Data_CL |
| [VectraDetectionsCombined](vectradetectionscombined.md) | 📦 [Vectra XDR](../solutions/vectra-xdr.md) | Detections_Data_CCF_CL, Detections_Data_CL |
| [VectraEntities](vectraentities.md) | 📦 [Vectra XDR](../solutions/vectra-xdr.md) | Entities_Data_CCF_CL, Entities_Data_CL |
| [VectraEntityScoring](vectraentityscoring.md) ⚠️ | 📦 [Vectra XDR](../solutions/vectra-xdr.md) | Entity_Scoring_Data_CL |
| [VectraHealth](vectrahealth.md) ⚠️ | 📦 [Vectra XDR](../solutions/vectra-xdr.md) | Health_Data_CL |
| [VectraLockdown](vectralockdown.md) | 📦 [Vectra XDR](../solutions/vectra-xdr.md) | Lockdown_Data_CCF_CL, Lockdown_Data_CL |
| [VectraRUXDetections](vectraruxdetections.md) ⚠️ | 📦 [Vectra XDR](../solutions/vectra-xdr.md) | Detections_Data_CL |
| [VectraStream_function](vectrastream-function.md) | 📦 [Vectra AI Stream](../solutions/vectra-ai-stream.md) | VectraStream_CL |
| [Veeam_GetFinishedConfigurationBackupSessions](veeam-getfinishedconfigurationbackupsessions.md) | 📦 [Veeam](../solutions/veeam.md) | Syslog |
| [Veeam_GetJobFinished](veeam-getjobfinished.md) | 📦 [Veeam](../solutions/veeam.md) | Syslog |
| [Veeam_GetSecurityEvents](veeam-getsecurityevents.md) | 📦 [Veeam](../solutions/veeam.md) | Syslog |
| [Veeam_GetVeeamONEAlarms](veeam-getveeamonealarms.md) | 📦 [Veeam](../solutions/veeam.md) | Syslog |
| [VersasecCmsError](versaseccmserror.md) | 📦 [VersasecCMS](../solutions/versaseccms.md) | VersasecCmsErrorLogs_CL |
| [VersasecCmsSyslog](versaseccmssyslog.md) | 📦 [VersasecCMS](../solutions/versaseccms.md) | VersasecCmsSysLogs_CL |
| [vimAuditEventDelineaPlatform](vimauditeventdelineaplatform.md) | 📦 [Delinea Platform](../solutions/delinea-platform.md) | DelineaAuditEvents_CL |
| [vimNetworkSessionTailscale](vimnetworksessiontailscale.md) | 📦 [Tailscale (CCF)](../solutions/tailscale-ccf.md) | Tailscale_Network_CL |
| [VMwareESXi](vmwareesxi.md) | 📦 [VMWareESXi](../solutions/vmwareesxi.md) | Syslog |
| [VotiroEvents](votiroevents.md) | 📦 [Votiro](../solutions/votiro.md) | CommonSecurityLog |

## W

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [WatchGuardFirebox](watchguardfirebox.md) ⚠️ | 📦 [Watchguard Firebox](../solutions/watchguard-firebox.md) | Syslog |
| [WebSessionEssentialsCustomParser](websessionessentialscustomparser.md) | 📦 [Web Session Essentials](../solutions/web-session-essentials.md) | WebSession_Summarized_DstIPV1_CL, WebSession_Summarized_DstIP_CL, ... |
| [Workplace_Facebook](workplace-facebook.md) ⚠️ | 📦 [Workplace from Facebook](../solutions/workplace-from-facebook.md) | Workplace_Facebook_CL |

## X

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [XposedOrNotBreachExposures](xposedornotbreachexposures.md) | 📦 [XposedOrNot](../solutions/xposedornot.md) | XposedOrNotBreachCatalog_CL |

## Z

| Parser | Source | Tables |
|:-------|:-------|:-------|
| [ZNSegmentAudit](znsegmentaudit.md) | 📦 [ZeroNetworks](../solutions/zeronetworks.md) | ZNAudit_CL, ZNSegmentAuditNativePoller_CL |
| [Zoom](zoom.md) | 📂 *Legacy* | Zoom_CL |
| [Zoom](zoom.md) | 📦 [ZoomReports](../solutions/zoomreports.md) | ZoomV2_CL, Zoom_CL |
| [ZPAEvent](zpaevent.md) | 📦 [Zscaler Private Access (ZPA)](../solutions/zscaler-private-access-zpa.md) | ZPA_CL |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · **Parsers** · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/index.html#asim) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

