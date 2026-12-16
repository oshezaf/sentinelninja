# Host_Name_Info_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Content Items](#content-items-using-this-table)

## Schema (62 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/Host_Name_Info_CL.json)

| Column Name | Type |
|:------------|:-----|
| _ResourceId | string |
| Computer | string |
| configs_s | string |
| created_at_t | datetime |
| display_name_s | string |
| host_subtype_s | string |
| host_type_s | string |
| host_version_s | string |
| id_s | string |
| ip_address_s | string |
| legacy_id_s | string |
| mac_address_s | string |
| maintenance_mode_s | string |
| ManagementGroupName | string |
| MG | string |
| ophid_g | string |
| pool_id_s | string |
| RawData | string |
| serial_number_g | string |
| SourceSystem | string |
| tags_host_boot_mode_s | string |
| tags_host_build_version_s | string |
| tags_host_bundled_k3s_s | string |
| tags_host_container_runtime_version_s | string |
| tags_host_cpu_s | string |
| tags_host_deployment_type_s | string |
| tags_host_federation_s | string |
| tags_host_geoip2_latitude_s | string |
| tags_host_geoip2_longitude_s | string |
| tags_host_grid_name_s | string |
| tags_host_gridmaster_ip_s | string |
| tags_host_ha_pair_s | string |
| tags_host_ha_status_s | string |
| tags_host_hardware_id_g | string |
| tags_host_heka_optin_s | string |
| tags_host_host_ip_s | string |
| tags_host_host_name_s | string |
| tags_host_host_subtype_s | string |
| tags_host_hw_s | string |
| tags_host_ipv6_enabled_s | string |
| tags_host_k8s_installed_s | string |
| tags_host_k8s_s | string |
| tags_host_kernel_version_s | string |
| tags_host_license_uid_g | string |
| tags_host_model_no_s | string |
| tags_host_nat_ip_s | string |
| tags_host_nios_role_s | string |
| tags_host_nios_version_s | string |
| tags_host_ophid_g | string |
| tags_host_os_version_s | string |
| tags_host_ovs_s | string |
| tags_host_physical_oid_s | string |
| tags_host_serial_number_g | string |
| tags_host_serial_number_s | string |
| tags_host_virtual_oid_s | string |
| tags_host_virtualization_s | string |
| tags_host_virtualnode_ip_s | string |
| TenantId | string |
| TimeGenerated | datetime |
| timezone_s | string |
| Type | string |
| updated_at_t | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Infoblox](../solutions/infoblox.md)

---

## Content Items Using This Table (1)

### Workbooks (1)

**In solution [Infoblox](../solutions/infoblox.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Infoblox_Workbook](../content/infoblox-infoblox-workbook-0b2c239e.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

