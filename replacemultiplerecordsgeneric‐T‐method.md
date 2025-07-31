```
------------------------------

# ReplaceMultipleRecordsGeneric&lt;T&gt; Method
AirtableBase.ReplaceMultipleRecordsGeneric&lt;T&gt;(string,
[AirtableRecord](https://github.com/ngocnicholas/airtable.net/wiki/AirtableRecord), bool, CancellationToken))

Replace one or more records in a specific table using provided information in a single asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```cs
        public async Task<AirtableCreateUpdateReplaceMultipleRecordsResponse> ReplaceMultipleRecordsGeneric(
            string tableIdOrName,
            T[] records,
            string[] ids,
            bool typeCast = false,
            returnFieldsByFieldId = false,
            Cancellation token = default(CancellationToken))
```

## Parameters
### tableIdOrName
    Type: string
    Name of the table where the record(s) will be replaced

### records
    Type: `<T>`
    parameter representing the fields information of the records to be created.  

### ids
    Type: string
    IDs of the records to be replaced.  

### typeCast
    Type: bool
    Enable/Disable automatic data conversion. Automatic conversion is disabled by default to
    ensure data integrity, but it may be helpful for integrating with 3rd party data sources.

### returnFieldsByFieldId
    Type: boolean
    An optional boolean value that lets you return field objects where the key is the field id.
    This defaults to false, which returns field objects where the key is the field name.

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
using System.Collections.Generic;
using System.Linq;
using System.Net.Http;
using System.Text;
using System.Text.Json;
using System.Text.Json.Serialization;
using System.Threading;
using System.Threading.Tasks;
using System.Web;

readonly string baseId = YOUR_BASE_ID;
readonly string appKey = YOUR_APP_KEY_OR_ACCESS_TOKEN;

```
------------------------------
```cs
            using (AirtableBase airtableBase = new AirtableBase(appKeyOrAccessToken, baseId))
            {
                // Do something to obtain a AirtableRecord[] records containing records to replace the ones currently in the table.
                // This AirtableRecord[] records has the same syntax as AirtableListRecordsResponse.Records returned by ListRecords().

                Task<AirtableCreateUpdateReplaceMultipleRecordsResponse<YOUR_TYPE_T> task = airtableBase.ReplaceMultipleRecordsGeneric<YOUR_TYPE_T>(TABLE_NAME, records, ids);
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
                    AirtableRecord<YOUR_TYPE_T>[] records = response.Records;

                    // Do something with the replaced records
                }
            }

```
---------------