# Microsoft 365 Security Posture

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This workbook presents security posture data collected from Azure Security Center, M365 Defender, Defender for Endpoint, and Microsoft Cloud App Security. This workbook relies on the M365 Security Posture Playbook in order to bring the data in.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.0.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/M365SecurityPosture.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | Microsoft365SecurityPosture |
| **Title** | Microsoft 365 Security Posture |
| **Provider** | Microsoft Sentinel Community |
| **Version** | 1.0.0 |
| **Data Type Dependencies** | M365SecureScore_CL, MDfESecureScore_CL, MDfEExposureScore_CL, MDfERecommendations_CL, MDfEVulnerabilitiesList_CL, McasShadowItReporting |
| **Logo** | M365securityposturelogo.svg |
| **Preview Images** | M365securitypostureblack.png, M365securityposturewhite.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`M365SecureScoreControls_CL`](../tables/m365securescorecontrols-cl.md) |  | ? | ✓ | ? |
| [`MDfEExposureScore_CL`](../tables/mdfeexposurescore-cl.md) |  | ? | ✓ | ? |
| [`MDfERecommendations_CL`](../tables/mdferecommendations-cl.md) |  | ? | ✓ | ? |
| [`MDfEVulnerabilitiesList_CL`](../tables/mdfevulnerabilitieslist-cl.md) |  | ? | ✓ | ? |
| [`McasShadowItReporting`](../tables/mcasshadowitreporting.md) |  | ✓ | ✗ | ✓ |

## Associated Connectors

The following connectors provide data for this content item:

| Connector | Solution |
|:----------|:---------|
| [MicrosoftCloudAppSecurity](../connectors/microsoftcloudappsecurity.md) | [Microsoft Defender for Cloud Apps](../solutions/microsoft-defender-for-cloud-apps.md) |

**Solutions:** [Microsoft Defender for Cloud Apps](../solutions/microsoft-defender-for-cloud-apps.md)

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)

