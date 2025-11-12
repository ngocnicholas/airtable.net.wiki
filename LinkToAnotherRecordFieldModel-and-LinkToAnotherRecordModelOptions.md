# LinkToAnotherRecordFieldModel Class and LinkToAnotherRecordModelOptions Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class LinkToAnotherRecordFieldModel : FieldModel\<LinkToAnotherRecordModelOptions\>

The LinkToAnotherRecordFieldModel type exposes the following members:

## Constructors
Default constructor

## Syntax
public class LinkToAnotherRecordModelOptions

The LinkToAnotherRecordModelOptions type exposes the following members:

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| IsReversed | Whether linked records are rendered in the reverse order from the cell value in the Airtable UI (i.e. most recent first). You generally do not need to rely on this option. |
| PrefersSingleRecordLink | Whether this field prefers to only have a single linked record. While this preference is enforced in the Airtable UI, it is possible for a field that prefers single linked records to have multiple record links (for example, via copy-and-paste or programmatic updates). |
| InverseLinkFieldId | Optional. The ID of the field in the linked table that links back to this one. |
| LinkedTableId | The ID of the table this field links to |
| ViewIdForRecordSelection | Optional. The ID of the view in the linked table to use when showing a list of records to select from. |


