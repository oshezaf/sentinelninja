# ⚠️ ConditionalAccessEmergencyAccessSafeguard

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="ConditionalAccessEmergencyAccessSafeguard Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Community |
| **Support Tier** | Community |
| **Support Link** | [https://github.com/Azure/Azure-Sentinel/issues](https://github.com/Azure/Azure-Sentinel/issues) |
| **Categories** | Identity |
| **Version** | 3.0.0 |
| **Author** | Araam Mamali - Araam.Mamali@microsoft.com |
| **First Published** | 2026-11-19 |
| **Solution Folder** | [ConditionalAccessEmergencyAccessSafeguard](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ConditionalAccessEmergencyAccessSafeguard) |

The Conditional Access Emergency Access Safeguard solution provides a Microsoft Sentinel playbook that runs daily, checks every Microsoft Entra Conditional Access policy, and makes sure your two emergency access (break-glass) accounts are excluded. If an exclusion is missing, the playbook adds it through Microsoft Graph, re-reads the policy to verify the change, and emails the result. Supports Commercial, GCC High, and DoD Graph endpoints.

## Contents

- [Data Connectors](#data-connectors)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Content Items

This solution includes **1 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 1 |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Conditional Access Emergency Access Safeguard](../content/conditionalaccessemergencyaccesssafeguard-conditional-access-emergency-access-safeguard-949d1cac.md) | Runs daily and checks every Microsoft Entra Conditional Access policy. If either of the two designat... | - |

## Additional Documentation

> 📄 *Source: [ConditionalAccessEmergencyAccessSafeguard/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/ConditionalAccessEmergencyAccessSafeguard/README.md)*

# Conditional Access Emergency Access Safeguard

Microsoft recommends excluding emergency access (break-glass) accounts from Conditional Access policies so administrators are never locked out of the tenant. Over time, new or edited policies can miss these exclusions.

This solution includes one playbook, **CA-EmergencyAccessSafeguard**, which checks every Conditional Access policy daily, restores missing emergency access exclusions, verifies each change, and emails the result.

See [Playbooks/CA-EmergencyAccessSafeguard/README.md](Playbooks/CA-EmergencyAccessSafeguard/README.md) for prerequisites, deployment and post-deployment steps.

Supported clouds: Commercial, GCC, GCC High, and DoD.

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                     |
|-------------|--------------------------------|----------------------------------------|
| 3.0.0       | 19-11-2026                     | Initial Solution Release.              |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

