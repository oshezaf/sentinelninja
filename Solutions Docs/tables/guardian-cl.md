# Guardian_CL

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
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (22 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/Guardian_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| Action_Taken_s | string |
| App_s | string |
| Computer | string |
| Input_Output_s | string |
| ManagementGroupName | string |
| MG | string |
| Mode_s | string |
| Policy_Violated_Control_Feature_s | string |
| Policy_Violated_Description_s | string |
| Policy_Violated_Theme_s | string |
| Policy_Violated_Threshold_Setting_s | string |
| Query_s | string |
| RawData | string |
| Severity_s | string |
| SourceIP_s | string |
| SourceSystem | string |
| Target_LLM_s | string |
| TenantId | string |
| TimeGenerated | datetime |
| timestamp_s | string |
| Type | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [AIShield AI Security Monitoring](../solutions/aishield-ai-security-monitoring.md)

---

## Content Items Using This Table (29)

### Analytic Rules (29)

**In solution [AIShield AI Security Monitoring](../solutions/aishield-ai-security-monitoring.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Guardian- Additional check JSON Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-additional-check-json-policy-violation-detection-9ff28525-3c6f-47ba-806b-ffd913406989-011e6a7c.md) |  |
| [Guardian- BII Detection Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-bii-detection-policy-violation-detection-e7493b80-88d0-44fb-b11d-40a0467cc497-e3e2a3d5.md) |  |
| [Guardian- Ban Topic Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-ban-topic-policy-violation-detection-97a76b2d-02ea-4ae5-b0c4-79e834036481-104a0831.md) |  |
| [Guardian- Block Competitor Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-block-competitor-policy-violation-detection-e5d9eea1-3250-49ba-9e39-b5678ec7496b-e1edacf9.md) |  |
| [Guardian- Blocks specific strings of text Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-blocks-specific-strings-of-text-policy-violation-detection-9c63e0b5-bb83-4873-947a-4385386a6c21-371a7657.md) |  |
| [Guardian- Code Detection Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-code-detection-policy-violation-detection-90f50a0b-6903-4ddc-adcc-c13ebb77ffa7-f743a096.md) |  |
| [Guardian- Content Access Control Allowed List Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-content-access-control-allowed-list-policy-violation-detection-aa88a190-d4d8-4f32-b533-3aa097c9ce3d-5b8b9ecf.md) |  |
| [Guardian- Content Access Control Blocked List Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-content-access-control-blocked-list-policy-violation-detection-4c7f0b49-d972-4d26-81ab-36cbe43ac437-a8b329fe.md) |  |
| [Guardian- Content Safety Profanity Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-content-safety-profanity-policy-violation-detection-de3ce72f-7826-4be1-ab1a-87a8299c54f6-c8e6928d.md) |  |
| [Guardian- Content Safety Toxicity Policy Violation Detection.](../content/aishield-ai-security-monitoring-guardian-content-safety-toxicity-policy-violation-detection.-378e5160-70cf-4f1a-b3c8-3bc2f0c884ad-8981f405.md) |  |
| [Guardian- Gender Bias Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-gender-bias-policy-violation-detection-cae24b9e-a614-4213-b382-00698e89b037-0a78cf3b.md) |  |
| [Guardian- Input Output Relevance Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-input-output-relevance-policy-violation-detection-76fd5899-0dd1-4336-9519-3c2c0d5d6ecb-b61cfb73.md) |  |
| [Guardian- Input Rate Limiter Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-input-rate-limiter-policy-violation-detection-5d736bd5-b8ff-493c-bfbb-19674903fced-87897e06.md) |  |
| [Guardian- Invisible Text Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-invisible-text-policy-violation-detection-1e31a465-e25d-4810-881b-8a79e0de9379-bb7788cb.md) |  |
| [Guardian- Language Detection Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-language-detection-policy-violation-detection-e65938c4-1379-4f7a-bd22-78f670a239c3-86a2df40.md) |  |
| [Guardian- Malicious URL Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-malicious-url-policy-violation-detection-8644d9e0-b810-4b55-889b-b8a9b3795b5d-9374d2f4.md) |  |
| [Guardian- No LLM Output Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-no-llm-output-policy-violation-detection-c0598d69-221e-4235-a1e4-bfd57ada8ce5-69cb46c5.md) |  |
| [Guardian- Not Safe For Work Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-not-safe-for-work-policy-violation-detection-f472bd5e-ffb3-4c8e-8abd-97aaa8ebcdff-1f391307.md) |  |
| [Guardian- Privacy Protection PII Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-privacy-protection-pii-policy-violation-detection-d5065600-617b-4a16-b58a-4a46da9c1afd-5db3f04e.md) |  |
| [Guardian- Racial Bias Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-racial-bias-policy-violation-detection-46103101-43d9-4c09-b8c8-898dcafe73c0-f589089e.md) |  |
| [Guardian- Regex Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-regex-policy-violation-detection-d9ad323f-6115-4f19-9e81-feabceeb6730-a928450e.md) |  |
| [Guardian- Same Input/Output Language Detection Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-same-input-output-language-detection-policy-violation-detection-b2841802-c53c-4667-be8a-9ea8771c944a-d3098709.md) |  |
| [Guardian- Secrets Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-secrets-policy-violation-detection-1cd8baa8-b8b4-436e-9f3f-4328f52a8e14-1884c973.md) |  |
| [Guardian- Security Integrity Checks Prompt Injection Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-security-integrity-checks-prompt-injection-policy-violation-det-d6b3372a-0fc4-40ec-9630-b96efb527fba-c6ebe3c3.md) |  |
| [Guardian- Sentiment Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-sentiment-policy-violation-detection-24538989-9dea-4cc7-aa78-0969ca116051-487d5484.md) |  |
| [Guardian- Special PII Detection Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-special-pii-detection-policy-violation-detection-7e37bf0f-1a10-4a71-8207-19615ee75894-3db25753.md) |  |
| [Guardian- Token Limit Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-token-limit-policy-violation-detection-b7798389-6823-4af0-94e6-6135c4f8264e-2264ccae.md) |  |
| [Guardian- URL Detection Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-url-detection-policy-violation-detection-de6f4636-a51a-411d-95d8-4f9099865990-b6cfa7c6.md) |  |
| [Guardian- URL Reachability Policy Violation Detection](../content/aishield-ai-security-monitoring-guardian-url-reachability-policy-violation-detection-93a56919-105a-4ffe-9a8c-4ef6d0b101ac-cb95565e.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [Guardian](../parsers/guardian.md) | [AIShield AI Security Monitoring](../solutions/aishield-ai-security-monitoring.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

