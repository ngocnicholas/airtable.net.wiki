# AiTextFieldModel Class, AiTextModelOptions Class, FieldReference Class, PromtItem Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public sealed class AiTextFieldModel : FieldModel\<AiTextModelOptions\> 

The AiTextFieldModel type exposes the following members.

## Constructors
Default constructor

## Syntax
public class AiTextModelOptions 

The AiTextModelOptions type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Prompt | heterogeneous types: optional\<array of (strings \| objects of the class PromptItem)\> |
| ReferencedFieldIds | A list of Field IDs referred to in all the PromptItems of Prompt |

## Syntax
public class FieldReference

The FieldReference type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| FieldId | 

## Syntax
public class PromptItem

The PromptItem type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| TextContent | 
| Field |

## Methods

| Name | Description |
| --- | --- |
| FromText | Create a PromptItem and sets its TextContent. |
| FromField | Create a PromptItem and sets its Field. |

