# SLP_Feeds_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✗ No |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✗ No ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)

## Schema (58 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SilentPush%5CData%20Connectors%5CSilentPushFeeds/Connector_SilentPush_Feeds_table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| asn | string | Autonomous System Number hosting the indicator. |
| asn_allocation_age | string | Age in days since the ASN was allocated. |
| asn_reputation_score | string | Silent Push reputation score of the ASN. |
| asn_takedown_reputation_score | string | Reputation score of the ASN based on takedown responsiveness. |
| asname | string | Name of the organization that owns the ASN. |
| benign_info_known_benign | string | Whether the indicator is known to be benign. |
| datasource | string | The export category from Silent Push. |
| density | string | Number of domains or hosts sharing the same infrastructure. |
| domain | string | Registered domain of the indicator. |
| domain_urls_results_summary_is_dynamic_domain | bool | Whether the domain is a dynamic DNS domain. |
| domain_urls_results_summary_is_url_shortener | bool | Whether the domain is a URL shortener. |
| domain_urls_results_summary_tranco_rank | string | Tranco popularity rank of the domain. |
| domain_urls_results_summary_tranco_top10k | bool | Whether the domain is in the Tranco top 10,000. |
| domaininfo_age | int | Domain age in days as observed by Silent Push. |
| domaininfo_registrar | string | Registrar of the domain. |
| domaininfo_whois_age | int | Domain age in days based on WHOIS. |
| domaininfo_whois_created_date | datetime | Domain creation date from WHOIS. |
| domaininfo_zone | string | Top-level domain (zone) of the domain. |
| feed | string | Name or ID of the Silent Push feed the indicator came from. |
| feed_category | string | Category of the feed, such as phishing or malware. |
| feed_frequency | int | How often the feed is updated. |
| feed_scope | string | Scope of the feed, such as public or private. |
| host | string | Full hostname of the indicator. |
| indicator | string | The indicator value (domain, IP or host) from the Silent Push feed. |
| indicator_hash | string | Hash that uniquely identifies the indicator. |
| IndicatorType | string | Type of indicator, such as domain, ipv4 or host. |
| ip_diversity_asn_diversity | int | Number of distinct ASNs the domain resolved to. |
| ip_diversity_ip_diversity_all | int | Total number of distinct IPs the domain resolved to. |
| ip_diversity_ip_diversity_groups | int | Number of distinct IP groups the domain resolved to. |
| ip_flags_is_proxy | string | Whether the IP is a known proxy. |
| ip_flags_is_vpn | string | Whether the IP is a known VPN endpoint. |
| ip_flags_proxy_tags | string | Tags for the proxy service linked to the IP. |
| ip_flags_vpn_tags | string | Tags for the VPN service linked to the IP. |
| ip_is_dsl_dynamic | string | Whether the IP is a dynamic DSL or residential address. |
| ip_is_tor_exit_node | string | Whether the IP is a Tor exit node. |
| ip_location_continent_code | string | Continent code of the IP location. |
| ip_location_country_code | string | ISO country code of the IP location. |
| ip_ptr | string | Reverse DNS (PTR) record of the IP. |
| ip_reputation_score | string | Silent Push reputation score of the IP. |
| ipv4 | string | IPv4 address associated with the indicator. |
| last_seen_on | datetime | Time Silent Push last observed the indicator. |
| listing_score | int | Score for how confidently the indicator was listed in the feed. |
| nameservers_density | string | Number of domains using the same nameservers. |
| nameservers_nameserver | string | Nameserver(s) the domain uses. |
| nameservers_tags | string | Tags assigned to the domain's nameservers. |
| ns_reputation_is_parked | bool | Whether the domain uses parking nameservers. |
| ns_reputation_ns_reputation_max | int | Highest reputation score among the domain's nameservers. |
| nschanges_results_summary_ns_entropy_score | real | Entropy score of nameserver changes (higher means more unstable). |
| sinkhole_info_known_sinkhole_ip | string | Whether the IP is a known sinkhole. |
| sp_risk_score | int | Silent Push overall risk score for the indicator. |
| subdomain | string | Subdomain part of the hostname. |
| subnet | string | Network subnet (CIDR) containing the IP. |
| subnet_allocation_age | string | Age in days since the subnet was allocated. |
| subnet_reputation_score | string | Silent Push reputation score of the subnet. |
| tags | string | Tags Silent Push assigned to the indicator. |
| TimeGenerated | datetime | Time the row was ingested into the workspace. |
| uuid | string | Unique ID of the feed record. |
| vendor | string | Vendor that provided the indicator (Silent Push). |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [SilentPush](../solutions/silentpush.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [SilentPush Feeds](../connectors/silentpushfeedsconnectordefinition.md) |  |

---

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

