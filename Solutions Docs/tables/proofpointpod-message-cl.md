# ProofpointPOD_message_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (110 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/ProofpointPOD_message_CL.json)

| Column Name | Type |
|:------------|:-----|
| connection_country_s | string |
| connection_helo_s | string |
| connection_host_s | string |
| connection_ip_s | string |
| connection_protocol_s | string |
| connection_resolveStatus_s | string |
| connection_sid_s | string |
| connection_tls_inbound_cipher_s | string |
| connection_tls_inbound_cipherBits_d | real |
| connection_tls_inbound_version_s | string |
| envelope_from_s | string |
| envelope_fromHashed_s | string |
| envelope_rcpts_s | string |
| envelope_rcptsHashed_s | string |
| event_type_s | string |
| EventProduct | string |
| EventVendor | string |
| filter_actions_s | string |
| filter_disposition_s | string |
| filter_durationSecs_d | real |
| filter_modules_av_virusNames_s | string |
| filter_modules_dkimv_s | string |
| filter_modules_dmarc_alignment_s | string |
| filter_modules_dmarc_authResults_s | string |
| filter_modules_dmarc_filterdResult_s | string |
| filter_modules_dmarc_records_s | string |
| filter_modules_dmarc_srvid_s | string |
| filter_modules_pdr_v2_response_s | string |
| filter_modules_pdr_v2_rscore_d | real |
| filter_modules_spam_charsets_s | string |
| filter_modules_spam_langs_s | string |
| filter_modules_spam_safeBlockedListMatches_s | string |
| filter_modules_spam_scores_classifiers_s | string |
| filter_modules_spam_scores_engine_d | real |
| filter_modules_spam_scores_overall_d | real |
| filter_modules_spam_triggeredClassifier_s | string |
| filter_modules_spam_version_definitions_s | string |
| filter_modules_spam_version_engine_s | string |
| filter_modules_spf_domain_s | string |
| filter_modules_spf_result_s | string |
| filter_modules_urldefense_counts_noRewriteIsEmail_d | real |
| filter_modules_urldefense_counts_noRewriteIsExcludedDomain_d | real |
| filter_modules_urldefense_counts_noRewriteIsLargeMsgPartSize_d | real |
| filter_modules_urldefense_counts_noRewriteIsMaxLengthExceeded_d | real |
| filter_modules_urldefense_counts_noRewriteIsSchemeless_d | real |
| filter_modules_urldefense_counts_noRewriteIsUnsupportedScheme_d | real |
| filter_modules_urldefense_counts_rewritten_d | real |
| filter_modules_urldefense_counts_total_d | real |
| filter_modules_urldefense_counts_unique_d | real |
| filter_modules_urldefense_version_engine_s | string |
| filter_modules_zerohour_score_s | string |
| filter_msgSizeBytes_d | real |
| filter_origGuid_s | string |
| filter_qid_s | string |
| filter_quarantine_folder_s | string |
| filter_quarantine_rule_s | string |
| filter_routeDirection_s | string |
| filter_routes_s | string |
| filter_startTime_t | datetime |
| filter_suborgs_rcpts_s | string |
| filter_suborgs_sender_s | string |
| filter_throttleIp_s | string |
| filter_verified_rcpts_s | string |
| filter_verified_rcptsHashed_s | string |
| guid_s | string |
| metadata_origin_data_agent_s | string |
| metadata_origin_data_cid_s | string |
| metadata_origin_data_version_s | string |
| msg_header_cc_s | string |
| msg_header_ccHashed_s | string |
| msg_header_from_s | string |
| msg_header_fromHashed_s | string |
| msg_header_message_id_s | string |
| msg_header_reply_to_s | string |
| msg_header_reply_toHashed_s | string |
| msg_header_return_path_s | string |
| msg_header_return_pathHashed_s | string |
| msg_header_subject_s | string |
| msg_header_to_s | string |
| msg_header_toHashed_s | string |
| msg_header_x_mailer_s | string |
| msg_header_x_originating_ip_s | string |
| msg_lang_s | string |
| msg_normalizedHeader_cc_s | string |
| msg_normalizedHeader_ccHashed_s | string |
| msg_normalizedHeader_from_s | string |
| msg_normalizedHeader_fromHashed_s | string |
| msg_normalizedHeader_message_id_s | string |
| msg_normalizedHeader_reply_to_s | string |
| msg_normalizedHeader_reply_toHashed_s | string |
| msg_normalizedHeader_return_path_s | string |
| msg_normalizedHeader_return_pathHashed_s | string |
| msg_normalizedHeader_subject_s | string |
| msg_normalizedHeader_to_s | string |
| msg_normalizedHeader_toHashed_s | string |
| msg_normalizedHeader_x_mailer_s | string |
| msg_normalizedHeader_x_originating_ip_s | string |
| msg_parsedAddresses_cc_s | string |
| msg_parsedAddresses_ccHashed_s | string |
| msg_parsedAddresses_from_s | string |
| msg_parsedAddresses_fromHashed_s | string |
| msg_parsedAddresses_to_s | string |
| msg_parsedAddresses_toHashed_s | string |
| msg_sizeBytes_d | real |
| msgParts_s | string |
| pps_agent_s | string |
| pps_cid_s | string |
| pps_version_s | string |
| TimeGenerated | datetime |
| ts_t | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Proofpoint On demand(POD) Email Security](../solutions/proofpoint-on-demand-pod-email-security.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [[Deprecated] Proofpoint On Demand Email Security](../connectors/proofpointpod.md) |  |

---

## Content Items Using This Table (22)

### Analytic Rules (10)

**In solution [Proofpoint On demand(POD) Email Security](../solutions/proofpoint-on-demand-pod-email-security.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [ProofpointPOD - Binary file in attachment](../content/proofpoint-on-demand-pod-email-security-proofpointpod-binary-file-in-attachment-eb68b129-5f17-4f56-bf6d-dde48d5e615a-ae200d61.md) |  |
| [ProofpointPOD - Email sender IP in TI list](../content/proofpoint-on-demand-pod-email-security-proofpointpod-email-sender-ip-in-ti-list-78979d32-e63f-4740-b206-cfb300c735e0-63420dc8.md) |  |
| [ProofpointPOD - Email sender in TI list](../content/proofpoint-on-demand-pod-email-security-proofpointpod-email-sender-in-ti-list-35a0792a-1269-431e-ac93-7ae2980d4dde-f2f02f35.md) |  |
| [ProofpointPOD - High risk message not discarded](../content/proofpoint-on-demand-pod-email-security-proofpointpod-high-risk-message-not-discarded-c7cd6073-6d2c-4284-a5c8-da27605bdfde-62212676.md) |  |
| [ProofpointPOD - Multiple archived attachments to the same recipient](../content/proofpoint-on-demand-pod-email-security-proofpointpod-multiple-archived-attachments-to-the-same-recipien-bda5a2bd-979b-4828-a91f-27c2a5048f7f-0539879e.md) |  |
| [ProofpointPOD - Multiple large emails to the same recipient](../content/proofpoint-on-demand-pod-email-security-proofpointpod-multiple-large-emails-to-the-same-recipient-d1aba9a3-5ab1-45ef-8ed4-da57dc3c0d32-75b9c537.md) |  |
| [ProofpointPOD - Multiple protected emails to unknown recipient](../content/proofpoint-on-demand-pod-email-security-proofpointpod-multiple-protected-emails-to-unknown-recipient-f8127962-7739-4211-a4a9-390a7a00e91f-2fbc9011.md) |  |
| [ProofpointPOD - Possible data exfiltration to private email](../content/proofpoint-on-demand-pod-email-security-proofpointpod-possible-data-exfiltration-to-private-email-aedc5b33-2d7c-42cb-a692-f25ef637cbb1-618ec629.md) |  |
| [ProofpointPOD - Suspicious attachment](../content/proofpoint-on-demand-pod-email-security-proofpointpod-suspicious-attachment-f6a51e2c-2d6a-4f92-a090-cfb002ca611f-2cc6d3d5.md) |  |
| [ProofpointPOD - Weak ciphers](../content/proofpoint-on-demand-pod-email-security-proofpointpod-weak-ciphers-56b0a0cd-894e-4b38-a0a1-c41d9f96649a-f36413c2.md) |  |

### Hunting Queries (10)

**In solution [Proofpoint On demand(POD) Email Security](../solutions/proofpoint-on-demand-pod-email-security.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [ProofpointPOD - Emails with high score of 'adult' filter classifier value](../content/proofpoint-on-demand-pod-email-security-proofpointpod-emails-with-high-score-of-'adult'-filter-classifie-0794a162-8635-43fd-81ed-2cf2604575b1-5d25de5e.md) |  |
| [ProofpointPOD - Emails with high score of 'malware' filter classifier value](../content/proofpoint-on-demand-pod-email-security-proofpointpod-emails-with-high-score-of-'malware'-filter-classif-eb74aaab-ebf4-4763-9b03-b1a33fe48600-0cf4c124.md) |  |
| [ProofpointPOD - Emails with high score of 'phish' filter classifier value](../content/proofpoint-on-demand-pod-email-security-proofpointpod-emails-with-high-score-of-'phish'-filter-classifie-a0d56fcd-edb3-46f1-aaa3-12d606a48ff1-80ac3b4d.md) |  |
| [ProofpointPOD - Emails with high score of 'spam' filter classifier value](../content/proofpoint-on-demand-pod-email-security-proofpointpod-emails-with-high-score-of-'spam'-filter-classifier-c9ff3690-b754-4c91-b866-4d07098da074-968bb165.md) |  |
| [ProofpointPOD - Emails with high score of 'suspect' filter classifier value](../content/proofpoint-on-demand-pod-email-security-proofpointpod-emails-with-high-score-of-'suspect'-filter-classif-bc619ce8-0807-4b13-93ea-0d7b79c7ee68-5027a04d.md) |  |
| [ProofpointPOD - Large size outbound emails](../content/proofpoint-on-demand-pod-email-security-proofpointpod-large-size-outbound-emails-dd9674cf-898b-4c80-96f1-f70bec66e6fc-4ee9c6c0.md) |  |
| [ProofpointPOD - Recipients with high number of discarded or rejected emails](../content/proofpoint-on-demand-pod-email-security-proofpointpod-recipients-with-high-number-of-discarded-or-reject-d324e435-31d3-4aa3-907c-76f4917820a9-4eec2939.md) |  |
| [ProofpointPOD - Recipients with large number of corrupted emails](../content/proofpoint-on-demand-pod-email-security-proofpointpod-recipients-with-large-number-of-corrupted-emails-c334e1e8-a7da-4c23-a9c0-fdda26b07606-fcc5ff05.md) |  |
| [ProofpointPOD - Senders with large number of corrupted messages](../content/proofpoint-on-demand-pod-email-security-proofpointpod-senders-with-large-number-of-corrupted-messages-af7f133a-5fed-4ebf-8272-4330c884c7ca-4e6469ff.md) |  |
| [ProofpointPOD - Suspicious file types in attachments](../content/proofpoint-on-demand-pod-email-security-proofpointpod-suspicious-file-types-in-attachments-7b281f4a-6a9a-439f-8b4f-f08eb24f2fb7-e9c4582c.md) |  |

### Workbooks (2)

**In solution [Proofpoint On demand(POD) Email Security](../solutions/proofpoint-on-demand-pod-email-security.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ProofpointPOD](../content/proofpoint-on-demand-pod-email-security-proofpointpod-14c159d7.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ProofPoint Threat Dashboard](../content/github-only-proofpoint-threat-dashboard-f8ab8b46.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [ProofpointPOD](../parsers/proofpointpod.md) | [Proofpoint On demand(POD) Email Security](../solutions/proofpoint-on-demand-pod-email-security.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

