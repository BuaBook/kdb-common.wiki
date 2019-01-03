# Slack Notification Integration

This library allows you to send messages to Slack directly from a kdb process via the Slack WebHook integration.

## `.slack.notify`

Sends a message to Slack as the specified user via the specified WebHook URL. The function expects a user name that the message will appear from. The user does not have to be a real Slack user, and if you don't specify it, it will default to `user@host`.

### Example

```
.slack.notify[`$"slack-test-user"; "https://hooks.slack.com/services/..."; "This is a test"]
```
