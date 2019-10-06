# AirtableRecord`<T>` Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class AirtableRecord`<T>` 

The AirtableRecord`<T>` type exposes the following members.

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
| GetField(string) | Gets a dictionary of <name, value> pairs representing the fields of the record. |
| GetAttachmentField(string) | Gets a list of AirtableAttachment(s) of the field with a specific field name. |