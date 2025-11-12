# FormulaFieldModel Class and FormulaModelOptions Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class FormulaFieldModel : FieldModel\<FormulaModelOptions\>

The FormulaFieldModel type exposes the following members:

## Constructors
Default constructor

## Syntax
public class FormulaModelOptions

The FormulaModelOptions type exposes the following members:

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Formula | The formula including fields referenced by their IDs. For example, LEFT(4, {Birthday}) in the Airtable.com formula editor will be returned as LEFT(4, {fldXXX}) via API. |
| IsValid | false if the formula contains an error. |
| ReferencedFieldIds | array of strings \| null. All fields in the record that are used in the formula. |
| Result | The resulting field type and options returned by the formula. |