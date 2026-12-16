# VMware ESXi

*Solution: VMWareESXi*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/Azure_Sentinel.svg" alt="VMWareESXi Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | Microsoft Corporation |
| **Support Tier** | Microsoft |
| **Support Link** | [https://support.microsoft.com](https://support.microsoft.com) |
| **Categories** | IT Operations |
| **Version** | 3.2.2 |
| **Author** | Microsoft - support@microsoft.com |
| **First Published** | 2022-01-12 |
| **Last Updated** | 2026-10-26 |
| **Solution Folder** | [VMWareESXi](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/VMWareESXi) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/azuresentinel.azure-sentinel-solution-vmwareesxi) · Rating: ★★★★★ 5.0/5 (1 ratings) · Popularity: 🔵 Medium (68%) |
| **Pre-requisites** | [Syslog](syslog.md) |

The VMware ESXi solution for Microsoft Sentinel enables you to ingest VMWare ESXi logs into Microsoft Sentinel.

 This solution is dependent on the Syslog solution containing the Syslog via AMA connector to collect the logs. The Syslog  solution will be installed as part of this solution installation. 

 **NOTE**: Microsoft recommends installation of Syslog via AMA Connector. Legacy connector uses the Log Analytics agent which were deprecated on **Aug 31, 2024.** Using MMA and AMA on same machine can cause log duplication and extra ingestion cost [more details](https://learn.microsoft.com/en-us/azure/sentinel/ama-migrate).

## Contents

- [Pre-requisites](#pre-requisites)
- [Data Connectors](#data-connectors)
- [Tables Used](#tables-used)
- [Content Items](#content-items)

## Pre-requisites

This solution depends on **1 other solution(s)**:

| Solution |
|:---------|
| [Syslog](syslog.md) |

## Data Connectors

This solution has **1 discovered data connector(s)⚠️** (not in Solution definition):

- [[Deprecated] VMware ESXi](../connectors/vmwareesxi.md) ⚠️

Connectors from dependency solutions:

- [Syslog via Legacy Agent](../connectors/syslog.md) *(dependency on [Syslog](syslog.md))*
- [Syslog via AMA](../connectors/syslogama.md) *(dependency on [Syslog](syslog.md))*

> 🔍 **Discovered:** This item was discovered by scanning the solution folder but is not listed in the Solution JSON file.

## Tables Used

This solution uses **1 table(s)**:

| Table | Used By Connectors | Used By Content |
|-------|-------------------|----------------|
| [`Syslog`](../tables/syslog.md) | [Syslog via AMA](../connectors/syslogama.md) (dependency), [Syslog via Legacy Agent](../connectors/syslog.md) (dependency), [[Deprecated] VMware ESXi](../connectors/vmwareesxi.md) | Analytics, Custom Detection, Defender Workbook, Hunting, Workbooks |

## Content Items

This solution includes **41 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Analytic Rules | 14 |
| Custom Detection | 14 |
| Hunting Queries | 10 |
| Workbooks | 1 |
| Defender Workbook | 1 |
| Parsers | 1 |

### Analytic Rules

| Name | Severity | Tactics | Tables Used |
|:-----|:---------|:--------|:------------|
| [VMware ESXi - Dormant VM started](../content/vmwareesxi-vmware-esxi-dormant-vm-started-4cdcd5d8-89df-4076-a917-bc50abb9f2ab-af0d35be.md) | Medium | InitialAccess | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Low patch disk space](../content/vmwareesxi-vmware-esxi-low-patch-disk-space-48d992ba-d404-4159-a8c6-46f51d1325c7-d606fa04.md) | Medium | Impact | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Low temp directory space](../content/vmwareesxi-vmware-esxi-low-temp-directory-space-2ee727f7-b7c2-4034-b6c9-d245d5a29343-01b9a2e3.md) | Medium | Impact | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Multiple Failed Shell Login via SSH](../content/vmwareesxi-vmware-esxi-multiple-failed-shell-login-via-ssh-22d177d5-588c-4f1a-a332-2695f52079bb-73ceb2c6.md) | Medium | CredentialAccess | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Multiple VMs stopped](../content/vmwareesxi-vmware-esxi-multiple-vms-stopped-5fe1af14-cd40-48ff-b581-3a12a1f90785-2049eb67.md) | Medium | Impact | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Multiple new VMs started](../content/vmwareesxi-vmware-esxi-multiple-new-vms-started-bdea247f-7d17-498c-ac0e-c7e764cbdbbe-e942b8fc.md) | Medium | InitialAccess | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - New VM started](../content/vmwareesxi-vmware-esxi-new-vm-started-0f4a80de-344f-47c0-bc19-cb120c59b6f0-6ed7a94d.md) | Medium | InitialAccess | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Root impersonation](../content/vmwareesxi-vmware-esxi-root-impersonation-23a3cf72-9497-408e-8144-87958a60d31a-78e3904d.md) | Medium | PrivilegeEscalation | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Root login](../content/vmwareesxi-vmware-esxi-root-login-deb448a8-6a9d-4f8c-8a95-679a0a2cd62c-ca0d0073.md) | High | InitialAccess, PrivilegeEscalation | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Root password changed](../content/vmwareesxi-vmware-esxi-root-password-changed-17b0ea43-5aeb-4dc4-ac3a-be84acb8d5b7-383072d3.md) | High | InitialAccess, Persistence, DefenseEvasion | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - SSH Enable on ESXi Host](../content/vmwareesxi-vmware-esxi-ssh-enable-on-esxi-host-4f5b5d79-ff4e-4edd-ae3e-9e1187f0b924-c8072416.md) | High | LateralMovement | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Shared or stolen root account](../content/vmwareesxi-vmware-esxi-shared-or-stolen-root-account-9c496d6c-42a3-4896-9b6c-00254386928f-dde0a49e.md) | High | InitialAccess, PrivilegeEscalation | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Unexpected disk image](../content/vmwareesxi-vmware-esxi-unexpected-disk-image-395c5560-ddc2-45b2-aafe-2e3f64528d3d-a62a6484.md) | Medium | Impact | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - VM stopped](../content/vmwareesxi-vmware-esxi-vm-stopped-43889f30-7bce-4d8a-93bb-29c9615ca8dd-fefd1315.md) | Medium | Impact | [`Syslog`](../tables/syslog.md) |

### Custom Detection

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [VMware ESXi - Dormant VM started](../content/vmwareesxi-vmware-esxi-dormant-vm-started-xdr-4cdcd5d8-89df-4076-a917-bc50abb9f2ab-4d6c9f36.md) | 'Detects when dormant VM was started.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Low patch disk space](../content/vmwareesxi-vmware-esxi-low-patch-disk-space-xdr-48d992ba-d404-4159-a8c6-46f51d1325c7-464661b4.md) | 'This rule is triggered when low patch disk store space is detected.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Low temp directory space](../content/vmwareesxi-vmware-esxi-low-temp-directory-space-xdr-2ee727f7-b7c2-4034-b6c9-d245d5a29343-a4815b96.md) | 'This rule is triggered when temp directory space is detected.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Multiple Failed Shell Login via SSH](../content/vmwareesxi-vmware-esxi-multiple-failed-shell-login-via-ssh-xdr-22d177d5-588c-4f1a-a332-2695f52079bb-f8b53044.md) | Identifies a failed ESXi Shell login via SSH in a short TimeFrame. This could be suspicious activity... | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Multiple VMs stopped](../content/vmwareesxi-vmware-esxi-multiple-vms-stopped-xdr-5fe1af14-cd40-48ff-b581-3a12a1f90785-1a15bb38.md) | 'Detects when multiple VMs were stopped by user.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Multiple new VMs started](../content/vmwareesxi-vmware-esxi-multiple-new-vms-started-xdr-bdea247f-7d17-498c-ac0e-c7e764cbdbbe-9883930d.md) | 'Detects when multiple new VMs were started.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - New VM started](../content/vmwareesxi-vmware-esxi-new-vm-started-xdr-0f4a80de-344f-47c0-bc19-cb120c59b6f0-17e4ef21.md) | 'Detects when new VM was started.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Root impersonation](../content/vmwareesxi-vmware-esxi-root-impersonation-xdr-23a3cf72-9497-408e-8144-87958a60d31a-31853188.md) | 'Detects when root impersonation occurs.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Root login](../content/vmwareesxi-vmware-esxi-root-login-xdr-deb448a8-6a9d-4f8c-8a95-679a0a2cd62c-7c86fec3.md) | 'Detects when root user login from uncommon IP address.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Root password changed](../content/vmwareesxi-vmware-esxi-root-password-changed-xdr-17b0ea43-5aeb-4dc4-ac3a-be84acb8d5b7-9d93de44.md) | 'Detects when root user password is changed.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - SSH Enable on ESXi Host](../content/vmwareesxi-vmware-esxi-ssh-enable-on-esxi-host-xdr-4f5b5d79-ff4e-4edd-ae3e-9e1187f0b924-6dc3527f.md) | 'Detects when vim-cmd is used to enable SSH on an ESXi host' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Shared or stolen root account](../content/vmwareesxi-vmware-esxi-shared-or-stolen-root-account-xdr-9c496d6c-42a3-4896-9b6c-00254386928f-231a0c47.md) | 'Detects when shared or stolen root account.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - Unexpected disk image](../content/vmwareesxi-vmware-esxi-unexpected-disk-image-xdr-395c5560-ddc2-45b2-aafe-2e3f64528d3d-799b4b07.md) | 'Detects unexpected disk image for VM.' | [`Syslog`](../tables/syslog.md) *(read)* |
| [VMware ESXi - VM stopped](../content/vmwareesxi-vmware-esxi-vm-stopped-xdr-43889f30-7bce-4d8a-93bb-29c9615ca8dd-172d8e63.md) | 'Detects when VM was stopped.' | [`Syslog`](../tables/syslog.md) *(read)* |

### Hunting Queries

| Name | Tactics | Tables Used |
|:-----|:--------|:------------|
| [VMware ESXi - Download errors](../content/vmwareesxi-vmware-esxi-download-errors-6702f91d-c764-497b-8d67-1cce8a33b895-040e68b2.md) | InitialAccess | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - List of dormant users.](../content/vmwareesxi-vmware-esxi-list-of-dormant-users.-a0f32708-e6fb-427f-94d2-b09cf64acdf8-1dadc601.md) | InitialAccess | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - List of powered off VMs](../content/vmwareesxi-vmware-esxi-list-of-powered-off-vms-b8d23b5d-3fb0-4265-9f4f-8878bc87471d-e2ff8382.md) | Impact | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - List of powered on VMs](../content/vmwareesxi-vmware-esxi-list-of-powered-on-vms-9148aa96-1480-4150-9ed7-bacaae322260-8d5bc41f.md) | InitialAccess | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - List of unused VMs](../content/vmwareesxi-vmware-esxi-list-of-unused-vms-d69f0373-f424-4f17-a34a-8379974fec6e-3f08bd25.md) | InitialAccess | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - List of virtual disks (images)](../content/vmwareesxi-vmware-esxi-list-of-virtual-disks-images-9a90ccdd-2091-447f-bea2-e8a5125c8dde-c04cd3c3.md) | Impact | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - NFC download activities](../content/vmwareesxi-vmware-esxi-nfc-download-activities-b5424011-314b-4ddc-95db-12d2b6f1ce96-eec0ef56.md) | InitialAccess | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Root logins](../content/vmwareesxi-vmware-esxi-root-logins-e04a7f8e-1a47-4390-943d-a6cabbf4ec6e-a35f9c9c.md) | InitialAccess, PrivilegeEscalation | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - Root logins failures](../content/vmwareesxi-vmware-esxi-root-logins-failures-fc6c0440-1bb6-4661-89e9-4cb2c8f1e5e2-48dd363d.md) | InitialAccess, PrivilegeEscalation | [`Syslog`](../tables/syslog.md) |
| [VMware ESXi - VM high resource load](../content/vmwareesxi-vmware-esxi-vm-high-resource-load-3467bb11-7cbf-49f7-9e71-c3d0da327af5-9c6a697a.md) | Impact | [`Syslog`](../tables/syslog.md) |

### Workbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [VMWareESXi](../content/vmwareesxi-vmwareesxi-a632a286.md) | - | [`Syslog`](../tables/syslog.md) |

### Defender Workbook

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [VMware ESXi](../content/vmwareesxi-vmware-esxi-98b5cf63-b549-5223-822e-9981b56934a0-8f455c47.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [VMwareESXi](../parsers/vmwareesxi.md) | - | [`Syslog`](../tables/syslog.md) *(read)* |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                     |
|-------------|--------------------------------|------------------------------------------------------------------------|
| 3.2.2       | 22-10-2026                     | Added Microsoft Defender XDR **Custom Detections** and **Workbook** migration support. |
| 3.0.6       | 25-09-2026                     | Remove broken VMware ESXi link. <br>  Update outdated API versions.    |
| 3.0.5       | 03-11-2025                     | Added new **Analytic Rule** (VMware ESXi - Root change password) and (VMware ESXi - Multiple Failed SSH Login)      |
| 3.0.4       | 09-10-2025                     | Added new **Analytic Rule** (VMware ESXi - SSH Enable on ESXi Host)    |
| 3.0.3       | 02-12-2024                     | Removed Deprecated **Data connectors**                                 |
| 3.0.2       | 01-08-2024                     | Update **Parser** as part of Syslog migration                          |
|             |                                | Deprecating data connectors                                            |
| 3.0.1       | 30-04-2024                     | Repackaged for parser name issue                                       |
| 3.0.0       | 15-04-2024                     | Updated **Parser** VMwareESXi.yaml to automatic update applicable logs |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

