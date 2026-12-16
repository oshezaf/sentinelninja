# PaloAltoPrismaCloudAlertV2_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Supports Transformations** | ✓ Yes |
| **Ingestion API Supported** | ✓ Yes |
| **Lake-Only Ingestion** | ✓ Yes ([source](https://learn.microsoft.com/azure/sentinel/data-connectors-reference)) |

## Contents

- [Schema](#schema)
- [Schema References](#schema-references)
- [Solutions](#solutions)
- [Connectors](#connectors)
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (100 columns)

**Source:** [KQL validation test schema](https://github.com/Azure/Azure-Sentinel/blob/master/.script/tests/KqlvalidationsTests/CustomTables/PaloAltoPrismaCloudAlertV2_CL.json)

| Column Name | Type |
|:------------|:-----|
| AlertRules | string |
| AlertTime | datetime |
| FirstSeen | datetime |
| History | string |
| ID | string |
| InvestigateOptions | string |
| LastSeen | datetime |
| Metadata | dynamic |
| MetadataRemediable | bool |
| Policy | dynamic |
| PolicyaiRemediable | bool |
| PolicyDeleted | bool |
| PolicyDescription | string |
| PolicyFindingTypes | string |
| PolicyhasSearchExecutionSupport | bool |
| PolicyId | string |
| PolicyLabels | string |
| PolicyLastModifiedBy | datetime |
| PolicyLastModifiedOn | datetime |
| PolicyName | string |
| PolicyPolicyId | string |
| PolicyPolicyType | string |
| PolicyRecommendation | string |
| PolicyRemediable | string |
| PolicyRemediationcliScriptTemplate | string |
| PolicyRemediationDescription | string |
| PolicyRemediationImpact | string |
| PolicySeverity | string |
| PolicySystemDefault | bool |
| Reason | string |
| Resource | dynamic |
| ResourceAccount | string |
| ResourceAccountId | string |
| ResourceAdditionalInfoAccessKeyAge | datetime |
| ResourceAdditionalInfoInactiveSinceTs | datetime |
| ResourceCloudAccountGroups | string |
| ResourceCloudServiceName | string |
| ResourceDataAccesskey1Active | bool |
| ResourceDataAccesskey1LastRotated | datetime |
| ResourceDataAccesskey1LastUsedDate | datetime |
| ResourceDataAccesskey1LastUsedRegion | string |
| ResourceDataAccesskey1LastUsedService | string |
| ResourceDataAccesskey2Active | bool |
| ResourceDataAccesskey2LastRotated | datetime |
| ResourceDataAccesskey2LastUsedDate | datetime |
| ResourceDataAccesskey2LastUsedRegion | string |
| ResourceDataAccesskey2LastUsedService | string |
| ResourceDataAdditionalInfo | string |
| ResourceDataArn | string |
| ResourceDataAssignIpv6AddressOnCreation | string |
| ResourceDataAvailabilityZone | string |
| ResourceDataAvailabilityZoneId | string |
| ResourceDataBlockPublicAccessStates | string |
| ResourceDataCert1Active | bool |
| ResourceDatacert1LastRotated | datetime |
| ResourceDataCert2Active | bool |
| ResourceDatacert2LastRotated | datetime |
| ResourceDatacidrBlock | string |
| ResourceDataCloudType | string |
| ResourceDataDefaultForAz | bool |
| ResourceDataGroupName | string |
| ResourceDataipPermissions | string |
| ResourceDataipPermissionsEgress | string |
| ResourceDataipv6CidrBlockAssociationSet | string |
| ResourceDataIsShared | bool |
| ResourceDataMapCustomerOwnedIpOnLaunch | string |
| ResourceDataMapPublicIpOnLaunch | bool |
| ResourceDataMfaActive | bool |
| ResourceDataOwnerId | string |
| ResourceDataPasswordEnabled | bool |
| ResourceDatapasswordLastChanged | datetime |
| ResourceDatapasswordLastUsed | datetime |
| ResourceDataPasswordNextRotation | datetime |
| ResourceDataResourceConfigJsonAvailable | bool |
| ResourceDataResourceDetailsAvailable | bool |
| ResourceDataResourceTs | datetime |
| ResourceDataSecurityGroupArn | string |
| ResourceDataState | string |
| ResourceDataSubnetArn | string |
| ResourceDataSubnetId | string |
| ResourceDataTags | string |
| ResourceDataUnifiedAssetId | string |
| ResourceDataUser | string |
| ResourceDataUserCreationTime | datetime |
| ResourceDatavpcId | string |
| ResourceId | string |
| ResourceName | string |
| ResourceRegion | string |
| ResourceRegionId | string |
| ResourceResourceApiName | string |
| ResourceResourceType | string |
| Resourcerrn | string |
| Resourceurl | string |
| RiskDetailRating | string |
| RiskDetailRiskScoreMaxScore | string |
| RiskDetailRiskScoreScore | string |
| RiskDetailScore | string |
| SaveSearchId | string |
| Status | string |
| TimeGenerated | datetime |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [PaloAltoPrismaCloud](../solutions/paloaltoprismacloud.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Palo Alto Prisma Cloud CSPM (via Codeless Connector Framework)](../connectors/paloaltoprismacloudcspmccpdefinition.md) |  |

---

## Content Items Using This Table (33)

### Analytic Rules (11)

**In solution [PaloAltoPrismaCloud](../solutions/paloaltoprismacloud.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Palo Alto Prisma Cloud - Access keys are not rotated for 90 days](../content/paloaltoprismacloud-palo-alto-prisma-cloud-access-keys-are-not-rotated-for-90-days-777d4993-31bb-4d45-b949-84f58e09fa2f-741c6c72.md) |  |
| [Palo Alto Prisma Cloud - Anomalous access key usage](../content/paloaltoprismacloud-palo-alto-prisma-cloud-anomalous-access-key-usage-bd602b90-f7f9-4ae9-bf8c-3672a24deb39-ba4d66a4.md) |  |
| [Palo Alto Prisma Cloud - High risk score alert](../content/paloaltoprismacloud-palo-alto-prisma-cloud-high-risk-score-alert-617b02d8-0f47-4f3c-afed-1926a45e7b28-96bc73a5.md) |  |
| [Palo Alto Prisma Cloud - High severity alert opened for several days](../content/paloaltoprismacloud-palo-alto-prisma-cloud-high-severity-alert-opened-for-several-days-c5bf680f-fa37-47c3-9f38-e839a9b99c05-debefc21.md) |  |
| [Palo Alto Prisma Cloud - IAM Group with Administrator Access Permissions](../content/paloaltoprismacloud-palo-alto-prisma-cloud-iam-group-with-administrator-access-permissions-ac76d9c0-17a3-4aaa-a341-48f4c0b1c882-901dee49.md) |  |
| [Palo Alto Prisma Cloud - Inactive user](../content/paloaltoprismacloud-palo-alto-prisma-cloud-inactive-user-7f78fa52-9833-41de-b5c5-76e61b8af9c1-537c43fd.md) |  |
| [Palo Alto Prisma Cloud - Maximum risk score alert](../content/paloaltoprismacloud-palo-alto-prisma-cloud-maximum-risk-score-alert-119a574d-f37a-403a-a67a-4d6f5083d9cf-223d8b37.md) |  |
| [Palo Alto Prisma Cloud - Multiple failed logins for user](../content/paloaltoprismacloud-palo-alto-prisma-cloud-multiple-failed-logins-for-user-4f688252-bf9b-4136-87bf-d540b5be1050-d7b00173.md) |  |
| [Palo Alto Prisma Cloud - Network ACL allow all outbound traffic](../content/paloaltoprismacloud-palo-alto-prisma-cloud-network-acl-allow-all-outbound-traffic-4264e133-eec2-438f-af85-05e869308f94-116f8f70.md) |  |
| [Palo Alto Prisma Cloud - Network ACL allow ingress traffic to server administration ports](../content/paloaltoprismacloud-palo-alto-prisma-cloud-network-acl-allow-ingress-traffic-to-server-administration-po-df89f4bf-720e-41c5-a209-15e41e400d35-f7048dd1.md) |  |
| [Palo Alto Prisma Cloud - Network ACLs Inbound rule to allow All Traffic](../content/paloaltoprismacloud-palo-alto-prisma-cloud-network-acls-inbound-rule-to-allow-all-traffic-6098b34a-1e6b-440a-9e3b-fb4d5944ade1-8af38af1.md) |  |

### Defender Custom Detections (11)

**In solution [PaloAltoPrismaCloud](../solutions/paloaltoprismacloud.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Palo Alto Prisma Cloud - Access keys are not rotated for 90 days](../content/paloaltoprismacloud-palo-alto-prisma-cloud-access-keys-are-not-rotated-for-90-days-xdr-777d4993-31bb-4d45-b949-84f58e09fa2f-e395329d.md) |  |
| [Palo Alto Prisma Cloud - Anomalous access key usage](../content/paloaltoprismacloud-palo-alto-prisma-cloud-anomalous-access-key-usage-xdr-bd602b90-f7f9-4ae9-bf8c-3672a24deb39-96bb636b.md) |  |
| [Palo Alto Prisma Cloud - High risk score alert](../content/paloaltoprismacloud-palo-alto-prisma-cloud-high-risk-score-alert-xdr-617b02d8-0f47-4f3c-afed-1926a45e7b28-5365f086.md) |  |
| [Palo Alto Prisma Cloud - High severity alert opened for several days](../content/paloaltoprismacloud-palo-alto-prisma-cloud-high-severity-alert-opened-for-several-days-xdr-c5bf680f-fa37-47c3-9f38-e839a9b99c05-a1afdcd6.md) |  |
| [Palo Alto Prisma Cloud - IAM Group with Administrator Access Permissions](../content/paloaltoprismacloud-palo-alto-prisma-cloud-iam-group-with-administrator-access-permissions-xdr-ac76d9c0-17a3-4aaa-a341-48f4c0b1c882-d3b8da9a.md) |  |
| [Palo Alto Prisma Cloud - Inactive user](../content/paloaltoprismacloud-palo-alto-prisma-cloud-inactive-user-xdr-7f78fa52-9833-41de-b5c5-76e61b8af9c1-7d9f0d35.md) |  |
| [Palo Alto Prisma Cloud - Maximum risk score alert](../content/paloaltoprismacloud-palo-alto-prisma-cloud-maximum-risk-score-alert-xdr-119a574d-f37a-403a-a67a-4d6f5083d9cf-55bfaf53.md) |  |
| [Palo Alto Prisma Cloud - Multiple failed logins for user](../content/paloaltoprismacloud-palo-alto-prisma-cloud-multiple-failed-logins-for-user-xdr-4f688252-bf9b-4136-87bf-d540b5be1050-892e0766.md) |  |
| [Palo Alto Prisma Cloud - Network ACL allow all outbound traffic](../content/paloaltoprismacloud-palo-alto-prisma-cloud-network-acl-allow-all-outbound-traffic-xdr-4264e133-eec2-438f-af85-05e869308f94-da3001b5.md) |  |
| [Palo Alto Prisma Cloud - Network ACL allow ingress traffic to server administration ports](../content/paloaltoprismacloud-palo-alto-prisma-cloud-network-acl-allow-ingress-traffic-to-server-administratio-xdr-df89f4bf-720e-41c5-a209-15e41e400d35-c531573c.md) |  |
| [Palo Alto Prisma Cloud - Network ACLs Inbound rule to allow All Traffic](../content/paloaltoprismacloud-palo-alto-prisma-cloud-network-acls-inbound-rule-to-allow-all-traffic-xdr-6098b34a-1e6b-440a-9e3b-fb4d5944ade1-1b501eb5.md) |  |

### Hunting Queries (9)

**In solution [PaloAltoPrismaCloud](../solutions/paloaltoprismacloud.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [Palo Alto Prisma Cloud - Access keys used](../content/paloaltoprismacloud-palo-alto-prisma-cloud-access-keys-used-f2e509e5-6eda-4626-a167-2875eb9c48af-3de24356.md) |  |
| [Palo Alto Prisma Cloud - High risk score opened alerts](../content/paloaltoprismacloud-palo-alto-prisma-cloud-high-risk-score-opened-alerts-23a0867f-a522-4b34-acf4-0eadf75fc1e7-d49e04e7.md) |  |
| [Palo Alto Prisma Cloud - High severity alerts](../content/paloaltoprismacloud-palo-alto-prisma-cloud-high-severity-alerts-dde04bfe-7237-4205-a447-258201e369e4-b90b36f7.md) |  |
| [Palo Alto Prisma Cloud - New users](../content/paloaltoprismacloud-palo-alto-prisma-cloud-new-users-fd92609a-71bd-4da7-8388-e80147757e63-0130102c.md) |  |
| [Palo Alto Prisma Cloud - Opened alerts](../content/paloaltoprismacloud-palo-alto-prisma-cloud-opened-alerts-4a09caf2-08a2-4c1d-981d-bb734de12a29-52f49567.md) |  |
| [Palo Alto Prisma Cloud - Top recources with alerts](../content/paloaltoprismacloud-palo-alto-prisma-cloud-top-recources-with-alerts-08ab5107-5c4e-4baf-b0f4-bf75c044f8b1-8b740b45.md) |  |
| [Palo Alto Prisma Cloud - Top sources of failed logins](../content/paloaltoprismacloud-palo-alto-prisma-cloud-top-sources-of-failed-logins-21b4c55b-3a86-40a4-81c4-31945e8f7562-c16a2884.md) |  |
| [Palo Alto Prisma Cloud - Top users by failed logins](../content/paloaltoprismacloud-palo-alto-prisma-cloud-top-users-by-failed-logins-4c17ad45-fe78-4639-98cc-3b2fd173b053-44c87856.md) |  |
| [Palo Alto Prisma Cloud - Updated resources](../content/paloaltoprismacloud-palo-alto-prisma-cloud-updated-resources-d0a145c5-546d-48df-a5d7-8866f3bbe24f-3a2c5f49.md) |  |

### Workbooks (1)

**In solution [PaloAltoPrismaCloud](../solutions/paloaltoprismacloud.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [PaloAltoPrismaCloudOverview](../content/paloaltoprismacloud-paloaltoprismacloudoverview-8eaa7569.md) |  |

### Defender Workbooks (1)

**In solution [PaloAltoPrismaCloud](../solutions/paloaltoprismacloud.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Palo Alto Prisma](../content/paloaltoprismacloud-palo-alto-prisma-369dab60-0e88-5538-91d0-deacbd9f9cdd-825c4bb7.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [PaloAltoPrismaCloud](../parsers/paloaltoprismacloud.md) | [PaloAltoPrismaCloud](../solutions/paloaltoprismacloud.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

