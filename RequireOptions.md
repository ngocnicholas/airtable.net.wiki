# RequireOptions Method
AirtableBase.RequireOptions

Get the FieldModel options. It will throw if there is a type mismatch or if it's null.

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
```cs
        public static bool RequireOptions<TOpts>(this FieldModel f) where TOpts : class

```

## Parameters
### f
    Type: FieldModel<TOpts>
    
## Return Value
true for success, false otherwise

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

readonly string appKeyOrAccessToken= YOUR_APP_KEY_OR_ACCESS_TOKEN;
readonly string baseId = YOUR_BASE_ID;

```
----------------------

```cs
    using (AirtableBase airtableBase = new AirtableBase(appKeyOrAccessToken, baseId))
    {
        BaseSchemaInclude[] scInclude = new BaseSchemaInclude[1];
        scInclude[0] = BaseSchemaInclude.visibleFieldIds;

        // Base ID passed in AirtableBase ctor earlier will be used so no need to pass in baseId here.
        Task<AirtableGetBaseSchemaResponse> task = airtableBase.GetBaseSchema(baseId: null, scInclude);

        var response = await task;
        if (!response.Success)
        {
           // report error
        }
        else
        {
            IEnumerable<TableModel>? tables = response!.Tables;
            Assert.IsNotNull(tables);
            Assert.IsTrue(tables.Count() > 0);

            // Assume that we knew the field below is a LookupModelOptions, let's get its value:
            LookupModelOptions lookup_opts = (tables[0].Fields[18].RequireOptions<LookupModelOptions>())
            Console.WriteLine("Type of Result is:{0}", lookup_opts.Result!.GetType().Name);
        }
    }

```
----------------------