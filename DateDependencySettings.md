# DateDependencySettings Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class DateDependencySettings

The DateDependencySettings type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| DurationFieldId | string - Must be an editable number field with unit in days. |
| EndDateFieldId | string - Must be an editable Date field. |
| IsEnabled | boolean - Whether the date dependency settings are enabled. |
| PredecessorFieldId | string \| null - If present, must be an editable linked record field pointing to the same table. |
| ReschedulingMode | "flexible" \| "fixed" \| "none" |
| ShouldSkipWeekendsAndHolidays | boolean - Whether to skip weekends and holidays when recalculating.|
| StartDateFieldId | string - Must be an editable Date field. |
| Holidays | array of strings - Set of holidays dates to skip when recalculating. Each date should be ISO-formatted. Has no effect if shouldSkipWeekendsAndHolidays is false. |
