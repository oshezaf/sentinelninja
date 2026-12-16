# CiscoSecureEndpointEventsV2_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (196 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/CiscoSecureEndpointEventsV2_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ItemId | string |
| BpDataAudit | bool |
| BpDataDemo | bool |
| BpDataDetailsActions | string |
| BpDataDetailsEngEpoch | real |
| BpDataDetailsEngVer | string |
| BpDataDetailsMatchedActivityEvents | string |
| BpDataDetailsMatchedActivityLimited | bool |
| BpDataDetailsMatchedActivityMatched | real |
| BpDataDetailsSchema | string |
| BpDataDetailsSchemaEpoch | real |
| BpDataDetailsSigId | real |
| BpDataDetailsSigRev | real |
| BpDataDetailsSigSetVersion | real |
| BpDataDetection | string |
| BpDataDeviceAgentList | string |
| BpDataDeviceHostname | string |
| BpDataDeviceHwInfoBiosManufacturer | string |
| BpDataDeviceHwInfoBiosVer | string |
| BpDataDeviceHwInfoCpuBits | real |
| BpDataDeviceHwInfoCpuType | string |
| BpDataDeviceHwInfoSerialNumber | string |
| BpDataDeviceHwInfoUuid | string |
| BpDataDeviceHwInfoVendorName | string |
| BpDataDeviceNetworkInterfaces | string |
| BpDataDeviceOsBuild | string |
| BpDataDeviceOsEdition | string |
| BpDataDeviceOsMachineUuid | string |
| BpDataDeviceOsName | string |
| BpDataDeviceOsTypeId | real |
| BpDataDeviceOsVersion | string |
| BpDataDeviceTypeId | real |
| BpDataEcx | string |
| BpDataEndTs | real |
| BpDataEngine | string |
| BpDataErrorCode | real |
| BpDataErrorSource | string |
| BpDataId | string |
| BpDataName | string |
| BpDataNormalizedName | string |
| BpDataNormalizedObservablesAll | string |
| BpDataNormalizedObservablesFileName | string |
| BpDataNormalizedObservablesFilePath | string |
| BpDataNormalizedSeverityId | real |
| BpDataObservablesFile | string |
| BpDataPackageManagerCurrentVersion | real |
| BpDataPackageManagerPendingVersion | real |
| BpDataPackageManagerSerialNumber | real |
| BpDataPackageName | string |
| BpDataPackageUri | string |
| BpDataRemediated | bool |
| BpDataSeverity | string |
| BpDataSilent | bool |
| BpDataStartTs | real |
| BpDataSts | real |
| BpDataTactics | string |
| BpDataTechniques | string |
| BpDataType | string |
| CloudIocDescription | string |
| CloudIocShortDescription | string |
| CommandLineArguments | string |
| ComputerActive | bool |
| ComputerConnectorGuid | string |
| ComputerExternalIp | string |
| ComputerHostname | string |
| ComputerLinksComputer | string |
| ComputerLinksGroup | string |
| ComputerLinksTrajectory | string |
| ComputerNetworkAddresses | string |
| ComputerUser | string |
| ConnectorGuid | string |
| Date | datetime |
| Detection | string |
| DetectionId | string |
| DeviceControlAccess | string |
| DeviceControlConfigurationId | string |
| DeviceControlConfigurationRevision | real |
| DeviceControlDataAudit | bool |
| DeviceControlDataDemo | bool |
| DeviceControlDataDetailsAccess | string |
| DeviceControlDataDetailsDeviceDataDeviceClass | real |
| DeviceControlDataDetailsDeviceDataDeviceProtocol | real |
| DeviceControlDataDetailsDeviceDataDeviceSubClass | real |
| DeviceControlDataDetailsDeviceDataHardwareId | string |
| DeviceControlDataDetailsDeviceDataInstanceId | string |
| DeviceControlDataDetailsDeviceDataProductId | string |
| DeviceControlDataDetailsDeviceDataProductName | string |
| DeviceControlDataDetailsDeviceDataSerialNumberId | string |
| DeviceControlDataDetailsDeviceDataSetupClassId | string |
| DeviceControlDataDetailsDeviceDataSetupClassName | string |
| DeviceControlDataDetailsDeviceDataUsbSpec | string |
| DeviceControlDataDetailsDeviceDataVendorId | string |
| DeviceControlDataDetailsDeviceDataVendorName | string |
| DeviceControlDataDetailsEngVersion | string |
| DeviceControlDataDetailsMatchedRuleDisplayName | string |
| DeviceControlDataDetailsMatchedRuleId | string |
| DeviceControlDataDetailsMatchedRulePriority | real |
| DeviceControlDataDetailsPhase | string |
| DeviceControlDataDetailsRulesetId | string |
| DeviceControlDataDetailsRulesetRev | real |
| DeviceControlDataDetailsRulesetVersion | string |
| DeviceControlDataDetection | string |
| DeviceControlDataEngine | string |
| DeviceControlDataId | string |
| DeviceControlDataNormalizedSeverityId | real |
| DeviceControlDataPackageManagerSerialNumber | string |
| DeviceControlDataPackageName | string |
| DeviceControlDataSilent | bool |
| DeviceControlDataSts | real |
| DeviceControlDataType | string |
| DeviceControlDeviceId | string |
| DeviceControlInstanceId | string |
| DeviceControlProductId | string |
| DeviceControlProductName | string |
| DeviceControlRuleId | string |
| DeviceControlSerialNumberId | string |
| DeviceControlVendorId | string |
| DeviceControlVendorName | string |
| EndpointIocScanClean | bool |
| EndpointIocScanDescription | string |
| EndpointIocScanMaliciousDetections | real |
| EndpointIocScanMatchedObjects | real |
| EndpointIocScanScannedObjects | real |
| ErrorDescription | string |
| ErrorErrorCode | real |
| EventType | string |
| EventTypeId | real |
| FileArchivedFileDisposition | string |
| FileArchivedFileIdentitySha256 | string |
| FileAttackDetailsApplication | string |
| FileAttackDetailsAttackedModule | string |
| FileAttackDetailsBaseAddress | string |
| FileAttackDetailsIndicators | string |
| FileAttackDetailsSuspiciousFiles | string |
| FileDisposition | string |
| FileFileName | string |
| FileFilePath | string |
| FileIdentityMd5 | string |
| FileIdentitySha1 | string |
| FileIdentitySha256 | string |
| FileParentDisposition | string |
| FileParentFileName | string |
| FileParentIdentityMd5 | string |
| FileParentIdentitySha1 | string |
| FileParentIdentitySha256 | string |
| FileParentProcessId | real |
| ForensicSnapshotUrl | string |
| GroupGuids | string |
| Hostname | string |
| Id | real |
| IsolationDuration | real |
| IsolationUser | string |
| NetworkInfoDirtyUrl | string |
| NetworkInfoLocalIp | string |
| NetworkInfoLocalPort | real |
| NetworkInfoNfmDirection | string |
| NetworkInfoNfmProtocol | string |
| NetworkInfoParentDisposition | string |
| NetworkInfoParentFileName | string |
| NetworkInfoParentIdentityMd5 | string |
| NetworkInfoParentIdentitySha1 | string |
| NetworkInfoParentIdentitySha256 | string |
| NetworkInfoParentProcessId | real |
| NetworkInfoRemoteIp | string |
| NetworkInfoRemotePort | real |
| OrbitalOldVersion | string |
| OrbitalVersion | string |
| PolicySerialNumber | real |
| ProductUpdateCurrentVersion | string |
| ProductUpdateUpdateVersion | string |
| ScanClean | bool |
| ScanDescription | string |
| ScanMaliciousDetections | real |
| ScanScannedFiles | real |
| ScanScannedPaths | real |
| ScanScannedProcesses | real |
| Severity | string |
| StartDate | datetime |
| StartTimestamp | real |
| Tactics | string |
| Techniques | string |
| ThreatHuntingIncidentEndTime | real |
| ThreatHuntingIncidentHuntGuid | string |
| ThreatHuntingIncidentRemediation | string |
| ThreatHuntingIncidentReportGuid | string |
| ThreatHuntingIncidentStartTime | real |
| ThreatHuntingIncidentSummary | string |
| ThreatHuntingIncidentTitle | string |
| ThreatHuntingSeverity | string |
| ThreatHuntingTactics | string |
| ThreatHuntingTechniques | string |
| TimeGenerated | datetime |
| Timestamp | real |
| TimestampNanoseconds | real |
| Type | string |
| Vulnerabilities | string |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Cisco Secure Endpoint (via Codeless Connector Framework)](../connectors/ciscosecureendpointlogsccpdefinition.md) |  |

---

## Content Items Using This Table (32)

### Analytic Rules (10)

**In solution [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cisco SE - Connection to known C2 server](../content/cisco-secure-endpoint-cisco-se-connection-to-known-c2-server-0f788a93-dc88-4f80-89ef-bef7cd0fef05-8712dcc0.md) |  |
| [Cisco SE - Dropper activity on host](../content/cisco-secure-endpoint-cisco-se-dropper-activity-on-host-b6df3e11-de70-4779-ac9a-276c454a9025-05cf295f.md) |  |
| [Cisco SE - Generic IOC](../content/cisco-secure-endpoint-cisco-se-generic-ioc-bccdbc39-31d3-4e2b-9df2-e4c9eecba825-72d32591.md) |  |
| [Cisco SE - Malware execusion on host](../content/cisco-secure-endpoint-cisco-se-malware-execusion-on-host-aea4468e-6322-48b6-bd83-f9d300cce855-2d57c940.md) |  |
| [Cisco SE - Malware outbreak](../content/cisco-secure-endpoint-cisco-se-malware-outbreak-225053c7-085b-4fca-a18f-c367f9228bf3-5df4ca01.md) |  |
| [Cisco SE - Multiple malware on host](../content/cisco-secure-endpoint-cisco-se-multiple-malware-on-host-b13489d7-feb1-4ad3-9a4c-09f6d64448fd-13e2b837.md) |  |
| [Cisco SE - Policy update failure](../content/cisco-secure-endpoint-cisco-se-policy-update-failure-64fece0a-44db-4bab-844d-fd503dc0aaba-8be03ddc.md) |  |
| [Cisco SE - Possible webshell](../content/cisco-secure-endpoint-cisco-se-possible-webshell-d2c97cc9-1ccc-494d-bad4-564700451a2b-13941844.md) |  |
| [Cisco SE - Ransomware Activity](../content/cisco-secure-endpoint-cisco-se-ransomware-activity-c9629114-0f49-4b50-9f1b-345287b2eebf-74a95a48.md) |  |
| [Cisco SE - Unexpected binary file](../content/cisco-secure-endpoint-cisco-se-unexpected-binary-file-eabb9c20-7b0b-4a77-81e8-b06944f351c6-e45f58b7.md) |  |

### Defender Custom Detections (10)

**In solution [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Cisco SE - Connection to known C2 server](../content/cisco-secure-endpoint-cisco-se-connection-to-known-c2-server-xdr-0f788a93-dc88-4f80-89ef-bef7cd0fef05-92d1d4b7.md) |  |
| [Cisco SE - Dropper activity on host](../content/cisco-secure-endpoint-cisco-se-dropper-activity-on-host-xdr-b6df3e11-de70-4779-ac9a-276c454a9025-0821593c.md) |  |
| [Cisco SE - Generic IOC](../content/cisco-secure-endpoint-cisco-se-generic-ioc-xdr-bccdbc39-31d3-4e2b-9df2-e4c9eecba825-cbf4c8a4.md) |  |
| [Cisco SE - Malware execusion on host](../content/cisco-secure-endpoint-cisco-se-malware-execusion-on-host-xdr-aea4468e-6322-48b6-bd83-f9d300cce855-845d3a8a.md) |  |
| [Cisco SE - Malware outbreak](../content/cisco-secure-endpoint-cisco-se-malware-outbreak-xdr-225053c7-085b-4fca-a18f-c367f9228bf3-397c6ab8.md) |  |
| [Cisco SE - Multiple malware on host](../content/cisco-secure-endpoint-cisco-se-multiple-malware-on-host-xdr-b13489d7-feb1-4ad3-9a4c-09f6d64448fd-1b8917e2.md) |  |
| [Cisco SE - Policy update failure](../content/cisco-secure-endpoint-cisco-se-policy-update-failure-xdr-64fece0a-44db-4bab-844d-fd503dc0aaba-00dde159.md) |  |
| [Cisco SE - Possible webshell](../content/cisco-secure-endpoint-cisco-se-possible-webshell-xdr-d2c97cc9-1ccc-494d-bad4-564700451a2b-7f096e63.md) |  |
| [Cisco SE - Ransomware Activity](../content/cisco-secure-endpoint-cisco-se-ransomware-activity-xdr-c9629114-0f49-4b50-9f1b-345287b2eebf-edd41449.md) |  |
| [Cisco SE - Unexpected binary file](../content/cisco-secure-endpoint-cisco-se-unexpected-binary-file-xdr-eabb9c20-7b0b-4a77-81e8-b06944f351c6-7e0f1b45.md) |  |

### Hunting Queries (10)

**In solution [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Cisco SE - Infected hosts](../content/cisco-secure-endpoint-cisco-se-infected-hosts-2b2415f3-6bfd-48df-8f9f-a1ccf67449f5-ba154dcb.md) |  |
| [Cisco SE - Infected users](../content/cisco-secure-endpoint-cisco-se-infected-users-f597ff7a-bddc-4cb1-83a8-62b0d7f4740d-d3b9b36b.md) |  |
| [Cisco SE - Malicious files](../content/cisco-secure-endpoint-cisco-se-malicious-files-d074fc1b-e276-48c8-9ef4-d691652a6625-97813a5f.md) |  |
| [Cisco SE - Modified agents on hosts](../content/cisco-secure-endpoint-cisco-se-modified-agents-on-hosts-0c478995-c9c0-44ad-b3e9-428d54851b0c-fd7de8b7.md) |  |
| [Cisco SE - Rare scanned files](../content/cisco-secure-endpoint-cisco-se-rare-scanned-files-fd6f8d2b-416d-4ee6-8289-961022205d7e-15e58b08.md) |  |
| [Cisco SE - Scanned files](../content/cisco-secure-endpoint-cisco-se-scanned-files-1eae0963-16be-4d49-9491-6fc54f8254fd-5b24f87d.md) |  |
| [Cisco SE - Suspicious powershel downloads](../content/cisco-secure-endpoint-cisco-se-suspicious-powershel-downloads-31c92a55-375a-4199-8407-d2863476d85d-49c0efd2.md) |  |
| [Cisco SE - Uncommon application behavior](../content/cisco-secure-endpoint-cisco-se-uncommon-application-behavior-dc87c967-61d2-48e9-9fe1-26920944ca57-c6dc4e1b.md) |  |
| [Cisco SE - User Logins](../content/cisco-secure-endpoint-cisco-se-user-logins-987681e4-3f0f-484c-95c1-88044b07759b-adf8f4cf.md) |  |
| [Cisco SE - Vulnerable applications](../content/cisco-secure-endpoint-cisco-se-vulnerable-applications-3d3330e9-d11b-4b68-8861-251253950bd2-b925e376.md) |  |

### Workbooks (1)

**In solution [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Cisco Secure Endpoint Overview](../content/cisco-secure-endpoint-cisco-secure-endpoint-overview-653ce4d3.md) |  |

### Defender Workbooks (1)

**In solution [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Cisco Secure Endpoint](../content/cisco-secure-endpoint-cisco-secure-endpoint-a0621e11-d2fc-5da2-bb06-1668c7374511-bd722d4a.md) |  |

## Parsers Using This Table (2)

### ASIM Parsers (1)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAlertEventCiscoSecureEndpoint](../asim/asimalerteventciscosecureendpoint.md) | AlertEvent | Cisco Secure Endpoint |  |

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [CiscoSecureEndpoint](../parsers/ciscosecureendpoint.md) | [Cisco Secure Endpoint](../solutions/cisco-secure-endpoint.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

