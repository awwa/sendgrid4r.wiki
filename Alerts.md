# [Alerts](https://sendgrid.com/docs/API_Reference/Web_API_v3/alerts.html)
#get_alerts'
```Ruby
alerts = client.get_alerts
alerts.each do |alert|
  expect(alert).to be_a(Alerts::Alert)
  alert.id          # => 100
  alert.email_to    # => 'test@example.com'
  alert.type        # => 'stats_notification'|'usage_limit'
  alert.frequency   # => 'daily'|'weekly'|'monthly'
  alert.percentage  # => 90
  alert.created_at  # => Time
  alert.updated_at  # => Time
end
```

#post_alert
```Ruby
alert = client.post_alert(
  email_to: 'test@example.com',
  type: :usage_limit,
  percentage: 66,
)
alert = client.post_alert(
  email_to: 'test@example.com',
  type: :stats_notification,
  frequency: :daily # => :dayly|:weekly|:monthly
)
alert.id          # => 100
alert.email_to    # => 'test@example.com'
alert.type        # => 'stats_notification'|'usage_limit'
alert.percentage  # => 90
alert.created_at  # => Time
alert.updated_at  # => Time
```

#get_alert
```Ruby
alert = client.get_alert(alert_id: 100)
alert.id          # => 100
alert.email_to    # => 'test@example.com'
alert.type        # => 'stats_notification'|'usage_limit'
alert.percentage  # => 90
alert.created_at  # => Time
alert.updated_at  # => Time
```

#delete_alert
```Ruby
client.delete_alert(alert_id: 100)
```

#patch_alert
```Ruby
alert = client.patch_alert(
  alert_id: 100,
  frequency: :weekly,
  email_to: 'test@example.com'
)
alert.id          # => 100
alert.email_to    # => 'test@example.com'
alert.type        # => 'stats_notification'|'usage_limit'
alert.percentage  # => 90
alert.created_at  # => Time
alert.updated_at  # => Time
```
