# DeviceFileCertificateInfo

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

Certificate information of signed files obtained from certificate verification events on endpoints

| Attribute | Value |
|:----------|:------|
| **Category** | MDE |
| **Basic Logs Eligible** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Supports Transformations** | ✓ Yes ([source](https://learn.microsoft.com/azure/azure-monitor/reference/tables-features)) |
| **Ingestion API Supported** | ✗ No |
| **Lake-Only Ingestion** | ✓ Yes |
| **Azure Monitor Tables Reference** | [View Documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/devicefilecertificateinfo) |
| **Defender XDR Advanced Hunting Schema** | [View Documentation](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-DeviceFileCertificateInfo-table) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)

## Schema (24 columns)

**Source:** [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/devicefilecertificateinfo)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| _BilledSize | real | The record size in bytes |
| _IsBillable | string | Specifies whether ingesting the data is billable. When _IsBillable isfalseingestion isn't billed to your Azure account |
| CertificateCountersignatureTime | datetime | Date and time (UTC) the certificate was countersigned. |
| CertificateCreationTime | datetime | Date and time (UTC) the certificate was created. |
| CertificateExpirationTime | datetime | Certificate expiry date and time (UTC). |
| CertificateSerialNumber | string | Identifier for the certificate that is unique to the issuing certificate authority (CA). |
| CrlDistributionPointUrls | string | A list of network shares URLs that contains certificates and certificate revocation (CRLs). |
| DeviceId | string | Unique identifier for the device in the service. |
| DeviceName | string | Fully qualified domain name (FQDN) of the device. |
| IsRootSignerMicrosoft | bool | Indicates whether the signer of the root certificate is Microsoft. |
| IsSigned | bool | Indicates whether the file is signed. |
| Issuer | string | Information about the issuing certificate authority (CA). |
| IssuerHash | string | Unique hash value identifying issuing certificate authority (CA). |
| IsTrusted | bool | Indicates whether the file is trusted based on the results of the WinVerifyTrust function, which checks for unknown root certificate information, invalid signatures, revoked certificates, and other questionable attributes. |
| MachineGroup | string | Machine group of the machine. This group is used by role-based access control to determine access to the machine. |
| ReportId | long | Unique identifier for the event. |
| SHA1 | string | SHA-1 hash of the file that the recorded action was applied to. |
| SignatureType | string | Indicates whether signature information was read as embedded content in the file itself or read from an external catalog file. |
| Signer | string | Information about the signer of the file. |
| SignerHash | string | Unique hash value identifying the signer. |
| SourceSystem | string | The type of agent the event was collected by. For example,OpsManagerfor Windows agent, either direct connect or Operations Manager,Linuxfor all Linux agents, orAzurefor Azure Diagnostics |
| TenantId | string | The Log Analytics workspace ID |
| TimeGenerated | datetime | Date and time the event was recorded by the MDE agent on the endpoint. |
| Type | string | The name of the table |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [DeviceFileCertificateInfo Schema Reference (Azure Monitor)](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/devicefilecertificateinfo)
- [DeviceFileCertificateInfo Schema Reference (Defender XDR)](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-DeviceFileCertificateInfo-table)

## Solutions (2)

This table is used by the following solutions:

- [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md)
- [Standalone Content](../solutions/standalone-content.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Microsoft Defender XDR](../connectors/microsoftthreatprotection.md) |  |

---

## Content Items Using This Table (62)

### Hunting Queries (58)

**Standalone Content:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [First-Time Network Connection by Unusual Process](../content/standalone-content-first-time-network-connection-by-unusual-process-c9250fa4-ddf4-4844-a7ae-c6b2f131637b-0b3c834c.md) |  |
| [High volume LSASS memory read](../content/standalone-content-high-volume-lsass-memory-read-2a7ce5d7-e478-404a-a0e3-fde6e96c92f1-d8641ce5.md) |  |
| [Short-lived ephemeral code signing certificates](../content/standalone-content-short-lived-ephemeral-code-signing-certificates-e920899f-edf0-446c-bb13-effbaf61b27b-b620f657.md) |  |
| [Suspicious LSASS access request by non-system account](../content/standalone-content-suspicious-lsass-access-request-by-non-system-account-0a990e01-15bb-49bd-b0fb-9549ec98363a-02a7113a.md) |  |

**GitHub Only:**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Remote Management and Monitoring tool - AeroAdmin - File Signature](../content/github-only-remote-management-and-monitoring-tool-aeroadmin-file-signature-fd1b5c85-1e18-49c1-a21f-ba9484866f27-834da9b7.md) | `Signer has "AeroAdmin"` |
| [Remote Management and Monitoring tool - Ammyy - File Signature](../content/github-only-remote-management-and-monitoring-tool-ammyy-file-signature-7c20af02-4bce-4d6d-b609-3ddf5ca4fb59-c03424a5.md) | `Signer has "Ammyy"` |
| [Remote Management and Monitoring tool - AnyDesk - File Signature](../content/github-only-remote-management-and-monitoring-tool-anydesk-file-signature-5882eb11-389c-4095-87f2-e1d3ecaa956c-b41db6fb.md) | `Signer has_any "anydesk software"` |
| [Remote Management and Monitoring tool - AnyViewer - File Signature](../content/github-only-remote-management-and-monitoring-tool-anyviewer-file-signature-43916f07-5a0c-4d8f-8239-ba9bc1692ec3-259b37b1.md) | `Signer has "AOMEI International Network Limited"` |
| [Remote Management and Monitoring tool - Atera - File Signature](../content/github-only-remote-management-and-monitoring-tool-atera-file-signature-b3e3ea20-7e51-495b-894b-1d050af605c3-76b4cfa7.md) | `Signer has "Atera Networks"` |
| [Remote Management and Monitoring tool - AweSun - File Signature](../content/github-only-remote-management-and-monitoring-tool-awesun-file-signature-b702180d-9a11-412d-b18f-74b72520bb47-7ac46760.md) | `Signer has_any "aweray limited"` |
| [Remote Management and Monitoring tool - BarracudaRMM - File Signature](../content/github-only-remote-management-and-monitoring-tool-barracudarmm-file-signature-fa733ad1-1f05-4d58-9513-f74ef7cbec2f-74b088c0.md) | `Signer has "Barracuda Networks"` |
| [Remote Management and Monitoring tool - BeyondTrust - File Signature](../content/github-only-remote-management-and-monitoring-tool-beyondtrust-file-signature-d7c16186-57d3-4e65-bd6b-f333d97d0c15-2a6de02e.md) | `Signer has_any "Bomgar Corporation"` |
| [Remote Management and Monitoring tool - ConnectWise - File Signature](../content/github-only-remote-management-and-monitoring-tool-connectwise-file-signature-28f56a93-9bb7-4f00-a88e-11cb4460db3a-47d3c5d8.md) | `Signer has_any "ConnectWise"` |
| [Remote Management and Monitoring tool - DWService - File Signature](../content/github-only-remote-management-and-monitoring-tool-dwservice-file-signature-642b39b7-18eb-46eb-ba1f-bf70befae05e-81993ebf.md) | `Signer has "DWSNET OÜ"` |
| [Remote Management and Monitoring tool - DameWare - File Signature](../content/github-only-remote-management-and-monitoring-tool-dameware-file-signature-7cc1d855-f9a4-4011-a91d-490f5b042939-4d7c6dbe.md) | `Signer has "DameWare Development"` |
| [Remote Management and Monitoring tool - DattoRMM - File Signature](../content/github-only-remote-management-and-monitoring-tool-dattormm-file-signature-9e6779c4-b2c2-42c7-837d-72cf637510af-b57c73d4.md) | `Signer has "Datto Inc"` |
| [Remote Management and Monitoring tool - DesktopNow - File Signature](../content/github-only-remote-management-and-monitoring-tool-desktopnow-file-signature-5b14b2de-fdd6-4d4f-88d7-d6d077544cb7-e0f0acba.md) | `Signer has "NCH Software"` |
| [Remote Management and Monitoring tool - DistantDesktop - File Signature](../content/github-only-remote-management-and-monitoring-tool-distantdesktop-file-signature-16a67b68-7d68-454e-b903-84a1462f1bd0-eb65ace7.md) | `Signer has "German Gorodokuplya"` |
| [Remote Management and Monitoring tool - FleetDeck - File Signature](../content/github-only-remote-management-and-monitoring-tool-fleetdeck-file-signature-9552bd8b-636c-4541-85d8-733eb564cac2-8dcf9182.md) | `Signer has "FleetDeck"` |
| [Remote Management and Monitoring tool - GetScreen - File Signature](../content/github-only-remote-management-and-monitoring-tool-getscreen-file-signature-a4c0ac7e-02d5-4caa-94b7-2184c48ba2c6-46a3cf03.md) | `Signer has "Point B Ltd"` |
| [Remote Management and Monitoring tool - ISLOnline - File Signature](../content/github-only-remote-management-and-monitoring-tool-islonline-file-signature-fa6c25f8-cf14-499a-bdf3-28d78c8ef44f-7264c2d4.md) | `Signer has_any "ISL Online"` |
| [Remote Management and Monitoring tool - IperiusRemote - File Signature](../content/github-only-remote-management-and-monitoring-tool-iperiusremote-file-signature-e5dff9a2-f345-4ebb-b6ca-f39fde3984d2-f0efdb31.md) | `Signer has_any "Enter Srl"` |
| [Remote Management and Monitoring tool - Kaseya - File Signature](../content/github-only-remote-management-and-monitoring-tool-kaseya-file-signature-732033dd-039b-426e-844f-1de2a67362fa-320c4103.md) | `Signer has "Kaseya"` |
| [Remote Management and Monitoring tool - Level - File Signature](../content/github-only-remote-management-and-monitoring-tool-level-file-signature-3bd4f4fb-20a9-4491-8bc1-51e55da7fdcc-3d5622d1.md) | `Signer has "Level Software, Inc"` |
| [Remote Management and Monitoring tool - LiteManager - File Signature](../content/github-only-remote-management-and-monitoring-tool-litemanager-file-signature-aa26efd1-303c-412d-8dad-a082b546871d-fcd976ba.md) | `Signer has "Yakhnovets Denis Aleksandrovich IP"` |
| [Remote Management and Monitoring tool - LogMeIn - File Signature](../content/github-only-remote-management-and-monitoring-tool-logmein-file-signature-9fa78c8e-b5cb-4189-9888-1af7cca7ddb3-f5c2d0b5.md) | `Signer has_any "LogMeIn"` |
| [Remote Management and Monitoring tool - MSP360_CloudBerry - File Signature](../content/github-only-remote-management-and-monitoring-tool-msp360-cloudberry-file-signature-710d6c5f-1a42-4056-aa0c-104aab8ca790-f77b83f4.md) | `Signer has_any "MSPBytes"` |
| [Remote Management and Monitoring tool - MeshCentral - File Signature](../content/github-only-remote-management-and-monitoring-tool-meshcentral-file-signature-4837cef7-648e-42ab-96a5-3722910922a5-d61bdb57.md) | `Signer has "meshcentral"` |
| [Remote Management and Monitoring tool - NAble - File Signature](../content/github-only-remote-management-and-monitoring-tool-nable-file-signature-23acfb75-0f42-4385-a02c-6f18957f943f-387d7bc5.md) | `Signer has_any "N-Able Technologies"` |
| [Remote Management and Monitoring tool - Naverisk - File Signature](../content/github-only-remote-management-and-monitoring-tool-naverisk-file-signature-5c0268b7-88dc-4fdd-ab98-3c8e815579fb-a9f1c517.md) | `Signer has_any "naverisk"` |
| [Remote Management and Monitoring tool - NetSupport - File Signature](../content/github-only-remote-management-and-monitoring-tool-netsupport-file-signature-b05f18dd-69df-4dc3-9eed-04b29d379ee5-2864fe31.md) | `Signer has "netsupport"` |
| [Remote Management and Monitoring tool - NinjaRMM - File Signature](../content/github-only-remote-management-and-monitoring-tool-ninjarmm-file-signature-662b8f73-a1f2-48a9-966d-43ffa3555a29-f5ba88f8.md) | `Signer has "NinjaRMM"` |
| [Remote Management and Monitoring tool - OptiTune - File Signature](../content/github-only-remote-management-and-monitoring-tool-optitune-file-signature-c23b0994-b2ac-4cbb-8b37-9cf391f13ecb-b1b5caf2.md) | `Signer has "Bravura Software LLC"` |
| [Remote Management and Monitoring tool - PDQ - File Signature](../content/github-only-remote-management-and-monitoring-tool-pdq-file-signature-2aaaffbb-1277-482f-bce4-b3baecb2fccb-cc1e1ca0.md) | `Signer has "PDQ.com"` |
| [Remote Management and Monitoring tool - Panorama9 - File Signature](../content/github-only-remote-management-and-monitoring-tool-panorama9-file-signature-7a706363-95d0-4c85-9a65-f4a4463d09cf-2066c28a.md) | `Signer has "Panorama9"` |
| [Remote Management and Monitoring tool - PcVisit - File Signature](../content/github-only-remote-management-and-monitoring-tool-pcvisit-file-signature-00bd388d-5d5a-4b60-9b33-5ba4aa636b80-93e86895.md) | `Signer has "pcvisit software ag"` |
| [Remote Management and Monitoring tool - Pulseway - File Signature](../content/github-only-remote-management-and-monitoring-tool-pulseway-file-signature-6192b741-4540-4416-8dbb-ce0405166d0a-600535b7.md) | `Signer has "MMSoft Design"` |
| [Remote Management and Monitoring tool - RealVNC - File Signature](../content/github-only-remote-management-and-monitoring-tool-realvnc-file-signature-52151b01-3c56-4864-8e12-c8d3b808a81e-9d67784d.md) | `Signer has "realvnc"` |
| [Remote Management and Monitoring tool - RemotePC - File Signature](../content/github-only-remote-management-and-monitoring-tool-remotepc-file-signature-889cdb9b-ae6a-4bf5-9808-23e85367c6d0-aced60fb.md) | `Signer has "idrive"` |
| [Remote Management and Monitoring tool - RemoteUtilities - File Signature](../content/github-only-remote-management-and-monitoring-tool-remoteutilities-file-signature-ae49b070-4477-4660-a0a6-2377b08b76b4-e0fdd2a4.md) | `Signer has "Remote Utilities"` |
| [Remote Management and Monitoring tool - ScreenMeet - File Signature](../content/github-only-remote-management-and-monitoring-tool-screenmeet-file-signature-bf60b37e-171f-4353-b083-6b7d85f6625d-93e59dd7.md) | `Signer has "Projector.is, Inc."` |
| [Remote Management and Monitoring tool - ServerEye - File Signature](../content/github-only-remote-management-and-monitoring-tool-servereye-file-signature-44a7b71e-ad89-49fd-b540-a73c83c6f8c5-311440cf.md) | `Signer has "Krämer IT Solutions GmbH"` |
| [Remote Management and Monitoring tool - ShowMyPC - File Signature](../content/github-only-remote-management-and-monitoring-tool-showmypc-file-signature-e2ab0ee7-a94f-44fb-bee8-8633801acae1-78e57be5.md) | `Signer has "ShowMyPC"` |
| [Remote Management and Monitoring tool - SimpleHelp - File Signature](../content/github-only-remote-management-and-monitoring-tool-simplehelp-file-signature-b2a2dfb0-9941-47ca-96c3-936d8938923d-a37b6dc5.md) | `Signer has "SimpleHelp Ltd"` |
| [Remote Management and Monitoring tool - Splashtop - File Signature](../content/github-only-remote-management-and-monitoring-tool-splashtop-file-signature-3cb42e27-b8bf-4c4a-8df7-8c30f8dc9d94-59b4ad2a.md) | `Signer has "Splashtop"` |
| [Remote Management and Monitoring tool - SupRemo - File Signature](../content/github-only-remote-management-and-monitoring-tool-supremo-file-signature-a8c85d8f-1bb0-4c0e-8983-de136a7bf2e6-476b46a4.md) | `Signer has "Nanosystems S.R.L."` |
| [Remote Management and Monitoring tool - SyncroMSP - File Signature](../content/github-only-remote-management-and-monitoring-tool-syncromsp-file-signature-3510a677-6a63-45f5-a0cd-509c5b865e0e-b4546d46.md) | `Signer has "Servably, Inc."` |
| [Remote Management and Monitoring tool - TacticalRMM - File Signature](../content/github-only-remote-management-and-monitoring-tool-tacticalrmm-file-signature-aedd5298-f624-45c9-a8e5-abc78d2cd3ca-7e4c878b.md) | `Signer has_any "AmidaWare"` |
| [Remote Management and Monitoring tool - TeamViewer - File Signature](../content/github-only-remote-management-and-monitoring-tool-teamviewer-file-signature-2fbf7a0b-d33a-48da-af61-d11ac597de8a-d4a40de4.md) | `Signer has "TeamViewer"` |
| [Remote Management and Monitoring tool - TightVNC - File Signature](../content/github-only-remote-management-and-monitoring-tool-tightvnc-file-signature-18f7c17b-65d4-4263-b9e2-587e84233989-c4f96a76.md) | `Signer has "glavsoft"` |
| [Remote Management and Monitoring tool - UltraViewer - File Signature](../content/github-only-remote-management-and-monitoring-tool-ultraviewer-file-signature-5afdf22a-dff2-4b9a-aa69-97383592afc9-53f20b9b.md) | `Signer has "Duc Fabulous"` |
| [Remote Management and Monitoring tool - XMReality - File Signature](../content/github-only-remote-management-and-monitoring-tool-xmreality-file-signature-bb6761ee-4cca-4010-95d0-48cad74816b7-79649643.md) | `Signer has "XMReality"` |
| [Remote Management and Monitoring tool - ZohoAssist - File Signature](../content/github-only-remote-management-and-monitoring-tool-zohoassist-file-signature-ba1e02dc-2731-4f65-bdd3-b293e0490e9a-cee96c8e.md) | `Signer has "Zoho"` |
| [Remote Management and Monitoring tool - parsec.app - File Signature](../content/github-only-remote-management-and-monitoring-tool-parsec.app-file-signature-8d1f5373-398c-49ed-b5c8-137d0fb7981d-094eea55.md) | `Signer has "Parsec Cloud"` |
| [Remote Management and Montioring tool - Action1 - File Signature](../content/github-only-remote-management-and-montioring-tool-action1-file-signature-1525a733-192f-41f2-96ba-d3f631ca00d0-2a48d3bc.md) | `Signer has "Action1 Corporation"` |
| [compromised NVIDIA certificates[Lapsus$]](../content/github-only-compromised-nvidia-certificates[lapsus$]-fa2db236-b846-45b7-b161-00da96717051-2612812c.md) | `CertificateSerialNumber in "14781bc862e8dc503a559346f5dcc518,43BB437D609866286DD839E1D00309F5"` |
| [compromised-certificate[Nobelium]](../content/github-only-compromised-certificate[nobelium]-8d8a5c56-54b8-4cd9-9a9b-83d0325bf802-a4781efd.md) | `Signer == "Solarwinds Worldwide, LLC"`<br>`SignerHash == "47d92d49e6f7f296260da1af355f941eb25360c4"` |
| [locate-files-possibly-signed-by-fraudulent-ecc-certificates](../content/github-only-locate-files-possibly-signed-by-fraudulent-ecc-certificates-d8f2e268-68a6-4f09-abd1-2568462bcaf5-34a0c38d.md) | `IsRootSignerMicrosoft == "1"`<br>`IsSigned == "1"`<br>`IsTrusted == "1"`<br>`Issuer !startswith "Microsoft"`<br>`Issuer !startswith "Windows"`<br>`SignatureType == "Embedded"` |

### Workbooks (3)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [MicrosoftDefenderForEndPoint](../content/microsoft-defender-xdr-microsoftdefenderforendpoint-1735d964.md) |  |

**GitHub Only:**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Defender For EndPoint](../content/github-only-microsoft-defender-for-endpoint-03b9463c.md) |  |
| [Microsoft Sentinel Deployment and Migration Tracker](../content/github-only-microsoft-sentinel-deployment-and-migration-tracker-5b4b379d.md) |  |

### Defender Workbooks (1)

**In solution [Microsoft Defender XDR](../solutions/microsoft-defender-xdr.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Microsoft Defender For EndPoint](../content/microsoft-defender-xdr-microsoft-defender-for-endpoint-05a7425a-fcda-5e24-823d-f8c9dd7a6215-c59c2033.md) |  |

## Selection Criteria Summary (54 criteria, 54 total references)

References by type: 0 connectors, 54 content items, 0 ASIM parsers, 0 other parsers.

| Selection Criteria | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:-------------------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `CertificateSerialNumber in "14781bc862e8dc503a559346f5dcc518,43BB437D609866286DD839E1D00309F5"` | - | 1 | - | - | **1** |
| `Signer == "Solarwinds Worldwide, LLC"`<br>`SignerHash == "47d92d49e6f7f296260da1af355f941eb25360c4"` | - | 1 | - | - | **1** |
| `IsRootSignerMicrosoft == "1"`<br>`IsSigned == "1"`<br>`IsTrusted == "1"`<br>`Issuer !startswith "Microsoft"`<br>`Issuer !startswith "Windows"`<br>`SignatureType == "Embedded"` | - | 1 | - | - | **1** |
| `Signer has "Action1 Corporation"` | - | 1 | - | - | **1** |
| `Signer has "AeroAdmin"` | - | 1 | - | - | **1** |
| `Signer has "Ammyy"` | - | 1 | - | - | **1** |
| `Signer has_any "anydesk software"` | - | 1 | - | - | **1** |
| `Signer has "AOMEI International Network Limited"` | - | 1 | - | - | **1** |
| `Signer has "Atera Networks"` | - | 1 | - | - | **1** |
| `Signer has_any "aweray limited"` | - | 1 | - | - | **1** |
| `Signer has "Barracuda Networks"` | - | 1 | - | - | **1** |
| `Signer has_any "Bomgar Corporation"` | - | 1 | - | - | **1** |
| `Signer has_any "ConnectWise"` | - | 1 | - | - | **1** |
| `Signer has "DameWare Development"` | - | 1 | - | - | **1** |
| `Signer has "Datto Inc"` | - | 1 | - | - | **1** |
| `Signer has "NCH Software"` | - | 1 | - | - | **1** |
| `Signer has "German Gorodokuplya"` | - | 1 | - | - | **1** |
| `Signer has "DWSNET OÜ"` | - | 1 | - | - | **1** |
| `Signer has "FleetDeck"` | - | 1 | - | - | **1** |
| `Signer has "Point B Ltd"` | - | 1 | - | - | **1** |
| `Signer has_any "Enter Srl"` | - | 1 | - | - | **1** |
| `Signer has_any "ISL Online"` | - | 1 | - | - | **1** |
| `Signer has "Kaseya"` | - | 1 | - | - | **1** |
| `Signer has "Level Software, Inc"` | - | 1 | - | - | **1** |
| `Signer has "Yakhnovets Denis Aleksandrovich IP"` | - | 1 | - | - | **1** |
| `Signer has_any "LogMeIn"` | - | 1 | - | - | **1** |
| `Signer has "meshcentral"` | - | 1 | - | - | **1** |
| `Signer has_any "MSPBytes"` | - | 1 | - | - | **1** |
| `Signer has_any "N-Able Technologies"` | - | 1 | - | - | **1** |
| `Signer has_any "naverisk"` | - | 1 | - | - | **1** |
| `Signer has "netsupport"` | - | 1 | - | - | **1** |
| `Signer has "NinjaRMM"` | - | 1 | - | - | **1** |
| `Signer has "Bravura Software LLC"` | - | 1 | - | - | **1** |
| `Signer has "Panorama9"` | - | 1 | - | - | **1** |
| `Signer has "Parsec Cloud"` | - | 1 | - | - | **1** |
| `Signer has "pcvisit software ag"` | - | 1 | - | - | **1** |
| `Signer has "PDQ.com"` | - | 1 | - | - | **1** |
| `Signer has "MMSoft Design"` | - | 1 | - | - | **1** |
| `Signer has "realvnc"` | - | 1 | - | - | **1** |
| `Signer has "idrive"` | - | 1 | - | - | **1** |
| `Signer has "Remote Utilities"` | - | 1 | - | - | **1** |
| `Signer has "Projector.is, Inc."` | - | 1 | - | - | **1** |
| `Signer has "Krämer IT Solutions GmbH"` | - | 1 | - | - | **1** |
| `Signer has "ShowMyPC"` | - | 1 | - | - | **1** |
| `Signer has "SimpleHelp Ltd"` | - | 1 | - | - | **1** |
| `Signer has "Splashtop"` | - | 1 | - | - | **1** |
| `Signer has "Nanosystems S.R.L."` | - | 1 | - | - | **1** |
| `Signer has "Servably, Inc."` | - | 1 | - | - | **1** |
| `Signer has_any "AmidaWare"` | - | 1 | - | - | **1** |
| `Signer has "TeamViewer"` | - | 1 | - | - | **1** |
| `Signer has "glavsoft"` | - | 1 | - | - | **1** |
| `Signer has "Duc Fabulous"` | - | 1 | - | - | **1** |
| `Signer has "XMReality"` | - | 1 | - | - | **1** |
| `Signer has "Zoho"` | - | 1 | - | - | **1** |
| **Total** | **0** | **54** | **0** | **0** | **54** |

### CertificateSerialNumber

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `14781bc862e8dc503a559346f5dcc518` | - | 1 | - | - | **1** |
| `43BB437D609866286DD839E1D00309F5` | - | 1 | - | - | **1** |

### IsRootSignerMicrosoft

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `1` | - | 1 | - | - | **1** |

### IsSigned

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `1` | - | 1 | - | - | **1** |

### IsTrusted

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `1` | - | 1 | - | - | **1** |

### Issuer

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `!startswith Microsoft` | - | 1 | - | - | **1** |
| `!startswith Windows` | - | 1 | - | - | **1** |

### SignatureType

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Embedded` | - | 1 | - | - | **1** |

### Signer

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `Solarwinds Worldwide, LLC` | - | 1 | - | - | **1** |
| `has Action1 Corporation` | - | 1 | - | - | **1** |
| `has AeroAdmin` | - | 1 | - | - | **1** |
| `has Ammyy` | - | 1 | - | - | **1** |
| `has_any anydesk software` | - | 1 | - | - | **1** |
| `has AOMEI International Network Limited` | - | 1 | - | - | **1** |
| `has Atera Networks` | - | 1 | - | - | **1** |
| `has_any aweray limited` | - | 1 | - | - | **1** |
| `has Barracuda Networks` | - | 1 | - | - | **1** |
| `has_any Bomgar Corporation` | - | 1 | - | - | **1** |
| `has_any ConnectWise` | - | 1 | - | - | **1** |
| `has DameWare Development` | - | 1 | - | - | **1** |
| `has Datto Inc` | - | 1 | - | - | **1** |
| `has NCH Software` | - | 1 | - | - | **1** |
| `has German Gorodokuplya` | - | 1 | - | - | **1** |
| `has DWSNET OÜ` | - | 1 | - | - | **1** |
| `has FleetDeck` | - | 1 | - | - | **1** |
| `has Point B Ltd` | - | 1 | - | - | **1** |
| `has_any Enter Srl` | - | 1 | - | - | **1** |
| `has_any ISL Online` | - | 1 | - | - | **1** |
| `has Kaseya` | - | 1 | - | - | **1** |
| `has Level Software, Inc` | - | 1 | - | - | **1** |
| `has Yakhnovets Denis Aleksandrovich IP` | - | 1 | - | - | **1** |
| `has_any LogMeIn` | - | 1 | - | - | **1** |
| `has meshcentral` | - | 1 | - | - | **1** |
| `has_any MSPBytes` | - | 1 | - | - | **1** |
| `has_any N-Able Technologies` | - | 1 | - | - | **1** |
| `has_any naverisk` | - | 1 | - | - | **1** |
| `has netsupport` | - | 1 | - | - | **1** |
| `has NinjaRMM` | - | 1 | - | - | **1** |
| `has Bravura Software LLC` | - | 1 | - | - | **1** |
| `has Panorama9` | - | 1 | - | - | **1** |
| `has Parsec Cloud` | - | 1 | - | - | **1** |
| `has pcvisit software ag` | - | 1 | - | - | **1** |
| `has PDQ.com` | - | 1 | - | - | **1** |
| `has MMSoft Design` | - | 1 | - | - | **1** |
| `has realvnc` | - | 1 | - | - | **1** |
| `has idrive` | - | 1 | - | - | **1** |
| `has Remote Utilities` | - | 1 | - | - | **1** |
| `has Projector.is, Inc.` | - | 1 | - | - | **1** |
| `has Krämer IT Solutions GmbH` | - | 1 | - | - | **1** |
| `has ShowMyPC` | - | 1 | - | - | **1** |
| `has SimpleHelp Ltd` | - | 1 | - | - | **1** |
| `has Splashtop` | - | 1 | - | - | **1** |
| `has Nanosystems S.R.L.` | - | 1 | - | - | **1** |
| `has Servably, Inc.` | - | 1 | - | - | **1** |
| `has_any AmidaWare` | - | 1 | - | - | **1** |
| `has TeamViewer` | - | 1 | - | - | **1** |
| `has glavsoft` | - | 1 | - | - | **1** |
| `has Duc Fabulous` | - | 1 | - | - | **1** |
| `has XMReality` | - | 1 | - | - | **1** |
| `has Zoho` | - | 1 | - | - | **1** |

### SignerHash

| Value | Connectors | Content Items | ASIM Parsers | Other Parsers | Total |
|:------|:----------:|:-------------:|:------------:|:-------------:|:-----:|
| `47d92d49e6f7f296260da1af355f941eb25360c4` | - | 1 | - | - | **1** |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

