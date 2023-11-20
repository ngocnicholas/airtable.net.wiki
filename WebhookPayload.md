# WebhookPayload Class

**Namespace:** AirtableApiClient

**Assembly:** AirtableApiClient.dll

## Syntax
public class WebhookPayload 

The Webhook type exposes the following members.

## Constructors
Default constructor

## Properties

| Name | Description |
| --- | --- |
| Id | Gets the unique ID of the Webhook.
| AreNotificationsEnabled | Whether or not notifications are enabled for the webhook. |
| CursorForNextPayload | The cursor associated with the next payload that will be generated. This cursor will increase every time a new payload is generated for this webhook. |
| IsHookEnabled | Whether or not the webhook is enabled. Webhooks may be turned off automatically such as when the specification becomes invalid. |
| AreNotificationsEnabled | Whether or not notifications are enabled for the webhook. |
| AreNotificationsEnabled | Whether or not notifications are enabled for the webhook. |
| CursorForNextPayload | Whether or not notifications are enabled for the webhook. |
| IsHookEnabled | Whether or not notifications are enabled for the webhook. |
| LastSuccessfulNotificationTime | An identifier for the created webhook. |
| NotificationUrl | The url registered with the webhook. May be null if none was given. |
| ExpirationTime | The time when the webhook expires and is disabled in the ISO format. The webhook will not expire if this is null (in the case User API keys are used) |
| LastNotificationResult | Last WebhookNotification or null. |
| Specification | The specification registered with the webhook. |