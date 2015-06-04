# [Partner](https://sendgrid.com/docs/API_Reference/Web_API_v3/Settings/partners.html)
## #get_partner_settings
Get Partner Settings
```Ruby
settings = client.get_partner_settings(limit: 20, offset: 1)
settings.each |setting|
  setting.name        # => 'new_relic'
  setting.title       # => 'New Relic'
  setting.description # => 'lorem ipsum... .'
  setting.enabled     # => true/false
end
```
With block call:
```Ruby
client.get_partner_settings(limit: 20, offset: 1) do |resp, req, res|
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

## #get_settings_new_relic
Get New Relic Settings
```Ruby
new_relic = client.get_settings_new_relic
puts new_relic.enabled      # => true/false
puts new_relic.license_key  # => 'key'
```
With block call:
```Ruby
client.get_settings_new_relic do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Partner.create_partner(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Partner::Partner
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_new_relic
Update New Relic Settings
```Ruby
params = client.get_settings_new_relic
params.enabled = false
params.license_key = 'key'
edit = client.patch_settings_new_relic(params: params)
puts edit.enabled     # => true/false
puts edit.license_key # => 'key'
```
With block call:
```Ruby
params = client.get_settings_new_relic
params.enabled = false
params.license_key = 'key'
client.patch_settings_new_relic(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Partner.create_partner(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Partner::Partner
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #get_settings_sendwithus
Get SendWithUs Settings
```Ruby
partner = client.get_settings_sendwithus
puts partner.enabled      # => true/false
puts partner.license_key  # => 'key'
```
With block call:
```Ruby
client.get_settings_sendwithus do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Partner.create_partner(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Partner::Partner
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_settings_sendwithus
Update SendWithUs Settings
```Ruby
params = client.get_settings_sendwithus
params.enabled = false
params.license_key = 'key'
edit = client.patch_settings_sendwithus(params: params)
puts edit.enabled     # => true/false
puts edit.license_key # => 'key'
```
With block call:
```Ruby
params = client.get_settings_sendwithus
params.enabled = false
params.license_key = 'key'
client.patch_settings_sendwithus(params: params) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::Partner.create_partner(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::Partner::Partner
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```
