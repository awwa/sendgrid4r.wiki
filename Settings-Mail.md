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

## #get_settings_address_whitelist
Get Address Whitelist Settings
```Ruby
address_whitelist = client.get_settings_address_whitelist
puts address_whitelist.enabled  # => true/false
address_whitelist.list.each |address|
  puts address                  # => 'email1@example.com'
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

## #get_settings_bcc
Get BCC Settings
```Ruby
bcc = client.get_settings_bcc
puts bcc.enabled  # => true/false
puts bcc.email    # => 'test@bcc.com'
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

## #get_settings_bounce_purge
Get Bounce Purge Settings
```Ruby
bounce_purge = client.get_settings_bounce_purge
puts bounce_purge.enabled       # => true/false
puts bounce_purge.hard_bounces  # => 123
puts bounce_purge.soft_bounces  # => 321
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

## #get_settings_footer
Get Footer Settings
```Ruby
footer = client.get_settings_footer
puts footer.enabled       # => true/false
puts footer.html_content  # => 'abc...''
puts footer.plain_content # => 'xyz...'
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

## #get_settings_forward_bounce
Get Forward Bounce Settings
```Ruby
forward_bounce = client.get_settings_forward_bounce
puts forward_bounce.enabled       # => true/false
puts forward_bounce.email         # => foward@bounce.com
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

## #get_settings_forward_spam
Get Forward Spam Settings
```Ruby
forward_spam = client.get_settings_forward_spam
puts forward_spam.enabled       # => true/false
puts forward_spam.email         # => foward@spam.com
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

## #get_settings_template
Get Template Settings
```Ruby
template = client.get_settings_template
puts template.enabled       # => true/false
puts template.html_content  # => ...<% body %>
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

## #get_settings_plain_content
Get Plain Content Settings
```Ruby
plain_content = client.get_settings_plain_content
puts plain_content.enabled       # => true/false
```

## #patch_settings_plain_content
Update Plain Text Content
```Ruby
params = client.get_settings_plain_content
params.enabled      = true
edit = client.patch_settings_plain_content(params: params)
puts edit.enabled       # => true/false
```
