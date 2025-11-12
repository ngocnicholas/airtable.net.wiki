# LookupFieldModel Class and LookupModelOptions Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class LookupFieldModel : FieldModel\<LookupModelOptions\>

The LookupFieldModel type exposes the following members:

## Constructors
Default constructor

## Syntax
public class LookupModelOptions

The LookupModelOptions exposes the following members:

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| FieldIdInLinkedTable | null \| The field in the linked table that this field is looking up. |
| IsValid | Is the field currently valid (e.g. false if the linked record field has been deleted) |
| RecordLinkFieldId | The linked record field in the current table. |
| Result | null \| The field type and options inside of the linked table. See other field type configs on this page for the possible values. Can be null if invalid. |