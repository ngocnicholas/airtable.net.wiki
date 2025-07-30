```
------------------------------

# ReplaceMultipleRecordsGeneric Method
AirtableBase.ReplaceMultipleRecordsGeneric`<T>`(string,
[AirtableRecord](https://github.com/ngocnicholas/airtable.net/wiki/AirtableRecord), bool, CancellationToken))

Replace one or more records in a specific table using provided information in a single asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```cs
        public async Task<AirtableCreateUpdateReplaceMultipleRecordsResponse> ReplaceMultipleRecordsGeneric(
            string tableIdOrName,
            T[] records,
            bool typeCast = false,
            returnFieldsByFieldId = false,
            performUpsert = null,
            Cancellation token = default(CancellationToken))
```

## Parameters
### tableIdOrName
    Type: string
    Name of the table where the record(s) will be replaced

### records
    Type: `<T>`
    parameter representing the fields in the record to be created.  

### typeCast
    Type: bool
    Enable/Disable automatic data conversion. Automatic conversion is disabled by default to
    ensure data integrity, but it may be helpful for integrating with 3rd party data sources.

### returnFieldsByFieldId
    Type: boolean
    An optional boolean value that lets you return field objects where the key is the field id.
    This defaults to false, which returns field objects where the key is the field name.

### performUpsert
    Type: PerformUpsert 
    Optional. Enable/Disable upsert behavior.
    When performUpsert is not null, the id property of records becomes optional.  
    Records that do not include id will use the fields chosen by fieldsToMergeOn as an external ID  
    to match with existing records.

### token
    Type: CancellationToken
    An optional field for providing a means to cancel the operation.

## Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response
including content is read.

## Example
```cs
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Linq;
using System.Threading.Tasks;
using System.Collections.Generic;
using System.Text.Json;
using System.Text.Json.Serialization;
using AirtableApiClient;

readonly string baseId = YOUR_BASE_ID;
readonly string appKey = YOUR_APP_KEY_OR_ACCESS_TOKEN;

```
------------------------------
```cs
            using (AirtableBase airtableBase = new AirtableBase(appKeyOrAccessToken, baseId))
            {
                // Do something to obtain a AirtableRecord[] records containing records to replace the ones currently in the table.
                // This AirtableRecord[] records has the same syntax as AirtableListRecordsResponse.Records returned by ListRecords().

                Task<AirtableCreateUpdateReplaceMultipleRecordsResponse> task = airtableBase.ReplaceMultipleRecordsGeneric(TABLE_NAME, records);
                var response = await task;

                if (!response.Success)
                {
                    string errorMessage = null;
                    if (response.AirtableApiError is AirtableApiException)
                    {
                        errorMessage = response.AirtableApiError.ErrorMessage;
                        if (response.AirtableApiError is AirtableInvalidRequestException)
                        {
                            errorMessage += "\nDetailed error message: ";
                            errorMessage += response.AirtableApiError.DetailedErrorMessage;
                        }
                    }
                    else
                    {
                        errorMessage = "Unknown error";
                    }

                    // Report errorMessage
                }
                else
                {
                    AirtableRecord[] records = response.Records;

                    // Do something with the replaced records
                }
            }

```
---------------