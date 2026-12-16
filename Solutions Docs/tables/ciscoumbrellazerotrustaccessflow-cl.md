# CiscoUmbrellaZeroTrustAccessFlow_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Ingestion API Supported** | ✓ Yes |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (28 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CiscoUmbrella%5CData%20Connectors%5CCiscoUmbrella_CCP/CiscoUmbrellaZeroTrustAccessFlow_table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AppConnectorGroupId | string | The group ID of the App Connector. |
| AppConnectorId | string | The ID of the App Connector. |
| ConnectionFailureReason | string | The error codes for failed connection requests. |
| ConnectionStatus | string | The status of the request to connect to the private resource. Valid values are: Connected, Reset, Terminated, or Unknown. |
| EgressIp | string | The egress IP address is not included in the flow logs and appears as empty. However, it can be found in the ZTA logs using the same transaction ID. |
| EgressPort | string | The egress port number of the network where the request originated. |
| EnforcedBy | string | The Secure Access component or service that enforced the policy or control related to this event (e.g., Firewall, Web Proxy). |
| EventType | string | The type of flow event. |
| FtdEnforcementId | string | The unique identifier of the enforcement action taken by a Firepower Threat Defense (FTD) device integrated with Secure Access. |
| FtdEnforcementName | string | The name or type of enforcement action taken by a FTD device integrated with Secure Access (e.g., Malware Block, URL Category Block). |
| HeadendType | string | The type of the headend. Valid values are: CLAP or BAP. |
| HostName | string | The hostname of the user device. |
| IdentityEmail | string | The email address of the Active Directory user. |
| IdentityLabels | string | The list of labels for the identity. |
| IdentityTypeLabels | string | The label of the identity type. |
| MspOrganizationId | string | The Secure Access organization ID of the parent managed service provider. |
| NtGroupId | string | The tunnel ID associated with this request. |
| OrganizationId | string | The Secure Access organization ID. |
| PrivateResourceGroupId | string | The ID if the rule matched is based on the private application group. |
| PrivateResourceId | string | The ID that Secure Access assigns to the customer-defined private application. |
| RuleId | string | The ID of the access rule. |
| RulesetId | string | The ID of the ruleset. |
| RxBytes | string | The number of bytes received during the session. |
| TimeGenerated | datetime |  |
| Timestamp | string | The date and time of the ZTA event, expressed as a UTC-formatted string. |
| TransactionId | string | Universally unique identifier (UUID) of the transaction associated with the event. |
| TxBytes | string | The number of bytes transmitted or sent during the session. |
| ZtaSourcePort | string | The port number used by the Zero Trust proxy service to connect to an unmanaged device requesting a connection to a private resource. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [CiscoUmbrella](../solutions/ciscoumbrella.md)

## Connectors (3)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Cisco Umbrella (via Codeless Connector Framework)](../connectors/ciscoumbrellaconnector.md) |  |
| [Cisco Cloud Security](../connectors/ciscoumbrelladataconnector.md) |  |
| [Cisco Cloud Security (using elastic premium plan)](../connectors/ciscoumbrelladataconnectorelasticpremium.md) |  |

---

## Content Items Using This Table (42)

### Analytic Rules (20)

**In solution [CiscoUmbrella](../solutions/ciscoumbrella.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cisco Cloud Security - Connection to Unpopular Website Detected](../content/ciscoumbrella-cisco-cloud-security-connection-to-unpopular-website-detected-75297f62-10a8-4fc1-9b2a-12f25c6f05a7-c775740f.md) |  |
| [Cisco Cloud Security - Connection to non-corporate private network](../content/ciscoumbrella-cisco-cloud-security-connection-to-non-corporate-private-network-c9b6d281-b96b-4763-b728-9a04b9fe1246-dc2431a8.md) |  |
| [Cisco Cloud Security - Crypto Miner User-Agent Detected](../content/ciscoumbrella-cisco-cloud-security-crypto-miner-user-agent-detected-b619d1f1-7f39-4c7e-bf9e-afbb46457997-483ca4a0.md) |  |
| [Cisco Cloud Security - Empty User Agent Detected](../content/ciscoumbrella-cisco-cloud-security-empty-user-agent-detected-2b328487-162d-4034-b472-59f1d53684a1-2a2d02f5.md) |  |
| [Cisco Cloud Security - Hack Tool User-Agent Detected](../content/ciscoumbrella-cisco-cloud-security-hack-tool-user-agent-detected-8d537f3c-094f-430c-a588-8a87da36ee3a-d0f46ed9.md) |  |
| [Cisco Cloud Security - Rare User Agent Detected](../content/ciscoumbrella-cisco-cloud-security-rare-user-agent-detected-8c8de3fa-6425-4623-9cd9-45de1dd0569a-05b10328.md) |  |
| [Cisco Cloud Security - Request Allowed to harmful/malicious URI category](../content/ciscoumbrella-cisco-cloud-security-request-allowed-to-harmful-malicious-uri-category-d6bf1931-b1eb-448d-90b2-de118559c7ce-e2a8343a.md) |  |
| [Cisco Cloud Security - Request to blocklisted file type](../content/ciscoumbrella-cisco-cloud-security-request-to-blocklisted-file-type-de58ee9e-b229-4252-8537-41a4c2f4045e-4fbd74eb.md) |  |
| [Cisco Cloud Security - URI contains IP address](../content/ciscoumbrella-cisco-cloud-security-uri-contains-ip-address-ee1818ec-5f65-4991-b711-bcf2ab7e36c3-8213dfcd.md) |  |
| [Cisco Cloud Security - Windows PowerShell User-Agent Detected](../content/ciscoumbrella-cisco-cloud-security-windows-powershell-user-agent-detected-b12b3dab-d973-45af-b07e-e29bb34d8db9-9add09cc.md) |  |

**GitHub Only:**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Cisco Umbrella - Connection to Unpopular Website Detected](../content/github-only-cisco-umbrella-connection-to-unpopular-website-detected-75297f62-10a8-4fc1-9b2a-12f25c6f05a7-f1ef1f4f.md) |  |
| [Cisco Umbrella - Connection to non-corporate private network](../content/github-only-cisco-umbrella-connection-to-non-corporate-private-network-c9b6d281-b96b-4763-b728-9a04b9fe1246-d0eaf302.md) |  |
| [Cisco Umbrella - Crypto Miner User-Agent Detected](../content/github-only-cisco-umbrella-crypto-miner-user-agent-detected-b619d1f1-7f39-4c7e-bf9e-afbb46457997-0f9ddd1e.md) |  |
| [Cisco Umbrella - Empty User Agent Detected](../content/github-only-cisco-umbrella-empty-user-agent-detected-2b328487-162d-4034-b472-59f1d53684a1-905ba02a.md) |  |
| [Cisco Umbrella - Hack Tool User-Agent Detected](../content/github-only-cisco-umbrella-hack-tool-user-agent-detected-8d537f3c-094f-430c-a588-8a87da36ee3a-e3f1aadd.md) |  |
| [Cisco Umbrella - Rare User Agent Detected](../content/github-only-cisco-umbrella-rare-user-agent-detected-8c8de3fa-6425-4623-9cd9-45de1dd0569a-0e96a6a6.md) |  |
| [Cisco Umbrella - Request Allowed to harmful/malicious URI category](../content/github-only-cisco-umbrella-request-allowed-to-harmful-malicious-uri-category-d6bf1931-b1eb-448d-90b2-de118559c7ce-7f7031e1.md) |  |
| [Cisco Umbrella - Request to blocklisted file type](../content/github-only-cisco-umbrella-request-to-blocklisted-file-type-de58ee9e-b229-4252-8537-41a4c2f4045e-098588eb.md) |  |
| [Cisco Umbrella - URI contains IP address](../content/github-only-cisco-umbrella-uri-contains-ip-address-ee1818ec-5f65-4991-b711-bcf2ab7e36c3-33d6f7f0.md) |  |
| [Cisco Umbrella - Windows PowerShell User-Agent Detected](../content/github-only-cisco-umbrella-windows-powershell-user-agent-detected-b12b3dab-d973-45af-b07e-e29bb34d8db9-f6bce1e2.md) |  |

### Defender Custom Detections (10)

**In solution [CiscoUmbrella](../solutions/ciscoumbrella.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Cisco Cloud Security - Connection to Unpopular Website Detected](../content/ciscoumbrella-cisco-cloud-security-connection-to-unpopular-website-detected-xdr-75297f62-10a8-4fc1-9b2a-12f25c6f05a7-b36c1e4e.md) |  |
| [Cisco Cloud Security - Connection to non-corporate private network](../content/ciscoumbrella-cisco-cloud-security-connection-to-non-corporate-private-network-xdr-c9b6d281-b96b-4763-b728-9a04b9fe1246-188eed66.md) |  |
| [Cisco Cloud Security - Crypto Miner User-Agent Detected](../content/ciscoumbrella-cisco-cloud-security-crypto-miner-user-agent-detected-xdr-b619d1f1-7f39-4c7e-bf9e-afbb46457997-df5343cd.md) |  |
| [Cisco Cloud Security - Empty User Agent Detected](../content/ciscoumbrella-cisco-cloud-security-empty-user-agent-detected-xdr-2b328487-162d-4034-b472-59f1d53684a1-934d4aff.md) |  |
| [Cisco Cloud Security - Hack Tool User-Agent Detected](../content/ciscoumbrella-cisco-cloud-security-hack-tool-user-agent-detected-xdr-8d537f3c-094f-430c-a588-8a87da36ee3a-c62f96c5.md) |  |
| [Cisco Cloud Security - Rare User Agent Detected](../content/ciscoumbrella-cisco-cloud-security-rare-user-agent-detected-xdr-8c8de3fa-6425-4623-9cd9-45de1dd0569a-b098f2bd.md) |  |
| [Cisco Cloud Security - Request Allowed to harmful/malicious URI category](../content/ciscoumbrella-cisco-cloud-security-request-allowed-to-harmful-malicious-uri-category-xdr-d6bf1931-b1eb-448d-90b2-de118559c7ce-90c7c228.md) |  |
| [Cisco Cloud Security - Request to blocklisted file type](../content/ciscoumbrella-cisco-cloud-security-request-to-blocklisted-file-type-xdr-de58ee9e-b229-4252-8537-41a4c2f4045e-13c6d6e7.md) |  |
| [Cisco Cloud Security - URI contains IP address](../content/ciscoumbrella-cisco-cloud-security-uri-contains-ip-address-xdr-ee1818ec-5f65-4991-b711-bcf2ab7e36c3-a8d57424.md) |  |
| [Cisco Cloud Security - Windows PowerShell User-Agent Detected](../content/ciscoumbrella-cisco-cloud-security-windows-powershell-user-agent-detected-xdr-b12b3dab-d973-45af-b07e-e29bb34d8db9-67a11f3a.md) |  |

### Hunting Queries (10)

**In solution [CiscoUmbrella](../solutions/ciscoumbrella.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Cisco Cloud Security - 'Blocked' User-Agents.](../content/ciscoumbrella-cisco-cloud-security-'blocked'-user-agents.-22e5e573-409b-433f-91de-50d6f0ad5a9e-d7476629.md) |  |
| [Cisco Cloud Security - Anomalous FQDNs for domain](../content/ciscoumbrella-cisco-cloud-security-anomalous-fqdns-for-domain-c92741e6-8454-40bb-8830-069cb86946c6-b4d4c808.md) |  |
| [Cisco Cloud Security - DNS Errors.](../content/ciscoumbrella-cisco-cloud-security-dns-errors.-26aebe0d-9a4f-456d-bbb9-9f4c9c5d28ca-a2f4149b.md) |  |
| [Cisco Cloud Security - DNS requests to unreliable categories.](../content/ciscoumbrella-cisco-cloud-security-dns-requests-to-unreliable-categories.-bd1457df-3e81-4218-a079-0963200c8d67-c9326256.md) |  |
| [Cisco Cloud Security - High values of Uploaded Data](../content/ciscoumbrella-cisco-cloud-security-high-values-of-uploaded-data-975419eb-7041-419c-b8f0-c4bf513cf2b2-3ace2cb5.md) |  |
| [Cisco Cloud Security - Higher values of count of the Same BytesIn size](../content/ciscoumbrella-cisco-cloud-security-higher-values-of-count-of-the-same-bytesin-size-55393e5b-3f7e-4d40-85e5-38ef9ecd8484-b9761e9f.md) |  |
| [Cisco Cloud Security - Possible connection to C2.](../content/ciscoumbrella-cisco-cloud-security-possible-connection-to-c2.-85421f18-2de4-42ff-9ef4-058924dcb1bf-efd3c537.md) |  |
| [Cisco Cloud Security - Possible data exfiltration](../content/ciscoumbrella-cisco-cloud-security-possible-data-exfiltration-497d7250-87e1-49b1-a096-94f61c7ade9c-1d6ee98c.md) |  |
| [Cisco Cloud Security - Proxy 'Allowed' to unreliable categories.](../content/ciscoumbrella-cisco-cloud-security-proxy-'allowed'-to-unreliable-categories.-daf2f3cf-0f0d-45c1-b428-3c23d643859b-b99f1692.md) |  |
| [Cisco Cloud Security - Requests to uncategorized resources](../content/ciscoumbrella-cisco-cloud-security-requests-to-uncategorized-resources-de2ec986-ee24-465f-adf2-b718997074c1-635d0044.md) |  |

### Workbooks (1)

**In solution [CiscoUmbrella](../solutions/ciscoumbrella.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [CiscoUmbrella](../content/ciscoumbrella-ciscoumbrella-dcc07ffb.md) |  |

### Defender Workbooks (1)

**In solution [CiscoUmbrella](../solutions/ciscoumbrella.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [CiscoUmbrella](../content/ciscoumbrella-ciscoumbrella-9a5bedbb-9a68-52e7-a6bd-e40a45fa84a0-a83b7cfe.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [Cisco_Umbrella](../parsers/cisco-umbrella.md) | [CiscoUmbrella](../solutions/ciscoumbrella.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

