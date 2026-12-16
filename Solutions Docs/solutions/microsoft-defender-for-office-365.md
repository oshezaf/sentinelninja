# Microsoft Defender for Office 365

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Workbooks/Images/Logos/office365_logo.svg" alt="Microsoft Defender for Office 365 Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com/](https://support.microsoft.com/) |
| **Categories** | Security - Threat Protection |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-05-17 |
| **Last Updated** | 2026-10-16 |
| **Solution Folder** | [Microsoft Defender for Office 365](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Microsoft%20Defender%20for%20Office%20365) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-microsoftdefenderforo365) · Rating: ★★★★★ 5.0/5 (1 ratings) · Popularity: 🔵 Medium (73%) |

The [Microsoft Defender for Office 365](https://www.microsoft.com/security/business/threat-protection/office-365-defender) solution for Microsoft Sentinel enables you to ingest security alerts from the Defender for Office 365 platform, providing visibility into threats within email messages, links (URLs) and collaboration tools.

**Underlying Microsoft Technologies used:**

This solution  is dependent on the following technologies, and some of these dependencies either may be in [Preview](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) state or might result in additional ingestion or operational costs:

a. [Codeless Connector Platform/Native Microsoft Sentinel Polling](https://docs.microsoft.com/azure/sentinel/create-codeless-connector?tabs=deploy-via-arm-template%2Cconnect-via-the-azure-portal)

## Contents

- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Data Connectors

This solution provides **1 data connector(s)**:

- [Microsoft Defender for Office 365 (Preview)](../connectors/officeatp.md)

## Tables Used

This solution uses **10 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`CloudAppEvents`](../tables/cloudappevents.md) | - | Defender Workbook |
| [`EmailAttachmentInfo`](../tables/emailattachmentinfo.md) | - | Defender Workbook, Workbooks |
| [`EmailEvents`](../tables/emailevents.md) | - | Defender Workbook, Workbooks |
| [`EmailPostDeliveryEvents`](../tables/emailpostdeliveryevents.md) | - | Defender Workbook |
| [`EmailUrlInfo`](../tables/emailurlinfo.md) | - | Defender Workbook, Workbooks |
| [`FileMaliciousContentInfo`](../tables/filemaliciouscontentinfo.md) | - | Defender Workbook |
| [`MessageEvents`](../tables/messageevents.md) | - | Defender Workbook |
| [`MessagePostDeliveryEvents`](../tables/messagepostdeliveryevents.md) | - | Defender Workbook |
| [`MessageUrlInfo`](../tables/messageurlinfo.md) | - | Defender Workbook |
| [`UrlClickEvents`](../tables/urlclickevents.md) | - | Defender Workbook |

### Internal Tables

The following **1 table(s)** are used internally by this solution's content items:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`AlertEvidence`](../tables/alertevidence.md) | - | Defender Workbook |

## Content Items

This solution includes **8 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 5 |
| Defender Workbook | 2 |
| Workbooks | 1 |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [MicrosoftDefenderForOffice365](../content/microsoft-defender-for-office-365-microsoftdefenderforoffice365-cc793056.md) | - | [`EmailAttachmentInfo`](../tables/emailattachmentinfo.md)<br>[`EmailEvents`](../tables/emailevents.md)<br>[`EmailUrlInfo`](../tables/emailurlinfo.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Microsoft Defender For Office 365](../content/microsoft-defender-for-office-365-microsoft-defender-for-office-365-3b0f3eee-3047-526b-aae0-e259182d264d-6c3510c0.md) | - | [`EmailAttachmentInfo`](../tables/emailattachmentinfo.md) *(read)*<br>[`EmailEvents`](../tables/emailevents.md) *(read)*<br>[`EmailUrlInfo`](../tables/emailurlinfo.md) *(read)* |
| [Microsoft Defender for Office 365 Detections and Insights - ISOC](../content/microsoft-defender-for-office-365-microsoft-defender-for-office-365-detections-and-insights-isoc-55a394cc-f0af-55c1-8ff2-ec483e3e68a3-128f10ae.md) | - | [`CloudAppEvents`](../tables/cloudappevents.md) *(read)*<br>[`EmailEvents`](../tables/emailevents.md) *(read)*<br>[`EmailPostDeliveryEvents`](../tables/emailpostdeliveryevents.md) *(read)*<br>[`EmailUrlInfo`](../tables/emailurlinfo.md) *(read)*<br>[`FileMaliciousContentInfo`](../tables/filemaliciouscontentinfo.md) *(read)*<br>[`MessageEvents`](../tables/messageevents.md) *(read)*<br>[`MessagePostDeliveryEvents`](../tables/messagepostdeliveryevents.md) *(read)*<br>[`MessageUrlInfo`](../tables/messageurlinfo.md) *(read)*<br>[`UrlClickEvents`](../tables/urlclickevents.md) *(read)*<br>*Internal use:*<br>[`AlertEvidence`](../tables/alertevidence.md) *(read)* |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [O365 - Block Malware file extensions](../content/microsoft-defender-for-office-365-o365-block-malware-file-extensions-d9372b55.md) | This Playbook Provides the automation on blocking the suspicious/malicious file attachment on mails | - |
| [O365 - Block Sender Entity Trigger](../content/microsoft-defender-for-office-365-o365-block-sender-entity-trigger-5396f06a.md) | This Playbook Provides the automation on blocking the suspicious/malicious sender | - |
| [O365 - Block Spam Domain](../content/microsoft-defender-for-office-365-o365-block-spam-domain-87d2a630.md) | This Playbook Provides the automation on blocking the suspicious/malicious attacker Domains | - |
| [O365 - Block Suspicious Sender](../content/microsoft-defender-for-office-365-o365-block-suspicious-sender-a4f1718c.md) | This Playbook Provides the automation on blocking the suspicious/malicious senders | - |
| [O365 - Delete All Malicious Inbox Rule](../content/microsoft-defender-for-office-365-o365-delete-all-malicious-inbox-rule-c33bc467.md) | This Playbook provides the automation on deleting all the suspicious/malicious Inbox Rules from Prov... | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                       |
|-------------|--------------------------------|--------------------------------------------------------------------------|
| 3.2.2       | 16-10-2026                     | Fixed the investigation **XDR Workbook** display name. |
| 3.2.1       | 15-10-2026                     | Fixed selection filters, queries and labels in **XDR Workbooks**. |
| 3.2.0       | 15-10-2026                     | Added the investigation **XDR Workbook** and native Defender **Detections and Insights XDR Workbook**, preserving the existing Sentinel workbook, connector and playbooks. |
| 3.0.3       | 07-04-2025                     | Updated ConnectivityCriteria Type in **Data Connector**.				   |
| 3.0.2       | 24-04-2024                     | Updated link for **Custom Connector** redirection in playbooks           |
| 3.0.1       | 29-09-2023                     | 1 new **Playbook** added to the solution                                 |
| 3.0.0       | 11-07-2023                     | 4 new **Playbooks** added to the solution                                |
|             |                                | 1 **Custom Connector** added as a pre-requisite for playbooks deployment |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

