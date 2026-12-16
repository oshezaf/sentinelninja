# SecurityRecommendation

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Reference for SecurityRecommendation table in Azure Monitor Logs.

| Attribute | Value |
|:----------|:------|
| **Category** | Security |
| **Basic Logs Eligible** | ✗ No ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✗ No |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityrecommendation) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)

## Schema (23 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityrecommendation)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| AssessedResourceId | string |  |
| Description | string |  |
| DeviceId | string |  |
| DiscoveredTimeUTC | datetime |  |
| Environment | string |  |
| FirstEvaluationDate | datetime |  |
| IsSnapshot | bool |  |
| PolicyDefinitionId | string |  |
| Properties | dynamic |  |
| ProviderName | string |  |
| RecommendationAdditionalData | dynamic |  |
| RecommendationDisplayName | string |  |
| RecommendationId | string |  |
| RecommendationName | string |  |
| RecommendationSeverity | string |  |
| RecommendationState | string |  |
| ResolvedTimeUTC | datetime |  |
| ResourceRegion | string |  |
| StatusChangeDate | datetime |  |
| TimeGenerated | datetime |  |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [SecurityRecommendation Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityrecommendation)

## Solutions (5)

This table is used by the following solutions:

- [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md)
- [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md)
- [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md)
- [NISTSP80053](../solutions/nistsp80053.md)
- [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md)

---

## Content Items Using This Table (30)

### Analytic Rules (9)

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `RecommendationState in "Healthy,Unhealthy"`

| Analytic Rule |
|:-------------|
| [Azure Security Benchmark Posture Changed](../content/azuresecuritybenchmark-azure-security-benchmark-posture-changed-0610e72f-ceaf-42d1-879e-952a1bd8d07a-131c2b8a.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `RecommendationState in "Healthy,NotApplicable,Removed,Unhealthy"`

| Analytic Rule |
|:-------------|
| [CDM_ContinuousDiagnostics&Mitigation_PostureChanged](../content/continuousdiagnostics&mitigation-cdm-continuousdiagnostics&mitigation-posturechanged-fd950af9-d9db-4879-a60a-7267cc041beb-ff19a723.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [M2131_EventLogManagementPostureChanged_EL0](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el0-1f8fcca5-47ed-409d-a8fa-d49ef821feaf-6de8bcbb.md) | `RecommendationState in "Healthy,Unhealthy"` |
| [M2131_EventLogManagementPostureChanged_EL1](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el1-036ce0a8-a1ff-4731-a078-02b3207fa4f3-889efbd3.md) | `RecommendationState in "Healthy,Unhealthy"` |
| [M2131_EventLogManagementPostureChanged_EL2](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el2-e1bb07c4-066b-4069-9b8e-f5275c592b6d-cf655906.md) | `RecommendationState in "Healthy,Unhealthy"` |
| [M2131_EventLogManagementPostureChanged_EL3](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el3-672bfd77-4542-4ef1-acf9-e006dcd70c51-555b450e.md) | `RecommendationState in "Healthy,Unhealthy"` |
| [M2131_LogRetentionLessThan1Year](../content/maturitymodelforeventlogmanagementm2131-m2131-logretentionlessthan1year-8178a514-1270-4e31-a1d9-aaafeb40122f-78766cd3.md) | `RecommendationDisplayName == "Activity log should be retained for at least one year"`<br>`RecommendationState in "Healthy,Unhealthy"` |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `RecommendationState in "Healthy,Unhealthy"`

| Analytic Rule |
|:-------------|
| [NIST SP 800-53 Posture Changed](../content/nistsp80053-nist-sp-800-53-posture-changed-dd834c97-4638-4bb3-a4e3-807e8b0580dc-3c44ad7b.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `RecommendationState in "Healthy,Unhealthy"`

| Analytic Rule |
|:-------------|
| [ZeroTrust(TIC3.0) Control Assessment Posture Change](../content/zerotrust-tic3.0-zerotrust-tic3.0-control-assessment-posture-change-4942992d-a4d3-44b0-9cf4-b5a23811d82d-bfb0cd66.md) |

### Defender Custom Detections (9)

**In solution [AzureSecurityBenchmark](../solutions/azuresecuritybenchmark.md):** `RecommendationState in "Healthy,Unhealthy"`

| Content Item |
|:-------------|
| [Azure Security Benchmark Posture Changed](../content/azuresecuritybenchmark-azure-security-benchmark-posture-changed-xdr-0610e72f-ceaf-42d1-879e-952a1bd8d07a-fb738d49.md) |

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `RecommendationState in "Healthy,NotApplicable,Removed,Unhealthy"`

| Content Item |
|:-------------|
| [CDM_ContinuousDiagnostics&Mitigation_PostureChanged](../content/continuousdiagnostics&mitigation-cdm-continuousdiagnostics&mitigation-posturechanged-xdr-fd950af9-d9db-4879-a60a-7267cc041beb-de2d5ab9.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [M2131_EventLogManagementPostureChanged_EL0](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el0-xdr-1f8fcca5-47ed-409d-a8fa-d49ef821feaf-4e96f536.md) | `RecommendationState in "Healthy,Unhealthy"` |
| [M2131_EventLogManagementPostureChanged_EL1](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el1-xdr-036ce0a8-a1ff-4731-a078-02b3207fa4f3-e5167e65.md) | `RecommendationState in "Healthy,Unhealthy"` |
| [M2131_EventLogManagementPostureChanged_EL2](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el2-xdr-e1bb07c4-066b-4069-9b8e-f5275c592b6d-aa39d9cd.md) | `RecommendationState in "Healthy,Unhealthy"` |
| [M2131_EventLogManagementPostureChanged_EL3](../content/maturitymodelforeventlogmanagementm2131-m2131-eventlogmanagementposturechanged-el3-xdr-672bfd77-4542-4ef1-acf9-e006dcd70c51-c6b69e52.md) | `RecommendationState in "Healthy,Unhealthy"` |
| [M2131_LogRetentionLessThan1Year](../content/maturitymodelforeventlogmanagementm2131-m2131-logretentionlessthan1year-xdr-8178a514-1270-4e31-a1d9-aaafeb40122f-dc719d2d.md) | `RecommendationDisplayName == "Activity log should be retained for at least one year"`<br>`RecommendationState in "Healthy,Unhealthy"` |

**In solution [NISTSP80053](../solutions/nistsp80053.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [NIST SP 800-53 Posture Changed](../content/nistsp80053-nist-sp-800-53-posture-changed-xdr-dd834c97-4638-4bb3-a4e3-807e8b0580dc-690c8e44.md) |  |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `RecommendationState in "Healthy,Unhealthy"`

| Content Item |
|:-------------|
| [ZeroTrust(TIC3.0) Control Assessment Posture Change](../content/zerotrust-tic3.0-zerotrust-tic3.0-control-assessment-posture-change-xdr-4942992d-a4d3-44b0-9cf4-b5a23811d82d-d5204209.md) |

### Hunting Queries (1)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `RecommendationState in "Healthy,NotApplicable,Removed,Unhealthy"`

| Hunting Query |
|:-------------|
| [CDM_ContinuousDiagnostics&Mitigation_Posture](../content/continuousdiagnostics&mitigation-cdm-continuousdiagnostics&mitigation-posture-e15944a8-4172-4208-a928-631e01920d9c-8130a499.md) |

### Workbooks (7)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `RecommendationDisplayName contains "access"`<br>`RecommendationDisplayName contains "account"`<br>`RecommendationDisplayName contains "admin"`<br>`RecommendationDisplayName contains "agent"`<br>`RecommendationDisplayName contains "aks"`<br>`RecommendationDisplayName contains "audit"`<br>`RecommendationDisplayName contains "auth"`<br>`RecommendationDisplayName contains "back"`<br>`RecommendationDisplayName contains "bound"`<br>`RecommendationDisplayName contains "cert"`<br>`RecommendationDisplayName contains "cmk"`<br>`RecommendationDisplayName contains "collect"`<br>`RecommendationDisplayName contains "contain"`<br>`RecommendationDisplayName contains "data"`<br>`RecommendationDisplayName contains "detect"`<br>`RecommendationDisplayName contains "edr"`<br>`RecommendationDisplayName contains "endpoint"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "event"`<br>`RecommendationDisplayName contains "firewall"`<br>`RecommendationDisplayName contains "gateway"`<br>`RecommendationDisplayName contains "http"`<br>`RecommendationDisplayName contains "identity"`<br>`RecommendationDisplayName contains "incident"`<br>`RecommendationDisplayName contains "internet"`<br>`RecommendationDisplayName contains "intrusion"`<br>`RecommendationDisplayName contains "just"`<br>`RecommendationDisplayName contains "key"`<br>`RecommendationDisplayName contains "kube"`<br>`RecommendationDisplayName contains "malware"`<br>`RecommendationDisplayName contains "network"`<br>`RecommendationDisplayName contains "port"`<br>`RecommendationDisplayName contains "priv"`<br>`RecommendationDisplayName contains "privacy"`<br>`RecommendationDisplayName contains "protection"`<br>`RecommendationDisplayName contains "proxy"`<br>`RecommendationDisplayName contains "root"`<br>`RecommendationDisplayName contains "sql"`<br>`RecommendationDisplayName contains "storage"`<br>`RecommendationDisplayName contains "subnet"`<br>`RecommendationDisplayName contains "supply"`<br>`RecommendationDisplayName contains "tls"`<br>`RecommendationDisplayName contains "token"`<br>`RecommendationDisplayName contains "traffic"`<br>`RecommendationDisplayName contains "trust"`<br>`RecommendationDisplayName contains "url"`<br>`RecommendationDisplayName contains "user"`<br>`RecommendationDisplayName contains "web"`

| Workbook |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-d91b4b8c.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `RecommendationDisplayName contains "AWS"`<br>`RecommendationDisplayName contains "Amazon"`<br>`RecommendationDisplayName contains "certificate"`<br>`RecommendationDisplayName contains "container"`<br>`RecommendationDisplayName contains "database"`<br>`RecommendationDisplayName contains "encrypt"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "exploit"`<br>`RecommendationDisplayName contains "key"`<br>`RecommendationDisplayName contains "kube"`<br>`RecommendationDisplayName contains "pod"`<br>`RecommendationDisplayName contains "sql"`<br>`RecommendationDisplayName contains "vault"`<br>`RecommendationDisplayName contains "virus"`<br>`RecommendationDisplayName contains "vuln"`<br>`RecommendationDisplayName has "GCP"`<br>`RecommendationDisplayName has "Google"`<br>`RecommendationState in "Healthy,NotApplicable,Removed,Unhealthy"`

| Workbook |
|:-------------|
| [MaturityModelForEventLogManagement_M2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagement-m2131-12ca6fed.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `RecommendationDisplayName contains "TPM"`<br>`RecommendationState in "Healthy,Unhealthy"`

| Workbook |
|:-------------|
| [NISTSP80053](../content/nistsp80053-nistsp80053-1f654213.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `RecommendationDisplayName contains "JIT"`<br>`RecommendationDisplayName contains "Just"`<br>`RecommendationDisplayName contains "VPC"`<br>`RecommendationDisplayName contains "Web Application Firewall"`<br>`RecommendationDisplayName contains "account"`<br>`RecommendationDisplayName contains "adaptive"`<br>`RecommendationDisplayName contains "admin"`<br>`RecommendationDisplayName contains "application gateway"`<br>`RecommendationDisplayName contains "audit"`<br>`RecommendationDisplayName contains "authentication"`<br>`RecommendationDisplayName contains "authorized"`<br>`RecommendationDisplayName contains "automation"`<br>`RecommendationDisplayName contains "back"`<br>`RecommendationDisplayName contains "balance"`<br>`RecommendationDisplayName contains "cert"`<br>`RecommendationDisplayName contains "certificate"`<br>`RecommendationDisplayName contains "config"`<br>`RecommendationDisplayName contains "deception"`<br>`RecommendationDisplayName contains "defender"`<br>`RecommendationDisplayName contains "denial"`<br>`RecommendationDisplayName contains "disaster"`<br>`RecommendationDisplayName contains "dns"`<br>`RecommendationDisplayName contains "encrypt"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "express"`<br>`RecommendationDisplayName contains "firewall"`<br>`RecommendationDisplayName contains "geo"`<br>`RecommendationDisplayName contains "guest"`<br>`RecommendationDisplayName contains "honey"`<br>`RecommendationDisplayName contains "identity"`<br>`RecommendationDisplayName contains "java"`<br>`RecommendationDisplayName contains "load"`<br>`RecommendationDisplayName contains "log"`<br>`RecommendationDisplayName contains "logic"`<br>`RecommendationDisplayName contains "malware"`<br>`RecommendationDisplayName contains "network access"`<br>`RecommendationDisplayName contains "network gateway"`<br>`RecommendationDisplayName contains "network security group"`<br>`RecommendationDisplayName contains "notification"`<br>`RecommendationDisplayName contains "password"`<br>`RecommendationDisplayName contains "patch"`<br>`RecommendationDisplayName contains "playbook"`<br>`RecommendationDisplayName contains "private"`<br>`RecommendationDisplayName contains "privilege"`<br>`RecommendationDisplayName contains "protected by Azure Firewall"`<br>`RecommendationDisplayName contains "proxy"`<br>`RecommendationDisplayName contains "recover"`<br>`RecommendationDisplayName contains "redundant"`<br>`RecommendationDisplayName contains "region"`<br>`RecommendationDisplayName contains "safe"`<br>`RecommendationDisplayName contains "scale"`<br>`RecommendationDisplayName contains "security group"`<br>`RecommendationDisplayName contains "segment"`<br>`RecommendationDisplayName contains "shared"`<br>`RecommendationDisplayName contains "subnet"`<br>`RecommendationDisplayName contains "update"`<br>`RecommendationDisplayName contains "upgrade"`<br>`RecommendationDisplayName contains "version"`<br>`RecommendationDisplayName contains "vpn"`<br>`RecommendationDisplayName contains "vuln"`<br>`RecommendationDisplayName contains "watcher"`<br>`RecommendationDisplayName contains "web apps"`<br>`RecommendationState in "Healthy,Unhealthy"`

| Workbook |
|:-------------|
| [ZeroTrustTIC3](../content/zerotrust-tic3.0-zerotrusttic3-75b06a8b.md) |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [ASC Compliance and Protection](../content/github-only-asc-compliance-and-protection-5bbbcf96.md) | `RecommendationState contains "unhealthy"` |
| [DoD Zero Trust Strategy Workbook](../content/github-only-dod-zero-trust-strategy-workbook-d2fa4719.md) | `RecommendationName == "File integrity monitoring should be enabled on machines"` |
| [Zero Trust Strategy Workbook](../content/github-only-zero-trust-strategy-workbook-ea5dac67.md) | `RecommendationName == "File integrity monitoring should be enabled on machines"` |

### Defender Workbooks (4)

**In solution [ContinuousDiagnostics&Mitigation](../solutions/continuousdiagnostics&mitigation.md):** `RecommendationDisplayName contains "access"`<br>`RecommendationDisplayName contains "account"`<br>`RecommendationDisplayName contains "admin"`<br>`RecommendationDisplayName contains "agent"`<br>`RecommendationDisplayName contains "aks"`<br>`RecommendationDisplayName contains "audit"`<br>`RecommendationDisplayName contains "auth"`<br>`RecommendationDisplayName contains "back"`<br>`RecommendationDisplayName contains "bound"`<br>`RecommendationDisplayName contains "cert"`<br>`RecommendationDisplayName contains "cmk"`<br>`RecommendationDisplayName contains "collect"`<br>`RecommendationDisplayName contains "contain"`<br>`RecommendationDisplayName contains "data"`<br>`RecommendationDisplayName contains "detect"`<br>`RecommendationDisplayName contains "edr"`<br>`RecommendationDisplayName contains "endpoint"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "event"`<br>`RecommendationDisplayName contains "firewall"`<br>`RecommendationDisplayName contains "gateway"`<br>`RecommendationDisplayName contains "http"`<br>`RecommendationDisplayName contains "identity"`<br>`RecommendationDisplayName contains "incident"`<br>`RecommendationDisplayName contains "internet"`<br>`RecommendationDisplayName contains "intrusion"`<br>`RecommendationDisplayName contains "just"`<br>`RecommendationDisplayName contains "key"`<br>`RecommendationDisplayName contains "kube"`<br>`RecommendationDisplayName contains "malware"`<br>`RecommendationDisplayName contains "network"`<br>`RecommendationDisplayName contains "port"`<br>`RecommendationDisplayName contains "priv"`<br>`RecommendationDisplayName contains "privacy"`<br>`RecommendationDisplayName contains "protection"`<br>`RecommendationDisplayName contains "proxy"`<br>`RecommendationDisplayName contains "root"`<br>`RecommendationDisplayName contains "sql"`<br>`RecommendationDisplayName contains "storage"`<br>`RecommendationDisplayName contains "subnet"`<br>`RecommendationDisplayName contains "supply"`<br>`RecommendationDisplayName contains "tls"`<br>`RecommendationDisplayName contains "token"`<br>`RecommendationDisplayName contains "traffic"`<br>`RecommendationDisplayName contains "trust"`<br>`RecommendationDisplayName contains "url"`<br>`RecommendationDisplayName contains "user"`<br>`RecommendationDisplayName contains "web"`

| Content Item |
|:-------------|
| [ContinuousDiagnostics&Mitigation](../content/continuousdiagnostics&mitigation-continuousdiagnostics&mitigation-c6fec8fb-3c6f-5ddd-8e1e-0c535c6bae61-d75e41a1.md) |

**In solution [MaturityModelForEventLogManagementM2131](../solutions/maturitymodelforeventlogmanagementm2131.md):** `RecommendationDisplayName contains "AWS"`<br>`RecommendationDisplayName contains "Amazon"`<br>`RecommendationDisplayName contains "certificate"`<br>`RecommendationDisplayName contains "container"`<br>`RecommendationDisplayName contains "database"`<br>`RecommendationDisplayName contains "encrypt"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "exploit"`<br>`RecommendationDisplayName contains "key"`<br>`RecommendationDisplayName contains "kube"`<br>`RecommendationDisplayName contains "pod"`<br>`RecommendationDisplayName contains "sql"`<br>`RecommendationDisplayName contains "vault"`<br>`RecommendationDisplayName contains "virus"`<br>`RecommendationDisplayName contains "vuln"`<br>`RecommendationDisplayName has "GCP"`<br>`RecommendationDisplayName has "Google"`<br>`RecommendationState in "Healthy,NotApplicable,Removed,Unhealthy"`

| Content Item |
|:-------------|
| [MaturityModelForEventLogManagementM2131](../content/maturitymodelforeventlogmanagementm2131-maturitymodelforeventlogmanagementm2131-47996c4d-fc07-5638-b5f4-1ccf9d1e0bc7-bb3f1ffe.md) |

**In solution [NISTSP80053](../solutions/nistsp80053.md):** `RecommendationDisplayName contains "TPM"`<br>`RecommendationState in "Healthy,Unhealthy"`

| Content Item |
|:-------------|
| [NISTSP80053workbook](../content/nistsp80053-nistsp80053workbook-a0d4583c-fb1a-554d-b2af-aabb27026f3a-46dc087a.md) |

**In solution [ZeroTrust(TIC3.0)](../solutions/zerotrust-tic3.0.md):** `RecommendationDisplayName contains "JIT"`<br>`RecommendationDisplayName contains "Just"`<br>`RecommendationDisplayName contains "VPC"`<br>`RecommendationDisplayName contains "Web Application Firewall"`<br>`RecommendationDisplayName contains "account"`<br>`RecommendationDisplayName contains "adaptive"`<br>`RecommendationDisplayName contains "admin"`<br>`RecommendationDisplayName contains "application gateway"`<br>`RecommendationDisplayName contains "audit"`<br>`RecommendationDisplayName contains "authentication"`<br>`RecommendationDisplayName contains "authorized"`<br>`RecommendationDisplayName contains "automation"`<br>`RecommendationDisplayName contains "back"`<br>`RecommendationDisplayName contains "balance"`<br>`RecommendationDisplayName contains "cert"`<br>`RecommendationDisplayName contains "certificate"`<br>`RecommendationDisplayName contains "config"`<br>`RecommendationDisplayName contains "deception"`<br>`RecommendationDisplayName contains "defender"`<br>`RecommendationDisplayName contains "denial"`<br>`RecommendationDisplayName contains "disaster"`<br>`RecommendationDisplayName contains "dns"`<br>`RecommendationDisplayName contains "encrypt"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "express"`<br>`RecommendationDisplayName contains "firewall"`<br>`RecommendationDisplayName contains "geo"`<br>`RecommendationDisplayName contains "guest"`<br>`RecommendationDisplayName contains "honey"`<br>`RecommendationDisplayName contains "identity"`<br>`RecommendationDisplayName contains "java"`<br>`RecommendationDisplayName contains "load"`<br>`RecommendationDisplayName contains "log"`<br>`RecommendationDisplayName contains "logic"`<br>`RecommendationDisplayName contains "malware"`<br>`RecommendationDisplayName contains "network access"`<br>`RecommendationDisplayName contains "network gateway"`<br>`RecommendationDisplayName contains "network security group"`<br>`RecommendationDisplayName contains "notification"`<br>`RecommendationDisplayName contains "password"`<br>`RecommendationDisplayName contains "patch"`<br>`RecommendationDisplayName contains "playbook"`<br>`RecommendationDisplayName contains "private"`<br>`RecommendationDisplayName contains "privilege"`<br>`RecommendationDisplayName contains "protected by Azure Firewall"`<br>`RecommendationDisplayName contains "proxy"`<br>`RecommendationDisplayName contains "recover"`<br>`RecommendationDisplayName contains "redundant"`<br>`RecommendationDisplayName contains "region"`<br>`RecommendationDisplayName contains "safe"`<br>`RecommendationDisplayName contains "scale"`<br>`RecommendationDisplayName contains "security group"`<br>`RecommendationDisplayName contains "segment"`<br>`RecommendationDisplayName contains "shared"`<br>`RecommendationDisplayName contains "subnet"`<br>`RecommendationDisplayName contains "update"`<br>`RecommendationDisplayName contains "upgrade"`<br>`RecommendationDisplayName contains "version"`<br>`RecommendationDisplayName contains "vpn"`<br>`RecommendationDisplayName contains "vuln"`<br>`RecommendationDisplayName contains "watcher"`<br>`RecommendationDisplayName contains "web apps"`<br>`RecommendationState in "Healthy,Unhealthy"`

| Content Item |
|:-------------|
| [ZeroTrust(TIC3.0)](../content/zerotrust-tic3.0-zerotrust-tic3.0-313611b8-81a8-501b-b263-48d117d4259f-cae96189.md) |

## Selection Criteria Summary (9 criteria, 29 total references)

References by type: 0 connectors, 29 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `RecommendationState in "Healthy,Unhealthy"` | - | 13 | - | - | **13** |
| `RecommendationState in "Healthy,NotApplicable,Removed,Unhealthy"` | - | 3 | - | - | **3** |
| `RecommendationDisplayName == "Activity log should be retained for at least one year"`<br>`RecommendationState in "Healthy,Unhealthy"` | - | 2 | - | - | **2** |
| `RecommendationDisplayName contains "access"`<br>`RecommendationDisplayName contains "account"`<br>`RecommendationDisplayName contains "admin"`<br>`RecommendationDisplayName contains "agent"`<br>`RecommendationDisplayName contains "aks"`<br>`RecommendationDisplayName contains "audit"`<br>`RecommendationDisplayName contains "auth"`<br>`RecommendationDisplayName contains "back"`<br>`RecommendationDisplayName contains "bound"`<br>`RecommendationDisplayName contains "cert"`<br>`RecommendationDisplayName contains "cmk"`<br>`RecommendationDisplayName contains "collect"`<br>`RecommendationDisplayName contains "contain"`<br>`RecommendationDisplayName contains "data"`<br>`RecommendationDisplayName contains "detect"`<br>`RecommendationDisplayName contains "edr"`<br>`RecommendationDisplayName contains "endpoint"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "event"`<br>`RecommendationDisplayName contains "firewall"`<br>`RecommendationDisplayName contains "gateway"`<br>`RecommendationDisplayName contains "http"`<br>`RecommendationDisplayName contains "identity"`<br>`RecommendationDisplayName contains "incident"`<br>`RecommendationDisplayName contains "internet"`<br>`RecommendationDisplayName contains "intrusion"`<br>`RecommendationDisplayName contains "just"`<br>`RecommendationDisplayName contains "key"`<br>`RecommendationDisplayName contains "kube"`<br>`RecommendationDisplayName contains "malware"`<br>`RecommendationDisplayName contains "network"`<br>`RecommendationDisplayName contains "port"`<br>`RecommendationDisplayName contains "priv"`<br>`RecommendationDisplayName contains "privacy"`<br>`RecommendationDisplayName contains "protection"`<br>`RecommendationDisplayName contains "proxy"`<br>`RecommendationDisplayName contains "root"`<br>`RecommendationDisplayName contains "sql"`<br>`RecommendationDisplayName contains "storage"`<br>`RecommendationDisplayName contains "subnet"`<br>`RecommendationDisplayName contains "supply"`<br>`RecommendationDisplayName contains "tls"`<br>`RecommendationDisplayName contains "token"`<br>`RecommendationDisplayName contains "traffic"`<br>`RecommendationDisplayName contains "trust"`<br>`RecommendationDisplayName contains "url"`<br>`RecommendationDisplayName contains "user"`<br>`RecommendationDisplayName contains "web"` | - | 2 | - | - | **2** |
| `RecommendationDisplayName contains "AWS"`<br>`RecommendationDisplayName contains "Amazon"`<br>`RecommendationDisplayName contains "certificate"`<br>`RecommendationDisplayName contains "container"`<br>`RecommendationDisplayName contains "database"`<br>`RecommendationDisplayName contains "encrypt"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "exploit"`<br>`RecommendationDisplayName contains "key"`<br>`RecommendationDisplayName contains "kube"`<br>`RecommendationDisplayName contains "pod"`<br>`RecommendationDisplayName contains "sql"`<br>`RecommendationDisplayName contains "vault"`<br>`RecommendationDisplayName contains "virus"`<br>`RecommendationDisplayName contains "vuln"`<br>`RecommendationDisplayName has "GCP"`<br>`RecommendationDisplayName has "Google"`<br>`RecommendationState in "Healthy,NotApplicable,Removed,Unhealthy"` | - | 2 | - | - | **2** |
| `RecommendationDisplayName contains "TPM"`<br>`RecommendationState in "Healthy,Unhealthy"` | - | 2 | - | - | **2** |
| `RecommendationDisplayName contains "JIT"`<br>`RecommendationDisplayName contains "Just"`<br>`RecommendationDisplayName contains "VPC"`<br>`RecommendationDisplayName contains "Web Application Firewall"`<br>`RecommendationDisplayName contains "account"`<br>`RecommendationDisplayName contains "adaptive"`<br>`RecommendationDisplayName contains "admin"`<br>`RecommendationDisplayName contains "application gateway"`<br>`RecommendationDisplayName contains "audit"`<br>`RecommendationDisplayName contains "authentication"`<br>`RecommendationDisplayName contains "authorized"`<br>`RecommendationDisplayName contains "automation"`<br>`RecommendationDisplayName contains "back"`<br>`RecommendationDisplayName contains "balance"`<br>`RecommendationDisplayName contains "cert"`<br>`RecommendationDisplayName contains "certificate"`<br>`RecommendationDisplayName contains "config"`<br>`RecommendationDisplayName contains "deception"`<br>`RecommendationDisplayName contains "defender"`<br>`RecommendationDisplayName contains "denial"`<br>`RecommendationDisplayName contains "disaster"`<br>`RecommendationDisplayName contains "dns"`<br>`RecommendationDisplayName contains "encrypt"`<br>`RecommendationDisplayName contains "endpoint protection"`<br>`RecommendationDisplayName contains "express"`<br>`RecommendationDisplayName contains "firewall"`<br>`RecommendationDisplayName contains "geo"`<br>`RecommendationDisplayName contains "guest"`<br>`RecommendationDisplayName contains "honey"`<br>`RecommendationDisplayName contains "identity"`<br>`RecommendationDisplayName contains "java"`<br>`RecommendationDisplayName contains "load"`<br>`RecommendationDisplayName contains "log"`<br>`RecommendationDisplayName contains "logic"`<br>`RecommendationDisplayName contains "malware"`<br>`RecommendationDisplayName contains "network access"`<br>`RecommendationDisplayName contains "network gateway"`<br>`RecommendationDisplayName contains "network security group"`<br>`RecommendationDisplayName contains "notification"`<br>`RecommendationDisplayName contains "password"`<br>`RecommendationDisplayName contains "patch"`<br>`RecommendationDisplayName contains "playbook"`<br>`RecommendationDisplayName contains "private"`<br>`RecommendationDisplayName contains "privilege"`<br>`RecommendationDisplayName contains "protected by Azure Firewall"`<br>`RecommendationDisplayName contains "proxy"`<br>`RecommendationDisplayName contains "recover"`<br>`RecommendationDisplayName contains "redundant"`<br>`RecommendationDisplayName contains "region"`<br>`RecommendationDisplayName contains "safe"`<br>`RecommendationDisplayName contains "scale"`<br>`RecommendationDisplayName contains "security group"`<br>`RecommendationDisplayName contains "segment"`<br>`RecommendationDisplayName contains "shared"`<br>`RecommendationDisplayName contains "subnet"`<br>`RecommendationDisplayName contains "update"`<br>`RecommendationDisplayName contains "upgrade"`<br>`RecommendationDisplayName contains "version"`<br>`RecommendationDisplayName contains "vpn"`<br>`RecommendationDisplayName contains "vuln"`<br>`RecommendationDisplayName contains "watcher"`<br>`RecommendationDisplayName contains "web apps"`<br>`RecommendationState in "Healthy,Unhealthy"` | - | 2 | - | - | **2** |
| `RecommendationName == "File integrity monitoring should be enabled on machines"` | - | 2 | - | - | **2** |
| `RecommendationState contains "unhealthy"` | - | 1 | - | - | **1** |
| **Total** | **0** | **29** | **0** | **0** | **29** |

### RecommendationDisplayName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `contains endpoint protection` | - | 6 | - | - | **6** |
| `contains account` | - | 4 | - | - | **4** |
| `contains admin` | - | 4 | - | - | **4** |
| `contains audit` | - | 4 | - | - | **4** |
| `contains back` | - | 4 | - | - | **4** |
| `contains cert` | - | 4 | - | - | **4** |
| `contains firewall` | - | 4 | - | - | **4** |
| `contains identity` | - | 4 | - | - | **4** |
| `contains key` | - | 4 | - | - | **4** |
| `contains kube` | - | 4 | - | - | **4** |
| `contains malware` | - | 4 | - | - | **4** |
| `contains proxy` | - | 4 | - | - | **4** |
| `contains sql` | - | 4 | - | - | **4** |
| `contains subnet` | - | 4 | - | - | **4** |
| `contains certificate` | - | 4 | - | - | **4** |
| `contains encrypt` | - | 4 | - | - | **4** |
| `contains vuln` | - | 4 | - | - | **4** |
| `Activity log should be retained for at least one year` | - | 2 | - | - | **2** |
| `contains access` | - | 2 | - | - | **2** |
| `contains agent` | - | 2 | - | - | **2** |
| `contains aks` | - | 2 | - | - | **2** |
| `contains auth` | - | 2 | - | - | **2** |
| `contains bound` | - | 2 | - | - | **2** |
| `contains cmk` | - | 2 | - | - | **2** |
| `contains collect` | - | 2 | - | - | **2** |
| `contains contain` | - | 2 | - | - | **2** |
| `contains data` | - | 2 | - | - | **2** |
| `contains detect` | - | 2 | - | - | **2** |
| `contains edr` | - | 2 | - | - | **2** |
| `contains endpoint` | - | 2 | - | - | **2** |
| `contains event` | - | 2 | - | - | **2** |
| `contains gateway` | - | 2 | - | - | **2** |
| `contains http` | - | 2 | - | - | **2** |
| `contains incident` | - | 2 | - | - | **2** |
| `contains internet` | - | 2 | - | - | **2** |
| `contains intrusion` | - | 2 | - | - | **2** |
| `contains just` | - | 2 | - | - | **2** |
| `contains network` | - | 2 | - | - | **2** |
| `contains port` | - | 2 | - | - | **2** |
| `contains priv` | - | 2 | - | - | **2** |
| `contains privacy` | - | 2 | - | - | **2** |
| `contains protection` | - | 2 | - | - | **2** |
| `contains root` | - | 2 | - | - | **2** |
| `contains storage` | - | 2 | - | - | **2** |
| `contains supply` | - | 2 | - | - | **2** |
| `contains tls` | - | 2 | - | - | **2** |
| `contains token` | - | 2 | - | - | **2** |
| `contains traffic` | - | 2 | - | - | **2** |
| `contains trust` | - | 2 | - | - | **2** |
| `contains url` | - | 2 | - | - | **2** |
| `contains user` | - | 2 | - | - | **2** |
| `contains web` | - | 2 | - | - | **2** |
| `contains AWS` | - | 2 | - | - | **2** |
| `contains Amazon` | - | 2 | - | - | **2** |
| `contains container` | - | 2 | - | - | **2** |
| `contains database` | - | 2 | - | - | **2** |
| `contains exploit` | - | 2 | - | - | **2** |
| `contains pod` | - | 2 | - | - | **2** |
| `contains vault` | - | 2 | - | - | **2** |
| `contains virus` | - | 2 | - | - | **2** |
| `has GCP` | - | 2 | - | - | **2** |
| `has Google` | - | 2 | - | - | **2** |
| `contains TPM` | - | 2 | - | - | **2** |
| `contains JIT` | - | 2 | - | - | **2** |
| `contains Just` | - | 2 | - | - | **2** |
| `contains VPC` | - | 2 | - | - | **2** |
| `contains Web Application Firewall` | - | 2 | - | - | **2** |
| `contains adaptive` | - | 2 | - | - | **2** |
| `contains application gateway` | - | 2 | - | - | **2** |
| `contains authentication` | - | 2 | - | - | **2** |
| `contains authorized` | - | 2 | - | - | **2** |
| `contains automation` | - | 2 | - | - | **2** |
| `contains balance` | - | 2 | - | - | **2** |
| `contains config` | - | 2 | - | - | **2** |
| `contains deception` | - | 2 | - | - | **2** |
| `contains defender` | - | 2 | - | - | **2** |
| `contains denial` | - | 2 | - | - | **2** |
| `contains disaster` | - | 2 | - | - | **2** |
| `contains dns` | - | 2 | - | - | **2** |
| `contains express` | - | 2 | - | - | **2** |
| `contains geo` | - | 2 | - | - | **2** |
| `contains guest` | - | 2 | - | - | **2** |
| `contains honey` | - | 2 | - | - | **2** |
| `contains java` | - | 2 | - | - | **2** |
| `contains load` | - | 2 | - | - | **2** |
| `contains log` | - | 2 | - | - | **2** |
| `contains logic` | - | 2 | - | - | **2** |
| `contains network access` | - | 2 | - | - | **2** |
| `contains network gateway` | - | 2 | - | - | **2** |
| `contains network security group` | - | 2 | - | - | **2** |
| `contains notification` | - | 2 | - | - | **2** |
| `contains password` | - | 2 | - | - | **2** |
| `contains patch` | - | 2 | - | - | **2** |
| `contains playbook` | - | 2 | - | - | **2** |
| `contains private` | - | 2 | - | - | **2** |
| `contains privilege` | - | 2 | - | - | **2** |
| `contains protected by Azure Firewall` | - | 2 | - | - | **2** |
| `contains recover` | - | 2 | - | - | **2** |
| `contains redundant` | - | 2 | - | - | **2** |
| `contains region` | - | 2 | - | - | **2** |
| `contains safe` | - | 2 | - | - | **2** |
| `contains scale` | - | 2 | - | - | **2** |
| `contains security group` | - | 2 | - | - | **2** |
| `contains segment` | - | 2 | - | - | **2** |
| `contains shared` | - | 2 | - | - | **2** |
| `contains update` | - | 2 | - | - | **2** |
| `contains upgrade` | - | 2 | - | - | **2** |
| `contains version` | - | 2 | - | - | **2** |
| `contains vpn` | - | 2 | - | - | **2** |
| `contains watcher` | - | 2 | - | - | **2** |
| `contains web apps` | - | 2 | - | - | **2** |

### RecommendationName

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `File integrity monitoring should be enabled on machines` | - | 2 | - | - | **2** |

### RecommendationState

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Healthy` | - | 24 | - | - | **24** |
| `Unhealthy` | - | 24 | - | - | **24** |
| `NotApplicable` | - | 5 | - | - | **5** |
| `Removed` | - | 5 | - | - | **5** |
| `contains unhealthy` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

