# [Users](https://sendgrid.com/docs/API_Reference/Web_API_v3/users.html)
## #get_user_profile
Get user profile.
```Ruby
profile = client.get_user_profile
puts profile.address  
puts profile.city       # => 'Orange'
puts profile.company    # => 'SendGrid'
puts profile.country    # => 'US'
puts profile.first_name # => 'Test'
puts profile.last_name  # => 'User'
puts profile.phone      # => '555-555-5555'
puts profile.state      # => 'CA'
puts profile.website    # => 'http://www.sendgrid.com'
puts profile.zip        # => '92868'
```

## #patch_user_profile
Patch user profile
```Ruby
params = {}
params['city'] = 'Nakano'
profile = client.patch_user_profile(params: params)
```

## #get_user_account
Get user account.
```Ruby
account = client.get_user_account
puts account.type       # => 'free'
puts account.reputation # => 99.7
```
