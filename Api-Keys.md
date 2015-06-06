# [ApiKeys](https://sendgrid.com/docs/API_Reference/Web_API_v3/API_Keys/index.html)
## #get_api_keys
List all API Keys belonging to the authenticated user.
```Ruby
api_keys = client.get_api_keys
api_keys.result do |api_key|
  puts api_key.name         # => 'A New Hope'
  puts api_key.api_key_id   # => 'xxxxxxxx'
  puts api_key.scope_set_id # => 'zzzzzzzz'
end
```
With block call:
```Ruby
client.get_api_keys do |resp, req, res|
  resp =
    SendGrid4r::REST::ApiKeys.create_api_keys(JSON.parse(resp))
  puts resp   # => SendGrid4r::REST::ApiKeys::ApiKeys
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```

## #post_api_key
Generate a new API Key for the authenticated user.
```Ruby
api_key = client.post_api_key(name: 'New Api Key Name')
puts api_key.name         # => 'New Api Key Name'
puts api_key.api_key_id   # => 'xxxxxxxx'
puts api_key.api_key      # => 'SG.yyyyyyyyyyy'
puts api_key.scope_set_id # => 'zzzzzzzz'
```
With block call:
```Ruby
client.post_api_key(name: 'New Api Key Name') do |resp, req, res|
  resp =
    SendGrid4r::REST::Contacts::Lists.create_list(
      JSON.parse(resp)
    )
  puts resp   # => SendGrid4r::REST::ApiKeys::ApiKey
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPCreated
end
```

## #delete_api_key
Revoke an existing API Key.
```Ruby
client.delete_api_key(api_key_id: api_key.api_key_id)
```
With block call:
```Ruby
client.delete_api_key(api_key_id: api_key.api_key_id) do |resp, req, res|
  puts req  # => RestClient::Request
  puts res  # => Net::HTTPNoContent
end
```

## #patch_api_key
Update the name of an existing API Key.
```Ruby
edit_api_key = client.patch_api_key(
  api_key_id: api_key.api_key_id, name: 'Edit Name'
)
puts edit_api_key.api_key_id  # => String
puts edit_api_key.name        # => 'Edit Name'
```
With block call:
```Ruby
client.patch_api_key(
  api_key_id: api_key.api_key_id, name: 'Edit Name'
) do |resp, req, res|
  resp =
    SendGrid4r::REST::ApiKeys.create_api_key(JSON.parse(resp))
  puts resp   # => SendGrid4r::REST::ApiKeys::ApiKey
  puts req    # => RestClient::Request
  puts res    # => Net::HTTPOK
end
```
