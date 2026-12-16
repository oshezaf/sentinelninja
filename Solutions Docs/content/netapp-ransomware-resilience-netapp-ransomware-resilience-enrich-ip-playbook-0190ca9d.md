# NetApp Ransomware Resilience Enrich IP Playbook

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

This playbook enriches IP data by calling the updated NetApp Ransomware Resilience enrich IP address API endpoint and asynchronously polls multiple job results.

| Attribute | Value |
|:----------|:------|
| **Type** | Playbook |
| **Solution** | [NetApp Ransomware Resilience](../solutions/netapp-ransomware-resilience.md) |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/NetApp%20Ransomware%20Resilience/Playbooks/NetApp-RansomwareResilience_Enrich_IP_Playbook/azuredeploy.json) |

## Evidence State

| Evidence | State |
|:---------|:------|
| **Repository** | `found` |
| **Manifest Selection** | `selected` |
| **Package Serialization** | `unknown` |
| **Catalog** | `not_checked` |

No catalog query performed; repository evidence only. Marketplace is_published remains a separate legacy solution-level field.

## Logic App Connectors

This playbook uses **1** Logic App connector / built-in action:

| Connector / Action | Type | Connections | Actions |
|:-------------------|:-----|:-----------:|:-------:|
| [`http`](../logic-apps/builtin-http.md) | Built-in | 0 | 3 |

<details><summary>Action parameters (URLs, paths, function IDs)</summary>

#### [`http`](../logic-apps/builtin-http.md) (Built-in)

| Action | Method | Endpoint | Other |
|:-------|:-------|:---------|:------|
| Call_Auth_Playbook | POST | `[listCallbackUrl(resourceId('Microsoft.Logic/workflows/triggers', parameters('NetAppRansomwareResilienceAuthPlaybookName'), 'manual'), '2019-05-01').value]` | — |
| Get_IP_NetworkInterfaces | POST | `https://api.bluexp.netapp.com/v1/services/rps/v1/account/@{variables('AccountId')}/enrich/ip-address` | — |
| Call_Async_Poll_Playbook | POST | `[listCallbackUrl(resourceId('Microsoft.Logic/workflows/triggers', parameters('NetAppRansomwareResilienceAsyncPollPlaybookName'), 'manual'), '2019-05-01').value]` | — |

</details>

## Additional Documentation

> 📄 *Source: [NetApp-RansomwareResilience_Enrich_IP_Playbook/readme.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/NetApp%20Ransomware%20Resilience/Playbooks/NetApp-RansomwareResilience_Enrich_IP_Playbook/readme.md)*

# NetApp-RansomwareResilience-Enrich-IP

## Overview
This playbook enriches IP address information by retrieving detailed network interface data from the NetApp Ransomware Resilience API. It helps you investigate network-related security incidents by providing context about storage network interfaces.

## Purpose
When investigating a security incident involving a suspicious IP address, this playbook retrieves detailed information about the network interface from your NetApp storage systems, including associated volumes, storage VMs, and access patterns.

## Deployment Order
**This playbook should be deployed THIRD**, after:
1. ✅ Auth Playbook (required)
2. ✅ Async Poll Playbook (required)

## What It Does
- Accepts an IP address as input
- Retrieves authentication from the Auth Playbook
- Queries the NetApp API for network interface details associated with that IP
- Polls asynchronously for the enrichment results
- Returns detailed network interface information including:
  - Network interface configuration
  - Associated storage VMs
  - Connected volumes
  - Access policies and protocols

## Prerequisites
Before deploying this playbook:
1. Auth Playbook must be deployed and functioning correctly
2. Async Poll Playbook must be deployed and functioning correctly
3. Valid NetApp API credentials configured

## How to Use
This playbook can be:
- Called manually with an IP address to investigate
- Integrated into automation rules triggered by Microsoft Sentinel alerts
- Chained with other playbooks in your incident response workflow
- Combined with Volume Snapshot or Volume Offline playbooks for remediation

**Input Required:**
- `ip_address`: The IP address you want to investigate

## Use Case Example
When you receive an alert about suspicious activity from an IP address:
1. This playbook enriches the IP with NetApp storage context
2. You identify which storage VM and volumes are exposed
3. Based on the findings, you can take protective actions using other playbooks

## Post-Deployment Configuration
After deploying this playbook:
1. Test with a known valid IP address from your NetApp environment
2. Verify the enrichment data is returned correctly
3. Consider integrating it into your incident response automation rules

## Building Custom Workflows
This enrichment playbook is a building block. You can combine it with other playbooks to create complete incident response workflows. For example:
- Enrich IP → Identify volume → Take snapshot → Take volume offline

## Need Help?
If enrichment isn't working, verify:
- The Auth Playbook is returning valid tokens
- The Async Poll Playbook is functioning correctly
- The IP address exists in your NetApp environment
- Your NetApp API endpoint is accessible

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Playbooks](playbooks.md) · [Back to NetApp Ransomware Resilience](../solutions/netapp-ransomware-resilience.md)

