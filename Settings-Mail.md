# [Mail](https://sendgrid.com/docs/API_Reference/Web_API_v3/Settings/mail.html)
## #get_mail_settings
Get Mail Settings.
```Ruby
settings = client.get_mail_settings(limit: 20, offset: 1)
settings.each |setting|
  setting.name        # => 'bcc'
  setting.title       # => 'BCC'
  setting.description # => 'lorem ipsum... .'
  setting.enabled     # => true/false
end
```
With block call:
```Ruby
client.get_mail_settings(limit: 20, offset: 1) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings.create_results(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Results
  resp.result.each |result|
    puts result # => SendGrid4r::REST::Settings::Result
  end
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_address_whitelist
Get Address Whitelist Settings
```Ruby
address_whitelist = client.get_settings_address_whitelist
puts address_whitelist.enabled  # => true/false
address_whitelist.list.each |address|
  puts address                  # => 'email1@example.com'
end
```
With block call:
```Ruby
client.get_settings_address_whitelist do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_address_whitelist(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::AddressWhitelist
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_address_whitelist
Update Address Whitelist Settings
```Ruby
params = client.get_settings_address_whitelist
params.enabled = false
params.list = ['test@white.list.com', 'white.list.com']
edit = client.patch_settings_address_whitelist(params: params)
puts edit.enabled   # => true/false
puts edit.list[0]   # => 'test@white.list.com'
puts edit.list[1]   # => 'white.list.com'
```
With block call:
```Ruby
params = client.get_settings_address_whitelist
params.enabled = false
params.list = ['test@white.list.com', 'white.list.com']
client.patch_settings_address_whitelist(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_address_whitelist(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::AddressWhitelist
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_bcc
Get BCC Settings
```Ruby
bcc = client.get_settings_bcc
puts bcc.enabled  # => true/false
puts bcc.email    # => 'test@bcc.com'
```
With block call:
```Ruby
client.get_settings_bcc do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_bcc(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::Bcc
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_bcc
Update BCC Settings
```Ruby
params = client.get_settings_bcc
params.enabled = false
params.email = 'test@bcc.com'
edit = client.patch_settings_bcc(params: params)
puts edit.enabled   # => true/false
puts edit.email     # => 'test@bcc.com'
```
With block call:
```Ruby
params = client.get_settings_bcc
params.enabled = false
params.email = 'test@bcc.com'
client.patch_settings_bcc(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_bcc(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::Bcc
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_bounce_purge
Get Bounce Purge Settings
```Ruby
bounce_purge = client.get_settings_bounce_purge
puts bounce_purge.enabled       # => true/false
puts bounce_purge.hard_bounces  # => 123
puts bounce_purge.soft_bounces  # => 321
```
With block call:
```Ruby
client.get_settings_bounce_purge do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_bounce_purge(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::BouncePurge
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_bounce_purge
Update Bounce Purge Settings
```Ruby
params = client.get_settings_bounce_purge
params.enabled = true
params.hard_bounces = 123
params.hard_bounces = 321
edit = client.patch_settings_bounce_purge(params: params)
puts edit.enabled       # => true/false
puts edit.hard_bounces  # => 123
puts edit.soft_bounces  # => 321
```
With block call:
```Ruby
params = client.get_settings_bounce_purge
params.enabled = true
params.hard_bounces = 123
params.hard_bounces = 321
client.patch_settings_bounce_purge(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_bounce_purge(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::BouncePurge
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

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
With block call:
```Ruby
client.get_settings_event_notification do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_event_notification(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::EventNotification
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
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
With block call:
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
client.patch_settings_event_notification(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_event_notification(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::EventNotification
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #test_settings_event_notification
Sends a fake event notification post to the provided URL.
```Ruby
client.test_settings_event_notification(url: 'http://uid:pass@event.webhook.url')
```
With block call:
```Ruby
client.test_settings_event_notification do |resp, req, res|
  puts resp   # => ''
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPNoContent
end
```

## #get_settings_footer
Get Footer Settings
```Ruby
footer = client.get_settings_footer
puts footer.enabled       # => true/false
puts footer.html_content  # => 'abc...''
puts footer.plain_content # => 'xyz...'
```
With block call:
```Ruby
client.get_settings_footer do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_footer(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::Footer
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_footer
Update Footer Settings
```Ruby
params = client.get_settings_footer
params.enabled = true
params.html_content = 'abc...'
params.plain_content = 'xyz...'
edit = client.patch_settings_footer(params: params)
puts edit.enabled       # => true/false
puts edit.html_content  # => 'abc...'
puts edit.plain_content # => 'xyz...'
```
With block call:
```Ruby
params = client.get_settings_footer
params.enabled = true
params.html_content = 'abc...'
params.plain_content = 'xyz...'
client.patch_settings_footer(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_footer(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::Footer
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_forward_bounce
Get Forward Bounce Settings
```Ruby
forward_bounce = client.get_settings_forward_bounce
puts forward_bounce.enabled       # => true/false
puts forward_bounce.email         # => foward@bounce.com
```
With block call:
```Ruby
client.get_settings_forward_bounce do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_forward_bounce(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::ForwardBounce
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_forward_bounce
Update Forward Bounce Settings
```Ruby
params = client.get_settings_forward_bounce
params.enabled  = true
params.email    = 'forward@bounce.com'
edit = client.patch_settings_forward_bounce(params: params)
puts edit.enabled       # => true/false
puts edit.email         # => foward@bounce.com
```
With block call:
```Ruby
params = client.get_settings_forward_bounce
params.enabled  = true
params.email    = 'forward@bounce.com'
client.patch_settings_forward_bounce(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_forward_bounce(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::ForwardBounce
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_forward_spam
Get Forward Spam Settings
```Ruby
forward_spam = client.get_settings_forward_spam
puts forward_spam.enabled       # => true/false
puts forward_spam.email         # => foward@spam.com
```
With block call:
```Ruby
client.get_settings_forward_spam do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_forward_spam(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::ForwardSpam
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_forward_spam
Update Forward Spam Settings
```Ruby
params = client.get_settings_forward_spam
params.enabled  = true
params.email    = 'forward@spam.com'
edit = client.patch_settings_forward_spam(params: params)
puts edit.enabled       # => true/false
puts edit.email         # => foward@spam.com
```
With block call:
```Ruby
params = client.get_settings_forward_spam
params.enabled  = true
params.email    = 'forward@spam.com'
client.patch_settings_forward_spam(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_forward_spam(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::ForwardSpam
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_template
Get Template Settings
```Ruby
template = client.get_settings_template
puts template.enabled       # => true/false
puts template.html_content  # => ...<% body %>
```
With block call:
```Ruby
client.get_settings_template do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_template(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::Template
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_template
Update Template Settings
```Ruby
params = client.get_settings_template
params.enabled      = true
params.html_content = '...<% body %>'
edit = client.patch_settings_template(params: params)
puts edit.enabled       # => true/false
puts edit.html_content  # => '...<% body %>'
```
With block call:
```Ruby
params = client.get_settings_template
params.enabled      = true
params.html_content = '...<% body %>'
client.patch_settings_template(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_template(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::Template
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_plain_content
Get Plain Content Settings
```Ruby
plain_content = client.get_settings_plain_content
puts plain_content.enabled       # => true/false
```
With block call:
```Ruby
client.get_settings_plain_content do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_plain_content(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::PlainContent
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_plain_content
Update Plain Text Content
```Ruby
params = client.get_settings_plain_content
params.enabled      = true
edit = client.patch_settings_plain_content(params: params)
puts edit.enabled       # => true/false
```
With block call:
```Ruby
params = client.get_settings_plain_content
params.enabled      = true
client.patch_settings_plain_content(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Mail.create_plain_content(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Mail::PlainContent
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```
