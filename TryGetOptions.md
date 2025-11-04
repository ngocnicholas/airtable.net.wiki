# TryGetOptions Method
AirtableBase.TryGetOptions (CancellationToken)

Get the FieldModel options without throwing.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```cs
        public static bool TryGetOptions<TOpts>(this FieldModel f, out TOpts? options) where TOpts : class

```

## Parameters
### f
    Type: FieldModel<TOpts>
    
## Return Value
f.ModelOptions if it's not null.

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
readonly string appKeyOrAccessToken = YOUR_APP_KEY_OR_ACCESS_TOKEN;

```
-------------------------------

```cs

    using (AirtableBase airtableBase = new AirtableBase(appKeyOrAccessToken, baseId))
    {
        Task<AirtableGetUserIdAndScopesResponse> task = airtableBase.GetUserIdAndScopes();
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
                else
                {
                    errorMessage = "Unknown error";
                }
            }

            // Report errorMessage
        }
        else
        {
            Assert.IsFalse(string.IsNullOrEmpty(response.UserId));
            Console.WriteLine($"UserId is {response.UserId}");
            if ((response.Scopes != null) && (response.Scopes.ToList<string>()).Count > 0)
            {
                foreach (var scope in response.Scopes)
                {
                    Console.WriteLine("Scope is {0}", scope);
                }
            }
            else
            {
                Console.WriteLine("Scopes are empty");
            }
        }
    }

```
------------------