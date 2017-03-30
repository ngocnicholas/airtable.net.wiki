Welcome to the AirtableApiClient wiki!

AirtableApiClient.dll Dynamic Link Library if the C# interface of [Airtable] API client.

It provides the namespace AritableApiClient which make available many classes to the users.

The most important class is the AirtableBase class. It has the following methods:
ListRecords, RetrieveRecord, CreateRecord, UpdateRecord, ReplaceRecord, DeleteRecord, and Dispose.

1. [AirtableBase](#airtablebase-class)
2. [AirtableRecordList](#airtablerecordlist-class)
    1. [AirtableRecord](#airtablerecord-class)
        1. [AirtableAttachment](#airtableattachment-class)
            1. [Thumbnails](#thumbnails-class)
               1. [Thumbnail](#thumbnail-class)
        2. [Field](#field-class)
            1. [Sort](#sort-class)
                1. [SortDirection](#sortdirection-enum)
3. [AirtableApiException](#airtableapiexception-class)
    1. [AirtableUnrecognizedException](#airtableunrecognizedexception-class)
    2. [AirtableBadRequestException](#airtablebadrequestexception-class)
    3. [AirtableUnauthorizedException](#airtableunauthorizedexception-class)
    4. [AirtablePaymentRequiredException](#airtablepaymentrequiredexception-class)
    5. [AirtableForbiddenException](#airtableforbiddenexception-class)
    6. [AirtableNotFoundException](#airtablenotfoundexception-class)
    7. [AirtableRequestEntityTooLargeException](#airtablerequestentitytoolargeexception-class)
    8. [AirtableInvalidRequestException](#airtableinvalidrequestexception-class)
4. [AirtableApiResponse](#airtableapiresponse-class)
    1. [AirtableListRecordsResponse](#airtablelistrecordsresponse-class)
    2. [AirtableRetrieveRecordResponse](#airtableretrieverecordresponse-class)
    3. [AirtableCreateUpdateReplaceRecordResponse](#airtablecreateupdatereplacerecordresponse-class)
    4. [AirtableDeleteRecordResponse](#airtabledeleterecordresponse-class)

[Airtable]: http://www.airtable.com

-----------------------------------------------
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
| public AirtableBase(string, baseId) | initializes a new instance of AirtableBase with a specific API key and a specific Base ID |

## Methods
| Name | Description |
| --- | --- |
| [ListRecords(string, string, IEnumerable<string>, string int?, int?, IEnumerable<Sort>, string) ](#listrecords-method) | Get a list pf records in a specific table as an asynchronous operation. |
| [RetrieveRecord(string, string)](#retrieverecord-method) | Retrieve a record with a specific id from a specific table as an asynchronous operation. |
| [CreateRecord(string, Fields, bool)](#createrecord-method) | Create a record in a specific table using information provided by caller as an asynchronous operation.|
| [UpdateRecord(string, Fields, string, bool)](#updaterecord-method) | Update a record with a specific ID in a specific table as an asynchronous operation. |
| [ReplaceRecord(string, Fields, string, bool)](#replacerecord-method) | Replace a record with a specific ID in a specific table as an asynchronous operation. |
| [DeleteRecord(string, string)](#deleterecord-method) | Delete a record with a specific ID in a specific table as an asynchronous operation. |
| [Dispose()](#dispose-method) | Releases the unmanaged resources and disposes of the managed resources used by the class|

------------------
# ListRecords Method
Airtable.ListRecords(string, string, IEnumerable<string>, string, int?, int?, IEnumerable<Sort>, string)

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
    Type: Fields

### filterByFormula
    Type: string

### maxRecords
    Type: int

### pageSize
    Type int

### sort
    Type: Sort

### view
    Type: string

### Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response including content is read.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;
```

```
        readonly string baseId = YOUR_BASE_ID;
        readonly string appKey = YOUR_APP_KEY;  

        string offset = null;
        string errorMessage = null;
        var records = new List<AirtableRecord>();

        try
        {
           using (AirtableBase airtableBase = new AirtableBase(appKey, baseId))
           {
               //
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
        }

        catch (Exception e)
        {
            errorMessage = e.Message;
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

### Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response including content is read.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

        readonly string baseId = YOUR_BASE_ID;
        readonly string appKey = YOUR_APP_KEY;  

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
AirtableBase.CreateRecord(string, Fields, bool)

Create a record in a specific table using provided information  as an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableCreateUpdateReplaceRecordResponse> CreateRecord(
            string tableName,
            Fields fields,
            bool typecast = true)
```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be created

### fields
    Type: Fields
    
### typeCast
    Type: bool
    Enable/Disable automatic data conversion. Default to 'true'.

### Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response including content is read.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

        readonly string baseId = YOUR_BASE_ID;
        readonly string appKey = YOUR_APP_KEY;  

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
AirtableBase.UpdateRecord(string, Fields, string, bool)

Update a record in a specific table using provided information as an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableCreateUpdateReplaceRecordResponse> UpdateRecord(
            string tableName,
            Fields fields,
            string id,
            bool typeCast = true)

```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be updated

### fields
    Type: Fields

### id
    ID of the record to be updated.
    
### typeCast
    Type: bool
    Enable/Disable automatic data conversion. Default to 'true'.

### Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response including content is read.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

        readonly string baseId = YOUR_BASE_ID;
        readonly string appKey = YOUR_APP_KEY;  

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
AirtableBase.ReplaceRecord(string, Fields, string, bool)

Replace a record with a specific ID in a specific table using provided information as an asynchronous operation.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```
        public async Task<AirtableCreateUpdateReplaceRecordResponse> ReplaceRecord(
            string tableName,
            Fields fields,
            string id,
            bool typeCast = true)

```

## Parameters
### tableName
    Type: string   
    Name of the table where the record will be replaced with information provided by caller.

### fields
    Type: Fields

### id
    ID of the record to be replaced.
    
### typeCast
    Type: bool
    Enable/Disable automatic data conversion. Default to 'true'.

### Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response including content is read.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

        readonly string baseId = YOUR_BASE_ID;
        readonly string appKey = YOUR_APP_KEY;  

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
    ID of the record to be deleted.

### Return Value
The task object representing the asynchronous operation.

## Remarks
This operation will not block. The returned task object will complete once the entire response including content is read.

## Example
```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using AirtableApiClient;

        readonly string baseId = YOUR_BASE_ID;
        readonly string appKey = YOUR_APP_KEY;  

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

------------------

# AirtableRecordList Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableRecordList

The AirtableRecordList type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Offset | Gets the offset of record, if non-null, for the next page of the record lists. |
| Records | Gets the an array of Airtable records. |
| GetAttachmentField(string) | Gets a list of AirtableAttachment(s) of the field with a specific field name. |

---------------------------
# AirtableRecord Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableRecord 

The AirtableRecord type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Id| Gets the unique ID of the record.
| CreatedTime| Gets the created time of the record. |
| Fields | Gets a dictionary of <name, value> pairs representing all fields of this record. |

## Methods

| Name | Description |
| ---- | --- |
| GetField(string) | Gets a dictionary of <name, value> pair representing the fields of the record. |
| GetAttachmentField(string) | Gets a list of AirtableAttachment(s) of the field with a specific field name. |

------------------------------
# AirtableAttachment Class

## Syntax
public class AirtableAttachment

The AirtableAttachment type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Id | Gets and Sets the unique ID of the attachment field |
| Url | Gets and sets the URL string of the attachment, e.g. "https://dl.airtable.com/foo.jpg" | 
| Filename | Gets and sets filename, e.g. "foo.jpg" |
| Size | Gets and sets the file size in bytes |
| Type | Gets and sets the file type, e.g. "image/jpeg" |
| Thumbnails | Gets and sets the large and small thumbnails of the attachment |

-----------------------------
# Thumbnails Class

## Syntax
public class Thumbnails

The Thumbnails type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Small | Gets the small thumbnail of the attachment. |
| Large | Gets the large thumbnail of the attachment. | 

--------------
# Thumbnail Class

## Syntax
public class Thumbnail

The Thumbnail type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Url | Gets the URL string of the thumbnail. |
| Width | Gets the width of the thumbnail. |
| Height | Gets the height of the thumbnail. |

---------------
# Field Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class Field

The Field type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| FieldsCollection | Gets and sets a collection of <field-name, field-value> pairs | 

## Methods

| Name | Description |
| --- | --- |
| AddField | Add a <name, value> pair represent a field name and its value to the collection of fields. |

-------------------------------------
# Sort Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

The Sort type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Field | Gets and sets the name of the field of which its values are to be sorted. |
| Direction | Gets and Sets the sorting direction. |

-------------------------------------
# SortDirection Enum

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public enum SortDirection

The SortDirection type exposes 2 members.

| Name | Description |
| --- | --- |
| Asc | Represents a sorting in ascending alphabet order of field values. | 
| Desc| Represents a sorting in Descending alphabet order of field values. |

------------------------------

# AirtableApiException Class

Provides a abstract base class for errors returned by the Airtable API client.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public abstract class AirtableApiException : Exception

The AirtableApiException exposes the following members.

## Constructor
'protected' because AirtableApiException is an abstract class

| Name | Description |
| --- | --- |
| protected AirtableApiException(HttpStatusCode errorCode, string errorName, string errorMessage) | initializes the members of the base class when a derived class is instantiated. |

## Properties
| Name | Description |
| --- | --- |
| ErrorCode | gets or sets the error code of the exception |
| ErrorName | gets or sets the name of the error of the exception |
| ErrorMessage | gets or sets the error message of the exception |

--------------------------

# AirtableUnrecognizedException Class

This error has a HTTP status code returned by Airtable then the request was unrecognized.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableUnrecognizedException : AirtableApiException

The AirtableUnrecognizedException type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableUnrecognizedException(HttpStatusCode statusCode) | Initializes an instance of AirtableUnrecognizedException. |

-------------------

# AirtableBadRequestException Class

Error returned when the request encoding was invalid thus can't be parsed as a valid JSON.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApi.dll

## Syntax
public AirtableBadRequestException : AirtableApiException

The AirtableBadRequestException type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableBadRequestException() | initializes a new instance of AirtableBadRequestException. |

-------------------
# AirtableUnauthorizedException Class

Error returned when the request was accessing a protected resource.
 
**Namespace:** AirtableApiClient

**Assembly:** AirtableApi.dll

## Syntax
public AirtableUnauthorizedException: AirtableApiException

The AirtableUnauthorizedExceptiontype exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableUnauthorizedException() | initializes a new instance of AirtableUnauthorizedException. |

---------------

# AirtablePaymentRequiredException Class

Error returned when the account associated with the API key making requests hits a quota that can be increased by upgrading the [Airtable] account plan.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApi.dll

## Syntax
public AirtablePaymentRequiredException: AirtableApiException

The AirtablePaymentRequiredException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtablePaymentRequiredException() | Initializes an instance of AirtablePaymentRequiredException. |

------------------------------------

# AirtableForbiddenException Class

Error returned when the request was accessing a protected resource with API credentials that don't have access to that resource.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableForbiddenException: AirtableApiException

The AirtableForbiddenException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableForbiddenException() | Initialized an instance of AirtableForbiddenException. |

-------------------

# AirtableNotFoundException Class

Error returned when when the request hits an undefined route, or if the resource doesn't exist (e.g. has been deleted).

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableNotFoundException: AirtableApiException

The AirtableNotFoundException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableNotFoundException() | Initializes an instance of AirtableNotFoundException. |

--------------------

# AirtableRequestEntityTooLargeException Class

Error returned when the request exceeded the maximum allowed payload size. You shouldn't encounter this under normal use.
 
**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableRequestEntityTooLargeException: AirtableApiException

The AirtableRequestEntityTooLargeException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableRequestEntityTooLargeException() | Initializes an instance of AirtableRequestEntityTooLargeException. |

------------------

# AirtableInvalidRequestException Class

Error returned when the request data is invalid. This includes most of the base-specific validations. You will receive a detailed error message and code pointing to the exact issue.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableInvalidRequestException: AirtableApiException

The AirtableInvalidRequestException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableInvalidRequestException() | Initializes an instance of AirtableInvalidRequestException. |

-----------------------------------
# AirtableApiResponse Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public abstract class AirtableApiResponse

The AirtableApiResponseexposes the following members.

## Constructors
'protected' because AirtableApiResponse is an abstract class

| Name | Description |
| --- | --- |
| AirtableApiResponse() | initializes the members of the base class when a derived class is instantiated. |
| AirtableApiResponse(AirtableApiException) | initializes the members of the base class when a derived class is instantiated. |

## Properties
| Name | Description |
| --- | --- |
| Success| gets the result of the operation |
| AirtableApiError| gets the exception caught, if any, in the operation |

--------------------------

# AirtableListRecordsResponse Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableListRecordsResponse: AirtableApiResponse

The AirtableListRecordsResponse type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableListRecordsResponse (AirtableApiException) | Initializes an instance of AirtableListRecordsResponse |
| AirtableListRecordsResponse (AirtableRecordList) | Initializes an instance of AirtableListRecordsResponse |

## Properties
| Name | Description |
| --- | --- |
| Records | gets the record list |
| Offset| gets the offset for the next page of the record list |

----------------------

# AirtableRetrieveRecordResponse Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableRetrieveRecordResponse : AirtableApiResponse

The AirtableRetrieveRecordResponse type exposes the following members.

## Constructors

| Name | Description |
| --- | --- |
| AirtableRetrieveRecordResponse (AirtableApiException) | Initializes an instance of AirtableRetrieveRecordResponse |
| AirtableRetrieveRecordResponse (AirtableRecord) | Initializes an instance of AirtableRetrieveRecordResponse |

## Properties
| Name | Description |
| --- | --- |
| Record | gets the record retrieved |

----------------------

# AirtableCreateUpdateReplaceRecordResponse Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableCreateUpdateReplaceRecordResponse : AirtableApiResponse

The AirtableCreateUpdateReplaceRecordResponse type exposes the following members.

## Constructors

| Name | Description |
| --- | --- |
| AirtableCreateUpdateReplaceRecordResponse (AirtableApiException) | Initializes an instance of AirtableCreateUpdateReplaceRecordResponse |
| AirtableCreateUpdateReplaceRecordResponse (AirtableRecord) | Initializes an instance of AirtableCreateUpdateReplaceRecordResponse |

## Properties
| Name | Description |
| --- | --- |
| Record | gets the record created, updated, or replaced in the operation |

---------------
# AirtableDeleteRecordResponse Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableDeleteRecordResponse : AirtableApiResponse

The AirtableDeleteRecordResponse type exposes the following members.

## Constructors

| Name | Description |
| --- | --- |
| AirtableDeleteRecordResponse (AirtableApiException) | Initializes an instance of AirtableDeleteRecordResponse |
| AirtableCreateUpdateReplaceRecordResponse (bool, string) | Initializes an instance of AirtableDeleteRecordResponse  |

## Properties
| Name | Description |
| --- | --- |
| Deleted | gets the status of the record |
| Id | ID of the supposed deleted record |






