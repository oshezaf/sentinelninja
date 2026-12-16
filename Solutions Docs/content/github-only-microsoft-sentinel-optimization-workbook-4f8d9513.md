# Microsoft Sentinel Optimization Workbook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This workbook aims to help you gain insights into your current Microsoft Sentinel environment, while also providing recommendations for optimizing costs, improving operational effectiveness, and offering a management overview.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.4.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/OptimizationWorkbook.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | OptimizationWorkbook |
| **Title** | Microsoft Sentinel Optimization Workbook |
| **Provider** | Microsoft |
| **Version** | 1.4.0 |
| **Data Type Dependencies** | SentinelHealth, SentinelAudit |
| **Logo** | optimization.svg |
| **Preview Images** | OptimizationWorkbookBlack.png, OptimizationWorkbookWhite.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`Anomalies`](../tables/anomalies.md) |  | ✓ | ✓ | ✓ |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) |  | ✓ | ✓ | ✓ |
| [`SecurityAlert`](../tables/securityalert.md) |  | ✓ | ✗ | ✓ |
| [`SecurityIncident`](../tables/securityincident.md) | `ModifiedBy !has "automation"`<br>`ModifiedBy !has "automation rule"`<br>`ModifiedBy !has "playbook"`<br>`ModifiedBy has "automation"`<br>`ModifiedBy has_any "playbook"`<br>`Tasks != "[]"` | ✓ | ✗ | ✓ |
| [`SentinelHealth`](../tables/sentinelhealth.md) | `SentinelResourceType in "Analytics Rule,Automation rule,Playbook"` | ✓ | ✗ | ✓ |
| [`ThreatIntelIndicators`](../tables/threatintelindicators.md) |  | ✓ | ✓ | ✗ |
| [`Usage`](../tables/usage.md) | `DataType in "AADManagedIdentitySignInLogs,AADNonInteractiveUserSignInLogs,AADProvisioningLogs,AADServicePrincipalSignInLogs,ADFSSignInLogs,AlertEvidence,AuditLogs,CloudAppEvents,DeviceEvents,DeviceFileCertificateInfo,DeviceFileEvents,DeviceImageLoadEvents,DeviceInfo,DeviceLogonEvents,DeviceNetworkEvents,DeviceNetworkInfo,DeviceProcessEvents,DeviceRegistryEvents,EmailAttachmentInfo,EmailEvents,EmailPostDeliveryEvents,EmailUrlInfo,IdentityDirectoryEvents,IdentityLogonEvents,IdentityQueryEvents,InformationProtectionLogs_CL,McasShadowItReporting,SigninLogs"`<br>`IsBillable == "true"` | ✗ | ✗ | ✗ |
| [`Watchlist`](../tables/watchlist.md) |  | ✓ | ✗ | ✗ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [CefAma](../connectors/cefama.md) | [Common Event Format](../solutions/common-event-format.md) |
| [CognyteLuminar](../connectors/cognyteluminar.md) | [CognyteLuminar](../solutions/cognyteluminar.md) |
| [InfobloxDataConnector](../connectors/infobloxdataconnector.md) | [Infoblox](../solutions/infoblox.md) |
| [MicrosoftDefenderThreatIntelligence](../connectors/microsoftdefenderthreatintelligence.md) | [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md) |
| [ThreatIntelligenceTaxii](../connectors/threatintelligencetaxii.md) | [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md) |
| [ThreatIntelligenceUploadIndicatorsAPI](../connectors/threatintelligenceuploadindicatorsapi.md) | [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md) |
| [VirtualMetricDirectorProxy](../connectors/virtualmetricdirectorproxy.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelConnector](../connectors/virtualmetricmssentinelconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelDataLakeConnector](../connectors/virtualmetricmssentineldatalakeconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VisionFeedsCCFDefinition](../connectors/visionfeedsccfdefinition.md) | [Elliot by Vision](../solutions/elliot-by-vision.md) |

**Solutions:** [CognyteLuminar](../solutions/cognyteluminar.md), [Common Event Format](../solutions/common-event-format.md), [Elliot by Vision](../solutions/elliot-by-vision.md), [Infoblox](../solutions/infoblox.md), [Threat Intelligence (NEW)](../solutions/threat-intelligence-new.md), [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

