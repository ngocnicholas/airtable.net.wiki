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
| Id | table ID |
| PrimaryFieldId | The first column in the table and every view |
| DateDependencySettings | The date dependency settings for the table, if they exist. |
| Name | The number of times the notification was retried. (0 = first try). |
| Description | Object containing the error message - only exists in case of error. |
| Fields | array of FieldModel objects |
| Views | array of ViewModel objects |
