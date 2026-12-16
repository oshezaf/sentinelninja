# DomainTools Iris Investigate for Microsoft Sentinel

*Solution: DomainTools*

<img src="https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/DomainTools.svg" alt="DomainTools Logo" width="75" height="75">

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

---

| Attribute | Value |
|:------------------------|:------|
| **Publisher** | DomainTools |
| **Support Tier** | Partner |
| **Support Link** | [https://www.domaintools.com/support/](https://www.domaintools.com/support/) |
| **Categories** | Security - Automation (SOAR),Security - Threat Intelligence |
| **Version** | 3.2.2 |
| **Author** | DomainTools - memberservices@domaintools.com |
| **First Published** | 2022-10-20 |
| **Last Updated** | 2025-12-14 |
| **Solution Folder** | [DomainTools](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/DomainTools) |
| **Marketplace** | [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/domaintoolsllc1647901527537.domaintools-iris-investigate) · Rating: ★★★★★ 5.0/5 (1 ratings) · Popularity: ⚪ Very Low (0%) |

The [Domaintools Iris investigate](https://www.domaintools.com/products/platform/iris-investigate/) solution for Microsoft Sentinel contains Playbooks that can help Enrich domain & investigate domain, domain risk score, Malicious tags, URL's and DNS from Domain tools. This enriched / investigated information can help drive better analysis in security Operations.

## Data Connectors

**This solution does not include data connectors.**

This solution may contain other components such as analytics rules, workbooks, hunting queries, or playbooks.

## Content Items

This solution includes **9 content item(s)**:

| Content Type | Count |
|:-------------|:------|
| Playbooks | 8 |
| Parsers | 1 |

### Playbooks

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [Domain ASIM Enrichment - DomainTools Iris Enrich](../content/domaintools-domain-asim-enrichment-domaintools-iris-enrich-295aa8dd.md) | Given a domain or set of domains associated with an alert, return all Iris Enrich data for those dom... | - |
| [Domain Enrichment - DomainTools Iris Enrich](../content/domaintools-domain-enrichment-domaintools-iris-enrich-8bdb42c5.md) | Given a domain or set of domains associated with an incident return all Iris Enrich data for those d... | - |
| [Domain Enrichment - DomainTools Iris Investigate](../content/domaintools-domain-enrichment-domaintools-iris-investigate-7f53473e.md) | Given a domain or set of domains associated with an incident return all Iris Investigate data for th... | - |
| [DomainTools DNSDB Co-Located Hosts](../content/domaintools-domaintools-dnsdb-co-located-hosts-765589fa.md) | This playbook uses the Farsight DNSDB connector to automatically enrich Domain's found in the Micros... | - |
| [DomainTools DNSDB Co-Located IP Addresses](../content/domaintools-domaintools-dnsdb-co-located-ip-addresses-3c959133.md) | This playbook uses the Farsight DNSDB connector to automatically enrich IP Addresses found in the Mi... | - |
| [DomainTools DNSDB Historical Hosts](../content/domaintools-domaintools-dnsdb-historical-hosts-332ba622.md) | This playbook uses the Farsight DNSDB connector to automatically enrich Domain's found in the Micros... | - |
| [DomainTools DNSDB Historical IP Addresses](../content/domaintools-domaintools-dnsdb-historical-ip-addresses-2dabe7ea.md) | This playbook uses the Farsight DNSDB connector to automatically enrich IP Addresses found in the Mi... | - |
| [IP Enrichment - DomainTools Parsed Whois](../content/domaintools-ip-enrichment-domaintools-parsed-whois-4d83f33b.md) | This playbook uses the DomainTools Parsed Whois API. Given a ip address or set of ip addresses assoc... | - |

### Parsers

| Name | Description | Tables Used |
|:-----|:------------|:------------|
| [DomainToolsDNS](../parsers/domaintoolsdns.md) | - | - |

## Release Notes

| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History**                                                        |
|-------------|--------------------------------|---------------------------------------------------------------------------|
| 3.2.2       | 04-12-2026                     | EnrichDomain saves to DomainToolsDomainEnrichment_CL with the Logs Ingestion API and the Function App's managed identity (the HTTP Data Collector API is retired); the ASIM DNS playbook no longer needs the workspace key. EnrichDomain fixes: IP addresses and bare suffixes are no longer sent to Iris Enrich, 100 domains per request, network errors and missing fields handled, duplicate SSL fields removed, a failed save returns an error. |
| 3.0.0       | 29-01-2024                     | App insights to LA change in data connector and repackage                 |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Solutions Index](../solutions-index.md)

