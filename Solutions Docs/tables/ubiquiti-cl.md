# Ubiquiti_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (2)

This table is used by the following solutions:

- [CustomLogsAma](../solutions/customlogsama.md)
- [Ubiquiti UniFi](../solutions/ubiquiti-unifi.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Custom logs via AMA](../connectors/customlogsviaama.md) |  |
| [[Deprecated] Ubiquiti UniFi](../connectors/ubiquitiunifi.md) |  |

---

## Content Items Using This Table (32)

### Analytic Rules (10)

**In solution [Ubiquiti UniFi](../solutions/ubiquiti-unifi.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Ubiquiti - Connection to known malicious IP or C2](../content/ubiquiti-unifi-ubiquiti-connection-to-known-malicious-ip-or-c2-db60ca0b-b668-439b-b889-b63b57ef20fb-badbf4fb.md) |  |
| [Ubiquiti - Large ICMP to external server](../content/ubiquiti-unifi-ubiquiti-large-icmp-to-external-server-6df85d74-e32f-4b71-80e5-bfe2af00be1c-7ddb3e88.md) |  |
| [Ubiquiti - Possible connection to cryptominning pool](../content/ubiquiti-unifi-ubiquiti-possible-connection-to-cryptominning-pool-7feb3c32-2a11-4eb8-a2d7-e3792b31cb80-50d86ef3.md) |  |
| [Ubiquiti - RDP from external source](../content/ubiquiti-unifi-ubiquiti-rdp-from-external-source-95d5ca9b-72c5-4b80-ad5c-b6401cdc5e08-2fdfabe6.md) |  |
| [Ubiquiti - SSH from external source](../content/ubiquiti-unifi-ubiquiti-ssh-from-external-source-0998a19d-8451-4cdd-8493-fc342816a197-6a7a7a6d.md) |  |
| [Ubiquiti - Unknown MAC Joined AP](../content/ubiquiti-unifi-ubiquiti-unknown-mac-joined-ap-9757cee3-1a6c-4d8e-a968-3b7e48ded690-196f3c7f.md) |  |
| [Ubiquiti - Unusual DNS connection](../content/ubiquiti-unifi-ubiquiti-unusual-dns-connection-14a23ded-7fb9-48ee-ba39-859517a49b51-9aaba436.md) |  |
| [Ubiquiti - Unusual FTP connection to external server](../content/ubiquiti-unifi-ubiquiti-unusual-ftp-connection-to-external-server-fd200125-9d57-4838-85ca-6430c63e4e5d-50cb0928.md) |  |
| [Ubiquiti - Unusual traffic](../content/ubiquiti-unifi-ubiquiti-unusual-traffic-31e868c0-91d3-40eb-accc-3fa73aa96f8e-8875bc63.md) |  |
| [Ubiquiti - connection to non-corporate DNS server](../content/ubiquiti-unifi-ubiquiti-connection-to-non-corporate-dns-server-fe232837-9bdc-4e2b-8c08-cdac2610eed3-fc9a2479.md) |  |

### Defender Custom Detections (10)

**In solution [Ubiquiti UniFi](../solutions/ubiquiti-unifi.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Ubiquiti - Connection to known malicious IP or C2](../content/ubiquiti-unifi-ubiquiti-connection-to-known-malicious-ip-or-c2-xdr-db60ca0b-b668-439b-b889-b63b57ef20fb-2d5b5d84.md) |  |
| [Ubiquiti - Large ICMP to external server](../content/ubiquiti-unifi-ubiquiti-large-icmp-to-external-server-xdr-6df85d74-e32f-4b71-80e5-bfe2af00be1c-01918905.md) |  |
| [Ubiquiti - Possible connection to cryptomining pool](../content/ubiquiti-unifi-ubiquiti-possible-connection-to-cryptomining-pool-xdr-7feb3c32-2a11-4eb8-a2d7-e3792b31cb80-85101619.md) |  |
| [Ubiquiti - RDP from external source](../content/ubiquiti-unifi-ubiquiti-rdp-from-external-source-xdr-95d5ca9b-72c5-4b80-ad5c-b6401cdc5e08-9f796634.md) |  |
| [Ubiquiti - SSH from external source](../content/ubiquiti-unifi-ubiquiti-ssh-from-external-source-xdr-0998a19d-8451-4cdd-8493-fc342816a197-526aa4d2.md) |  |
| [Ubiquiti - Unknown MAC Joined AP](../content/ubiquiti-unifi-ubiquiti-unknown-mac-joined-ap-xdr-9757cee3-1a6c-4d8e-a968-3b7e48ded690-826eaee7.md) |  |
| [Ubiquiti - Unusual DNS connection](../content/ubiquiti-unifi-ubiquiti-unusual-dns-connection-xdr-14a23ded-7fb9-48ee-ba39-859517a49b51-b051481b.md) |  |
| [Ubiquiti - Unusual FTP connection to external server](../content/ubiquiti-unifi-ubiquiti-unusual-ftp-connection-to-external-server-xdr-fd200125-9d57-4838-85ca-6430c63e4e5d-f0665a4f.md) |  |
| [Ubiquiti - Unusual traffic](../content/ubiquiti-unifi-ubiquiti-unusual-traffic-xdr-31e868c0-91d3-40eb-accc-3fa73aa96f8e-541a0c7f.md) |  |
| [Ubiquiti - connection to non-corporate DNS server](../content/ubiquiti-unifi-ubiquiti-connection-to-non-corporate-dns-server-xdr-fe232837-9bdc-4e2b-8c08-cdac2610eed3-6920882b.md) |  |

### Hunting Queries (10)

**In solution [Ubiquiti UniFi](../solutions/ubiquiti-unifi.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Ubiquiti - DNS requests timed out](../content/ubiquiti-unifi-ubiquiti-dns-requests-timed-out-1e55cd44-36ee-47c5-98e6-7d6bb5f9cb37-1fe35e7f.md) |  |
| [Ubiquiti - Hidden internal DNS server](../content/ubiquiti-unifi-ubiquiti-hidden-internal-dns-server-2ad0b4eb-cc60-4d81-9fbe-d1d6f5f6da3a-a067e99e.md) |  |
| [Ubiquiti - Rare internal ports](../content/ubiquiti-unifi-ubiquiti-rare-internal-ports-cb1b48ad-141e-4349-bc12-59d05dec949f-638d49e1.md) |  |
| [Ubiquiti - Top blocked destinations](../content/ubiquiti-unifi-ubiquiti-top-blocked-destinations-c10b0205-0cba-4701-abe0-77d540aa327e-eb70a198.md) |  |
| [Ubiquiti - Top blocked external services](../content/ubiquiti-unifi-ubiquiti-top-blocked-external-services-1711aa1d-fd4f-4142-ba4e-4f959a43783d-1d01fd9c.md) |  |
| [Ubiquiti - Top blocked internal services](../content/ubiquiti-unifi-ubiquiti-top-blocked-internal-services-f81cdd1a-9d8b-4a64-8a11-68d11e9ce9a3-e64de684.md) |  |
| [Ubiquiti - Top blocked sources](../content/ubiquiti-unifi-ubiquiti-top-blocked-sources-d306cfb0-cabf-4fd8-ad93-a8002129974e-d7bd1447.md) |  |
| [Ubiquiti - Top firewall rules](../content/ubiquiti-unifi-ubiquiti-top-firewall-rules-c7bb439e-fb88-4ca2-bbc3-47779ac42a22-66e1fc3c.md) |  |
| [Ubiquiti - Unusual number of subdomains for top level domain (TLD)](../content/ubiquiti-unifi-ubiquiti-unusual-number-of-subdomains-for-top-level-domain-tld-5bf4b982-a9e6-4877-b2c0-bdbe4d0f27db-d04fad1b.md) |  |
| [Ubiquiti - Vulnerable devices](../content/ubiquiti-unifi-ubiquiti-vulnerable-devices-e51aa189-40cc-465c-89eb-cb22db2f53ca-d18bf8dc.md) |  |

### Workbooks (1)

**In solution [Ubiquiti UniFi](../solutions/ubiquiti-unifi.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Ubiquiti](../content/ubiquiti-unifi-ubiquiti-d31b17b9.md) |  |

### Defender Workbooks (1)

**In solution [Ubiquiti UniFi](../solutions/ubiquiti-unifi.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Ubiquiti UniFi](../content/ubiquiti-unifi-ubiquiti-unifi-f7028067-0d56-5b9b-b4ce-a85311a700fb-59611379.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [UbiquitiAuditEvent](../parsers/ubiquitiauditevent.md) | [Ubiquiti UniFi](../solutions/ubiquiti-unifi.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

