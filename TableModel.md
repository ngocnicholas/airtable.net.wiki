# TableModel Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class TableModel

The TableModel type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Id | string |
| PrimaryFieldId | string - The first column in the table and every view |
| [DateDependencySettings](https://github.com/ngocnicholas/airtable.net/wiki/DateDependencySettings) | The date dependency settings for the table, if they exist. |
| Name | string |
| Description | optional\<string\> |
| Fields | array of [FieldModel](https://github.com/ngocnicholas/airtable.net/wiki/FieldModel) objects |
| Views | array of [ViewModel](https://github.com/ngocnicholas/airtable.net/wiki/ViewModel) objects |
