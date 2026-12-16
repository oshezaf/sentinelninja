# Microsoft Security Feature & Telemetry Utilization

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Surfaces whether telemetry from Microsoft security product families is actually flowing into this Microsoft Sentinel workspace. Each tab checks signal presence for Entra ID, Defender for Endpoint, Defender for Office 365, Purview, Defender for Cloud, and core Sentinel data sources. Empty results indicate no rows in the selected period and require connector configuration, table availability, and freshness validation.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.3` |
| **Required Connectors** | [AzureActiveDirectory](../connectors/azureactivedirectory.md), [MicrosoftThreatProtection](../connectors/microsoftthreatprotection.md), [Office365](../connectors/office365.md), [AzureSecurityCenter](../connectors/azuresecuritycenter.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/MicrosoftSecurityLicenseUtilization.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | MicrosoftSecurityLicenseUtilization |
| **Title** | Microsoft Security Feature & Telemetry Utilization |
| **Provider** | Microsoft Sentinel community |
| **Version** | 1.0.3 |
| **Data Type Dependencies** | SigninLogs, AuditLogs, AADNonInteractiveUserSignInLogs, OfficeActivity, DeviceInfo, DeviceEvents, DeviceTvmSecureConfigurationAssessment, SecurityNestedRecommendation, SecurityAlert, MicrosoftPurviewInformationProtection, IdentityInfo, EmailEvents, EmailUrlInfo, EmailAttachmentInfo, DnsEvents, CommonSecurityLog, Syslog, Heartbeat |
| **Data Connector Dependencies** | AzureActiveDirectory, MicrosoftThreatProtection, Office365, AzureSecurityCenter |
| **Logo** | M365securityposturelogo.svg |
| **Preview Images** | MicrosoftSecurityLicenseUtilizationWhite.png, MicrosoftSecurityLicenseUtilizationBlack.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`AADNonInteractiveUserSignInLogs`](../tables/aadnoninteractiveusersigninlogs.md) |  | ✓ | ✗ | ✓ |
| [`AuditLogs`](../tables/auditlogs.md) |  | ✓ | ✗ | ✓ |
| [`CommonSecurityLog`](../tables/commonsecuritylog.md) |  | ✓ | ✓ | ✓ |
| [`DeviceEvents`](../tables/deviceevents.md) |  | ✓ | ✗ | ✓ |
| [`DeviceInfo`](../tables/deviceinfo.md) |  | ✓ | ✗ | ✓ |
| [`DeviceTvmSecureConfigurationAssessment`](../tables/devicetvmsecureconfigurationassessment.md) |  | ✓ | ✗ | ✓ |
| [`DnsEvents`](../tables/dnsevents.md) |  | ✓ | ✗ | ✓ |
| [`EmailEvents`](../tables/emailevents.md) |  | ✓ | ✗ | ✓ |
| [`EmailUrlInfo`](../tables/emailurlinfo.md) |  | ✓ | ✗ | ✓ |
| [`Heartbeat`](../tables/heartbeat.md) |  | ✗ | ✗ | ✗ |
| [`IdentityInfo`](../tables/identityinfo.md) |  | ✓ | ✗ | ✓ |
| [`MicrosoftPurviewInformationProtection`](../tables/microsoftpurviewinformationprotection.md) |  | ✓ | ✗ | ✓ |
| [`OfficeActivity`](../tables/officeactivity.md) |  | ✓ | ✗ | ✓ |
| [`Operation`](../tables/operation.md) |  | ✗ | ✗ | ✗ |
| [`SecurityAlert`](../tables/securityalert.md) |  | ✓ | ✗ | ✓ |
| [`SecurityNestedRecommendation`](../tables/securitynestedrecommendation.md) |  | ✓ | ✗ | ✗ |
| [`SigninLogs`](../tables/signinlogs.md) |  | ✓ | ✗ | ✓ |
| [`Syslog`](../tables/syslog.md) |  | ✓ | ✓ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [AzureActiveDirectory](../connectors/azureactivedirectory.md) | [Microsoft Entra ID](../solutions/microsoft-entra-id.md) |
| [CefAma](../connectors/cefama.md) | [Common Event Format](../solutions/common-event-format.md) |
| [CiscoSDWAN](../connectors/ciscosdwan.md) | [Cisco SD-WAN](../solutions/cisco-sd-wan.md) |
| [CiscoUCS](../connectors/ciscoucs.md) | [Cisco UCS (legacy connector)](../solutions/cisco-ucs.md) |
| [CitrixADC](../connectors/citrixadc.md) | [Citrix ADC (legacy connector)](../solutions/citrix-adc.md) |
| [DNS](../connectors/dns.md) | [Windows Server DNS](../solutions/windows-server-dns.md) |
| [DigitalGuardianDLP](../connectors/digitalguardiandlp.md) | [Digital Guardian Data Loss Prevention (legacy connector)](../solutions/digital-guardian-data-loss-prevention.md) |
| [Forescout](../connectors/forescout.md) | [Forescout (Legacy)](../solutions/forescout-legacy.md) |
| [MicrosoftPurviewInformationProtection](../connectors/microsoftpurviewinformationprotection.md) | [Microsoft Purview Information Protection](../solutions/microsoft-purview-information-protection.md) |
| [RSASecurIDAM](../connectors/rsasecuridam.md) | [RSA SecurID (legacy connector)](../solutions/rsa-securid.md) |
| [VirtualMetricDirectorProxy](../connectors/virtualmetricdirectorproxy.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelConnector](../connectors/virtualmetricmssentinelconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [VirtualMetricMSSentinelDataLakeConnector](../connectors/virtualmetricmssentineldatalakeconnector.md) | [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md) |
| [WatchguardFirebox](../connectors/watchguardfirebox.md) | [Watchguard Firebox (legacy connector)](../solutions/watchguard-firebox.md) |

**Solutions:** [Cisco SD-WAN](../solutions/cisco-sd-wan.md), [Cisco UCS (legacy connector)](../solutions/cisco-ucs.md), [Citrix ADC (legacy connector)](../solutions/citrix-adc.md), [Common Event Format](../solutions/common-event-format.md), [Digital Guardian Data Loss Prevention (legacy connector)](../solutions/digital-guardian-data-loss-prevention.md), [Forescout (Legacy)](../solutions/forescout-legacy.md), [Microsoft Entra ID](../solutions/microsoft-entra-id.md), [Microsoft Purview Information Protection](../solutions/microsoft-purview-information-protection.md), [RSA SecurID (legacy connector)](../solutions/rsa-securid.md), [VirtualMetric DataStream](../solutions/virtualmetric-datastream.md), [Watchguard Firebox (legacy connector)](../solutions/watchguard-firebox.md), [Windows Server DNS](../solutions/windows-server-dns.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

