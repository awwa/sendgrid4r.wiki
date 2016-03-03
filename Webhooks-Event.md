# [Event Webhook](https://sendgrid.com/docs/API_Reference/Web_API_v3/Webhooks/event.html)
## #get_settings_event_notification
Get Event Notification Settings
```Ruby
event_notification = client.get_settings_event_notification
event_notification.enabled            # => true/false
event_notification.url                # => 'http://uid:pass@event.webhook.url'
event_notification.group_resubscribe  # => true/false
event_notification.delivered          # => true/false
event_notification.group_unsubscribe  # => true/false
event_notification.spam_report        # => true/false
event_notification.bounce             # => true/false
event_notification.deferred           # => true/false
event_notification.unsubscribe        # => true/false
event_notification.processed          # => true/false
event_notification.open               # => true/false
event_notification.click              # => true/false
event_notification.dropped            # => true/false
```

## #patch_settings_event_notification
Update Event Notification Settings
```Ruby
params = client.get_settings_event_notification
params.enabled            = false
params.url                = 'http://uid:pass@event.webhook.url'
params.group_resubscribe  = true
params.delivered          = true
params.group_unsubscribe  = true
params.spam_report        = true
params.bounce             = true
params.deferred           = true
params.unsubscribe        = true
params.processed          = true
params.open               = true
params.click              = true
params.dropped            = true
edit = client.patch_settings_event_notification(params: params)
edit.enabled            # => true/false
edit.url                # => 'http://uid:pass@event.webhook.url'
edit.group_resubscribe  # => true/false
edit.delivered          # => true/false
edit.group_unsubscribe  # => true/false
edit.spam_report        # => true/false
edit.bounce             # => true/false
edit.deferred           # => true/false
edit.unsubscribe        # => true/false
edit.processed          # => true/false
edit.open               # => true/false
edit.click              # => true/false
edit.dropped            # => true/false
```

## #test_settings_event_notification
Sends a fake event notification post to the provided URL.
```Ruby
client.test_settings_event_notification(url: 'http://uid:pass@event.webhook.url')
```
