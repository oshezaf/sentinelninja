# Codeless Connector Framework - Push Mode (CCF Push)

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Methods Index](../methods-index.md)

---

CCF Push connectors use the Codeless Connector Framework in push mode, where the data source pushes events to Microsoft Sentinel via a DCR/DCE (Data Collection Rule / Data Collection Endpoint) pipeline. Unlike polling-based CCF connectors, CCF Push connectors do not actively pull data — the partner or data source sends data to the ingestion endpoint.

## Documentation

- [📖 Create a codeless connector](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)
- [📖 Codeless Connector Platform reference](https://learn.microsoft.com/azure/sentinel/data-connector-connection-rules-reference)
- [📖 Logs Ingestion API overview](https://learn.microsoft.com/azure/azure-monitor/logs/logs-ingestion-api-overview)

## Statistics

| Metric | Count |
|:-------|------:|
| Total Connectors | **63** |
| Active | 57 |
| Deprecated 🚫 | 0 |
| Unpublished ⚠️ | 6 |

## Connectors Using This Method

### Active Connectors

| Connector | Publisher | Tables | Solution |
|:----------|:----------|:------:|:---------|
| [42Crunch API Protection (Push Connector via Codeless Connector Framework)](../connectors/fortytwocrunchapiprotection.md) | Microsoft Corporation | 1 | [42Crunch API Protection](../solutions/42crunch-api-protection.md) |
| [Abnormal Security (Push)](../connectors/abnormalsecuritypush.md) 🔶 | Abnormal Security | 9 | [AbnormalSecurity](../solutions/abnormalsecurity.md) |
| [Airlock Digital (Push)](../connectors/airlockdigitalpush.md) | Airlock Digital | 3 | [AirlockDigital](../solutions/airlockdigital.md) |
| [Cato Networks Events (Push)](../connectors/catonetworkseventspush.md) | Cato Networks | 1 | [CatoNetworks](../solutions/catonetworks.md) |
| [Check Point AI Agent Security](../connectors/checkpointaiagentsecurity.md) ⚠️ | Check Point | 1 | [Check Point AI Agent Security](../solutions/check-point-ai-agent-security.md) |
| [Citrix Analytics (via Codeless Connector Framework)](../connectors/citrixanalyticsdefinition.md) | Citrix | 6 | [Citrix Analytics CCF](../solutions/citrix-analytics-ccf.md) |
| [Contrast ADR Push Connector](../connectors/contrastadrccf.md) | Contrast Security | 2 | [ContrastADR](../solutions/contrastadr.md) |
| [CylusOne (via Codeless Connector Framework)](../connectors/cylusonepush.md) ⚠️ | Cylus | 1 | [Cylus](../solutions/cylus.md) |
| [Darktrace ActiveAI Security Platform Connector](../connectors/darktraceactiveaisecurityplatform.md) | Darktrace | 6 | [Darktrace](../solutions/darktrace.md) |
| [DataBahn](../connectors/databahnpush.md) | DataBahn | 3 | [Databahn](../solutions/databahn.md) |
| [Exchange Security Insights On-Premises Collector (Azure Monitor)](../connectors/esi-modernexchangeonpremisescollector.md) 🔶 | Microsoft | 1 | [Microsoft Exchange Security - Exchange On-Premises](../solutions/microsoft-exchange-security-exchange-on-premises.md) |
| [Exchange Security Insights Online Collector (Azure Monitor)](../connectors/esi-modernexchangeonlinecollector.md) 🔶 | Microsoft | 1 | [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) |
| [Flare Push Connector](../connectors/fireworkpush.md) | Flare Systems | 1 | [Flare](../solutions/flare.md) |
| [Gambit Security Policy Issues (Push)](../connectors/gambitsecuritypush.md) | Gambit Security | 1 | [GambitSecurity](../solutions/gambitsecurity.md) |
| [Gigamon AMX Connector](../connectors/gigamondefinition.md) | GigamonDefinition | 1 | [Gigamon Connector](../solutions/gigamon-connector.md) |
| [Halcyon Connector](../connectors/halcyonpush.md) | Halcyon | 1 | [Halcyon](../solutions/halcyon.md) |
| [Halcyon Connector (v2)](../connectors/halcyonpushv2.md) | Halcyon | 2 | [Halcyon](../solutions/halcyon.md) |
| [Jamf Protect Push Connector](../connectors/jamfprotectpush.md) | Jamf | 3 | [Jamf Protect](../solutions/jamf-protect.md) |
| [Keeper Security Push Connector](../connectors/keepersecuritypush2.md) | Keeper Security | 1 | [Keeper Security](../solutions/keeper-security.md) |
| [Lumu Defender](../connectors/lumudefender.md) ⚠️ | Lumu Technologies | 1 | [Lumu Defender](../solutions/lumu-defender.md) |
| [MailGuard 365 Connector (Push)](../connectors/mailguard365.md) | MailGuard365 | 1 | [MailGuard 365](../solutions/mailguard-365.md) |
| [Mimecast Security Events (via Codeless Connector Framework)](../connectors/mimecasteventsccfdefinition.md) ⚠️ | Obrela | 1 | [MimecastEvents-CCF](../solutions/mimecastevents-ccf.md) |
| [MuleSoft CloudHub Logs (Push Connector via Codeless Connector Framework)](../connectors/mulesoftcloudhubpushconnector.md) | Microsoft | 1 | [Mulesoft](../solutions/mulesoft.md) |
| [Netskope AI SecOps](../connectors/netskopeaisecops.md) | Netskope | 1 | [Netskopev2](../solutions/netskopev2.md) |
| [NordStellar (Push)](../connectors/nordstellarpush.md) | Nord Security Inc. | 1 | [NordStellar](../solutions/nordstellar.md) |
| [Obsidian Datasharing Connector](../connectors/obsidiandatasharing.md) | Obsidian Security | 2 | [Obsidian Datasharing](../solutions/obsidian-datasharing.md) |
| [Onapsis Defend Integration](../connectors/onapsis.md) | Onapsis Platform | 2 | [Onapsis Defend](../solutions/onapsis-defend.md) |
| [OneTrust](../connectors/onetrustpush.md) | OneTrust | 1 | [OneTrust](../solutions/onetrust.md) |
| [Orca Security Alerts (via Microsoft Entra ID)](../connectors/orcasecurityalertsccf.md) | Orca Security | 1 | [Orca Security Alerts](../solutions/orca-security-alerts.md) |
| [Pathlock Inc.: Threat Detection and Response for SAP](../connectors/pathlock-tdnr.md) | Pathlock Inc. | 2 | [Pathlock_TDnR](../solutions/pathlock-tdnr.md) |
| [Perimeter 81 Activity Logs (Push Connector via Codeless Connector Framework)](../connectors/perimeter81pushconnector.md) | Microsoft Corporation | 1 | [Perimeter 81](../solutions/perimeter-81.md) |
| [Plugin 'Message Tracking' for Exchange Security Insights Online Collector (Azure Monitor)](../connectors/esi-collectormessagetrackingplugin.md) 🔶 | Microsoft | 1 | [Microsoft Exchange Security - Exchange Online](../solutions/microsoft-exchange-security-exchange-online.md) |
| [Red Canary Threat Detection (via Codeless Connector Framework)](../connectors/redcanary-connectordefinition.md) ⚠️ 🔶 | Red Canary | 1 | [Red Canary](../solutions/red-canary.md) |
| [Red Sift Events (CCP Push)](../connectors/redsiftpush.md) | Red Sift | 5 | [Red Sift](../solutions/red-sift.md) |
| [RedRays SAP Security Findings](../connectors/redrayssapsecurityfindings.md) | RedRays, Inc. | 8 | [RedRays SAP Security Findings](../solutions/redrays-sap-security-findings.md) |
| [Rubrik Security Cloud Security Events (Push)](../connectors/rubriksecurityeventspush.md) 🔶 | Rubrik | 4 | [RubrikSecurityCloud](../solutions/rubriksecuritycloud.md) |
| [SAP LogServ (RISE), S/4HANA Cloud private edition](../connectors/saplogserv.md) | SAP SE | 8 | [SAP LogServ](../solutions/sap-logserv.md) |
| [SecurityBridge Solution for SAP](../connectors/securitybridge.md) ➕ | SecurityBridge Group GmbH | 2 | [SecurityBridge App](../solutions/securitybridge-app.md) |
| [Squadra Technologies secRMM (via Codeless Connector Framework)](../connectors/squadratechnologiessecrmmpush.md) 🔶 | Squadra Technologies | 1 | [Squadra Technologies SecRmm](../solutions/squadra-technologies-secrmm.md) |
| [StratoSecure Security Platform](../connectors/stratosecurepush.md) ⚠️ | Soluciones Etech Corp | 5 | [StratoSecure](../solutions/stratosecure.md) |
| [Synqly Integration Connector](../connectors/synqlyintegrationconnector.md) | Synqly | 13 | [SynqlyIntegrationConnector](../solutions/synqlyintegrationconnector.md) |
| [Tanium's CCF Push Connector](../connectors/taniumconnector.md) 🔶 | Tanium Inc. | 10 | [Tanium](../solutions/tanium.md) |
| [Theom (via Codeless Connector Framework)](../connectors/theomconnector.md) | Theom | 1 | [Theom](../solutions/theom.md) |
| [Valence Security](../connectors/valencesecurityccfpush.md) | Valence Security | 2 | [Valence Security](../solutions/valence-security.md) |
| [Varonis Purview Push Connector](../connectors/varonispurviewpush.md) | Varonis | 1 | [Varonis Purview](../solutions/varonis-purview.md) |
| [Varonis SaaS (Push)](../connectors/varonissaasalertspush.md) 🔶 | Varonis | 1 | [VaronisSaaS](../solutions/varonissaas.md) |
| [Zero Networks Segment (Push)](../connectors/znsegmentpushccpdefinition.md) | Zero Networks | 4 | [ZeroNetworks](../solutions/zeronetworks.md) |
| [Zimperium Mobile Threat Defense CCF](../connectors/zimperiummtdpush.md) | Zimperium | 4 | [Zimperium Mobile Threat Defense](../solutions/zimperium-mobile-threat-defense.md) |
| [Zscaler Internet Access Cloud NSS Audit Log Push Connector](../connectors/cloudnssauditlogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Activity Log Push Connector](../connectors/cloudnsscasbactivitylogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Cloud Storage Log Push Connector](../connectors/cloudnsscasbcloudstoragelogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Collaboration Log Push Connector](../connectors/cloudnsscasbcollablogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB CRM Log Push Connector](../connectors/cloudnsscasbcrmlogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Email Log Push Connector](../connectors/cloudnsscasbemaillogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB File Sharing Log Push Connector](../connectors/cloudnsscasbfilesharinglogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB ITSM Log Push Connector](../connectors/cloudnsscasbitsmlogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS CASB Repo Log Push Connector](../connectors/cloudnsscasbrepologs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS DNS Log Push Connector](../connectors/cloudnssdnslogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Email DLP Log Push Connector](../connectors/cloudnssemaildlplogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Endpoint DLP Log Push Connector](../connectors/cloudnssendpointdlplogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Firewall Log Push Connector](../connectors/cloudnssfwlogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Tunnel Log Push Connector](../connectors/cloudnsstunnellogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |
| [Zscaler Internet Access Cloud NSS Web Log Push Connector](../connectors/cloudnssweblogs-ccp.md) | Zscaler | 1 | [Zscaler Internet Access](../solutions/zscaler-internet-access.md) |

---

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Methods Index](../methods-index.md)

