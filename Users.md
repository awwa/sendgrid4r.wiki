# [Users](https://sendgrid.com/docs/API_Reference/Web_API_v3/users.html)
## #get_user_profile
Get user profile.
```Ruby
user = client.get_user_profile
puts user.address  
puts user.city       # => 'Orange'
puts user.company    # => 'SendGrid'
puts user.country    # => 'US'
puts user.first_name # => 'Test'
puts user.last_name  # => 'User'
puts user.phone      # => '555-555-5555'
puts user.state      # => 'CA'
puts user.website    # => 'http://www.sendgrid.com'
puts user.zip        # => '92868'
```

## #patch_user_profile
Patch user profile
```Ruby
params = {}
params['city'] = 'Nakano'
user = client.patch_user_profile(params: params)
```

## #get_user_account
Get user account.
```Ruby
user = client.get_user_account
puts user.type       # => 'free'
puts user.reputation # => 99.7
```

## #get_user_email
Get user email.
```Ruby
user = client.get_user_email
puts user.email        # => 'email@example.com'
```

## #put_user_email
Update the email address.
```Ruby
user = client.put_user_email(email: 'email@example.com')
puts user.email        # => 'email@example.com'
end
```

## #get_user_username
Retrieve your account username.
```Ruby
user = client.get_user_username
puts user.username  # => 'test_username'
puts user.user_id   # => 1
end
```

## #put_user_username
Update your account username.
```Ruby
user = client.put_user_username(username: 'test_username')
puts user.username  # => 'test_username'
```

## #get_user_credits
Retrieve the current credit balance for your account.
```Ruby
user = client.get_user_credits
puts user.remain     # => 200
puts user.total      # => 200
puts user.overage    # => 0
puts user.used       # => 0
puts user.last_reset # => '2013-01-01'
puts user.next_reset # => '2013-02-01'
puts user.reset_frequency  # => 'monthly'
```

## #put_user_password
Update the password for your account.
```Ruby
user = client.put_user_password(
  new_password: 'new_password', old_password: 'old_password'
)
puts user.new_password  # => 'new_password'
puts user.old_password  # => 'old_password'
```
