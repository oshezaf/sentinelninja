# ⚠️ Illusive Active Defense

> ⚠️ **Unpublished:** This item is from a solution that is not yet published on Azure Marketplace or not installed in Content Hub.

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** |  |
| **Support Tier** |  |
| **Solution Folder** | [Illusive Active Defense](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Illusive%20Active%20Defense) |

## Contents

- [Data Connectors](#data-connectors)
- [Content Items](#content-items)
- [Additional Documentation](#additional-documentation)

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Content Items

This solution includes **2 content item(s)** (0 in solution, 2 discovered 🔍):

| Content Type | Total | In Solution | Discovered |
|:-------------|------:|------------:|-----------:|
| Playbooks | 2 | 0 | 2 |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Illusive-SentinelIncident-Enrichment](../content/illusive-active-defense-illusive-sentinelincident-enrichment-dde1bbd9.md) ⚠️ | <p align="left"> <img width="300" height="100" src="./Images/logo.jpg"> </a> </p> | - |
| [Illusive-SentinelIncident-Response](../content/illusive-active-defense-illusive-sentinelincident-response-793f8fd5.md) ⚠️ | <p align="left"> <img width="300" height="100" src="./Images/logo.jpg"> </a> </p> | - |

> ⚠️ Items marked with ⚠️ are not listed in the Solution JSON file. They were discovered by scanning the solution folder and may be legacy items, under development, or excluded from the official solution package.

## Additional Documentation

> 📄 *Source: [Illusive Active Defense/README.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Illusive%20Active%20Defense/README.md)*

[image](./Images/logo.jpg)
<p align="left">  
<img width="300" height="100" src="https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Illusive%20Active%20Defense/Images/logo.jpg"> </a>
</p>

# Illusive Active Defense Sentinel Solution

Instructions for configuring, running, and using the Illusive Active Defense Sentinel solution.

# Table of Contents

 1. [Executive summary](#executive_summary)
 2. [Basic requirements](#BasicRequirements)
 3. [Workflow](#workflowlink)
 4. [Locate the Sentinel workspace](#Sentinel_Workspace)
 5. [Azure application setup](#azureappsetup)
     - [Register an Azure app](#Register_Azure_App)
     - [Collect app information](#Collect_App_Information)
     - [Generate and save a Client Secret](#Generate_ClientSecret)
     - [Add the User Impersonation API permission](#Add_UserImpersonation)
 6. [Generate an Illusive API key](#Illusive_API_Key)
 7. [Configure Illusive to send logs to a Linux-based syslog server](#SIEM_Server)
 8. [Deploy solution package or deploy playbooks](#Deploy_Playbooks)
 9. [Configure the Illusive analytic rule](#Illusive_analytic_rule)
 10. [Access and view the playbook](#Access_playbook)

<a name="executive_summary">

# Executive summary

Configure Sentinel and load custom playbooks to have Illusive open Sentinel incidents, populate them with Illusive-based information, and automate incident response.

This solution contains the following components:

- **Incident Enrichment playbook** – leverages Sentinel analytic rules to discover Illusive-based alerts and report the associated data and forensics as Sentinel incident sets.  
  Use this playbook to enrich Sentinel security incidents originating from Illusive with Illusive incident and forensics information. Illusive continues to enrich relevant Sentinel incidents as new events are detected. This is done using the Illusive API resource.
- **Incident Response playbook** – leverages CrowdStrike or Microsoft Defender for Endpoint integration to automate incident response when specified Illusive incidents are discovered.  
 Use this playbook to quickly stop or slow down ransomware attacks and critical incidents detected by Illusive in your organization. Upon detection, Sentinel is instructed to use the triggering process information reported by Illusive remove or kill the process. If the triggering process cannot be killed, Sentinel is instructed to isolate the host. These capabilities are available for organizations with CrowdStrike Falcon or Microsoft Defender for Endpoint.

- **Analytic Rule** - Trigger a Sentinel alert upon detecting an Illusive event and create a Sentinel incident. The Sentinel incident will correspond to the Illusive incident and will include all subsequent associated Illusive events. The Illusive solution playbooks require the analytic rule to operate.

<a name="BasicRequirements">
  
## Basic requirements (set up in advance)

To use the Illusive Active Defense solution, you must have the following:


*[Content truncated...]*

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

