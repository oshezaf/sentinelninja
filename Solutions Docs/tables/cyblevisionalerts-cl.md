# CybleVisionAlerts_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (72 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cyble%20Vision%5CData%20Connectors%5CCybleVisionAlerts_CCF/CybleVision_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| Alert_Type | string | Sub type of the alert within its service. |
| Application_Name | string | Name of the web or mobile application involved in the alert. |
| ArchiveDate | string | Time the alert was archived. |
| Article_Name | string | Title of the news article or advisory related to the alert. |
| Asset | string | Organization asset affected by the alert, such as a domain, host or application. |
| AssigneeID | string | Identifier of the user the alert is assigned to. |
| AssignmentDate | string | Time the alert was assigned to a user. |
| Breach_Date | string | Date the data breach occurred or was published. |
| Breach_Source | string | Source where the data breach was discovered. |
| BucketID | int | Identifier of the alert bucket or category grouping. |
| BucketName | string | Name of the cloud storage bucket involved in the alert. |
| Category | string | Category assigned to the alert content. |
| Channel_Name | string | Name of the chat channel where the mention was found. |
| Chat_Title | string | Title of the Telegram or other chat group where the mention was found. |
| CompanyID | int | Identifier of the customer organization in Cyble Vision. |
| Compromised_Date | string | Date the data or endpoint was compromised. |
| Content_Added_On | string | Time the source content was first added or published. |
| Content_Updated_On | string | Time the source content was last updated. |
| Created_At | datetime | Time the alert was created in Cyble Vision. |
| CreatedBy | string | User or system process that created the alert. |
| CVE | string | CVE identifier of the vulnerability referenced by the alert. |
| Data | string | Raw alert payload from Cyble Vision. |
| DataID | string | Identifier of the underlying data record that triggered the alert. |
| Deleted_At | string | Time the alert was deleted in Cyble Vision, if applicable. |
| Description | string | Human readable summary of the alert. |
| Discussion_By | string | Author or handle that posted the discussion. |
| Discussion_Date | string | Date of the forum or chat discussion that triggered the alert. |
| Domain | string | Domain associated with the alert. |
| EntityID | int | Identifier of the monitored entity associated with the alert. |
| EntityType | int | Numeric type code of the monitored entity. |
| Extension | string | File extension of the leaked or exposed file. |
| Filename | string | Name of the file involved in the alert, such as a leaked or exposed file. |
| First_Seen_On | string | Time the item was first observed. |
| Host | string | Host name associated with the alert. |
| ID | string | Unique identifier of the alert in Cyble Vision. |
| IOC | string | Indicator of compromise referenced by the alert. |
| IP | dynamic | IP addresses associated with the alert. |
| KeywordName | string | Monitored keyword or asset that matched and triggered the alert. |
| Last_Detected_At | string | Time the issue or exposure was last detected. |
| Last_Seen_On | string | Time the item was most recently observed. |
| LLMExplanation | string | AI generated explanation of the alert context and impact. |
| LLMProcessed | bool | Indicates whether the alert was enriched by Cyble AI analysis. |
| Market_Source | string | Dark web marketplace or app store where the listing was found. |
| Marketplace | string | Name of the dark web marketplace where the listing was found. |
| Name | string | Name of the item the alert refers to, such as a product, threat actor or file. |
| New_Risk_Score | string | Risk score after the change that triggered the alert. |
| Old_Risk_Score | string | Risk score before the change that triggered the alert. |
| OwnerName | string | Owner of the repository or resource where the exposure was found. |
| Port | int | Network port associated with the alert, for example a newly opened port. |
| RepositoryName | string | Name of the code repository where the exposure was found. |
| RiskScore_c | string | Composite risk score for the alert. |
| RiskScore_e | string | Risk score for the exposure finding. |
| RiskScore_s | string | Risk score from the security posture assessment. |
| Search_Engine | string | Search engine or OSINT source that surfaced the result. |
| Sentiment | string | Sentiment classification of the content, for example positive, neutral or negative. |
| Server_Name | string | Name of the chat server, for example a Discord server, where the mention was found. |
| Service | string | Cyble Vision service that generated the alert, for example darkweb_ransomware or stealer_logs. |
| Severity | string | Severity assigned to the alert by Cyble Vision. |
| Source | string | Origin of the alert data, such as a URL, forum or feed. |
| Source_Name | string | Name of the site or feed where the content was found. |
| Status | string | Current workflow status of the alert, for example UNREVIEWED or FALSE_POSITIVE. |
| Stealer | string | Name of the information stealer malware family that captured the data. |
| Subdomain | string | Subdomain discovered or affected by the alert. |
| Tags | dynamic | Tags applied to the alert. |
| TimeGenerated | datetime | Time the alert record was ingested into the Log Analytics workspace. |
| Topic_Name | string | Title of the forum thread or discussion topic. |
| TruePositive | bool | Indicates whether the alert was confirmed as a true positive. |
| Updated_At | datetime | Time the alert was last updated in Cyble Vision. |
| UpdatedBy | string | User who last updated the alert. |
| Uploaded_At | string | Time the content or file was uploaded to the source. |
| Username | string | Username or handle associated with the alert, such as the poster or a leaked account. |
| UserSeverity | string | Severity set by the analyst, which overrides the platform severity. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Cyble Vision](../solutions/cyble-vision.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Cyble Vision Alerts](../connectors/cyblevisionalerts.md) |  |

---

## Content Items Using This Table (45)

### Analytic Rules (44)

**In solution [Cyble Vision](../solutions/cyble-vision.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cyble Advisory Alerts Advisory](../content/cyble-vision-cyble-advisory-alerts-advisory-1932dcfd-a32e-49f9-a212-5bcd084fbd78-26eb1bc8.md) |  |
| [Cyble Vision Alerts Assets](../content/cyble-vision-cyble-vision-alerts-assets-0012714c-c595-4dcd-8949-4a5c1d49aaa8-26bf60ce.md) |  |
| [Cyble Vision Alerts Bitbucket](../content/cyble-vision-cyble-vision-alerts-bitbucket-f3c25011-4509-41c8-be27-35d891531c39-c74f9461.md) |  |
| [Cyble Vision Alerts Cloud Storage](../content/cyble-vision-cyble-vision-alerts-cloud-storage-db417cee-529c-4eac-b7b9-36eb0166800a-3cda9e05.md) |  |
| [Cyble Vision Alerts Compromised Endpoint Cookies](../content/cyble-vision-cyble-vision-alerts-compromised-endpoint-cookies-33b07eaa-f451-4c38-ac9f-8af3f7e99f0e-7e05ad5c.md) |  |
| [Cyble Vision Alerts Compromised Files](../content/cyble-vision-cyble-vision-alerts-compromised-files-0f6a8287-09ee-4f82-b8c3-e35c4ac6212e-ae3415ac.md) |  |
| [Cyble Vision Alerts Cyble Web Applications](../content/cyble-vision-cyble-vision-alerts-cyble-web-applications-359ddb25-eab1-4ef5-8303-ed3a9b680690-08dbc3e5.md) |  |
| [Cyble Vision Alerts Darkweb Data Breaches](../content/cyble-vision-cyble-vision-alerts-darkweb-data-breaches-588a2ee5-978a-43f7-9c10-6d76d82026ef-749403d3.md) |  |
| [Cyble Vision Alerts Darkweb Ransomware Leak](../content/cyble-vision-cyble-vision-alerts-darkweb-ransomware-leak-6deaf986-a25b-47b4-afbe-667901aa313b-a2e643ed.md) |  |
| [Cyble Vision Alerts Discord Keyword](../content/cyble-vision-cyble-vision-alerts-discord-keyword-601a5859-0dc2-452d-8d1e-66dc651c16d5-84832e8f.md) |  |
| [Cyble Vision Alerts Discovered Subdomain](../content/cyble-vision-cyble-vision-alerts-discovered-subdomain-7a0f79cc-8d28-44b5-ac1e-6176565bb7b8-096887f5.md) |  |
| [Cyble Vision Alerts Docker](../content/cyble-vision-cyble-vision-alerts-docker-47dee28d-fa74-49cd-b5fb-397b047a73c0-3df16c04.md) |  |
| [Cyble Vision Alerts Domain Expiry Alert](../content/cyble-vision-cyble-vision-alerts-domain-expiry-alert-81404e99-ce27-45aa-aa19-a276a3d4c645-4595fecd.md) |  |
| [Cyble Vision Alerts Domain Watchlist](../content/cyble-vision-cyble-vision-alerts-domain-watchlist-0a54dc90-9a9d-4300-af21-feb5136e81da-cd7a6ca0.md) |  |
| [Cyble Vision Alerts Flash Report](../content/cyble-vision-cyble-vision-alerts-flash-report-2c86652a-bbbe-4a32-8b1c-4b53aad0750e-d85748ba.md) |  |
| [Cyble Vision Alerts Github](../content/cyble-vision-cyble-vision-alerts-github-117e8f7c-8f44-4061-bcc2-b444b98a3838-99ff8bbb.md) |  |
| [Cyble Vision Alerts Hacktivism](../content/cyble-vision-cyble-vision-alerts-hacktivism-6649e5a0-0365-452f-84b3-448a0aec7a59-5af83ab3.md) |  |
| [Cyble Vision Alerts I2P Monitoring](../content/cyble-vision-cyble-vision-alerts-i2p-monitoring-d1cdfb8d-12cd-4a29-8caf-ef4a35ad67ed-2e5987a6.md) |  |
| [Cyble Vision Alerts IOC'S](../content/cyble-vision-cyble-vision-alerts-ioc's-c8cf42d5-8684-435f-9c4d-9dd0cc47eaec-8e2a1467.md) |  |
| [Cyble Vision Alerts IP Risk Score](../content/cyble-vision-cyble-vision-alerts-ip-risk-score-1e7c8d9f-1d42-42b3-b6ce-12a637e05f16-8948bd79.md) |  |
| [Cyble Vision Alerts Leaked Credentials](../content/cyble-vision-cyble-vision-alerts-leaked-credentials-224a63ae-e278-4a11-b7c2-02ec3e17b56c-f76bc441.md) |  |
| [Cyble Vision Alerts Malicious Ads Detected](../content/cyble-vision-cyble-vision-alerts-malicious-ads-detected-cf0a9691-5716-42e0-bfa1-49b35d3a7892-f0396176.md) |  |
| [Cyble Vision Alerts New Vulnerability Detected](../content/cyble-vision-cyble-vision-alerts-new-vulnerability-detected-e52f36dd-7d4f-4aa8-a095-3b6fa2b28b8d-860d840c.md) |  |
| [Cyble Vision Alerts News Feed Alert](../content/cyble-vision-cyble-vision-alerts-news-feed-alert-d205a93f-b2e3-4708-a359-5e0c88ee3e59-a37b4b35.md) |  |
| [Cyble Vision Alerts OSINT Mention Detected](../content/cyble-vision-cyble-vision-alerts-osint-mention-detected-9ff985d8-57a8-4302-a8e6-34fa96c3c505-996cd01e.md) |  |
| [Cyble Vision Alerts OT/ICS Threat Activity Detected](../content/cyble-vision-cyble-vision-alerts-ot-ics-threat-activity-detected-c1ebc79d-7f46-429e-bf2c-8bb0b75ba6b2-902af595.md) |  |
| [Cyble Vision Alerts Pastebin](../content/cyble-vision-cyble-vision-alerts-pastebin-dd37e041-3973-482a-aa8c-f484b4178940-7bf81a45.md) |  |
| [Cyble Vision Alerts Phishing Domain Detected](../content/cyble-vision-cyble-vision-alerts-phishing-domain-detected-eb1d45fe-1b19-4b54-b146-971f282a6fd9-a9a6a0ac.md) |  |
| [Cyble Vision Alerts Physical Threat Alert](../content/cyble-vision-cyble-vision-alerts-physical-threat-alert-88db8505-1889-46aa-a4e2-4e866262dcb9-96d4ee49.md) |  |
| [Cyble Vision Alerts Postman API Exposure Detection](../content/cyble-vision-cyble-vision-alerts-postman-api-exposure-detection-99ca8956-5aad-4542-9fbc-8254182b424d-3efc8967.md) |  |
| [Cyble Vision Alerts Product Vulnerability Detected](../content/cyble-vision-cyble-vision-alerts-product-vulnerability-detected-c360341e-6ba6-472a-ae00-7be85967e240-c9e759b7.md) |  |
| [Cyble Vision Alerts SSL Certificate Expiry](../content/cyble-vision-cyble-vision-alerts-ssl-certificate-expiry-a667d635-d2a7-47e7-8827-8fb243af2afd-e55aa2d1.md) |  |
| [Cyble Vision Alerts Social Media Monitoring](../content/cyble-vision-cyble-vision-alerts-social-media-monitoring-231c2c16-3742-4cfb-a8e1-c1a7d09f080a-bd25bcf4.md) |  |
| [Cyble Vision Alerts Suspicious Domain](../content/cyble-vision-cyble-vision-alerts-suspicious-domain-c56fcb78-b708-4a92-bad4-d50b1e15c42c-f5c309bb.md) |  |
| [Cyble Vision Alerts TOR Links](../content/cyble-vision-cyble-vision-alerts-tor-links-b9df1ec4-a572-4448-8da1-1bc4b7e1687f-03073849.md) |  |
| [Cyble Vision Alerts Vulnerability](../content/cyble-vision-cyble-vision-alerts-vulnerability-0e0cdda9-4536-4cc9-91cf-736e8957ed26-911ba36d.md) |  |
| [Cyble Vision Alerts Website Defacement Content](../content/cyble-vision-cyble-vision-alerts-website-defacement-content-91a00e4f-3edb-49e9-ba6f-cec87a5bd2f8-1133b5f4.md) |  |
| [Cyble Vision Alerts Website Defacement Keyword](../content/cyble-vision-cyble-vision-alerts-website-defacement-keyword-754dbb50-8dc2-4b8b-86d8-a890a020ddc3-df3d89c9.md) |  |
| [Cyble Vision Alerts Website Defacement URL](../content/cyble-vision-cyble-vision-alerts-website-defacement-url-1dabe566-a0f1-4c27-8307-aea5a79eb5e9-70d79aa3.md) |  |
| [CybleVision Alerts Cyber Crime Forum Alerts](../content/cyble-vision-cyblevision-alerts-cyber-crime-forum-alerts-b78c4641-cc16-48e0-9d05-c9b36a55d214-09be5ef2.md) |  |
| [CybleVision Alerts Darkweb Marketplace Alerts](../content/cyble-vision-cyblevision-alerts-darkweb-marketplace-alerts-e80eedb4-cbae-45cc-b1be-a2a8dc31af3b-f7d09bed.md) |  |
| [CybleVision Alerts Mobile Apps](../content/cyble-vision-cyblevision-alerts-mobile-apps-6d55fefc-b334-4b79-b11c-667746b5bdde-f89c687f.md) |  |
| [CybleVision Alerts Stealer Logs](../content/cyble-vision-cyblevision-alerts-stealer-logs-e0bf55c2-35ef-47ab-8846-5087618ae805-88412cf5.md) |  |
| [CybleVision Alerts Telegram Mentions](../content/cyble-vision-cyblevision-alerts-telegram-mentions-4238f545-8b6f-4f7c-80b5-14cca2cebc99-dd4959ca.md) |  |

### Workbooks (1)

**In solution [Cyble Vision](../solutions/cyble-vision.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CybleVisionAlertsWorkbook](../content/cyble-vision-cyblevisionalertsworkbook-ccdef358.md) |  |

## Parsers Using This Table (45)

### Other Parsers (45)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [Alerts_advisory](../parsers/alerts-advisory.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_assets](../parsers/alerts-assets.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_bit_bucket](../parsers/alerts-bit-bucket.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_cloud_storage](../parsers/alerts-cloud-storage.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_compromised_endpoints_cookies](../parsers/alerts-compromised-endpoints-cookies.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_compromised_files](../parsers/alerts-compromised-files.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_cyber_crime_forums](../parsers/alerts-cyber-crime-forums.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_darkweb_data_breaches](../parsers/alerts-darkweb-data-breaches.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_darkweb_marketplaces](../parsers/alerts-darkweb-marketplaces.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_darkweb_ransomware](../parsers/alerts-darkweb-ransomware.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_defacement_content](../parsers/alerts-defacement-content.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_defacement_keyword](../parsers/alerts-defacement-keyword.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_defacement_url](../parsers/alerts-defacement-url.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_discord](../parsers/alerts-discord.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_docker](../parsers/alerts-docker.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_domain_expiry](../parsers/alerts-domain-expiry.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_domain_watchlist](../parsers/alerts-domain-watchlist.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_flash_report](../parsers/alerts-flash-report.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_github](../parsers/alerts-github.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_hacktivism](../parsers/alerts-hacktivism.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_i2p](../parsers/alerts-i2p.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_iocs](../parsers/alerts-iocs.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_ip_risk_score](../parsers/alerts-ip-risk-score.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_leaked_credentials](../parsers/alerts-leaked-credentials.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_malicious_ads](../parsers/alerts-malicious-ads.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_mobile_apps](../parsers/alerts-mobile-apps.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_new_vulnerability](../parsers/alerts-new-vulnerability.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_news_feed](../parsers/alerts-news-feed.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_osint](../parsers/alerts-osint.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_ot_ics](../parsers/alerts-ot-ics.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_pastebin](../parsers/alerts-pastebin.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_phishing](../parsers/alerts-phishing.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_physical_threats](../parsers/alerts-physical-threats.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_postman](../parsers/alerts-postman.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_product_vulnerability](../parsers/alerts-product-vulnerability.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_ransomware_updates](../parsers/alerts-ransomware-updates.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_social_media_monitoring](../parsers/alerts-social-media-monitoring.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_ssl_expiry](../parsers/alerts-ssl-expiry.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_stealer_logs](../parsers/alerts-stealer-logs.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_subdomains](../parsers/alerts-subdomains.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_suspicious_domains](../parsers/alerts-suspicious-domains.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_telegram_mentions](../parsers/alerts-telegram-mentions.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_tor_links](../parsers/alerts-tor-links.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_vulnerability](../parsers/alerts-vulnerability.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |
| [Alerts_web_applications](../parsers/alerts-web-applications.md) | [Cyble Vision](../solutions/cyble-vision.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

