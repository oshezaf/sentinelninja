# Log Ingestion API

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Methods Index](../methods-index.md)

---

The Log Ingestion API is the modern, recommended method for sending custom data to Azure Monitor Logs (and Microsoft Sentinel). It uses Data Collection Rules (DCRs) and Data Collection Endpoints (DCEs) to define the data pipeline, providing schema validation, transformation, and routing capabilities.

## Documentation

- [📖 Logs Ingestion API overview](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)
- [📖 Logs Ingestion API tutorial](https://learn.microsoft.com/azure/azure-monitor/logs/tutorial-logs-ingestion-api)
- [📖 Data Collection Rules overview](https://learn.microsoft.com/azure/azure-monitor/essentials/data-collection-rule-overview)
- [📖 Data Collection Endpoints overview](https://learn.microsoft.com/azure/azure-monitor/essentials/data-collection-endpoint-overview)

## Statistics

| Metric | Count |
|:-------|------:|
| Total Connectors | **124** |
| Active | 111 |
| Deprecated 🚫 | 1 |
| Unpublished ⚠️ | 12 |

### By Collection Method

| Collection Method | Count |
|:-----------------|------:|
| [CCF Push](../methods/ccf-push.md) | 63 |
| [Azure Function](../methods/azure-function.md) | 49 |
| [CCF](../methods/ccf.md) | 11 |
| [REST Pull API](../methods/rest-pull-api.md) | 1 |
| **Total** | **124** |

## Connectors Using This API

### Active Connectors

| Connector | Collection Method | Publisher | Tables | Solution |
|:----------|:------------------|:----------|:------:|:---------|
| [1Password](../connectors/1password.md) | [Azure Function](../methods/azure-function.md) | 1Password | 1 | [1Password](../solutions/1password.md) |
| [1Password (Serverless)](../connectors/1passwordccpdefinition.md) | [CCF](../methods/ccf.md) | 1Password | 1 | [1Password](../solutions/1password.md) |
| [42Crunch API Protection (Push Connector via Codeless Connector Framework)](../connectors/fortytwocrunchapiprotection.md) | [CCF Push](../methods/ccf-push.md) | Microsoft Corporation | 1 | [42Crunch API Protection](../solutions/42crunch-api-protection.md) |
| [Abnormal Security (Push)](../connectors/abnormalsecuritypush.md) 🔶 | [CCF Push](../methods/ccf-push.md) | Abnormal Security | 9 | [AbnormalSecurity](../solutions/abnormalsecurity.md) |
| [Airlock Digital (Push)](../connectors/airlockdigitalpush.md) | [CCF Push](../methods/ccf-push.md) | Airlock Digital | 3 | [AirlockDigital](../solutions/airlockdigital.md) |
| [Atlassian Jira Audit (via Codeless Connector Framework)](../connectors/jiraauditccpdefinition.md) | [CCF](../methods/ccf.md) | Microsoft | 1 | [AtlassianJiraAudit](../solutions/atlassianjiraaudit.md) |
| [Bitsight data connector](../connectors/bitsight.md) | [Azure Function](../methods/azure-function.md) | BitSight Technologies, Inc. | 11 | [BitSight](../solutions/bitsight.md) |
| [Cato Networks Events (Push)](../connectors/catonetworkseventspush.md) | [CCF Push](../methods/ccf-push.md) | Cato Networks | 1 | [CatoNetworks](../solutions/catonetworks.md) |
| [Censys Supplier Risk (using Azure Functions)](../connectors/censyssrriskeventsfunction.md) ⚠️ | [Azure Function](../methods/azure-function.md) | Censys | 1 | [Censys Supplier Risk](../solutions/censys-supplier-risk.md) |
| [Check Point AI Agent Security](../connectors/checkpointaiagentsecurity.md) ⚠️ | [CCF Push](../methods/ccf-push.md) | Check Point | 1 | [Check Point AI Agent Security](../solutions/check-point-ai-agent-security.md) |
| [Citrix Analytics (via Codeless Connector Framework)](../connectors/citrixanalyticsdefinition.md) | [CCF Push](../methods/ccf-push.md) | Citrix | 6 | [Citrix Analytics CCF](../solutions/citrix-analytics-ccf.md) |
| [Commvault Security IQ (via Codeless Connector Framework)](../connectors/commvaultsecurityiqconnector.md) | [CCF](../methods/ccf.md) | Commvault | 1 | [Commvault Security IQ](../solutions/commvault-security-iq.md) |
| [CommvaultSecurityIQ](../connectors/commvaultsecurityiq-cl.md) | [Azure Function](../methods/azure-function.md) | Commvault | 1 | [Commvault Security IQ](../solutions/commvault-security-iq.md) |
| [Contrast ADR Push Connector](../connectors/contrastadrccf.md) | [CCF Push](../methods/ccf-push.md) | Contrast Security | 2 | [ContrastADR](../solutions/contrastadr.md) |
| [CyberArkAudit](../connectors/cyberarkaudit.md) ⚠️ 🔍 | [Azure Function](../methods/azure-function.md) | CyberArk | 1 | [CyberArkAudit](../solutions/cyberarkaudit.md) |
| [CylusOne (via Codeless Connector Framework)](../connectors/cylusonepush.md) ⚠️ | [CCF Push](../methods/ccf-push.md) | Cylus | 1 | [Cylus](../solutions/cylus.md) |
| [Darktrace ActiveAI Security Platform Connector](../connectors/darktraceactiveaisecurityplatform.md) | [CCF Push](../methods/ccf-push.md) | Darktrace | 6 | [Darktrace](../solutions/darktrace.md) |
| [DataBahn](../connectors/databahnpush.md) | [CCF Push](../methods/ccf-push.md) | DataBahn | 3 | [Databahn](../solutions/databahn.md) |
| [Digital Shadows Searchlight](../connectors/digitalshadowssearchlightazurefunctions.md) | [Azure Function](../methods/azure-function.md) | Digital Shadows | 1 | [Digital Shadows](../solutions/digital-shadows.md) |
| [ESET Connect Data Connector (via Codeless Connector Framework)](../connectors/esetconnectconnector.md) | [CCF](../methods/ccf.md) | ESET | 3 | [ESET Protect Platform](../solutions/eset-protect-platform.md) |
| [ESET Protect Platform](../connectors/esetprotectplatform.md) | [Azure Function](../methods/azure-function.md) | ESET | 2 | [ESET Protect Platform](../solutions/eset-protect-platform.md) |
| [Exchange Security Insights On-Premises Collector (Azure Monitor)](../connectors/esi-modernexchangeonpremisescollector.md) 🔶 | [CCF Push](../methods/ccf-push.md) | Microsoft | 1 | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [Exchange Security Insights Online Collector (Azure Monitor)](../connectors/esi-modernexchangeonlinecollector.md) 🔶 | [CCF Push](../methods/ccf-push.md) | Microsoft | 1 | [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) |
| [ExtraHop Detections Data Connector](../connectors/extrahop.md) | [Azure Function](../methods/azure-function.md) | ExtraHop | 1 | [ExtraHop](../solutions/extrahop.md) |
| [Flare Push Connector](../connectors/fireworkpush.md) | [CCF Push](../methods/ccf-push.md) | Flare Systems | 1 | [Flare](../solutions/flare.md) |
| [Fortinet FortiNDR Cloud](../connectors/fortinetfortindrclouddataconnector.md) | [Azure Function](../methods/azure-function.md) | Fortinet | 1 | [Fortinet FortiNDR Cloud](../solutions/fortinet-fortindr-cloud.md) |
| [Gambit Security Policy Issues (Push)](../connectors/gambitsecuritypush.md) | [CCF Push](../methods/ccf-push.md) | Gambit Security | 1 | [GambitSecurity](../solutions/gambitsecurity.md) |
| [Gigamon AMX Connector](../connectors/gigamondefinition.md) | [CCF Push](../methods/ccf-push.md) | GigamonDefinition | 1 | [Gigamon Connector](../solutions/gigamon-connector.md) |
| [Google SecOps Detection Alerts](../connectors/gsdetectionalerts.md) | [Azure Function](../methods/azure-function.md) | Google | 1 | [GoogleSecOps](../solutions/googlesecops.md) |
| [Google Threat Intelligence Relevance System Alerts](../connectors/googlethreatintelligencerelevancesystemalertsapi.md) | [Azure Function](../methods/azure-function.md) | Google | 1 | [Google Threat Intelligence](../solutions/google-threat-intelligence.md) |
| [Halcyon Connector](../connectors/halcyonpush.md) | [CCF Push](../methods/ccf-push.md) | Halcyon | 1 | [Halcyon](../solutions/halcyon.md) |
| [Halcyon Connector (v2)](../connectors/halcyonpushv2.md) | [CCF Push](../methods/ccf-push.md) | Halcyon | 2 | [Halcyon](../solutions/halcyon.md) |
| [Idira Audit](../connectors/cyberarkauditccpdefinition.md) | [CCF](../methods/ccf.md) | Microsoft | 1 | [CyberArkAudit](../solutions/cyberarkaudit.md) |
| [Idira EPM](../connectors/cyberarkepm.md) | [Azure Function](../methods/azure-function.md) | Idira | 1 | [CyberArkEPM](../solutions/cyberarkepm.md) |
| [Idira EPM](../connectors/cyberarkepmccpdefinition.md) | [CCF](../methods/ccf.md) | Idira | 1 | [CyberArkEPM](../solutions/cyberarkepm.md) |
| [Illumio SaaS](../connectors/illumiosaasdataconnector.md) | [Azure Function](../methods/azure-function.md) | Illumio | 2 | [IllumioSaaS](../solutions/illumiosaas.md) |
| [Illumio Saas](../connectors/illumiosaasccfdefinition.md) ⚠️ 🔍 | [CCF](../methods/ccf.md) | Microsoft | 1 | [IllumioSaaS](../solutions/illumiosaas.md) |
| [IPinfo Abuse Data Connector](../connectors/ipinfoabusedataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo ASN Data Connector](../connectors/ipinfoasndataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Carrier Data Connector](../connectors/ipinfocarrierdataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Company Data Connector](../connectors/ipinfocompanydataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Core Data Connector](../connectors/ipinfocoredataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Country ASN Data Connector](../connectors/ipinfocountrydataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Domain Data Connector](../connectors/ipinfodomaindataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Iplocation Data Connector](../connectors/ipinfoiplocationdataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Iplocation Extended Data Connector](../connectors/ipinfoiplocationextendeddataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Plus Data Connector](../connectors/ipinfoplusdataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Privacy Data Connector](../connectors/ipinfoprivacydataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo Privacy Extended Data Connector](../connectors/ipinfoprivacyextendeddataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo ResProxy Data Connector](../connectors/ipinforesproxydataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo RIRWHOIS Data Connector](../connectors/ipinforirwhoisdataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo RWHOIS Data Connector](../connectors/ipinforwhoisdataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo WHOIS ASN Data Connector](../connectors/ipinfowhoisasndataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo WHOIS MNT Data Connector](../connectors/ipinfowhoismntdataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo WHOIS NET Data Connector](../connectors/ipinfowhoisnetdataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo WHOIS ORG Data Connector](../connectors/ipinfowhoisorgdataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [IPinfo WHOIS POC Data Connector](../connectors/ipinfowhoispocdataconnector.md) | [Azure Function](../methods/azure-function.md) | IPinfo | 1 | [IPinfo](../solutions/ipinfo.md) |
| [Jamf Protect Push Connector](../connectors/jamfprotectpush.md) | [CCF Push](../methods/ccf-push.md) | Jamf | 3 | [Jamf Protect](../solutions/jamf-protect.md) |
| [Keeper Security Push Connector](../connectors/keepersecuritypush2.md) | [CCF Push](../methods/ccf-push.md) | Keeper Security | 1 | [Keeper Security](../solutions/keeper-security.md) |
| [Lumu Defender](../connectors/lumudefender.md) ⚠️ | [CCF Push](../methods/ccf-push.md) | Lumu Technologies | 1 | [Lumu Defender](../solutions/lumu-defender.md) |
| [MailGuard 365 Connector (Push)](../connectors/mailguard365.md) | [CCF Push](../methods/ccf-push.md) | MailGuard365 | 1 | [MailGuard 365](../solutions/mailguard-365.md) |
| [Microsoft Defender XDR (XdrLogRaider)](../connectors/[parameters-'connectordefinitionname'-].md) ⚠️ 🔍 | [CCF](../methods/ccf.md) | Alex Kefallonitis | 11 | [XdrLogRaider](../solutions/xdrlograider.md) |
| [Microsoft Sentinel for SAP applications - agentless](../connectors/sapcc.md) | [REST Pull API](../methods/rest-pull-api.md) | Microsoft | 4 | [SAP](../solutions/sap.md) |
| [Mimecast Audit](../connectors/mimecastauditapi.md) | [Azure Function](../methods/azure-function.md) | Mimecast | 1 | [Mimecast](../solutions/mimecast.md) |
| [Mimecast Awareness Training](../connectors/mimecastatapi.md) | [Azure Function](../methods/azure-function.md) | Mimecast | 4 | [Mimecast](../solutions/mimecast.md) |
| [Mimecast Cloud Integrated](../connectors/mimecastciapi.md) | [Azure Function](../methods/azure-function.md) | Mimecast | 1 | [Mimecast](../solutions/mimecast.md) |
| [Mimecast Secure Email Gateway](../connectors/mimecastsegapi.md) | [Azure Function](../methods/azure-function.md) | Mimecast | 2 | [Mimecast](../solutions/mimecast.md) |
| [Mimecast Security Events (via Codeless Connector Framework)](../connectors/mimecasteventsccfdefinition.md) ⚠️ | [CCF Push](../methods/ccf-push.md) | Obrela | 1 | [MimecastEvents-CCF](../solutions/mimecastevents-ccf.md) |
| [Mimecast Targeted Threat Protection](../connectors/mimecastttpapi.md) | [Azure Function](../methods/azure-function.md) | Mimecast | 3 | [Mimecast](../solutions/mimecast.md) |
| [MongoDB Atlas Logs](../connectors/mongodbatlaslogsazurefunctions.md) | [Azure Function](../methods/azure-function.md) | MongoDB | 1 | [MongoDBAtlas](../solutions/mongodbatlas.md) |
| [MuleSoft CloudHub Logs (Push Connector via Codeless Connector Framework)](../connectors/mulesoftcloudhubpushconnector.md) | [CCF Push](../methods/ccf-push.md) | Microsoft | 1 | [Mulesoft](../solutions/mulesoft.md) |
| [Netskope AI SecOps](../connectors/netskopeaisecops.md) | [CCF Push](../methods/ccf-push.md) | Netskope | 1 | [Netskopev2](../solutions/netskopev2.md) |
| [NordPass](../connectors/nordpass.md) | [Azure Function](../methods/azure-function.md) | NordPass | 1 | [NordPass](../solutions/nordpass.md) |
| [NordStellar (Push)](../connectors/nordstellarpush.md) | [CCF Push](../methods/ccf-push.md) | Nord Security Inc. | 1 | [NordStellar](../solutions/nordstellar.md) |
| [Obsidian Datasharing Connector](../connectors/obsidiandatasharing.md) | [CCF Push](../methods/ccf-push.md) | Obsidian Security | 2 | [Obsidian Datasharing](../solutions/obsidian-datasharing.md) |
| [Onapsis Defend Integration](../connectors/onapsis.md) | [CCF Push](../methods/ccf-push.md) | Onapsis Platform | 2 | [Onapsis Defend](../solutions/onapsis-defend.md) |
| [OneTrust](../connectors/onetrustpush.md) | [CCF Push](../methods/ccf-push.md) | OneTrust | 1 | [OneTrust](../solutions/onetrust.md) |
| [Oracle Cloud Infrastructure (via Codeless Connector Framework)](../connectors/oraclecloudinfraconnector.md) 🔶 | [CCF](../methods/ccf.md) | Microsoft | 1 | [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md) |
| [Orca Security Alerts (via Microsoft Entra ID)](../connectors/orcasecurityalertsccf.md) | [CCF Push](../methods/ccf-push.md) | Orca Security | 1 | [Orca Security Alerts](../solutions/orca-security-alerts.md) |
| [Pathlock Inc.: Threat Detection and Response for SAP](../connectors/pathlock-tdnr.md) | [CCF Push](../methods/ccf-push.md) | Pathlock Inc. | 2 | [Pathlock_TDnR](../solutions/pathlock-tdnr.md) |
| [Perimeter 81 Activity Logs (Push Connector via Codeless Connector Framework)](../connectors/perimeter81pushconnector.md) | [CCF Push](../methods/ccf-push.md) | Microsoft Corporation | 1 | [Perimeter 81](../solutions/perimeter-81.md) |
| [Plugin 'Message Tracking' for Exchange Security Insights Online Collector (Azure Monitor)](../connectors/esi-collectormessagetrackingplugin.md) 🔶 | [CCF Push](../methods/ccf-push.md) | Microsoft | 1 | [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) |
| [Red Canary Threat Detection (via Codeless Connector Framework)](../connectors/redcanary-connectordefinition.md) ⚠️ 🔶 | [CCF Push](../methods/ccf-push.md) | Red Canary | 1 | [Red Canary](../solutions/red-canary.md) |
| [Red Sift Events (CCP Push)](../connectors/redsiftpush.md) | [CCF Push](../methods/ccf-push.md) | Red Sift | 5 | [Red Sift](../solutions/red-sift.md) |
| [RedRays SAP Security Findings](../connectors/redrayssapsecurityfindings.md) | [CCF Push](../methods/ccf-push.md) | RedRays, Inc. | 8 | [RedRays SAP Security Findings](../solutions/redrays-sap-security-findings.md) |
| [Rubrik Security Cloud Security Events (Push)](../connectors/rubriksecurityeventspush.md) 🔶 | [CCF Push](../methods/ccf-push.md) | Rubrik | 4 | [RubrikSecurityCloud](../solutions/rubriksecuritycloud.md) |
| [Salesforce Service Cloud (via Codeless Connector Framework)](../connectors/salesforceeventlogconnector.md) | [CCF](../methods/ccf.md) | Microsoft | 1 | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) |
| [SAP LogServ (RISE), S/4HANA Cloud private edition](../connectors/saplogserv.md) | [CCF Push](../methods/ccf-push.md) | SAP SE | 8 | [SAP LogServ](../solutions/sap-logserv.md) |
| [SecurityBridge Solution for SAP](../connectors/securitybridge.md) | [CCF Push](../methods/ccf-push.md) | SecurityBridge Group GmbH | 2 | [SecurityBridge App](../solutions/securitybridge-app.md) |
| [Semperis Lightning Logs](../connectors/semperislightninglogsazurefunctions.md) | [Azure Function](../methods/azure-function.md) | Semperis | 7 | [SemperisLightning](../solutions/semperislightning.md) |
| [Sophos Endpoint Protection (via Codeless Connector Platform)](../connectors/sophosendpointprotectionccpdefinition.md) | [CCF](../methods/ccf.md) | Microsoft | 2 | [Sophos Endpoint Protection](../solutions/sophos-endpoint-protection.md) |
| [Squadra Technologies secRMM (via Codeless Connector Framework)](../connectors/squadratechnologiessecrmmpush.md) 🔶 | [CCF Push](../methods/ccf-push.md) | Squadra Technologies | 1 | [Squadra Technologies SecRmm](../solutions/squadra-technologies-secrmm.md) |
| [StratoSecure Security Platform](../connectors/stratosecurepush.md) ⚠️ | [CCF Push](../methods/ccf-push.md) | Soluciones Etech Corp | 5 | [StratoSecure](../solutions/stratosecure.md) |
| [Synqly Integration Connector](../connectors/synqlyintegrationconnector.md) | [CCF Push](../methods/ccf-push.md) | Synqly | 13 | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) |
| [Tanium's CCF Push Connector](../connectors/taniumconnector.md) 🔶 | [CCF Push](../methods/ccf-push.md) | Tanium Inc. | 10 | [Tanium](../solutions/tanium.md) |
| [Team Cymru Scout Data Connector](../connectors/teamcymruscout.md) | [Azure Function](../methods/azure-function.md) | Team Cymru Scout | 14 | [Team Cymru Scout](../solutions/team-cymru-scout.md) |
| [Tenable Vulnerability Management](../connectors/tenablevm.md) | [Azure Function](../methods/azure-function.md) | Tenable | 5 | [Tenable App](../solutions/tenable-app.md) |
| [Theom (via Codeless Connector Framework)](../connectors/theomconnector.md) | [CCF Push](../methods/ccf-push.md) | Theom | 1 | [Theom](../solutions/theom.md) |
| [Upwind Catalog Loader (Ingestion API)](../connectors/upwindcatalogloader.md) | [Azure Function](../methods/azure-function.md) | Upwind | 1 | [Upwind](../solutions/upwind.md) |
| [Valence Security](../connectors/valencesecurityccfpush.md) | [CCF Push](../methods/ccf-push.md) | Valence Security | 2 | [Valence Security](../solutions/valence-security.md) |
| [Varonis Purview Push Connector](../connectors/varonispurviewpush.md) | [CCF Push](../methods/ccf-push.md) | Varonis | 1 | [Varonis Purview](../solutions/varonis-purview.md) |
| [Varonis SaaS (Push)](../connectors/varonissaasalertspush.md) 🔶 | [CCF Push](../methods/ccf-push.md) | Varonis | 1 | [VaronisSaaS](../solutions/varonissaas.md) |
| [Vectra XDR](../connectors/vectraxdr.md) 🔶 | [Azure Function](../methods/azure-function.md) | Vectra | 6 | [Vectra XDR](../solutions/vectra-xdr.md) |
| [VMware SD-WAN and SASE Connector](../connectors/vmwaresdwan.md) ⚠️ | [Azure Function](../methods/azure-function.md) | VMware by Broadcom | 4 | [VMware SASE](../solutions/vmware-sase.md) |
| [WithSecure Elements API (Azure Function)](../connectors/withsecureelementsviafunction.md) ⚠️ | [Azure Function](../methods/azure-function.md) | WithSecure | 1 | [WithSecureElementsViaFunction](../solutions/withsecureelementsviafunction.md) |
| [XBOW Security Platform (via Azure Function)](../connectors/xbowsecurityconnector.md) | [Azure Function](../methods/azure-function.md) | XBOW | 3 | [XBOW](../solutions/xbow.md) |
| [Zero Networks Segment (Push)](../connectors/znsegmentpushccpdefinition.md) | [CCF Push](../methods/ccf-push.md) | Zero Networks | 4 | [ZeroNetworks](../solutions/zeronetworks.md) |
| [Zimperium Mobile Threat Defense CCF](../connectors/zimperiummtdpush.md) | [CCF Push](../methods/ccf-push.md) | Zimperium | 4 | [Zimperium Mobile Threat Defense](../solutions/zimperium-mobile-threat-defense.md) |
| [Zscaler Internet Access Cloud NSS Audit Log Push Connector](../connectors/cloudnssauditlogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Activity Log Push Connector](../connectors/cloudnsscasbactivitylogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Cloud Storage Log Push Connector](../connectors/cloudnsscasbcloudstoragelogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Collaboration Log Push Connector](../connectors/cloudnsscasbcollablogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB CRM Log Push Connector](../connectors/cloudnsscasbcrmlogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Email Log Push Connector](../connectors/cloudnsscasbemaillogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB File Sharing Log Push Connector](../connectors/cloudnsscasbfilesharinglogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB ITSM Log Push Connector](../connectors/cloudnsscasbitsmlogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Repo Log Push Connector](../connectors/cloudnsscasbrepologs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS DNS Log Push Connector](../connectors/cloudnssdnslogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Email DLP Log Push Connector](../connectors/cloudnssemaildlplogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Endpoint DLP Log Push Connector](../connectors/cloudnssendpointdlplogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Firewall Log Push Connector](../connectors/cloudnssfwlogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Tunnel Log Push Connector](../connectors/cloudnsstunnellogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Web Log Push Connector](../connectors/cloudnssweblogs-ccp.md) | [CCF Push](../methods/ccf-push.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |

### Deprecated Connectors 🚫

| Connector | Collection Method | Publisher | Tables | Solution |
|:----------|:------------------|:----------|:------:|:---------|
| 🚫 [[DEPRECATED] Rubrik Security Cloud data connector](../connectors/rubriksecuritycloudazurefunctions.md) | [Azure Function](../methods/azure-function.md) | Rubrik, Inc | 5 | [RubrikSecurityCloud](../solutions/rubriksecuritycloud.md) |

---

> 🚫 **Deprecated:** This connector has been deprecated and may be removed in future versions.

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Methods Index](../methods-index.md)

