# AirtableListPayloadsResponse Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableListPayloadsResponse: AirtableApiResponse

The AirtableListRecordsResponse type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableListPayloadsResponse(AirtableApiException) | Initializes an instance of AirtableListPayloadsResponse|
| AirtableListPayloadsResponse(PayloadList) | Initializes an instance of AirtableListPayloadsResponse|

## Properties
| Name | Description |
| --- | --- |
| Payloads| gets the payload list. |
| Cursor | Transaction number of the payload to start listing from for the next ListPayloads() call. |
| MighHaveMore | if true, there are more payloads to be fetched. |
