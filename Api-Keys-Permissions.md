# [Permissions](https://sendgrid.com/docs/API_Reference/Web_API_v3/API_Keys/api_keys_permissions.html)
## #get_permissions
List all available scopes for a user.
```Ruby
permissions = client.get_permissions
permissions.scopes.each do |scope|
  puts scope         # => 'xxxx.xxxx'
end
```
