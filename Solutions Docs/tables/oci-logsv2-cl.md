# OCI_LogsV2_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

---

| Attribute | Value |
|:----------|:------|
| **Custom Log V1** | Yes 🔶 — uses type-suffixed column names |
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

## Schema (212 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Oracle%20Cloud%20Infrastructure%5CData%20Connectors%5COracle_Cloud_Infrastructure_CCP/OCI_DataConnector_Table.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| data | dynamic | Service-specific event payload included in the OCI log record. |
| data_action_s | string | Traffic disposition recorded by OCI network security controls, such as ACCEPT or REJECT. |
| data_additionalDetails_description_s | string | Service-provided descriptive text recorded in additional audit details. |
| data_additionalDetails_homeRegionKey_s | string | Home-region key recorded in additional audit details. |
| data_additionalDetails_id_s | string | Service-specific identifier recorded in additional audit details. |
| data_additionalDetails_imageId_s | string | Compute image identifier recorded in service-specific additional audit details. |
| data_additionalDetails_isAccessable_b | bool | Service-specific accessibility flag recorded in additional audit details. |
| data_additionalDetails_isFreeTier_b | bool | Free-tier eligibility flag recorded in service-specific additional audit details. |
| data_additionalDetails_lifeCycleState_s | string | Resource lifecycle state recorded in additional audit details. |
| data_additionalDetails_namespace_s | string | Service namespace recorded in additional audit details. |
| data_additionalDetails_oracleMyServicesIdentifier_s | string | Oracle My Services identifier recorded in additional audit details. |
| data_additionalDetails_shape_s | string | Compute shape recorded in service-specific additional audit details. |
| data_additionalDetails_type_s | string | Resource or operation type recorded in service-specific additional audit details. |
| data_additionalDetails_userId_s | string | User identifier recorded in service-specific additional audit details. |
| data_additionalDetails_volumeId_s | string | Storage volume identifier recorded in service-specific additional audit details. |
| data_additionalDetails_X_Real_Port_s | string | Client port value recorded as X-Real-Port in additional audit details. |
| data_availabilityDomain_s | string | OCI availability domain of the resource emitting the audit event. |
| data_bytesOut_d | int | Number of bytes recorded for the network flow. |
| data_compartmentId_s | string | OCID of the compartment containing the resource emitting the audit event. |
| data_compartmentName_s | string | Name of the compartment containing the resource emitting the audit event. |
| data_definedTags_Oracle_Tags_CreatedBy_s | string | OCI principal name recorded by the resource's CreatedBy tag; this is not guaranteed to be an Entra user principal name. |
| data_definedTags_Oracle_Tags_CreatedOn_t | datetime | Resource creation timestamp recorded by the OCI CreatedOn tag. |
| data_destinationAddress_s | string | Destination IP address recorded in the network-flow payload. |
| data_destinationPort_d | int | Destination transport port recorded in the network-flow payload. |
| data_endTime_d | int | End of the network-flow observation interval, recorded as seconds since the Unix epoch. |
| data_eventGroupingId_s | string | Correlation identifier linking audit events belonging to the same API operation. |
| data_eventName_s | string | Name of the OCI API operation that generated the audit event. |
| data_flowid_s | string | Identifier used by OCI to correlate records for a network flow. |
| data_freeformTags_VCN_s | string | VCN tag value recorded in the resource's free-form tags. |
| data_identity_authType_s | string | Authentication mechanism reported for the audited request. |
| data_identity_callerId_s | string | OCID of the caller making the request on behalf of the principal. |
| data_identity_callerName_s | string | Friendly name of the user or service associated with the caller OCID. |
| data_identity_consoleSessionId_s | string | Identifier of the OCI Console session associated with the audited request. |
| data_identity_credentials_s | string | Legacy credential identifier from the OCI identity payload; the current DCR intentionally emits an empty value. |
| data_identity_ipAddress_s | string | Source IP address of the client making the audited request. |
| data_identity_principalId_s | string | OCID of the principal associated with the audited request. |
| data_identity_principalName_s | string | Friendly name of the user or service associated with the principal OCID. |
| data_identity_tenantId_s | string | OCID of the tenancy associated with the request principal. |
| data_packets_d | int | Number of packets recorded for the network flow. |
| data_protocol_d | int | IP protocol number recorded for the network flow. |
| data_protocolName_s | string | Protocol label recorded for the network flow. |
| data_request_headers_Accept_Encoding_s | string | Value of the Accept-Encoding HTTP header recorded for the OCI request. |
| data_request_headers_Accept_Language_s | string | Value of the Accept-Language HTTP header recorded for the OCI request. |
| data_request_headers_Accept_s | string | Value of the Accept HTTP header recorded for the OCI request. |
| data_request_headers_auth_info_s | string | Value of the auth-info HTTP header recorded for the OCI request. |
| data_request_headers_authorization_s | string | Legacy Authorization request-header value; the current DCR intentionally emits an empty value. |
| data_request_headers_Cache_Control_s | string | Value of the Cache-Control HTTP header recorded for the OCI request. |
| data_request_headers_Connection_s | string | Value of the Connection HTTP header recorded for the OCI request. |
| data_request_headers_Content_Length_d | real | Numeric Content-Length HTTP header recorded for the OCI request. |
| data_request_headers_Content_Type_s | string | Value of the Content-Type HTTP header recorded for the OCI request. |
| data_request_headers_Cookie_s | string | Legacy Cookie request-header value; the current DCR intentionally emits an empty value. |
| data_request_headers_Date_t | datetime | Timestamp parsed from the Date HTTP header of the audited OCI request. |
| data_request_headers_If_None_Match_s | string | Value of the If-None-Match HTTP header recorded for the OCI request. |
| data_request_headers_oci_original_url_s | string | Original request URL recorded in the oci-original-url HTTP header. |
| data_request_headers_oci_skip_authorization_for_splat_s | string | Value of the oci-skip-authorization-for-splat HTTP header recorded for the OCI request. |
| data_request_headers_oci_splat_audited_s | string | Value of the oci-splat-audited HTTP header recorded for the OCI request. |
| data_request_headers_oci_splat_generated_ocids_s | string | Value of the oci-splat-generated-ocids HTTP header recorded for the OCI request. |
| data_request_headers_oci_splat_internal_context_s | string | Value of the oci-splat-internal-context HTTP header recorded for the OCI request. |
| data_request_headers_opc_client_info_s | string | Value of the opc-client-info HTTP header recorded for the OCI request. |
| data_request_headers_opc_obo_token_s | string | Legacy opc-obo-token request-header value; the current DCR intentionally emits an empty value. |
| data_request_headers_opc_principal_s | string | Value of the opc-principal HTTP header recorded for the OCI request. |
| data_request_headers_opc_request_id_s | string | Value of the opc-request-id HTTP header recorded for the OCI request. |
| data_request_headers_opc_retry_token_s | string | Value of the opc-retry-token HTTP header recorded for the OCI request. |
| data_request_headers_Origin_s | string | Value of the Origin HTTP header recorded for the OCI request. |
| data_request_headers_Referer_s | string | Value of the Referer HTTP header recorded for the OCI request. |
| data_request_headers_User_Agent_s | string | Value of the User-Agent HTTP header recorded for the OCI request. |
| data_request_headers_x_content_sha256_s | string | Value of the x-content-sha256 HTTP header recorded for the OCI request. |
| data_request_headers_x_date_t | datetime | Timestamp parsed from the x-date HTTP header of the audited OCI request. |
| data_request_headers_X_Forwarded_For_s | string | Value of the X-Forwarded-For HTTP header recorded for the OCI request. |
| data_request_headers_X_Forwarded_Host_s | string | Value of the X-Forwarded-Host HTTP header recorded for the OCI request. |
| data_request_headers_X_Forwarded_Port_s | string | Value of the X-Forwarded-Port HTTP header recorded for the OCI request. |
| data_request_headers_X_Forwarded_Proto_s | string | Value of the X-Forwarded-Proto HTTP header recorded for the OCI request. |
| data_request_headers_X_OCI_LB_NetworkMetadata_s | string | Value of the X-OCI-LB-NetworkMetadata HTTP header recorded for the OCI request. |
| data_request_headers_X_OCI_LB_PrivateAccessMetadata_s | string | Value of the X-OCI-LB-PrivateAccessMetadata HTTP header recorded for the OCI request. |
| data_request_headers_X_Oracle_Auth_Client_CN_s | string | Value of the X-Oracle-Auth-Client-CN HTTP header recorded for the OCI request. |
| data_request_headers_X_Real_IP_s | string | Value of the X-Real-IP HTTP header recorded for the OCI request. |
| data_request_headers_X_Real_Port_s | string | Value of the X-Real-Port HTTP header recorded for the OCI request. |
| data_request_id_s | string | Unique request identifier recorded in the OCI audit payload. |
| data_request_parameters_accessLevel_s | string | Access-level parameter supplied to the audited OCI API operation. |
| data_request_parameters_availabilityDomain_s | string | Availability-domain parameter supplied in the audited OCI request. |
| data_request_parameters_compartmentId_s | string | Compartment identifier supplied in the audited request parameters. |
| data_request_parameters_compartmentIdInSubtree_b | bool | Subtree-selection flag supplied in the audited request parameters. |
| data_request_parameters_endTime_t | datetime | End timestamp supplied in the audited OCI request parameters. |
| data_request_parameters_fields_s | string | Requested response-field selection recorded in the audited request parameters. |
| data_request_parameters_granularity_s | string | Aggregation granularity supplied in the audited request parameters. |
| data_request_parameters_id_s | string | Service-specific resource identifier supplied as the request's id parameter. |
| data_request_parameters_imageId_s | string | Compute image identifier supplied in the audited request parameters. |
| data_request_parameters_includeSubcompartments_b | bool | Whether the caller requested results from subcompartments. |
| data_request_parameters_instanceId_s | string | Compute instance identifier supplied in the audited request parameters. |
| data_request_parameters_isBanner_b | bool | Service-specific isBanner flag supplied in the audited request parameters. |
| data_request_parameters_isMergeEnabled_s | string | Merge-behavior setting supplied in the audited request parameters, retained as text. |
| data_request_parameters_lifecycleState_s | string | Resource lifecycle-state filter supplied in the audited request. |
| data_request_parameters_limit_d | real | Maximum result count requested by the caller for the OCI API operation. |
| data_request_parameters_name_s | string | Resource-name parameter supplied in the audited OCI request. |
| data_request_parameters_operatingSystem_s | string | Operating-system parameter supplied in the audited OCI request. |
| data_request_parameters_operatingSystemVersion_s | string | Operating-system version supplied in the audited OCI request. |
| data_request_parameters_page_s | string | Pagination token supplied by the caller to retrieve an OCI API result page. |
| data_request_parameters_param0_s | string | Service-specific positional value recorded as param0 in the audited request parameters. |
| data_request_parameters_protocol_s | string | Protocol parameter supplied in the audited OCI request. |
| data_request_parameters_serviceName_s | string | Service-name parameter supplied to the audited OCI API operation. |
| data_request_parameters_shape_s | string | Compute shape supplied in the audited request parameters. |
| data_request_parameters_sortBy_s | string | Result-ordering field requested by the caller for the OCI API operation. |
| data_request_parameters_sortOrder_s | string | Sort direction requested by the caller for the OCI API operation. |
| data_request_parameters_startTime_t | datetime | Start timestamp supplied in the audited OCI request parameters. |
| data_request_parameters_streamPoolId_s | string | OCI Streaming pool identifier supplied in the audited request. |
| data_request_parameters_subnetId_s | string | Subnet identifier supplied in the audited request parameters. |
| data_request_parameters_tenancy_s | string | Tenancy value supplied in the audited OCI request parameters. |
| data_request_parameters_userId_s | string | User identifier supplied in the audited request parameters. |
| data_request_parameters_vcnId_s | string | Virtual cloud network identifier supplied in the audited request parameters. |
| data_request_path_s | string | Path of the OCI API request recorded in the audit payload. |
| data_resourceId_s | string | OCID or service-specific identifier of the resource emitting the event. |
| data_response_headers_Access_Control_Allow_Credentials_s | string | Value of the Access-Control-Allow-Credentials HTTP header recorded for the OCI response. |
| data_response_headers_access_control_allow_methods_s | string | Value of the lowercase access-control-allow-methods HTTP header recorded for the OCI response. |
| data_response_headers_Access_Control_Allow_Origin_s | string | Value of the Access-Control-Allow-Origin HTTP header recorded for the OCI response. |
| data_response_headers_Access_Control_Expose_Headers_s | string | Value of the Access-Control-Expose-Headers HTTP header recorded for the OCI response. |
| data_response_headers_Cache_Control_s | string | Cache-Control HTTP response header selected from the OCI response's original-case or lowercase header value. |
| data_response_headers_Connection_s | string | Value of the Connection HTTP header recorded for the OCI response. |
| data_response_headers_Content_Encoding_s | string | Value of the Content-Encoding HTTP header recorded for the OCI response. |
| data_response_headers_Content_Length_d | real | Numeric Content-Length HTTP header recorded for the OCI response. |
| data_response_headers_Content_Security_Policy_s | string | Value of the Content-Security-Policy HTTP header recorded for the OCI response. |
| data_response_headers_Content_Type_s | string | Value of the Content-Type HTTP header recorded for the OCI response. |
| data_response_headers_Date_t | datetime | Timestamp parsed from the Date HTTP header of the OCI response. |
| data_response_headers_Etag_s | string | Value of the Etag HTTP header recorded for the OCI response. |
| data_response_headers_Location_s | string | Value of the Location HTTP header recorded for the OCI response. |
| data_response_headers_opc_limit_d | real | Result-limit value returned in the OCI opc-limit HTTP response header. |
| data_response_headers_opc_next_page_s | string | Pagination token returned in the OCI opc-next-page HTTP response header. |
| data_response_headers_opc_prev_page_s | string | Pagination token returned in the OCI opc-prev-page HTTP response header. |
| data_response_headers_opc_previous_page_s | string | Pagination token returned in the OCI opc-previous-page HTTP response header. |
| data_response_headers_Opc_Request_Id_s | string | Value of the Opc-Request-Id HTTP header recorded for the OCI response. |
| data_response_headers_opc_work_request_id_s | string | Work-request identifier returned in the OCI opc-work-request-id HTTP response header. |
| data_response_headers_Pragma_s | string | Value of the Pragma HTTP header recorded for the OCI response. |
| data_response_headers_Strict_Transport_Security_s | string | Value of the Strict-Transport-Security HTTP header recorded for the OCI response. |
| data_response_headers_Timing_Allow_Origin_s | string | Value of the Timing-Allow-Origin HTTP header recorded for the OCI response. |
| data_response_headers_Transfer_Encoding_s | string | Value of the Transfer-Encoding HTTP header recorded for the OCI response. |
| data_response_headers_Vary_s | string | Value of the Vary HTTP header recorded for the OCI response. |
| data_response_headers_x_api_id_s | string | Value of the x-api-id HTTP header recorded for the OCI response. |
| data_response_headers_X_Content_Type_Options_s | string | Value of the X-Content-Type-Options HTTP header recorded for the OCI response. |
| data_response_headers_X_Frame_Options_s | string | Value of the X-Frame-Options HTTP header recorded for the OCI response. |
| data_response_headers_X_Xss_Protection_s | string | Value of the X-Xss-Protection HTTP header recorded for the OCI response. |
| data_response_payload_id_s | string | Resource identifier recorded in the audited response payload. |
| data_response_payload_resourceName_s | string | Resource name recorded in the audited response payload. |
| data_response_responseTime_d | real | Service response-time value recorded in the OCI audit payload. |
| data_response_status_d | int | Numeric HTTP response status recorded in the OCI audit payload. |
| data_sourceAddress_s | string | Source IP address recorded in the network-flow payload. |
| data_sourcePort_d | int | Source transport port recorded in the network-flow payload. |
| data_startTime_d | int | Start of the network-flow observation interval, recorded as seconds since the Unix epoch. |
| data_stateChange_current_compartmentId_s | string | Compartment identifier recorded in the resource's post-operation state. |
| data_stateChange_current_configuration_s | string | Service-specific resource configuration recorded in the post-operation state. |
| data_stateChange_current_definedTags_Oracle_Tags_s | string | Oracle-Tags namespace values recorded in the resource's post-operation defined tags. |
| data_stateChange_current_definedTags_s | string | Defined tags recorded in the resource's post-operation state. |
| data_stateChange_current_displayName_s | string | Display name recorded in the resource's post-operation state. |
| data_stateChange_current_fingerprint_s | string | Key fingerprint recorded in the resource's post-operation state. |
| data_stateChange_current_freeformTags_s | string | Free-form tags recorded in the resource's post-operation state. |
| data_stateChange_current_id_s | string | Resource identifier recorded in the post-operation state. |
| data_stateChange_current_Instance_agentConfig_s | string | Compute instance agent configuration recorded in the post-operation resource snapshot. |
| data_stateChange_current_Instance_availabilityConfig_s | string | Compute instance availability configuration recorded in the post-operation resource snapshot. |
| data_stateChange_current_Instance_availabilityDomain_s | string | Compute instance availability domain recorded in the post-operation resource snapshot. |
| data_stateChange_current_Instance_compartmentId_s | string | Compute instance compartment identifier recorded in the post-operation resource snapshot. |
| data_stateChange_current_Instance_definedTags_s | string | Compute instance defined tags recorded in the post-operation resource snapshot. |
| data_stateChange_current_Instance_displayName_s | string | Compute instance display name recorded in the post-operation resource snapshot. |
| data_stateChange_current_instanceId_s | string | Compute instance identifier recorded in the resource's post-operation state. |
| data_stateChange_current_isEnabled_b | bool | Enabled-state flag recorded in the resource's post-operation state. |
| data_stateChange_current_keyId_s | string | Key identifier recorded in the resource's post-operation state. |
| data_stateChange_current_keyValue_s | string | Key value recorded in the resource's post-operation state. |
| data_stateChange_current_lifecycleDetails_s | string | Lifecycle status details recorded in the resource's post-operation state. |
| data_stateChange_current_lifecycleState_s | string | Lifecycle state recorded in the resource's post-operation state. |
| data_stateChange_current_LoadBalancers_s | string | Load balancer configuration recorded in the resource's post-operation state. |
| data_stateChange_current_logGroupId_s | string | Log group identifier recorded in the resource's post-operation state. |
| data_stateChange_current_logType_s | string | Log category or type recorded in the resource's post-operation state. |
| data_stateChange_current_retentionDuration_d | real | Retention duration value recorded in the resource's post-operation state. |
| data_stateChange_current_systemTags_orcl_cloud_s | string | Oracle-managed system tags recorded in the resource's post-operation state. |
| data_stateChange_current_tenancyId_s | string | Tenancy identifier recorded in the resource's post-operation state. |
| data_stateChange_current_timeCreated_t | datetime | Creation timestamp recorded in the resource's post-operation state. |
| data_stateChange_current_timeLastModified_t | datetime | Last-modified timestamp recorded in the resource's post-operation state. |
| data_stateChange_current_timeUpdated_t | datetime | Last-update timestamp recorded in the resource's post-operation state. |
| data_stateChange_current_userDisplayName_s | string | User display name recorded in the resource's post-operation state. |
| data_stateChange_current_userId_s | string | User identifier recorded in the resource's post-operation state. |
| data_stateChange_current_userName_s | string | User name recorded in the resource's post-operation state. |
| data_status_s | string | Collection status reported in the OCI flow-log payload. |
| data_version_s | string | Version of the OCI flow-log payload format. |
| dataschema_s | string | Schema identifier or version describing the OCI event payload. |
| DstBytes | int | Byte count derived from the OCI network-flow payload. |
| DstIpAddr | string | Destination IP address derived from the OCI network-flow payload. |
| DstPortNumber | int | Destination transport port derived from the OCI network-flow payload. |
| EventEndTime | datetime | End timestamp derived from the OCI event payload; network-flow epoch values are converted to UTC. |
| EventMessage | string | Event message selected from the service payload or audited response message. |
| EventProduct | string | Product label carried by the connector's input stream for the event. |
| EventStartTime | datetime | Start timestamp derived from the OCI event payload; network-flow epoch values are converted to UTC. |
| EventType | string | OCI service event type declared by the log envelope. |
| EventVendor | string | Vendor label carried by the connector's input stream for the event. |
| HttpRequestMethod | string | HTTP method of the audited OCI API request. |
| HttpStatusCode | string | HTTP response status of the audited OCI API request, retained as text. |
| HttpUserAgentOriginal | string | Original client user-agent value recorded in the OCI identity payload. |
| id | string | Source-assigned unique identifier for the OCI log event. |
| id_s | string | Text copy of the source-assigned OCI log event identifier. |
| NetworkProtocol | string | Protocol label derived from the OCI network-flow payload. |
| oracle | dynamic | OCI logging metadata identifying the tenancy, compartment, log group, and log source. |
| oracle_compartmentid_s | string | OCID of the compartment associated with the OCI log. |
| oracle_ingestedtime_t | datetime | Timestamp at which OCI Logging ingested the event. |
| oracle_loggroupid_s | string | OCID of the OCI log group containing the event. |
| oracle_logid_s | string | OCID of the OCI log containing the event. |
| oracle_tenantid_s | string | OCID of the OCI tenancy associated with the log. |
| oracle_vniccompartmentocid_s | string | OCID of the compartment containing the virtual network interface associated with the flow log. |
| oracle_vnicocid_s | string | OCID of the virtual network interface associated with the flow log. |
| oracle_vnicsubnetocid_s | string | OCID of the subnet containing the virtual network interface associated with the flow log. |
| source_s | string | Resource or input source that generated the OCI log event. |
| specversion_s | string | CloudEvents specification version declared by the OCI log envelope. |
| SrcIpAddr | string | Source IP address selected from the network-flow source or audit-request client address. |
| SrcPortNumber | int | Source transport port derived from the OCI network-flow payload. |
| StreamName | string | OCI Streaming input identifier carried in the connector's stream field. |
| time_t | datetime | Timestamp from the original OCI log envelope, retained separately from the ingestion timestamp. |
| TimeGenerated | datetime | UTC event timestamp taken from the OCI log envelope. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md)

## Connectors (1)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Oracle Cloud Infrastructure (via Codeless Connector Framework)](../connectors/oraclecloudinfraconnector.md) |  |

---

## Content Items Using This Table (32)

### Analytic Rules (10)

**In solution [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [OCI - Discovery activity](../content/oracle-cloud-infrastructure-oci-discovery-activity-61f995d7-8038-4ff0-ad2b-eccfd18fcc8c-3b103bbb.md) |  |
| [OCI - Event rule deleted](../content/oracle-cloud-infrastructure-oci-event-rule-deleted-31b15699-0b55-4246-851e-93f9cefb6f5c-52b327bf.md) |  |
| [OCI - Inbound SSH connection](../content/oracle-cloud-infrastructure-oci-inbound-ssh-connection-eb6e07a1-2895-4c55-9c27-ac84294f0e46-b168a5f8.md) |  |
| [OCI - Insecure metadata endpoint](../content/oracle-cloud-infrastructure-oci-insecure-metadata-endpoint-9c4b1b9c-6462-41ce-8f2e-ce8c104331fc-b22ffd8a.md) |  |
| [OCI - Instance metadata access](../content/oracle-cloud-infrastructure-oci-instance-metadata-access-a55b4bbe-a014-4ae9-a50d-441ba5e98b65-9c40229f.md) |  |
| [OCI - Multiple instances launched](../content/oracle-cloud-infrastructure-oci-multiple-instances-launched-a79cf2b9-a511-4282-ba5d-812e14b07831-c81054f3.md) |  |
| [OCI - Multiple instances terminated](../content/oracle-cloud-infrastructure-oci-multiple-instances-terminated-252e651d-d825-480c-bdeb-8b239354577d-58dfd5da.md) |  |
| [OCI - Multiple rejects on rare ports](../content/oracle-cloud-infrastructure-oci-multiple-rejects-on-rare-ports-482c24b9-a700-4b2a-85d3-1c42110ba78c-1acf665f.md) |  |
| [OCI - SSH scanner](../content/oracle-cloud-infrastructure-oci-ssh-scanner-e087d4fb-af0b-4e08-a067-b9ba9e5f8840-a4b0a62f.md) |  |
| [OCI - Unexpected user agent](../content/oracle-cloud-infrastructure-oci-unexpected-user-agent-a0b9a7ca-3e6d-4996-ae35-759df1d67a54-ec9d7de9.md) |  |

### Defender Custom Detections (10)

**In solution [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [OCI - Discovery activity](../content/oracle-cloud-infrastructure-oci-discovery-activity-xdr-61f995d7-8038-4ff0-ad2b-eccfd18fcc8c-30a4cc83.md) |  |
| [OCI - Event rule deleted](../content/oracle-cloud-infrastructure-oci-event-rule-deleted-xdr-31b15699-0b55-4246-851e-93f9cefb6f5c-10c96591.md) |  |
| [OCI - Inbound SSH connection](../content/oracle-cloud-infrastructure-oci-inbound-ssh-connection-xdr-eb6e07a1-2895-4c55-9c27-ac84294f0e46-035cd99e.md) |  |
| [OCI - Insecure metadata endpoint](../content/oracle-cloud-infrastructure-oci-insecure-metadata-endpoint-xdr-9c4b1b9c-6462-41ce-8f2e-ce8c104331fc-cf237501.md) |  |
| [OCI - Instance metadata access](../content/oracle-cloud-infrastructure-oci-instance-metadata-access-xdr-a55b4bbe-a014-4ae9-a50d-441ba5e98b65-a2263443.md) |  |
| [OCI - Multiple instances launched](../content/oracle-cloud-infrastructure-oci-multiple-instances-launched-xdr-a79cf2b9-a511-4282-ba5d-812e14b07831-18c444dd.md) |  |
| [OCI - Multiple instances terminated](../content/oracle-cloud-infrastructure-oci-multiple-instances-terminated-xdr-252e651d-d825-480c-bdeb-8b239354577d-cd04496b.md) |  |
| [OCI - Multiple rejects on rare ports](../content/oracle-cloud-infrastructure-oci-multiple-rejects-on-rare-ports-xdr-482c24b9-a700-4b2a-85d3-1c42110ba78c-43e6deca.md) |  |
| [OCI - SSH scanner](../content/oracle-cloud-infrastructure-oci-ssh-scanner-xdr-e087d4fb-af0b-4e08-a067-b9ba9e5f8840-5d17a651.md) |  |
| [OCI - Unexpected user agent](../content/oracle-cloud-infrastructure-oci-unexpected-user-agent-xdr-a0b9a7ca-3e6d-4996-ae35-759df1d67a54-6468a06c.md) |  |

### Hunting Queries (10)

**In solution [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md):**

| Hunting Query | Selection Criteria |
|:-------------|:-------------------|
| [OCI - Delete operations](../content/oracle-cloud-infrastructure-oci-delete-operations-eed33749-85c4-47cc-9776-12eeb3172888-62fef1b2.md) |  |
| [OCI - Deleted users](../content/oracle-cloud-infrastructure-oci-deleted-users-4f7c20dc-702c-491d-908e-3b5f8bdc73ab-9424b8e4.md) |  |
| [OCI - Destination ports (inbound traffic)](../content/oracle-cloud-infrastructure-oci-destination-ports-inbound-traffic-3bdfa923-3fc8-4651-8954-dab2bef2bdd1-7abbc360.md) |  |
| [OCI - Destination ports (outbound traffic)](../content/oracle-cloud-infrastructure-oci-destination-ports-outbound-traffic-fff09b57-24ff-4e47-8a29-6292b0310e19-a5e0c310.md) |  |
| [OCI - Launched instances](../content/oracle-cloud-infrastructure-oci-launched-instances-3df69415-2dec-4457-9433-97a3c15a4b70-2f0f2a81.md) |  |
| [OCI - New users](../content/oracle-cloud-infrastructure-oci-new-users-c411dc09-a8ca-44f9-a594-242b5e90ada8-53c9f4f0.md) |  |
| [OCI - Terminated instances](../content/oracle-cloud-infrastructure-oci-terminated-instances-51101a78-a802-4a83-ac02-ef31416ffbc7-09371e34.md) |  |
| [OCI - Update activities](../content/oracle-cloud-infrastructure-oci-update-activities-e4353276-19a5-4833-a271-be507170269e-51a407a0.md) |  |
| [OCI - Updated instances](../content/oracle-cloud-infrastructure-oci-updated-instances-7b17d83a-7a88-4867-accf-494736bcec50-72bc8aa3.md) |  |
| [OCI - User source IP addresses](../content/oracle-cloud-infrastructure-oci-user-source-ip-addresses-01dc84d2-ef1d-4df6-9499-e1c4a305f01f-d4d386ac.md) |  |

### Workbooks (1)

**In solution [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [OracleCloudInfrastructureOCI](../content/oracle-cloud-infrastructure-oraclecloudinfrastructureoci-601b3646.md) |  |

### Defender Workbooks (1)

**In solution [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Oracle Cloud Infrastructure](../content/oracle-cloud-infrastructure-oracle-cloud-infrastructure-33728064-c3d2-5828-a047-55706b0c144d-1ae649eb.md) |  |

## Parsers Using This Table (3)

### ASIM Parsers (2)

| Parser | Schema | Product | Selection Criteria |
|:-------|:-------|:--------|:-------------------|
| [ASimAuditEventOracleOCI](../asim/asimauditeventoracleoci.md) | AuditEvent | Oracle Cloud Infrastructure |  |
| [ASimAuthenticationOracleOCI](../asim/asimauthenticationoracleoci.md) | Authentication | Oracle Cloud Infrastructure |  |

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [OCILogs](../parsers/ocilogs.md) | [Oracle Cloud Infrastructure](../solutions/oracle-cloud-infrastructure.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

