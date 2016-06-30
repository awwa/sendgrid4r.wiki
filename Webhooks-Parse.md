# [ParseApi](https://sendgrid.com/docs/API_Reference/Web_API_v3/Webhooks/parse.html)
## #get_parse_settings
Retrieves all of your current inbound parse settings.
```Ruby
settings = client.get_parse_settings
settings.result.each do |setting|
  puts setting.hostname             # => 'mail.mydomain.com'
  puts setting.url                  # => 'http://mydomain.com/parse'
  puts setting.spam_check           # => true/false
  puts setting.send_raw             # => true/false
end
```

## #post_parse_setting
Creates a new inbound parse setting.
```Ruby
setting = client.post_parse_setting(
  hostname: 'mail.mydomain.com', url: 'http://mydomain.com/parse', spam_check: true, send_raw: true
)
puts setting.hostname             # => 'mail.mydomain.com'
puts setting.url                  # => 'http://mydomain.com/parse'
puts setting.spam_check           # => true/false
puts setting.send_raw             # => true/false
```

## #get_parse_setting
Retrieves a specific inbound parse setting.
```Ruby
setting = client.get_parse_setting(hostname: 'mail.mydomain.com')
puts setting.hostname             # => 'mail.mydomain.com'
puts setting.url                  # => 'http://mydomain.com/parse'
puts setting.spam_check           # => true/false
puts setting.send_raw             # => true/false
```

## #patch_parse_setting
Updates one of your current inbound parse settings.
```Ruby
setting = client.patch_parse_setting(
  hostname: 'mail.mydomain.com',
  url: 'http://mydomain.com/parse2',
  spam_check: true,
  send_raw: true
)
puts setting.hostname             # => 'mail.mydomain.com'
puts setting.url                  # => 'http://mydomain.com/parse'
puts setting.spam_check           # => true/false
puts setting.send_raw             # => true/false
```

## #delete_parse_setting
Deletes one of your current inbound parse settings.
```Ruby
client.delete_parse_setting(hostname: 'mail.mydomain.com')
```
