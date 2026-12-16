# SalesforceServiceCloudV3_CL

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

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
- [Content Items](#content-items-using-this-table)
- [Parsers](#parsers-using-this-table)

## Schema (458 columns)

**Source:** [Connector definition](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Salesforce%20Service%20Cloud%5CData%20Connectors%5CSalesforceSentinelConnector_CCP/SalesforceServiceCloud_Tables.json)

| Column Name | Type | Description |
|:------------|:-----|:------------|
| AccessError | string | The access error. |
| Action | string | The action performed. |
| ActionMessage | string | The action message. |
| ActionName | string | The action name. |
| ActionType | string | The action type. |
| ActionVersion | string | The action version. |
| ActualLoggedInUserId | string | The actual logged-in user ID. |
| AgentAction | string | The agent action. |
| AllOrNone | string | Indicates if the operation is all or none. |
| AnalyticsMode | string | The analytics mode. |
| ApiCaller | string | The API caller. |
| ApiClientCategory | string | The API client category. |
| ApiFamily | string | The API family. |
| ApiResource | string | The API resource. |
| ApiType | string | The API type. |
| ApiVersion | string | The API version. |
| AppName | string | The app name. |
| AppType | string | The app type. |
| ArticleId | string | The article ID. |
| ArticleStatus | string | The article status. |
| ArticleVersion | string | The article version. |
| ArticleVersionId | string | The article version ID. |
| AssetId | string | The asset ID. |
| AssetType | string | The asset type. |
| AuthenticationContextClassReference | string | The authentication context class reference. |
| AuthenticationMethodReference | string | The authentication method reference. |
| AuthenticationServiceId | string | The authentication service ID. |
| AverageRowSize | string | The average row size. |
| B2bEdition | string | The B2B edition. |
| B2bVersion | string | The B2B version. |
| BatchId | string | The batch ID. |
| BlockedUri | string | The blocked URI. |
| BlockedUriDomain | string | The blocked URI domain. |
| BotIdentifier | string | The bot identifier. |
| BotSessionIdentifier | string | The bot session identifier. |
| BrowserDeviceType | string | The browser device type. |
| BrowserName | string | The browser name. |
| BrowserType | string | The browser type. |
| BrowserVersion | string | The browser version. |
| Bytes | string | The bytes. |
| CallerPackageNamespace | string | The caller package namespace. |
| CalloutTime | string | The callout time. |
| CancelledReason | string | The cancelled reason. |
| ChangeSetName | string | The change set name. |
| CipherSuite | string | The cipher suite. |
| ClassName | string | The class name. |
| ClickedRecordId | string | The clicked record ID. |
| ClientGeo | string | The client geographic location. |
| ClientId | string | The client ID. |
| ClientInfo | string | The client info. |
| ClientIp | string | The client IP address. |
| ClientName | string | The name of the client. |
| ClientVersion | string | The client version. |
| ColumnNumber | string | The column number. |
| ComponentId | string | The component ID. |
| ComponentIdDerived | string | The component ID derived. |
| ComponentName | string | The component name. |
| ConcurrencyMode | string | The concurrency mode. |
| ConnectedAppId | string | The connected app ID. |
| ConnectedAppName | string | The connected app name. |
| ConnectEnd | string | The connection end time. |
| ConnectionType | string | The connection type. |
| ConnectStart | string | The connection start time. |
| ConsoleId | string | The console ID. |
| ConsoleIdDerived | string | The console ID derived. |
| Context | string | The context. |
| ContextId | string | The context ID. |
| ContextMap | string | The context map. |
| ContinuationId | string | The continuation ID. |
| ControllerType | string | The controller type. |
| CorrelationId | string | The correlation ID. |
| Count | string | The count. |
| CountryCode | string | The country code. |
| CountsAgainstApiLimit | string | Indicates if the request counts against the API limit. |
| CpuTime | string | The CPU time. |
| CurrentSandboxOrgId | string | The current sandbox org ID. |
| DashboardComponentId | string | The dashboard component ID. |
| DashboardId | string | The dashboard ID. |
| DashboardIdDerived | string | The dashboard ID derived. |
| DashboardType | string | The dashboard type. |
| Data | string | The data. |
| DatasetIds | string | The dataset IDs. |
| DataSourceName | string | The data source name. |
| DbBlocks | string | The database blocks. |
| DbCpuTime | string | The database CPU time. |
| DbTotalTime | string | The database total time. |
| DecodedBodySize | string | The decoded body size. |
| DelegatedUserId | string | The delegated user ID. |
| DelegatedUserIdDerived | string | The derived delegated user ID. |
| DelegatedUserName | string | The delegated user name. |
| DeliveryId | string | The delivery ID. |
| DeliveryLocation | string | The delivery location. |
| Description | string | The description. |
| DeviceId | string | The device ID. |
| DeviceModel | string | The device model. |
| DevicePlatform | string | The device platform. |
| DeviceSessionId | string | The device session ID. |
| Directive | string | The directive. |
| DisplayType | string | The display type. |
| Disposition | string | The disposition. |
| DmlType | string | The DML type. |
| DocumentId | string | The document ID. |
| DocumentIdDerived | string | The document ID derived. |
| DocumentUri | string | The document URI. |
| Domain | string | The domain. |
| DomainLookupEnd | string | The domain lookup end time. |
| DomainLookupStart | string | The domain lookup start time. |
| DomComplete | string | The DOM complete time. |
| DomContentLoadedEventEnd | string | The DOM content loaded event end time. |
| DomContentLoadedEventStart | string | The DOM content loaded event start time. |
| DomInteractive | string | The DOM interactive time. |
| DownloadError | string | The download error. |
| DownloadFormat | string | The download format. |
| DstBytes | string | The destination bytes. |
| DstUser | string | The destination user. |
| DstUserSid | string | The destination user SID. |
| DstUserSidDerived | string | The destination user SID derived. |
| Duration | string | The duration. |
| DvcAction | string | The DVC action. |
| DvcOs | string | The DVC OS. |
| DvcOsName | string | The DVC OS name. |
| DvcOsVersion | string | The DVC OS version. |
| EasySuiteValue | string | The easy suite value. |
| EffectiveAccountId | string | The effective account ID. |
| EffectivePageTime | string | The effective page time. |
| EffectivePageTimeDeviation | string | The effective page time deviation. |
| EffectivePageTimeDeviationErrorType | string | The effective page time deviation error type. |
| EffectivePageTimeDeviationReason | string | The effective page time deviation reason. |
| EncodedBodySize | string | The encoded body size. |
| Entity | string | The entity. |
| EntityId | string | The entity ID. |
| EntityName | string | The entity name. |
| EntityType | string | The entity type. |
| EntryPoint | string | The entry point. |
| Ept | string | The EPT. |
| ErrorCode | string | The error code. |
| ErrorDescription | string | The error description. |
| ErrorMessage | string | The error message. |
| ErrorTimestamp | string | The error timestamp. |
| EvaluationTimeMs | string | The evaluation time in milliseconds. |
| EventCount | string | The event count. |
| EventEndTime | string | The event end time. |
| EventObjectType | string | The type. |
| EventResult | string | The event result. |
| EventTimestamp | string | The event timestamp. |
| EventType | string | The type of the event. |
| ExceptionCategory | string | The exception category. |
| ExceptionMessage | string | The exception message. |
| ExceptionType | string | The exception type. |
| ExecTime | string | The execution time of the request. |
| ExecuteMs | string | The execution time in milliseconds. |
| Expand | string | The expand clause. |
| ExternalObject | string | The external object. |
| FailureReason | string | The failure reason. |
| FailureType | string | The failure type. |
| FeatureId | string | The feature ID. |
| FetchMs | string | The fetch time in milliseconds. |
| FetchStart | string | The fetch start time. |
| FilePreviewType | string | The file preview type. |
| FileSize | string | The file size. |
| FileType | string | The file type. |
| Filter | string | The filter. |
| FirstEntityId | string | The first entity ID. |
| FirstInterimResponseStart | string | The first interim response start time. |
| FlowLoadTime | string | The flow load time. |
| FlowProcessType | string | The flow process type. |
| FlowVersionId | string | The flow version ID. |
| ForwardedForIp | string | The forwarded-for IP address. |
| GrandparentUiElement | string | The grandparent UI element. |
| GroupId | string | The group ID. |
| GroupType | string | The group type. |
| HasChart | string | Indicates if the report has a chart. |
| Having | string | The HAVING clause. |
| Host | string | The host. |
| HttpHeaders | string | The HTTP headers. |
| HttpMethod | string | The HTTP method. |
| HttpReferer | string | The HTTP referer. |
| HttpReferrerOriginal | string | The HTTP referrer original. |
| HttpUserAgent | string | The HTTP user agent. |
| HttpUserAgentOriginal | string | The HTTP user agent original. |
| InitialReferenceIds | string | The initial reference IDs. |
| InitiatorType | string | The initiator type. |
| InsecureUri | string | The insecure URI. |
| InvocationSource | string | The invocation source. |
| InvokingApexClassName | string | The invoking Apex class name. |
| IsAjaxRequest | string | Indicates if the request is an AJAX request. |
| IsApi | string | Indicates if the request is an API request. |
| IsBlockedRedirection | string | Indicates if the redirection was blocked. |
| IsCancelled | string | Indicates if the operation was cancelled. |
| IsError | string | Indicates if there was an error. |
| IsFirstRequest | string | Indicates if this is the first request. |
| IsGuest | string | Indicates if the user is a guest. |
| IsInitial | string | Indicates if this is the initial request. |
| IsLongRunningRequest | string | Indicates if the job is a long-running request. |
| IsManaged | string | Indicates if the package is managed. |
| IsMobile | string | Indicates if the job is mobile. |
| IsNew | string | Indicates if the job is new. |
| IsPush | string | Indicates if this is a push operation. |
| IsReleased | string | Indicates if the package is released. |
| IsRequestCollationOn | string | Indicates if request collation is on. |
| IsRetry | string | Indicates if this is a retry. |
| IsScheduled | string | Indicates if the job is scheduled. |
| IsSecure | string | Indicates if the connection is secure. |
| IsSuccess | string | Indicates if the operation was successful. |
| IsSuccessful | string | Indicates if the operation was successful. |
| JobId | string | The job ID. |
| JobStatus | string | The job status. |
| KeyId | string | The key ID. |
| KeyIdDerived | string | The derived key ID. |
| KeyPrefix | string | The key prefix. |
| KeyType | string | The key type. |
| Language | string | The language. |
| LargeLanguageModel | string | The large language model. |
| LastVersion | string | The last version. |
| Library | string | The library. |
| LicenseContext | string | The license context. |
| Limit | string | The limit. |
| LimitUsagePercent | string | The limit usage percent. |
| LineNumber | string | The line number. |
| LoadEventEnd | string | The load event end time. |
| LoadEventStart | string | The load event start time. |
| LogGroupId | string | The log group ID. |
| LoginKey | string | The login key. |
| LoginStatus | string | The login status. |
| LoginSubType | string | The login sub type. |
| LoginType | string | The login type. |
| LoginUrl | string | The login URL. |
| MalformedUrl | string | Indicates if the URL was malformed. |
| ManagedPackageNamespace | string | The managed package namespace. |
| MasterReportId | string | The master report ID. |
| MediaType | string | The media type. |
| MemberId | string | The member ID. |
| Message | string | The message. |
| Method | string | The method. |
| MethodName | string | The method name. |
| Name | string | The name. |
| NamedCredentialName | string | The named credential name. |
| NavigationType | string | The navigation type. |
| NetworkDuration | string | The network duration. |
| NetworkId | string | The network ID. |
| NextHopProtocol | string | The next hop protocol. |
| NextLink | string | The next link. |
| NumberBuckets | string | The number of buckets. |
| NumberColumns | string | The number of columns. |
| NumberExceptionFilters | string | The number of exception filters. |
| NumberFailures | string | The number of failures. |
| NumberFields | string | The number of fields. |
| NumberOfErrors | string | The number of errors. |
| NumberOfInterviews | string | The number of interviews. |
| NumberOfRecords | string | The number of records. |
| NumberRequests | string | The number of requests. |
| NumberSoqlQueries | string | The number of SOQL queries. |
| NumClicks | string | The number of clicks. |
| NumGraphDepth | string | The number of graph depth levels. |
| NumResults | string | The number of results. |
| NumRetries | string | The number of retries. |
| NumRows | string | The number of rows. |
| NumSessions | string | The number of sessions. |
| Offset | string | The offset. |
| Operation | string | The operation. |
| OperationStage | string | The operation stage. |
| OperationState | string | The operation state. |
| OperationStatus | string | The operation status. |
| OperationTime | string | The operation time. |
| OperationType | string | The operation type. |
| Orderby | string | The order by clause. |
| OrganizationId | string | The organization ID. |
| Origin | string | The origin. |
| OriginRequestId | string | The origin request ID. |
| OsName | string | The operating system name. |
| OsVersion | string | The operating system version. |
| PackageName | string | The package name. |
| PageAppName | string | The page app name. |
| PageContext | string | The page context. |
| PageEntityId | string | The page entity ID. |
| PageEntityType | string | The page entity type. |
| PageFlexiPageNameOrId | string | The FlexiPage name or ID. |
| PageFlexiPageType | string | The FlexiPage type. |
| PageId | string | The page ID. |
| PageName | string | The page name. |
| PageStartTime | string | The page start time. |
| PageUrl | string | The page URL. |
| ParentCallout | string | The parent callout. |
| ParentUiElement | string | The parent UI element. |
| Path | string | The path. |
| PendingSandboxOrgId | string | The pending sandbox org ID. |
| PermissionType | string | The permission type. |
| PlannerIdentifier | string | The planner identifier. |
| PlatformType | string | The platform type. |
| PolicyId | string | The policy ID. |
| PolicyIdDerived | string | The derived policy ID. |
| PrefixesSearched | string | The prefixes searched. |
| PrevpageAppName | string | The previous page app name. |
| PrevpageContext | string | The previous page context. |
| PrevpageEntityId | string | The previous page entity ID. |
| PrevpageEntityType | string | The previous page entity type. |
| PrevpageUrl | string | The previous page URL. |
| PricingApiEndpoint | string | The pricing API endpoint. |
| PricingDetails | string | The pricing details. |
| PricingErrorCode | string | The pricing error code. |
| PricingLogName | string | The pricing log name. |
| PricingProcedure | string | The pricing procedure. |
| PricingStatus | string | The pricing status. |
| ProcessType | string | The process type. |
| PromptTemplate | string | The prompt template. |
| ProviderType | string | The provider type. |
| Query | string | The query. |
| QueryId | string | The query ID. |
| QueryIdentifier | string | The query identifier. |
| QueryType | string | The query type. |
| Quiddity | string | The quiddity. |
| Rank | string | The rank. |
| RateLimitUsagePercent | string | The rate limit usage percent. |
| ReadTime | string | The read time. |
| RecordId | string | The record ID. |
| RecordIdDerived | string | The derived record ID. |
| RecordsFailed | string | The number of records failed. |
| RecordsProcessed | string | The number of records processed. |
| RecordType | string | The record type. |
| RedirectCount | string | The redirect count. |
| RedirectEnd | string | The redirect end time. |
| RedirectReason | string | The redirect reason. |
| RedirectStart | string | The redirect start time. |
| Referrer | string | The referrer. |
| ReferrerUri | string | The referrer URI. |
| RelatedEntityId | string | The related entity ID. |
| RelatedList | string | The related list. |
| RemoteAddress | string | The remote address. |
| RenderBlockingStatus | string | The render blocking status. |
| RenderingType | string | The rendering type. |
| ReopenCount | string | The reopen count. |
| ReportDescription | string | The report description. |
| ReportId | string | The report ID. |
| ReportIdDerived | string | The derived report ID. |
| RequestCount | string | The request count. |
| RequestedAccessLevel | string | The requested access level. |
| RequestFormSize | string | The request form size. |
| RequestId | string | The request ID. |
| RequestMethod | string | The request method. |
| RequestPath | string | The request path. |
| Requests | string | The requests. |
| RequestSize | string | The size of the request payload. |
| RequestsLimit | string | The requests limit. |
| RequestStart | string | The request start time. |
| RequestStatus | string | The request status. |
| RequestType | string | The request type. |
| RequestUri | string | The request URI. |
| ResolutionType | string | The resolution type. |
| ResourceSample | string | The resource sample. |
| ResponseEnd | string | The response end time. |
| ResponseSize | string | The size of the response payload. |
| ResponseStart | string | The response start time. |
| ResponseStatus | string | The response status. |
| Result | string | The result. |
| ResultSizeMb | string | The result size in MB. |
| RowCount | string | The row count. |
| Rows | string | The rows. |
| RowsFetched | string | The rows fetched. |
| RowsProcessed | string | The rows processed. |
| RunTime | string | The run time. |
| SalesforceDomain | string | Salesforce host/domain configured for this connection; hard-coded on every record so hosts can be differentiated. |
| SampleFactor | string | The sample factor. |
| SandboxId | string | The sandbox ID. |
| SavedViewId | string | The saved view ID. |
| SdkAppType | string | The SDK app type. |
| SdkAppVersion | string | The SDK app version. |
| SdkVersion | string | The SDK version. |
| Search | string | The search. |
| SearchQuery | string | The search query. |
| SecureConnectionStart | string | The secure connection start time. |
| SecureConnectStart | string | The secure connection start time. |
| Select | string | The select clause. |
| Sequence | string | The sequence. |
| ServerRequestId | string | The server request ID. |
| ServiceName | string | The service name. |
| SessionId | string | The session ID. |
| SessionKey | string | The session key. |
| SessionLevel | string | The session level. |
| SessionType | string | The session type. |
| SharedWithEntityId | string | The shared with entity ID. |
| SharingOperation | string | The sharing operation. |
| SharingPermission | string | The sharing permission. |
| SiteId | string | The site ID. |
| SizeBytes | string | The size in bytes. |
| Sort | string | The sort order. |
| Source | string | The source. |
| SourceFile | string | The source file. |
| SourceHostname | string | The source hostname. |
| SourceIp | string | The source IP address. |
| SqlId | string | The SQL ID. |
| SrcBytes | string | The source bytes. |
| SrcDvcId | string | The source device ID. |
| SrcDvcModelName | string | The source device model name. |
| SrcIpAddr | string | The source IP address. |
| SrcNatIpAddr | string | The source NAT IP address. |
| StackTrace | string | The stack trace. |
| StartTime | string | The start time. |
| Status | string | The status. |
| StatusCode | string | The status code of the response. |
| Subqueries | string | The subqueries. |
| Success | string | Indicates if the request was successful. |
| TabId | string | The tab ID. |
| TableName | string | The table name. |
| TargetHostname | string | The target hostname. |
| TargetOrgId | string | The target org ID. |
| TargetUiElement | string | The target UI element. |
| Throughput | string | The throughput. |
| Time | string | The time of the event. |
| TimeGenerated | datetime |  |
| TimeStamp | string | The timestamp of the event. |
| TimestampDerived | datetime | The derived timestamp. |
| TlsProtocol | string | The TLS protocol. |
| TotalExecutionTime | string | The total execution time. |
| TotalMs | string | The total time in milliseconds. |
| TotalTime | string | The total time. |
| TransactionType | string | The transaction type. |
| TransferSize | string | The transfer size. |
| TriggerId | string | The trigger ID. |
| TriggerName | string | The trigger name. |
| TriggerType | string | The trigger type. |
| UiEventId | string | The UI event ID. |
| UiEventRelativeTimestamp | string | The UI event relative timestamp. |
| UiEventSequenceNum | string | The UI event sequence number. |
| UiEventSource | string | The UI event source. |
| UiEventTimestamp | string | The UI event timestamp. |
| UiEventType | string | The UI event type. |
| UiNumberColumns | string | The UI number of columns. |
| UiRootActivityId | string | The UI root activity ID. |
| UiThreadResponseDelay | string | The UI thread response delay. |
| UniqueId | string | The unique ID. |
| UnloadEventEnd | string | The unload event end time. |
| UnloadEventStart | string | The unload event start time. |
| UpdateType | string | The update type. |
| Uri | string | The URI of the request. |
| UriIdDerived | string | The derived URI ID. |
| Url | string | The URL of the request. |
| UrlOriginal | string | The original URL. |
| UseApiToken | string | Indicates if an API token was used. |
| User | string | The user. |
| UserAgent | string | The user agent. |
| UserEmail | string | The user email. |
| UserId | string | The user ID. |
| UserIdDerived | string | The derived user ID. |
| UserInitiatedLogout | string | Indicates if the logout was user-initiated. |
| UserName | string | The user name. |
| UserType | string | The type of the user. |
| UsingMru | string | Indicates if MRU was used. |
| VersionId | string | The version ID. |
| VersionIdDerived | string | The derived version ID. |
| VfControllerSize | string | The Visualforce controller size. |
| ViewingUserId | string | The viewing user ID. |
| ViewMode | string | The view mode. |
| ViewStateSize | string | The view state size. |
| WaveSessionId | string | The wave session ID. |
| WaveTimeStamp | string | The wave timestamp. |
| WebstoreId | string | The webstore ID. |
| WebstoreType | string | The webstore type. |
| WorkerStart | string | The worker start time. |

## Schema References

Official Microsoft Learn documentation for field/column information:

- [Data Source Schema Reference](https://learn.microsoft.com/en-us/azure/sentinel/data-source-schema-reference)

## Solutions (1)

This table is used by the following solutions:

- [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md)

## Connectors (2)

This table is ingested by the following connectors:

| Connector | Selection Criteria |
|:----------|:-------------------|
| [Salesforce Service Cloud (via Codeless Connector Framework)](../connectors/salesforceeventlogconnector.md) |  |
| [[DEPRECATED] Salesforce Service Cloud](../connectors/salesforceservicecloud.md) |  |

---

## Content Items Using This Table (8)

### Analytic Rules (3)

**In solution [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md):**

| Analytic Rule | Selection Criteria |
|:-------------|:-------------------|
| [Brute force attack against user credentials](../content/salesforce-service-cloud-brute-force-attack-against-user-credentials-5a6ce089-e756-40fb-b022-c8e8864a973a-39827da6.md) |  |
| [Potential Password Spray Attack](../content/salesforce-service-cloud-potential-password-spray-attack-64d16e62-1a17-4a35-9ea7-2b9fe6f07118-5b230e48.md) |  |
| [User Sign in from different countries](../content/salesforce-service-cloud-user-sign-in-from-different-countries-3094e036-e5ae-4d6e-8626-b0f86ebc71f2-a92654f0.md) |  |

### Defender Custom Detections (3)

**In solution [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Brute force attack against user credentials](../content/salesforce-service-cloud-brute-force-attack-against-user-credentials-xdr-5a6ce089-e756-40fb-b022-c8e8864a973a-f4651a7e.md) |  |
| [Salesforce - Potential Password Spray Attack](../content/salesforce-service-cloud-salesforce-potential-password-spray-attack-xdr-64d16e62-1a17-4a35-9ea7-2b9fe6f07118-0c3f3199.md) |  |
| [User Sign in from different countries](../content/salesforce-service-cloud-user-sign-in-from-different-countries-xdr-3094e036-e5ae-4d6e-8626-b0f86ebc71f2-6c5038a9.md) |  |

### Workbooks (1)

**In solution [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md):**

| Workbook | Selection Criteria |
|:-------------|:-------------------|
| [SalesforceServiceCloud](../content/salesforce-service-cloud-salesforceservicecloud-a9451acb.md) |  |

### Defender Workbooks (1)

**In solution [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md):**

| Content Item | Selection Criteria |
|:-------------|:-------------------|
| [Salesforce Service Cloud](../content/salesforce-service-cloud-salesforce-service-cloud-79a1dc73-d60d-52f5-b3b3-13089bdb0b4d-06d47293.md) |  |

## Parsers Using This Table (1)

### Other Parsers (1)

| Parser | Solution | Selection Criteria |
|:-------|:---------|:-------------------|
| [SalesforceServiceCloud](../parsers/salesforceservicecloud.md) | [Salesforce Service Cloud](../solutions/salesforce-service-cloud.md) |  |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Tables Index](../tables-index.md)

