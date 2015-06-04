# [Tracking](https://sendgrid.com/docs/API_Reference/Web_API_v3/Settings/tracking.html)
## #get_tracking_settings
Get Tracking Settings
```Ruby
settings = client.get_tracking_settings(limit: 20, offset: 1)
settings.each |setting|
  setting.name        # => 'open'
  setting.title       # => 'Open Tracking'
  setting.description # => 'lorem ipsum... .'
  setting.enabled     # => true/false
end
```
With block call:
```Ruby
client.get_tracking_settings(limit: 20, offset: 1) do |resp, req, res|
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

## #get_settings_click
Get Click Tracking Settings
```Ruby
click = client.get_settings_click
puts click.enabled      # => true/false
```
With block call:
```Ruby
client.get_settings_click do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Tracking.create_click(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Tracking::Click
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_click
Update Click Tracking Settings
```Ruby
params = client.get_settings_click
params.enabled = false
edit = client.patch_settings_click(params: params)
puts edit.enabled     # => true/false
puts edit.license_key # => 'key'
```
With block call:
```Ruby
params = client.get_settings_click
params.enabled = false
client.patch_settings_click(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Partner.create_click(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Tracking::Click
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_google_analytics
Get Google Analytics Settings
```Ruby
google_analytics = client.get_settings_google_analytics
puts google_analytics.enabled       # => true/false
puts google_analytics.utm_source    # => 'sendgrid.net'
puts google_analytics.utm_medium    # => 'email'
puts google_analytics.utm_term      # => ''
puts google_analytics.utm_content   # => ''
puts google_analytics.utm_campaign  # => 'website'
```
With block call:
```Ruby
client.get_settings_click do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Tracking.create_google_analytics(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Tracking::GoogleAnalytics
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_google_analytics
Update Google Analytics Settings
```Ruby
params = client.get_settings_google_analytics
params.enabled       = true
params.utm_source    = 'sendgrid.net'
params.utm_medium    = 'email'
params.utm_term      = ''
params.utm_content   = ''
params.utm_campaign  = 'website'
edit = client.patch_settings_google_analytics(params: params)
puts edit.enabled       # => true/false
puts edit.utm_source    # => 'sendgrid.net'
puts edit.utm_medium    # => 'email'
puts edit.utm_term      # => ''
puts edit.utm_content   # => ''
puts edit.utm_campaign  # => 'website'
```
With block call:
```Ruby
params = client.get_settings_google_analytics
params.enabled       = true
params.utm_source    = 'sendgrid.net'
params.utm_medium    = 'email'
params.utm_term      = ''
params.utm_content   = ''
params.utm_campaign  = 'website'
client.patch_settings_google_analytics(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Partner.create_google_analytics(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Tracking::GoogleAnalytics
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_open
Get Open Tracking Settings
```Ruby
open = client.get_settings_open
puts open.enabled   # => true/false
```
With block call:
```Ruby
client.get_settings_open do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Tracking.create_open(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Tracking::Open
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_open
Update Open Tracking Settings
```Ruby
params = client.get_settings_open
params.enabled = false
edit = client.patch_settings_open(params: params)
puts edit.enabled     # => true/false
```
With block call:
```Ruby
params = client.get_settings_open
params.enabled = false
client.patch_settings_open(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Partner.create_open(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Tracking::Open
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_subscription
Get Subscription Tracking Settings
```Ruby
subscription = client.get_settings_subscription
puts subscription.enabled        # => true/false
puts subscription.landing        # => 'landing page html'
puts subscription.url            # =>url
puts subscription.replace        # => 'replacement tag'
puts subscription.html_content   # => 'html content'
puts subscription.plain_content  # => 'text content'
```
With block call:
```Ruby
client.get_settings_subscription do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Tracking.create_subscription(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Tracking::Subscription
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_subscription
Update Subscription Tracking Settings
```Ruby
params = client.get_settings_subscription
params.enabled        # => true/false
params.landing        # => 'landing page html'
params.url            # =>url
params.replace        # => 'replacement tag'
params.html_content   # => 'html content'
params.plain_content  # => 'text content'
edit = client.patch_settings_subscription(params: params)
puts edit.enabled        # => true/false
puts edit.landing        # => 'landing page html'
puts edit.url            # =>url
puts edit.replace        # => 'replacement tag'
puts edit.html_content   # => 'html content'
puts edit.plain_content  # => 'text content'
```
With block call:
```Ruby
params = client.get_settings_subscription
params.enabled        # => true/false
params.landing        # => 'landing page html'
params.url            # =>url
params.replace        # => 'replacement tag'
params.html_content   # => 'html content'
params.plain_content  # => 'text content'
client.patch_settings_subscription(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Partner.create_subscription(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Tracking::Subscription
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```
