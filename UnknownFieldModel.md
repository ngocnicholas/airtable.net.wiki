# UnknownFieldModel Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class UnknownFieldModel : [FieldModel](https://github.com/ngocnicholas/airtable.net/wiki/FieldModel)

The UnknownFieldModel type exposes the following members:

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| UnknownType | The discriminator we saw (could be null/missing) |
| FieldModelRawJson | Raw JSON of the entire field object so we can re-emit it exactly |
| OptionsRawJson | Optional convenience: parsed "options" if present |
