AirtableApiClient.dll Dynamic Link Library is the C# interface of Airtable API client.

It provides the namespace AritableApiClient which make available many classes to the users. The AirtableBase class is by far the most important class of AirtableApiClient.

# AirtableBase Class

Implements all the capabilities of [Airtable] API client.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableBase : IDisposable

The AirtableBase type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| public AirtableBase(string, string) | initializes a new instance of AirtableBase with a specific API key and a specific Base ID |

## Properties
| Name | Description |
| --- | --- |
| ShouldNotRetryIfRateLimited | Gets or sets a value which indicates whether retries should not be allowed if the user has sent too many requests in a given amount of time. This value is set to 'false' by default meaning retries are allowed. |
| RetryDelayMillisecondsIfRateLimited | Gets or sets the initial number of milliseconds to wait before sending the same request again if the previous request resulted in a HttpStatusCode 429 for Too Many Requests. The default value is 2000 milliseconds. The maximum number of retries is 3 and the delay increase exponentially with an exponent of 2 for each subsequent retry.
## Methods
| Name | Description |
| --- | --- |
| [ListRecords(string, string, IEnumerable<string>, string int?, int?, IEnumerable<Sort>, string) ](#listrecords-method) | Get a list of records in a specific table as an asynchronous operation. |
| [RetrieveRecord(string, string)](#retrieverecord-method) | Retrieve a record with a specific id from a specific table as an asynchronous operation. |
| [CreateRecord(string, Fields, bool)](#createrecord-method) | Create a record in a specific table using information provided by caller as an asynchronous operation.|
| [UpdateRecord(string, Fields, string, bool)](#updaterecord-method) | Update a record with a specific ID in a specific table as an asynchronous operation. |
| [ReplaceRecord(string, Fields, string, bool)](#replacerecord-method) | Replace a record with a specific ID in a specific table as an asynchronous operation. |
| [DeleteRecord(string, string)](#deleterecord-method) | Delete a record with a specific ID in a specific table as an asynchronous operation. |
| [Dispose()](#dispose-method) | Releases the unmanaged resources and disposes of the managed resources used by the class|

[Airtable]: http://www.airtable.com

-----------------------------

# ListRecords Method
Airtable.ListRecords(string, string, IEnumerable<string>, string, int?, int?, IEnumerable<[Sort](https://github.com/ngocnicholas/airtable.net/wiki/Sort)>, string)

Get a list of records in a specific table. Start the listing at a specific offset. Specify what fields should be included in the record together with a specific filter formula, the number of records per page. Specify how the record list should be sorted and from which view of the table. This method is an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableListRecordsResponse> ListRecords(
            string tableName,
            string offset = null,
            IEnumerable<string> fields = null,
            string filterByFormula = null,
            int? maxRecords = null,
            int? pageSize = null,
            IEnumerable<Sort> sort = null,
            string view = null)
```

## Parameters
### tableName
    Type: string   
    Name of the table of which the records to be retrieved from

### offset
    Type: string
    offset into the table where the record listing starts

### fields
    Type: Inumerable<string>
    Only data for fields whose names are in this list will be included in the records. If you 
    don't need every field, you can use this parameter to reduce the amount of data transferred.

### filterByFormula
    Type: string
    A formula used to filter records. The formula will be evaluated for each record, and if the
    result is not 0, false, "", NaN, [], or #Error! the record will be included in the response.

### maxRecords
    Type: int
    The maximum total number of records that will be returned.

### pageSize
    Type int
    The number of records returned in each request. Must be less than or equal to 100. 
    Default is 100.

### sort
    Type: Sort
    A list of Sort objects that specifies how the records will be ordered. Each Sort 
    object must have a field key specifying the name of the field to sort on, and an 
    optional direction key that is either Direction.Asc or Direction.Desc. The default
    direction is Direction.Asc.

### view
    Type: string
    The name or ID of a view in the Artists table. If set, only the records in that view 
    will be returned. The records will be sorted according to the order of the view.

##  Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire 
response including content is read.

Returned records do not include any fields with "empty" values, e.g. "", [], or false.

## Pagination
The server returns one page of records at a time. Each page will contain pageSize records, 
which is 100 by default.

If there are more records, the response will contain an offset. To fetch the next page of 
records, include offset in the next request's parameters

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

readonly string baseId = YOUR_BASE_ID;
readonly string appKey = YOUR_APP_KEY;

```
----------------------

```

    string offset = null;
    string errorMessage = null;
    var records = new List<AirtableRecord>();

    using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
    {
        //
        / Use 'offset' and 'pageSize' to specify the records that you want
        // to retrieve.
        // Only use a 'do while' loop if you want to get multiple pages
        // of records.
        //
 
        do
        {
            Task<AirtableListRecordsResponse> task = airtableBase.ListRecords(
                   YOUR_TABLE_NAME, 
                   offset, 
                   fieldsArray, 
                   filterByFormula, 
                   maxRecords, 
                   pageSize, 
                   sort, 
                   view);

            AirtableListRecordsResponse response = await task;

            if (response.Success)
            {
                records.AddRange(response.Records.ToList());
                offset = response.Offset;
            }
            else if (response.AirtableApiError is AirtableApiException)
            {
                errorMessage = response.AirtableApiError.ErrorMessage;
                break;
            }
            else
            {
                errorMessage = "Unknown error";
                break;
            }
        } while (offset != null);
    }

    if (!string.IsNullOrEmpty(errorMessage))
    {
        // Error reporting
    }
    else
    {
        // Do something with the retrieved 'records' and the 'offset'
        // for the next page of the record list.
    } 

```
------------------------------------

# RetrieveRecord Method
Airtable.RetrieveRecord(string, string)

Retrieve a record with a specific ID from a specific table as an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableRetrieveRecordResponse> RetrieveRecord(
            string tableName,
            string id)

```

## Parameters
### tableName
    Type: string   
    Name of the table of which the record to be retrieved from

### id
    Type: string
    ID of the record to be retrieved.

## Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response 
including content is read.
Any "empty" fields (e.g. "", [], or false) in the record will not be returned.
In attachment objects included in the retrieved record (Attachments), only id, url, and filename
are always returned. Other attachment properties may not be included.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

readonly string baseId = YOUR_BASE_ID;
readonly string appKey = YOUR_APP_KEY;

```
---------------------    
```    

    using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
    {
        Task<AirtableRetrieveRecordResponse> task = airtableBase.RetrieveRecord(YOR_TABLE_NAME, ID_OF_RECORD_TO_RETRIEVE);
        var response = await task;
        if (!response.Success)
        {
            string errorMessage = null;
            if (response.AirtableApiError is AirtableApiException)
            {
                errorMessage = response.AirtableApiError.ErrorMessage;
            }
            else
            {
                errorMessage = "Unknown error";
            }
            // Report errorMessage
        }
        else
        {
            var record = response.Record;
            // Do something with your retrieved record.
            // Such as getting the attachmentList of the record if you
            // know the Attachment field name
            var attachmentList = response.Record.GetAttachmentField(YOUR_ATTACHMENT_FIELD_NAME);
        }
    }   

```
---------------------------

# CreateRecord Method
AirtableBase.CreateRecord(string, [Fields](https://github.com/ngocnicholas/airtable.net/wiki/Fields), bool)

Create a record in a specific table using provided information as an asynchronous operation.
To create new attachments in an attachment field, set the field value to an array of attachment objects.
When creating an attachment, url is required, and filename is optional. Airtable will download 
the file at the given url and keep its own copy of it. All other attachment object properties will 
be generated server-side soon afterward.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableCreateUpdateReplaceRecordResponse> CreateRecord(
            string tableName,
            Fields fields,
            bool typecast = false)
```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be created

### fields
    Type: [Fields](https://github.com/ngocnicholas/airtable.net/wiki/Fields)
    parameter representing the fields in the record to be created.
  
### typeCast
    Type: bool
    Enable/Disable automatic data conversion. Automatic conversion is disabled by default to 
    ensure data integrity, but it may be helpful for integrating with 3rd party data sources.

## Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response 
including content is read.
You can include all, some, or none of the field values. Returns the created record object if the call succeeded, 
including a record ID which will uniquely identify the record within the specified table.


## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

readonly string baseId = YOUR_BASE_ID;
readonly string appKey = YOUR_APP_KEY;  
```
-----------------------------------
```

    using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
    {
        // Create Attachments list
        var attachmentList = new List<AirtableAttachment>();
        attachmentList.Add(new AirtableAttachment { Url = "https://upload.wikimedia.org/wikipedia/en/d/d1/Picasso_three_musicians_moma_2006.jpg" });

        var fields = new Fields();
        fields.AddField("Name", "Pablo Picasso");
        fields.AddField("Bio", "Spanish expatriate Pablo Picasso was one of the greatest and most influential artists of the 20th century, as well as the co-creator of Cubism.");

        fields.AddField("Attachments", attachmentList);
        fields.AddField("On Display?", false);

        Task<AirtableCreateUpdateReplaceRecordResponse> task = airtableBase.CreateRecord(tableName, fields, true);
        var response = await task;

        if (!response.Success)
        {
            string errorMessage = null;
            if (response.AirtableApiError is AirtableApiException)
            {
                errorMessage = response.AirtableApiError.ErrorMessage;
            }
            else
            {
                errorMessage = "Unknown error";
            }
            // Report errorMessage
        }
        else
        {
            var record = response.Record;
            // Do something with your created record.
        }
    }

```
---------------------

# UpdateRecord Method
AirtableBase.UpdateRecord(string, [Fields](https://github.com/ngocnicholas/airtable.net/wiki/Fields), string, bool)

Update some (but not all) fields of a record in a specific table using provided information as an 
asynchronous operation.
Any fields that are not included will not be updated.

To add attachments to an attachment field, add new attachment objects to the existing array. Be sure 
to include all existing attachment objects that you wish to retain. For the new attachments being added, 
url is required, and filename is optional. To remove attachments, include the existing array of 
attachment objects, excluding any that you wish to remove.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableCreateUpdateReplaceRecordResponse> UpdateRecord(
            string tableName,
            Fields fields,
            string id,
            bool typeCast = false)

```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be updated

### fields
    Type: [Fields](https://github.com/ngocnicholas/airtable.net/wiki/Fields)
    parameter representing the fields in the record to be updated.

### id
    Type: string
    ID of the record to be updated.
    
### typeCast
    Type: bool
    Enable/Disable automatic data conversion. Automatic conversion is disabled by default to 
    ensure data integrity, but it may be helpful for integrating with 3rd party data sources.

## Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response 
including content is read.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

readonly string baseId = YOUR_BASE_ID;
readonly string appKey = YOUR_APP_KEY;

```
------------------------------
```  

    using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
    {
        var fields = new Fields();
        fields.AddField("Name", "Pablo Picasso Updated");
        fields.AddField("On Display?", true);

        Task<AirtableCreateUpdateReplaceRecordResponse> task = airtableBase.UpdateRecord(tableName, fields, ID_OF_RECORD_TO_UPDATE);
        var response = await task;

        if (!response.Success)
        {
            string errorMessage = null;
            if (response.AirtableApiError is AirtableApiException)
            {
                errorMessage = response.AirtableApiError.ErrorMessage;
            }
            else
            {
                errorMessage = "Unknown error";
            }
            // Report errorMessage
        }
        else
        {
            var record = response.Record;
            // Do something with your updated record.
        }
    }

```
------------------

# ReplaceRecord Method
AirtableBase.ReplaceRecord(string, [Fields](https://github.com/ngocnicholas/airtable.net/wiki/Fields), string, bool)

Replace a record with a specific ID in a specific table using provided information as an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableCreateUpdateReplaceRecordResponse> ReplaceRecord(
            string tableName,
            Fields fields,
            string id,
            bool typeCast = false)

```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be replaced with information provided by caller.

### fields
    Type: [Fields](https://github.com/ngocnicholas/airtable.net/wiki/Fields)
    parameter representing the fields in the record to be replaced. 
    Any fields that are not included will be cleared.

### id
    Type: string
    ID of the record to be replaced.
    
### typeCast
    Type: bool
    Enable/Disable automatic data conversion. Automatic conversion is disabled by default to 
    ensure data integrity, but it may be helpful for integrating with 3rd party data sources.

## Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response 
including content is read.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

readonly string baseId = YOUR_BASE_ID;
readonly string appKey = YOUR_APP_KEY; 

```
-----------------------------
``` 

    using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
    {
        var fields = new Fields();
        fields.AddField("Name", "Pablo Picasso Replaced");
        fields.AddField("On Display?", true);
        var attachment1 = new AirtableAttachment { Url = "https://upload.wikimedia.org/wikipedia/en/d/d1/Picasso_three_musicians_moma_2006.jpg" };
        var attachment2 = new AirtableAttachment { Url = "https://upload.wikimedia.org/wikipedia/en/thumb/6/6a/Pablo_Picasso%2C_1921%2C_Nous_autres_musiciens_%28Three_Musicians%29%2C_oil_on_canvas%2C_204.5_x_188.3_cm%2C_Philadelphia_Museum_of_Art.jpg/800px-Pablo_Picasso%2C_1921%2C_Nous_autres_musiciens_%28Three_Musicians%29%2C_oil_on_canvas%2C_204.5_x_188.3_cm%2C_Philadelphia_Museum_of_Art.jpg" };
        var attachmentList = new List<AirtableAttachment>();
        attachmentList.Add(attachment1);
        attachmentList.Add(attachment1);
        fields.AddField("Attachments", attachmentList);

        Task<AirtableCreateUpdateReplaceRecordResponse> task = airtableBase.ReplaceRecord(tableName, fields, ID_OF_RECORD_TO_BE_REPLACED);
        var response = await task;

        if (!response.Success)
        {
            string errorMessage = null;
            if (response.AirtableApiError is AirtableApiException)
            {
                errorMessage = response.AirtableApiError.ErrorMessage;
            }
            else
            {
                errorMessage = "Unknown error";
            }
            // Report errorMessage
        }
        else
        {
            var record = response.Record;
            // Do something with your replaced record.
        }
    }

```
--------------

# DeleteRecord Method
AirtableBase.DeleteRecord(string, string)

Delete a record with a specific ID in a specific table as an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableDeleteRecordResponse> DeleteRecord(
            string tableName,
            string id)

```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be deleted

### id
    Type: string
    ID of the record to be deleted.

## Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response 
including content is read.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

readonly string baseId = YOUR_BASE_ID;
readonly string appKey = YOUR_APP_KEY;  

```

-------------------------------

```

    using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
    {
        Task<AirtableDeleteRecordResponse> task = airtableBase.DeleteRecord(YOUR_TABLE_NAME, ID_OF_RECORD_TO_DELETE);
        var response = await task;
        if (!response.Success)
        {
            string errorMessage = null;
            if (response.AirtableApiError is AirtableApiException)
            {
                errorMessage = response.AirtableApiError.ErrorMessage;
            }
            else
            {
                errorMessage = "Unknown error";
            }
            // Report errorMessage
        }
    }

```

------------------

# Dispose Method
AirtableBase.Dispose()

Releases the unmanaged resources and disposes of the managed resources used by the class.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public void Dispose()

```
### Implements
IDisposable.Dispose()
