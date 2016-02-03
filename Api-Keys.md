# [ApiKeys](https://sendgrid.com/docs/API_Reference/Web_API_v3/API_Keys/index.html)
## #get_api_keys
List all API Keys belonging to the authenticated user.
```Ruby
api_keys = client.get_api_keys
api_keys.result do |api_key|
  puts api_key.name         # => 'A New Hope'
  puts api_key.api_key_id   # => 'xxxxxxxx'
end
```

## #post_api_key
Generate a new API Key for the authenticated user.
```Ruby
api_key = client.post_api_key(name: 'New Api Key Name', scopes: ['xxxx.xxxx', 'yyyy.yyyy'])
puts api_key.api_key      # => 'SG.yyyyyyyyyyy'
puts api_key.api_key_id   # => 'xxxxxxxx'
puts api_key.name         # => 'New Api Key Name'
puts api_key.scopes       # => ['xxxx.xxxx', 'yyyy.yyyy']
```

## #get_api_key
Get an existing API Key.
```Ruby
api_key = client.get_api_key(api_key_id: 'xxxxxxxx')
puts api_key.api_key_id   # => 'xxxxxxxx'
puts api_key.name         # => 'A New Hope'
puts api_key.scopes       # => ['xxxx.xxxx', 'yyyy.yyyy']
```

## #delete_api_key
Revoke an existing API Key.
```Ruby
client.delete_api_key(api_key_id: api_key.api_key_id)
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

## #put_api_key
Update the name & scopes of an API Key.
```Ruby
edit_api_key = client.put_api_key(
  api_key_id: api_key.api_key_id, name: 'Edit Name', scopes: ['xxxx.xxxx', 'yyyy.yyyy']
)
puts edit_api_key.api_key_id  # => String
puts edit_api_key.name        # => 'Edit Name'
puts api_key.scopes           # => ['xxxx.xxxx', 'yyyy.yyyy']
```
