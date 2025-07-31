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
| AirtableApiException(HttpStatusCode errorCode, string errorName, string errorMessage) | initializes the members of the base class when a derived class is instantiated. |

## Properties
| Name | Description |
| --- | --- |
| ErrorCode | gets or sets the error code of the exception |
| ErrorName | gets or sets the name of the error of the exception |
| ErrorMessage | gets or sets the error message of the exception |
--------------------------

# AirtableUnrecognizedException Class

This error has a HTTP status code returned by Airtable when the request was unrecognized.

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

Error returned when the request data is invalid. This includes most of the base-specific validations. The DetailedErrorMessage property contains the detailed error message string.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public AirtableInvalidRequestException: AirtableApiException

The AirtableInvalidRequestException exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableInvalidRequestException() | Initializes an instance of AirtableInvalidRequestException. |


## Properties  
  
  
| Name | Description |
| --- | --- |
| DetailedErrorMessage | gets the detailed error message of the exception. |  

--------------------------

# AirtableTooManyRequestsException Class

This error has a HTTP status code returned by Airtable to indicate that the client has sent too many requests in a given amount of time. This response is commonly used by servers to enforce rate limits, preventing overload and ensuring fair resource allocation.  

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableTooManyRequestsException: AirtableApiException

The AirtableTooManyRequestsException type exposes the following members.

## Constructor

| Name | Description |
| --- | --- |
| AirtableTooManyRequestsException() | Initializes an instance of AirtableTooManyRequestsException. |
