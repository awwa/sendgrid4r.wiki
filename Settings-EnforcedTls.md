# [Enforced TLS](https://sendgrid.com/docs/API_Reference/Web_API_v3/Settings/enforced_tls.html)
## #get_enforced_tls
Get the current Enforced TLS settings.
```Ruby
enforced_tls = client.get_enforced_tls
puts enforced_tls.require_tls         # => true/false
puts enforced_tls.require_valid_cert  # => true/false
```
With block call:
```Ruby
client.get_enforced_tls do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::EnforcedTls.create_enforced_tls(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::EnforcedTls::EnforcedTls
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #patch_enforced_tls
Change the Enforced TLS settings.
```Ruby
enforced_tls = client.get_enforced_tls
enforced_tls.require_tls = true
enforced_tls.require_valid_cert = true
new_enforced_tls = client.patch_enforced_tls(params: enforced_tls)
puts new_enforced_tls.require_tls         # => true/false
puts new_enforced_tls.require_valid_cert  # => true/false
```
With block call:
```Ruby
enforced_tls = client.get_enforced_tls
enforced_tls.require_tls = true
enforced_tls.require_valid_cert = true
client.patch_enforced_tls(actual) do |resp, req, res|
  resp =
    SendGrid4r::REST::Settings::EnforcedTls.create_enforced_tls(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::Settings::EnforcedTls::EnforcedTls
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```
