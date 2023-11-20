# WebhooksPayload Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class WebhooksPayload

The Includes type exposes the following members.

## Constructors
Default Constructor

## Properties

| Name | Description |
| --- | --- |
| Timestamp | A list of fields to include in the payload regardless of whether or not they changed. | 
| BaseTransactionNumber | If true, include the previous cell value in the payload. | 
| PayloadFormat | The payload format's version number. This is currently just v0, but it may be increased in the future for breaking payload changes. | 
| ActionMetadata | The time the action occurred. |
| ChangedTablesById | optional<object> key: string |
| CreatedTablesById | optional<object>key: string |
| DestroyedTableIds | optional<array of strings> |
| Error | true - only exists in an error response | 
| Code | "INVALID_FILTERS" | "INVALID_HOOK" - only exists in an error response. Additional error codes may be introduced, and will not be considered a breaking change. In addition INTERNAL_ERROR can be returned if an internal error is encountered |


